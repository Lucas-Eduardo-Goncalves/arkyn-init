# HTTPS com domínios arkyn.dev (Cloudflare Tunnel)

Os serviços que precisam ser acessados de fora ficam publicados com HTTPS em
subdomínios de `arkyn.dev`:

| Domínio | Serviço no compose | Para quê |
|---|---|---|
| `https://panel.arkyn.dev` | `panel:3000` | Painel |
| `https://logs.arkyn.dev` | `ingest-balancer:80` | Recebe os logs enviados pela `@arkyn/server` |
| `https://auth.arkyn.dev` | `auth-balancer:80` | API de autenticação |
| `https://docs.arkyn.dev` | `docs:3000` | Documentação (ver [DOCS.md](DOCS.md)) |

O resto (store, worker, Kafka, bancos) continua só na rede interna do compose.

## Como funciona

O container `tunnel` (`cloudflared`) abre uma conexão **de saída** com a
Cloudflare. A Cloudflare atende o HTTPS nos três domínios, com certificado
emitido e renovado por ela, e repassa cada requisição pelo túnel para o
serviço certo, através da rede `edge-net`.

Por que túnel em vez de abrir a porta 443 com um certificado no servidor:

- não existe certificado para instalar nem renovar;
- o servidor não precisa de nenhuma porta de entrada aberta para esses
  domínios, e o IP dele deixa de aparecer no DNS;
- o `arkyn.dev` já está na Cloudflare (o `docs.arkyn.dev` usa a mesma zona).

Só entram na `edge-net` os serviços publicados: `auth-balancer`,
`ingest-balancer`, `panel` e `docs`. O túnel não enxerga o store, o Kafka nem os
bancos.

## Configuração (uma vez)

### 1. Criar o túnel na Cloudflare

No dashboard novo, em português, os túneis ficam em **Rede**, item do menu
lateral logo abaixo de **Zero Trust**, e não dentro dele.

1. No menu lateral, abra **Rede** e entre em **Túneis**. Dependendo da conta,
   o item aparece como **Conectores → Túneis Cloudflare**.
   Se não achar, use a busca do dashboard (`Cmd+K`) e digite `túnel` ou
   `tunnel`.
2. Clique em **Criar um túnel** e escolha o tipo **Cloudflared**.
3. Dê um nome, por exemplo `arkyn-server`, e salve.
4. A tela seguinte mostra como instalar o conector, com um comando para cada
   sistema operacional. Copie só o **token**: o texto longo depois de
   `--token` (ou depois de `service install`). Não rode o comando: o compose
   já tem o container `tunnel`.
5. Avance para a próxima etapa.

### 2. Cadastrar os domínios no túnel

Na etapa seguinte da criação, ou depois em **Rede → Túneis → arkyn-server →
Editar**, abra a aba de rotas. Ela aparece como **Nome de host público**
(**Public Hostname**) ou, nas versões mais novas, como **Rotas de aplicativos
publicados** (**Published application routes**). Adicione três rotas:

| Subdomínio | Domínio | URL do serviço |
|---|---|---|
| `panel` | `arkyn.dev` | `http://panel:3000` |
| `logs` | `arkyn.dev` | `http://ingest-balancer:80` |
| `auth` | `arkyn.dev` | `http://auth-balancer:80` |

- **Caminho (path):** deixe vazio.
- **URL do serviço:** sempre com `http://`, não `https://`. O HTTPS termina na
  Cloudflare e o trecho do túnel até o servidor já é criptografado. Nas
  versões em que o tipo vem num campo separado, escolha **HTTP** e informe só
  `panel:3000` (e assim por diante).
- **DNS:** a Cloudflare cria sozinha os registros (CNAME) desses subdomínios.
  Se já existir algum registro `panel`, `logs` ou `auth` em **DNS → Registros**
  do domínio `arkyn.dev`, apague-o antes, senão a rota dá erro.

### 3. Forçar HTTPS

