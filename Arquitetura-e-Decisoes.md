# Arquitetura e Decisões Técnicas

## Arquitetura proposta

**Arquitetura e Decisões**

```mermaid
flowchart LR
    A[App PWA - React] <-->|HTTPS/JSON| B[API FastAPI]
    B <-->|SQL / PostgREST| C[(Supabase: PostgreSQL + Auth)]
    B <-->|MQTT + TLS| D[Broker EMQX]
    D <-->|MQTT + TLS| E[Dispensador ESP32]
```

| Camada | Tecnologia |
|---|---|
| Front-end | React + Vite (PWA) |
| Backend | Python + FastAPI |
| Banco e autenticação | PostgreSQL e Auth no Supabase |
| Mensageria | MQTT com TLS (EMQX) |
| Firmware | C++ (Arduino) no ESP32 |

**Riscos e Pendências → Registro de mudanças**, acrescente:

| Data | Mudança | Motivo | Responsável |
|---|---|---|---|
| (data da decisão) | Backend trocado de C#/ASP.NET Core para Python/FastAPI | (preencher o motivo) | Equipe |
| (data da decisão) | Retirada detectada por sensor de presença IR no lugar do sensor de peso | (preencher o motivo) | Equipe de IoT |
| 16/12/2026 | Criada a página Dívidas Técnicas e as tarefas `divida-tecnica` no Kanban | Atividade de gestão de DT | Equipe |