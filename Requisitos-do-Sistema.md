# Requisitos do Sistema

## Requisitos funcionais

| Código | Descrição |
|---|---|
| RF01 | O sistema web deve permitir cadastro, edição e exclusão de receitas/tratamentos, vinculando medicamento, dosagem e intervalo prescrito. |
| RF02 | O dispensador IoT deve acionar sinalizadores sonoros (buzzer) e luminosos (LED) no momento previsto para a dose. |
| RF03 | O hardware deve utilizar sensor de peso para detectar e registrar a retirada do medicamento do compartimento, permitindo o início da contagem para a próxima dose, conforme a regra configurada. |
| RF04 | O microcontrolador deve acionar o servo motor para destravar somente o compartimento correspondente à dose autorizada. |
| RF05 | O sistema deve permitir a vinculação de múltiplos aplicativos autorizados ao mesmo dispensador, possibilitando consulta aos medicamentos e cronogramas associados. |
| RF06 | O backend deve enviar notificações ao aplicativo sobre a retirada detectada e outros eventos relevantes. |
| RF07 | O sistema deve emitir alerta crítico de dose atrasada quando não houver retirada no prazo definido. |

> **Pendente:** o requisito RF07 foi registrado em uma versão com **30 minutos**, enquanto a lógica discutida anteriormente prevê **10 minutos** para bloqueio da contagem. Confirmar se são dois níveis de alerta ou se um prazo substitui o outro.

## Requisitos não funcionais de segurança

| Código | Descrição |
|---|---|
| RNF11 | Apenas usuários autorizados e vinculados ao dispensador devem ter acesso aos seus dados de medicamentos, tratamentos e histórico. |
| RNF12 | A comunicação entre aplicativo, backend e banco de dados deve ser criptografada, protegendo confidencialidade e integridade dos dados transmitidos. |
| RNF20 | O sistema deve rejeitar comandos inválidos, duplicados ou não autorizados, evitando operações incompatíveis com a configuração do tratamento. |

## Regras de negócio a validar

- A contagem do intervalo tem como referência a retirada detectada pelo sensor.
- Após o limite de tolerância, a ausência de retirada gera registro de atraso e bloqueio da próxima contagem no protótipo.
- Uma retirada tardia deve ser registrada com horário real.
- A política para recalcular doses após atrasos precisa ser validada com a orientação prescrita, não presumida pelo software.
