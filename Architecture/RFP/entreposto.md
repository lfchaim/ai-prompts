# Entreposto

## Google - Modo IA

Atue como um especialista sênior em compras de TI (IT Procurement) e arquitetura de soluções corporativas. 

Crie um questionário estruturado de RFP (Request for Proposal) para avaliar e selecionar um fornecedor de software SaaS.

### Contexto do Projeto:
- **Tipo de software/categoria:** [Ex: CRM, ERP, Gestão de Projetos, RH, Atendimento ao Cliente]
- **Setor da minha empresa:** [Ex: Varejo, Saúde, Financeiro, Indústria]
- **Número estimado de usuários:** [Ex: 150 usuários ativos]
- **Principais problemas a resolver:** [Ex: Falta de integração entre vendas e marketing, relatórios manuais, baixa visibilidade de dados]
- **Sistemas atuais que precisam de integração:** [Ex: SAP, Salesforce, Slack, Active Directory]
- **Requisitos regulatórios/segurança obrigatórios:** [Ex: LGPD, ISO 27001, SOC 2 Tipo II, SSO/SAML]

### Estrutura desejada para o questionário:
Divida o questionário em seções claras, utilizando perguntas diretas que exijam respostas objetivas (Sim/Não/Parcialmente) acompanhadas de campo para detalhamento técnico:

1. **Visão Geral do Fornecedor e Produto** (maturidade da empresa, roadmap, clientes similares no Brasil/global).
2. **Requisitos Funcionais** (baseados nos problemas descritos acima, divididos entre "Obrigatórios" e "Desejáveis").
3. **Arquitetura, Integrações e APIs** (disponibilidade de APIs REST/Webhooks, conectores nativos, limites de requisições).
4. **Segurança da Informação e Privacidade (LGPD)** (criptografia em trânsito e repouso, certificações, controle de acesso/RBAC, localização dos servidores, plano de resposta a incidentes).
5. **Disponibilidade, SLA e Suporte** (uptime garantido, canais de suporte, atendimento em português, tempo de resposta por severidade).
6. **Implantação, Migração e Treinamento** (cronograma típico, metodologia de onboarding, suporte na migração de dados legados, materiais de capacitação).
7. **Modelo Comercial e Licenciamento** (estrutura de preços por usuário/uso, custos ocultos de implantação/suporte, regras de reajuste, políticas de cancelamento e exportação de dados).

Ao final, inclua também uma **sugestão de matriz de pontuação (pesos por seção)** para ajudar nossa equipe a avaliar e comparar as propostas de forma imparcial.

## Prompt
Categoria do software: Entreposto
Porte da empresa: Segunda maior fabricante de motos do Brasil
Requisitos: Gestão de Entreposto, com armazenamento de motos produzidas
Integrações: SAP, Oracle ERP e MES proprietário

## Google - Modo IA
Aqui está o questionário de RFP personalizado para a seleção de uma solução SaaS de Gestão de Entreposto (WMS/YMS voltado para veículos acabados), estruturado para a escala e a complexidade da segunda maior fabricante de motos do Brasil.
Recomendo estruturar a resposta do fornecedor em formato de planilha (Sim / Não / Parcialmente + Justificativa Técnica) para facilitar a pontuação.

1. Visão Geral do Fornecedor e Maturidade

- 1.1. O fornecedor possui clientes ativos no setor automotivo, de duas rodas ou de bens duráveis de alto valor agregado que operam em regime de entreposto/armazém alfandegado ou pátio de veículos acabados? Cite casos de referência.
- 1.2. Qual é o volume máximo de unidades (veículos/motos) e movimentações diárias que a plataforma suporta em ambientes produtivos atuais?
- 1.3. O sistema é nativamente SaaS (multi-tenant ou single-tenant em nuvem) e possui atualizações contínuas sem interrupção da operação de pátio/fábrica?
- 1.4. Qual é o roadmap de evolução do produto para os próximos 12 a 24 meses (ex: uso de IoT, visão computacional, RFID para rastreamento de pátio)?

