# ADR 0010 — Imagens finais em scratch

**Status:** Aceita por Erick em 17/12/2026.

## Contexto
As imagens herdaram bases Alpine, introduzindo componentes e vulnerabilidades de sistema operacional desnecessários. A prioridade atual é entregar um MVP funcional, não interromper o desenvolvimento para migrar todo o legado.

## Decisão
- Toda nova imagem de runtime própria do Navyr deve nascer com `FROM scratch`, contendo apenas executáveis e recursos estritamente necessários. Estágios intermediários de build podem usar outras bases.
- Preferir binários estáticos, usuário numérico não root, rootfs somente leitura, certificados CA e demais arquivos necessários explicitamente copiados. Preservar versões seguras de toolchain, gates de segurança, SBOM e testes.
- Quando uma dependência inviabilizar scratch, documentar a restrição, avaliar alternativa de menor superfície e obter aprovação explícita para exceção temporária, com débito técnico.
- Imagens existentes: migrar oportunisticamente quando houver capacidade, sem disputar prioridade com o MVP; revisar e concluir os débitos na preparação da entrega do MVP. Vulnerabilidades bloqueantes continuam sujeitas aos gates vigentes. Não alterar imagens de terceiros sem necessidade; inventariar e avaliar separadamente.
- Para frontend e site, avaliar servidor estático ou empacotamento compatível com scratch sem perder funcionalidade; não presumir migração trivial para runtimes dinâmicos.

## Consequências
Menor superfície de ataque e imagens menores; ausência de shell e ferramentas de diagnóstico, necessidade de explicitar certificados, arquivos, dependências e volumes graváveis. Scratch não elimina vulnerabilidades do binário ou das dependências. Orchestrator exige validação específica de Trivy e Helm SDK.

## Alternativas descartadas
Alpine como padrão final indiscriminado; migração geral imediata que atrase o MVP; desligar gates para acelerar entregas.

## Acompanhamento
Gateway #44 (em andamento); auth #30, billing #12, community #22, agent #21, collector #17, orchestrator #36 e helm #7. Inventariar demais imagens próprias e registrar lacunas sem duplicar cards.
