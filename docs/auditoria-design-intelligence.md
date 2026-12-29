# PROJECTA DESIGN INTELLIGENCE — Auditoria e Repertório

Data: 28/12/2026 · Auditoria em leitura. Nenhum código de terceiro foi instalado ou executado.
Fontes locais: `~/workspace/ts-spaces/painel-de-repositorios/index.html` (271.413 bytes, 2.999 linhas),
`~/workspace/custom-skills/`, `~/workspace/repos-avaliacao/`, `~/workspace/projecta-creative-engine/`
(arquitetura-e-limites.md e matriz-capacidades.md, 26/12/2026; memoria-criativa/, 27/12/2026).

## 1. Inventário real resumido por categoria

### 1.1 Painel (embutido no index.html) × disco — divergência comprovada

| Item | Painel embutido | Disco em 28/12 | Observação |
|---|---|---|---|
| Skills listadas | 78 tuplas em `SKILLS` | 81 pastas com `SKILL.md` (82 pastas) | Painel desatualizado |
| Repos | 9 em `REPOS` | 13 entradas em repos-avaliacao (4 auditorias .md + 9 itens) | — |
| Conectores | 14 em `CONNECTORS` | 14 conhecidos (matriz 26/12, não retestados ao vivo) | Conectado ≠ entitlement |
| **Total** | **101 (78+9+14)** | — | O "101/77/14/6" relatado é o snapshot do painel, não o disco |
| Modelos/templates | 30 em `TEMPLATES` | — | Scroll 8, Post 7, Criativo 6, Texto 5, Vídeo 4 |
| Design systems | 10 em `DESIGN_SYSTEMS` | — | Editorial Suíço, Minimal Gallery, Product Clean, Cinematic Dark, Bauhaus, Soft Human, Tech HUD, Bold Social, Luxury Quiet, Organic |
| Referências 21st | 16 em `REF21` | 16 em memoria-criativa/referencias-21st-texto-componentes.md | Padrões recriados, com autor/link |
| Squad | 9 em `SQUAD_AGENTS` | 6 recursos + copy/gate/variação (processo-criacao-painel) | Agentes A/B/C no estúdio |

Faltam no painel (existem no disco): `motor-conteudo-projecta`, `processo-criacao-painel`,
`tendencias-2027` e a recém-criada `projecta-design-intelligence`. O painel conta
`universal-video-examples`, que **não tem SKILL.md** (só exemplos, MIT) — ou seja, o inventário
embutido infla 1 e omite 4. Inventário é hardcoded em JS: toda skill nova exige editar o HTML à mão.

Bloqueados (6 no relato): G0DM0D3 (jailbreak/bypass, AGPL-3.0 — nunca operar),
muse-vue-ant-design-dashboard (MIT, mas Vue 2.6 EOL 31/12/2023, risco de execução reprovado — só
referência visual), app SamurAIGPT/social-post (README declara MIT sem LICENSE na raiz; SaaS
Next/Prisma/Stripe — skill segura social-post-generator ativa), app VideoAgents (GPL-3.0, 119
agentes declarados, executa comandos locais, sem modelo embutido — conector de método ativo),
código dos 8 repos opus-video (só texto instalado) e marketing.zip/resto do marketing-pack/
muse-skills-collection (intake sob demanda). Auditorias em repos-avaliacao/AUDITORIA-*.md.

### 1.2 Skills por categoria

Painel usa só 3 categorias grossas: **Vídeo 39, Marketing 32, Operação 7** (=78).
Pela matriz de 26/12 (74 pastas então): vídeo/motion/áudio ~36, **design/UI/identidade só 5**
(componentes-21st, frontend-design, hallmark, landing-page-designer, projecta-criativos),
marketing/copy/vendas 27, catálogos/roteadores 2, fora do núcleo 4.
Execução: 64 só texto (instrução), 9 com código no pacote (anything2explainer,
assembly-and-delivery, edicao-video-falado, editing-existing-footage, hallmark, hyperframes,
media-use, video-production, video-qa), 1 só exemplos. **O gargalo de design é estrutural:
há ~7× mais repertório de vídeo/marketing que de design, e quase tudo é texto que orienta o
agente — não executor visual.**

Repos em avaliação (disco): opus-video 413 MB (8 repos), VideoAgents 182 MB, ai-studio-skill
27 MB, muse-vue 16 MB, oil-motion 6,5 MB, marketing-pack 4,1 MB, G0DM0D3 3,7 MB, social-post
840 KB, muse-skills-collection 128 KB (só README), marketing.zip 1,6 MB.

### 1.3 Estúdio canvas (o que realmente renderiza)

