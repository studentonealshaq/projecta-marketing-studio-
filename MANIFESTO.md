# Manifesto de repositórios e componentes

Snapshot 29/12/2026. Status: o que está no painel, o que é referência e o que está bloqueado.

## Motor próprio (incluído neste repo)

| Item | Origem | Licença | Status |
|---|---|---|---|
| Painel Projecta Marketing Studio | próprio | privado | ativo, `painel/index.html` |
| processo-criacao-painel | skill própria | privado | ativa |
| projecta-design-intelligence | skill própria | privado | ativa |
| velocidade-percebida-projecta | skill própria, 9 regras de velocidade percebida | privado | gate obrigatório |
| design-profissional-anti-ia-projecta | skill própria, método recriado | privado | gate obrigatório |
| loop-dopamina-projecta | skill própria, retenção em 4 passos (reel @ianagringa) | privado | gate obrigatório |
| swipemaxxing-projecta | skill própria, carrossel foto+vídeo (método recriado de chacha95/swipemaxxing MIT, scripts não rodam) | privado | motor de conteúdo, template no estúdio |
| open-generative-projecta | skill própria, imagem/vídeo por modelo (método recriado de Anil-matcha/Open-Generative-AI MIT, código original e chave MuAPI em localStorage não entram) | privado | motor generativo, template no estúdio, fallback local sem chave |
| motion-profissional-projecta | skill própria, vocabulário de motion demonstrado em tela (reel @lucas_ddesign) | privado | template no estúdio, gate de vídeo |
| motor-conteudo-projecta / motor-muse-marketing | skills próprias | privado | ativas, publicação só com aprovação |
| projecta-criativos / gate-qualidade-video | skills próprias | privado | ativas |
| oil-motion-scroll / scrolltide-ai-studio / componentes-21st | padrões recriados de referências | ver abaixo | skills seguras próprias |
| tendencias-2027 | skill própria | privado | ativa |

## Referências externas (código NÃO copiado)

| Referência | Origem | Licença/termos | Status |
|---|---|---|---|
| oil-oil/oil-motion | github.com/oil-oil/oil-motion | MIT, scripts não executados | padrão recriado |
| scrolltide/ai-studio-skill | github.com/scrolltide/ai-studio-skill | instruções MIT, assets restritos | padrão recriado, nada copiado |
| 21st.dev componentes | 21st.dev | por autor, sem scraping/redistribuição | 16 padrões recriados com atribuição |
| shadcn/ui, Radix, Magic UI, Motion | ecossistema React | MIT | referência de componentes |
| Lucide | lucide.dev | ISC/MIT | referência de ícones |
| getdesign.md / DESIGN.md | referência visual | licença própria, sem redistribuir | famílias recriadas |
| Muses templates | muses.design | referência | lanes recriadas |

## Bloqueados / não instalados (não incluídos)

| Item | Motivo |
|---|---|
| skillandhq/creative-skills | Apache-2.0, mas falhou checagem de risco e parte envia briefing a servidor externo; método recriado como skill própria |
| AgenticsWorld/VideoAgents | app bloqueado, exige engine/provedores pagos; skill conectora própria incluída |
| SamurAIGPT/social-post | app bloqueado; skill segura própria incluída |
| OpenMontage, muse-vue-ant-design | risco reprovado, só referência |
| elder-plinius/G0DM0D3 | jailbreak/bypass, nunca instalar |
| saitama9x/automuse-ai-video-generator | divulgação externa, sem código instalável |

## Biblioteca no painel

86 modelos identificáveis das referências e catálogo de recursos com origem/licença/compatibilidade declaradas na própria tela Explorar do painel. Onde não há evidência, o painel marca provável/desconhecida, sem inventar.