2. Requisitos Funcionais: Gestão de Entreposto e Motos Produzidas

- 2.1. Rastreabilidade Unitária (Chassi/VIN): O sistema gerencia o estoque de motos acabadas utilizando o número do chassi (VIN) como identificador único, rastreando histórico completo desde a entrada até a expedição?
- 2.2. Gestão de Endereçamento e Pátio (Yard/Warehouse): A plataforma permite mapear bolsões, ruas, vagas cobertas/descobertas e zonas específicas (ex: quarentena, retrabalho, exportação, mercado interno) com regras dinâmicas de alocação?
- 2.3. Regimes Aduaneiros e Fiscais (Entreposto): O software controla saldos e prazos de permanência sob regimes especiais (ex: Entreposto Aduaneiro, Zona Franca de Manaus/ZFM, Drawback, armazém geral), bloqueando automaticamente movimentações fora de conformidade?
- 2.4. Recebimento da Linha de Produção: O sistema suporta o recebimento automatizado vindo da fábrica (via leitura de código de barras, QR Code ou RFID), registrando modelo, cor, ano/modelo e status de qualidade?
- 2.5. Checklist de Qualidade e Avarias: Existe módulo nativo (via coletor/app mobile) para inspeção de entrada, armazenagem e embarque, permitindo registro fotográfico de avarias e bloqueio imediato do chassi?
- 2.6. Gestão de Manutenção Preventiva em Pátio: O sistema gera ordens de serviço automáticas baseadas em tempo de permanência (ex: recarga de bateria, calibragem de pneus, partida periódica para motos estocadas por longos períodos)?
- 2.7. Formação de Cargas e Expedição (Outbound): A plataforma otimiza a montagem de cargas para caminhões cegonha ou contêineres (considerando cubagem/peso por modelo de moto) e controla a fila de docas e check-out de portaria?
- 2.8. Inventário Cíclico e Geral: O sistema suporta inventários rotativos por bolsão/modelo sem necessidade de paralisar as operações de recebimento ou expedição do entreposto?

3. Arquitetura e Integrações (SAP, Oracle ERP e MES)

- 3.1. Integração com SAP e Oracle ERP: O sistema possui conectores nativos, certificações ou aceleradores comprovados para integração bidirecional com SAP (S/4HANA ou ECC) e Oracle ERP (Cloud ou EBS)?
- 3.2. Escopo Fiscal e Contábil: Como o sistema sincroniza ordens de transferência, notas fiscais de remessa/retorno de entreposto, bloqueios de estoque e baixas de expedição com o SAP e o Oracle?
- 3.3. Integração com MES Proprietário: A plataforma oferece APIs RESTful, Webhooks ou mensageria (Kafka/RabbitMQ) de baixa latência para receber apontamentos de produção do MES proprietário em tempo real?
- 3.4. Contingência Offline: Caso haja queda de link de internet ou indisponibilidade temporária do SAP/Oracle/MES, o sistema continua operando no pátio (recebimento/movimentação) e sincroniza as filas automaticamente após o restabelecimento?
- 3.5. Dispositivos de Chão de Pátio: A interface mobile é compatível com coletores de dados industriais (ex: Zebra, Honeywell) rodando Android, leitores RFID e tablets?

4. Segurança da Informação e Conformidade (LGPD)

- 4.1. O fornecedor possui certificações vigentes como ISO 27001 e/ou SOC 2 Tipo II?
- 4.2. Todos os dados são criptografados em trânsito (TLS 1.2+) e em repouso (AES-256)?
- 4.3. A plataforma suporta autenticação via Single Sign-On (SSO) utilizando SAML 2.0 ou OAuth 2.0 / OpenID Connect (integração com Azure AD / Entra ID)?
- 4.4. Existe controle de acesso granular baseado em papéis (RBAC) e trilha de auditoria (logs imutáveis) registrando quem movimentou, bloqueou ou alterou o status de cada chassi?
- 4.5. Onde estão hospedados os servidores (região Brasil/São Paulo disponível?) e como o fornecedor garante conformidade integral com a LGPD?

