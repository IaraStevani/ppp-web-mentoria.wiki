## Heurísticas de Teste
Baseado no material da Test Obsessed, Test Heuristics Cheat Sheet Heuristics & Frameworks, com ideias de Elisabeth Hendrickson, James Lyndsay, and Dale Emery. 

### Ataques de Tipos de Dados
Nome longo: Testar nomes com mais de 255 caracteres.
Nome inexistente: Tentar acessar ou referenciar um nome que não existe no sistema.
Indisponível: Tentar acessar um nome indisponível.

### Testes de Strings
Strings longas: Testar entradas de 255, 256, ou 1000+ caracteres.
Em branco: Inserir valores em branco.

### Testes de UI
Botão Voltar: Testar se o botão "voltar" exibe mensagens de "expirado" ou duplica transações.
Atualizar página: Atualizar página

### Sabedoria em Testes
Testes como experimentos: Testes servem para revelar informações e responder perguntas sobre o sistema.
Falhas agrupadas: Grandes falhas frequentemente aparecem juntas.
Adote abordagem contrária: Adote abordagem contrária

### Heurísticas Gerais
CRUD: Garantir que operações de criar, ler, atualizar e deletar mantêm a integridade dos dados.
Siga os Dados: Mapear relações de dependência como "Cliente possui Faturas".
Interrupções: Simular interrupções como reinício, timeout, logout.

