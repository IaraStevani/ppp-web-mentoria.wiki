### **Condições de teste - Registrar usuário:**

* CT1 - Registrar usuário com dados válidos deve criar novo usuário com sucesso - Alta
* CT2 - Registrar usuário com campos obrigatórios ausentes deve retornar erro de validação - Média


### **Condições de teste - Realizar login:**

* CT1 - Login com credenciais corretas deve permitir o acesso  - Alta
* CT2 - Login com senha incorreta deve negar acesso e retornar mensagem de erro - Alta
* CT3 - Login com usuário inexistente deve retornar erro de usuário não encontrado - Média

### **Condições de teste - Registrar paciente:**

* CT1 - Registrar paciente com todos os dados obrigatórios deve criar paciente com sucesso - Alta
* CT2 - Registrar paciente com dados inválidos deve retornar erro de validação - Média
* CT3 - Registrar paciente sem autenticação deve negar acesso - Alta

### **Condições de teste - Buscar paciente:**

* CT1 - Buscar paciente existente deve retornar dados corretos - Alta
* CT2 - Buscar paciente inexistente deve retornar mensagem de não encontrado - Média

### **Condições de teste - Calcular risco:**

* CT1 - Calcular risco para paciente com dados completos deve retornar resultado esperado (Risco Alto, médio e baixo) - Alta
* CT2 - Calcular risco para paciente com dados incompletos deve retornar erro de validação - Média

