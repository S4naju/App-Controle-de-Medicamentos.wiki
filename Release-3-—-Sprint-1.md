
**Duração:** 1 semana  
**Objetivo:** Consolidar o MVP, implementar alertas de atraso e resolver defeitos e dívidas técnicas prioritárias.

## RF07 — Alertas de atraso

- [ ] Monitorar ausência de retirada após o aviso inicial.
- [ ] Gerar alerta crítico após 30 minutos sem retirada, conforme requisito atual.
- [ ] Registrar o alerta no banco de dados.
- [ ] Exibir e encaminhar o alerta aos usuários autorizados.
- [ ] Verificar tratamento de eventos atrasados ou recebidos fora de ordem.

## Segurança e confiabilidade

- [ ] Rejeitar comandos duplicados ou inválidos de dispensação.
- [ ] Impedir dispensação superior ao estoque cadastrado.
- [ ] Armazenar eventos localmente durante interrupções de conexão, conforme capacidade do protótipo.
- [ ] Sincronizar eventos pendentes após a reconexão sem duplicá-los.
- [ ] Revisar controle de acesso e proteção da comunicação.

## Testes, correções e dívida técnica

- [ ] Executar testes integrados de cadastro, aviso, desbloqueio, retirada e notificação.
- [ ] Corrigir defeitos prioritários das releases anteriores.
- [ ] Revisar organização do código e tratamento de erros.
- [ ] Atualizar documentação técnica e resultados dos testes.
- [ ] Preparar demonstração final com materiais simulados.
