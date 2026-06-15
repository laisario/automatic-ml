# Automatic ML

Aplicacao local em FastAPI para automatizar o fluxo interno de vendas do Mercado Livre:

- buscar vendas novas;
- emitir DCe;
- consultar status;
- baixar PDF;
- salvar documento em storage local;
- enviar e-mail interno via Gmail SMTP;
- manter status em PostgreSQL para evitar duplicidade.

## Documentacao

- [Modulo de vendas](./docs/vendas/README.md)
- [Execucao local](./docs/vendas/execucao-local.md)

## Rodando localmente

1. Configure `.env` com base em `.env.example`.

2. Suba a aplicacao e o banco:

```bash
docker compose up --build
```

3. Acesse:

```text
http://localhost:8010/health
```

Se `API_PORT` estiver definido no `.env`, use essa porta no host. Exemplo: `API_PORT=8010` publica a API em `http://localhost:8010`.

O PostgreSQL roda no servico `db`, a API roda no servico `api`, e os PDFs ficam persistidos em `./storage`.

Antes de processar vendas, acesse `/auth/mercado-livre/login` para autorizar a aplicacao e salvar o token OAuth no banco.

## Comandos uteis

Processar um pedido manualmente:

```bash
docker compose exec api python -m app.jobs.process_sales --order-id ORDER_ID
```

Ver logs:

```bash
docker compose logs -f api
```

Ao iniciar, a aplicacao cria as tabelas automaticamente e inicia o APScheduler junto com o FastAPI.
# automatic-ml
