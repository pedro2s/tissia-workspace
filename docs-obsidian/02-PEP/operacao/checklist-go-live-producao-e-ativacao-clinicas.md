---
projeto: ecossistema
tipo: operacao
status: ativo
data: 2026-12-01
tags:
  - tissia
  - pep
  - tissia-ia
  - go-live
  - producao
  - keycloak
  - backoffice
  - onboarding
aliases:
  - Checklist Go-Live Produção
  - Manual Primeiro Deploy
  - Ativação de Clínicas
---

# Checklist de Go-Live — Primeiro Deploy em Produção e Ativação de Clínicas

Guia consolidado de ponta a ponta para colocar o ecossistema **Tissia** (`PEP` + `tissia-ia` + `Keycloak` + `PostgreSQL 16` + `Redis` + `Caddy`) em produção na OCI (`sa-saopaulo-1`), configurar operadores do Backoffice com **SoD (Separação de Funções)** e ativar a primeira clínica.

> **Fontes canônicas:** [[infraestrutura-oci-provisionamento-deploy|Infraestrutura OCI]], `projetos/PEP/infra/oci/README.md`, `projetos/PEP/infra/oci/keycloak/README.md` e [[release-plan-pep|Release Plan do PEP]].

---

## Fase 1 — Infraestrutura na OCI (`sa-saopaulo-1`)

- [ ] **Rede (VCN + NSG/Security List):**
  - Subnet pública com Internet Gateway; liberar entrada TCP `80` e `443` (`0.0.0.0/0`) e TCP `22` restrito ao seu IP (ou via OCI Bastion).
  - Manter `5432`, `6379`, `8080` e `3000`/`3001` fechadas na rede pública.
- [ ] **Compute & Disco:**
  - VM `VM.Standard.A1.Flex` (**ARM64**, 2 OCPUs, 12 GB RAM, Ubuntu 24.04 Minimal) com **IP Público Reservado**.
  - Block Volume adicional montado em `/srv/tissia-data` (`/etc/fstab` com `nofail`).
  - Instalar Docker Engine + Docker Compose v2.
- [ ] **Firewall local da VM (Ubuntu OCI):**
  ```bash
  sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
  sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 443 -j ACCEPT
  sudo netfilter-persistent save
  ```
- [ ] **DNS:**
  - Criar registros **`A` (sem `AAAA`)** apontando para o IP público reservado da VM:
    - `PEP_DOMAIN` (ex.: `app.<dominio>`)
    - `BO_DOMAIN` (ex.: `bo.<dominio>`)
    - `AUTH_DOMAIN` (ex.: `auth.<dominio>`)
  - *Nota:* evitar `AAAA` garante que o Caddy enxergue o IPv4 real do cliente ao validar `ADMIN_ALLOW_CIDR` em `/admin`.
- [ ] **Object Storage (Âncoras WORM + Backups):**
  - Criar bucket `tissia-auditoria-ancoras` com **Retention Rule WORM** e gerar **Customer Secret Keys** (`AUDITORIA_ANCORA_S3_ACCESS_KEY` / `SECRET_KEY`).
  - Criar bucket `tissia-backups-db` (se for usar upload S3 no `backup-db.sh`).
- [ ] **Email Delivery (SMTP):**
  - Verificar domínio remetente (SPF + DKIM), criar **Approved Sender** (ex.: `no-reply@<dominio>`) e gerar **SMTP Credentials**.
- [ ] **GCP Vertex AI:**
  - Gerar chave JSON de Service Account com permissão `roles/aiplatform.user`.

---

## Fase 2 — Preparação da VM e `.env.prod`

- [ ] Clonar o repositório completo na VM (ex.: `/opt/tissia`), pois o Compose monta o tema do Keycloak de `../../apps/api/infra/keycloak/themes/tissia`.
- [ ] Criar diretório das âncoras locais gravável pelo usuário `node` (`uid 1000`):
  ```bash
  sudo install -d -o 1000 -g 1000 /srv/tissia-data/ancoras
  ```
- [ ] Posicionar a credencial GCP ADC fora do Git (ex.: `/opt/tissia/secrets/gcp-adc.json`) com leitura para `uid 1000`:
  ```bash
  sudo chown 1000:1000 /opt/tissia/secrets/gcp-adc.json
  sudo chmod 0400 /opt/tissia/secrets/gcp-adc.json
  ```
