---
name: videoagents-studio-conector
description: Conector seguro do VideoAgents (estúdio open source GPL-3.0, 119 agentes em 17 departamentos, até 12 gates de aprovação) para o painel Projecta. Use quando Shaq pedir VideoAgents, estúdio de vídeo multiagente, gates antes de geração paga, world bible, storyboard aprovado antes de gastar crédito, ou produção episódica. App completo NÃO roda sem autorização explícita sabendo do risco; esta skill ativa o método e o mapa de agentes com as skills já instaladas.
---

# VideoAgents Studio Conector

Fonte auditada em 27/12/2026: github.com/AgenticsWorld/VideoAgents, GPL-3.0-only (releases até v1.0.38 eram Apache-2.0), docs em docs.videoagents.cc. Auditoria completa em `~/workspace/repos-avaliacao/AUDITORIA-videoagents.md`. Clone somente leitura em `~/workspace/repos-avaliacao/VideoAgents/` — nada executado, nada copiado desta skill (texto próprio, sem reproduzir instruções dos agentes deles).

## O que é de verdade
- Estúdio local que transforma romance/roteiro em vídeo episódico. Não inclui modelo de linguagem nem de vídeo: paga-se o engine (Agentics embutido, Claude Code, Codex, Kimi, Pi, OpenCode, Grok, Antigravity) e os provedores de imagem/vídeo/voz/música conectados (OpenRouter, Fal, ElevenLabs, ComfyUI etc.), cada um com conta/chave própria via cofre, nunca no chat.
- Os "119 agentes" são pastas de instruções especialistas em departamentos (orquestração, história, worldbuilding, personagens, criaturas, cenas, arte, direção, geração de vídeo, áudio, edição, QA, publicação + áudio→vídeo, mashup, digital human, motion graphics/código, motion 3D). Não são 119 IAs simultâneas: um criador segue o workflow e carrega as instruções relevantes por etapa.
- 5 tipos de projeto: filme/série, áudio→vídeo, digital human, mashup, motion graphics em código (59 estilos declarados).
- Requisitos: app desktop macOS Apple Silicon ou Windows x64; ou fonte com Python 3.10+, FFmpeg, Git, console em 127.0.0.1:8630. Agentes leem/escrevem arquivos e podem executar comandos locais; SECURITY.md manda manter localhost, nunca expor à internet, modo acceptEdits, chaves só em arquivo de config local/cofre.

## Regra de instalação
- App completo: BLOQUEADO nesta máquina até Shaq autorizar explicitamente sabendo do risco de execução (checagem reprovou) e definir engine/provedores e chaves pelo cofre. Nunca rodar modo full-auto sem aprovação de comandos.
- Ativo agora: este conector (método + mapa) no processo de criação do painel.

## Método que entra no nosso processo (gates antes da conta)
Nada caro roda antes de aprovar a etapa que alimenta ele. Gates adaptados ao Projecta, somados ao gate-qualidade-video:
1. Bíblia do projeto aprovada (marca, mundo, personagens, regras) antes de qualquer geração.
2. Roteiro/copy aprovado antes de storyboard.
3. Storyboard/quadros aprovados antes de gerar vídeo/imagem paga.
4. Protótipo curto aprovado antes do render completo.
5. QA final (consistência, áudio, legenda, direitos/licença, disclosure de IA quando exigido) antes de publicar.
Para peça curta do dia a dia, usar só 3 gates: copy, storyboard, QA. Não transformar Short em burocracia de 12 aprovações.

## Mapa departamento → quem executa aqui
- Orquestração/revisão: processo-criacao-painel + gate-qualidade-video.
- História/roteiro: roteiro-video, copywriting, story-and-shots.
- Worldbuilding/personagens: character-consistency, projecta-criativos, memoria criativa da marca.
- Arte/direção: cinematic-direction, estilos-video-design, squad SceneAI/21st/shadcn/Anime/Vibe/Minimal.
- Geração de vídeo/imagem: ferramentas conectadas já disponíveis, nomeadas na entrega, sem fingir provedor não conectado.
- Áudio/música: musica-profissional-flow, dialogue-and-audio, montagem-voz-conector.
- Edição: editing-existing-footage, edicao-video-falado, assembly-and-delivery.
- QA: video-qa + gate-qualidade-video (plate/fonte/movimento/repetição, anti-parecido).
- Publicação: motor-muse-marketing/social-post-generator, sempre rascunho até aprovação.

## Limites honestos
- Qualidade final = qualidade dos modelos conectados + rigor nos gates.
- Custo real = engine + provedores por geração; medir gerações pagas x usadas.
- Digital human com foto/voz de pessoa real exige consentimento e rotulagem de conteúdo sintético.
- GPL-3.0 cobre o código do estúdio, não a saída nem os modelos de terceiros; redistribuir versão modificada exige mesma licença e fonte disponível.
