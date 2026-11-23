## 1. Requisitos funcionais

Os requisitos funcionais definem as funcionalidades que o sistema Care Sync deverá oferecer.

| Código | Descrição | Sprint prevista |
|---|---|---|
| RF01 | O sistema web deve permitir o cadastro, edição e exclusão de receitas médicas, vinculando remédio, dosagem e horário. | R1 |
| RF02 | O dispensador IoT deve acionar sinalizadores sonoros (buzzer) e luminosos (LED) no horário exato configurado para a dose. | R1 |
| RF03 | O hardware deve utilizar um sensor de peso para detectar e registrar a retirada do medicamento do compartimento de dispensação, permitindo o início da contagem do intervalo para a próxima dose. | 1R2 |
| RF04 | O microcontrolador deve acionar o servo motor para destravar unicamente o compartimento correspondente à dose validada. | R1 |
| RF05 | O sistema deve permitir que múltiplos usuários vinculem seus aplicativos a um mesmo dispensador mediante autenticação por senha, possibilitando o acesso compartilhado aos medicamentos cadastrados e aos respectivos cronogramas de dispensação. | 2R2 |
| RF06 | O backend deve disparar notificações automáticas pelo aplicativo informando a retirada do medicamento ao cuidador. | 2R2 |
| RF07 | O sistema deve emitir alerta crítico de dose atrasada caso a retirada não ocorra em até 30 minutos após o alarme inicial. | 1R3 |

## 2. Requisitos não funcionais

Os requisitos não funcionais estabelecem critérios de qualidade, desempenho, segurança, confiabilidade, compatibilidade e restrições tecnológicas para o sistema.

### 2.1 Comunicação de dados, interface e interoperabilidade

| Código | Descrição |
|---|---|
| RNF01 | O hardware deve comunicar-se com a nuvem utilizando o protocolo leve MQTT (com suporte a TLS), enquanto a interface web comunica-se com a API REST via HTTPS/JSON. |
| RNF02 | A API de mensageria externa deve ser acionada via Webhooks com payload JSON padronizado em menos de 2 segundos após a validação física. |

### 2.2 Confiabilidade

| Código | Descrição |
|---|---|
| RNF03 | O hardware deve registrar transações não sincronizadas em memória não volátil (EEPROM/Flash) e retransmiti-las assim que a rede for restabelecida. |

### 2.3 Desempenho e robustez

| Código | Descrição |
|---|---|
| RNF04 | O tempo entre o recebimento/disparo do comando de liberação e o destravamento mecânico do compartimento (servo motor) não deve exceder 500 milissegundos. |

### 2.4 Disponibilidade

| Código | Descrição |
|---|---|
| RNF05 | O serviço backend e o banco de dados em nuvem devem manter disponibilidade operacional mínima de 99,5%. |

### 2.5 Manutenibilidade

| Código | Descrição |
|---|---|
| RNF06 | A arquitetura do firmware deve ser modular, permitindo calibração individual do sensor de peso e dos servo motores sem refatoração do núcleo lógico. |

### 2.6 Portabilidade

| Código | Descrição |
|---|---|
| RNF07 | A interface de gestão do cuidador deve ser um Progressive Web App (PWA) totalmente responsivo, compatível com Chrome, Safari e Edge. |
| RNF09 | A interface do dispensador físico deve operar sem telas sensíveis ao toque, utilizando apenas feedback sonoro e luminotécnico de alto contraste. |

### 2.7 Proteção e segurança

| Código | Descrição |
|---|---|
| RNF08 | Todos os dados sensíveis de saúde e prontuários devem ser criptografados em trânsito (TLS 1.3) e em repouso (AES-256). |
| RNF10 | O sistema deve garantir que as informações dos medicamentos, tratamentos e históricos de dispensação sejam acessíveis apenas aos usuários autorizados e vinculados ao respectivo dispensador. |
| RNF11 | O sistema deve utilizar comunicação criptografada entre o aplicativo, o backend e o banco de dados, garantindo a confidencialidade e a integridade das informações transmitidas. |
| RNF12 | O sistema deverá impedir que comandos duplicados ou inválidos provoquem dispensações não programadas, garantindo que cada medicamento seja liberado somente conforme os horários e quantidades previamente configurados. |