Um único arquivo vanilla: canvas 2D (`drawScene` ~6,6 KB + `drawModelLayer` ~11,6 KB com
switch de 30 behaviors), captureStream+MediaRecorder (WebM), WebAudio (trilha), download
PNG/WebM/pacote. Sem fetch, sem localStorage/sessionStorage/IndexedDB, 1 `<img>` no arquivo
inteiro, nenhuma foto/stock/3D/mockup. Motion dos 30 modelos: só 5 tipos — stagger 12,
keyword 10, typewriter 3, badge 3, glass 2 (**stagger+keyword = 22/30**). Fontes: 18 rótulos
(fontLabel) para 10 famílias reais no JS (Inter Tight 9, Archivo 5, Inter 4, Georgia 4,
IBM Plex Mono 3, JetBrains Mono 2, Bricolage/Manrope/Playfair 1 cada). Templates por DS:
editorial-suico 5, product-clean/cinematic-dark/minimal-gallery 4, bold/organic/tech-hud 3,
bauhaus 2, soft-human/luxury-quiet 1.

## 2. Gargalo evidenciado: por que repete

Não é falta de repertório bruto; é indexação/recuperação fraca + renderer único + memória volátil.

1. **Indexação** — inventário hardcoded e já desatualizado (§1.1); 3 categorias grossas;
   `capsFor` deriva capacidades por regex sobre id+título+descrição e corta em 4; não há
   DESIGN LIBRARY indexada (referências = 16 itens 21st fixos), nem metadados de família
   visual, tipografia, fotografia, segmento ou aprovação.
2. **Recuperação** — `scoreResource` é substring keyword: palavras >3 letras do brief,
   hits×8 (teto 40) + capacidade do tipo 25 + status (instalado 15/conector 12/auditado 4)
   + licença 8 + bônus fixos (projecta-criativos +20 se "projecta", gate +18 em vídeo,
   oil/scrolltide +22, componentes-21st +14). Sem semântica, sem sinônimo, sem diversidade
   forçada além de teto 3 por capacidade. Resultado previsível: os mesmos ~10 recursos
   vencem quase todo brief — "CRIAR COM TUDO" seleciona, mas seleciona sempre parecido.
   `chooseDesignSystem` parte de base 42 para todos + keywords/afinidade; guardrail
   Projecta empurra editorial-suico/cinematic-dark/tech-hud.
3. **Skills não acionadas de verdade** — selecionar ≠ executar: `execForm` declara
   "skill de instrução, executa no chat" / "conector externo, executa no chat". No painel,
   nenhuma skill roda; quem desenha é sempre o mesmo canvas. As 64 skills-texto só têm
   efeito se o agente no chat as ler — e a prova de uso é nomear a skill, não artefato.
4. **Ferramentas** — um renderer só: `drawScene` monta a mesma estrutura (headline de
   2+2 palavras via `headline()`, microtexto, monograma) e `drawModelLayer` decora por
   cima com formas (círculo, hairlines, bento, dot pattern). Trocar behavior muda a
   decoração, não a composição/fotografia/tipografia real. Sem foto, sem 3D, sem mockup,
   sem máscara/colagem: o teto visual é "tipografia + forma geométrica em canvas".
5. **Prompt/brief** — `parseBrief` é regex de tipo/plataforma/tom; headline é fatiar o
   brief em palavras. Não há direção de arte (família visual, par tipográfico, luz,
   enquadramento) como decisão registrada antes de desenhar.
6. **Avaliação** — anti-parecido mede rótulos, não imagem: `fingerprintFor` tem 15 chaves
   (sistema, fundo, paleta, tipografia, caixa, alinhamento, composição, grid, escala,
   raio, textura, motion, narrativa, modelo, scroll) e `fingerprintDistance` é % de
   chaves diferentes, com `MIN_DISTANCE=70`. Dois layouts visualmente iguais com rótulos
   distintos passam; dois distintos com mesmos rótulos reprovam. E a memória é volátil:
   `projects=[]` em memória, sem persistência — recarregar a página apaga histórico,
   fingerprints e aprovações. Creative Memory hoje não sobrevive à sessão.
7. **Conflito interno conhecido** — projecta-criativos ainda cita serif itálica de acento;
   correção de 16/12 + gate mandam sem serifada em Reel. Gate prevalece, mas o texto
   conflitante continua indexado e pode ser recuperado.

