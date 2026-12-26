# Talentos Café Bugado

[![CI](https://github.com/Comunidade-Cafe-Bugado/talentosComunidade/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Comunidade-Cafe-Bugado/talentosComunidade/actions/workflows/ci.yml)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](LICENSE)

Página de cadastro dos membros da comunidade Café Bugado.

**Acesse: [talentos.cafebugado.com.br](https://talentos.cafebugado.com.br)**

![Página inicial do Talentos Café Bugado](docs/images/talentos.png)

## Funcionalidades

- Cadastro com validação de cada campo
- Aviso quando nome, e-mail, LinkedIn ou GitHub já estão cadastrados
- Layout para celular, tablet e desktop

## Tecnologias

React 19, TypeScript, Vite 8, Tailwind CSS 4, React Hook Form, Zod e Supabase.

## Como rodar

Você precisa do [Node.js](https://nodejs.org/) 22.12 ou superior, do [pnpm](https://pnpm.io/installation) e de um projeto no [Supabase](https://supabase.com/).

```bash
git clone https://github.com/Comunidade-Cafe-Bugado/talentosComunidade.git
cd talentosComunidade
pnpm install
cp .env.example .env
```

1. No Supabase, abra o **SQL Editor** e execute o arquivo [sql/schema.sql](sql/schema.sql).
2. Preencha o `.env`:

   | Variável | Valor |
   |---|---|
   | `VITE_SUPABASE_URL` | Endereço do projeto no Supabase |
   | `VITE_SUPABASE_ANON_KEY` | Chave pública (`anon`) do projeto |

3. Rode `pnpm dev` e abra http://localhost:5173

Use um projeto de testes, nunca o banco de produção. Não coloque a chave `service_role` neste projeto: tudo que começa com `VITE_` fica visível no site.

## Scripts

| Comando | O que faz |
|---|---|
| `pnpm dev` | Inicia o servidor de desenvolvimento |
| `pnpm build` | Verifica os tipos e gera a versão de produção em `dist/` |
| `pnpm preview` | Abre localmente a versão gerada |
| `pnpm lint` | Verifica o código com o ESLint |

## Contribuição

Para participar, chame um dos [líderes do projeto](https://github.com/Comunidade-Cafe-Bugado/.github/blob/main/CONTRIBUTING.md#líderes). Depois, crie sua branch a partir da `develop` e abra o pull request para ela. O passo a passo está no [guia de contribuição](https://github.com/Comunidade-Cafe-Bugado/.github/blob/main/CONTRIBUTING.md).

Para falhas de segurança, use o [relato privado](https://github.com/Comunidade-Cafe-Bugado/talentosComunidade/security/advisories/new).

## Licença

Distribuído sob a licença [MIT](LICENSE). Feito pela [Comunidade Café Bugado](https://cafebugado.com.br).
