# Arquitetura do Sistema

## Componentes propostos

- **Interface:** React (web); a escolha entre PWA e aplicativo móvel nativo/híbrido ainda afeta os alarmes em segundo plano.
- **Backend:** C# com ASP.NET Core para autenticação, autorização, regras de negócio e comunicação.
- **Banco de dados:** PostgreSQL no Supabase.
- **Hardware:** ESP32 com firmware em C++.
- **Comunicação:** MQTT foi considerado para eventos e comandos do equipamento.

```mermaid
flowchart LR
    U[Aplicativos autorizados] --> B[Backend ASP.NET Core]
    B <--> DB[(Supabase / PostgreSQL)]
    B <--> M[Mensageria MQTT]
    M <--> E[ESP32 / Dispensador]
    E --> S[Sensor de peso]
    E --> A[Servo, LED e buzzer]
```

## Fluxo de evento

1. O backend e o dispensador sincronizam a configuração autorizada.
2. No momento previsto, o dispensador disponibiliza a dose.
3. O sensor detecta a retirada e o ESP32 envia o evento com identificador único.
4. O backend registra o evento e atualiza o estado do tratamento conforme a regra definida.
5. Os aplicativos vinculados recebem a atualização.

## Operação sem conexão

A persistência local de programação no ESP32 e a sincronização posterior são objetivos de arquitetura que exigem testes de relógio, reconexão e prevenção de eventos duplicados.