### 2.8 Usabilidade

| Código | Descrição |
|---|---|
| RNF13 | O sistema deverá apresentar uma interface responsiva, adaptando-se a computadores, tablets e smartphones sem comprometer suas funcionalidades. |
| RNF14 | O sistema deverá apresentar mensagens claras e de fácil compreensão para indicar dispensações realizadas, falhas de funcionamento e quantidade baixa de medicamentos. |

### 2.9 Restrições de projeto e tecnológicas

| Código | Descrição |
|---|---|
| RNF15 | O firmware deve ser desenvolvido em C/C++ sobre o framework Arduino/ESP-IDF e a interface administrativa em React, CSS3, JavaScript e SQL. |
| RNF16 | A comunicação entre o dispensador físico e o servidor deverá utilizar o protocolo MQTT, sendo o firmware do microcontrolador desenvolvido em C++. |

### 2.10 Restrições legais

| Código | Descrição |
|---|---|
| RNF17 | O sistema deverá observar a Lei Geral de Proteção de Dados Pessoais (LGPD — Lei nº 13.709/2018), garantindo o tratamento adequado dos dados pessoais e de saúde dos usuários, incluindo medidas de proteção e acesso restrito. |

## 3. Regras de negócio

As regras de negócio definem condições que devem ser respeitadas durante a operação do Care Sync.

| Código | Descrição |
|---|---|
| RN01 | A liberação de medicamentos somente poderá ocorrer quando houver um horário previamente cadastrado e uma quantidade definida para a dose. Não será permitida mais de uma dispensação para o mesmo agendamento, salvo mediante reagendamento explícito do usuário. |
| RN02 | A quantidade de medicamentos dispensada não poderá ultrapassar o estoque disponível no compartimento correspondente. Caso a quantidade seja insuficiente, a dispensação deverá ser impedida e uma ocorrência deverá ser registrada no sistema. |
| RN03 | Toda tentativa de dispensação deverá possuir um registro individual com data, horário, medicamento, quantidade e resultado da operação. Os registros históricos não poderão ser alterados automaticamente por modificações posteriores nos horários cadastrados. |

### Regra de armazenamento

O projeto estabelece um limite de referência de **7 dias** para o período de permanência dos medicamentos no dispensador, com emissão de alerta ao cuidador quando esse limite for atingido. Esse prazo é uma referência definida na documentação do projeto e não substitui as orientações específicas de conservação de cada medicamento.

## 4. Histórias de usuário selecionadas

As histórias abaixo representam as funcionalidades selecionadas para especificação do MVP. Cada história apresenta seu objetivo, requisitos relacionados e critérios de aceitação.

### HU01 — Acessar o sistema

**Descrição:** Como usuário, quero acessar o Care Sync por meio da minha conta, para utilizar as funcionalidades do sistema de maneira segura.

**Requisitos relacionados:** RNF10, RNF11 e RNF17.

**Critérios de aceitação:**
- **Acesso válido:** Dado que possuo uma conta cadastrada, quando informar minhas credenciais corretas, então o sistema deverá permitir meu acesso.
- **Credenciais inválidas:** Dado que estou na tela de acesso, quando informar credenciais incorretas, então o sistema deverá impedir a autenticação e apresentar uma mensagem de erro.
- **Acesso não autenticado:** Dado que não estou autenticado, quando tentar acessar informações privadas, então o sistema deverá bloquear a solicitação.

### HU02 — Associar os medicamentos aos compartimentos

**Descrição:** Como cuidador, quero associar cada medicamento a um compartimento específico do dispensador, para garantir que a liberação ocorra no local correto.

