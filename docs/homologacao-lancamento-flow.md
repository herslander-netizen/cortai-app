# FLOW — homologação e lançamento comercial

Em 02/12/2026, a aprovação comercial segue condicionada à homologação da revisão que será publicada.

## Revisões candidatas

- A branch `flow/homologacao-2026-12-02`, derivada da `main` em `f64a270b`, reúne os PRs #37 (guardas e agenda no Flow Core), #76 (modo básico do profissional), #96 (formatação dos preços) e #97 (ativação e consentimento no WhatsApp). Ela inclui as correções de permissão por ação da equipe e de confirmação dependente de gravação no banco. O modo básico usa a mesma consulta oficial para a agenda e o próximo atendimento. Fila e aviso de atraso continuam sujeitos à disponibilidade das ferramentas por canal.
- O [PR #98](https://github.com/herslander-netizen/cortai-app/pull/98) foi verificado no próprio HEAD `0c700ae4`, sobre a referência de revisão da prévia `731f8522`. Há 29 commits exclusivos da `main` e 2.772 exclusivos da referência de revisão. A branch remota `previa` aponta para `934adad5`. O Cloudflare Pages confirma o alias de prévia em `731f8522` e produção em `6267ad49` (versão 3.7). A branch `flow/homologacao-previa-2026-12-02` em `8d1199ce` reúne o PR #98, a formatação do #96 e a correção de confirmação sobre a base realmente publicada.
- Os [27 PRs abertos](https://github.com/herslander-netizen/cortai-app/pulls) incluem implementações concorrentes da transição da Agenda (#47, #49, #52 e medição #63), PRs baseados no ramo de migração Cloudflare (#14, #52, #53 e #55) e trabalhos de produto, UX e documentação. Para a Agenda, selecionar uma implementação após comparar com a prévia e verificar a transição em aparelho. O CI histórico da ponta de cada PR, sozinho, não certifica o conjunto integrado.
- Tratar como lotes separados os rascunhos de identidade e login (#24, #33, #85, #88 e #95), os de apresentação e desempenho (#25, #36, #48, #87, #89 e #90), a saúde do WhatsApp (#50) e a documentação (#86 e #92). Verificar os itens de cada lote contra a base publicada, pois os PRs foram abertos em bases diferentes.
- O [PR #32](https://github.com/herslander-netizen/cortai-app/pull/32) tem CI verde na própria ponta e revisão autenticada pendente. Os PRs #96 e #97 dependem do teste com provedor e da verificação do consentimento descritos abaixo.

## Evidência e critérios de liberação

| Frente | Evidência | Critério para liberar |
| --- | --- | --- |
| Candidata baseada na main | TypeScript e build concluídos. Vitest com 1.450 testes aprovados, um ignorado. | Repetir a validação no SHA que será publicado. |
| Candidata baseada na prévia | Build e TypeScript concluídos. Foram 3.082 testes aprovados, um ignorado. O teste do guia precisou de reexecução porque o sandbox bloqueou a chamada ao shell. Os 42 testes específicos do #98 passaram também no HEAD original do PR. | Validar na prévia autenticada o modo básico, o 410, a seleção permitida de provedor, a cota e o custo real. Conferir agenda do profissional e confirmação inequívoca antes de qualquer escrita. |
| Multi-tenant | RLS ativo nas nove tabelas revisadas, na prévia e em produção. Os testes com dados fictícios passaram em 68 verificações RBAC e 76 de escrita na prévia, após corrigir a expectativa sobre alteração direta de plano. As transações de teste foram revertidas. A RPC de permissão efetiva é executável pelo papel de serviço e bloqueada ao papel autenticado na prévia. | Validar os dois negócios de teste e os papéis de cada um pelas interfaces publicadas, incluindo leituras, ações efetivas, cancelamento e mensagens. |
| WhatsApp | Evolution Alvo reportou online. A consulta ao banco de prévia encontrou zero conexões principais próprias de negócios. Checkbox, configuração inicial e preferências têm cobertura automatizada. | Parear uma conexão de teste e usar números de homologação. Confirmar recebimento de webhook, resposta, renderização de valores, entrega dos avisos, ausência de envio sem opt-in, SAIR, reconexão e preservação de opções desligadas. |
| Consentimento | O #97 grava opt-in no cadastro selecionado pelo agendamento público. | Validar o vínculo entre o consentimento e quem controla o número, especialmente para ficha existente e reativação de um canal previamente desligado. |
| Agendamento no produto | Além da suíte da candidata, 24 testes Chromium de Agenda e confirmação com dados fictícios passaram no checkout do PR #98 em 360, 390 e 1280 px. | Completar a matriz abaixo no build de publicação com dados fictícios, em desktop e celular. A prévia atual respondeu HTTP 200 para apresentação, agendar no app e agenda da equipe. |

## Matriz de agendamento para a prévia

| Jornada | Resultado esperado |
| --- | --- |
| Link público, formulário e chat | Serviço, profissional, data, horário e resumo consistentes. Horário gravado uma vez no negócio correto. Caixa de avisos começa desmarcada. |
| Área autenticada do cliente | Criação, histórico e preferências na ficha e no negócio selecionados. |
| Agenda da equipe | Criação manual, encaixe com permissão, edição, troca de dia, bloqueios e atualização da lista e timeline. |
| Concorrência e fuso | Dois pedidos pelo último horário resultam em uma reserva. Horas e datas batem entre página, painel e WhatsApp no fuso do negócio. |
| Confirmação, remarcação e cancelamento | A remarcação preserva o horário antigo quando a nova reserva falha. Estado do cliente e da equipe é consistente. Após cancelamento, a vaga volta conforme as regras. |
| Espera e avisos | Oferta recebida por cliente elegível, reserva protegida e expiração liberando a vaga. Número sem consentimento fica sem aviso automático. |
| WhatsApp cliente e Flow Core | Cliente vê os próprios horários. Profissional vê os próprios atendimentos. O sistema recusa ações fora das permissões e só confirma execução após resposta real do backend. |

## Piloto comercial

O piloto é voltado a negócios de beleza com agenda própria e atendimento ativo por WhatsApp.

Sugestão de convite

> O FLOW reúne sua agenda, sua equipe e o atendimento do negócio em um só lugar. Seus clientes podem reservar pelo link, e sua equipe acompanha os horários no painel. Quando o WhatsApp do negócio está conectado, os clientes podem escolher receber confirmações e lembretes.

- Começar com um grupo pequeno de negócios convidados. Acompanhar o primeiro cadastro, a configuração de serviços e horários e a primeira reserva concluída.
- Medir conclusão de reservas, tentativas de horários já ocupados, entrega entre clientes com consentimento e incidentes de suporte por negócio.
- Ampliar o piloto após concluir a matriz, verificar a versão anterior para retorno e designar quem acompanha incidentes de agenda, WhatsApp e acesso.
- Se houver reserva duplicada, escrita sem confirmação, exposição entre negócios ou envio sem consentimento, pausar o piloto, desligar a automação afetada e acionar o retorno à versão validada.

## Rodada de homologação de 02/12/2026

- Na candidata da prévia `8d1199ce`, 496 testes focados de agendamento público, webhook e WhatsApp passaram. A Central de Atendimento passou em 15 cenários Chromium com backend simulado, incluindo permissões da equipe, confirmação de comandos e concorrência entre aparelhos.
- No Supabase de prévia, 63 verificações passaram em seis rotinas de teste com transações revertidas. A rodada cobriu agendamento sem ficha, horários especiais, lista de espera, mensagem pós-agendamento, regras do atendente e consentimento.
- O negócio identificado como teste na prévia não tinha serviços nem profissionais ativos na consulta. A validação de uma reserva real pela interface exige um negócio de teste com catálogo e horários configurados.
- O envio real segue pendente de pareamento na prévia. Remetente de homologação com final 7208 e destinatário com final 1983. A última consulta encontrou zero conexões principais. Nenhuma mensagem real foi enviada nessa rodada.