Correção mínima (sem instalar nada): gerar inventário do disco (não hardcode), persistir
projetos/fingerprints/aprovações, fingerprint com evidência visual (thumbnail/hash
perceptual + composição), recuperação com diversidade forçada por família visual, e
renderer com pelo menos foto/máscara/mockup além de forma+tipo. A skill
projecta-design-intelligence (criada 28/12) ataca direção/gate/memória no chat; o painel
ainda não a conhece.

## 3. Repos/ferramentas citados: licença, risco, uso recomendado

Sem instalar nem executar código. Licenças conferidas em fonte oficial/primária quando possível.

| Item | O que é | Licença | Risco | Uso recomendado |
|---|---|---|---|---|
| getdesign.md / DESIGN.md Pro / Slides Studio | Serviço VoltAgent: catálogo de DESIGN.md (análise de sites) + templates de slides; Pro pago (preço visto: US$199/ano; 750 arquivos, 156 templates) | Licença própria: usar em projetos pessoais/comerciais/cliente e dar a agente de IA; **proibido** revender/redistribuir/republicar, treinar modelo, montar diretório concorrente; manter linhas analyzedBy/source/license. Marcas/fontes dos analisados não são licenciadas | Copiar DESIGN.md de marca alheia = vestir identidade de terceiro; schema instável (alpha) | Usar o **formato** DESIGN.md para a Projecta/cliente (tokens próprios); arquivos deles só como estudo interno com atribuição, nunca redistribuir na biblioteca |
| awesome-design-md (VoltAgent) | Coleção gratuita GitHub de DESIGN.md | MIT (repo); conteúdo descreve marcas de terceiros | Idem acima | Referência de estrutura/seções; não clonar identidade |
| shadcn-ui/ui | Componentes React/Tailwind copy-paste (registry), base Radix/Base UI | MIT © shadcn | Visual padrão shadcn = cara genérica se não restilizar; exige stack React | Régua de primitivos/tokens; no painel vanilla, recriar padrão; em app React, copiar e restilizar com tokens Projecta, manter aviso |
| radix-ui/primitives | Primitivos headless acessíveis (dialog, popover, menu…) | MIT | Nenhum visual próprio — não resolve direção de arte | Base de acessibilidade/comportamento quando houver React; no vanilla, checklist de foco/teclado/estados |
| magicuidesign/magicui | 150+ componentes animados de landing (marquee, beam, bento, ticker) | MIT © Magic UI (versão free; Pro tem termos próprios) | Efeito pronto = assinatura reconhecível/genérica; glow/beam em excesso | Extrair 1 efeito por peça, recriar no canvas/tokens, manter aviso se copiar código |
| lucide-icons/lucide | Ícones SVG stroke | ISC (parte derivada do Feather: MIT © Cole Bemis) | Ícone genérico em excesso vira cara de template | Ícone funcional pontual com aviso ISC/MIT no pacote; nunca emoji como ícone |
| motiondivision/motion | Motion (ex-Framer Motion): animação React/JS, layout/presence/scroll | MIT © Motion B.V./Framer | Dependência React; motion sem função distrai | Referência de easing/spring/layout; no painel, traduzir para rAF/Anime.js com reduced-motion |
| 21st.dev | Marketplace 12k+ componentes React/shadcn, temas, templates, MCP/CLI, IA | **Por componente/autor** (alguns MIT, outros sem licença clara); Termos: conteúdo é dos autores/21st Labs, demos/previews são da 21st; proibido scraping, treino de IA, redistribuir/vender sem autorização; copiar p/ outro meio exige link visível à página original | Maior risco de licença do conjunto; preview ≠ código licenciado | Já adotado certo: padrão recriado do zero + atribuição nome/link (16 refs); código verbatim só com licença clara do componente |
| MockyMax | **Não identificado com fonte confiável.** Busca achou "eigdoyr/mockymax" (GitHub, free mockup generator, TypeScript, atualizado jun/2026, 1 estrela) e "MockMax" (Studio Schmitz, mockups fotográficos PSD) e Mockey AI — nenhum confirma ser o do print | Desconhecida | Nome ambíguo; instalar pelo nome é chute | Marcar não identificado; pedir URL/print com domínio antes de qualquer uso |
| Perspective Mockup Generator | **Não identificado** como produto único: é descrição genérica (Snap Frame no Figma, DreamCut, Perspecto, ImageOnline, Galaxy of Tools fazem isso) | Varia por ferramenta | Idem | Não tratar como ferramenta; se a função importa, implementar homografia 4 pontos no próprio canvas/Figma com screenshot do cliente |
| Blender 3D Pipeline | Blender (modelagem/UV/material/luz/render Eevee/Cycles) como pipeline de mockup 3D | GPL v2+ (binários GPL v3+); **o que você cria é seu** — renders/.blend livres p/ uso comercial; script bpy publicado deve ser GPL-compatível; assets de terceiros mantêm licença própria | Curva/peso de render; VM sem GPU forte; add-on de terceiro com licença própria | Rota premium p/ mockup/packshot quando canvas não basta; cenas próprias, assets licenciados; não prometer tempo real |
| Bulk Mockups | Provável Bulk Mockup (bulkmockup.com): plugin Photoshop que troca Smart Objects em lote (PSD), assinatura ~US$10–15/mês; exige Photoshop CC 2022+. Também há "Mockaps.com Bulk Mockup Generator" web | Comercial/proprietário; templates PSD têm licença própria | Sem Photoshop no fluxo atual (Shaq no iPhone); template sem licença contamina entrega | Só se houver Photoshop + PSDs licenciados; alternativa: lote próprio canvas/Figma com artes do cliente |