**Critérios de aceitação:**
- **Associação válida:** Dado que existe um compartimento disponível, quando associar um medicamento a ele, então o sistema deverá registrar a associação.
- **Compartimento ocupado:** Dado que o compartimento já possui um abastecimento ativo, quando tentar associar outro medicamento ao mesmo local, então o sistema deverá impedir o conflito.
- **Compartimento inválido:** Dado que o compartimento informado não pertence ao dispensador, quando tentar realizar a associação, então o sistema deverá rejeitar a operação.

### HU03 — Compartilhar o dispensador com outros usuários

**Descrição:** Como proprietário de um dispensador, quero permitir que outros usuários autorizados tenham acesso ao mesmo dispositivo, para que familiares e cuidadores possam acompanhar os medicamentos e tratamentos.

**Requisitos relacionados:** RF05, RNF10 e RNF17.

**Critérios de aceitação:**
- **Acesso compartilhado:** Dado que outro usuário realizou a vinculação com as credenciais válidas, quando o acesso for autorizado, então ele deverá conseguir visualizar os dados compartilhados do dispensador.
- **Acesso não autorizado:** Dado que um usuário não possui vínculo ativo com o dispositivo, quando tentar consultar seus medicamentos ou tratamentos, então o sistema deverá bloquear o acesso.
- **Revogação do acesso:** Dado que um vínculo de acesso foi desativado, quando o usuário tentar consultar novamente os dados do dispensador, então o sistema deverá negar o acesso.

### HU04 — Consultar o histórico de dispensações

**Descrição:** Como cuidador, quero consultar o histórico de dispensações e retiradas, para acompanhar os eventos registrados e identificar atrasos ou falhas.

**Requisitos relacionados:** RN03, RNF10 e RNF14.

**Critérios de aceitação:**
- **Consulta do histórico:** Dado que existem dispensações registradas, quando acessar o histórico, então o sistema deverá apresentar os eventos relacionados aos dispositivos e tratamentos autorizados.
- **Histórico vazio:** Dado que ainda não existem dispensações registradas, quando acessar o histórico, então o sistema deverá informar que não há registros disponíveis.
- **Preservação dos registros:** Dado que uma dispensação foi finalizada, quando houver alteração posterior no cadastro do medicamento ou tratamento, então o registro histórico deverá permanecer preservado.
- **Acesso não autorizado:** Dado que não possuo vínculo ativo com o dispensador, quando tentar consultar seu histórico, então o sistema deverá bloquear o acesso.

### HU05 — Sincronizar eventos após falhas de conexão

**Descrição:** Como cuidador, quero que os eventos registrados pelo dispensador sejam sincronizados com o servidor após o restabelecimento da conexão, para evitar a perda de informações sobre as dispensações.

**Requisitos relacionados:** RNF01, RNF03, RNF12 e RNF16.

**Critérios de aceitação:**
- **Falha de conexão:** Dado que o dispensador perdeu a conexão com o servidor, quando ocorrer um evento que precise ser registrado, então o dispositivo deverá armazenar a informação localmente, conforme sua capacidade de memória.
- **Reconexão:** Dado que existem eventos armazenados localmente, quando a conexão for restabelecida, então o dispositivo deverá retransmitir os eventos pendentes ao servidor.
- **Sincronização concluída:** Dado que o servidor recebeu e validou os eventos pendentes, quando concluir o processamento, então os registros deverão estar disponíveis no histórico.
- **Mensagem retransmitida:** Dado que um evento já foi processado pelo servidor, quando a mesma mensagem for retransmitida, então o sistema deverá evitar a duplicação do registro.

### HU06 — Controlar o período de armazenamento dos medicamentos

**Descrição:** Como cuidador, quero acompanhar o período em que os medicamentos permanecem armazenados nos compartimentos, para receber avisos quando atingirem o limite de armazenamento definido pelo projeto.

**Requisitos relacionados:** RNF14 e regra de armazenamento descrita na documentação do projeto.

