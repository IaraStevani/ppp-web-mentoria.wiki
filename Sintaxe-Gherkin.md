## Sintaxe Gherkin para o sistema web de Risco de Saúde

Funcionalidade: Tela de Autenticação de Usuários 
Cenário: Login e Acesso Bem-Sucedido
* Dado que o usuário está na tela de Login e possui credenciais válidas
* Quando o usuário preenche os campos e clica em  Entrar"
* Então o sistema deve validar a identidade e redirecionar para o respectivo dashboard
* E o tipo de acesso (Médico ou Paciente) deve determinar a página de destino

Cenário: Falha de autenticação (Credenciais Incorretas)
* Dado que o usuário está na tela de Login 
* Quando o usuário preenche com um nome ou senha que não correspondem e clica em "Entrar"
* Então o sistema deve falhar a autenticação
* E exibir uma mensagem de erro visível na tela

### Funcionalidade: Registro de Paciente (Dashboard do Médico - WEB)
* Cenário: Criação de Registro de Paciente feita pelo Médico
* Dado que o usuário logado possui o papel "medico" e está na tela de Cadastro de Pacientes
* Quando o Médico submete o formulário com todos os dados obrigatórios preenchidos corretamente
* Então o sistema deve criar o registro do paciente e exibi-lo na lista
* E o sistema deve exibir uma mensagem de sucesso na tela

### Funcionalidade: Consulta de Pacientes (Dashboard do Médico - WEB)
Cenário: Acesso Autorizado à Lista Global
* Dado que o usuário logado possui o papel "medico" e está na sua Dashboard
* Quando o Médico acessa a aba "Pacientes"
* Então o sistema deve carregar e exibir a lista completa dos registros de pacientes em uma tabela

Cenário: Consulta por paciente não Existente
* Dado que o usuário logado é autenticado
* Quando o usuário tenta consultar um paciente não existe no sistema
* Então o sistema deve exibir uma mensagem de "Nenhum paciente encontrado."

### Funcionalidade: Calcular Risco (WEB)
Cenário: Cálculo de Risco e Persistência de Histórico
* Dado que o Médico está visualizando os detalhes de um Paciente
* Quando o Médico clica no botão "Avaliar Risco"
* Então o sistema deve calcular o nível de risco e exibir o resultado (Ex: "Risco: ALTO")
* E o novo registro de risco deve aparecer na seção de Histórico do Paciente na mesma tela


Funcionalidade: Consulta de Histórico Pessoal (Dashboard do Paciente - WEB)
Cenário: Paciente Acessa Seu Próprio Histórico
* Dado que o usuário logado possui o papel "paciente" e está na sua Dashboard
* Quando o Paciente acessa Meu Histórico de Risco
* Então o sistema deve retornar e exibir apenas os registros de histórico associados àquela identidade
* E a tela deve ser de somente leitura, sem botões de edição ou cálculo