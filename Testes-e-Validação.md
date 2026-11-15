# Testes e Validação

## Cenários prioritários

| ID | Cenário | Resultado esperado |
|---|---|---|
| T01 | Cadastrar tratamento | Registro associado ao dispensador correto. |
| T02 | Momento de liberação | Compartimento correto destravado e sinalização ativada. |
| T03 | Retirada detectada | Evento registrado com horário e próxima contagem calculada conforme regra. |
| T04 | Dose não retirada no prazo | Atraso registrado, alerta emitido e estado bloqueado conforme especificação. |
| T05 | Retirada após atraso | Horário real registrado, sem apagar histórico de atraso. |
| T06 | Retransmissão do mesmo evento | Não gerar dispensação duplicada. |
| T07 | Usuário sem vínculo | Acesso negado aos dados do dispensador. |
| T08 | Dois usuários vinculados | Ambos consultam o mesmo cronograma autorizado. |
| T09 | Queda e retorno de rede | Eventos reconciliados sem duplicidade. |
| T10 | Oscilação no sensor de peso | Não registrar retirada falsa. |

## Evidências

Adicionar capturas da interface, logs do ESP32, resultados de consultas SQL e vídeos de testes do protótipo. Não incluir dados pessoais reais nas evidências públicas.
