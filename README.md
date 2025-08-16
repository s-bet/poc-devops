# POC CI/CD – GitHub Actions + Docker (Servidor Simulado via SSH)

Este projeto demonstra uma POC onde um workflow do **GitHub Actions** conecta via **SSH** em um "servidor" **Docker** e atualiza o **repositório da aplicação** no diretório compartilhado com o Nginx. Assim que os arquivos são atualizados, o site estático servido pelo Nginx reflete as mudanças.

## Arquitetura

```
git push (main)
   ↓
GitHub Actions (workflow)
   ↓ SSH (chave)
Servidor Docker (c4h-deployer) — `git pull` no /srv/app/site
   ↘
     Nginx (c4h-web) monta o mesmo volume e serve http://localhost:8080
```

## Pré-requisitos
- Docker e Docker Compose instalados
- Um repositório no GitHub com este conteúdo (ou similar)
- **Opção A (GitHub real):** o container `c4h-deployer` precisa ser acessível na Internet (IP público/porta 2222).  
- **Opção B (Local):** usar o [`act`](https://github.com/nektos/act) para rodar o workflow localmente.

## Subir o "servidor" Docker

```bash
docker compose up -d --build
```

Isso sobe:
- **c4h-web**: Nginx servindo `http://localhost:8080`
- **c4h-deployer**: SSH + Git com volume `/srv/app/site` (compartilhado com Nginx)

## Gerar chave SSH para o deploy (no seu host)
> Use uma chave exclusiva para a POC.

```bash
ssh-keygen -t ed25519 -C "gha-deploy" -f ~/.ssh/gha-deploy
# NÃO use senha para facilitar a POC (apenas para teste/local)
```

- A chave privada: `~/.ssh/gha-deploy`
- A chave pública:  `~/.ssh/gha-deploy.pub`

## Autorizar a chave no "servidor" (container c4h-deployer)

Copie **o conteúdo da chave pública** e rode:

```bash
PUBKEY="$(cat ~/.ssh/gha-deploy.pub)"
docker exec -u deploy c4h-deployer sh -lc 'mkdir -p ~/.ssh && touch ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys && echo "$PUBKEY" >> ~/.ssh/authorized_keys'
```

Teste o acesso:

```bash
ssh -i ~/.ssh/gha-deploy -p 2222 deploy@localhost 'echo OK && uname -a'
```

Deve imprimir `OK` e os dados do sistema.

## Configurar os *Secrets* no GitHub

No repositório, vá em **Settings → Secrets and variables → Actions → New repository secret** e crie:

- `DEPLOY_HOST` → IP/host público do seu servidor (para POC local + GitHub real, use o IP público do host; para `act`, veja abaixo)
- `DEPLOY_PORT` → `2222`
- `DEPLOY_USER` → `deploy`
- `DEPLOY_KEY` → conteúdo de `~/.ssh/gha-deploy` (a chave **privada**, começando com `-----BEGIN OPENSSH PRIVATE KEY-----`)
- `DEPLOY_PATH` → `/srv/app/site`

> Se o repositório for **privado**, você precisará que o **container** também tenha permissão para `git pull`. A forma simples é tornar o repo *público* na POC. Alternativa: usar **Deploy Keys** do GitHub.

## Executar o deploy

- Faça um `git push` para a branch `main`. O workflow `.github/workflows/deploy.yml` será disparado.
- O workflow abre SSH no `c4h-deployer` e faz:
  - clone inicial do repositório em `${DEPLOY_PATH}` se não existir
  - `git fetch && git reset --hard origin/main` se já existir

Acesse: http://localhost:8080

## Rodar tudo **localmente** com `act` (opcional)

Se você não tiver IP público, rode o GitHub Actions localmente via `act`.

1) Instale o `act` (veja a doc oficial).  
2) Suba os containers com `docker compose up -d --build`.  
3) Defina o host do "servidor" conforme seu SO:
   - macOS/Windows (Docker Desktop): `DEPLOY_HOST=host.docker.internal`
   - Linux (Docker Engine): `DEPLOY_HOST=172.17.0.1` (gateway padrão do Docker)
4) Rode:

```bash
act push   -s DEPLOY_HOST=host.docker.internal   -s DEPLOY_PORT=2222   -s DEPLOY_USER=deploy   -s DEPLOY_KEY="$(cat ~/.ssh/gha-deploy)"   -s DEPLOY_PATH=/srv/app/site
```

> Em Linux troque `host.docker.internal` para `172.17.0.1` conforme acima.

## Personalização
- Troque o conteúdo de `app/index.html` como desejar.
- Se quiser rodar um app containerizado, mantenha o mesmo padrão de atualização via Git e adicione seu próprio `docker-compose.yml` de aplicação.
