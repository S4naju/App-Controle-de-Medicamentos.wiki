# Hardware e Funcionamento

## Elementos do protótipo

| Componente | Função |
|---|---|
| ESP32 | Controle do equipamento e comunicação. |
| Sensor de peso | Detectar mudança de peso compatível com retirada da dose. |
| Servo motor | Destravar o compartimento selecionado. |
| LED | Sinalização visual. |
| Buzzer | Sinalização sonora. |
| Compartimentos | Armazenar doses conforme o projeto físico. |

**RFID não faz mais parte do sistema.**

## Sequência proposta

```mermaid
flowchart TD
    A[Momento previsto da dose] --> B[Autorizar e liberar compartimento]
    B --> C[Ativar LED e buzzer]
    C --> D{Retirada detectada?}
    D -->|Sim| E[Registrar horário de retirada]
    E --> F[Calcular próximo intervalo conforme regra]
    D -->|Não, prazo atingido| G[Registrar atraso e bloquear contagem]
    G --> H[Emitir alerta]
    H --> I{Retirada posterior?}
    I -->|Sim| E
```

## Cuidados técnicos

A detecção por peso precisa de calibração, tratamento de ruído e teste contra leituras falsas. A confirmação de retirada não equivale à confirmação de ingestão. O uso de cápsulas simuladas é apropriado para validar o protótipo antes de qualquer aplicação real.
