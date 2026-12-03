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

**Importante**: A documentação deve ser completa e não gerar dúvidas para qualquer profissional e qualquer tópico.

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

# Merlin
# Estratégia de integração OpenTelemetry: Kubernetes e OTLP

## 1. Objetivo e público

Este documento define uma estratégia corporativa para coletar telemetria de aplicações por OpenTelemetry, cobrindo: (1) aplicações em Kubernetes instrumentadas por agente/auto-instrumentação; e (2) aplicações que não podem incorporar agente e enviam dados por OTLP, diretamente ou por um adaptador. O material destina-se à Gestão de TI, Desenvolvimento, PMO e Infraestrutura.

A meta é obter traces, métricas e logs correlacionáveis, com segurança, contexto consistente, controle de cardinalidade e roteamento para os backends corporativos. OpenTelemetry (OTel) é a camada neutra de instrumentação e transporte; não é, por si só, o armazenamento, a interface de consulta nem a solução de alertas.

> **Decisão arquitetural:** preferir instrumentação no SDK/agente OpenTelemetry quando tecnicamente suportado. Para sistemas sem possibilidade de agente/SDK, usar OTLP nativo quando disponível; caso contrário, encaminhar pelo protocolo suportado a um adaptador/collector. Em ambos os casos, direcionar a telemetria a um OpenTelemetry Collector gerenciado, salvo exceção formalmente aprovada.

## 2. Vocabulário e distinções importantes

- **SDK:** biblioteca incorporada ao processo da aplicação. Permite instrumentação manual e automática, configuração de recursos, sampling e exportação.
- **Agente de auto-instrumentação:** mecanismo específico de linguagem/runtime que injeta instrumentação no processo (por exemplo, por operador ou init container). Não é um agente universal: suporte e limitações dependem de linguagem, versão e plataforma.
- **OTLP:** protocolo OpenTelemetry para exportação de traces, métricas e logs. Pode usar gRPC ou HTTP com codificação Protobuf. OTLP é o protocolo, não um produto, agente ou backend.
- **Collector:** serviço intermediário que recebe, processa e exporta telemetria. Pode executar como agente local (DaemonSet/sidecar) ou como gateway central (Deployment/serviço).
- **Endpoint:** endereço de recepção OTLP. Pode ser um endpoint comum ou endpoints específicos por sinal; confirmar o formato requerido pela distribuição do Collector/backend.
- **Backend:** destino final de observabilidade (traces, métricas, logs), como plataforma corporativa ou serviço gerenciado.

## 3. Arquitetura-alvo

Fluxo recomendado para Kubernetes: aplicação instrumentada → Collector agente próximo da carga → Collector gateway (opcional, recomendado em escala ou para centralizar políticas) → backends. A aplicação normalmente envia ao agente local; o agente encaminha ao gateway. Para cargas pequenas, pode-se enviar diretamente ao gateway, desde que a rede, disponibilidade e limites estejam dimensionados.

Fluxo recomendado fora de Kubernetes: aplicação com SDK/OTLP → endpoint OTLP do gateway corporativo. Para aplicação que não suporta OTLP, um coletor/receiver compatível com o protocolo existente atua como adaptador, quando disponível; sem receiver apropriado, avaliar instrumentação no SDK, integração por agente suportado ou exportador do fabricante. Não se deve afirmar que qualquer protocolo legado pode ser convertido automaticamente.

O Collector pode ser implantado como:

- **Agente por nó (DaemonSet):** recebe tráfego local, reduz saltos e centraliza coleta de host; adequado a workloads Kubernetes. Aplicações apontam para o serviço local acessível no cluster/nó conforme desenho de rede.
- **Sidecar:** isolamento e configuração por aplicação, mas aumenta consumo e operação; usar quando houver requisito de isolamento, rede ou configuração específica.
- **Gateway (Deployment/serviço):** endpoint estável, autenticação, processamento, filtragem, roteamento e exportação centralizados. Dimensionar horizontalmente e proteger por rede/TLS.

A topologia final pode combinar agente e gateway. Não exponha o Collector publicamente sem necessidade; use serviços internos, políticas de rede e controles de acesso.

## 4. Estratégia A — aplicações em Kubernetes com agente/SDK

### 4.1 Fluxo de integração

1. Inventariar serviço, linguagem/runtime, versão, namespace, ambiente, proprietário e criticidade.
2. Confirmar compatibilidade da auto-instrumentação com runtime, framework e política de segurança. Se não houver suporte, incorporar SDK manualmente ou selecionar OTLP direto.
3. Provisionar agente/auto-instrumentação por mecanismo aprovado (por exemplo, operador, init container ou imagem/base gerenciada). Fixar versões e testar atualização/rollback.
4. Configurar exportação OTLP para o Collector local ou gateway. Usar DNS/Service interno, nunca endereço efêmero de pod.
5. Definir atributos de recurso padronizados e validar traces, métricas e logs em ambiente de teste.
6. Promover para produção com limites, sampling, alertas de saúde do pipeline e responsável definido.

### 4.2 Endpoint

Preferência: endpoint interno do Collector agente ou gateway, resolvido por DNS de serviço e mantido pela equipe de plataforma. Exemplos ilustrativos (substituir nomes/portas pelo padrão aprovado): `http://otel-collector.observability.svc:4318` para OTLP/HTTP ou `otel-collector.observability.svc:4317` para OTLP/gRPC. Em produção, usar TLS (`https`/TLS no gRPC) e autenticação quando o tráfego cruzar limites de confiança.

Portas usuais do Collector padrão: 4317 para OTLP/gRPC e 4318 para OTLP/HTTP; podem ser alteradas por configuração. Não confundir a porta de recepção com a porta do backend. O endpoint pode ser configurado globalmente ou por sinal, por exemplo `OTEL_EXPORTER_OTLP_ENDPOINT` e variáveis específicas de traces, metrics e logs. A semântica de caminho no HTTP depende de endpoint global versus endpoint específico por sinal e da implementação; valide com a versão do SDK e Collector. Para OTLP/HTTP, endpoints de sinal frequentemente usam caminhos `/v1/traces`, `/v1/metrics` e `/v1/logs`.

