# Release 2 — Sprint 1R2

**Duração:** 1 semana  
**Objetivo:** Adicionar a detecção de retirada do medicamento e o controle dos intervalos entre doses.

## RF03 — Sensor de peso e registro de retirada

- [ ] Integrar o sensor de peso ao ESP32.
- [ ] Calibrar o sensor e definir critérios de leitura estável.
- [ ] Detectar a retirada de um item da bandeja.
- [ ] Enviar o evento de retirada ao backend.
- [ ] Registrar data, hora, dispositivo e resultado do evento no histórico.

## Controle de intervalos

- [ ] Implementar intervalo configurável entre doses.
- [ ] Iniciar a contagem do próximo intervalo após a retirada detectada, conforme regra de negócio a validar.
- [ ] Definir comportamento quando não houver retirada no tempo esperado.
- [ ] Evitar que leituras repetidas gerem eventos duplicados.

## Testes, defeitos e dívida técnica

- [ ] Testar a detecção com materiais simulados.
- [ ] Corrigir leituras instáveis ou falsos eventos.
- [ ] Testar a sincronização entre dispositivo e backend.
- [ ] Documentar o procedimento de calibração.

