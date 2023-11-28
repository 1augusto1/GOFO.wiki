## Teste de Caso de Uso: Realizar Pagamento (UC_05)

### Condições de Entrada
- O usuário deve estar logado no sistema como jogador.
- O usuário deve ter selecionado um horário de playground para reserva.
- O usuário deve ter saldo suficiente na eWallet para a reserva, a menos que o teste seja para saldo insuficiente.

### Cenários

#### Cenário 1: Pagamento bem-sucedido
- **Pré-condição:** O jogador tem saldo suficiente e o horário está disponível.
- **Passos:**
1. Confirmar os detalhes da reserva.
2. Selecionar a opção de pagamento via eWallet.
3. Autorizar a transferência do montante correspondente.
- **Resultados Esperados:** 
  - O pagamento é realizado com sucesso.
  - O saldo é debitado da eWallet do jogador.

#### Cenário 2: Falha no pagamento por saldo insuficiente
- **Pré-condição:** O jogador tem saldo insuficiente na eWallet.
- **Passos:**
1. Confirmar os detalhes da reserva.
2. Tentar realizar o pagamento via eWallet.
- **Resultados Esperados:** 
  - O pagamento não é concluído.
  - O sistema informa sobre o saldo insuficiente.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                             | Valor de Entrada                      | Resultado Esperado                                    |
|-------------|----------|-----------------------------------------------|---------------------------------------|-------------------------------------------------------|
| CT_12       | 1        | Pagamento com saldo suficiente                | Saldo eWallet: "R$ 150", Valor da Reserva: "R$ 100" | Pagamento bem-sucedido, saldo eWallet debitado.       |
| CT_13       | 2        | Pagamento com saldo insuficiente              | Saldo eWallet: "R$ 50", Valor da Reserva: "R$ 100"  | Falha no pagamento, notificação de saldo insuficiente.|