5. Disponibilidade, SLA e Suporte Operacional

- 5.1. Qual é o SLA de disponibilidade mensal garantido em contrato (ex: 99,9%) e qual é o histórico real de uptime nos últimos 12 meses?
- 5.2. O fornecedor oferece suporte técnico 24x7 em português para incidentes críticos (Severidade 1) que paralisem o recebimento da fábrica ou o faturamento/expedição?
- 5.3. Quais são os tempos máximos de resposta (SLA de atendimento) e de contorno/solução por nível de severidade?
- 5.4. Qual é o RPO (Recovery Point Objective) e o RTO (Recovery Time Objective) garantidos no plano de continuidade de negócios e recuperação de desastres (DRP)?

6. Implantação, Migração e Treinamento

- 6.1. Qual é o prazo estimado de implantação end-to-end, considerando o desenho de processos, integrações (SAP, Oracle, MES) e testes integrados?
- 6.2. Como é conduzida a migração do saldo inicial de motos em estoque (carga de chassis, localização atual e status fiscal) sem perda de rastreabilidade?
- 6.3. O fornecedor disponibiliza ambientes dedicados para Desenvolvimento, Homologação/QA (para testes de integração com SAP/Oracle/MES) e Produção?
- 6.4. Qual é o modelo de treinamento oferecido para usuários-chave (key users), operadores de pátio e equipe interna de TI?

7. Modelo Comercial e Licenciamento

- 7.1. Qual é a métrica de licenciamento SaaS (ex: por usuário nomeado, usuário simultâneo, volume de chassis movimentados/mês ou por site/entreposto)?
- 7.2. Quais custos adicionais existem além da assinatura (setup/implantação, desenvolvimento de conectores para o MES proprietário, ambientes extras de QA, armazenamento de dados)?
- 7.3. Como funciona a precificação em caso de sazonalidade (picos de produção e aumento temporário de estoque no entreposto)?
- 7.4. Qual é o índice de reajuste anual previsto em contrato e quais são as condições e prazos para extração completa da base de dados em caso de encerramento contratual?

Sugestão de Matriz de Pontuação (Avaliação)


Categoria	Peso Sugerido	Foco Principal da Avaliação  
Requisitos Funcionais (Entreposto & Motos)	35%	Controle por chassi, regras fiscais/entreposto e operação de pátio  
Arquitetura e Integrações	25%	Robustez das APIs para SAP, Oracle ERP e MES proprietário  
Modelo Comercial (TCO 3 a 5 anos)	15%	Previsibilidade de custos e escalabilidade na sazonalidade  
Disponibilidade, SLA e Suporte	10%	Suporte 24x7 em português e resiliência operacional  
Segurança e Compliance	10%	Certificações, SSO e auditoria de movimentações  
Implantação e Maturidade	5%	Experiência no setor automotivo/duas rodas e prazo de go-live  

Se quiser aprofundar algum ponto antes de enviar a RFP aos fornecedores, posso:  
- Transformar este questionário em um modelo de planilha estruturada (com colunas de ID, Criticidade e Pontuação)  
- Detalhar cenários de teste (PoC) para validar as integrações com SAP, Oracle e MES  
- Criar um checklist de critérios eliminatórios (Must-Have)  

## Prompt
Transformar este questionário em um modelo de planilha estruturada (com colunas de ID, Criticidade e Pontuação)   

## Google - Modo IA
Aqui está o questionário estruturado em formato de tabela, pronto para você copiar e colar diretamente no Excel ou Google Sheets.
Para facilitar a avaliação técnica, incluí uma escala padrão de pontuação (0 a 5) e a classificação de Criticidade adequada ao porte e às integrações da operação.

Critérios de Pontuação Sugeridos (para aba de instruções da planilha)

• 5 (Atende Totalmente): Funcionalidade nativa, pronta para uso sem customização.
• 3 (Atende Parcialmente): Requer configuração avançada, customização leve ou parceiro homologado.
• 1 (Em Roadmap): Não existe hoje, mas tem entrega garantida em contrato em até 6 meses.
• 0 (Não Atende): Não possui e não há previsão (se for item Obrigatório, desclassifica o fornecedor).

