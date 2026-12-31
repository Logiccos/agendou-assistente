# Retomadas de contato e Reengajamento

## Como funcionam as retomadas de contato

### Retomadas de contato automáticas
Retomada de contato é quando o bot envia uma mensagem para retomar a conversa porque o cliente parou de responder no meio da conversa.

### Exemplo prático

- Cliente pergunta sobre um serviço
- Bot responde com informações e oferece horários
- Cliente não responde por 2 horas
- Bot envia: "Oi! Vi que não conseguimos concluir. Ainda tem interesse em agendar?"
- Se o cliente responde → conversa continua normalmente
- Se não responde → bot pode enviar mais retomadas de contato (até o limite)
- Se esgotou todas as retomadas de contato → o contato é marcado como "Perdido" na tela Negócios

### Configurações

| Parâmetro | Opções | Padrão |
|---|---|---|
| Modo | Inteligente ou Manual | Inteligente |
| Quantidade | 1 a 10 retomadas de contato | 5 |
| Intervalos | Minutos, horas ou dias entre cada um | Configurável individualmente |

## Retomada de contato inteligente vs manual

### Modos de retomada de contato

### Inteligente (recomendado)

- A IA gera a mensagem de retomada automaticamente, baseada no contexto da conversa
- Cada retomada de contato é diferente e personalizada para aquele cliente
- Se o cliente parou no preço, a retomada de contato reforça valor; se parou nos horários, oferece alternativas
- Você só define: quantidade e intervalos

### Manual

- Você escreve o texto exato de cada retomada de contato
- Todos os clientes recebem a mesma mensagem
- Você define: quantidade, intervalos e texto de cada mensagem

### Estrutura da retomada de contato manual
Para cada retomada de contato, você configura:

- Número: 1ª, 2ª, 3ª retomada de contato...
- Intervalo: valor + unidade (minutos, horas ou dias)
- Mensagem: texto que será enviado
Dica: Use o modo Inteligente para a maioria dos casos. Ele é mais eficiente porque personaliza a mensagem de acordo com o contexto. Use o Manual apenas se precisa de controle total sobre cada palavra (compliance, regulação).

## Restrições de horário de envio e retomada de contato

### Restrições de horário
Você pode configurar janelas de horário em que o bot não envia mensagens, respeitando o descanso dos clientes.

### Configurações disponíveis

| Opção | O que faz |
|---|---|
| Restringir horário de envio | Define hora de início e fim para o bot enviar mensagens |
| Horário de início | Hora a partir da qual o bot pode enviar (ex: 08:00) |
| Horário de fim | Hora até a qual o bot pode enviar (ex: 20:00) |
| Não enviar sábado | Bot não envia mensagens aos sábados |
| Não enviar domingo | Bot não envia mensagens aos domingos |
| Não enviar feriado | Bot não envia em feriados cadastrados |
| Não restringir 1ª retomada | A primeira retomada de contato ignora a restrição (envia a qualquer hora) |
Atenção: Quando fora do horário, mensagens de clientes ainda chegam, mas o bot não responde. As respostas ficam na fila e são enviadas quando o horário permitido começar.

## Tempo para marcar como perdido

### Negócio perdido
Esse tempo define quanto esperar após a última retomada de contato antes de considerar que o cliente não tem mais interesse.

### O que acontece

- todas as retomadas de contato são enviadas
- Cliente não respondeu nenhum
- Timer começa a contar
- Quando expira, o negócio é movido para "Perdido" na tela Negócios
- O bot para de enviar mensagens
- Se o cliente voltar a enviar mensagem depois, um novo atendimento é aberto — e é ele que conta no limite do plano

### Limite de retomadas
O sistema suporta até 10 retomadas de contato por atendimento.
Dica: Se muitos contatos estão indo para "Perdido", revise: (1) os horários que o bot envia retomadas de contato, (2) se os intervalos não estão muito longos, (3) se o tom das mensagens é adequado.
