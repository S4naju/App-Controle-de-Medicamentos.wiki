# Banco de Dados

## Tecnologia

Banco relacional PostgreSQL hospedado no Supabase. A estrutura abaixo descreve o **modelo lógico proposto** após a retirada do RFID; não substitui a verificação do script SQL efetivamente executado.

## Tabelas do modelo

| Tabela | Responsabilidade |
|---|---|
| `usuario` | Dados de identificação e autenticação da pessoa que usa o app. |
| `paciente` | Pessoa associada a tratamentos. |
| `dispositivo` | Dispensador físico, identificação e estado de conexão. |
| `vinculo_dispositivo` | Associação entre paciente e dispositivo ao longo do tempo. |
| `compartimento` | Compartimentos físicos do dispensador. |
| `medicamento` | Cadastro dos medicamentos. |
| `abastecimento` | Quantidade, compartimento e período de armazenamento. |
| `tratamento` | Intervalo entre doses, quantidade e estado da contagem. |
| `dispensacao` | Programação, liberação, retirada detectada e status. |
| `alerta` | Atrasos, falhas e avisos. |

## Alteração necessária para o compartilhamento

A nova regra de acesso exige uma relação **usuário ↔ dispositivo** (por exemplo, tabela `acesso_dispositivo`). Ela ainda precisa ser incorporada ao SQL e às políticas RLS. Não se deve presumir que a estrutura anterior, centrada em um único usuário, já implemente esse compartilhamento.

## Campos relevantes

- `tratamento.intervalo_minutos`: intervalo configurado.
- `tratamento.proxima_dose_em`: próxima dose calculada.
- `tratamento.estado_contagem`: aguardando, contando, bloqueado ou finalizado.
- `dispensacao.data_hora_retirada`: momento de retirada detectada.
- `dispensacao.retirada_confirmada_sensor`: confirmação pelo sensor.
- `dispensacao.chave_evento_dispositivo`: identificador para evitar duplicação de eventos retransmitidos.

## Segurança dos dados

Utilizar autenticação, controle de autorização por dispensador, políticas RLS adequadas e credenciais protegidas. O Supabase é um serviço em nuvem; a separação entre usuários é **lógica**, não um banco físico isolado por instalação.
