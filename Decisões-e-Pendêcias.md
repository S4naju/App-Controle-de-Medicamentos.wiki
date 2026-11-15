# Decisões Técnicas e Pendências

## Decisões recentes

| Tema | Decisão |
|---|---|
| Identificação de retirada | Sensor de peso substitui RFID. |
| Agendamento | Intervalo entre doses em vez de horários fixos. |
| Início do intervalo | Após retirada detectada, sujeito à regra de segurança do tratamento. |
| Compartilhamento | Vários aplicativos autorizados acessam dados do mesmo dispensador. |
| Persistência | PostgreSQL no Supabase. |
| Backend | C# / ASP.NET Core. |
| Firmware | C++ / ESP32. |

## Pendências a resolver

1. **10 ou 30 minutos:** definir prazo de bloqueio e prazo de alerta crítico, caso sejam eventos distintos.
2. **Atraso prolongado:** definir regra validada para recálculo das doses e necessidade de intervenção do responsável.
3. **Permissões:** estabelecer quem pode visualizar, cadastrar, editar e excluir tratamentos.
4. **Banco:** adicionar vínculo usuário-dispositivo e revisar RLS para o novo modelo compartilhado.
5. **Notificações:** decidir entre PWA, aplicativo móvel e alarmes nativos; push comum não garante toque exato.
6. **Armazenamento:** validar condições específicas de cada medicamento; não assumir prazo universal de segurança.
7. **Operação offline:** testar relógio, sincronização e duplicação de mensagens.

## Histórico de alterações

Registrar aqui data, responsável, descrição e motivo de cada mudança importante na arquitetura e nos requisitos.