### 4.3 Configuração e segurança

- Preferir variáveis/configuração gerenciada pelo time de plataforma, com convenção e versão documentadas.
- Restringir tráfego de saída da aplicação ao endpoint OTLP necessário; aplicar NetworkPolicy quando disponível.
- Usar TLS para tráfego entre zonas/ambientes ou redes compartilhadas. Certificados devem ser emitidos, renovados e confiados por mecanismo corporativo.
- Não embutir tokens, senhas ou chaves em imagem, repositório, manifesto em texto aberto, atributo de telemetria ou URL. Injetar segredo por secret manager/Kubernetes Secret com RBAC e rotação.
- Não enviar PII, credenciais, payloads sensíveis nem dados regulados sem avaliação, minimização e política de retenção aprovadas.

### 4.4 Contexto de recurso

Definir atributos de recurso estáveis e consistentes, como `service.name`, `service.namespace`, `service.version`, `deployment.environment.name`, `k8s.namespace.name`, `k8s.deployment.name` e identificador de equipe/produto conforme convenção interna. Os nomes de atributos semânticos evoluem; padronizar a versão do SDK/Collector e validar a convenção adotada.

`service.name` identifica o serviço lógico e deve ser estável entre réplicas. `service.instance.id` diferencia instâncias quando necessário. Não usar nome de pod como `service.name`, pois fragmenta o serviço. Contexto de negócio (produto, domínio, squad, centro de custo) deve usar atributos aprovados, de baixa cardinalidade e sem conteúdo pessoal. Documentar dono e catálogo de serviços como fonte de verdade.

## 5. Estratégia B — aplicações sem agente, via OTLP

### 5.1 Quando usar

Aplicar quando a aplicação ou runtime não permite agente/auto-instrumentação, mas oferece SDK/exportador OTLP, ou quando um componente já instrumentado pode enviar OTLP. Se a aplicação não suporta agente nem OTLP, considerar, nesta ordem: SDK/instrumentação manual aprovada; agente oficialmente suportado; receiver/adaptador no Collector para o protocolo existente; integração específica do fabricante. Registrar limitações de sinais, contexto e fidelidade.

### 5.2 Fluxo e endpoint

A aplicação envia OTLP diretamente ao endpoint gateway aprovado, ou a um Collector local/sidecar que encaminha ao gateway. OTLP/gRPC normalmente usa 4317; OTLP/HTTP normalmente usa 4318. O endpoint deve ser estável, interno e publicado por DNS/serviço ou balanceador privado. Para ambientes externos, usar entrada protegida por TLS e autenticação forte, preferencialmente através de gateway/API management ou rede privada.

Configurações típicas (valores ilustrativos; não são credenciais nem nomes universais):

- `OTEL_EXPORTER_OTLP_PROTOCOL=grpc` ou `http/protobuf`, conforme SDK e endpoint.
- `OTEL_EXPORTER_OTLP_ENDPOINT=`.
- `OTEL_SERVICE_NAME=`.
- `OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=prod,service.namespace=pagamentos`.

O suporte exato a variáveis, protocolo, headers e caminhos varia por SDK. A equipe deve publicar exemplos testados por linguagem e versão. Em HTTP, respeitar o formato de endpoint exigido pelo SDK; não anexar `/v1/traces` indiscriminadamente ao endpoint global.

### 5.3 Autenticação e autorização

OTLP não define um mecanismo único de autenticação corporativa. Aplicar controles na camada de transporte e no receptor:

1. **TLS/mTLS:** TLS protege confidencialidade e integridade. mTLS também autentica o cliente por certificado, quando infraestrutura de certificados e operação permitem.
2. **Bearer token/API key:** usar somente sobre TLS; injetar como header OTLP via configuração/secret. Rotacionar, limitar escopo e nunca registrar o valor.
3. **Identidade de workload:** quando suportada pela plataforma/gateway, preferir identidade de workload federada em vez de segredo estático.
4. **Rede:** endpoint privado, firewall/NetworkPolicy, allowlist por workload/ambiente e segmentação. Rede permitida não substitui autenticação.
5. **Autorização:** separar credenciais por ambiente/aplicação ou domínio conforme capacidade do receptor; revogar acesso no desligamento. Não presumir que o Collector padrão valida tokens por si só: autenticação exige extensão/componente e configuração compatíveis com a distribuição adotada.

A política deve especificar emissor/autoridade certificadora, validade e rotação, armazenamento de segredo, identidade autorizada, expiração, revogação, auditoria e procedimento de incidente. Não usar HTTP sem TLS fora de rede local explicitamente confiável e aprovada.

## 6. Collector: responsabilidades e operação

O Collector recebe por receivers, transforma/processa por processors e encaminha por exporters, conectados em pipelines por sinal. Componentes disponíveis variam conforme distribuição e build. Manter configuração como código, revisão, testes, versionamento e promoção entre ambientes.

### 6.1 Componentes recomendados

- **Receivers:** OTLP gRPC/HTTP para aplicações; outros receivers somente quando necessários e aprovados.
- **Processors:** `memory_limiter` para proteção de memória; `batch` para eficiência; `resource`/`attributes` para normalizar contexto; `filter` para excluir dados proibidos; `k8sattributes` quando necessário para enriquecer com metadados Kubernetes e devidamente configurado. Ordem importa: enriquecimento/normalização antes de filtros ou roteamento dependentes desses atributos; batch normalmente próximo da exportação.
- **Exporters:** destinos corporativos de traces, métricas e logs. Credenciais somente via secret store. Usar filas/retries com limites apropriados e observar risco de backpressure/disco.
- **Extensions/health:** health check, observabilidade interna e mecanismos de autenticação compatíveis. Proteger endpoints administrativos e de diagnóstico.

