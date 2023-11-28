## Teste de Caso de Uso: Gerir eWallet (UC_08)

### Condições de Entrada
- O usuário deve estar logado no sistema.
- O usuário deve ter uma eWallet ativa associada ao seu perfil.

### Cenários

#### Cenário 1: Adição bem-sucedida de fundos
- **Pré-condição:** Acesso à eWallet com funcionalidade de adição de fundos operante.
- **Passos:**
1. Acessar a seção eWallet no sistema.
2. Selecionar a opção para adicionar fundos.
3. Inserir a quantidade de dinheiro a ser adicionada.
4. Confirmar a transação.
- **Resultados Esperados:** 
  - O valor é adicionado à eWallet.
  - O sistema atualiza o saldo e notifica o usuário do sucesso da transação.

#### Cenário 2: Falha na transferência de fundos por dados de cartão inválidos
- **Pré-condição:** Acesso à eWallet e tentativa de uso de dados de cartão inválidos.
- **Passos:**
1. Acessar a seção eWallet no sistema.
2. Tentar transferir fundos usando um cartão com dados inválidos.
- **Resultados Esperados:** 
  - A transferência não é realizada.
  - O sistema informa o erro nos dados do cartão.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                             | Valor de Entrada                         | Resultado Esperado                                 |
|-------------|----------|-----------------------------------------------|------------------------------------------|----------------------------------------------------|
| CT_18       | 1        | Adição de fundos bem-sucedida                 | Valor a adicionar: "R$ 200", Método: "Cartão de crédito válido" | Saldo eWallet atualizado, confirmação de sucesso.  |
| CT_19       | 2        | Tentativa de transferência com cartão inválido | Valor a transferir: "R$ 100", Método: "Cartão de crédito inválido" | Falha na transferência, notificação de erro.      |

