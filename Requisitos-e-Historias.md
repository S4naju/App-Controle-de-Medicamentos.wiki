# Requisitos e Histórias de Usuário

Os itens abaixo são a **base de planejamento** recuperada das decisões do projeto. Conferir a redação final com o documento da **A3-PIES**, que prevalece sobre esta síntese.

## Requisitos funcionais

| Código | Descrição resumida | Sprint prevista |
|---|---|---|
| RF01 | Cadastrar, editar e excluir receitas/tratamentos com medicamento, dose e intervalo | R1 |
| RF02 | Acionar buzzer e LED no momento previsto | R1 |
| RF03 | Detectar e registrar retirada por sensor de peso | 1R2 |
| RF04 | Destravar apenas o compartimento autorizado via servo | R1 |
| RF05 | Vincular múltiplos aplicativos autorizados ao mesmo dispensador | 2R2 |
| RF06 | Notificar retirada detectada e eventos relevantes | 2R2 |
| RF07 | Emitir alerta crítico quando a retirada ultrapassar o prazo definido | 1R3 |

> **Pendência de consistência:** o RF07 apresentado na conversa especifica **30 minutos** para alerta crítico; uma regra anterior mencionava **10 minutos** para registro de atraso/bloqueio. Confirmar se ambos coexistem ou se um substitui o outro.

## Requisitos não funcionais prioritários

| Código | Descrição resumida |
|---|---|
| RNF11 | Restringir acesso aos dados do dispensador a usuários autorizados |
| RNF12 | Criptografar a comunicação entre aplicativo, backend e banco |
| RNF20 | Rejeitar comandos inválidos, duplicados e não autorizados |

## Histórias de usuário para planejamento

**HU01 — Cadastro:** Como responsável autorizado, quero cadastrar um tratamento com intervalo para acompanhar as doses previstas. (RF01)

**HU02 — Aviso local:** Como pessoa acompanhando o dispensador, quero receber sinal sonoro e visual quando uma dose estiver disponível. (RF02)

**HU03 — Retirada:** Como responsável, quero que o sistema detecte a retirada por peso e registre o horário, para consultar o histórico. (RF03)

**HU04 — Compartimento:** Como responsável, quero que somente o compartimento correspondente à dose autorizada seja destravado. (RF04)

**HU05 — Compartilhamento:** Como usuário autorizado, quero vincular meu aplicativo ao dispensador para consultar os mesmos tratamentos. (RF05)

**HU06 — Notificação:** Como responsável, quero receber avisos de retirada e eventos do dispensador no aplicativo. (RF06)

**HU07 — Atraso:** Como responsável, quero receber um alerta quando uma dose não for retirada dentro do prazo definido. (RF07)

## Rastreabilidade resumida

| História | Requisito | Sprint | Evidência prevista |
|---|---|---|---|
| HU01 | RF01 | R1 | Cadastro e persistência |
| HU02 | RF02 | R1 | Sinalização em bancada |
| HU03 | RF03 | 1R2 | Log de retirada |
| HU04 | RF04 | R1 | Teste do servo |
| HU05 | RF05 | 2R2 | Dois aplicativos vinculados |
| HU06 | RF06 | 2R2 | Notificação recebida |
| HU07 | RF07 | 1R3 | Teste de atraso |

**Documento oficial de requisitos da A3-PIES:** https://github.com/S4naju/App-Controle-de-Medicamentos/blob/main/docs/Documentação%20A1%20de%20Eng%20de%20Software.docx.pdf.  
