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
