# Prompt
Sei que o OpenTelemetry possui integração via agent, para os aplicativos em Kubernetes e OTLP para os aplicativos que não permitem usar agent.
Atue como Arquiteto DevOps, que tem a missão de apresentar para Gestão de TI, desenvolvedores, PMOs e Infra Estrutura, a estratégia de ambas as formas de integração, detalhadamente.
Pontos a detalhar:
- Endpoint
- Autenticação
- Agrupamento por Contexto e Nível de Erro
- OTLP
- Collector
- Diagrama Mermaid

# Gemini
Como **Arquiteto DevOps**, estruturei esta proposta para alinhar **Gestão de TI** (governança, custo e risco), **Desenvolvedores** (baixo atrito, padronização e rastreabilidade), **PMOs** (previsibilidade de entregas, marcos e redução de *lead time* de diagnóstico) e **Infraestrutura** (estabilidade, segurança de rede, capacidade e operação padronizada).

Na arquitetura recomendada, o **OpenTelemetry Operator** no Kubernetes gerencia a injeção automática de instrumentação (*agent* / SDK injetado via *init container* e variáveis `OTEL_*`) e os *Collectors* em camadas, enquanto aplicações legadas, *serverless*, appliances ou serviços fora do padrão de *agent* enviam telemetria diretamente via **OTLP** (gRPC/HTTP) para *Collectors* de borda/gateway.

---

### Visão por Público (Alinhamento Estratégico)

* **Gestão de TI:** Padronização *vendor-neutral* (evita *lock-in*), controle de custos de ingestão com amostragem/filtragem no *Collector* e conformidade de segurança com *redaction* de dados sensíveis.
* **Desenvolvedores:** Instrumentação automática no Kubernetes via anotações sem alterar código base, e SDK/OTLP explícito quando não há *agent*, mantendo convenções semânticas unificadas.
* **PMOs:** Cronograma modular (piloto K8s -> expansão OTLP -> governança de alertas/SLOs), redução do tempo médio de resolução (*MTTR*) e critérios claros de pronto (*Definition of Done*) de observabilidade por squad.
* **Infraestrutura:** Topologia em camadas (Node/DaemonSet para coleta local e Gateway/Deployment para roteamento e processamento centralizado), com TLS/mTLS, RBAC mínimo e limites de recursos (`CPU`/`memória`) para evitar saturação.

---

### 1. OTLP (OpenTelemetry Protocol)

O **OTLP** é o protocolo nativo do OpenTelemetry para transporte de **traces**, **métricas** e **logs** entre SDKs/agentes, *Collectors* e *backends* de observabilidade.

* **Transportes suportados:**
* **OTLP/gRPC** (padrão recomendado para alto volume e baixa latência entre serviços e *Collectors*).
* **OTLP/HTTP** (`protobuf` ou `json`), útil quando há *proxies*, *firewalls* restritivos ou runtimes onde gRPC é limitado.


* **Quando usar Agente no Kubernetes vs. OTLP direto:**
* **Kubernetes com Agente (Auto-instrumentation via Operator):** Pods anotados recebem bibliotecas/agentes via *init container* e variáveis `OTEL_*`, exportando via OTLP (normalmente para o *Collector* local no nó ou serviço de *Collector*).
* **Sem Agente (OTLP direto):** Aplicações legadas, binários compilados estaticamente, funções/jobs externos ou ambientes sem permissão de injeção enviam dados via SDK OTLP (ou *forwarder* leve) diretamente ao *Collector Gateway* corporativo.



---

### 2. Endpoint

A definição de *endpoints* deve separar o tráfego **intra-cluster** do tráfego **externo / multi-ambiente**:

* **Portas padrão OTLP:**
* `4317`: OTLP via **gRPC**.
* `4318`: OTLP via **HTTP**.


* **Cenário Kubernetes (Agente):**
* Aponta para o *Collector* local no nó (ex.: via IP do nó / `DaemonSet` em `4317` ou `4318`) ou para o *Service* interno do *Collector* no cluster (`otel-collector.observability.svc.cluster.local:4317`), reduzindo saltos de rede e preservando metadados do nó.
* *Segurança de bind:* Evitar expor `0.0.0.0` sem necessidade; restringir aos interfaces/redes esperadas.


* **Cenário Sem Agente (OTLP):**
* Aponta para um **DNS interno corporativo** (ex.: `otlp-gateway.corp.internal:4317` para gRPC ou `[https://otlp-gateway.corp.internal:4318](https://otlp-gateway.corp.internal:4318)` para HTTP) balanceado por *Load Balancer* interno (L4/L7) apontando para o *pool* de *Collectors Gateway*.
* Variáveis padronizadas no ambiente: `OTEL_EXPORTER_OTLP_ENDPOINT` (ou específicas por sinal quando houver rotas distintas) e `OTEL_EXPORTER_OTLP_PROTOCOL`.



---

### 3. Autenticação

A autenticação protege a ingestão contra tráfego não autorizado e garante rastreabilidade de origem:

* **Transporte (Criptografia):**
* **TLS obrigatório** em *endpoints* externos/entre zonas de rede e **mTLS** entre *Collectors* ou entre aplicações OTLP e o *Gateway* sempre que o ambiente exigir identidade criptográfica de cliente.