Tabela Estruturada de RFP — Gestão de Entreposto (SaaS)


ID	Categoria	Pergunta / Requisito	Criticidade	Resposta (Sim / Não / Parcial)	Detalhamento Técnico do Fornecedor	Pontuação (0 a 5)
1.1	Visão Geral	O fornecedor possui clientes ativos no setor automotivo, de duas rodas ou bens duráveis que operam em regime de entreposto ou pátio de veículos acabados? Cite referências.	Desejável			
1.2	Visão Geral	Qual é o volume máximo de unidades (veículos/motos) e movimentações diárias que a plataforma suporta em ambientes produtivos atuais?	Obrigatório			
1.3	Visão Geral	O sistema é nativamente SaaS e possui atualizações contínuas sem interrupção da operação de pátio/fábrica?	Obrigatório			
1.4	Visão Geral	Qual é o roadmap de evolução do produto para os próximos 12 a 24 meses (ex: IoT, visão computacional, RFID)?	Informativo			
2.1	Requisitos Funcionais	O sistema gerencia o estoque de motos acabadas utilizando o número do chassi (VIN) como identificador único, rastreando histórico completo desde a entrada até a expedição?	Obrigatório			
2.2	Requisitos Funcionais	A plataforma permite mapear bolsões, ruas, vagas cobertas/descobertas e zonas específicas (quarentena, retrabalho, exportação, mercado interno) com regras dinâmicas de alocação?	Obrigatório			
2.3	Requisitos Funcionais	O software controla saldos e prazos de permanência sob regimes especiais (Entreposto Aduaneiro, ZFM, Drawback), bloqueando movimentações fora de conformidade?	Obrigatório			
2.4	Requisitos Funcionais	O sistema suporta o recebimento automatizado vindo da linha de produção (código de barras, QR Code ou RFID), registrando modelo, cor, ano/modelo e status de qualidade?	Obrigatório			
2.5	Requisitos Funcionais	Existe módulo nativo (coletor/app mobile) para inspeção de entrada, armazenagem e embarque, permitindo registro fotográfico de avarias e bloqueio imediato do chassi?	Obrigatório			
2.6	Requisitos Funcionais	O sistema gera ordens de serviço automáticas baseadas em tempo de permanência (ex: recarga de bateria, calibragem de pneus, partida periódica para motos estocadas)?	Desejável			
2.7	Requisitos Funcionais	A plataforma otimiza a montagem de cargas para caminhões cegonha ou contêineres (cubagem/peso por modelo) e controla a fila de docas e check-out de portaria?	Obrigatório			
2.8	Requisitos Funcionais	O sistema suporta inventários rotativos por bolsão/modelo sem necessidade de paralisar as operações de recebimento ou expedição do entreposto?	Obrigatório			
3.1	Arquitetura e Integrações	O sistema possui conectores nativos, certificações ou aceleradores comprovados para integração bidirecional com SAP (S/4HANA ou ECC) e Oracle ERP (Cloud ou EBS)?	Obrigatório			
3.2	Arquitetura e Integrações	Como o sistema sincroniza ordens de transferência, notas fiscais de remessa/retorno de entreposto, bloqueios de estoque e baixas de expedição com SAP e Oracle?	Obrigatório			
3.3	Arquitetura e Integrações	A plataforma oferece APIs RESTful, Webhooks ou mensageria (Kafka/RabbitMQ) de baixa latência para receber apontamentos de produção do MES proprietário em tempo real?	Obrigatório			
3.4	Arquitetura e Integrações	Caso haja queda de internet ou indisponibilidade temporária do SAP/Oracle/MES, o sistema continua operando no pátio offline e sincroniza as filas automaticamente depois?	Obrigatório			
3.5	Arquitetura e Integrações	A interface mobile é compatível com coletores de dados industriais (ex: Zebra, Honeywell) rodando Android, leitores RFID e tablets?	Obrigatório			
4.1	Segurança e LGPD	O fornecedor possui certificações vigentes como ISO 27001 e/ou SOC 2 Tipo II?	Obrigatório			
4.2	Segurança e LGPD	Todos os dados são criptografados em trânsito (TLS 1.2+) e em repouso (AES-256)?	Obrigatório			
4.3	Segurança e LGPD	A plataforma suporta autenticação via Single Sign-On (SSO) utilizando SAML 2.0 ou OAuth 2.0 / OpenID Connect (integração com Azure AD / Entra ID)?	Obrigatório			
4.4	Segurança e LGPD	Existe controle de acesso granular baseado em papéis (RBAC) e trilha de auditoria (logs imutáveis) registrando quem movimentou, bloqueou ou alterou o status de cada chassi?	Obrigatório			
4.5	Segurança e LGPD	Onde estão hospedados os servidores (região Brasil/São Paulo disponível?) e como o fornecedor garante conformidade integral com a LGPD?	Obrigatório			
5.1	SLA e Suporte	Qual é o SLA de disponibilidade mensal garantido em contrato (ex: 99,9%) e qual é o histórico real de uptime nos últimos 12 meses?	Obrigatório			
5.2	SLA e Suporte	O fornecedor oferece suporte técnico 24x7 em português para incidentes críticos (Severidade 1) que paralisem o recebimento da fábrica ou a expedição?	Obrigatório			
5.3	SLA e Suporte	Quais são os tempos máximos de resposta (SLA de atendimento) e de contorno/solução por nível de severidade?	Obrigatório			
5.4	SLA e Suporte	Qual é o RPO (Recovery Point Objective) e o RTO (Recovery Time Objective) garantidos no plano de recuperação de desastres (DRP)?	Obrigatório			
6.1	Implantação e Migração	Qual é o prazo estimado de implantação end-to-end, considerando o desenho de processos, integrações (SAP, Oracle, MES) e testes integrados?	Informativo			
6.2	Implantação e Migração	Como é conduzida a migração do saldo inicial de motos em estoque (carga de chassis, localização atual e status fiscal) sem perda de rastreabilidade?	Obrigatório			
6.3	Implantação e Migração	O fornecedor disponibiliza ambientes dedicados para Desenvolvimento, Homologação/QA (para testes de integração com SAP/Oracle/MES) e Produção?	Obrigatório			
6.4	Implantação e Migração	Qual é o modelo de treinamento oferecido para usuários-chave (key users), operadores de pátio e equipe interna de TI?	Desejável			
7.1	Modelo Comercial	Qual é a métrica de licenciamento SaaS (por usuário nomeado, usuário simultâneo, volume de chassis movimentados/mês ou por site/entreposto)?	Informativo			
7.2	Modelo Comercial	Quais custos adicionais existem além da assinatura (setup/implantação, conectores para o MES proprietário, ambientes extras de QA, armazenamento de dados)?	Informativo			
7.3	Modelo Comercial	Como funciona a precificação em caso de sazonalidade (picos de produção e aumento temporário de estoque no entreposto)?	Desejável			
7.4	Modelo Comercial	Qual é o índice de reajuste anual previsto em contrato e quais são as condições e prazos para extração completa da base de dados em caso de encerramento?	Obrigatório			


