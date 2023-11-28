## Teste de Caso de Uso: Cancelamento de Reserva (UC_06)

### Condições de Entrada
- O usuário deve estar logado no sistema como jogador.
- O usuário deve ter uma reserva ativa que ainda esteja dentro do período de cancelamento.

### Cenários

#### Cenário 1: Cancelamento bem-sucedido
- **Pré-condição:** A reserva está dentro do período de cancelamento permitido.
- **Passos:**
1. Acessar as reservas atuais.
2. Selecionar a reserva a ser cancelada.
3. Confirmar a ação de cancelamento.
- **Resultados Esperados:** 
  - A reserva é cancelada com sucesso.
  - O horário volta a ficar disponível.
  - O saldo é reembolsado conforme a política do sistema.

#### Cenário 2: Falha no cancelamento por estar fora do período
- **Pré-condição:** A reserva está fora do período de cancelamento permitido.
- **Passos:**
1. Tentar acessar as reservas atuais.
2. Tentar selecionar a reserva a ser cancelada.
3. Tentar confirmar a ação de cancelamento.
- **Resultados Esperados:** 
  - O sistema não permite o cancelamento.
  - O sistema informa que o período de cancelamento foi excedido.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                             | Valor de Entrada                        | Resultado Esperado                                      |
|-------------|----------|-----------------------------------------------|-----------------------------------------|---------------------------------------------------------|
| CT_14       | 1        | Cancelamento dentro do prazo                  | Reserva: "Reserva A", Período de Cancelamento: "Até 24h antes" | Cancelamento bem-sucedido, horário disponível, saldo reembolsado. |
| CT_15       | 2        | Tentativa de cancelamento fora do prazo       | Reserva: "Reserva B", Período de Cancelamento: "Até 48h antes" | Falha no cancelamento, notificação de prazo excedido.  |

