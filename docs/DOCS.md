# Documentação (docs.arkyn.dev)

A documentação (`arkyn-documentation`) roda no servidor como o serviço `docs`
do compose e é publicada em `https://docs.arkyn.dev` pelo mesmo túnel da
Cloudflare dos outros domínios (ver [HTTPS.md](HTTPS.md)).

São dois processos independentes:

| O quê | Quando roda | Onde |
|---|---|---|
| **Site** (`bun run build` + `bun run start`, porta 3000) | a cada `./scripts/start.sh` no servidor | container `docs`, montado a partir do `#main` do repo |
| **Índice de busca da Algolia** (`bun run algolia:build`) | a cada push na `main` que mexa em `src/docs/**` | GitHub Actions (`.github/workflows/algolia.yml` do repo de docs) |

O site não precisa de nenhuma variável de ambiente. A chave de escrita da
Algolia fica só no GitHub, como secret: o site usa apenas a chave de busca,
que é pública.

## Migração do Fly para o servidor (uma vez)

### 1. Trocar a chave de escrita da Algolia

A chave de escrita antiga está no histórico do git. Troque-a antes de tudo:

1. No dashboard da Algolia, abra **Settings → API Keys → All API Keys** e crie
   uma chave nova:
   - **Indices:** `arkyn-docs`
   - **ACL:** `addObject`, `deleteObject`, `search`
2. No repositório `arkyn-documentation` no GitHub, abra **Settings → Secrets and
   variables → Actions → New repository secret**:
   - **Nome:** `ALGOLIA_WRITE_API_KEY`
   - **Valor:** a chave nova
3. Em **Actions → Algolia index → Run workflow**, rode o índice uma vez e
   confira se termina verde, com `Uploaded N records`.
4. Depois disso, apague ou regenere a chave antiga (`f87a…`) na Algolia.

### 2. Dar ao servidor acesso ao repositório

O repo de docs é público, como os outros repos do arkyn, e o compose o baixa
sem autenticação. Não precisa configurar nada.

Se um dia ele voltar a ser privado, use um token de leitura:
  1. No GitHub, abra **Settings → Developer settings → Fine-grained tokens →
     Generate new token**.
  2. Em **Repository access**, escolha só `arkyn-documentation`.
  3. Em **Permissions**, dê **Contents: Read-only**.
  4. No servidor, grave o token:

     ```bash
     cd ~/arkyn-init
     echo 'DOCS_REPO_URL=https://x-access-token:SEU_TOKEN@github.com/Lucas-Eduardo-Goncalves/arkyn-documentation.git' > .env
     chmod 600 .env
     ```

     O `.env` está no `.gitignore`.

### 3. Subir o container

```bash
cd ~/arkyn-init
git pull
sudo docker compose down
./scripts/start.sh
sudo docker compose logs docs --tail 20   # deve mostrar "[react-router-serve] http://localhost:3000"
```

Até aqui o site continua no Fly: nada mudou para quem acessa.

### 4. Trocar o DNS para o túnel

Em **Domínios → arkyn.dev → DNS → Registros**, apague estes registros do
`docs`. Eles apontam para o Fly e impedem a rota do túnel:

- `A docs` → `66.241.124.252`
- `AAAA docs` → `2a09:8280:1::96:4639:0`
- `CNAME _acme-challenge.docs` → `…flydns.net`
- `TXT docs` → `google-site-verification=…`. O mesmo token já está no domínio
  raiz e na meta tag do site. Se mantido, ele pode bloquear o CNAME do túnel.

Logo em seguida, em **Rede → Túneis → arkyn-server → Rotas**, adicione:

| Subdomínio | Domínio | URL do serviço |
|---|---|---|
| `docs` | `arkyn.dev` | `http://docs:3000` |

Entre apagar os registros e criar a rota, o site fica fora do ar por cerca de
um minuto.

### 5. Testar

```bash
curl -I https://docs.arkyn.dev/
curl -I http://docs.arkyn.dev/     # deve redirecionar para https
```

Teste também a busca (`Ctrl+K`) no site.

### 6. Desligar o Fly

Só depois de o passo 5 passar:

```bash
fly apps destroy arkyn-documentation
```

## Dia a dia

| O que mudou | O que fazer |
|---|---|
| Texto em `src/docs/**` | Push na `main`. A busca é reindexada sozinha. Para o site mostrar o texto novo, faça o deploy no servidor com `./scripts/start.sh`. |
| Código do site | Push na `main` e deploy no servidor. |
| Página apagada ou renomeada | O indexador só atualiza as páginas que existem. Para tirar a página antiga da busca, apague o registro na Algolia (**Search → Browse**, pelo `objectID`, que é a URL antiga). |
