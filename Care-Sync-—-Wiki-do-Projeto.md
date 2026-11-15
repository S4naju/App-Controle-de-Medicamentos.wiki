Bem-vindo a documentação oficial e planejamento do ecossistema **Care Sync**, uma solução híbrida de IoT e aplicação web voltada ao controle, dispensação e monitoramento da administração de medicamentos.

**Projeto Integrador de Engenharia de Software | Bacharelado em Engenharia de Computação — IFRJ Campus Niterói | 2026.2**
>
> **Equipe:** Care Sync Team  
> **Integrantes (graduação):** Ana Julia Sampaio, Maycon Junior e Raimundo Guilherme  
> **Integrantes (técnico):** Hugo Lopes, Michel Campos e Murilo Ribeiro  
> **Repositório:** https://github.com/S4naju/App-Controle-de-Medicamentos  
> **Kanban:** https://github.com/users/S4naju/projects/8/views/1

## Navegação

1. [Visão geral](#1-visão-geral)
2. [Problema e objetivos](#2-problema-e-objetivos)
3. [Público-alvo e escopo](#3-público-alvo-e-escopo)
4. [Funcionamento da solução](#4-funcionamento-da-solução)
5. [Requisitos funcionais](#5-requisitos-funcionais)
6. [Requisitos não funcionais](#6-requisitos-não-funcionais)
7. [Regras de negócio](#7-regras-de-negócio)
8. [Arquitetura e tecnologias](#8-arquitetura-e-tecnologias)
9. [Modelo de dados](#9-modelo-de-dados)
10. [Segurança e privacidade](#10-segurança-e-privacidade)
11. [MVP, testes e planejamento](#11-mvp-testes-e-planejamento)
12. [Decisões e pendências](#12-decisões-e-pendências)
13. [Referências e equipe](#13-referências-e-equipe)

---

## 1. Visão geral

O **Care Sync** é uma proposta acadêmica de solução híbrida que integra um **dispensador inteligente de medicamentos (IoT)** a um **aplicativo web/mobile** de gestão e acompanhamento. A plataforma permite cadastrar medicamentos e tratamentos, acompanhar o funcionamento do dispositivo e consultar registros de dispensação e retirada.

O dispensador utiliza um microcontrolador **ESP32**, mecanismos de liberação acionados por servomotores, avisos sonoros e luminosos e **sensor de peso** para identificar a retirada de uma unidade disponibilizada. O aplicativo permite o acompanhamento remoto por pessoas autorizadas.

**Estado do projeto:** especificação e desenvolvimento de um protótipo acadêmico. As funcionalidades descritas nesta wiki são requisitos e comportamentos planejados, não garantias de implementação concluída ou de validação clínica.

## 2. Problema e objetivos

### Problema

Pessoas que utilizam medicamentos regularmente podem enfrentar dificuldades para organizar horários, identificar doses e acompanhar o que foi efetivamente disponibilizado ou retirado. Familiares e cuidadores também podem ter dificuldade para acompanhar a rotina a distância.

### Objetivo geral

Desenvolver um sistema integrado de hardware e software para **organizar a dispensação de unidades sólidas compatíveis**, registrar eventos e oferecer acompanhamento remoto da rotina de medicamentos.

### Objetivos específicos

- Permitir cadastro e manutenção de medicamentos, quantidades e tratamentos.
- Associar medicamentos a compartimentos de um dispensador.
- Acionar avisos sonoros e luminosos e o mecanismo de liberação previsto.
- Detectar a **retirada** por sensor de peso e registrar o horário do evento.
- Calcular o próximo evento a partir do intervalo configurado, conforme a regra aprovada para o tratamento.
- Exibir status, pendências, histórico e notificações no aplicativo.
- Permitir que mais de um usuário autorizado acompanhe o mesmo dispensador.
- Proteger os dados e evitar dispensações duplicadas ou indevidas.

## 3. Público-alvo e escopo

A proposta considera pacientes, familiares, cuidadores e profissionais que auxiliam na organização de medicamentos, em contextos domésticos ou institucionais. O acesso às informações deve ser autorizado.

### Dentro do escopo do protótipo

- Aplicação web responsiva para cadastro, configuração e acompanhamento.
- Dispensador demonstrativo com ESP32, compartimento(s), servomotor, buzzer, LED e sensor de peso.
- Comunicação entre dispositivo, API e banco de dados.
- Registro de liberação, retirada, atraso e falhas.
- Controle básico de estoque e acompanhamento do tempo de armazenamento informado.

### Fora do escopo e limitações

- O Care Sync **não prescreve medicamentos** nem determina doses por conta própria.
- A retirada identificada pelo sensor **não comprova ingestão**.
- O protótipo **não é um dispositivo médico validado** para utilização por pacientes reais.
- O MVP deve ser demonstrado com **materiais inertes e dados fictícios**.
- O armazenamento fora da embalagem original depende de compatibilidade e condições específicas de cada medicamento; o prazo de sete dias citado no projeto é uma **referência interna**, não uma regra universal de segurança.

## 4. Funcionamento da solução

### 4.1 Cadastro e vínculo do dispensador

O dispensador possui identificação própria. Uma pessoa autorizada vincula o dispositivo ao aplicativo por meio de um processo de autenticação que utiliza **identificador do dispositivo e senha**. A proposta atual permite que **vários aplicativos autorizados acessem o mesmo dispensador**, visualizando os medicamentos e os cronogramas associados a ele.

O compartilhamento está vinculado ao **dispositivo**, não à instalação isolada do aplicativo. A implementação deverá validar permissões no servidor e permitir revogar vínculos.

### 4.2 Cadastro e programação

O usuário autorizado registra o medicamento, a quantidade prevista por dose, o compartimento, o período do tratamento e o **intervalo entre doses**, conforme orientação previamente definida. O sistema orienta o abastecimento manual e verifica conflitos de compartimentos.

**Evolução da regra:** a proposta inicial utilizava horários fixos; a versão discutida pela equipe passou a priorizar **intervalos contados a partir da retirada detectada**, respeitadas as regras do tratamento e a validação de segurança.

### 4.3 Liberação, retirada e próximo intervalo

```mermaid
flowchart TD
    A[Tratamento configurado] --> B[Próxima dose prevista]
    B --> C[Validação e acionamento do compartimento]
    C --> D[Alerta por buzzer e LED]
    D --> E{Sensor detectou retirada?}
    E -->|Sim| F[Registrar data e hora da retirada]
    F --> G[Calcular próximo intervalo conforme regra do tratamento]
    E -->|Não| H[Registrar pendência e emitir alerta no prazo definido]
    H --> I[Manter contagem suspensa até resolução da pendência]
    I --> E
```

**Exemplo ilustrativo:** se uma unidade é retirada às 08h05 e o tratamento demonstrativo prevê intervalo de oito horas, o sistema pode calcular 16h05 como referência seguinte. Esse cálculo não substitui orientação profissional e não deve redefinir automaticamente uma prescrição real após atrasos.

O sistema deve distinguir os eventos **dose programada**, **comando enviado**, **dose liberada**, **dose retirada** e, quando houver declaração explícita no aplicativo, **ingestão informada pelo usuário**.

### 4.4 Atrasos e alertas

A lógica discutida prevê suspender a contagem enquanto a unidade não for retirada. O documento de requisitos mais recente especifica **alerta crítico após 30 minutos** sem retirada; conversas anteriores mencionaram **10 minutos** para a primeira tolerância/bloqueio. Esses dois marcos precisam ser harmonizados: por exemplo, um aviso inicial aos 10 minutos e alerta crítico aos 30 minutos, **se a equipe aprovar essa regra**.

Atrasos prolongados exigem tratamento seguro; a solução não deve liberar automaticamente uma dose adicional sem validação da programação aplicável.

### 4.5 Monitoramento e histórico

O aplicativo deverá mostrar conexão do dispositivo, compartimentos, medicamentos associados, próximo evento previsto e registros anteriores. Os relatórios podem incluir número de liberações, retiradas detectadas, retiradas dentro do prazo, atrasos e falhas. Os indicadores devem ser nomeados como **retirada** ou **dispensação**, nunca como ingestão comprovada pelo sensor.

## 5. Requisitos funcionais

Os códigos abaixo reproduzem, com ajustes mínimos de redação, os **RF01–RF07 do documento técnico mais recente**.

| Código | Requisito |
|---|---|
| **RF01** | O sistema web deve permitir cadastro, edição e exclusão de receitas médicas, vinculando medicamento, dosagem e programação. |
| **RF02** | O dispensador IoT deve acionar buzzer e LED no momento programado para a dose. |
| **RF03** | O hardware deve utilizar sensor de peso para detectar e registrar a retirada do medicamento, permitindo iniciar a contagem do intervalo seguinte. |
| **RF04** | O microcontrolador deve acionar o servomotor para destravar somente o compartimento correspondente à dose validada. |
| **RF05** | O sistema deve permitir que múltiplos usuários vinculem seus aplicativos ao mesmo dispensador mediante autenticação por senha, com acesso aos medicamentos e cronogramas associados. |
| **RF06** | O backend deve enviar notificações pelo aplicativo informando a retirada do medicamento ao cuidador. |
| **RF07** | O sistema deve emitir alerta crítico de atraso se a retirada não ocorrer em até **30 minutos** após o alarme inicial. |

> **Nota de consistência:** RF01 e RF02 ainda usam a linguagem de horários programados do documento. Na implementação, o instante programado pode ser **calculado a partir de intervalos**, e não necessariamente cadastrado como horário fixo.

## 6. Requisitos não funcionais

Resumo dos RNF01–RNF17 da documentação técnica, agrupados por assunto:

| Código | Exigência documentada |
|---|---|
| RNF01 | Comunicação com serviços em nuvem e interfaces de API; a redação original mistura HTTPS, WebSockets, REST, MQTT e PostgreSQL e requer revisão técnica. |
| RNF02 | Integração com mensageria externa via webhook/JSON, com meta de até dois segundos após validação física. |
| RNF03 | Persistir eventos não sincronizados em memória não volátil e retransmiti-los após reconexão. |
| RNF04 | **Obsoleto:** latência de até 500 ms entre RFID e destravamento; deve ser substituído por métrica relacionada ao novo mecanismo. |
| RNF05 | Meta de disponibilidade de 99,5% para backend e banco de dados em nuvem. |
| RNF06 | Firmware modular para permitir calibração de sensores e servos. |
| RNF07 | Aplicativo de gestão em formato PWA responsivo, compatível com navegadores principais. |
| RNF08 | Proteção de dados sensíveis em trânsito e em repouso, com criptografia. |
| RNF09 | Interface física sem necessidade de tela sensível ao toque, com sinais luminosos e sonoros. |
| RNF10 | Acesso aos dados restrito a usuários autorizados e vinculados ao dispensador. |
| RNF11 | Comunicação criptografada entre aplicativo, backend e banco de dados. |
| RNF12 | Impedir comandos duplicados ou inválidos e liberações fora da programação autorizada. |
| RNF13 | Interface responsiva para computador, tablet e smartphone. |
| RNF14 | Mensagens claras sobre dispensações, falhas e baixo estoque. |
| RNF15 | Firmware em C/C++; interface em React, CSS e JavaScript; persistência SQL. |
| RNF16 | Comunicação entre dispositivo e servidor via MQTT. |
| RNF17 | Tratamento de dados conforme LGPD e medidas de proteção apropriadas. |

**Revisões recomendadas:** RNF07 e RNF13 possuem sobreposição; RNF08 e RNF11 também. A meta de 99,5% deve ser tratada como **requisito**, não como disponibilidade já alcançada.

## 7. Regras de negócio

### Regras documentadas

- **RN01:** somente permitir liberação quando houver programação e quantidade definida; impedir repetição do mesmo evento sem autorização explícita.
- **RN02:** não permitir liberação superior ao estoque disponível; registrar falha em caso de insuficiência.
- **RN03:** registrar individualmente cada tentativa de dispensação, com data/hora, medicamento, quantidade e resultado, preservando o histórico mesmo após alterações na programação.

### Regras atualizadas ou propostas para validação

- **RN04 (proposta):** iniciar o próximo intervalo após evento de retirada identificado pelo sensor, conforme regra validada para o tratamento.
- **RN05 (proposta):** quando não houver retirada no prazo definido, registrar pendência, emitir alerta e impedir que a contagem avance automaticamente.
- **RN06 (proposta):** permitir vários vínculos autorizados ao mesmo dispensador, com controle de acesso no backend.
- **RN07 (proposta):** uma retransmissão do mesmo evento IoT não pode gerar nova dispensação ou registro duplicado.
- **RN08 (proposta):** falhas ou leituras incertas do sensor não podem ser tratadas como retirada confirmada.

## 8. Arquitetura e tecnologias

A arquitetura adotada é **em camadas**: apresentação, lógica de negócio, persistência e integração IoT.

```mermaid
flowchart LR
    U[Usuários autorizados] --> APP[App Web / PWA React]
    APP <-->|HTTPS| API[API C# / ASP.NET Core]
    API <-->|SQL / conexão segura| DB[(PostgreSQL / Supabase)]
    API <-->|MQTT via broker| ESP[ESP32 - firmware C++]
    ESP --> SERVO[Servomotor]
    ESP --> PESO[Sensor de peso]
    ESP --> SINAL[Buzzer e LED]
    API --> NOTIF[Serviço de notificações]
    NOTIF --> APP
```

| Tecnologia | Papel |
|---|---|
| **React + JavaScript + CSS** | Interface de cadastro, gestão e acompanhamento. |
| **C# / ASP.NET Core** | API, autenticação, validações e regras de negócio. |
| **ESP32 + C++** | Controle físico, leitura do sensor e comunicação IoT. |
| **MQTT** | Mensagens entre equipamento e servidor, por meio de broker. |
| **PostgreSQL / Supabase** | Persistência de usuários, dispositivos, tratamentos, eventos e alertas. |
| **GitHub** | Versionamento, colaboração e publicação da wiki. |
| **VS Code** | Ambiente de desenvolvimento. |

O PDF técnico registra **PostgreSQL e hospedagem local para testes**. O uso de **Supabase** e a lógica por intervalos são decisões posteriores discutidas durante a evolução do projeto. Integrações externas, como WhatsApp, aparecem na documentação como proposta, mas não estão confirmadas como parte concluída do MVP.

## 9. Modelo de dados

O modelo relacional **original** do PDF contém `Usuario`, `Paciente`, `Dispositivo`, `Receita` e `Historico`, incluindo campo RFID. Ele documenta uma etapa anterior e **não representa integralmente a versão atual**.

A estrutura de trabalho mais recente discutida para o Supabase removeu a pulseira RFID e passou a considerar **dez tabelas**:

| Tabela | Responsabilidade |
|---|---|
| `usuario` | Identidade e informações básicas do usuário. |
| `paciente` | Pessoa acompanhada pelo sistema. |
| `dispositivo` | Identificação e estado do dispensador. |
| `vinculo_dispositivo` | Associação entre paciente e dispositivo ao longo do tempo. |
| `compartimento` | Compartimentos físicos disponíveis. |
| `medicamento` | Cadastro dos medicamentos. |
| `abastecimento` | Estoque informado e datas de abastecimento. |
| `tratamento` | Intervalo entre doses, período e estado da contagem. |
| `dispensacao` | Programação, liberação, retirada detectada e falhas. |
| `alerta` | Atrasos, falhas, estoque e demais avisos. |

**Alteração ainda necessária no modelo:** o novo compartilhamento de um dispensador entre **múltiplos usuários** exige uma relação de autorização usuário–dispositivo, por exemplo `acesso_dispositivo`. A versão anterior com dez tabelas **não deve ser apresentada como modelo final validado** sem incorporar esse relacionamento e revisar suas políticas de acesso.

A tabela `dispensacao` também pode conter `chave_evento_dispositivo` para identificar retransmissões do mesmo evento, evitando duplicidade de processamento.

## 10. Segurança e privacidade

- Exigir autenticação para acesso ao aplicativo e autorização explícita para vincular um dispensador.
- Verificar no **backend** se cada usuário pode consultar ou alterar dados daquele dispositivo.
- Não armazenar senhas em texto puro; usar mecanismos apropriados de hash e autenticação.
- Proteger comunicações com TLS e usar autenticação e autorização no canal MQTT.
- Aplicar políticas de acesso ao banco de dados, incluindo **Row Level Security (RLS)** quando aplicável.
- Registrar operações críticas e alterações de programação com data, hora e origem.
- Evitar repetição de comandos após reconexão e não presumir sucesso em caso de falha do sensor.
- Observar a **LGPD**, minimizando os dados pessoais e de saúde coletados.

O compartilhamento de acesso por senha de vínculo não deve significar compartilhamento irrestrito: é necessário prever revogação de acesso e, preferencialmente, permissões distintas para leitura e alteração.

## 11. MVP, testes e planejamento

### Escopo mínimo demonstrável

1. Cadastro e autenticação de usuário de teste.
2. Cadastro de dispensador e vínculo autorizado.
3. Cadastro de medicamento, compartimento, quantidade e intervalo.
4. Simulação ou acionamento demonstrativo de liberação.
5. Detecção simulada ou física de retirada por sensor de peso.
6. Registro do evento no banco e atualização do acompanhamento.
7. Exibição de alerta, atraso e histórico.

### Cronograma de referência do documento-base

| Semana | Meta |
|---|---|
| 1 | Modelagem, contas, vínculos e telas principais. |
| 2 | Cadastro de medicamentos, compartimentos e programação persistida. |
| 3 | Integração do dispositivo demonstrativo, eventos e alertas. |
| 4 | Testes ponta a ponta, falhas, permissões, correções e documentação. |

### Cenários de teste sugeridos

- Cadastro válido e tentativa de vinculação com senha incorreta.
- Dois usuários autorizados consultando o mesmo dispensador.
- Tentativa de acesso por usuário não vinculado.
- Retirada detectada pelo sensor e atualização do horário de referência.
- Ausência de retirada e emissão do alerta no prazo configurado.
- Falha ou oscilação do sensor sem confirmação indevida de retirada.
- Queda de internet, armazenamento local do evento e sincronização posterior.
- Reenvio de mensagem MQTT sem duplicação da operação.
- Estoque insuficiente e tentativa de acionamento de compartimento incorreto.

**Critério de segurança:** se o mecanismo físico não estiver confiável, demonstrar o fluxo com simulador e declarar a limitação. Utilizar materiais inertes, não medicamentos reais.

## 12. Decisões e pendências

| Tema | Situação |
|---|---|
| Identificação por pulseira RFID | **Removida** do projeto atual. |
| Confirmação física | **Sensor de peso** detecta retirada, não ingestão. |
| Programação | **Intervalos** entre doses, em vez de depender exclusivamente de horários fixos. |
| Compartilhamento | Vários usuários autorizados podem acompanhar o mesmo dispensador. |
| Banco de dados | Supabase/PostgreSQL em evolução; ajustar relacionamento usuário–dispositivo. |
| Prazo de atraso | **Pendente de harmonização:** 10 min nas discussões anteriores; 30 min para alerta crítico no RF07 mais recente. |
| Notificações | Avisos no app previstos; tecnologia de push/alarme em segundo plano a definir. |
| Autorização | Definir se todos os usuários vinculados podem editar ou se haverá perfis de permissão. |
| Retirada tardia | Definir regra segura para recálculo do intervalo após atraso prolongado. |
| Segurança física | Validar calibração, confiabilidade do sensor, servo e prevenção de doses duplicadas. |

## 13. Referências e equipe

### Documentos de referência

1. **Dispositivo IoT e App Gestão de Medicamentos** — documento-base de contextualização, módulos, fluxos, restrições e prioridades do MVP (8 páginas).
2. **Documentação de Engenharia de Software — Care Sync** — documentação técnica da equipe, versão 1.0 de **08/11/2026**, contendo requisitos, regras de negócio, diagramas, modelo relacional e decisões tecnológicas (10 páginas).
3. **Decisões posteriores da equipe registradas nas conversas de desenvolvimento** — substituição do RFID pelo sensor de peso; lógica por intervalos; compartilhamento de dispensadores; uso de Supabase.

### Repositório e acompanhamento

- **Código-fonte:** https://github.com/S4naju/App-Controle-de-Medicamentos
- **Wiki:** https://github.com/S4naju/App-Controle-de-Medicamentos/wiki
- **Kanban:** https://github.com/users/S4naju/projects/8/views/1

---

*Esta wiki é uma síntese documental para o projeto acadêmico. Os requisitos, diagramas e modelos deverão ser atualizados conforme as decisões forem formalmente aprovadas pela equipe.*

