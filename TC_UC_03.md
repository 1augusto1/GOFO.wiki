## Teste de Caso de Uso: Gestão de Playground (UC_03)

### Condições de Entrada
- O usuário deve estar logado no sistema como proprietário do playground.
- Deve ter um playground aprovado e cadastrado no sistema.

### Cenários

#### Cenário 1: Atualização bem-sucedida de informações do playground
- **Pré-condição:** Playground cadastrado e usuário com privilégios de proprietário.
- **Passos:**
1. Acessar o painel de controle do proprietário.
2. Atualizar informações do playground (ex.: horários disponíveis, preço).
3. Submeter as alterações.
- **Resultados Esperados:** 
  - As informações são atualizadas no sistema.
  - O sistema confirma a atualização.

#### Cenário 2: Falha na atualização por informações inválidas
- **Pré-condição:** Playground cadastrado e usuário com privilégios de proprietário.
- **Passos:**
1. Acessar o painel de controle do proprietário.
2. Inserir informações inválidas (ex.: preço negativo).
3. Tentar submeter as alterações.
- **Resultados Esperados:** 
  - O sistema rejeita as alterações.
  - O sistema informa sobre os erros nas informações fornecidas.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                        | Valor de Entrada                                   | Resultado Esperado                                |
|-------------|----------|------------------------------------------|----------------------------------------------------|---------------------------------------------------|
| CT_07       | 1        | Atualização com informações válidas      | Horários: "14:00-16:00", Preço: "R$ 200"           | Atualização bem-sucedida, confirmação do sistema. |
| CT_08       | 2        | Atualização com informações inválidas    | Horários: "25:00-26:00", Preço: "-R$ 100"          | Falha na atualização, erro nas informações.       |

