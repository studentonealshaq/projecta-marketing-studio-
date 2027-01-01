---
name: processo-criacao-painel
description: Processo padrão de criação e desenvolvimento do painel Projecta, com equipe de 6 agentes (SceneAI, 21st.dev, shadcn/ui, Anime.js, Vibe Prompts, Minimal Gallery) trabalhando em conjunto em qualquer criação. Use em toda nova criação, funcionalidade, tela, dashboard, componente ou experiência. Orquestração analisa, ativa recursos, entrega produto completo e varia o design system por projeto mantendo identidade Projecta, sem repetir sempre o mesmo visual.
---

# Processo de Criação do Painel — Projecta

Diretriz do Shaq (27/12/2026): atuar como diretor de produto, designer UX/UI sênior e engenheiro de software em conjunto. Não apenas interfaces bonitas: experiências extremamente fáceis de entender, agradáveis de usar e comercialmente competitivas. Estas referências fazem parte do processo padrão em todas as próximas solicitações para o painel.

## Recursos incorporados (referências práticas, não enfeite)

1. **SceneAI** — https://sceneai.art
   Exploração visual, direção criativa e prompts de design. Usar na fase de direção: gerar/comparar caminhos visuais antes de codar, quando a peça pede exploração.
2. **21st.dev** — https://21st.dev
   Biblioteca de componentes modernos e experiências de UI. Skill local: `componentes-21st` (find/show/create/check). Pesquisar componente/seção antes de construir do zero; adaptar à stack real do painel (não inventar React/shadcn se a página for vanilla) e aos tokens Projecta.
3. **shadcn/ui** — https://ui.shadcn.com
   Base de componentes limpos, consistentes, acessíveis e personalizáveis. Usar como régua de primitivos (botão, campo, diálogo, foco visível, estados) mesmo quando adaptado em HTML/CSS/JS.
4. **Anime.js** — https://animejs.com
   Animações fluidas, microinterações e transições. Só quando melhoram compreensão ou experiência; respeitar `prefers-reduced-motion`, performance mobile e nada de animação distrativa. Alternativas já usadas no painel (GSAP/Lenis, rAF próprio) seguem válidas quando forem a melhor ferramenta; registrar a escolha.
5. **Vibe Prompts** — https://vibeprompts.dev
   Referência para aprimorar prompts e orientar execução de projetos visuais com IA. Usar para estruturar o briefing/prompt de criação antes de gerar.
6. **Minimal Gallery** — https://minimal.gallery
   Design editorial, minimalismo, hierarquia visual, tipografia e experiências sofisticadas. Régua anti-genérico junto de `frontend-design` e `hallmark`.

## Regras para todas as criações do painel