No menu lateral, em **Domínios**, abra o `arkyn.dev`. Depois vá em **SSL/TLS →
Certificados de borda** e ligue **Sempre usar HTTPS**. O painel monta alguns
redirects (por exemplo, a volta depois do login) com `http://`, e essa opção
os leva para `https://`.

### 4. Colocar o token no servidor

```bash
cp src/envExamples/tunnel.env.example src/env/tunnel.env
# edite src/env/tunnel.env e preencha TUNNEL_TOKEN com o token do passo 1
```

### 5. Subir

```bash
sudo docker compose down
./scripts/start.sh
sudo docker compose logs tunnel --tail 20   # deve mostrar "Registered tunnel connection"
```

### 6. Testar

```bash
curl https://logs.arkyn.dev/health-check
curl https://auth.arkyn.dev/health-check
curl -I https://panel.arkyn.dev/sign-in
```

Em **Rede → Túneis**, o `arkyn-server` deve aparecer com status **Íntegro**
(**Healthy**).

## Depois de subir

### Variáveis que passam a usar os domínios

- **store** (`src/env/store.env`): `MICRO_PANEL_URL="https://panel.arkyn.dev"`.
  Essa URL vai nos links das notificações do Discord.
- **Apps que enviam logs** (`@arkyn/server` 3.0.10 ou mais nova): passar a URL
  no `setConfig`.

  ```ts
  LogService.setConfig({
    trafficSourceId: environmentVariables.TRAFFIC_SOURCE_ID,
    serviceToken: environmentVariables.TRAFFIC_SOURCE_TOKEN,
    logBaseApiUrl: "https://logs.arkyn.dev",
  });
  ```

  Sem `logBaseApiUrl`, essas versões não enviam nada, e não mostram erro em
  produção.

As conexões entre os serviços **não mudam**: o painel continua falando com o
auth e o store pelos nomes internos do compose.

### Fechar as portas públicas

Hoje o compose publica estas portas no IP do servidor:

| Porta | Serviço | Situação |
|---|---|---|
| 8080 | auth | substituída por `auth.arkyn.dev` |
| 8081 | ingest | substituída por `logs.arkyn.dev` |
| 8082 | store | só o uso interno precisa dela |
| 5173 | painel | substituída por `panel.arkyn.dev` |
| 9092 | Kafka | aberta sem autenticação: qualquer um pode publicar na fila |
| 5174 | Kafka UI | |
| 6001 | Dozzle | mostra os logs de todos os containers, sem senha |
| 6002 | Glances | |
| 6003 | cAdvisor | |

Quando os apps estiverem usando os domínios, remova as portas 8080, 8081,
8082 e 5173 do compose. Antes, confira se nenhum `MICRO_*_URL` nos arquivos
de `src/env/` aponta para o IP público: eles devem usar os nomes do compose
(por exemplo, `http://auth-balancer:80`).

Os apps com `@arkyn/server` anterior à 3.0.10 enviam logs para
`http://62.238.8.44:8081`. Eles param de enviar quando a porta 8081 fechar, a
menos que sejam atualizados antes.

Para as ferramentas internas (5174, 6001, 6002, 6003) e o Kafka (9092), troque
`"6001:8080"` por `"127.0.0.1:6001:8080"` (e assim por diante). Elas ficam
acessíveis por túnel SSH:

```bash
ssh -L 6001:localhost:6001 usuario@62.238.8.44   # depois abra http://localhost:6001
```

Outra opção é publicá-las no túnel também (por exemplo, `logs-ui.arkyn.dev`)
protegidas por **Cloudflare Access**, que pede login antes de abrir a página.

## Limites

- A Cloudflare (plano gratuito) aceita requisições de até 100 MB. Antes disso,
  o nginx do ingest já recusa bodies acima de 1 MB (`client_max_body_size`
  padrão), como hoje.
- Se o container `tunnel` cair, todos os domínios acima ficam fora do ar. Ele reinicia
  sozinho (`restart: unless-stopped`) e aparece no Dozzle.
