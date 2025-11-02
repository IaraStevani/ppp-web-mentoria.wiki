## Critérios de Aceite para o sistema de Risco de Saúde

```
### Tela de Login:
✅ Deve exigir o preenchimento dos campos Nome, Senha e tipo de usuário. Se um campo obrigatório estiver vazio, uma mensagem de erro deve ser exibida.
✅ Deve ser autenticado e redirecionado para a área restrita (dashboard/home), com base no seu tipo (Médico ou Paciente) ao informar credenciais válidas. 
✅ Deve ser exibida na tela uma mensagem de erro clara ao informar credenciais inválidas.


### Tela de Cadastro de Paciente:
✅ Deve exibir mensagem de erro exigindo o preenchimento dos campos de Nome, Idade, IMC e Pressão caso não informados. 
✅ Deve ser registrado o paciente com sucesso, caso informado os campos obrigatórios.

### Tela de Lista de Pacientes
✅ Deve carregar e exibir uma lista com os dados dos pacientes retornados pela busca.
✅ Deve ser exibida uma mensagem de erro caso não encontrado paciente.


### Tela de Cálculo de Risco e Histórico
✅ Deve haver um botão "Calcular Risco" na tela Calcular Risco de Paciente. Ao clicar, o sistema deve exibir uma mensagem de sucesso e gear o Histórico de Risco.
```