### 6.2 Disponibilidade, escala e resiliência

Executar gateway em múltiplas réplicas, com requests/limits baseados em teste de carga, autoscaling quando aplicável, probes, estratégia de atualização segura e interrupção controlada. Validar balanceamento para o protocolo e, se necessário, afinidade/estado. O Collector não deve ser tratado como fila durável por padrão: buffers em memória podem perder dados em falha. Persistência em fila/disco depende do exporter/distribuição e precisa de dimensionamento, proteção e teste.

Instrumentar o próprio Collector: taxa de recebimento/exportação, falhas, retries, filas, uso de CPU/memória, dados descartados e latência. Alertar sobre rejeições, exporter indisponível, fila saturada e ausência de telemetria. Definir retenção e limites no backend, não presumir que o Collector oferece armazenamento histórico.

### 6.3 Proteção de dados e custo

Adotar sampling de traces conforme criticidade e volume, preferindo decisão consistente no início da cadeia (head sampling) ou estratégia centralizada adequada ao desenho; tail sampling exige que spans de um trace cheguem ao mesmo estado/instância ou mecanismo de roteamento compatível. Não aplicar filtros que removam contexto de erro necessário à operação. Controlar cardinalidade de atributos, principalmente IDs únicos, URLs com parâmetros, e-mail, usuário, request/trace IDs em métricas. Trace ID e span ID são apropriados para correlação em traces/logs, mas não devem virar labels de métricas de alta cardinalidade.

## 7. Agrupamento por contexto e nível de erro

### 7.1 Contexto de serviço

Agrupar primeiro por `service.name`, ambiente, namespace/domínio e versão. Completar com dono/equipe e criticidade do catálogo corporativo. O mesmo serviço deve manter identidade estável nos ambientes, distinguindo ambiente por atributo. Evitar criar um nome de serviço por instância, pod ou versão efêmera.

### 7.2 Erros em traces

Marcar falha conforme semântica OpenTelemetry: status de span `ERROR` quando a operação falhou; preservar descrição curta e segura, tipo de exceção e atributos semânticos relevantes. Uma exceção registrada não implica automaticamente que todo span deva ser erro: distinguir falhas tratadas/esperadas de falhas que representam operação malsucedida. Usar status HTTP e convenções semânticas compatíveis com a versão do SDK. Não copiar stack trace ou mensagens com segredos/PII sem política explícita.

### 7.3 Níveis e severidade em logs

Usar severidade padronizada (`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`, quando suportadas) e definir mapeamento corporativo por linguagem. A severidade do log é distinta do status do span e do resultado de métrica. Definir regras comuns: erro técnico não tratado tende a `ERROR`; condição recuperável que exige atenção pode ser `WARN`; eventos esperados são `INFO`/`DEBUG`. A política deve documentar exceções de negócio para evitar alertas ruidosos.

### 7.4 Métricas e alertas

Não inferir nível de erro apenas de uma métrica genérica. Expor contadores de requisições por resultado (por exemplo, classe de status ou resultado controlado), latência e saturação, com labels limitadas. Definir SLI/SLO por serviço e alertas por impacto, taxa/duração e janela, associando alertas a equipe dona e runbook. Filtrar/agrupar erro por serviço, ambiente, operação, tipo e versão quando útil, mantendo limites de cardinalidade.

### 7.5 Correlação entre sinais

Propagar contexto W3C Trace Context (`traceparent` e, quando aplicável, `tracestate`) entre serviços. Incluir trace ID e span ID em logs correlacionáveis, sem substituir o contexto de trace. Para chamadas assíncronas, propagar contexto em headers/metadata da mensagem. Quando não houver propagação, documentar a fronteira e evitar alegar correlação automática. Garantir relógios sincronizados para análise temporal.

## 8. Diagrama Mermaid

```mermaid
flowchart LR
  subgraph K8S[Cluster Kubernetes]
    A[Aplicação com SDK ou auto-instrumentação]
    AG[Collector agente por nó ou sidecar]
    A -->|OTLP gRPC 4317 ou HTTP 4318| AG
  end
  subgraph LEGACY[Aplicações sem agente]
    B[Aplicação com SDK/exportador OTLP]
    C[Aplicação sem OTLP]
    D[Adaptador ou receiver compatível, se disponível]
    B -->|OTLP sobre TLS| G
    C -->|Protocolo suportado| D
    D -->|OTLP| G
  end
  AG -->|OTLP interno; TLS conforme zona| G[Collector gateway corporativo]
  G -->|Receivers, processors, exporters; políticas e limites| BE[Backends de traces, métricas e logs]
  SEC[Identidade, TLS/mTLS ou token, RBAC e política de rede] -.protege.-> AG
  SEC -.protege.-> G
  CAT[Catálogo: serviço, ambiente, dono e criticidade] -.contexto padronizado.-> A
  CAT -.enriquecimento/validação.-> G
```

## 9. Governança e responsabilidades

- **Gestão de TI / Arquitetura:** aprova padrões, classificação de dados, retenção, riscos, SLOs e exceções.
- **Plataforma/Infraestrutura:** opera Collectors, DNS/endpoint, certificados, identidade, rede, escalabilidade, atualização, dashboards de saúde e capacidade.
- **Desenvolvimento:** instrumenta e propaga contexto, configura nome/versão/ambiente, remove dados sensíveis, mantém testes e define semântica de erro.
- **PMO / donos de produto:** mantém inventário, responsáveis, criticidade, marcos e critérios de aceite; garante adesão no ciclo de entrega.
- **Segurança:** valida autenticação, autorização, segredos, exposição de rede, privacidade e resposta a incidentes.

## 10. Padrão de onboarding e critérios de aceite

