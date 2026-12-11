# Sizing / Capacity Plan

## Engenharia de Software
Em Engenharia de Software e Arquitetura de Sistemas, o termo mais direto e abrangente para esse processo é **Dimensionamento** (*Capacity Planning* ou *Sizing*).

Dependendo do foco exato da análise, profissionais e arquitetos também usam termos relacionados que complementam ou refinam o conceito:

* ***Capacity Planning* (Planejamento de Capacidade):** o termo mais comum em engenharia e operações para projetar recursos computacionais (requisições por segundo/minuto, banda, CPU, memória, banco de dados, limites de API) com base na quantidade de usuários, padrões de uso e crescimento futuro.
* ***Sizing* (Dimensionamento):** muito usado em projetos e infraestrutura para calcular o tamanho adequado dos recursos ou cotas de consumo para atender a uma carga esperada sem desperdício nem gargalo.
* ***Workload Modeling* (Modelagem de Carga de Trabalho):** foca em traduzir o comportamento dos usuários (telas, ações, navegação no back-end, chamadas a integrações, picos) em números concretos de requisições e operações.
* ***Throughput / Request Rate Estimation* (Estimativa de Vazão / Taxa de Requisições):** refere-se especificamente à estimativa do volume de tráfego (como *RPS* — requisições por segundo — ou *RPM* — requisições por minuto) que o sistema e suas integrações precisarão suportar.
* ***Quota / Rate Limit Estimation* (Estimativa de Cotas e Limites de Taxa):** quando o foco principal é verificar se o consumo das APIs externas (como as até 5 integrações do seu cenário) cabe nos planos, limites por minuto/dia ou custos de terceiros.

Na prática, quando você parte de **5 usuários** e **navegação do back-end acionando até 5 integrações** para estimar requisições e consumo de recursos, você está fazendo um ***Workload Modeling*** dentro de um ***Capacity Planning*** (ou *sizing* de API/integrações).

## Exemplo

### Prompt
Efetuar o levantamento de requisições de uma API, para um sistema com 5 usuários, onde as invocações das APIs podem chegar a 5 integrações, conforme a navegação do Back-end.  
O sistema é para gestão de Plano de Exportação.

### Gemini
Para estimar as requisições de API de um sistema de **Gestão de Plano de Exportação** com **5 usuários ativos** e até **5 integrações** acionadas pela navegação do Back-end, o cálculo depende de três fatores principais: o **perfil de uso** dos usuários, o **multiplicador de integrações** por ação no back-end e o **padrão de navegação** (telas, consultas, lotes e *webhooks*/*polling*).

Como alguns parâmetros ainda não foram informados, apresento abaixo um **modelo paramétrico** e uma **estimativa de referência (cenário típico de comércio exterior/exportação)**, cobrindo o fluxo de navegação do back-end e as chamadas às integrações.

---

### 1. Premissas do Cenário de Referência

Em um sistema de Plano de Exportação (ex.: acompanhamento de metas de exportação, embarques, faturas, NCMs, câmbio, órgãos anuentes ou ERP/CRM), 5 usuários costumam operar de forma intermitente durante o horário comercial (ex.: 8 horas/dia, 22 dias/mês):

* **Usuários simultâneos/ativos:** 5 usuários.
* **Jornada de trabalho:** 8 h/dia × 22 dias úteis = **176 h/mês**.
* **Ações de usuário (cliques, buscas, salvamentos, aprovações):**
* **Cenário Conservador (leitura/consulta):** ~15 ações/hora por usuário.
* **Cenário Moderado (operação normal de plano de exportação):** ~30 ações/hora por usuário.
* **Cenário Intenso (fechamento de metas, cargas de dados, revisões):** ~60 ações/hora por usuário.


* **Fator de navegação do Back-end:** cada ação do usuário no front-end pode gerar **1 a 3 chamadas internas** no back-end (ex.: carregar plano + itens/metas + status de integração).
* **Invocações de integrações (até 5 integrações):** nem toda rota chama todas as 5 integrações; o back-end costuma orquestrar chamadas síncronas (ex.: consulta de câmbio, validação de NCM/cadastro, status de embarque no ERP) e/ou assíncronas (filas, *webhooks*, sincronização de plano).

---

### 2. Levantamento Estimado por Camada (Cenário Moderado)

Considerando **5 usuários × 30 ações/h** = **150 ações de usuário/hora** (1.200/dia | 26.400/mês):

| Camada / Fluxo | Multiplicador médio por ação | Req. / Hora | Req. / Dia (8h) | Req. / Mês (22d) | Observações na navegação do Back-end |
| --- | --- | --- | --- | --- | --- |
| **1. API Core (Navegação & CRUD)** | ~2,0 req/ação | 300 | 2.400 | 52.800 | Listagem de planos, detalhes de metas, filtros, criação/edição e paginação. |
| **2. Integrações Externas (até 5)** | ~1,5 invocações/ação *(média entre rotas)* | 225 | 1.800 | 39.600 | Distribuídas entre as 5 integrações (ex.: ERP, câmbio/finanças, logística/embarque, cadastro/compliance, BI/notificações). |
| **3. Rotinas de Sincronização / *Polling* / *Webhooks*** | Fixo / eventos de fundo | ~60 | 480 | 10.560 | Atualizações de status, retentativas (*retries*) e callbacks das integrações. |
| **Total Estimado (Moderado)** | — | **~585 req/h** | **~4.680 req/dia** | **~102.960 req/mês** | Pico pontual estimado: **15 a 40 req/min** (0,25 a 0,67 req/s). |

---

### 3. Comparativo entre Cenários (5 Usuários + Até 5 Integrações)

| Cenário | Ritmo por usuário | Req. / Hora (Total) | Req. / Dia (8h) | Req. / Mês (22d) | Pico Estimado (RPM) |
| --- | --- | --- | --- | --- | --- |
| **Conservador** | 15 ações/h | ~270 | ~2.160 | ~47.520 | ~10–18 RPM |
| **Moderado** | 30 ações/h | ~585 | ~4.680 | ~102.960 | ~15–40 RPM |
| **Intenso** | 60 ações/h | ~1.140 | ~9.120 | ~200.640 | ~30–80 RPM |

*(Caso o back-end invoque **todas as 5 integrações em 100% das ações** sem cache, o volume de integrações sobe para até **750 chamadas/hora** no cenário moderado — **165.000/mês** só de integrações —, o que reforça a importância de **cache** e **execução assíncrona**).*

---

### 4. Pontos Críticos para Refinar o Levantamento na Arquitetura

1. **Mapeamento Rota → Integração:** levantar quais endpoints do back-end disparam quais das 5 integrações (1 para 1, *fan-out* paralelo ou condicional por regra de negócio).
2. **Síncrono vs. Assíncrono:** chamadas síncronas impactam diretamente a latência percebida pelos 5 usuários; integrações lentas ou em lote devem ir para fila/worker com política de *retry* (evitando tempestade de requisições).
3. **Cache e *Rate Limit* das 5 APIs:** dados pouco voláteis (ex.: tabelas auxiliares, câmbio intradiário, cadastros base) podem ter cache para não esgotar cotas ou *rate limits* das APIs externas.
4. **Picos de Uso:** fechamento mensal/trimestral de plano de exportação concentra muitas requisições em poucas horas, exigindo dimensionar picos (RPM) além da média mensal.

---
