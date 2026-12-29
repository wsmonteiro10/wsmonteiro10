<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="William Monteiro, Engenheiro de Software Sênior: backend, dados e integrações" width="100%">
</picture>

Projeto e opero sistemas distribuídos de ponta a ponta: arquitetura, código, banco de dados e produção. São cerca de 10 anos de experiência em varejo, farmácias, autopeças e logística.

[LinkedIn](https://linkedin.com/in/william-monteiro-a511b841) · [E-mail](mailto:monteiro.william4@gmail.com)

## Projeto em destaque

**Plataforma de pedidos e entregas para uma rede de autopeças com 81 lojas em 6 estados.** Projeto freelancer, em produção, com arquitetura e desenvolvimento meus. O código é privado.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/arquitetura-dark.svg">
  <img src="assets/arquitetura-light.svg" alt="Arquitetura: coletores leem os bancos de 81 lojas e gravam no PostgreSQL central; o painel envia comandos pelo RabbitMQ às transportadoras e consumidores devolvem os status à base" width="100%">
</picture>

- **Coleta distribuída:** pedidos de todas as lojas reunidos em uma base central, com 10 réplicas por tipo de coletor.
- **Transportadoras intercambiáveis:** um único contrato de comandos atende três empresas, cada uma em serviços independentes.
- **Tolerância a falhas:** filas de retry e DLQ, eventos idempotentes e proteção contra status fora de ordem.
- **Performance:** consulta de pedidos por vendedor reduzida de 2.584 ms para 6,7 ms, em uma base com mais de 700 mil pedidos.
- **Qualidade:** mais de 300 testes automatizados.

**Em projeto:** decisor com IA para escolher a transportadora a partir das cotações de preço e prazo.

## Código aberto

- [etl_inteligente](https://github.com/wsmonteiro10/etl_inteligente): ETL em Python e Streamlit que usa um LLM para detectar delimitador, colunas e tipos de um arquivo e gerar a tabela.

## Tecnologias

| Área | Ferramentas |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy, Go, PHP |
| Dados | PostgreSQL, Redis, Apache Airflow, Pandas |
| Mensageria e infraestrutura | RabbitMQ, Docker, AWS, GCP, Linux |
| IA aplicada | LangChain, CrewAI, OpenAI, DeepSeek |