Para cada serviço, registrar: nome e descrição; dono/equipe; linguagem/runtime/versão; ambiente e namespace; sinais necessários; endpoint e protocolo; identidade/autenticação; atributos de recurso; política de sampling; classificação de dados; limites de volume/cardinalidade; backend e retenção; runbook e alertas.

Aceite mínimo:

1. Telemetria chega ao Collector e backend esperado, com TLS/autenticação conforme classificação de rede.
2. `service.name`, ambiente, versão e proprietário são coerentes entre sinais e réplicas.
3. Trace distribuído preserva contexto entre serviços; logs correlacionáveis incluem trace/span ID quando aplicável.
4. Erros de operação são marcados e consultáveis sem confundir severidade de log com status de span.
5. Testes demonstram comportamento em indisponibilidade do Collector/backend, limites de memória e volume, sem bloquear indevidamente a aplicação.
6. Não há segredos/PII indevidos; cardinalidade e sampling foram revisados.
7. Equipe dona, dashboard, alertas, retenção e procedimento de suporte estão documentados.

## 11. Riscos, limites e decisões a registrar

- Auto-instrumentação varia por linguagem, runtime e versão; provar compatibilidade em homologação.
- OTLP garante um protocolo comum, não garante que todos os sinais, atributos ou recursos sejam suportados por cada SDK, Collector ou backend.
- Conversão de protocolo legado depende de receiver/exporter específico e pode perder semântica.
- Sem TLS/autenticação e controles de rede, endpoint OTLP pode permitir ingestão indevida ou exposição de dados.
- Sampling, filtragem e limites reduzem custo, mas podem remover evidência; devem ser explicitamente aprovados e monitorados.
- Falha do pipeline pode causar perda de telemetria; definir nível aceitável de perda e testar recuperação.
- Mudanças de convenções semânticas, versões e componentes precisam de compatibilidade e plano de atualização.

Toda exceção deve registrar motivo, responsável, risco aceito, prazo de revisão e plano de convergência ao padrão.

## 12. Glossário rápido

**Endpoint:** endereço de recepção da telemetria. 
**OTLP:** protocolo de exportação OpenTelemetry. 
**Collector:** componente que recebe, processa e exporta dados. 
**Trace:** percurso de uma operação distribuída; contém spans. 
**Span:** unidade de trabalho com duração e contexto. 
**Métrica:** medição agregável ao longo do tempo. 
**Log:** registro de evento. 
**Sampling:** seleção de traces a registrar/exportar. 
**Cardinalidade:** quantidade de combinações distintas de valores de atributos, relevante para custo e desempenho.

# Adapta
# Estratégia de Integração do OpenTelemetry

**Agent em Kubernetes × OTLP direto para aplicações sem agent**

| | |
|---|---|
| **Público-alvo** | Gestão de TI, Desenvolvedores, PMOs e Infraestrutura |
| **Elaboração** | Arquiteto DevOps |
| **Data** | 3 de dezembro de 2026 |
| **Classificação** | Uso interno |

---

## Sumário

