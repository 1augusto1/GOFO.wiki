## Teste de Caso de Uso: Reserva de Horários de Playground por Jogadores (UC_10)

### Condições de Entrada
- O usuário deve estar logado no sistema como jogador.
- O jogador deve ter realizado uma busca bem-sucedida por playgrounds (UC_09).

### Cenários

#### Cenário 1: Reserva bem-sucedida de horário de playground
- **Pré-condição:** O jogador realizou uma busca por playgrounds e encontrou uma opção disponível.
- **Passos:**
1. Selecionar um playground disponível.
2. Escolher um horário disponível.
3. Confirmar a reserva.
- **Resultados Esperados:** 
  - A reserva é confirmada com sucesso.
  - O horário é bloqueado para outros jogadores.

#### Cenário 2: Falha na reserva por horário indisponível
- **Pré-condição:** O jogador selecionou um playground, mas todos os horários estão indisponíveis.
- **Passos:**
1. Tentar fazer a reserva mesmo com horários indisponíveis.
- **Resultados Esperados:** 
  - O sistema impede a reserva e informa que não há horários disponíveis.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                            | Valor de Entrada                  | Resultado Esperado                                |
|-------------|----------|----------------------------------------------|-----------------------------------|---------------------------------------------------|
| CT_22       | 1        | Reserva bem-sucedida de horário disponível  | Playground: "Playground A", Horário: "2023-12-15, 14:00-16:00" | Reserva confirmada com sucesso, horário bloqueado. |
| CT_23       | 2        | Tentativa de reserva em horário indisponível | Playground: "Playground B"      | Falha na reserva, notificação de horários esgotados.|

