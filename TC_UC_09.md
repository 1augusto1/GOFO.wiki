## Teste de Caso de Uso: Busca de Playground por Jogadores (UC_09)

### Condições de Entrada
- O usuário deve estar logado no sistema como jogador.

### Cenários

#### Cenário 1: Busca bem-sucedida por playgrounds
- **Pré-condição:** O jogador está logado e deseja encontrar playgrounds próximos.
- **Passos:**
1. Acessar a seção de busca de playgrounds.
2. Inserir critérios de busca (ex.: localização, data, horários).
3. Iniciar a busca.
- **Resultados Esperados:** 
  - O sistema retorna uma lista de playgrounds que correspondem aos critérios de busca.
  - O jogador pode visualizar as opções disponíveis.

#### Cenário 2: Falha na busca por critérios inválidos
- **Pré-condição:** O jogador está logado e tenta iniciar uma busca com critérios inválidos.
- **Passos:**
1. Acessar a seção de busca de playgrounds.
2. Inserir critérios inválidos (ex.: data no passado, horários inconsistentes).
3. Tentar iniciar a busca.
- **Resultados Esperados:** 
  - O sistema identifica critérios inválidos.
  - O sistema informa ao jogador sobre os erros nos critérios.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                            | Valor de Entrada                      | Resultado Esperado                                   |
|-------------|----------|----------------------------------------------|---------------------------------------|------------------------------------------------------|
| CT_20       | 1        | Busca bem-sucedida por critérios válidos    | Localização: "Centro", Data: "2023-12-15", Horários: "14:00-16:00" | Lista de playgrounds exibida com opções disponíveis. |
| CT_21       | 2        | Busca com critérios inválidos                | Localização: "Casa", Data: "2023-11-01", Horários: "25:00-26:00" | Falha na busca, notificação de critérios inválidos.  |

