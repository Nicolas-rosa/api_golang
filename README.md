# API Gin em Go

Projeto de estudo de Go e do framework Gin. A API inicial expõe uma rota de verificação que retorna um JSON simples.

## Requisitos

- Go instalado

## Executar

Na raiz do repositório:

```bash
go run .
```

O servidor usa `localhost:3001`.

## Endpoint disponível

```http
GET /v1
```

Resposta:

```json
{"ok":true}
```

Esta é uma base didática mínima; autenticação, persistência e outras rotas ainda não foram implementadas.