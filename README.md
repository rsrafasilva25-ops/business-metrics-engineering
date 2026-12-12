# Business Metrics Engineering

### Engenharia de Dados, Inteligência Financeira e Indicadores de Negócio

## Sobre o projeto

Projeto independente de engenharia e análise de dados desenvolvido em PostgreSQL, com foco na estruturação, padronização, validação e transformação de dados financeiros em indicadores confiáveis para análise e tomada de decisão.

O projeto utiliza dados sintéticos de clientes, faturas, pagamentos e alocações financeiras para demonstrar a aplicação de regras de negócio, modelagem de dados, cálculos financeiros e mecanismos de controle de qualidade e reconciliação.

## Objetivos

- Estruturar dados em camadas com responsabilidades definidas.
- Padronizar informações e implementar regras de negócio em SQL.
- Calcular valores faturados, recebidos, saldos em aberto e valores vencidos.
- Analisar indicadores de inadimplência por segmento de clientes.
- Implementar verificações de qualidade, integridade e consistência dos dados.
- Validar a reconciliação entre faturamento, recebimentos e saldos financeiros.
- Produzir indicadores rastreáveis para apoiar análises financeiras e operacionais.

## Arquitetura de dados

O projeto utiliza uma organização em cinco camadas, com separação de responsabilidades:

- **raw:** armazenamento dos dados de origem.
- **staging:** padronização, limpeza e preparação das informações por meio de views.
- **intermediate:** aplicação das regras de cálculo de recebimentos, saldos, atrasos e aging.
- **marts:** consolidação de indicadores financeiros e análises por segmento.
- **audit:** catálogo de métricas, testes de qualidade, integridade e reconciliação financeira.

## Indicadores financeiros implementados

- Total faturado.
- Total recebido por alocação às faturas.
- Saldo financeiro em aberto.
- Saldo financeiro vencido.
- Quantidade de faturas vencidas.
- Percentual do saldo vencido sobre o total faturado.
- Indicadores de inadimplência por segmento de clientes.

## Qualidade, integridade e reconciliação

O projeto contempla verificações para identificar:

- Inconsistências cadastrais.
- Valores inválidos ou fora dos critérios estabelecidos.
- Incoerências entre datas e registros financeiros.
- Alocações sem correspondência com pagamentos ou faturas.
- Divergências na composição dos saldos financeiros.
- Inconsistências entre valores faturados, recebidos e em aberto.

Também implementa validações de integridade financeira e reconciliação para verificar a consistência entre os componentes dos indicadores.

### Resultado da validação

Na execução registrada em 19/10/2026:

- Cinco testes de qualidade aprovados.
- Nenhuma falha identificada nos testes executados.
- Reconciliação financeira com status **OK**.

Os resultados correspondem ao cenário sintético e à execução documentada do projeto.

## Tecnologias e conhecimentos aplicados

- PostgreSQL e SQL.
- Modelagem e transformação de dados.
- Arquitetura de dados em camadas.
- Regras de negócio e cálculos financeiros.
- Indicadores de faturamento e inadimplência.
- Qualidade e integridade de dados.
- Testes e reconciliação financeira.

## Aplicação em inteligência de negócios

O projeto demonstra como informações financeiras estruturadas e validadas podem apoiar:

- Monitoramento de recebíveis.
- Identificação de exposição financeira.
- Análise de inadimplência.
- Comparação de desempenho entre segmentos.
- Identificação de inconsistências operacionais.
- Produção de informações confiáveis para decisões de negócio.

## Limitações

Projeto independente de portfólio desenvolvido com dados sintéticos. Os resultados demonstram a aplicação técnica de regras de negócio, indicadores e mecanismos de validação, não representando resultados financeiros ou operacionais de uma organização real.

## Próximos passos

- Documentar a execução completa do projeto desde a criação do banco de dados.
- Ampliar os cenários de teste com dados inconsistentes.
- Integrar os indicadores a um dashboard no Power BI.
- Evoluir a documentação técnica e o versionamento dos scripts.

## Status

Projeto desenvolvido, com validações documentadas e evolução técnica planejada.
