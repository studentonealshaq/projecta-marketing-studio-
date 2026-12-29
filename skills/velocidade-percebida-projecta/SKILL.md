---
name: velocidade-percebida-projecta
description: "9 regras de velocidade percebida (reel @jorgedaweb, 28/12/2026) como lei do motor de criação Projecta. Use em TODA criação: painel, site, app, landing, dashboard, formulário, vídeo, motion, post, carrossel, story e peça. Feedback em até 0,1s, skeleton, progresso com etapa e prazo honesto, validação inline, padrão pré-selecionado, mostrar aos poucos, interface otimista só onde reversível, formatação automática e ilusão do trabalho real. Nomear esta skill na entrega."
license: MIT
metadata: {version: 1.0.0, author: gata para Shaq / Projecta, updated: 2026-12-28, origem: "reel @jorgedaweb https://www.instagram.com/reel/DhgnWqSsdqw/ — 9 regras para qualquer app parecer mais rápido, diretriz Shaq 28/12/2026: inserir no motor e aplicar a todas as criações"}
risk: safe
---

# Velocidade Percebida Projecta — as 9 regras

Diretriz do Shaq (28/12/2026): estas 9 regras entram no motor de
criação e valem para **todas** as criações futuras. Não é enfeite de
UX: é gate. Criação interativa que faz a pessoa esperar sem saber o
que está acontecendo reprova, mesmo bonita.

Princípio: velocidade percebida ≠ velocidade real. A pessoa não mede
milissegundos, mede incerteza. Cada regra abaixo elimina um tipo de
incerteza: "cliquei?", "travou?", "errei?", "quanto falta?",
"preciso escolher tudo?", "já foi?".

Honestidade Projecta continua valendo acima de tudo: nenhuma regra
autoriza simular progresso, inventar prazo, fingir execução ou
confirmar o que não aconteceu. Ilusão do trabalho é mostrar o
trabalho real acontecendo, nunca teatro.

## As 9 regras operacionais

### 1. Lei de Postel — aceite livre, formate sozinho
Seja liberal no que aceita, rigoroso no que entrega.
- Telefone, CPF/CNPJ, CEP, data, moeda, horário: a pessoa digita
  como quiser (com ou sem pontuação, espaços, parênteses); o sistema
  formata ao digitar ou ao sair do campo. Nunca rejeitar por formato
  que a máquina consegue normalizar.
- Busca e briefing em linguagem natural: aceitar texto livre, erro de
  digitação e frase incompleta; interpretar intenção em vez de exigir
  sintaxe. No painel: campo único "O que vamos criar?" já é Postel.
- Colar texto/link: limpar espaços, tracking e quebra de linha sem
  pedir para a pessoa arrumar.
- Normalizar para guardar (só dígitos, ISO, minúsculas), exibir
  formatado para humano. Erro só quando o conteúdo é inválido de
  verdade, nunca por pontuação.

### 2. Ilusão do trabalho — mostre o que está fazendo
Espera com informação parece menor que espera vazia.
- Proibido spinner sozinho por mais de ~1s. Mostrar a etapa real em
  linguagem comum: "Lendo a marca…", "Buscando referências…",
  "Montando as 3 propostas…", "Conferindo qualidade…".
- Etapa exibida tem que ser a etapa real executando (regra Projecta:
  progresso simulado é proibido). Se a etapa é desconhecida, dizer o
  que se sabe: "Aguardando o serviço responder".
- Em vídeo/motion e peças: equivalente é movimento com função desde
  o primeiro frame (gancho em movimento 0,5s do gate de vídeo) e
  nunca tela morta; em render/exportação, nomear a fase real
  (cenas → áudio → legendas → arquivo).
- Mostrar trabalho parcial quando existir: prévia, miniatura,
  primeira proposta pronta enquanto as outras terminam.

### 3. Validação na hora — confira enquanto preenche
Erro descoberto no fim custa o formulário inteiro.
- Validar campo a campo ao sair dele (blur) ou após pausa curta de
  digitação, nunca a cada tecla de forma agressiva.
- Mensagem junto do campo, em linguagem simples, dizendo como
  corrigir: "Faltam 2 dígitos do telefone", não "Valor inválido".
- Acerto também se confirma: check discreto (lima #D2FF00 só em
  check, identidade Projecta) quando o campo está válido.
- Nunca apagar o que a pessoa digitou ao apontar erro. Botão de
  enviar explica o que falta em vez de só ficar cinza sem motivo.
- Em criação: briefing incompleto gera pergunta contextual única
  (uma por vez), não formulário de erro com 10 pendências.

### 4. Mostrar aos poucos — progressão, não despejo
Tela com tudo visível parece lenta porque a decisão é lenta.
- Mostrar primeiro só o essencial: no máximo 3 opções principais
  visíveis; o resto atrás de "Mais opções", busca ou etapa seguinte.
  (Reforça a regra do painel: uma ação principal, no máximo três
  escolhas importantes por tela.)