* **Camada de Aplicação / Cabeçalhos (OTLP):**
* Aplicações via OTLP enviam credenciais via cabeçalhos (ex.: `Authorization: Bearer <token>` ou *API key* via `OTEL_EXPORTER_OTLP_HEADERS`).
* No *Collector*, `receivers.otlp` pode utilizar extensões autenticadoras (como `oidc` ou autenticadores configurados) para validar requisições recebidas, enquanto `exporters` utilizam autenticadores de cliente ou segredos injetados com segurança.


* **Gestão de Segredos e Permissões:**
* Tokens e certificados devem vir de *Secret Manager* / *Kubernetes Secrets* (nunca *hardcoded* em repositórios).
* *Collectors* no Kubernetes devem operar com **RBAC de menor privilégio** (ex.: leitura de pods/namespaces para enriquecimento de contexto, sem permissões administrativas desnecessárias).



---

### 4. Collector

O **OpenTelemetry Collector** atua como o hub de processamento, governança e roteamento da telemetria antes do envio ao *backend* (métricas, traces e logs).

* **Arquitetura em Duas Camadas (Recomendada):**
1. **Collector de Coleta (`DaemonSet` no K8s):** Roda em cada nó para receber telemetria dos *pods* locais, coletar métricas de nó/kubelet e logs de contêiner, anexando metadados do Kubernetes (`k8sattributes`).
2. **Collector Gateway (`Deployment` / `StatefulSet`):** Recebe dados dos *DaemonSets* e das aplicações **OTLP** externas, executa processamento pesado/centralizado e exporta para os *backends*.


* **Pipelines Essenciais (`receivers` -> `processors` -> `exporters`):**
* **Receivers:** `otlp` (gRPC/HTTP), além de coletores de infraestrutura/logs conforme necessidade.
* **Processors (ordem crítica):**
* `memory_limiter`: protege o *Collector* contra *Out-Of-Memory (OOM)* sob picos de tráfego.
* `k8sattributes` / `resource`: normaliza atributos de recurso.
* `redaction` / `attributes`: remove ou mascara dados sensíveis (PII, tokens, senhas) antes de sair do perímetro.
* `batch`: agrupa dados em lotes para reduzir chamadas de rede e melhorar *throughput*.
* `probabilistic_sampler` / `tail_sampling` (no Gateway): controla volume e custo de *traces* mantendo amostras relevantes e erros.


* **Exporters:** `otlp` / `otlphttp` para o *backend* de observabilidade, com *retry* e fila configurados.



---

### 5. Agrupamento por Contexto e Nível de Erro

Para que desenvolvedores, infraestrutura e PMO consigam correlacionar incidentes rapidamente sem ruído, toda telemetria deve seguir convenções semânticas consistentes:

* **Agrupamento por Contexto (Atributos de Recurso e Escopo):**
* **Identidade do serviço:** `service.name`, `service.version`, `service.namespace` (ex.: domínio de negócio como `billing`, `checkout`, `identity`).
* **Ambiente e topologia:** `deployment.environment` (`prod`, `staging`, `dev`), região/datacenter e, no Kubernetes, `k8s.cluster.name`, `k8s.namespace.name`, `k8s.pod.name` e `k8s.node.name`.
* **Contexto de execução:** *Trace ID* e *Span ID* propagados via cabeçalhos W3C (`traceparent`) para ligar *traces*, *logs* e métricas da mesma requisição.


* **Agrupamento por Nível de Erro:**
* **Logs:** Padronizar severidade (`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`) e normalizar campos de exceção (`exception.type`, `exception.message`, `exception.stacktrace`) para agrupar falhas recorrentes.
* **Traces:** Marcar o status do *span* como `ERROR` quando houver falha operacional/exceção e associar atributos HTTP/RPC (como `http.response.status_code` maior ou igual a `500` ou códigos de erro de aplicação) para diferenciar erro de sistema de falha de validação de negócio.
* **Métricas:** Agrupar taxas de erro (ex.: proporção de requisições com erro por `service.name`, rota/operação e código/categoria de erro) para alimentar alertas de SLO e dashboards executivos.



---

### 6. Diagrama Mermaid

```mermaid
flowchart LR
    subgraph K8S["Kubernetes Cluster"]
        direction TB
        OP["OpenTelemetry Operator<br/>(Injeta Agente / SDK via InitContainer + Env)"]
        POD["App Pod (com Agente)<br/>Gera Traces, Métricas e Logs"]
        DS["OTel Collector (DaemonSet)<br/>Recebe OTLP Local + k8sattributes + Batch"]

        OP -. "Anotações / Injeta" .-> POD
        POD -- "OTLP (4317/4318)" --> DS
    end

    subgraph NONK8S["Aplicações Sem Agente (VMs / Legado / Externo)"]
        APP_OTLP["App com SDK OTLP<br/>Headers Auth + TLS/mTLS"]
    end

    subgraph EDGE["Camada de Borda e Processamento Central"]
        GW["OTel Collector Gateway (Deployment)<br/>Auth + memory_limiter + redaction + sampling + batch"]
    end

    subgraph BACKEND["Backend de Observabilidade"]
        OBS[("Traces / Métricas / Logs<br/>Dashboards, Alertas e SLOs")]
    end

    DS -- "OTLP + TLS/Auth" --> GW
    APP_OTLP -- "OTLP (4317/4318) + TLS/Auth" --> GW
    GW -- "OTLP Export" --> OBS

```

---
