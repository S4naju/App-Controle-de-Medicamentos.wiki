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