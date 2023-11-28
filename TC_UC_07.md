## Teste de Caso de Uso: Enviar Convites (UC_07)

### Condições de Entrada
- O usuário deve estar logado no sistema como jogador.
- O usuário deve ter uma reserva de playground confirmada.

### Cenários

#### Cenário 1: Envio bem-sucedido de convites
- **Pré-condição:** Jogador possui uma equipe pré-configurada e uma reserva confirmada.
- **Passos:**
1. Acessar a reserva confirmada.
2. Selecionar a opção de enviar convites.
3. Escolher os membros da equipe para enviar convites.
4. Confirmar o envio dos convites.
- **Resultados Esperados:** 
  - Convites enviados com sucesso.
  - O jogador recebe uma confirmação do envio.

#### Cenário 2: Falha no envio de convites por e-mails inválidos
- **Pré-condição:** Jogador possui uma reserva confirmada, mas alguns membros da equipe têm e-mails inválidos.
- **Passos:**
1. Acessar a reserva confirmada.
2. Tentar enviar convites para membros com e-mails inválidos.
- **Resultados Esperados:** 
  - O sistema identifica e-mails inválidos.
  - O sistema informa ao jogador quais e-mails são inválidos.

### Casos de Teste

| ID do Teste | Cenário  | Condição de Teste                             | Valor de Entrada                                          | Resultado Esperado                                       |
|-------------|----------|-----------------------------------------------|-----------------------------------------------------------|----------------------------------------------------------|
| CT_16       | 1        | Envio de convites para equipe válida          | Equipe: ["membro1@example.com", "membro2@example.com"]    | Convites enviados com sucesso, confirmação recebida.      |
| CT_17       | 2        | Envio de convites para e-mails inválidos      | Equipe: ["membro1@", "membro2@example.com"]               | Falha no envio para e-mails inválidos, jogador notificado.|

