# Frota Radical: contexto do projeto

Aplicação web (PWA) de gestão da frota da **Escola de Condução Radical** (Radical e Pátria; 76 veículos, de motas a pesados e tratores; ~25 instrutores e ~4 pessoas de gestão). Em produção em `https://frotaradical.pt` (instrutores) e `https://gestao.frotaradical.pt` (gestão).

O utilizador (responsável técnico da escola) fala **português de Portugal**. Responder sempre em pt-PT, com acentos corretos, de forma direta. Texto visível ao utilizador, incluindo mensagens de erro da API, leva acentos.

## Stack
- **Cloudflare Workers** (Hono + TypeScript) serve a API e o site; **D1** (SQLite, Drizzle ORM); **R2** (documentos, fotos, cópias de segurança); **Cron** diário às 07:00 UTC.
- Frontend: React + Vite (PWA), sem bibliotecas de UI. Tipos de letra locais (`@fontsource-variable`) por causa da CSP estrita (`public/_headers`).
- Testes: `npm test` (vitest, 38), `node scripts/teste-integracao.mjs` com `wrangler dev` a correr (170 verificações ponta a ponta), `npm run typecheck`. Correr tudo antes de cada commit.

## Estrutura
- `src/worker/` API: `index.ts` (rotas), `auth.ts`, `db/schema.ts`, `routes/*`, `lib/*` (segurança, push, notificações, depósito, sessões, palavras-passe).
- `src/web/` interface: `main.tsx`, `pages/*`, `lib/*` (fila offline, documentos offline, push), `styles.css`.
- `migrations/` (Drizzle, 0000 a 0006). `data/importacao-veiculos.sql` (76 veículos importados). `docs/` (plano, análise, migração, emails, notificações). `public/brand/` (logótipos e ícones da escola).

## Decisões de desenho (não reverter sem falar com o utilizador)
- **Dois acessos**: gestão por Cloudflare Access (código por email) em `gestao.frotaradical.pt`; instrutores com utilizador `nome.apelido` e palavra-passe própria em `frotaradical.pt` (PBKDF2 com segredo `SENHA_PEPPER`, bloqueio 5 falhas/15 min, sessão de 14 dias, mudança obrigatória no 1.º acesso). Uma conta nunca vale no endereço do outro tipo.
- **Instrutores nunca veem valores em euros** nem dados de gestão: a API filtra por perfil (`lib/dto.ts`, `ocultarAoInstrutor`), não só o ecrã. Só veem documentos de bordo (DUA, apólice, recibo do seguro, ficha de inspeção).
- **Instrutor com 0 ou 1 veículo atribuído** pode registar (abastecimento, avaria, verificação) noutro veículo ativo; com 2 ou mais só nos seus. Aplicado no servidor; fica na auditoria.
- **Depósito de gasóleo**: movimentos só se acrescentam (correção = movimento inverso); nível calculado; custo médio ponderado; abastecimento "do depósito" cria a saída.
- Registos dos instrutores levam `clienteId` (idempotência) e vão por fila local quando não há rede; fotos de avarias seguem juntas.
- Edições concorrentes de veículos: campo `versao`, 409 se alterado entretanto.
- Documentos e fotos validados pelo conteúdo real (`lib/ficheiros.ts`), nunca pelo tipo declarado.

## Cuidados
- O `wrangler.jsonc` **do repositório** tem um `database_id` de exemplo; o do computador do utilizador tem o real (`bb7a94e8-ad8f-4195-966e-197274e1dc62`), as rotas dos dois endereços, `workers_dev: false` e as variáveis de Access. **Não sobrescrever o ficheiro local.**
- **Segredos** (só nomes): `SENHA_PEPPER`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `RESEND_API_KEY` (por registar). Registam-se com `npx wrangler secret put NOME`. **Nunca pedir nem aceitar segredos no chat**; se o utilizador os colar, dizer para os trocar.
- Windows/PowerShell: se `npm` for bloqueado, `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`. O `package-lock.json` local muda com `npm install` e bloqueia o `git pull` (`git checkout -- package-lock.json` resolve).
- Migrações: `npm run db:migrate:remote`. SQLite não aceita `ADD COLUMN` com valor por omissão calculado em tabelas com linhas.
- Nos testes locais usar uma pasta nova em `--persist-to` em vez de apagar `.wrangler/state`.

## Publicar
```powershell
git pull
npm install
npm run db:migrate:remote   # se houver migrações novas
npm run deploy
```
Depois de publicar, os telemóveis dos instrutores precisam de fechar e abrir a app para receber a versão nova.

## Estado e por fazer
Feito: acesso e segurança, veículos (criar, editar, duplicar, lote, abater, importar CSV, QR, foto), ficha completa, conjuntos, depósito, avarias com fotos e notificações push, verificação diária, documentos de bordo offline, auditoria, cópias semanais, utilizadores.
Por fazer:
1. **Emails (Resend)**: código pronto; falta a conta, o domínio verificado e `RESEND_API_KEY` (`docs/EMAILS.md`). O diagnóstico está em Sistema.
2. **Dados reais**: o tipo e a categoria dos 76 veículos foram inferidos; faltam seguros, IUC e IPO de cada veículo (daí o painel de prazos estar a zero). O utilizador tem ficheiros em `C:\Bruno\DashBoard\FROTA` para importar.
3. Rever a segurança das palavras-passe (PBKDF2 limitado a 100 000 iterações no Workers; Argon2 exigiria plano pago).
4. Ativar a verificação em dois passos na conta Cloudflare e na caixa partilhada `it@eradical.pt`; `npx wrangler logout` no fim.