- [ ] Autenticar no GHCR para baixar imagens privadas (`linux/arm64`):
  ```bash
  echo "$GHCR_PAT" | docker login ghcr.io -u <usuario-github> --password-stdin
  ```
- [ ] Criar e validar `.env.prod` dentro de `projetos/PEP/infra/oci/`:
  ```bash
  cd /opt/tissia/projetos/PEP/infra/oci
  cp .env.oci.example .env.prod
  chmod 600 .env.prod
  ```
  - Fixar `IMAGE_TAG` e `TISSIA_AI_TAG` com o **SHA do commit** (nunca `latest`).
  - Gerar todos os segredos de banco e criptografia com `openssl rand -hex 32` (não reutilizar entre si):
    `POSTGRES_PASSWORD`, `APP_RW_PASSWORD`, `APP_ADMIN_PASSWORD`, `APP_PLATAFORMA_PASSWORD`, `KEYCLOAK_RW_PASSWORD`, `TISSIA_AI_RW_PASSWORD`, `KEYCLOAK_ADMIN_PASSWORD`, `SESSAO_JWT_SEGREDO`, `BO_SESSAO_SEGREDO`, `PII_CHAVE_MESTRA`, `TISSIA_AI_SAL_PACIENTE`, `BACKUP_PASSPHRASE`.
  - Gerar `TISSIA_AI_API_KEY`: `echo "tsk_live_$(openssl rand -hex 32)"`.
  - Preencher `SMTP_*`, `AUDITORIA_ANCORA_S3_*`, `ASSINATURA_PSC_*`, `NFSE_GATEWAY_*`, `GCP_PROJECT`, domínios e `ACME_EMAIL`.
  - Deixar `ADMIN_ALLOW_CIDR` com o seu IP público atual (`/32`) apenas durante a configuração inicial do Keycloak.
  - Validar se não sobrou nenhum placeholder ou campo obrigatório vazio:
    ```bash
    grep -nE 'troque|=$' .env.prod
    ```
- [ ] Validar os JSONs dos realms antes de subir:
  ```bash
  node verificar-realms.mjs
  ```

---

## Fase 3 — Primeiro Deploy da Stack e Migrações

Execute sempre a partir de `infra/oci/` usando `--env-file .env.prod`:

```bash
export DC="docker compose -f docker-compose.prod.yml --env-file .env.prod"
```

- [ ] Baixar imagens e subir banco/cache:
  ```bash
  $DC --profile migrate pull
  $DC up -d postgres redis
  ```
- [ ] Rodar os jobs one-shot **nesta ordem exata**:
  ```bash
  $DC --profile migrate run --rm papeis-servico      # cria keycloak_rw e tissia_ai_rw
  $DC --profile migrate run --rm pep-migrator        # migrações + RLS do PEP
  $DC --profile migrate run --rm tissia-ai-migrator  # migrações Alembic do tissia-ia
  $DC --profile migrate run --rm tissia-ai-init      # registra integrador `pep` com hash de TISSIA_AI_API_KEY
  $DC --profile ref run --rm ref-loader              # carga regulatória ANS/TUSS/CADOP/Anvisa
  ```
- [ ] Subir toda a stack:
  ```bash
  $DC up -d
  ```
- [ ] Conferir saúde dos serviços:
  ```bash
  $DC ps
  curl -fsS https://<PEP_DOMAIN>/readyz
  ```

---

## Fase 4 — Segurança do Keycloak e Equipe do Backoffice (SoD)

Acesse `https://<AUTH_DOMAIN>/admin` (de um IP liberado em `ADMIN_ALLOW_CIDR`).

### 4.1 Proteger o realm `master`
- [ ] Em `master` → **Users** → **Add user**: criar um administrador nominal (e-mail real), marcar ação obrigatória `Configure OTP`, definir senha forte com **Temporary** ligado e atribuir role `admin` em **Role mapping**.
- [ ] Em **Realm settings** → **Security defenses** → **Brute force detection**: habilitar (5 falhas, espera 15 min).
- [ ] Em **Authentication** → **Flows** → `browser`: garantir **Browser - Conditional OTP** como `Required`.
- [ ] Fazer login com o novo admin nominal, configurar OTP e trocar a senha. Só depois apagar ou rotacionar o usuário `admin` de bootstrap.

### 4.2 Criar operadores do Backoffice (`tissia-equipe-prod`) e habilitar SoD
Para que qualquer operação sensível em `/integradores` (emissão, rotação ou revogação de chave em produção) ou reativação de clínica funcione, é necessário ter **pelo menos dois operadores distintos** (a regra de SoD proíbe autoaprovação):

