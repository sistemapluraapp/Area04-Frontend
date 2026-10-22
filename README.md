# Area04-Frontend

Frontend da **Área 04 (Administrativa — ADM)** da Plura — Next.js 15 (export estático) em
Cloudflare Pages (projeto `area04-frontend`). Painel interno da equipe, consumindo o Area04-Backend.

## Telas
Acesso: `/login`, `/esqueci-senha`, `/redefinir-senha`, `/aceitar-convite` (admins entram só por
convite; `/signup` apenas avisa isso) · `/` leva à primeira tela permitida.

Painel: `/dashboard` · `/infraestrutura` · `/eventos` · `/contas` · `/convites-gov` · `/moderacao` ·
`/comentarios` · `/denuncias` · `/certificados` (modelo antigo) · `/certificacoes`,
`/certificacoes/editar` · `/certificacoes-pagina` · `/certificacoes-inscricoes`(`/ver`) ·
`/acessibilidade` (recursos e grupos) · `/filtros` (necessidades do perfil) · `/catalogo` ·
`/etiquetas` · `/comunicacao` · `/termos` · `/administradores` · `/landing/*` (CMS da landing)

Cada tela aparece só para quem tem a permissão correspondente (o backend também confere).

## Estrutura
```
src/app/              telas
src/components/       AdminNav, PaginaAdmin, EmpreendimentosMap (Leaflet), EditorRico…
src/landing/adm/      CMS da landing: editor visual, mídia, inscritos, métricas
src/landing/shared/   renderizador de blocos (cópia em Area01-Frontend/src/landing/shared)
src/lib/api.ts        cliente HTTP (Bearer, refresh automático)
```

## Rodar localmente
```
npm install
NEXT_PUBLIC_BACKEND_URL=http://localhost:8787 npm run dev
npm run build
```

## Variáveis
| Nome | Descrição |
|---|---|
| `NEXT_PUBLIC_BACKEND_URL` | URL do Area04-Backend |
| `NEXT_PUBLIC_AREA01_URL`, `NEXT_PUBLIC_AREA03_FRONTEND_URL` | Links para o site público e a Plura Gov |

`NEXT_PUBLIC_SUPABASE_URL`/`_ANON_KEY` do `.env.example` não são usados pelo código atual.

## Segurança
A proteção do painel é o login de administrador + permissões por funcionalidade no backend.
Cloudflare Access na frente do painel ainda não foi configurado.

## Deploy
Push em `main`/`claude/great-franklin-kisti3` → Pages `area04-frontend`; branches de teste → branch `teste`.
Secrets: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
