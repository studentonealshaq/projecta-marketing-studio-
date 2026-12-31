---
name: gate-qualidade-video
description: "Gate de qualidade extremamente ótimo para vídeo: auditoria plate/fonte/movimento/repetição antes de renderizar, storyboard, protótipo 10s e QA final. Cura retrabalho e vídeo ruim."
license: MIT
metadata: {version: 1.0.0, author: gata para Shaq, updated: 2026-12-26}
risk: safe
---
# Gate de Qualidade de Vídeo — padrão extremamente ótimo

Problema a curar (Shaq, 26/12/2026): tempo perdido criando vídeo e
qualidade ruim. Causa: renderizar antes de aprovar e auditar depois.
Regra: nada renderiza inteiro sem passar nos gates. Barato corrigir
no papel, caro corrigir no render.

## Pipeline com agentes (um por vez na fila de vídeo)
1. Diretor: tese em 1 frase, o que NÃO afirmar, estilo escolhido.
2. Copy: frase a frase, aprovação do Shaq. Sem copy aprovada, para.
3. Storyboard: 1 ideia/cena, quadros estáticos de TODAS as cenas.
4. Auditoria pré-render (checklist abaixo) — reprova = não renderiza.
5. Protótipo 10s de 1 cena representativa, aprovação do Shaq.
6. Render completo só depois. Música via musica-profissional-flow.
7. QA final: frames extraídos lidos, contact sheet, áudio medido.
8. Entrega: vídeo + copy + storyboard + legendas + ativos + stack.

## Auditoria pré-render (todos obrigatórios)
- Plate: foto/vídeo real ou gerado com movimento interno; card
  desenhado simples no lugar de foto = REPROVA. Slideshow de imagens
  parecidas com pan/crossfade = REPROVA se referência se move.
- Fonte: arquivo oficial, peso real aplicado em frame de teste
  (Inter Tight ExtraBold Projecta), sem serifada em acento.
- Movimento: gancho em movimento 0,5s, parallax 3 planos, morph em
  vez de corte quando cabe, overshoot único, hold 700-1200ms,
  nada linear, blur só com velocidade/profundidade.
- Repetição: cenas vizinhas diferem em assunto/enquadramento/
  movimento; nenhum plate repete para encher duração; se falta
  material único, encurta — nunca loopa.
- Identidade: preto/branco, magenta #FE0149 máx. 1 acento pequeno/
  cena, lima só check, monograma oficial sem palavra Projecta.
- Clareza: leigo entende sem GEO/SEO na tela, máx. 4 palavras
  grandes/cena, funciona no mudo, narração só palavras-chave ou
  voz do Shaq, nunca acelerada, voz sintética só take p/ julgamento.
- Som: trilha -20 a -25 dB, SFX sutil, legendas sincronizadas.

## QA final (antes de entregar)
Frames início/meio/fim lidos; ortografia; safe zone; monograma em
todas as ocorrências; volume médio/máximo medido; duração/resolução/
codec conferidos; contact sheet comparada ao storyboard. Falhou um
item: corrige e re-QA, não entrega como pronto.

## Tempo
Gates curtos salvam horas: copy+storyboard aprovados evitam render
inteiro errado. Uma produção por vez, estado observado sem prometer
prazo, versão reprovada nunca empurrada como postável.

## Velocidade percebida no vídeo (28/12/2026)
Skill `velocidade-percebida-projecta` (9 regras @jorgedaweb, diretriz Shaq) entra na auditoria pré-render e no QA final: gancho em movimento nos primeiros 0,5s e primeiro frame já é cena (nunca preto/tela morta esperando), uma ideia por cena para a leitura ser imediata, capa/thumbnail entrega a tese sem aquecimento, exportação/render com etapa real nomeada e prazo honesto quando houver base (nunca contagem inventada). Vídeo que demora a começar a comunicar reprova no gate, mesmo bonito.

## Gate anti-cara-de-IA (29/12/2026)
Toda criação passa também por `design-profissional-anti-ia-projecta`: grade declarada, um acento só, fatos travados, prova real, auditoria medida de overflow/contraste/safe zone e anti-repetição. Falha no checklist volta para correção, nunca entrega com cara genérica de IA.

## Motion profissional (30/12/2026)

Toda criação de vídeo/motion aplica a skill motion-profissional-projecta: vocabulário demonstrado em tela (easy, motion blur, pullback, parallax, match cut, track matte, wipe, glitch, mask reveal, split text, grain, glow, som sincronizado), escolhendo técnicas pela função de leitura, nunca empilhando efeito. Template no painel: Motion Profissional — vocabulário em tela.