- Formulário longo vira etapas curtas com progresso; campo que só
  importa depois só aparece depois (divulgação progressiva).
- Biblioteca/catálogo: busca + categorias primeiro, grade paginada ou
  virtualizada; nunca despejar 248 itens renderizados de uma vez se
  isso trava o celular.
- Técnico (inventário, logs, conectores) continua em camada
  secundária (Mais/Área técnica), nunca na tela de criar.

### 5. Tela esqueleto — estrutura antes do conteúdo
Skeleton no formato real da tela faz o carregamento parecer já feito.
- Ao abrir área/lista/grade: mostrar esqueleto com a mesma grade,
  alturas e proporções do conteúdo final (cards, linhas, canvas),
  em cinza neutro da identidade, sem shimmer chamativo nem gradiente
  genérico de IA.
- Skeleton some por partes conforme cada bloco real chega; nunca
  trocar a página inteira de uma vez com salto de layout (CLS).
  Reservar altura de imagem/canvas antes de carregar.
- Se o conteúdo já está em memória/cache da sessão, mostrar direto,
  sem skeleton teatral. Skeleton é para espera real.
- Em vídeo: primeiro frame já é a cena (poster/quadro inicial), nunca
  preto vazio esperando buffer.

### 6. Interface otimista — resultado imediato, só onde reversível
Mostrar o efeito antes da confirmação quando desfazer é barato.
- Permitido: favoritar, salvar na biblioteca da sessão, aprovar/
  reprovar proposta, reordenar, marcar como lido, aplicar filtro,
  trocar aba/formato. A interface muda na hora; se a operação falhar,
  reverte visivelmente e explica em uma linha.
- Proibido otimista: pagamento, publicação, envio de mensagem/DM,
  exclusão definitiva, contratação, qualquer compromisso externo ou
  irreversível. Nesses, estado é "enviando/aguardando confirmação" e
  só vira sucesso com prova real (regra de governança Projecta).
- Nunca declarar "publicado/agendado/salvo no servidor" por otimismo.
  Sessão local se declara sessão local, com export/import quando for
  o caso.

### 7. Regra do 0,1 segundo — todo toque responde já
Feedback visual em até 100ms, mesmo que a ação demore.
- Botão/card/aba: estado pressionado, destaque ou troca de tela
  imediatos no toque/clique; alvo de toque 44px+; sem depender de
  hover no celular.
- Se a ação passa de ~300ms: entra regra 2 (etapa) e, se passar de
  ~2s, regra 9 (prazo). Botão em andamento muda de rótulo
  ("Criando…") e não aceita clique duplicado que gere duplicidade.
- Animação de resposta curta e com função (120-240ms); respeitar
  `prefers-reduced-motion`. Nada de transição longa segurando a
  pessoa para parecer premium.
- Em vídeo/peça: primeiro estímulo visual/sonoro dentro de 0,5s
  (gate de vídeo); em carrossel, capa já entrega a tese, sem capa
  vazia de aquecimento.

### 8. Efeito do padrão — já venha pré-selecionado
A melhor escolha é a que a pessoa não precisa fazer.
- Pré-selecionar a opção mais provável/segura: formato 4:5 para feed,
  marca/cliente mais recente, última configuração usada, proposta
  recomendada marcada como recomendada, horário/frequência padrão do
  planejamento. A pessoa troca se quiser; não parte do zero.
- Padrão nunca é armadilha: nada pré-marcado que custe dinheiro,
  publique, envie ou comprometa (assinatura, renovação, envio).
  Padrão bom reduz decisão, não captura consentimento.
- Em briefing vazio, oferecer ponto de partida editável (exemplo,
  modelo, última criação) em vez de tela em branco.
- Registrar o padrão escolhido pela pessoa e reaplicar na próxima
  (memória por marca/projeto, sem misturar clientes).

### 9. Espera com prazo — diga quanto falta, com honestidade
Prazo visível acalma; prazo inventado destrói confiança.
- Espera acima de ~2s: mostrar etapa atual (regra 2), posição
  ("2 de 5") e estimativa quando houver base real: tempo medido de
  execuções anteriores, tamanho do arquivo, contagem de itens.