Dica para montagem no Excel / Google Sheets:

1. Crie uma coluna adicional chamada Pontuação Ponderada multiplicando a nota dada (0 a 5) pelo peso da categoria (ex: =G2*0,35 para Requisitos Funcionais).
2. Use Formatação Condicional na coluna Criticidade para destacar os itens Obrigatórios e sinalizar automaticamente caso algum fornecedor receba nota 0 neles.
Se precisar de apoio na próxima etapa, posso:
Gerar este conteúdo em um arquivo CSV ou Excel (.xlsx) pronto para downloadDetalhar os cenários de teste (PoC) para validar as integrações com SAP, Oracle e MESCriar um roteiro de perguntas para a demonstração (Demo) dos fornecedores finalistas


## Prompt
Detalhar os cenários de teste (PoC) para validar as integrações com SAP, Oracle e MES

## Google - Modo IA
Aqui está um roteiro estruturado de cenários de Prova de Conceito (PoC) focado nas integrações críticas da operação (MES proprietário, SAP e Oracle ERP), desenhado para validar se a plataforma SaaS suporta o ritmo de produção e as exigências fiscais de uma grande fabricante de motos.
O ideal é exigir que os fornecedores finalistas executem esses cenários em ambiente de homologação/sandbox com dados simulados reais (ex: lote de 50 a 100 chassis).

