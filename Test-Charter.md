## Test Charters para o Sistema Web de Risco de Saúde


### Login do Usuário (Tela de Login)
* Explore o fluxo de login de usuário.
* Com credenciais válidas e inválidas.
* Para descobrir se a navegação pós-login leva ao dashboard correto para o tipo de usuário (médico/paciente) e se a mensagem de erro para credenciais inválidas é clara e não compromete a segurança.

### Criação de Novo Paciente 
* Explore o formulário de cadastro de novo paciente (visível apenas para Médicos).
* Com valores extremos (muito altos/baixos) para idade, IMC e pressão.
* Para descobrir se as restrições visuais e de UX para esses campos (limites de números, tipos de dados) estão implementadas e se os erros da API são apresentados de forma compreensível.

### Visualização da Lista de Pacientes (Dashboard do Médico)
* Explore a página que lista todos os pacientes (como Médico).
* Com uma grande quantidade de dados (simulando ou usando paginação).
* Para descobrir se a tabela/lista é formatada corretamente, se a ordenação e a filtragem funcionam na UI, e se o desempenho de carregamento da página é aceitável.

### Visualização de Paciente Específico (Tela de Detalhes)
* Explore a tela de detalhes de um paciente.
* Com IDs válidos e tentando acessar um ID que não existe (via URL).
* Para descobrir se apenas o Médico pode acessar os detalhes e se a interface de usuário exibe uma página de erro 404 amigável quando um recurso não é encontrado.

### Cálculo e Registro de Risco de Saúde 
* Explore a funcionalidade de cálculo de risco em um paciente (usando a interface do Médico).
* Com diferentes conjuntos de dados que levam aos resultados ALTO, MODERADO e BAIXO.
* Para descobrir se a interface de resultado exibe o risco de forma clara e imediata, e se o histórico é atualizado na tela.

### Visualização do Histórico de Risco 
* Explore a tela que exibe o histórico de risco (como Paciente e como Médico).
* Com um histórico longo e em diferentes tamanhos de tela (responsividade).
* Para descobrir se o Paciente vê apenas o seu próprio histórico e se o Médico vê o histórico do paciente que está visualizando.