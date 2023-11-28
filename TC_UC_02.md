## Teste de Caso de Uso: Reserva de Horário no Playground (UC_02)

### Condições de Entrada
- O usuário deve estar logado no sistema.
- Deve haver playgrounds cadastrados no sistema com horários disponíveis.
- O usuário deve ter saldo suficiente na eWallet para a reserva.

### Cenários

#### Cenário 1: Reserva bem-sucedida
- **Pré-condição:** Playground disponível e saldo suficiente.
- **Passos:**
1. Selecionar um playground disponível.
2. Escolher um horário livre.
3. Proceder com o pagamento.
- **Resultados Esperados:** 
  - A reserva é feita com sucesso.
  - O saldo é debitado da eWallet do usuário.

#### Cenário 2: Falha na reserva por falta de saldo
- **Pré-condição:** Playground disponível e saldo insuficiente.
- **Passos:**
1. Selecionar um playground disponível.
2. Escolher um horário livre.
3. Tentar proceder com o pagamento.
- **Resultados Esperados:** 
  - A reserva não é feita.
  - O sistema informa sobre a falta de saldo e sugere adicionar fundos.

#### Cenário 3: Falha na reserva por horário já reservado
- **Pré-condição:** O horário escolhido já está reservado.
- **Passos:**
1. Tentar selecionar um horário que já está reservado.
2. Tentar proceder com o pagamento.
- **Resultados Esperados:** 
  - A reserva não é feita.
  - O sistema informa que o horário já está reservado.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                  | Valor de Entrada                                     | Resultado Esperado                                 |
|-------------|----------|------------------------------------|------------------------------------------------------|----------------------------------------------------|
| CT_04       | 1        | Reserva com saldo suficiente       | Playground: "Campo A", Horário: "18:00", Saldo: "R$ 100" | Reserva bem-sucedida, saldo debitado.              |
| CT_05       | 2        | Reserva com saldo insuficiente     | Playground: "Campo B", Horário: "20:00", Saldo: "R$ 10"  | Falha na reserva, notificação de saldo insuficiente. |
| CT_06       | 3        | Reserva em horário já reservado    | Playground: "Campo C", Horário: "18:00", Saldo: "R$ 50"  | Falha na reserva, horário já reservado.            |