1. Cenários de Integração com o MES Proprietário (Chão de Fábrica)


ID	Cenário de Teste	Fluxo Esperado (Passo a Passo)	Critério de Sucesso (O que validar)
POC-MES-01	Apontamento de Fim de Linha (Inbound)	1. O MES envia o evento de "Moto Concluída" (Chassi/VIN, Modelo, Cor, Ano/Modelo, Lote).
2. O SaaS recebe o payload via API/Mensageria e cria a expectativa de recebimento.
3. O operador bipa o chassi na entrada do entreposto.	Latência inferior a 3 segundos entre o disparo do MES e a disponibilidade do chassi no coletor do pátio.
POC-MES-02	Bloqueio de Qualidade na Origem	1. O MES envia um chassi com flag de "Inspeção Pendente" ou "Retrabalho".
2. O operador tenta endereçar a moto em uma vaga de expedição (mercado interno).	O sistema deve bloquear o endereçamento em área de expedição e direcionar obrigatoriamente para a zona de Quarentena/Retrabalho.
POC-MES-03	Estorno / Cancelamento de Produção	1. O MES cancela um apontamento de produção já enviado (erro de leitura na linha).
2. O SaaS recebe a mensagem de estorno.	O chassi deve ser inativado ou bloqueado automaticamente no entreposto, gerando alerta caso já tenha sido movimentado fisicamente.


2. Cenários de Integração com SAP e Oracle ERP (Fiscal, Contábil e Expedição)

(Nota: Caso SAP e Oracle operem em frentes distintas — por exemplo, um para manufatura/fiscal e outro para distribuição/financeiro — aplique os testes abaixo no ERP responsável por cada processo).

ID	Cenário de Teste	Fluxo Esperado (Passo a Passo)	Critério de Sucesso (O que validar)
POC-ERP-01	Remessa Simbólica / Transferência de Entreposto	1. O ERP (SAP/Oracle) emite a Nota Fiscal de remessa para entreposto (ou transferência entre plantas/depósitos).
2. O SaaS recebe o documento fiscal e vincula o saldo aos chassis correspondentes.	Conciliação exata de quantidade, SKU (modelo/cor) e número de chassi entre o saldo fiscal do ERP e o estoque físico do SaaS.
POC-ERP-02	Controle de Regime Especial e Prazos	1. Simular a entrada de um lote de motos sob regime aduaneiro/incentivado (ex: ZFM / Drawback / Entreposto Aduaneiro) com data limite de permanência.
2. Simular o vencimento do prazo no sistema.	Emissão automática de alertas preventivos (ex: D-30, D-15) e bloqueio sistêmico de expedição caso o status fiscal não seja regularizado no ERP.
POC-ERP-03	Ordem de Venda e Formação de Carga (Outbound)	1. O ERP envia uma lista de remessas/pedidos aprovados para faturamento.
2. O SaaS agrupa os chassis, monta a carga do caminhão cegonha e confirma o embarque.
3. O SaaS devolve ao ERP a relação exata dos chassis embarcado por placa/transportadora.	Retorno imediato dos chassis vinculados à remessa para que o ERP gere a NF-e de saída sem necessidade de digitação manual.
POC-ERP-04	Divergência de Inventário e Avaria em Pátio	1. Durante inspeção no pátio, um operador registra avaria grave em um chassi via coletor.
2. O SaaS altera o status do chassi para "Avariado".	Disparo imediato de mensagem de bloqueio de estoque para o SAP/Oracle, impedindo que o ERP aloque aquele chassi em pedidos de venda.


3. Cenários de Resiliência, Contingência e Volumetria