- [ ] No realm **`tissia-equipe-prod`**, criar **Operador A** e **Operador B** (**Users** → **Add user**):
  - Preencher e-mail, nome e marcar **Email verified**.
  - Na aba **Groups**, associar aos papéis adequados (`suporte`, `financeiro`, `eng_ia`, `curadoria`, `dir_medica`, `seguranca`). *Usuário sem grupo entra sem permissão.*
  - Em **Credentials**, definir senha com **Temporary** ligado.
- [ ] Cada operador acessa `https://<BO_DOMAIN>`, troca a senha e registra uma **chave física FIDO2** (USB/NFC/BLE — `cross-platform`, obrigatória em produção).
- [ ] *(Opcional / Recomendado)* Cadastrar uma chave FIDO2 reserva em `https://<AUTH_DOMAIN>/realms/tissia-equipe-prod/account`.
- [ ] **Como obter e usar o `sub` de aprovador:**
  - O `sub` é o **UUID do usuário no Keycloak** (visível em *Users* no console do Keycloak e no token OIDC).
  - Em produção, ao solicitar uma ação em `/integradores`, o **Operador A** cria a solicitação na lista **Aprovações pendentes · segunda via (SoD)**. O **Operador B** entra na própria sessão do Backoffice e clica em **Aprovar** — o backend valida automaticamente que o `sub` autenticado do Operador B é diferente do `sub` do Operador A.
- [ ] Configurar `TISSIA_AI_OPS_TOKEN` no `.env.prod` (JWT OIDC de serviço do realm `tissia-equipe-prod` com papel de operação) para habilitar a tela `/ops` e a revogação remota no `tissia-ia`, e reiniciar o serviço se necessário.
- [ ] Após concluir as configurações administrativas, remover seu IP de `ADMIN_ALLOW_CIDR` no `.env.prod` (voltar para `127.0.0.1/32`) e recriar o Caddy (`$DC up -d caddy`).

---

## Fase 5 — Ativação da Primeira Clínica (Onboarding)

O Backoffice cria a clínica e envia o convite por e-mail via SMTP, mas **não cria o usuário no Keycloak automaticamente**.

1. **No Backoffice (`https://<BO_DOMAIN>/clinicas`):**
   - [ ] Operador com permissão `clinicas:onboarding` clica em **Nova clínica** e preenche os dados da clínica e do primeiro administrador (e-mail, nome, plano).
   - [ ] Confirmar que o e-mail de convite foi disparado pelo worker via SMTP.
2. **No Keycloak (`https://<AUTH_DOMAIN>/admin`, realm `pep-prod`):**
   - [ ] Ir em **Users** → **Add user**.
   - [ ] Preencher **Email** e **Username** exatamente iguais ao **e-mail do convite** e marcar **Email verified** (o vínculo usuário PEP ↔ Keycloak é feito por e-mail).
   - [ ] Manter `Configure OTP` em **Required user actions**.
   - [ ] Em **Credentials** → **Set password**, definir senha inicial (mínimo 12 caracteres) com **Temporary** ligado.
   - [ ] Enviar a senha temporária ao administrador da clínica por canal seguro (separado do e-mail de convite).
3. **Primeiro acesso do administrador da clínica (`https://<PEP_DOMAIN>`):**
   - [ ] Fazer login com a senha temporária → cadastrar **TOTP** (Google Authenticator / FreeOTP / Microsoft Authenticator) → definir nova senha permanente.
   - [ ] Ao concluir, o sistema vincula o convite automaticamente e libera o acesso à unidade.

---

## Fase 6 — Rotinas Pós-Go-Live

- [ ] **Backup diário (`cron`):** configurar `/opt/tissia/projetos/PEP/infra/oci/backup-db.sh` às 03:30 BRT e testar restauração periodicamente em contêiner descartável.
- [ ] **Monitoramento externo:** configurar check contínuo em `https://<PEP_DOMAIN>/readyz` (OCI Health Checks / UptimeRobot).
- [ ] **Atualizações contínuas:** atualizar `IMAGE_TAG` / `TISSIA_AI_TAG` com o novo SHA no `.env.prod` e rodar `pull` → `pep-migrator` → `tissia-ai-migrator` → `tissia-ai-init` → `up -d --remove-orphans`.
