<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="William Monteiro, Engenheiro de Software Sênior: IA, backend e integrações em produção" width="100%">
</picture>

Projeto e opero sistemas de ponta a ponta: arquitetura, código, banco de dados e produção. Meu foco hoje é colocar IA em sistemas que empresas usam no dia a dia, com validação, registro e plano B para quando o modelo falha.

[LinkedIn](https://linkedin.com/in/william-monteiro-a511b841) · [E-mail](mailto:monteiro.william4@gmail.com) · [WhatsApp](https://wa.me/5548985003336)

## IA em produção

O código destes sistemas é privado.

### SDR multiagente para atendimento comercial

Cinco agentes (recepção, qualificação, vendas, agenda e supervisão) conduzem a conversa e passam o contato entre si.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ia-dark.svg">
  <img src="assets/ia-light.svg" alt="A mensagem chega à API, o orquestrador monta o contexto com a memória, um dos 5 agentes responde, a resposta é validada e casos sensíveis vão para um humano" width="100%">
</picture>

- **Memória:** histórico, dados de longo prazo e busca semântica por embeddings com pgvector.
- **Controle do modelo:** a resposta precisa seguir um contrato em JSON, e um agente inválido cai no supervisor.
- **Tolerância a falhas:** circuit breaker, novas tentativas, idempotência e trava por conversa.

`Python` `FastAPI` `OpenClaw` `PostgreSQL` `pgvector` `Redis` `Docker`

### Startzap: atendimento por WhatsApp com IA

Central ([startzap.com.br](https://startzap.com.br)) com vários atendentes, Kanban, automações e telefonia, pela API oficial da Meta e pela Evolution API.

- **Copiloto:** sugere respostas usando só dados cadastrados, e o atendente revisa antes de enviar.
- **Auditoria:** avalia conversas encerradas com notas, sentimento e oportunidades perdidas, e sinaliza as que pedem revisão humana.
- **Satisfação:** classifica comentários negativos por motivo e urgência. Se a IA falhar, o caso vai para retorno manual.

`PHP` `MySQL` `DeepSeek` `WhatsApp Cloud API` `Evolution API`

### Servidor MCP para locação de veículos

Permite consultar frota, disponibilidade, contratos e filiais em linguagem natural: 10 ferramentas ligam o Claude à API da locadora.

`Python` `MCP` `Claude` `httpx`

## Integrações em larga escala

**Plataforma de pedidos e entregas para uma rede de autopeças com 81 lojas em 6 estados.** Projeto freelancer, em produção, com arquitetura e desenvolvimento meus. O código é privado.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/arquitetura-dark.svg">
  <img src="assets/arquitetura-light.svg" alt="Coletores leem os bancos de 81 lojas e gravam no PostgreSQL central; o painel envia comandos pelo RabbitMQ às transportadoras e consumidores devolvem os status à base" width="100%">
</picture>

- **Transportadoras intercambiáveis:** um único contrato de comandos atende 99Entrega, Uber Direct e Innovative.
- **Tolerância a falhas:** filas de retry e DLQ, eventos idempotentes e proteção contra status fora de ordem.
- **Performance:** consulta de pedidos por vendedor reduzida de 2.584 ms para 6,7 ms, em uma base com mais de 700 mil pedidos.
- **Qualidade:** mais de 300 testes automatizados.
- **Em projeto:** decisor com IA para escolher a transportadora a partir das cotações de preço e prazo.

## Código aberto

- [etl_inteligente](https://github.com/wsmonteiro10/etl_inteligente): ETL em Python e Streamlit que usa um LLM para detectar delimitador, colunas e tipos de um arquivo e gerar a tabela.

## Tecnologias

| Área | Ferramentas |
|---|---|
| IA aplicada | Multiagentes, MCP, embeddings, LangChain, CrewAI, Claude, OpenAI, DeepSeek |
| Backend | Python, FastAPI, SQLAlchemy, PHP, Go |
| Dados | PostgreSQL, pgvector, Redis, MySQL, Apache Airflow, Pandas |
| Integrações e infraestrutura | WhatsApp Cloud API, Evolution API, RabbitMQ, Docker, AWS, GCP, Linux |
