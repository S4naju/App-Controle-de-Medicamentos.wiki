
# Visão Geral do Projeto

## Contexto

O Care Sync propõe um dispensador conectado a um aplicativo para apoiar a organização e o acompanhamento de tratamentos cadastrados. O objetivo é disponibilizar doses nos intervalos definidos, emitir avisos e registrar eventos do equipamento.

## Objetivos

- Cadastrar medicamentos e informações de tratamento.
- Associar medicamentos e cronogramas a um **dispensador**.
- Permitir que mais de um aplicativo autorizado consulte o mesmo dispensador.
- Detectar a **retirada** de uma dose por meio de sensor de peso.
- Registrar liberações, retiradas, atrasos e falhas para relatórios.

## Escopo

O projeto inclui protótipo físico, comunicação com backend, persistência de dados e interface web/móvel. A identificação por pulseira RFID **foi retirada do escopo**.

## Limitações

O sensor de peso não demonstra ingestão. A aplicação em medicamentos reais exige validação do mecanismo, da segurança de armazenamento e das regras clínicas de administração.
