## Teste de Caso de Uso: Registro de Usuário (UC_01)

### Condições de Entrada
- Acesso à página de registro do sistema.
- Dados de entrada necessários: nome, ID, senha, e-mail, telefone, localização padrão.

### Cenários

#### Cenário 1: Registro bem-sucedido
- **Pré-condição:** O usuário não está registrado no sistema.
- **Passos:**
  1. Preencher todos os campos obrigatórios com dados válidos.
  2. Submeter o formulário de registro.
- **Resultados Esperados:** 
  - O sistema deve aceitar os dados e registrar o usuário.
  - O sistema deve informar que o registro foi bem-sucedido.

#### Cenário 2: Falha no registro por ID já existente
- **Pré-condição:** O ID já existe no sistema.
- **Passos:**
  1. Preencher o campo ID com um que já está em uso.
  2. Preencher os demais campos obrigatórios com dados válidos.
  3. Submeter o formulário de registro.
- **Resultados Esperados:** 
  - O sistema deve rejeitar o ID.
  - O sistema deve informar que o ID já está em uso e pedir para o usuário escolher outro.

#### Cenário 3: Falha no registro por e-mail inválido
- **Pré-condição:** O e-mail não segue o formato válido (por exemplo, falta o `@`).
- **Passos:**
  1. Preencher o campo e-mail com um formato inválido.
  2. Preencher os demais campos obrigatórios com dados válidos.
  3. Submeter o formulário de registro.
- **Resultados Esperados:** 
  - O sistema deve rejeitar o e-mail.
  - O sistema deve informar que o formato do e-mail é inválido.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                  | Valor de Entrada                        | Resultado Esperado                              |
|-------------|----------|------------------------------------|-----------------------------------------|-------------------------------------------------|
| CT_01       | 1        | Registro com dados válidos         | Nome: "Alice", ID: "User123", Senha: "password", E-mail: "alice@example.com", Telefone: "1234567890", Localização: "XYZ" | Registro bem-sucedido.                          |
| CT_02       | 2        | Registro com ID já existente       | Nome: "Bob", ID: "User123", Senha: "password123", E-mail: "bob@example.com", Telefone: "0987654321", Localização: "ABC"   | Falha no registro, ID já em uso.                |
| CT_03       | 3        | Registro com e-mail inválido       | Nome: "Charlie", ID: "User456", Senha: "password456", E-mail: "charlieatexample.com", Telefone: "1112223334", Localização: "DEF" | Falha no registro, formato de e-mail inválido. |

