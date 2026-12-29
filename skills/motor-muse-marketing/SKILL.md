---
name: motor-muse-marketing
description: "Motor Muse Marketing — automação palavra-chave comentário para direct estilo ManyChat, busca de vídeos virais do nicho com gancho, resposta automática no direct por instrução e criação completa de carrossel (roteiro, arte e legenda) pronto para postar"
license: MIT
metadata:
  version: 1.0.0
  author: gata para Shaq / Projecta
  category: marketing-automacao
  domain: marketing-conteudo-automacao
  updated: 2026-12-25
risk: safe
---

# Motor Muse Marketing

Skill roteadora do motor de marketing do Shaq. Origem: reel de @othiago.barreto
(25/12/2026) afirmando que o Muse faz "no mínimo" quatro coisas. Esta skill
transforma cada uma em fluxo real com as ferramentas já instaladas, sem
prometer automação que depende de terceiros.

## Gatilhos de uso

Use quando o Shaq pedir qualquer um destes, em qualquer redação:

- "automação de palavra-chave", "comenta X que eu mando", "ManyChat",
  "comentário para direct", "DM automática"
- "vídeos virais do nicho", "o que está bombando", "gancho desse vídeo",
  "referências de reel"
- "responder direct automaticamente", "resposta automática conforme instrução"
- "carrossel completo", "roteiro + arte + legenda", "pronto para postar"

Nomear esta skill na entrega, como combinado em 23/12/2026
("Como eu sei que estamos usando essas skills?").

## Limites honestos (ler antes de prometer)

1. **Automação comentário -> direct não roda sozinha aqui.** O Instagram só
   permite isso via API oficial da Meta (conta profissional, app aprovado,
   permissões de mensagens) ou ferramenta parceira tipo ManyChat conectada à
   conta. O conector Instagram lê/publica conteúdo e comentários; ele não é
   um robô de DM em tempo real. O que esta skill entrega de verdade:
   desenho da automação, palavra-chave, textos, fluxo, checklist de ativação
   e monitoramento manual/agendado dos comentários com rascunho de DM para
   aprovação. Nunca ativar automação externa nem enviar DM sem aprovação
   explícita do Shaq, caso a caso.
2. **Resposta automática no direct só com regra aprovada.** Sem spam, sem
   mensagem para quem não interagiu, sem promessa de resultado, sem link
   encurtado suspeito. Toda regra nova passa por aprovação do texto antes de
   valer. Fora da janela de 24h da Meta, não insistir.
3. **Vídeo viral é referência, não cópia.** Extrair gancho, estrutura e
   ritmo; nunca baixar e repostar, nem copiar rosto, voz, áudio ou marca.
4. **Carrossel pronto não é carrossel publicado.** Entregar roteiro, arte e
   legenda; publicar só com aprovação dele, peça a peça.
5. Projecta: identidade brutalista preto/branco, monograma P+A sem a palavra
   da marca na peça, magenta #FE0149 só acento pequeno, Inter Tight
   ExtraBold nos títulos, fechamento "Você começa com 7 dias grátis. Chama a
   gente no direct." quando for peça de conversão. Nada de inventar número,
   fonte, taxa ou resultado.

## Fluxo 1 — Automação palavra-chave: comentário -> direct

Objetivo: pessoa comenta a palavra (ex.: MUSE, ADS, PROJECTA) e recebe no
direct o material prometido.

1. Definir com o Shaq: palavra-chave única, post/reel alvo, material entregue
   (link, PDF, checklist) e texto exato da DM.
2. Escrever o fluxo em 3 mensagens curtas: saudação + entrega, um passo de
   uso, uma pergunta de qualificação. Sem textão, sem promessa.
3. Montar o pacote de ativação: palavra, gatilho (comentário no post, story
   ou live), textos, regra de fallback ("não entendi, digite X"), regra de
   saída (humano assume quando houver dúvida, preço ou reclamação).
4. Rota de ativação, nesta ordem:
   a. Ferramenta parceira já conectada pelo Shaq (ManyChat ou equivalente):
      entregar o pacote pronto para colar, passo a passo no celular.
   b. API oficial da Meta: só se houver app aprovado e permissões; registrar
      o que falta em vez de fingir que está ativo.
   c. Sem ferramenta: monitoramento agendado dos comentários do post via
      conector Instagram, lista de quem comentou a palavra e rascunho de DM
      para o Shaq aprovar e enviar. Dizer claramente que é semiautomático.
