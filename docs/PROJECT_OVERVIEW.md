# Flow — agendamentos
**Nome técnico atual:** cortai-app (legado Cortaí). **Categoria:** SaaS de agendamento. **Estado:** aplicação existente; deploy e saúde precisam de verificação independente.
## O que é
Agenda e gestão de estabelecimentos, com interface mobile-first. O README identifica TanStack Start, React, TypeScript e Tailwind. O histórico de main registra a marca FLOW como nome oficial em novembro de 2026.
## Limites
Flow é independente do FlowBot (atendimento) e do Alvo OS (CRM). Integrações devem usar APIs/contratos próprios, sem copiar dados, credenciais ou regras multiempresa. Não renomear o GitHub antes de inventariar Lovable, CI, webhooks, deploy e remotes.
## Prioridade
Preservar funcionalidades de agenda, login e atendimento. Conferir branches abertas, previews, fluxo de reservas, sincronização, autenticação e isolamento antes de alterações. Atualizar README legado para a marca oficial em PR separado; manter instruções técnicas existentes.
## Instruções para agentes
Não usar este projeto como laboratório de agentes ou infraestrutura de WhatsApp. Não executar migrações, publicar ou misturar projetos durante uma tarefa documental.

---
Inventário documental de 08/12/2026. Nome sugerido e prioridades não são decisões executadas; evidências de código não substituem testes de produção.

## Atenção — divergência de deploy e Flow Core
O PR #98 (https://github.com/herslander-netizen/cortai-app/pull/98) registra trabalho de Flow Core no próprio Flow e relata que main e previa divergem do código publicado via Cloudflare. Base do PR: review/flow-core-publicado-20261121. Não mesclar cegamente em main. Confirmar SHA publicado, processo ad-hoc, cotas gratuitas e bindings antes de integração. Há 27 PRs preexistentes abertos (23 rascunhos); revisar especialmente #97, #98 e #95. Nenhum deploy foi verificado nesta auditoria.
