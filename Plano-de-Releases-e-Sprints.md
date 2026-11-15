# Plano de Releases e Sprints

O planejamento é **proposto**, não indica implementação concluída. A distribuição prioriza um fluxo demonstrável na primeira release e amplia a solução nas seguintes.

## Visão geral

| Release | Sprint | Semana(s) | Objetivo | Critério de conclusão |
|---|---|---|---|---|
| R1 | Sprint R1 | 1–2 | Fluxo básico ponta a ponta | Cadastro e evento de liberação simulada registrados |
| R2 | Sprint 1R2 | 3 | Retirada e intervalos | Sensor detecta retirada em testes e gera histórico |
| R2 | Sprint 2R2 | 4 | Acesso e avisos | Segundo aplicativo autorizado consulta o dispensador e recebe evento |
| R3 | Sprint 1R3 | 5 | Consolidação | Cenários críticos testados, defeitos prioritários corrigidos |

## Release 1 — Sprint R1 (2 semanas)

**Meta:** disponibilizar uma primeira versão funcional e demonstrável, com dados simulados e integração mínima.

| Item | Requisito | Tarefa | Entrega / evidência |
|---|---|---|---|
| R1-01 | RF01 | Implementar formulário de cadastro, edição e consulta de tratamento com intervalo | Demonstração no app e persistência no banco |
| R1-02 | RF01 | Criar esquema de dados mínimo para medicamento, tratamento e dispensação | Migração SQL revisada |
| R1-03 | RF04 | Programar comando controlado do servo em bancada, usando dose simulada | Vídeo/teste de destravamento do compartimento correto |
| R1-04 | RF02 | Acionar LED e buzzer no evento programado de teste | Demonstração do sinalizador |
| R1-05 | Integração | Conectar ESP32, backend e banco para registrar evento de liberação | Log do evento com identificador único |
| R1-06 | Qualidade | Testar cadastro, falha de conexão e duplicação de eventos | Checklist de testes e defeitos |

**Dívida técnica prevista:** revisão de validações de entrada, logs e tratamento de erros identificados na integração inicial.

## Release 2 — Sprint 1R2 (1 semana)

**Meta:** detectar a retirada e implementar o estado da contagem.

| Item | Requisito | Tarefa | Entrega / evidência |
|---|---|---|---|
| R2-01 | RF03 | Calibrar sensor de peso com objeto de teste e filtrar leituras instáveis | Registro de testes de retirada e falsos positivos |
| R2-02 | RF03 | Registrar data/hora de retirada no backend e banco | Histórico consultável |
| R2-03 | RF03 | Calcular próximo intervalo a partir da retirada detectada, em simulação | Teste automatizado do cálculo |
| R2-04 | Regra de negócio | Registrar atraso e estado de bloqueio conforme tolerância aprovada | Testes de estados e transições |
| R2-05 | Qualidade | Corrigir inconsistências do sensor e eventos repetidos | Defeitos fechados no Kanban |

**Dívida técnica prevista:** melhorar sincronização do relógio e persistência de eventos após queda de conexão.

## Release 2 — Sprint 2R2 (1 semana)

**Meta:** permitir acompanhamento do dispensador por usuários autorizados.

| Item | Requisito | Tarefa | Entrega / evidência |
|---|---|---|---|
| R2-06 | RF05 | Implementar vínculo de usuário/aplicativo ao dispensador com credencial segura | Teste com dois acessos autorizados |
| R2-07 | RF05 / RNF11 | Aplicar autorização por dispositivo nas consultas | Teste de bloqueio de usuário não autorizado |
| R2-08 | RF06 | Enviar notificação de retirada detectada | Evidência de recebimento no aplicativo |
| R2-09 | Monitoramento | Exibir estado de conexão, compartimento e próxima dose | Tela de acompanhamento |
| R2-10 | Qualidade | Corrigir defeitos de sincronização e revisar segurança de API | Checklist de regressão |

**Dívida técnica prevista:** melhorar mensagens de erro, observabilidade e expiração/revogação de vínculos.

## Release 3 — Sprint 1R3 (1 semana)

**Meta:** consolidar o MVP e validar situações de atraso e falha.

| Item | Requisito | Tarefa | Entrega / evidência |
|---|---|---|---|
| R3-01 | RF07 | Implementar alerta crítico após prazo definido pela equipe | Teste com tempo acelerado |
| R3-02 | RF02–RF07 | Realizar testes integrados do fluxo completo | Roteiro de testes executado |
| R3-03 | Segurança | Testar comandos inválidos, duplicados e acesso indevido | Evidências de rejeição |
| R3-04 | Correções | Corrigir defeitos de maior prioridade | Issues vinculadas e encerradas |
| R3-05 | Dívida técnica | Refatorar pontos críticos e documentar limitações | Revisão técnica e Wiki atualizada |
| R3-06 | Entrega | Preparar demonstração do MVP e relatório de resultados | Vídeo, apresentação ou checklist de aceite |

## Critérios gerais de aceite

- Demonstração com doses **simuladas**, sem afirmação de ingestão.
- Eventos possuem data/hora, origem e identificação para evitar duplicação.
- Operações do dispensador respeitam estados e comandos autorizados.
- Cada funcionalidade possui evidência de teste ou issue de pendência.
- Toda mudança de prazo, escopo ou responsável é registrada nesta página e no Kanban.

## Acompanhamento

Ao final de cada sprint, preencher: **data**, **responsáveis**, **planejado**, **entregue**, **defeitos**, **dívidas técnicas**, **impedimentos** e **decisões**.