ID	Cenário de Teste	Fluxo Esperado (Passo a Passo)	Critério de Sucesso (O que validar)
POC-RES-01	Queda de Comunicação com ERP/MES	1. Simular a indisponibilidade dos endpoints do SAP/Oracle/MES por 30 minutos.
2. Continuar recebendo motos da linha e movimentando no pátio.
3. Restabelecer a conexão.	Zero perda de mensagens. A fila de integração deve reprocessar todas as transações na ordem cronológica exata (FIFO) sem duplicidade.
POC-RES-02	Operação Offline no Coletor (Área de Sombra)	1. Desconectar o Wi-Fi/4G do coletor de dados em um bolsão distante do pátio.
2. Realizar 10 movimentações e 2 checklists fotográficos.
3. Reconectar o coletor à rede.	O app deve armazenar as transações localmente e sincronizar automaticamente com a nuvem assim que o sinal voltar.
POC-RES-03	Teste de Estresse (Pico de Produção)	1. Disparar um lote simulado de 1.000 mensagens de entrada vindas do MES e 500 ordens de saída do ERP simultaneamente.	Processamento integral em menos de 5 minutos, sem degradação perceptível na tela dos operadores de pátio.


Recomendações para Condução da PoC

• Forneça payloads reais (anonimizados): Entregue aos finalistas exemplos reais do JSON/XML que o seu MES proprietário gera e dos IDocs/APIs do seu SAP e Oracle. Isso evita demonstrações "maquiadas" com dados genéricos.
• Avalie o monitoramento de erros: Peça para ver a tela de logs de integração do SaaS. Se uma nota fiscal do SAP falhar por erro de cadastro de SKU, a equipe de TI local consegue identificar o erro e reprocessar com um clique, ou depende de abrir chamado no suporte do fornecedor?
Se desejar, posso ajudar a preparar:
• Um checklist de critérios eliminatórios para avaliar o desempenho dos fornecedores ao final da PoC
• Um roteiro de perguntas para a entrevista técnica com os arquitetos de integração do fornecedor
• A consolidação de todo o material (RFP + Planilha + PoC) em um documento único


## Prompt
Um roteiro de perguntas para a entrevista técnica com os arquitetos de integração do fornecedor

## Google - Modo IA
Aqui está um roteiro de perguntas técnicas focado nos arquitetos de solução e integração do fornecedor. O objetivo desta entrevista é ir além do discurso comercial, identificando gargalos ocultos, dependências de terceiros (middleware) e a real capacidade do SaaS em suportar uma operação industrial de alto volume.
Recomendo que sua equipe de Arquitetura de TI, Infraestrutura e Sustentação de SAP/Oracle/MES conduza esta sessão exigindo diagramas técnicos na tela.

1. Padrões de Integração e Conectividade (SAP, Oracle e MES)

• 1.1. Conectores Nativos vs. Middleware: "Para integrar com SAP e Oracle ERP, vocês utilizam conectores nativos certificados (ex: SAP BTP, OData, RFC/IDoc, Oracle Integration Cloud) ou exigem a contratação de um iPaaS/Middleware de terceiros (MuleSoft, Boomi, etc.)?"
	• O que observar: Se exigirem um middleware externo não incluído na proposta, haverá um custo oculto relevante e mais um ponto de falha.
• 1.2. Comunicação com o MES Proprietário: "Nosso MES dispara eventos em tempo real no fim da linha de montagem. A plataforma de vocês suporta ingestão orientada a eventos (Webhooks, Kafka, MQTT, RabbitMQ) ou trabalha apenas com chamadas síncronas REST / troca de arquivos em lote (batch)?"
	• O que observar: Operações de linha de montagem exigem resposta em segundos. Arquiteturas baseadas apenas em batch (arquivos trocados a cada 15 minutos) geram filas físicas na saída da fábrica.
• 1.3. Idempotência e Ordem das Mensagens: "Se uma instabilidade de rede fizer com que nosso MES ou SAP reenvie a mesma mensagem de criação de chassi ou baixa de estoque duas vezes, como a API de vocês garante a idempotência (evitando duplicidade) e a ordem cronológica (FIFO)?"

