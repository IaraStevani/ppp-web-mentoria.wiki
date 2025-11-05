## Plano e Estratégia de Testes Adaptada para o sistema de Risco de Saúde

### 1. Épico e Estimativa Geral de Esforço em Testes
- Calcular o risco de um paciente desenvolver uma condição de saúde (ex: diabetes, risco cardiovascular), com base em dados de entrada (idade, IMC, pressão)  - Estimativa mediano

### 2. User Stories e Estimativa de Esforço em Testes
* US01 - Registrar usuário - 6 horas
* US02 - Login - 6 horas
* US03 - Registrar Paciente - 4 horas
* US04 - Buscar pacientes - 3 horas
* US05 - Buscar paciente por ID - 2 horas
* US06 - Atualizar dados do paciente - 3 horas
* US07 - Calcular Risco e Registrar Histórico - 18 horas
* US08 - Buscar Historio do Paciente - 6 horas

### 3 - Condições de teste e Camada (Interface gráfica)
US01 - Registrar usuário
* CT1 - Registrar usuário com dados válidos deve criar novo usuário com sucesso 
* CT2 - Registrar usuário com campos obrigatórios ausentes deve retornar erro de validação 

US02 - Login
* CT1 - Login com credenciais corretas deve permitir o acesso  
* CT2 - Login com senha incorreta deve negar acesso e retornar mensagem de erro 
* CT3 - Login com usuário inexistente deve retornar erro de usuário não encontrado 

US03 - Registrar Paciente
* CT1 - Registrar paciente com todos os dados obrigatórios deve criar paciente com sucesso 
* CT2 - Registrar paciente com dados inválidos deve retornar erro de validação 
* CT3 - Registrar paciente sem autenticação deve negar acesso 

US04 - Buscar paciente ID
* CT1 - Buscar paciente existente deve retornar dados corretos 
* CT2 - Buscar paciente inexistente deve retornar mensagem de não encontrado 

US05 - Buscar pacientes 
* CT1 - Buscar pacientes existentes deve retornar lista com os dados corretos 

US06 - Atualizar dados do paciente
* CT1 - Atualizar paciente com todos os dados obrigatórios deve atualizar o paciente com sucesso 
* CT2 - Atualizar paciente com dados inválidos deve retornar erro de validação 
* CT3 - Atualizar paciente sem autenticação deve negar acesso 

US07 - Calcular Risco e Registrar Histórico
* CT1 - Calcular risco para paciente com dados completos deve retornar resultado esperado (Risco Alto, médio e baixo) 
* CT2 - Calcular risco para paciente com dados incompletos deve retornar erro de validação 

US08 - Buscar Historio do Paciente 
* CT1 - Buscar histórico existente deve retornar dados corretos 
* CT2 - Buscar histórico inexistente deve retornar mensagem de não encontrado

### 4. Missões de Teste Exploratório  
* Missão 1: Usar Heurísticas de Teste como Ataques de Tipos de Dados (Nome longo, Caracteres especiais no nome, Nome inexistente) e Testes de Strings (Strings longas, Caracteres acentuados, Em branco)
* Missão 2: Acessar o sistema como médico e tentar cadastrar um paciente com dados inválidos (ex: nome vazio, idade negativa, IMC fora do padrão). 
* Missão 3: Tentar realizar ações simultâneas em abas diferentes (ex: editar um paciente em uma aba e consultar o histórico em outra) para observar possíveis conflitos ou inconsistências.

### 5. Testes não - funcionais
* Testes de usabilidade: Verificar se a navegação é intuitiva para médicos e pacientes. Avaliar clareza das mensagens de erro e feedbacks visuais.
* Testes de compatibilidade: Testar o funcionamento em diferentes navegadores (Chrome, Firefox, Edge, Safari). Testar em diferentes dispositivos (desktop, tablet, smartphone).
* Testes de acessibilidade: Usar leitores de tela para verificar se o site é acessível. Checar contraste de cores e navegação por teclado.


### 6. Automação de teste
- Testes da aplicação WEB automatizados com cypress

### 7. Mapeamento dos dados de teste
- Swagger: resources\swagger.json

### 8. Defeitos conhecidos
ID 1 - Relatório de Bug: Falhas de Responsividade na Tela "Dashboard Médico" (Mobile)
ID 2 - Relatório de Bug: Falha de Acessibilidade - Contraste Insuficiente no Botão "Entrar"
ID 3 - Relatório de Bug: Falha de Layout por Injeção de Longa String com dados de Paciente