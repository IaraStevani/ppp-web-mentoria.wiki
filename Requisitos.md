## Requisitos Funcionais

### RF: Login de Usuário
* Usuário pode se autenticar como médico ou paciente usando nome e senha.
* Retorno esperado: token JWT e tipo de usuário.

### RF: Registro de Paciente
* Permite registrar novo pacientes (Médico)
* Campos obrigatórios: nome, idade, imc e pressão arterial.

### RF: Dashboard Médico
* Médico pode acessar painel para gerenciar pacientes e calcular riscos.

### RF: Dashboard Paciente
* Paciente pode acessar painel para consultar histórico pessoal.

### RF: Gerenciamento de Pacientes (Médico)
* Médico pode registrar novos pacientes (nome, idade, IMC, pressão).
* Médico pode buscar lista de pacientes.
* Médico pode buscar paciente por ID.
* Médico pode atualizar dados do paciente.

### RF: Cálculo de Risco (Médico)
* Médico pode calcular risco de saúde para paciente e registrar histórico.

### RF: Consulta de Histórico (Paciente)
*Paciente pode consultar histórico de riscos calculados.

### RF: Controle de Acesso
* Rotas protegidas por autenticação e autorização (médico/paciente).
* Retorno de erro apropriado para acesso não autorizado.


## Requisitos Não Funcionais

### RNF: Segurança
* Autenticação via JWT (Bearer Token).
* Proteção de rotas sensíveis por tipo de usuário.

### RNF: Validação
* Validação de dados obrigatórios em todas as requisições.
* Retorno de erros claros para dados inválidos ou credenciais incorretas.

### RNF: Usabilidade
* Interface clara para login, dashboards e formulários.
* Mensagens de erro visíveis ao usuário.

### RNF: Testabilidade
* Testes automatizados de login, registro, cálculo de risco, consulta de histórico.

### RNF: Compatibilidade
* O software deve funcionar corretamente em diferentes ambientes, como sistemas operacionais, navegadores, dispositivos móveis e hardwares