# PROJECTA DESIGN INTELLIGENCE ENGINE — Arquitetura e produto comercial

Data: 28/12/2026. Pedido: Shaq. Estado: MVP funcional dentro do painel
`painel-de-repositorios` + skill `projecta-design-intelligence` + teste de campanha.
Nada aqui simula integração: o que não foi testado está marcado como futuro.

## Auditoria resumida (evidência)
- Skills locais: 81 pastas, 80 com SKILL.md em `~/workspace/custom-skills/`.
  Maioria é instrução (texto), não executor. Instalado ≠ acionado.
- Painel já tinha: estúdio canvas dentro da plataforma, agentes A/B/C,
  CRIAR COM TUDO, 30 modelos animados, anti-parecido 15 dimensões,
  referências 21st.dev recriadas com atribuição, inventário em Mais.
- Conectores testados em 28/12/2026: Adobe `connected`, Figma `connected`
  (MCP, 29 ferramentas listadas), GitHub `connected` (MCP, ferramentas de
  repo/issues/PR). Conectado não prova entitlement: Firefly já recusou
  geração em 15–16/12; GitHub conectado não prova acesso a repo privado.
- Gargalo evidenciado: repertório existia como lista/skill texto, sem
  recuperação contextual por briefing, sem catálogo tipográfico executável,
  sem memória de aprovação/rejeição alimentando a próxima peça e com
  avaliação visual fraca. Resultado: mesmas famílias tipográficas e
  composições, mesmo com anti-parecido de tokens.

## Seis módulos (entradas, saídas, validação)
1. **Visual Intelligence** — entra briefing+referências; sai análise de grid,
   hierarquia, proporção, imagem×texto, contraste, cor, espaço negativo,
   textura, luz. Valida: princípios citados, nenhuma peça protegida copiada.
2. **Typography Intelligence** — entra tom/segmento/formato; sai par
   tipográfico, escala, peso, tracking, caixa. Valida: fonte disponível de
   verdade, legibilidade mínima, diversidade vs. histórico.
3. **Art Direction Intelligence** — entra briefing analisado; sai família
   visual (Swiss Editorial, Brutalismo, Luxury Minimalism, Magazine,
   Corporate, Experimental Type, Fashion, Street, Modernist Grid,
   High-end Advertising, Cinematic, Art-driven) ou mistura intencional.
   Valida: decisão criativa própria declarada.
4. **Design Execution** — entra direção; sai peça no canvas do painel
   (motion design real, PNG/WebM/WAV) e pacote para render pesado no chat.
   Multi-output: 4:5, 9:16, 1:1, carrossel, banner; composição adaptada,
   não só redimensionada.
5. **Visual Quality Intelligence** — gate em 3 etapas: técnica
   (resolução, nitidez, corte, alinhamento), estética (hierarquia,
   contraste, tipografia, espaço, anti-genérico), consistência
   (briefing/marca). Reprovou, refaz antes de entregar.
6. **Creative Memory** — fingerprint de cada criação + aprovação/rejeição/
   ajuste registrados; próxima peça consulta e evita repetição de layout,
   composição, tipografia, paleta, posicionamento, elementos e foto.

## DESIGN LIBRARY (no painel)
Seção visual simples, sem virar dashboard: categorias Editorial, Publicidade,
Branding, Corporativo, Social premium, Apresentações, Infográficos,
E-commerce, Fotografia, Tipografia, Texturas, Motion. Cada item: prévia,
descrição, categoria, origem, licença, reutilizar/criar com ele, favoritar,
coleção. Famílias visuais selecionáveis. Três propostas por briefing:
editorial, comercial, experimental, comparáveis lado a lado.

## Anti-genérico (regra dura)
Sem card arredondado automático, sem gradiente padrão, sem glow/roxo de IA,
sem ícone genérico em excesso, sem decorativo sem função, sem preencher
espaço por preencher, sem mesma fonte/layout em todo segmento, sem imagem
artificial quando fotografia/composição gráfica resolve melhor. Priorizar
fotografia editorial, luz dirigida, textura real, contraste tipográfico,
assimetria intencional e espaço negativo.

## Produto comercial (arquitetura, sem simular)
- Hoje: interface própria (painel) + skill reutilizável por agentes Muse.
- Próximo passo real: extrair catálogo/famílias/gate para JSON versionado no
  GitHub e expor como MCP remoto próprio (ferramentas: analisar_briefing,
  buscar_referencias, propor_direcoes, avaliar_qualidade, registrar_decisao).
  Não existe ainda; exige servidor, autenticação e teste antes de vender.
- API pública e integração com agentes externos dependem desse MCP/API.
  Não declarar pronto sem teste ponta a ponta com cliente externo.
- Modelo vendável inicial continua concierge: piloto 7 dias, operação mensal,
  painel como vitrine e motor operando atrás, até o MCP existir.

## Licenças e limites
- 21st.dev: sem cópia verbatim; padrão recriado com atribuição e link.
- Repos MIT (shadcn/ui, Radix, Magic UI, Lucide, Motion, oil-motion):
  uso conforme licença, sem instalar indiscriminadamente; código de terceiro
  só executa com autorização explícita sabendo do risco.
- Scrolltide: library/assets restritos, não redistribuir; padrão recriado.
- DESIGN.md Pro/getdesign.md, Pentagram, Behance, Awwwards, BP&O,
  It's Nice That, Godly, Fonts In Use, Are.na, Adobe Stock, Figma Community:
  referência de princípio, nunca cópia de peça protegida nem scraping.
- Fotorealista/render pesado/publicação: via chat/conectores após aprovação.
