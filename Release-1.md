**Duração:** 2 semanas  
**Objetivo:** Entregar a primeira versão funcional do protótipo Care Sync, integrando cadastro básico, programação de doses, sinalização local e abertura do compartimento correto.

## Infraestrutura e integração inicial

- [ ] Configurar o backend em C# / ASP.NET Core.
- ~~Configurar o banco PostgreSQL no Supabase.~~
- [ ] Criar a estrutura inicial do aplicativo React.
- ~~ Inserir dados de teste no banco ~~
- [ ] Preparar o firmware do ESP32.
- [ ] Implementar comunicação inicial entre ESP32 e backend.

## RF01 — Cadastro e gerenciamento de prescrições

- [ ] Criar cadastro de medicamentos e prescrições.
- [ ] Desenvolver formulário de cadastro no aplicativo.
- [ ] Implementar consulta e edição das prescrições.
- [ ] Validar os dados informados e o intervalo configurado.

## RF02 — Avisos locais de dose

- [ ] Programar acionamento do LED.
- [ ] Programar acionamento do buzzer.
- [ ] Integrar sinalização ao momento programado para disponibilização da dose.

## RF04 — Controle do compartimento

- [ ] Programar o servo motor do dispensador.
- [ ] Associar cada medicamento ao compartimento correspondente.
- [ ] Testar a liberação exclusiva do compartimento correto.
- [ ] Impedir comandos de liberação duplicados durante a mesma operação.

## Testes, defeitos e dívida técnica

- [ ] Realizar teste ponta a ponta do fluxo básico com materiais simulados.
- [ ] Corrigir falhas de integração identificadas na sprint.
- [ ] Registrar limitações técnicas para as próximas releases.
- ~~Documentar como executar a primeira versão.~~