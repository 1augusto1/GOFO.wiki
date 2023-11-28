## Teste de Caso de Uso: Solicitação de Registro de Playground por Proprietários (UC_11)

### Condições de Entrada
- O usuário deve estar logado no sistema como um proprietário de playground.

### Cenários

#### Cenário 1: Solicitação de registro bem-sucedida
- **Pré-condição:** O proprietário deseja registrar um playground e fornece informações corretas.
- **Passos:**
1. Acessar a seção de registro de playground.
2. Preencher todos os campos obrigatórios com informações válidas.
3. Enviar a solicitação de registro.
- **Resultados Esperados:** 
  - O sistema registra a solicitação de registro.
  - O proprietário recebe uma notificação de confirmação.

#### Cenário 2: Falha na solicitação de registro por informações incompletas
- **Pré-condição:** O proprietário tenta enviar uma solicitação de registro com informações incompletas ou inválidas.
- **Passos:**
1. Acessar a seção de registro de playground.
2. Preencher alguns campos obrigatórios com informações faltantes ou inválidas.
3. Tentar enviar a solicitação de registro.
- **Resultados Esperados:** 
  - O sistema impede o envio da solicitação e informa sobre as informações faltantes ou inválidas.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                              | Valor de Entrada                               | Resultado Esperado                                           |
|-------------|----------|------------------------------------------------|------------------------------------------------|--------------------------------------------------------------|
| CT_24       | 1        | Solicitação de registro bem-sucedida            | Nome: "Playground A", Localização: "Centro", Tamanho: "Grande", Horários: "08:00-18:00", Preço/hora: "R$ 50" | Solicitação de registro registrada com sucesso, notificação recebida. |
| CT_25       | 2        | Tentativa de registro com informações incompletas | Nome: "Playground B", Tamanho: "Pequeno"       | Falha na solicitação de registro, notificação de informações faltantes. |