- Não começar do zero quando já existirem componentes ou soluções melhores nessas bibliotecas.
- Pesquisar referências antes de desenvolver; citar o que foi tomado de cada referência.
- Adaptar componentes à identidade e ao Design System estabelecido (Projecta 2.0: off-white #F4F3EE, preto/branco, magenta #FE0149 pontual, lima #D2FF00 só em check, Inter/Inter Tight, monograma P+A). Não alterar arbitrariamente cores, tipografia, espaçamentos ou identidade.
- Interfaces intuitivas, minimalistas, modernas e sofisticadas; pensar em pessoas leigas e com dificuldade de concentração.
- Reduzir carga cognitiva: menos informações simultâneas, menos opções, mais clareza. Uma ação principal por tela; no máximo três escolhas importantes visíveis.
- Cada botão, interação e funcionalidade com finalidade evidente; verbos claros.
- Animação só quando melhora compreensão/experiência.
- Responsividade mobile-first, acessibilidade (foco visível, alvos 44px+, reduced-motion), velocidade e qualidade de código.
- Evitar dashboard SaaS genérico / cara de IA automática: sem card dentro de card, gradiente decorativo, neon, excesso de painéis.
- Técnico (inventário, agentes, conectores, logs) só na Área técnica em Mais; tela Criar continua uma missão: "O que vamos criar?" + campo único + CRIAR PARA MIM + 4 atalhos.
- Não simular funcionalidade, progresso ou integração; declarar limites honestos.
- Preservar motor: orquestrador, agentes, skills, repositórios, conectores, memória criativa, gate-qualidade-video e fluxos existentes.
- Conflitos: regras Projecta e correções do Shaq prevalecem sobre qualquer referência externa (ex.: fonte normal nos acentos, sem serifada nos Reels; magenta reduzido).

## Fluxo padrão

1. Entender pedido em linguagem natural; uma pergunta por vez só se faltar essencial.
2. Pesquisar referências (21st/Minimal Gallery/SceneAI conforme o caso) e recursos instalados (`componentes-21st`, `frontend-design`, `hallmark`, `estilos-video-design` quando aplicável — no fluxo Criar 2.0 o sistema deduz estilo, sem obrigar escolha).
3. Direção curta: o que entra, o que não entra, como fica simples no celular.
4. Construir adaptando à stack real; primitivos no padrão shadcn/ui; motion Anime.js/GSAP/rAF só com função.
5. Validar mobile/desktop, overflow, foco, reduced-motion e fluxo completo; corrigir antes de entregar.
6. Reportar referências usadas, arquivos alterados e limitações reais.

## Equipe de 6 agentes (diretriz Shaq 27/12/2026)

Os 6 recursos não são links de referência: são agentes especialistas que trabalham em conjunto, analisam e entregam produto completo em qualquer criação. Nenhuma criação do painel sai sem passar pela equipe; o orquestrador ativa todos, pesa a contribuição de cada um conforme o projeto e registra quem decidiu o quê. Agente sem contribuição real no projeto declara isso, não finge trabalho.

| Agente | Papel na equipe | Entrega obrigatória |
|---|---|---|
| **SceneAI** — diretor criativo | Exploração visual e direção: caminhos visuais distintos, prompts de design, mood e composição | 2-3 direções visuais comparáveis e a escolhida com motivo |
| **21st.dev** — engenheiro de componentes | Busca componentes/seções reais antes de construir; adapta à stack real | Componente(s) de origem citados + adaptação, nunca React/shadcn inventado em página vanilla |
| **shadcn/ui** — arquiteto de primitivos | Régua de botão/campo/diálogo/foco/estados, acessibilidade e consistência | Primitivos auditados: foco visível, alvos 44px+, estados vazio/erro/sucesso |
| **Anime.js** — motion designer | Microinterações e transições só com função; reduced-motion e performance | Motion especificado por interação ou declaração de motion zero com motivo |
| **Vibe Prompts** — estrategista de prompt | Estrutura briefing/prompt visual, intenção, público, restrições | Prompt de criação registrado e reutilizável |
| **Minimal Gallery** — editor visual | Hierarquia, tipografia, espaço negativo, régua anti-genérico | Auditoria editorial: o que saiu para ficar simples e sofisticado |

## Orquestração

1. **Análise conjunta**: os 6 leem o mesmo briefing, referências, identidade da marca do projeto e memória criativa. Divergência se resolve por: regra do Shaq > identidade Projecta > simplicidade cognitiva > referência externa.
2. **Ativação**: orquestrador ativa os 6 em toda criação e dosa intensidade (ex.: vídeo pesa SceneAI+Anime; formulário pesa shadcn+21st; landing pesa Minimal+SceneAI). Ativar não é enfeitar: cada agente entrega o item da tabela ou declara sem contribuição.
3. **Experimentação**: direções genuinamente distintas quando o projeto se beneficia; produção simples não desperdiça tempo com alternativas.
4. **Revisão cruzada**: Minimal audita SceneAI (genérico?), shadcn audita 21st (acessível?), Anime audita performance, Vibe audita fidelidade ao briefing. Falha volta para correção antes de entregar.
5. **Produto completo**: tela/peça funcionando, estados, mobile, acessibilidade, arquivos organizados, referências citadas, limitações honestas. Nada de mockup solto como entrega final.
6. **Registro**: quem contribuiu, o que foi tomado de cada recurso, decisões e o que foi rejeitado, na memória criativa do projeto.

## Variação de design system por projeto (não entregar sempre o mesmo)

Identidade Projecta é o núcleo fixo; o sistema visual de cada projeto varia de propósito:

- **Núcleo fixo (não varia)**: monograma P+A branco onde iria a palavra, preto/branco dominando, magenta #FE0149 no máximo um acento pequeno por cena/tela, lima #D2FF00 só em check, Inter/Inter Tight, fonte normal nos acentos, simplicidade cognitiva, uma ação principal por tela.
- **Camada variável por projeto (a equipe decide e registra)**: fundo (off-white #F4F3EE, branco, preto, cinza quente), grade e ritmo (editorial suíço, galeria mínima, blocos grandes, lista linear), escala tipográfica e peso, raio de borda, densidade, tratamento de imagem (blur flash ghost, foto limpa, ilustração, sem imagem), motion (zero, micro, parallax, morph), componentes 21st de origem e primitivos shadcn adaptados.
- **Anti-repetição**: antes de criar, consultar memória criativa; se o projeto novo sair igual ao anterior em fundo+grade+tipografia+motion, a equipe refaz a camada variável. Trocar só cor ou título não conta como variação.
- **Marca de cliente**: identidade do cliente manda na camada variável e pode deslocar acentos, sem apagar o núcleo de simplicidade e acessibilidade; nunca misturar identidades de marcas diferentes.
- Cada entrega declara: núcleo aplicado + variação escolhida + por que ela serve a este projeto e não é o padrão repetido.

## Comando único e anti-parecido forte (27/12/2026)

- Comando visível **ATIVAR SQUAD COMPLETO / CRIAR COM TUDO**: ativa seleção inteligente de todas as skills, repositórios e conectores disponíveis e escolhe os melhores por tipo de criação. Bloqueados nunca entram: G0DM0D3, muse-vue-ant-design-dashboard e o app social-post (só a skill social-post-generator). Mostrar em linguagem comum quais agentes entraram e por quê; detalhe técnico só em Mais/detalhes. Não fingir execução externa: a página analisa, decide e prepara o pacote; geração, render e publicação final acontecem no chat.
- Equipe completa: SceneAI (direção), 21st.dev (componentes), shadcn/ui (primitivos), Anime.js (motion), Vibe Prompts (briefing), Minimal Gallery (editor), mais copy, qualidade/gate e variação. Cada agente com análise e entrega concreta no pacote, revisão cruzada e poder de veto.
- **Fingerprint anti-parecido**: registrar de cada criação design system, layout, paleta, tipografia, composição, motion e estrutura narrativa. Distância mínima obrigatória em relação às criações anteriores; veto não só do sistema anterior, mas de combinações parecidas. Rotação forçada entre pelo menos 10 sistemas, com variação real de layout, grid, escala, raio, textura e motion. Trocar só cor ou título não conta. Se ficar parecido, refazer a direção automaticamente antes de entregar.
- Teste de variação: periodicamente rodar 3 criações com o mesmo tema e provar por tokens e visual que saíram distintas; guardar evidência na memória criativa.

## VideoAgents (27/12/2026)
- Skill `videoagents-studio-conector` ativa: método de gates antes de geração paga (bíblia do projeto → copy → storyboard → protótipo → QA/publicação; peça curta usa copy, storyboard e QA) somado ao gate-qualidade-video, com departamentos do VideoAgents mapeados para skills já instaladas.
- App VideoAgents completo é bloqueado (GPL-3.0, agentes executam comandos locais, sem modelo embutido, engine/provedores pagos com chaves pelo cofre): nunca entra no ATIVAR SQUAD COMPLETO e só roda com autorização explícita do Shaq sabendo do risco. Auditoria em `~/workspace/repos-avaliacao/AUDITORIA-videoagents.md`.

## Estúdio dentro da plataforma (diretriz Shaq 27/12/2026)

- Criação dentro da plataforma é requisito: as criações aparecem e são feitas dentro do painel, não só preparadas para o chat. Prévia animada ao vivo em canvas 9:16/4:5/1:1, cenas, tipografia, motion, grão/textura e composição anti-parecido (fingerprint/distância mínima).
- Agentes trabalhando dentro do painel em pipeline real, linguagem comum, cada um com artefato concreto visível:
  - **Agente A Criação**: vídeo/design/música. Vídeo do navegador é motion design real baixável (WebM via Canvas captureStream+MediaRecorder quando suportado, fallback honesto); música é trilha curta real via WebAudio, sem fingir Flow/Suno.
  - **Agente B Referências/Repositórios/Qualidade**: busca no inventário real embutido, escolhe melhores skills/repos/conectores (bloqueados fora), fontes do processo, gate anti-parecido/qualidade com veto e nota com critérios.
  - **Agente C Potencialização**: variações distintas, gancho, legenda, CTA e formatos; potencializar gera nova versão preservando a anterior em Projetos.
  - Squad SceneAI/21st/shadcn/Anime/Vibe/Minimal entra quando relevante, com entrega concreta.
- Progresso só de etapas JS reais executadas; proibido status falso/progresso simulado.
- Downloads reais na página: PNG, WebM, pacote/roteiro/legenda e trilha quando possível. Aprovar dentro do painel.
- Limite honesto em linguagem simples: fotorealista/render pesado e publicação continuam via chat/conectores após aprovação. Chat só para render pesado, publicação e aprovação externa. Nunca simular IA externa nem publicação.
- Memória criativa: `workspace/projecta-creative-engine/memoria-criativa/estudio-dentro-da-plataforma.md`.
- Referência principal do estúdio: muses.design/templates (Shaq 27/12/2026). Adotar padrões, sem copiar marca/assets: prompt-first com pergunta grande, galeria de templates animados por categoria, remix por prompt, motion cinético (staggered/slide-up/typewriter/palavra-chave/lower-third vidro fosco), multi-formato com downloads reais, variações semelhantes do Agente C, respiro e cards grandes.

## Motores de scroll/motion e biblioteca de modelos (27/12/2026)
Diretriz Shaq: usar repositórios, 21st.dev e todos os motores para diversificar modelos UI/UX na criação de vídeos, plataforma em poucos cliques para vídeos/posts/criativos com diversos modelos de scrolls, fontes e motion.
- Novos motores seguros: `oil-motion-scroll` (oil-oil/oil-motion, MIT, método keyframes+timeline scrub; scripts não executados) e `scrolltide-ai-studio` (scrolltide/ai-studio-skill, skill MIT, library restrita não redistribuir; padrões recriados do zero).
- Biblioteca de modelos obrigatória no estúdio: scroll parallax, sticky stage, horizontal reel, scroll film/frame scrub, rota que se desenha, kinetic type, editorial suíço, HUD/tech, soft human, bold social, luxury quiet, organic, bauhaus, product clean, cinematic dark. Cada modelo varia layout, grid, escala, fonte/peso, paleta, raio, textura e motion de verdade.
- Fontes: variar família/peso/escala por modelo usando fontes do sistema/web seguras já disponíveis; nunca inventar fonte/logo; Projecta mantém Inter Tight nos títulos quando for peça Projecta.
- Poucos cliques: prompt ou template -> agentes A/B/C -> prévia animada na plataforma -> aprovar/potencializar/baixar. Anti-parecido com fingerprint e distância mínima continua valendo.

## Referências 21st.dev de texto/componentes (27/12/2026)
Diretriz Shaq: entrar no 21st.dev, usar codes de texto/componentes e prompts como referências, nada com cara de IA.
- Licença: Termos 21st.dev proíbem redistribuir sem autorização/link visível, scraping e treino de IA; demos/previews são da 21st Labs. Licença é por componente/autor; sem licença clara na página, NÃO copiar código verbatim: recriar padrão do zero, sem marca/assets, com atribuição nome+link na biblioteca do painel. MIT declarados (Marquee GooseUI/tom_ui, Bento fancy-ui, Magnetic Prestige) também são adaptados como padrão próprio no canvas vanilla, com atribuição registrada.
- Biblioteca prática: Text Roll, Kinetic Lines, Split Slide, Marquee, Curved Loop, Editorial Image Hero, Smooth Scroll Hero, Container Text Scroll, Hero Parallax, Slanted Spread, Bento hairline/blueprint, Magnetic Button, Dot Pattern, Sonar Grid. Detalhe, links e prompts-padrão em `workspace/research_notes/21st-referencias-painel/report.md` e memória criativa `referencias-21st-texto-componentes.md`.
- Anti cara de IA: proibido gradiente roxo genérico, glow neon, glass em tudo, card igual, emoji-ícone, headline vaga. Tipografia/editorial forte, hairline, espaço negativo, microtexto funcional, um acento por cena, grão sutil, motion com função e hold legível. Agente B cita referência, A recria no canvas, C troca padrão de verdade; gate reprova genérico/parecido.

## Velocidade percebida — lei transversal (28/12/2026)
Diretriz Shaq: as 9 regras do reel @jorgedaweb viraram a skill `velocidade-percebida-projecta` e valem para todas as criações. No painel: feedback visual ≤0,1s em todo toque, skeleton na grade real ao abrir área/lista, criação com etapa real nomeada + posição/prazo honesto (nunca progresso simulado), validação inline com formatação automática (Postel), padrão pré-selecionado (última marca/formato/proposta recomendada), mostrar aos poucos (≤3 escolhas importantes, técnico em Mais), interface otimista só onde reversível (favoritar/aprovar/salvar na sessão; nunca publicar/pagar/enviar). Revisão cruzada inclui o checklist de QA da skill: shadcn audita feedback/estados, Anime audita tempo de resposta, Minimal audita mostrar aos poucos. Um item obrigatório falhando volta para correção antes de entregar.

## Gate anti-cara-de-IA (29/12/2026)
Toda criação passa também por `design-profissional-anti-ia-projecta`: grade declarada, um acento só, fatos travados, prova real, auditoria medida de overflow/contraste/safe zone e anti-repetição. Falha no checklist volta para correção, nunca entrega com cara genérica de IA.

Toda criação narrativa passa também por `loop-dopamina-projecta` (reel @ianagringa, diretriz Shaq 29/12/2026): apostas (personagem, risco, urgência reais), grande pergunta aberta antes de explicar, finta por contraste sem inventar fato e re-hook abrindo o próximo loop. Peça que entrega tudo no gancho/capa/legenda reprova no gate.

## Motion profissional (30/12/2026)

Toda criação de vídeo/motion aplica a skill motion-profissional-projecta: vocabulário demonstrado em tela (easy, motion blur, pullback, parallax, match cut, track matte, wipe, glitch, mask reveal, split text, grain, glow, som sincronizado), escolhendo técnicas pela função de leitura, nunca empilhando efeito. Template no painel: Motion Profissional — vocabulário em tela.

## Open Generative (01/01/2027)

Criação generativa de imagem/vídeo aplica `open-generative-projecta`: escolha de
modelo por tarefa/custo, prompt estruturado, etapas com status honesto e fallback
local (canvas PNG/WebM + pacote) quando não há provedor conectado pelo cofre.
Template no painel: Open Generative — imagem e vídeo por modelo.
