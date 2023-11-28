## Teste de Caso de Uso: Administração do Sistema (UC_04)

### Condições de Entrada
- O usuário deve estar logado no sistema como administrador.

### Cenários

#### Cenário 1: Aprovação de novo playground
- **Pré-condição:** Playground cadastrado aguardando aprovação.
- **Passos:**
1. Revisar as informações submetidas para o novo playground.
2. Aprovar o playground.
- **Resultados Esperados:** 
  - O playground é ativado no sistema.
  - O proprietário recebe uma notificação de aprovação.

#### Cenário 2: Suspensão de playground por atividade fraudulenta
- **Pré-condição:** Playground com relatos de atividades fraudulentas.
- **Passos:**
1. Investigar os relatos de atividades fraudulentas.
2. Suspender o playground se necessário.
- **Resultados Esperados:** 
  - O playground é suspenso no sistema.
  - O proprietário recebe uma notificação de suspensão.

#### Cenário 3: Reativação de playground suspenso
- **Pré-condição:** Playground suspenso e questões resolvidas.
- **Passos:**
1. Verificar se as questões que levaram à suspensão foram resolvidas.
2. Reativar o playground.
- **Resultados Esperados:** 
  - O playground é reativado no sistema.
  - O proprietário recebe uma notificação de reativação.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                             | Valor de Entrada                      | Resultado Esperado                                       |
|-------------|----------|-----------------------------------------------|---------------------------------------|----------------------------------------------------------|
| CT_09       | 1        | Aprovação de playground cadastrado            | Playground: "Playground X"            | Playground "Playground X" aprovado e ativado.            |
| CT_10       | 2        | Suspensão de playground por fraude            | Playground: "Playground Y", Relato: "Dupla reserva no mesmo horário" | Playground "Playground Y" suspenso.                      |
| CT_11       | 3        | Reativação de playground após suspensão       | Playground: "Playground Z"            | Playground "Playground Z" reativado após correção de questões. |

