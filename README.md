# Spotify API Proxy — n8n

Um proxy enxuto para a **Spotify Web API**, construído no [n8n](https://n8n.io). Expõe um único
endpoint autenticado (webhook) que repassa qualquer chamada para a API do Spotify usando OAuth2 —
e inclui um nó de **failsafe** que reescreve endpoints depreciados antes da chamada, evitando que
o fluxo quebre quando o Spotify muda a API.

Pensado para ser usado como **ferramenta de um agente/assistente**: o agente manda `{ method, path, body }`,
o proxy autentica, corrige o caminho se necessário e devolve a resposta da Spotify.

> Stack: **n8n** · **Spotify Web API** · **OAuth2** · **Webhook com Header Auth**

---

## Como funciona

```
POST /webhook/spotify-proxy   (Header Auth)
        │   { "method": "POST", "path": "/users/123/playlists", "body": { ... } }
        ▼
  Failsafe Path Rewrite   ──►  reescreve /users/{id}/playlists  →  /me/playlists
        ▼
  Spotify API (HTTP Request, OAuth2)  ──►  https://api.spotify.com/v1{path}
        ▼
        resposta da Spotify (fullResponse, neverError)
```

São 3 nós:

1. **Webhook** — entrada `POST` protegida por **Header Auth** (só quem tem o segredo chama).
2. **Failsafe Path Rewrite** (nó de código) — corrige caminhos depreciados. Hoje cobre a criação
   de playlist: o endpoint antigo `POST /users/{id}/playlists` foi descontinuado em favor de
   `POST /me/playlists`, então o nó reescreve isso automaticamente. Fácil estender com novas regras.
3. **Spotify API** (HTTP Request) — chama `https://api.spotify.com/v1{path}` com o método e corpo
   recebidos, autenticando via **OAuth2**. Usa `fullResponse` + `neverError` para devolver status e
   corpo sem derrubar o fluxo.

### Por que o failsafe importa
APIs mudam. Quando a Spotify depreca um endpoint, em vez de caçar todas as chamadas espalhadas, há
**um** ponto central que normaliza o caminho — o resto do sistema continua mandando o caminho antigo
e funciona. É resiliência a mudança de contrato externo, isolada num único nó.

---

## Setup

### Pré-requisitos
- Uma instância de **n8n**.
- Um app no [Spotify for Developers](https://developer.spotify.com/dashboard) (Client ID + Secret).
- Credencial **OAuth2** no n8n autorizada na sua conta Spotify.

### Passos
1. **Importe** `workflow/spotify-proxy.json` no n8n (*Import from File*).
2. **Crie as credenciais** e conecte nos nós:
   - *Header Auth* (`API Tool Secret`) no Webhook — define o segredo que protege o endpoint.
   - *OAuth2* (`Spotify (OAuth2)`) no nó Spotify API — escopos conforme o que for usar
     (ex.: `playlist-modify-private`, `user-read-private`).
3. **Ative** o workflow e chame o webhook:

```bash
curl -X POST https://SEU-N8N/webhook/spotify-proxy \
  -H "Authorization: SEU_SEGREDO" \
  -H "Content-Type: application/json" \
  -d '{ "method": "GET", "path": "/me/playlists" }'
```

Veja [`.env.example`](.env.example) para os segredos (eles vivem no **cofre de credenciais do n8n**,
não neste repositório).

---

## Estrutura

```
.
├── workflow/
│   └── spotify-proxy.json    # workflow n8n sanitizado e importável
├── .env.example              # quais segredos configurar (no n8n)
└── README.md
```

## Licença

[MIT](LICENSE)

## Autor

**Lucas Gomes de Souza** — GitHub: [@azuospy](https://github.com/azuospy)
