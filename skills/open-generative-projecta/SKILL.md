---
name: open-generative-projecta
description: Estúdio generativo Projecta — imagem e vídeo por modelo certo pra tarefa, prompt estruturado, cinema controls e workflow em etapas, com fallback honesto sem chave. Método recriado de Anil-matcha/Open-Generative-AI (MIT), sem rodar o código original e sem bypass de filtro.
---

# Open Generative — Projecta

Método recriado do Open-Generative-AI (MIT, auditado 01/01/2027 em
`~/workspace/repos-avaliacao/AUDITORIA-open-generative-ai.md`). Código original não roda;
geração paga (MuAPI ou similar) só com chave no cofre, custo confirmado e aprovação do Shaq.
Nunca chave em localStorage/front/chat. Nunca prometer "sem filtro".

## Escolha por tarefa (não por hype)
1. Texto→imagem: rascunho rápido (modelo leve) → final (modelo forte) só na aprovada.
2. Imagem→imagem: editar foto real do cliente antes de gerar do zero; preservar rosto/marca.
3. Texto→vídeo: só com storyboard aprovado; 5–10s por clipe, uma ideia por cena.
4. Imagem→vídeo: plate aprovado primeiro (gate-qualidade-video), movimento descrito.
5. Lip sync: só com áudio final e direito de imagem/voz confirmados.
6. Upscale/fundo: etapa final, nunca pra salvar plate ruim.

## Prompt estruturado
Sujeito + ação + ambiente + luz + câmera/lente/focal (cinema controls) + estilo da marca
(Brand Kit) + formato (4:5, 9:16, 1:1) + negativo (o que não pode aparecer).
Fatos travados: nenhum número/preço/data inventado na peça.

## Workflow em etapas
Briefing → 3 direções (editorial/comercial/experimental) → plate aprovado →
movimento → som/legenda → QA (design-profissional-anti-ia, loop-dopamina,
motion-profissional, velocidade-percebida) → aprovação → publicar.
Submit+poll: mostrar etapa real e espera honesta, nunca progresso simulado.

## Fallback sem chave (estado atual)
Sem MuAPI conectada: painel gera prévia local em canvas (PNG/WebM baixável) e pacote
(prompt, modelo sugerido, formato, custo estimado [INSERIR]) pra gerar via chat com
conectores já ligados (ex.: FLUX) ou conectar MuAPI pelo cofre. Declarar na tela o que
é prévia local e o que é geração real. Custo por geração só com preço confirmado da fonte.

## Uso
Painel → Criar → estúdio → template "Open Generative — imagem e vídeo por modelo";
ou no chat: "imagem/vídeo open generative sobre [tema]".
