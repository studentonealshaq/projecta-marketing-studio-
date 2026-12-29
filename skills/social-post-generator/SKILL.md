# Social Post Generator

Gerador de posts nativos por plataforma, inspirado no conceito do repositório SamurAIGPT/social-post (README declara MIT, sem arquivo LICENSE na raiz auditada em 27/12/2026; nenhum código do repositório foi copiado ou executado).

## Quando usar
Pedido de post para LinkedIn, X/Twitter, Instagram, Facebook, Reddit, Threads ou LINE a partir de tema, briefing ou referência.

## Fluxo
1. Identificar plataforma, objetivo, público, tom, idioma e limite de caracteres. Se faltar essencial, uma pergunta por vez; senão deduzir do briefing/marca.
2. Gerar versão nativa da plataforma: gancho nos primeiros caracteres, corpo escaneável, CTA único, hashtags só se fizer sentido na plataforma, emojis com moderação e título/headline opcional.
3. Respeitar limites: X 280 caracteres salvo pedido contrário; LinkedIn profissional sem hashtag excessiva; Instagram legenda com quebra e CTA direct/comentário; Reddit título claro sem clickbait.
4. Entregar prévia em mockup textual da plataforma e texto copiável separado.
5. Publicar/agendar só com aprovação explícita do texto exato e via conector real; sem conector, pacote manual pronto. Nunca simular publicação.

## Limites honestos
O app original é SaaS Next.js com Prisma/Postgres, NextAuth Google, Stripe e MuAPI, exigindo chaves e banco. Não está instalado nem rodando; esta skill é o subconjunto seguro em texto. Rodar o app exige autorização explícita sabendo do risco de execução de código de terceiros, além de credenciais próprias via cofre seguro.
