# Arquitetura e Decisões Técnicas

## Arquitetura proposta

```mermaid
flowchart LR
    A[Aplicativo web/móvel] <-->|HTTPS| B[Backend C# / ASP.NET Core]
    B <-->|Conexão segura| C[(Supabase PostgreSQL)]
    B <-->|Mensagens autenticadas| D[ESP32]
    D --> E[Servo, LED e buzzer]
    F[Sensor de peso] --> D
```

A comunicação exata entre backend e ESP32 (por exemplo, MQTT) deverá ser confirmada e documentada pela equipe. O diagrama representa a arquitetura **planejada**, não a implementação concluída.

## Decisões

| Tema | Definição atual |
|---|---|
| Plataforma de dados | PostgreSQL / Supabase |
| Backend | C# / ASP.NET Core |
| Hardware | ESP32 e firmware em C++ |
| Confirmação física | Sensor de peso detecta retirada, não ingestão |
| Programação de doses | Intervalos configurados, não lista obrigatória de horários fixos |
| Compartilhamento | Acesso de múltiplos aplicativos ao mesmo dispensador após autorização |
| Segurança | Autorização por dispositivo, credenciais protegidas, comunicação criptografada |

## Questões em aberto

- Estratégia de notificações e comportamento com app fechado.
- Regra de retomada após retirada muito atrasada, a validar com orientação de administração do medicamento.
- Persistência offline e sincronização do ESP32.
- Modelo final de permissões (edição ou apenas leitura para cada vínculo).

**Documento de decisões arquiteturais oficial:** [INSERIR LINK].