5. Prova de funcionamento: teste com conta conhecida comentando a palavra,
   print do comentário e da DM recebida. Sem teste, não declarar ativo.

## Fluxo 2 — Vídeos virais do nicho + gancho

1. Definir nicho e objetivo (Projecta: IA operando processo em empresa,
   clínicas, crédito, marketing local).
2. Buscar referências reais: conector Instagram (contas e reels do nicho),
   busca social e web. Registrar autor, link, data, duração e métricas
   visíveis. Sem inventar view ou like.
3. Para cada referência, extrair: gancho dos primeiros 3 segundos (texto na
   tela e fala), estrutura (problema, virada, prova, CTA), ritmo/pausas e o
   que é adaptável para a Projecta sem copiar.
4. Entregar tabela curta: referência, gancho, por que funciona, adaptação
   Projecta em uma frase. Máximo 5 por rodada, poucas opções fortes.
5. Skills de apoio: `ganchos-copy` para variações do gancho, `plano-reels`
   para encaixar na pauta, `competitor-profiling` quando for concorrente.

## Fluxo 3 — Resposta automática no direct por instrução

1. Levantar as instruções do Shaq: perguntas frequentes, respostas aprovadas,
   tom (direto, humano, sem guru), o que nunca responder sozinho (preço
   fechado, contrato, reclamação, dado pessoal).
2. Montar a matriz de respostas: intenção -> resposta curta -> próximo passo
   (diagnóstico, link, humano). Uma pergunta por vez, um CTA por mensagem.
3. Modo de operação padrão: rascunho para aprovação. Só virar automático o
   que ele aprovar por escrito, regra a regra, na ferramenta que ele tiver
   conectada. Registrar cada regra aprovada com data.
4. Revisão semanal: conversas que caíram no fallback viram regra nova ou
   ajuste de texto, sempre com aprovação.

## Fluxo 4 — Carrossel completo: roteiro + arte + legenda

1. Tema e objetivo em uma frase. Se faltar, propor 3 temas do nicho e ele
   escolhe um.
2. Roteiro slide a slide antes de gerar arte (regra Projecta): 6 a 9 slides
   4:5, narrativa interrupção -> problema -> educação -> complexidade ->
   lacuna de curiosidade -> fechamento, sem nomear etapas, sem travessões,
   sem número inventado. Skills: `carrossel-instagram`, `copywriting`,
   `content-strategy`.
3. Arte na identidade: `projecta-criativos` manda; geração de imagem ou
   montagem programática com Inter Tight ExtraBold, preto/branco, magenta só
   acento, monograma sem palavra da marca. Conferir cada slide visualmente
   (texto legível, sem erro de português, sem marca d'água).
4. Legenda pronta: primeira linha é o gancho, desenvolvimento curto, CTA
   único (palavra-chave do Fluxo 1 ou direct), hashtags poucas e do nicho.
   Skill: `social`.
5. Entrega: slides numerados, legenda em bloco copiável e palavra-chave
   sugerida para automação. Publicar só após aprovação dele.

## Prova de uso

Toda entrega nomeia: esta skill, as skills de apoio usadas, a fonte de cada
referência (link e autor) e o que ficou pendente de aprovação. Automação só
é declarada ativa com teste real registrado. Sem teste, o estado é
"desenhada, aguardando ativação".

## Keywords

ManyChat, automação Instagram, palavra-chave comentário direct, DM
automática, resposta automática, vídeos virais nicho, gancho reel, carrossel
completo, roteiro arte legenda, motor de marketing, Projecta.

## Velocidade percebida (28/12/2026)
Skill `velocidade-percebida-projecta` (9 regras @jorgedaweb, diretriz Shaq) vale aqui: fluxo comentário→direct e carrossel mostram etapa e estado reais, padrão pré-selecionado e poucas decisões por vez para Shaq aprovar rápido; interface otimista nunca em DM/publicação — enviado/publicado só com prova real da ferramenta/API oficial.

## Gate anti-cara-de-IA (29/12/2026)
Toda criação passa também por `design-profissional-anti-ia-projecta`: grade declarada, um acento só, fatos travados, prova real, auditoria medida de overflow/contraste/safe zone e anti-repetição. Falha no checklist volta para correção, nunca entrega com cara genérica de IA.