## 4. Repertório: princípios extraíveis e limites

Regra geral: repertório ensina princípio (grid, hierarquia, ritmo, luz, sistema), nunca
fornece asset. Inspirar-se ≠ licenciar: foto, ilustração, fonte, logo e layout distintivo
continuam do autor; "mudei 30%" não é critério jurídico. Registrar fonte+link+princípio
extraído na DESIGN LIBRARY; não baixar/redistribuir acervo (scraping proibido nos termos
da maioria).

| Fonte | Princípio extraível p/ Projecta | Limite |
|---|---|---|
| Pentagram | Identidade como sistema: ideia única que se desdobra em aplicações; tipografia confiante, grade rigorosa, case apresentado como sistema | Trabalho de cliente protegido; escala de recurso irreal p/ PME — extrair método, não peça |
| Behance | Case longo: processo→aplicações→consistência entre entregáveis; sequenciamento de apresentação | Qualidade/contexto variam; thumbnail esconde brief/restrição; nada reutilizável sem licença do autor |
| Awwwards | Motion/WebGL/scroll com direção; navegação como experiência; júri como filtro | Peso/performance mobile e acessibilidade costumam sofrer; testar no celular antes de imitar |
| BP&O | Crítica de identidade/packaging: ligar conceito, material, tipografia e posicionamento | Leitura editorial seletiva; imagens dos projetos são dos estúdios |
| It's Nice That | Descoberta cross-disciplinar (ilustração, foto, editorial) p/ sair do repertório repetido | Nem tudo é design aplicado; direitos das imagens são dos criadores |
| Godly | Curadoria diária de sites (sucessor Recent Design segundo catálogos) — padrões de landing/OG | Verificar domínio atual antes de citar; screenshot não é licença |
| Fonts In Use | Par tipográfico em contexto real, com crédito; vocabulário de uso (poster, embalagem, sinalização) | Saber o nome da fonte **não** licencia uso — conferir licença da fonte (logo/web/app) |
| Are.na | Coleção de pesquisa interdisciplinar, conexões entre referências, anti-feed de tendência | Conteúdo de terceiros; board público não transfere direito |
| DESIGN.md (formato) | Marca como contrato executável p/ agente: tokens YAML + prosa (cor, tipo, spacing, componentes, do/don't) | Spec alpha/instável; arquivo grande consome contexto; arquivo de marca alheia ≠ identidade própria |
| Adobe Stock | Foto/vetor/vídeo/3D licenciável p/ campanha com luz/composição profissional | Standard: marketing até 500 mil reproduções, sem merch/template onde o asset é o valor, nunca logo/trademark; Extended p/ merch/template; editorial não vai p/ anúncio; comp só preview |
| Figma Community | UI kits/templates/mockups editáveis; estudar estrutura de arquivo/variáveis | Free file = CC BY 4.0 (uso comercial com crédito, não é domínio público); criador pode adicionar termos; pago = licença própria (output significativamente diferente, sem revenda); CC BY não licencia marca/logo de terceiros no arquivo |

## 5. Limites desta auditoria

- Contagens do painel são do HTML em disco em 28/12; se o painel foi republicado depois,
  conferir de novo. Conectores não foram retestados ao vivo (status herdado da matriz 26/12).
- Preços/planos externos (getdesign.md Pro, Bulk Mockup, 21st) são os vistos na busca em
  28/12/2026 e mudam; licença de componente 21st/Figma/Stock é por item — conferir na
  página do item antes de cliente.
- MockyMax e Perspective Mockup Generator ficam **não identificados** sem URL do print;
  Bulk Mockups é identificação provável, não confirmada.
- Nada aqui autoriza instalar/executar código de terceiro: isso segue exigindo autorização
  explícita do Shaq sabendo do risco, item a item.