1. [Visão geral da estratégia](#1-visão-geral-da-estratégia)
2. [Integração via agent em Kubernetes](#2-integração-via-agent-em-kubernetes)
3. [Integração via OTLP para aplicações sem agent](#3-integração-via-otlp-para-aplicações-sem-agent)
4. [Comparação entre as abordagens](#4-comparação-entre-as-abordagens)
5. [Detalhamento dos tópicos obrigatórios](#5-detalhamento-dos-tópicos-obrigatórios)
6. [Diagrama Mermaid da arquitetura](#6-diagrama-mermaid-da-arquitetura)
7. [Recomendações finais](#7-recomendações-finais)

---

## 1. Visão geral da estratégia

A organização adota **OpenTelemetry (OTel) como camada única de instrumentação e transporte**, com o Collector como ponto central de controle. A instrumentação (SDK, auto-instrumentação, eBPF) e o destino final (APM, tracing, logs, métricas) deixam de ser acoplados: o aplicativo só precisa falar **OTLP**, e o Collector decide enriquecimento, amostragem, roteamento e credenciais.

Para públicos não técnicos: pensem no Collector como o **"hub logístico"** da telemetria. O aplicativo apenas entrega o pacote no ponto mais próximo; o hub etiqueta, filtra, agrupa, descarta o que não interessa e encaminha para os destinos corretos. Isso evita que cada time resolva sozinho endereço, senha, formato e volume de dados.

A estratégia tem **duas rotas de entrada**, que convergem no mesmo Collector de gateway:

| Rota | Descrição |
|---|---|
| **A — Agent em Kubernetes** | Collector em DaemonSet ou sidecar + injeção de auto-instrumentação pelo OpenTelemetry Operator. Aplica-se a cargas no cluster, incluindo aplicações legadas que não podem ser alteradas. |
| **B — OTLP direto (sem agent)** | Nenhum componente local: o SDK da aplicação exporta OTLP por TLS. Aplica-se a serverless, PaaS gerenciado, VMs, appliances, mainframe, parceiros e ambientes com política que proíbe sidecar. |

### Princípios que valem para as duas rotas

1. **Contrato único:** OTLP (gRPC ou HTTP/protobuf) é o único protocolo aceito na borda. Protocolos legados (Zipkin, Jaeger) são convertidos no Collector e descontinuados.
2. **Contexto padronizado:** `service.name`, `service.namespace`, `deployment.environment` e `service.version` são obrigatórios em 100% dos sinais.
3. **Credenciais centralizadas:** chaves de backend existem apenas no Collector (ou em secret manager lido por ele), nunca no código da aplicação.
4. **Amostragem em duas camadas:** decisão probabilística no SDK (proteção de volume) e decisão por política no gateway (retenção de erros e outliers).
5. **Sem exposição pública de portas internas:** 4317/4318 nunca acessíveis fora do cluster; a única entrada externa é 443 com TLS e autenticação.

---

## 2. Integração via agent em Kubernetes

### 2.1 Arquitetura de referência

O padrão consolidado é de **dois níveis** de Collector:

- **Nível 1 — Agent (DaemonSet):** um pod por nó, recebe a telemetria dos pods daquele nó, coleta métricas de infraestrutura (kubelet, cadvisor, host) e logs de arquivo, e aplica o enriquecimento de contexto Kubernetes.
- **Nível 2 — Gateway (Deployment/StatefulSet):** poucas réplicas, recebe de todos os agents, aplica políticas globais (amostragem por tail, redaction de PII, roteamento multi-backend) e exporta para os destinos.
- **Sidecar** é usado apenas em casos específicos: isolamento multi-tenant rígido, aplicações que exigem `localhost` sem `hostPort`, ou times que precisam de configuração própria.

A instrumentação é injetada pelo **OpenTelemetry Operator**, via CRD `Instrumentation` (`opentelemetry.io/v1beta1`) e mutating webhook: o pod recebe um init container com o agente/SDK da linguagem, sem alteração da imagem da aplicação. Linguagens com suporte a auto-instrumentação incluem Java, Node.js, Python, .NET e, para Go, injeção via eBPF ou instrumentação manual. Aplicações nativas em OTel podem dispensar a injeção e exportar diretamente ao DaemonSet.

### 2.2 Cenários de uso

- Aplicações já no cluster que precisam de tracing sem retrabalho de código.
- Ambientes com exigência de enriquecimento automático (namespace, deployment, node, conta cloud).
- Necessidade de **tail sampling** — reter 100% dos erros e descartar volume saudável.
- Múltiplos backends simultâneos (APM comercial + storage próprio + SIEM).
- Aplicações legadas (Java antigo, .NET Framework em container, Apache/Nginx) sem acesso a build.

### 2.3 Vantagens

- Zero ou mínimo esforço de código por serviço.
- Contexto de infraestrutura padronizado e consistente — base para agrupamento confiável.
- Credenciais de backend concentradas no Collector, com rotação única.
- Buffer, retry e fila em disco absorvem indisponibilidade do backend.
- Mudança de destino, sampling ou redaction sem redeploy das aplicações.
- Coleta de sinais que a aplicação não gera (métricas de nó, eventos, logs de container).

### 2.4 Limitações

- Restrito a Kubernetes; não resolve serverless, VMs ou parceiros externos.
- O Operator é um componente crítico: falha de webhook impacta admissão de pods — exige réplicas, PDB e monitoração.
- Overhead de CPU/memória por nó e por sidecar (quando adotado).
- Suporte de auto-instrumentação varia por linguagem e versão de runtime.
- Exige RBAC ampliado para o Collector (leitura de pods, namespaces, nodes, replicasets).
- Aprovação de segurança necessária para containers com privilégios/eBPF.

---

## 3. Integração via OTLP para aplicações sem agent

### 3.1 Arquitetura de referência

A aplicação carrega o SDK OTel (ou instrumentação manual) e exporta OTLP diretamente para um **endpoint regional** — preferencialmente um Collector de gateway compartilhado, e não o backend final. O gateway continua sendo o ponto de normalização, autenticação de tenant, amostragem e roteamento. Quando o Collector não é viável, o endpoint do fornecedor é usado como exceção documentada.

### 3.2 Cenários de uso

- Funções serverless (AWS Lambda, Cloud Run, Azure Functions) com ciclo de vida curto.
- PaaS gerenciado e buildpacks sem controle de sidecar.
- VMs, Windows/IIS, appliances de fornecedor, mainframe e sistemas de parceiros.
- Ambientes com política que proíbe agentes no host ou containers privilegiados.
- Serviços em nuvens/regiões onde não há cluster gerenciado pela plataforma central.

### 3.3 Vantagens

- Cobertura universal: funciona onde não há Kubernetes nem permissão de instalação.
- Caminho curto e previsível: menos saltos, menor latência de exportação.
- Sem privilégios de cluster; onboarding rápido (uma variável de ambiente e um secret).
- Autonomia do time dono do serviço sobre a própria telemetria.
- Custo operacional baixo em cenários pequenos ou efêmeros.

### 3.4 Limitações

- **Sem enriquecimento automático:** o contexto depende inteiramente do que a aplicação declarar.
- Credencial de escrita distribuída para cada aplicação — superfície de risco maior, exige rotação e escopo por tenant.
- Sem tail sampling local: a decisão é head sampling por instância, ou agregada apenas se passar pelo gateway.
- Buffer, retry e fila vivem no processo da aplicação (memória disputada com o negócio).
- Deriva de configuração: cada deploy pode sobrescrever `service.name` ou ambiente.
- Risco de explosão de cardinalidade sem validação central.
- Em serverless, risco de perda de dados no congelamento da função — exige flush explícito.

---

## 4. Comparação entre as abordagens

| Critério | Agent em Kubernetes | OTLP direto (sem agent) |
|---|---|---|
| **Escopo** | Cargas no cluster | Serverless, PaaS, VMs, legado, parceiros |
| **Alteração na aplicação** | Nenhuma (injeção) ou mínima | Obrigatória (SDK/instrumentação) |
| **Endpoint** | `localhost:4317/4318` → agent → gateway | `https://otlp.<dominio>:443` (regional) |
| **Autenticação** | mTLS interno + NetworkPolicy; API key só no gateway | TLS + token/API key/OAuth2/SigV4 por aplicação |
| **Contexto (agrupamento)** | Automático (`k8sattributes` + `resourcedetection`) | Manual, via `OTEL_RESOURCE_ATTRIBUTES` |
| **Erro (agrupamento)** | Detectado e preservado com consistência; tail sampling garante 100% dos erros | Depende da correta instrumentação de status/exceção |
| **Amostragem** | Head (SDK) + tail (gateway) | Head (SDK); tail só se passar pelo gateway |
| **Resiliência** | Fila em disco, retry e buffer no Collector | Retry em memória no processo, limitado |
| **Credenciais** | Centralizadas, uma rotação | Distribuídas, N rotações |
| **Overhead** | CPU/memória por nó + salto de rede interno | Overhead no processo da aplicação |
| **Governança** | Alta (config versionada em CRD) | Média/baixa (config por deploy) |
| **Esforço de adoção** | Médio/alto (plataforma) | Baixo por serviço, alto em governança |
| **Melhor para** | Padronização em escala, redução de custo por amostragem | Cobertura de ambientes fora do cluster |

**Leitura de decisão:** não é uma escolha excludente. A arquitetura recomendada é **agent em Kubernetes como padrão** e **OTLP direto como via de exceção controlada**, ambas convergindo no mesmo gateway — assim o contrato de contexto, autenticação e amostragem permanece único.

---

## 5. Detalhamento dos tópicos obrigatórios

### 5.1 Endpoint

| Item | Agent em Kubernetes | OTLP direto |
|---|---|---|
| **Ponto de entrada na aplicação** | `http://localhost:4317` (gRPC) ou `http://localhost:4318` (HTTP/protobuf) — DaemonSet via `status.hostIP`, sidecar via `localhost` | Endpoint regional do gateway ou do fornecedor |
| **Salto interno** | `otel-agent.observability.svc.cluster.local:4317` (ou `hostPort` do nó) | Não se aplica |
| **Salto para o gateway** | `otel-gateway.observability.svc.cluster.local:4317` com mTLS | Já é o gateway |
| **Saída externa** | Somente do gateway: `443` + TLS | `443` + TLS, direto do ambiente de origem |
| **Formato** | gRPC (default) ou HTTP/protobuf | HTTP/protobuf preferencial; gRPC quando há HTTP/2 persistente |

Regras práticas:

- Um endpoint gRPC aponta para **4317**; um endpoint HTTP/protobuf aponta para **4318** e recebe os caminhos `/v1/traces`, `/v1/metrics`, `/v1/logs`. Um endpoint incompatível é aceito no start e falha apenas na exportação — valide em pipeline.
- **Nunca** publique 4317/4318 fora do cluster. A borda externa é 443.
- Em serverless, prefira **HTTP/protobuf**: evita problemas de conexão HTTP/2 de vida curta e reduz cold start.
- Use endpoints regionais para atender requisitos de residência de dados e reduzir latência/custo de egress.

### 5.2 Autenticação

**Agent em Kubernetes**

- **Interno:** mTLS entre aplicação/agent e agent/gateway (certificados gerenciados pelo Operator ou cert-manager) + `NetworkPolicy` restringindo a origem por namespace e label. Opcionalmente `bearertokenauth` com token de ServiceAccount.
- **RBAC:** ClusterRole para `k8sattributes` ler pods, namespaces, replicasets e nodes — privilégio mínimo, auditado.
- **Externo:** o gateway autentica no backend com API key/OAuth2 em header, armazenada em Secret ou External Secrets/Vault; rotação em um único ponto. Saída por NAT/proxy dedicado.
- **Resultado:** nenhuma credencial de backend circula nas aplicações.

**OTLP direto**

- TLS 1.2+ obrigatório, certificado válido, sem bypass de verificação.
- Token por tenant/domínio no header, injetado em runtime via secret manager — nunca em imagem, repositório ou variável versionada.
- Padrões conforme o destino: `Authorization: Bearer <token>`, header proprietário do fornecedor (`api-key`, `x-api-key`), **OAuth2 client credentials**, **AWS SigV4** (destinos AWS) ou identidade gerenciada (GCP/Azure).
- mTLS com certificado de cliente para parceiros externos.
- **Recomendação:** o token identifica o tenant e o gateway o converte em atributo de recurso (`tenant.id`), impedindo que a aplicação declare um tenant diferente do seu.

```bash
# Exemplo ilustrativo de configuração por ambiente (valores via secret manager)
OTEL_SERVICE_NAME=checkout-api
OTEL_RESOURCE_ATTRIBUTES=service.namespace=payments,deployment.environment=prod,service.version=2.14.0,tenant.id=acme
OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp.sa-east-1.example.com
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_COMPRESSION=gzip
OTEL_EXPORTER_OTLP_HEADERS=authorization=Bearer ${OTLP_TOKEN}
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

### 5.3 Agrupamento por Contexto e Nível de Erro

Este é o ponto que determina se o painel é útil ou ruidoso. O agrupamento depende de **contexto propagado** e de **semântica de erro consistente**.

**Contexto (dimensões de agrupamento)**

| Dimensão | Origem no agent | Origem no OTLP direto |
|---|---|---|
| Serviço | `service.name` (anotação ou `Instrumentation`) | `OTEL_SERVICE_NAME` |
| Domínio/squad | `service.namespace` | `OTEL_RESOURCE_ATTRIBUTES` |
| Ambiente | `deployment.environment` | `OTEL_RESOURCE_ATTRIBUTES` |
| Carga de trabalho | `k8s.namespace.name`, `k8s.deployment.name`, `k8s.pod.name`, `k8s.node.name` (k8sattributes) | Não disponível — usar `service.instance.id` e atributos próprios |
| Conta/região cloud | `resourcedetection` (`cloud.account.id`, `cloud.region`) | Declarado manualmente |
| Tenant | Inferido por namespace/label | Derivado do token no gateway |
| Operação | `http.route`, `rpc.method`, `db.operation` | Igual, se a instrumentação for correta |

**Propagação:** `traceparent`/`tracestate` (W3C) garantem a correlação ponta a ponta, inclusive na travessia entre cluster e ambientes sem agent. `baggage` deve ser usada com parcimônia — apenas para chaves de correlação de negócio de baixa cardinalidade (ex.: `tenant.id`, `journey.id`), nunca para dados pessoais.

**Nível de erro (semântica unificada)**

| Sinal | Campo canônico | Valores | Uso |
|---|---|---|---|
| Trace | `status.code` | `ERROR` / `UNSET` | Define falha do span |
| Trace | `exception.type`, `exception.message` | Ex.: `TimeoutException` | Base do agrupamento de causa |
| Trace | `http.response.status_code` | 4xx/5xx | Distingue erro de cliente e servidor |
| Trace | `rpc.grpc.status_code` | ≠ 0 | Falha em gRPC |
| Log | `severity_text` / `severity_number` | `ERROR`, `FATAL` | Correlação log↔trace |
| Métrica | `error.type` | Classe da exceção | Taxa de erro por operação |

**Regra de agrupamento recomendada:** agrupar por `service.namespace + service.name + deployment.environment + operação + error.type`, com `trace_id` como chave de detalhe. No agent, `k8sattributes` deve ser aplicado **antes** do tail sampling (o tail sampling reagrupa spans e perde contexto se executado antes). No OTLP direto, o gateway deve **validar e normalizar** atributos obrigatórios, rejeitando ou corrigindo (`transform`) nomes fora do padrão — caso contrário surgem "serviços fantasmas" e cardinalidade descontrolada.

### 5.4 OTLP

- **Transporte:** gRPC (HTTP/2, binário protobuf) ou HTTP/protobuf sobre TLS. OTLP/JSON existe, mas deve ser restrito a depuração — custo de serialização e volume muito maiores.
- **Sinais:** `/v1/traces`, `/v1/metrics`, `/v1/logs`, com semântica de **sucesso parcial**: o receptor pode aceitar parte do lote e devolver quais itens foram rejeitados, com motivo. Monitore esse retorno; ele indica violação de esquema ou limite.
- **Compressão:** gzip ou zstd, com ganho típico relevante em traces e logs.
- **Batching:** lotes entre alguns milhares de spans e limites configurados por `max_queue_size`, `scheduled_delay` e `max_export_batch_size`. Lotes grandes demais aumentam latência e risco de perda em OOM.
- **Retry:** backoff exponencial com jitter em `429`, `502`, `503`, `504`; **não** repetir `4xx` de esquema/autorização — falha permanente deve gerar alerta, não loop.
- **Compatibilidade:** o Collector aceita receptores legados (Zipkin, Jaeger, OpenCensus) e converte para OTLP, permitindo migração gradual sem quebrar aplicações antigas.

### 5.5 Collector

**Agent (DaemonSet) — responsabilidades:** receber OTLP local, enriquecer com `k8sattributes` e `resourcedetection`, coletar métricas de nó/container, aplicar `memory_limiter` e `batch`, encaminhar ao gateway.

```yaml
apiVersion: opentelemetry.io/v1beta1
kind: OpenTelemetryCollector
metadata:
  name: otel-agent
  namespace: observability
spec:
  mode: daemonset
  config:
    receivers:
      otlp:
        protocols:
          grpc: { endpoint: 0.0.0.0:4317 }
          http: { endpoint: 0.0.0.0:4318 }
    processors:
      memory_limiter: { check_interval: 1s, limit_percentage: 80, spike_limit_percentage: 20 }
      k8sattributes:
        extract:
          metadata: [k8s.namespace.name, k8s.pod.name, k8s.deployment.name, k8s.node.name]
      batch: {}
    exporters:
      otlp:
        endpoint: otel-gateway.observability.svc.cluster.local:4317
        tls: { insecure: false }
    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, k8sattributes, batch]
          exporters: [otlp]
        metrics:
          receivers: [otlp]
          processors: [memory_limiter, k8sattributes, batch]
          exporters: [otlp]
```

**Gateway — responsabilidades:** autenticar a origem, validar/normalizar atributos, remover PII (`transform`/`redaction`), aplicar tail sampling, rotear por sinal e tenant, exportar com credencial única.

```yaml
  config:
    receivers:
      otlp:
        protocols:
          grpc: { endpoint: 0.0.0.0:4317 }
          http: { endpoint: 0.0.0.0:4318 }
    processors:
      memory_limiter: { check_interval: 1s, limit_percentage: 75, spike_limit_percentage: 25 }
      tail_sampling:
        decision_wait: 15s
        num_traces: 100000
        policies:
          - name: todos-os-erros
            type: status_code
            status_code: { status_codes: [ERROR] }
          - name: latencia-alta
            type: latency
            latency: { threshold_ms: 1500 }
          - name: base
            type: probabilistic
            probabilistic: { sampling_percentage: 10 }
      batch: {}
    exporters:
      otlphttp:
        endpoint: https://otlp.backend.example.com
        headers: { x-api-key: "${env:BACKEND_API_KEY}" }
    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, tail_sampling, batch]
          exporters: [otlphttp]
```

**Três regras de operação do Collector**

1. **Tail sampling exige afinidade por `trace_id`:** todas as spans de uma trace devem chegar ao mesmo pod. Com mais de uma réplica, use um nível de roteamento (`loadbalancing` exporter com `routing_key: traceid`) ou gateway em StatefulSet com consistência por trace. Sem isso, a decisão de amostragem fica incorreta.
2. **`memory_limiter` sempre primeiro na pipeline**, com limite abaixo do request/limit do container; caso contrário, o OOMKill apaga a fila.
3. **Fila persistente no gateway** (`sending_queue` com `storage: file_storage`) para sobreviver a reinício e a indisponibilidade do backend.

---

## 6. Diagrama Mermaid da arquitetura

### 6.1 Visão consolidada

```mermaid
flowchart LR
    subgraph K8S["Cluster Kubernetes"]
        APP["Aplicações instrumentadas"]
        OPR["OpenTelemetry Operator<br/>Instrumentation CR"]
        AGT["Agent Collector<br/>DaemonSet por nó"]
        GW["Gateway Collector<br/>Deployment HA"]
        OPR -.->|"injeta SDK<br/>auto-instrumentação"| APP
        APP -->|"OTLP gRPC :4317<br/>localhost / hostIP"| AGT
        APP -.->|"OTLP gRPC :4317<br/>opcional"| GW
        AGT -->|"OTLP gRPC :4317<br/>mTLS + NetworkPolicy"| GW
    end
    subgraph EXT["Ambientes sem agent"]
        SRV["Serverless / PaaS / VM<br/>appliance / parceiro"]
    end
    SRV -->|"OTLP/HTTP :443<br/>TLS + token"| GW
    GW -->|"OTLP + API key"| BE1["Backend APM / Tracing"]
    GW -->|"OTLP"| BE2["Storage próprio / SIEM"]
```

### 6.2 Fluxo detalhado — agent em Kubernetes

```mermaid
sequenceDiagram
    participant U as Desenvolvedor / PMO
    participant O as OpenTelemetry Operator
    participant P as Pod da aplicação
    participant A as Agent DaemonSet
    participant G as Gateway Collector
    participant B as Backend
    U->>O: aplica Instrumentation CR + labels no Deployment
    O->>P: webhook injeta init container com SDK/agent
    P->>A: exporta OTLP gRPC :4317 (rede do nó)
    A->>A: k8sattributes + resourcedetection + memory_limiter
    A->>G: OTLP gRPC :4317 com mTLS
    G->>G: tail sampling (100% erros) + transform + roteamento
    G->>B: OTLP :443 + API key única
    B-->>G: sucesso parcial / erro de esquema
    G-->>A: backpressure e retry
```

### 6.3 Fluxo detalhado — OTLP direto sem agent

```mermaid
flowchart TD
    A["App serverless / VM / legado"] -->|"SDK OTLP/HTTP protobuf :443"| E["Endpoint regional<br/>/v1/traces · /v1/metrics · /v1/logs"]
    E --> T{"TLS válido?"}
    T -- não --> X["Rejeita conexão"]
    T -- sim --> H{"Token / API key válidos<br/>e tenant autorizado?"}
    H -- não --> R["401 / 403<br/>descarta + alerta de segurança"]
    H -- sim --> N["Pipeline do gateway:<br/>validação de atributos, normalização, redaction"]
    N --> S["Amostragem + roteamento por sinal e tenant"]
    S --> D1["Backend A"]
    S --> D2["Backend B"]
```

---

## 7. Recomendações finais

### Modelo alvo (híbrido, em três camadas)

1. **SDK/OTLP como contrato único** em toda aplicação, independentemente de onde ela roda.
2. **Agent em Kubernetes como padrão** para tudo que está no cluster — é onde o ganho de contexto, tail sampling e governança de credenciais é maior.
3. **Gateway compartilhado como única porta externa**, incluindo o tráfego OTLP direto. Nenhuma aplicação fala com o backend final, salvo exceção formalmente aprovada e registrada.

### Adoção em fases

- **Fase 0 — Fundação:** definir convenção de nomes (`service.namespace` = domínio, `service.name` = serviço), catálogo de serviços, políticas de retenção e orçamento de cardinalidade. Sem isso, nenhuma das rotas escala.
- **Fase 1 — Kubernetes:** Operator + DaemonSet + gateway; instrumentar 2 a 3 serviços piloto por linguagem predominante; medir overhead e taxa de descarte.
- **Fase 2 — Superfície externa:** habilitar OTLP direto para serverless e VMs, com token por tenant, validação de atributos no gateway e alerta de serviço desconhecido.
- **Fase 3 — Otimização:** tail sampling (100% erros, 100% latência acima do SLO, 5–10% de base), redaction de PII, roteamento multi-backend e FinOps de telemetria.

### Decisão rápida por cenário

- Aplicação no cluster, sem restrição de sidecar → **agent**.
- Aplicação no cluster, mas time exige configuração própria → **sidecar**.
- Serverless, PaaS, VM, appliance, parceiro → **OTLP direto** via gateway.
- Legado sem build disponível → **agent com auto-instrumentação**; se não houver container, **OTLP via proxy dedicado**.
- Necessidade de reter 100% dos erros → **obrigatoriamente agent + gateway com tail sampling**.

### Anti-padrões a proibir explicitamente

- Expor 4317/4318 na internet, mesmo com firewall.
- Chave de escrita do backend embutida em imagem, repositório ou variável versionada.
- OTLP/JSON em produção.
- Collector sem `memory_limiter` e sem fila persistente.
- `service.name` ausente ou divergente entre deploys do mesmo serviço.
- Tail sampling em gateway com múltiplas réplicas sem roteamento por `trace_id`.
- Enviar dados pessoais em `baggage` ou em nome de span.

### Dimensionamento e operação

- Trate os números de CPU/memória como **ponto de partida para benchmark**, não como valor final: agentes costumam operar na faixa de centenas de milicores por nó, e o gateway deve ser dimensionado por eventos/segundo medidos em carga real, com escala horizontal e HPA por CPU e por utilização de fila.
- Monitore o pipeline como um serviço: taxa de spans recebidos, aceitos, descartados e com falha de exportação; utilização da fila; latência de exportação; erros 401/403 e de esquema. Um pipeline silencioso não é um pipeline saudável.
- Defina SLI de telemetria: **≥ 99% dos spans gerados devem chegar ao backend**, com 100% dos spans de erro preservados. Sem esse indicador, a decisão de redução de custo fica cega.

### Encerramento objetivo

Para a maior parte das organizações, o caminho de menor risco é **agent em Kubernetes como padrão e OTLP direto como exceção governada**, com um único gateway aplicando contexto, autenticação, amostragem e roteamento. Isso entrega cobertura total sem abrir mão de consistência — e permite evoluir a estratégia de custo e de destinos sem tocar nas aplicações.

---