- Sem base real, não inventar segundos: usar etapa + o que falta
  ("Falta só exportar o PNG") ou faixa honesta ("pode levar até
  1 minuto"). Nunca barra que anda sozinha sem relação com o trabalho
  nem contagem regressiva falsa.
- Se estourar a estimativa, atualizar a pessoa: o que travou, o que
  já ficou pronto, opção de cancelar/continuar em segundo plano.
- Cancelar sempre que tecnicamente possível, preservando o parcial.

## Quando aplicar — por tipo de criação

| Criação | Regras que mais pesam | Como aparece |
|---|---|---|
| Painel / app / dashboard | Todas as 9 | Feedback 0,1s, skeleton por área, etapa+prazo na criação, padrão = última marca/formato, técnico escondido |
| Site / landing | 1, 4, 5, 7, 8 | Hero legível sem esperar tudo, imagens com altura reservada, CTA responde já, formulário curto com validação inline e formatação automática |
| Formulário / cadastro / briefing | 1, 3, 4, 8 | Digita livre e formata, erro junto do campo, etapas curtas, padrão pré-preenchido editável |
| Vídeo / motion / reel | 2, 5, 7, 9 | Gancho em movimento 0,5s, primeiro frame é cena, sem tela morta, exportação com etapa real |
| Post / carrossel / story | 4, 7, 8 | Capa entrega tese de imediato, uma ideia por tela/slide, formato padrão pré-selecionado, leitura sem esforço |
| Campanha / planejamento | 4, 8, 9 | Poucas decisões por vez, calendário já proposto para aprovar, prazos reais declarados |
| Automação / agente | 2, 6, 9 | Agente mostra etapa real, otimista só no reversível, compromisso externo só com confirmação e aprovação |

## Checklist de QA — gate de velocidade percebida

Rodar antes de entregar qualquer criação interativa. Um "não" em
item obrigatório volta para correção; declarar exceção com motivo.

- [ ] Todo botão/card/aba responde visualmente em ≤0,1s ao toque?
- [ ] Nenhum spinner sozinho por mais de ~1s sem etapa nomeada?
- [ ] Espera >2s mostra etapa, posição e prazo/faixa honesta?
- [ ] Nenhum progresso, prazo ou sucesso simulado/inventado?
- [ ] Áreas/listas abrem com skeleton na grade real, sem salto?
- [ ] Telefone/data/moeda/documento formatam sozinhos (Postel)?
- [ ] Busca/briefing aceita linguagem livre sem exigir sintaxe?
- [ ] Erro aparece junto do campo, diz como corrigir, não apaga o
      digitado e acerto ganha check?
- [ ] Tela inicial mostra só o essencial (≤3 escolhas importantes),
      resto progressivo/busca/Mais?
- [ ] Opção mais provável já pré-selecionada, sem padrão-armadilha
      (nada pago/publicado/enviado pré-marcado)?
- [ ] Otimista só em ação reversível, com reversão visível se falhar?
- [ ] Publicar/pagar/enviar/excluir exigem confirmação real, sem
      sucesso otimista?
- [ ] Clique duplicado não duplica criação/envio?
- [ ] Cancelar espera é possível onde viável, parcial preservado?
- [ ] Mobile: alvos 44px+, sem depender de hover, sem travar com
      lista grande, `prefers-reduced-motion` respeitado?
- [ ] Vídeo/peça: primeiro frame/0,5s já comunica, sem tela morta?

## Integração no motor

Esta skill é lei transversal, não etapa opcional:

- `processo-criacao-painel`: toda tela/fluxo do painel passa no
  checklist acima na revisão cruzada (shadcn audita feedback/estados,
  Anime audita tempo de resposta, Minimal audita mostrar aos poucos).
- `gate-qualidade-video`: auditoria pré-render e QA final incluem
  gancho 0,5s, primeiro frame-cena e exportação com etapa real.
- `motor-conteudo-projecta` e `motor-muse-marketing`: aprovação,
  agendamento e automação mostram etapa e estado real; otimista
  nunca em publicação/DM.
- `projecta-design-intelligence`: quality gate ganha o eixo
  velocidade percebida ao lado de contraste/legibilidade/marca.
- `projecta-criativos`: capa/primeiro frame entregam tese já;
  formato padrão pré-selecionado; uma ideia por tela.

Conflito: honestidade e governança Projecta (não simular, aprovação
humana em compromisso externo, identidade) prevalecem sobre qualquer
regra daqui. Velocidade percebida nunca vira mentira percebida.

Nomear esta skill na entrega quando ela moldar a criação, como
combinado com Shaq em 23/12/2026.

## Gate anti-cara-de-IA (29/12/2026)
Toda criação passa também por `design-profissional-anti-ia-projecta`: grade declarada, um acento só, fatos travados, prova real, auditoria medida de overflow/contraste/safe zone e anti-repetição. Falha no checklist volta para correção, nunca entrega com cara genérica de IA.

Toda criação narrativa passa também por `loop-dopamina-projecta` (reel @ianagringa, diretriz Shaq 29/12/2026): apostas (personagem, risco, urgência reais), grande pergunta aberta antes de explicar, finta por contraste sem inventar fato e re-hook abrindo o próximo loop. Peça que entrega tudo no gancho/capa/legenda reprova no gate.