2. Resiliência, Contingência e Tratamento de Erros

• 2.1. Gestão de Filas e Dead Letter Queues (DLQ): "Mostrem na prática: se uma mensagem vinda do SAP falhar por um erro de negócio (ex: modelo de moto ainda não cadastrado no entreposto), para onde vai essa mensagem? Nossa equipe interna consegue corrigir e reprocessar pelo painel administrativo ou precisamos abrir ticket no suporte de vocês?"
• 2.2. Estratégia de Retry e Backoff: "Quando o nosso SAP ou Oracle entra em janela de manutenção programada no fim de semana, como o SaaS gerencia as transações geradas no pátio durante essas horas? Existe limite de retenção na fila de saída?"
• 2.3. Operação Offline em Pátio (Coletor/Mobile): "No pátio de motos, temos áreas abertas sujeitas a sombra de sinal Wi-Fi/4G. O aplicativo mobile de vocês possui banco de dados local (offline-first) ou depende de conexão contínua a cada bipagem de chassi?"

3. Segurança, Rede e Performance

• 3.1. Topologia de Rede e Conectividade Privada: "Como é estabelecida a comunicação entre a nuvem de vocês e o nosso ambiente on-premise/cloud privada (onde roda o MES proprietário)? Vocês suportam VPN Site-to-Site, AWS PrivateLink, Azure ExpressRoute ou apenas tráfego via internet pública com IP Whitelisting?"
• 3.2. Autenticação de APIs e Limites (Rate Limiting): "Qual protocolo de autenticação vocês utilizam para integrações máquina-a-máquina (OAuth 2.0 Client Credentials, mTLS)? Quais são os limites de requisições por segundo (rate limits) e como evitamos bloqueios (erro HTTP 429) durante picos de expedição?"
• 3.3. Latência e Região de Hospedagem: "Onde exatamente fica o datacenter principal e o de contingência? Qual é a latência média esperada entre a leitura de um código de barras no coletor no pátio e a resposta da nuvem?"

4. Governança, Observabilidade e Sustentação

• 4.1. Monitoramento e Alertas Proativos: "Vocês expõem métricas de saúde das integrações e logs estruturados que possamos plugar diretamente nas nossas ferramentas de observabilidade (ex: Datadog, Dynatrace, Zabbix, Splunk)?"
• 4.2. Versionamento de APIs: "Quando vocês lançam uma nova versão do SaaS, qual é a política de retrocompatibilidade das APIs? Com quanto tempo de antecedência somos avisados caso uma alteração exija ajuste nas integrações com nosso MES ou ERPs?"
• 4.3. Estratégia de Ambientes e Testes: "Quantos ambientes não-produtivos estão incluídos no contrato? Conseguimos conectar o ambiente de QA de vocês simultaneamente ao nosso SAP QA, Oracle QA e simulador de MES para testes regressivos antes de cada atualização?"

Sinais de Alerta (Red Flags) Durante a Entrevista

• Respostas vagas sobre o MES: Se o arquiteto sugerir "podemos criar uma tabela intermediária no banco de dados ou trocar arquivos CSV via SFTP" para falar com o MES, é um forte indício de arquitetura legada disfarçada de SaaS.
• Dependência excessiva de serviços profissionais: Se qualquer ajuste no mapeamento de campos (de-para entre SAP e o sistema) exigir horas pagas de consultoria do fornecedor em vez de configuração via tela.
• Falta de visão sobre a operação física: Se o arquiteto não souber explicar como o sistema lida com o bloqueio de faturamento caso um chassi bipado na cegonha esteja com status "Bloqueado por Qualidade" no SAP.
Se quiser encerrar a preparação completa para o seu processo de seleção, posso:
• Consolidar todo o pacote de RFP (Questionário + Planilha + Cenários de PoC + Roteiro de Entrevista) em um documento único pronto para uso
• Criar um checklist de critérios eliminatórios (Go/No-Go) para a tomada de decisão final do comitê