**Critérios de aceitação:**
- **Registro de abastecimento:** Dado que um compartimento foi abastecido, quando o sistema registrar o abastecimento, então deverá armazenar a data correspondente.
- **Limite atingido:** Dado que existe um abastecimento registrado, quando o período de armazenamento atingir o limite de referência configurado, então o sistema deverá gerar um alerta.
- **Novo abastecimento:** Dado que um novo abastecimento foi realizado, quando o sistema registrar o novo lote, então deverá atualizar as informações do abastecimento ativo.
- **Consulta:** Dado que o cuidador possui acesso ao dispensador, quando consultar o abastecimento, então deverá visualizar a quantidade e as informações de data disponíveis.

### HU07 — Cadastrar e gerenciar pacientes

**Descrição:** Como cuidador, quero cadastrar e atualizar as informações dos pacientes acompanhados, para organizar os medicamentos e tratamentos de cada pessoa.

**Requisitos relacionados:** RNF10 e RNF17.

**Critérios de aceitação:**
- **Cadastro válido:** Dado que estou autenticado, quando informar o nome do paciente e os demais dados disponíveis, então o sistema deverá registrar o paciente associado à minha estrutura de acesso.
- **Atualização:** Dado que existe um paciente cadastrado, quando alterar suas informações, então o sistema deverá salvar os novos dados.
- **Acesso indevido:** Dado que não possuo autorização para acessar determinado paciente, quando tentar consultar ou alterar seus dados, então o sistema deverá bloquear a operação.

### HU08 — Cadastrar e gerenciar receitas e tratamentos

**Descrição:** Como cuidador, quero cadastrar, editar e excluir receitas médicas e cronogramas de tratamento (vinculando medicamento, dosagem e horários), para automatizar a liberação das doses do paciente.

**Requisitos relacionados:** RF01, RN01, RN02 e RN03.

**Critérios de aceitação:**
- **Cadastro válido:** Dado que possuo um paciente e um medicamento associados ao dispensador, quando informar a dosagem e os horários, então o sistema deverá registrar o tratamento.
- **Preservação do histórico:** Dado que um tratamento possui dispensações anteriores, quando editar seus horários ou dosagem, então o sistema deverá manter os registros passados inalterados.
- **Estoque insuficiente:** Dado que a dose ultrapassa o estoque disponível no compartimento, quando tentar programar o tratamento, então o sistema deverá impedir a operação.

### HU09 — Executar dispensação programada e monitorar retirada

**Descrição:** Como paciente, quero que o dispensador emita alertas sonoros e luminosos no horário da dose, destrave o compartimento correto e detecte minha retirada, para tomar meus medicamentos com segurança.

**Requisitos relacionados:** RF02, RF03, RF04, RF06, RF07, RN01 e RN02.

**Critérios de aceitação:**
- **Dispensação no horário:** Dado que chegou o horário agendado e há estoque disponível, quando o sistema validar a dose, então o dispensador deverá acionar o buzzer e o LED e destravar o compartimento correto.
- **Retirada confirmada:** Dado que o medicamento foi liberado, quando o paciente retirar a dose do recipiente monitorado pelo sensor de peso, então o sistema deverá registrar a retirada, iniciar a próxima contagem e notificar o cuidador.
- **Atraso crítico:** Dado que a dose foi liberada após o alarme inicial, quando passarem 30 minutos sem retirada detectada pelo sensor de peso, então o sistema deverá enviar um alerta crítico ao cuidador.
- **Contagem suspensa por ausência de retirada:** Quando o prazo de 30 minutos terminar sem confirmação da retirada, o tratamento deverá ter sua contagem bloqueada, sem iniciar ou avançar o intervalo da próxima dose até que a pendência seja resolvida conforme a regra definida pelo projeto.

> **Nota de precisão:** o sensor de peso confirma a retirada do medicamento do recipiente monitorado. Ele não comprova, por si só, que o paciente ingeriu o medicamento.
