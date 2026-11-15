# Care Sync — Plano do Projeto (A4.1-PIES)

**Projeto:** Care Sync — Dispensador Inteligente de Medicamentos  
**Atividade:** A4.1-PIES — Elaboração do Plano do Projeto  
**Status:** planejamento do MVP; entregas ainda sujeitas à validação da equipe.

## Identificação e objetivo do MVP

O **Care Sync** é uma solução acadêmica que integra um dispensador IoT a um aplicativo e a um serviço de backend. Seu objetivo é permitir o cadastro de tratamentos, acompanhar intervalos entre doses, sinalizar o momento de disponibilização do medicamento e registrar a **retirada do compartimento por um sensor de peso**. O sistema também pretende informar usuários autorizados sobre eventos e atrasos.

O sensor detecta **retirada**, não comprova ingestão. O MVP será validado com materiais simulados, sem uso clínico.

## Solução proposta

- **Dispensador:** ESP32, servo motor, LED, buzzer e sensor de peso.
- **Aplicativo/web:** cadastro e consulta de tratamentos e acompanhamento do dispensador.
- **Backend:** C# / ASP.NET Core para regras, integração e eventos.
- **Dados:** PostgreSQL/Supabase para persistência e histórico.
- **Acesso:** mais de um aplicativo pode ser autorizado a acompanhar o mesmo dispensador.

## Planejamento resumido

| Release | Sprint | Duração | Meta |
|---|---|---|---|
| Release 1 | Sprint R1 | 2 semanas | Primeira versão funcional: cadastro básico, comunicação e liberação simulada |
| Release 2 | Sprint 1R2 | 1 semana | Sensor de peso, histórico e controle de intervalo |
| Release 2 | Sprint 2R2 | 1 semana | Vinculação de aplicativos e notificações |
| Release 3 | Sprint 1R3 | 1 semana | Alertas, testes integrados, correções e consolidação |
| **Total** | **4 sprints** | **5 semanas** | **3 releases** |

> **Atenção ao enunciado:** a introdução da atividade menciona 2 releases e 4 semanas, mas a estrutura obrigatória detalhada apresenta 3 releases e 5 semanas. Este plano segue a **tabela obrigatória**; confirmar com o professor antes da entrega.

## Páginas e artefatos

- [Plano de Releases e Sprints](Plano-de-Releases-e-Sprints)
- [Requisitos e Histórias de Usuário](Requisitos-e-Historias)
- [Arquitetura e Decisões](Arquitetura-e-Decisoes)
- [Equipe e Responsabilidades](Equipe-e-Responsabilidades)
- [Links e Artefatos](Links-e-Artefatos)
- [Quadro Kanban — A4.2](Quadro-Kanban)
- [Riscos e Pendências](Riscos-e-Pendencias)

**Última atualização:** preencher data e responsável após publicação. O plano deve ser atualizado quando houver mudanças de escopo, prioridade ou distribuição de tarefas.
