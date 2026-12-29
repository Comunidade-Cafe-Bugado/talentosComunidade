# Migração de hospedagem – Talentos Café Bugado

Registro da migração feita em **28/09/2026**. O banco saiu de uma conta do Supabase para outra, e o front-end saiu da Vercel para o Netlify, no subdomínio `talentos.cafebugado.com.br`.

> **Atualização de 26/12/2026:** a leitura pública do banco foi limitada por coluna e o e-mail dos membros não é mais exposto. Veja a seção [1.6](#16-proteção-do-e-mail-depois-da-migração).

---

## Antes e depois

| Item | Antes | Depois |
|---|---|---|
| Banco de dados | Supabase (conta antiga) | Supabase (conta nova) |
| Hospedagem do front-end | Vercel | Netlify |
| Endereço | Vercel | `https://talentos.cafebugado.com.br` |
| Endereço interno do Netlify | – | `wondrous-cassata-400764.netlify.app` |
| DNS do domínio `cafebugado.com.br` | Vercel (`ns1/ns2.vercel-dns.com`) | Continua na Vercel, que só aponta o subdomínio para o Netlify |
| Deploy | – | Automático a cada push na branch `main` |
| HTTPS | – | Certificado Let's Encrypt gerado pelo Netlify, com redirecionamento HTTP → HTTPS (301) |

---

## 1. Migração do banco (Supabase)

### 1.1 O que o app usa do Supabase
- Só o **banco de dados**: a tabela `public.community_members`.
- O código faz apenas **insert**, em `src/services/memberService.ts`.
- O app **não usa** Auth (login) nem Storage (arquivos). Não havia usuários no Auth para migrar.
- A conexão é feita pelas variáveis `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`, lidas em `src/lib`.

### 1.2 Levantamento do banco antigo
Antes de migrar, conferimos a estrutura real do banco antigo com uma consulta em `information_schema`, `pg_constraint`, `pg_policies` e `pg_trigger`. O resultado foi:

- **17 colunas**. A coluna `profile_image_url` já tinha sido removida.
- **6 constraints**: `pkey` e `UNIQUE` em `email`, `full_name`, `linkedin_url` e `github_url`.
- **3 policies de RLS**:
  - `allow_public_insert`: INSERT para `anon`.
  - `allow_authenticated_select`: SELECT para `authenticated`.
  - `allow_public_select`: SELECT para `anon`, com `USING (true)`. ⚠️ Essa policy tinha sido **criada direto no painel** e **não estava** nos arquivos `.sql` do repositório.
- **1 trigger**: `on_community_members_updated`, que atualiza o `updated_at`.

Conclusão: as migrations `001` e `002` já estavam aplicadas em produção.

### 1.3 Estrutura no projeto novo
1. Criamos o projeto novo na conta nova do Supabase, na mesma região do antigo.
2. Juntamos o `schema.sql`, as migrations 001 e 002 e a policy `allow_public_select` num único script. Esse script foi rodado no **SQL Editor** do projeto novo.
3. Rodamos a mesma consulta de verificação no projeto novo e o resultado foi **idêntico** ao do antigo: 17 colunas, 6 constraints, 3 policies e 1 trigger.

O script pode ser executado mais de uma vez sem erro, porque usa `IF NOT EXISTS` e `DROP ... IF EXISTS`.

### 1.4 Dados
- **Volume:** 110 cadastros.
- **Exportação:** Table Editor do projeto antigo → `community_members` → **Export → Export as CSV**.
- **Importação:** Table Editor do projeto novo → `community_members` → **Insert → Import data from CSV**.
- **Conferência:** `select count(*) from public.community_members;` retornou 110.
- O `id` (uuid), o `created_at` e o `updated_at` foram mantidos. O trigger só roda em `UPDATE`, então a importação não alterou as datas.

Cuidados tomados:
- O CSV **não foi aberto no Excel**, que pode estragar acentos, IDs, datas e números de WhatsApp.
- O CSV tem dados pessoais. Ele **foi guardado fora do repositório** e não deve ser commitado.

### 1.5 Troca das chaves
- Atualizamos o `.env` local com a URL e a chave pública (`anon`/publishable) do projeto novo.
- Testamos localmente com `npm run dev`. O cadastro de teste apareceu no banco novo.
- A chave `service_role` / secret **nunca** é usada no front-end.

### 1.6 Proteção do e-mail (depois da migração)
Em **26/12/2026**, o [PR #3](https://github.com/Comunidade-Cafe-Bugado/talentosComunidade/pull/3) limitou quais colunas podem ser lidas. A regra já está no banco de produção e no `sql/schema.sql`.

- As 3 policies da seção 1.2 **continuam iguais**: elas definem quais **linhas** podem ser lidas.
- As permissões de `SELECT` passaram a ser **por coluna**, para `anon` e `authenticated`:

| Leitura | Colunas |
|---|---|
| Liberada | `id`, `full_name`, `city`, `uf`, `interest_area`, `about`, `linkedin_url`, `github_url`, `portfolio_url`, `whatsapp`, `job_title`, `experience_level`, `availability`, `created_at` |
| Bloqueada | `email`, `terms_accepted`, `updated_at` |

- O texto de aceite do formulário avisa que o perfil fica público no site, com o WhatsApp, se for informado, e que o e-mail não é exibido.

Cuidados:
- `select('*')` com a chave pública **dá erro de permissão**. As consultas devem listar as colunas liberadas.
- Uma coluna nova que o site precise ler tem que ser incluída no `GRANT SELECT` do `sql/schema.sql`.

---

## 2. Migração do front-end (Vercel → Netlify)

### 2.1 Problema na Vercel
Depois do push, a Vercel mostrava *"Your domain is properly configured, but you don't have a production deployment"*.

A causa: o domínio estava num projeto (`talentos-comunidade`) que **nunca recebeu nenhum deploy**. Nesse ponto decidimos mover a hospedagem para o Netlify.

### 2.2 Criação do site no Netlify
1. **Add new project → Import an existing project → GitHub →** `cafebugado/talentosComunidade`.
2. Configuração de build (detectada automaticamente):
   - Branch: `main`
   - Build command: `npm run build`
   - Publish directory: `dist`
3. Variáveis de ambiente: `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`, com os valores do Supabase **novo**.

O projeto é uma SPA sem rotas (não usa react-router), então **não precisou** de `netlify.toml` nem de regras de redirect.

#### Problema: página em branco com `supabaseUrl is required`
- **Causa:** o build foi feito sem as variáveis. No Vite, as variáveis `VITE_*` entram no código **na hora do build**, não quando a página roda.
- **Solução:** **Deploys → Trigger deploy → Clear cache and deploy site**, depois de confirmar que as variáveis tinham o escopo **Builds** e o contexto **Production**.

### 2.3 Subdomínio `talentos.cafebugado.com.br`
O domínio `cafebugado.com.br` usa os **nameservers da Vercel**, então o registro DNS foi criado **na Vercel**, mesmo com o site hospedado no Netlify.

1. **Netlify:** Domain management → **Add a domain** → `talentos.cafebugado.com.br`. O domínio ficou como *Primary domain*.
2. **Vercel (projeto `talentos-comunidade`):** removemos o `talentos.cafebugado.com.br` do projeto, para a Vercel parar de responder por ele.
3. **Vercel (Domains → `cafebugado.com.br` → DNS Records):** criamos este registro:

| Name | Type | Value |
|---|---|---|
| `talentos` | `CNAME` | `wondrous-cassata-400764.netlify.app` |

4. **Netlify:** clicamos em **Verify DNS configuration** e apareceu *DNS verification was successful*.

### 2.4 HTTPS
- O Netlify gerou o certificado Let's Encrypt automaticamente, alguns minutos depois da verificação do DNS.
- **Resultado conferido:** HTTP 200, `Server: Netlify`, certificado válido e redirecionamento `http://` → `https://` (301).

#### Problema: continuava caindo na Vercel (`DEPLOYMENT_NOT_FOUND`)
- **Causa:** cache de DNS no computador local.
- **Solução:** `ipconfig /flushdns` e reabrir o navegador. Pelo DNS público (Google 8.8.8.8), o endereço já apontava para o Netlify.

---

## 3. Mudanças no código

| Commit | Descrição |
|---|---|
| `11da524` | `refactor(db): consolida schema e migrations em um único schema.sql` |
| `a0e620f` | `chore: remove assets não utilizados do template do Vite` |
| `6aea759` | `feat: adiciona favicon local da Café Bugado` |
| `60a3a41` | `feat(hero): usa logo local na seção principal` |
| `a84c306` | `feat(modal): usa mascote local no modal de boas-vindas` |
| `4170d8a` | `fix: corrige formato do favicon para exibição na aba` |

Detalhes:
- **`sql/schema.sql`** agora é o **único** script do banco. Ele reflete o estado de produção, incluindo a policy `allow_public_select` e, desde 26/12/2026, as permissões por coluna da seção 1.6. As migrations `001` e `002` foram apagadas e continuam no histórico do Git. O `README.md` foi atualizado.
- **Imagens locais:** o projeto não depende mais de `https://cafebugado.com.br/logo.png`.
  - Aba do navegador: `public/favicon.ico`
  - Seção Hero: `src/assets/logo.png`
  - Modal de boas-vindas: `src/assets/logoElemento.png`
- **Favicon:** o primeiro `.ico` tinha 256×243 px (não quadrado), um único tamanho e 250 KB, e o Chrome não exibia. Ele foi regerado quadrado, com os tamanhos 16, 32, 48 e 64 px e 17 KB.
- **Arquivos removidos:** `hero.png`, `react.svg` e `vite.svg` (em `src/assets`), e `favicon.svg` e `icons.svg` (em `public`), todos sobras do template do Vite.

---

## 4. Pendências

- [ ] **Supabase antigo:** rodar `select count(*)` e confirmar **110**. Se der mais, trazer os cadastros feitos durante a troca. Depois, **pausar** o projeto e apagar em 2 a 4 semanas.
- [ ] **Vercel:** apagar o projeto vazio `talentos-comunidade`. ⚠️ **Não** remover o domínio `cafebugado.com.br` nem o registro DNS `talentos`.
- [ ] **Netlify:** desativar o selo *"Powered by Netlify"*, que é injetado pelo script `/.netlify/scripts/hud`, se o plano permitir.
- [ ] **Imagens:** otimizar `logo.png` (1,3 MB) e `logoElemento.png` (1 MB), por exemplo convertendo para `.webp` ou reduzindo o tamanho.
- [ ] **Backup:** guardar o CSV exportado em local seguro, fora do repositório.

---

## 5. Como refazer do zero (checklist rápido)

1. Criar o projeto no Supabase e rodar `sql/schema.sql` no SQL Editor.
2. Importar os dados via CSV pelo Table Editor.
3. Pegar a Project URL e a chave pública e preencher o `.env` local.
4. No Netlify, importar o repositório com build `npm run build` e publish `dist`, e cadastrar as variáveis `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`. Se as variáveis forem cadastradas depois, fazer **Clear cache and deploy**.
5. No DNS (Vercel), criar um `CNAME` de `talentos` apontando para `<site>.netlify.app`.
6. No Netlify, adicionar o domínio, clicar em **Verify DNS configuration** e aguardar o HTTPS.
