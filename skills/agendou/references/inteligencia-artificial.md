# Inteligência Artificial

## Visão geral da configuração de IA

### Configuração da Inteligência Artificial
A IA é o "cérebro" do seu agente. Aqui você define como o bot conversa — a personalidade, o estilo e as regras de atendimento.

### Onde configurar
Meu Agente (Identidade, Comportamento, Qualificação e Transferência)

### Categorias de configuração

| Categoria | O que controla |
|---|---|
| Identidade | Nome do bot e profissão |
| Personalidade | Tom de voz e estilo de abordagem |
| Comportamento | Quando revelar preços, informar serviços, tratar objeções |
| Timing | Tempo de espera para concatenar mensagens |
| Retomadas de contato | Reengajamento automático de clientes inativos |
| Horários | Restrições de horário de envio |
| Notificações | Lembretes automáticos antes do agendamento |
| Desqualificação | Quando e como desconsiderar um contato |
Dica: Alterações na IA são aplicadas em tempo real. Não precisa pausar o agente. A próxima mensagem do bot já usará a nova configuração.

### Na tela

1. No menu lateral, clique em "Meu Agente".

2. Configure a identidade do bot: nome do atendente e profissão. Escolha o tom de voz e o estilo de abordagem (direto ou argumentativo).

3. Configure o comportamento: quando revelar preços, como tratar objeções, e as retomadas de contato automáticas para clientes inativos.

4. Salve as alterações. Elas são aplicadas em tempo real — a próxima mensagem do bot já usará a nova configuração.

## Nome e profissão do bot

### Nome e profissão

### Campos

| Campo | Exemplo | Limite |
|---|---|---|
| Nome do atendente | "Ana", "Carlos", "Lú" | Até 100 caracteres |
| Profissão | "Recepcionista", "Assistente", "Consultora" | Até 100 caracteres |

### Como o bot usa
O bot se apresenta usando esses dados. Exemplo: "Olá! Sou a Ana, assistente virtual da Clínica Vida Saudável. Como posso ajudar?"
Dica: Escolha um nome curto e fácil. Nomes como "Assistente Virtual do Consultório Odontológico São Lucas" são longos demais — prefira "Lú" ou "Ana".

## Tom de voz do bot

### Tom de voz
O tom de voz define como o bot fala — a escolha de palavras, o nível de formalidade e a "energia" das mensagens.

### Opções disponíveis
O tom de voz é selecionado em um dropdown com opções pré-configuradas. Exemplos:

- Profissional, Confiante — equilibrado, adequado para consultórios e escritórios
- Amigável, Casual — descontraído, com emojis, adequado para salões e estúdios
- Formal — linguagem polida, sem gírias, para advocacia e medicina
- Entusiasmado — enérgico e positivo, para fitness e coaching
ℹ️ Informação: A lista de tons de voz disponíveis é dinâmica e pode variar. As opções são configuradas no sistema e aparecem no dropdown da aba de IA.

### Impacto na conversa
O tom afeta TODAS as mensagens do bot: saudação, identificação de serviço, oferta de horários, retomadas de contato e tratamento de objeções. Muda significativamente a experiência do cliente.

## Estilo: direto ao ponto vs argumentativo

### Estilo de abordagem
O estilo define a estratégia de conversa do bot.

### Os 2 estilos

| Estilo | Comportamento | Ideal para |
|---|---|---|
| Direto ao ponto | Identifica o serviço e oferece horários rapidamente. Menos mensagens, mais objetivo. | Clientes que já sabem o que querem. Ex: "Quero cortar cabelo" → bot já oferece horários. |
| Argumentativo | Explora necessidades, argumenta benefícios, trata objeções ANTES de ofertar horários. | Serviços de alto valor ou onde o cliente precisa ser convencido. Ex: consultoria, estética. |

### Exemplo comparativo
Cliente diz: "Estou pensando em fazer um tratamento facial"
Direto ao ponto: "Ótimo! Temos o Tratamento Facial Rejuvenescedor. Duração de 1h, valor R$150. Temos horários amanhã às 14h e 16h. Qual prefere?"
Argumentativo: "Que boa escolha! Nosso Tratamento Facial é o mais procurado — combina limpeza profunda com hidratação intensa. 95% das clientes notam resultado já na primeira sessão. Qual é sua principal preocupação com a pele? Assim posso indicar o tratamento ideal."

## Quando revelar preços

### Revelação de preços
Você controla quando o bot informa os preços dos serviços.

### 4 opções disponíveis

| Opção | Quando o bot informa o preço |
|---|---|
| Ao identificar o serviço | Logo que identifica qual serviço o cliente quer |
| Somente se o cliente pedir | Apenas quando o cliente pergunta "Quanto custa?" |
| Após o agendamento | Só depois que o horário já foi confirmado |
| Nunca informar | Diz que valores são tratados presencialmente |
ℹ️ Informação: Para que o bot possa informar preços, os serviços precisam ter o campo de preço preenchido. Sem preço cadastrado, o bot dirá que não tem essa informação.

## Tempo de espera para concatenação de mensagens

### Concatenação de mensagens
Muitos clientes enviam uma frase em várias mensagens curtas:
"oi" → "quero" → "agendar" → "um corte"
O tempo de concatenação faz o bot esperar antes de processar, agrupando tudo em uma entrada só.

### Configuração

| Parâmetro | Valor |
|---|---|
| Mínimo | 5 segundos |
| Máximo | 120 segundos |
| Padrão | 3 segundos |

### Guia rápido

- 5-10s: Resposta rápida, pode cortar mensagens fragmentadas
- 15-20s (recomendado): Bom equilíbrio entre velocidade e agrupamento
- 30-60s: Para clientes que digitam muito devagar ou enviam áudios seguidos de texto
- 60-120s: Muito lento — o cliente pode achar que o bot quebrou
Atenção: Tempo acima de 30s pode frustrar o cliente, que fica sem resposta por um período perceptível.

## Notificações e lembretes automáticos

### Lembretes automáticos
O bot pode enviar lembretes automáticos para o cliente antes do agendamento, reduzindo faltas.

### Lembretes disponíveis

| Quando | Ativação | Ideal para |
|---|---|---|
| 30 dias antes | Checkbox | Agendamentos de longo prazo (consultas trimestrais) |
| 7 dias antes | Checkbox | Confirmação com antecedência (procedimentos) |
| 48 horas antes | Checkbox | Lembrete geral (recomendado para todos) |
| 2h30 antes | Checkbox | Lembrete final de última hora |
Cada lembrete é um checkbox independente — ative apenas os que fazem sentido para seu negócio.
Dica: Para a maioria dos negócios, ativar 48 horas e 2h30 antes é suficiente. Esses dois lembretes cobrem a maioria dos cenários de esquecimento.

## Configuração de desqualificação de contatos

### Desqualificação de contatos
A desqualificação permite configurar quando o bot deve parar de tentar contato com um cliente.

### Configurações

| Opção | O que faz |
|---|---|
| Desqualificação permanente | Uma vez desqualificado, o contato nunca mais recebe mensagens automáticas |
| Desqualificação temporária | O contato pode ser requalificado após X dias |
| Mensagem de desqualificação | Texto que o bot envia quando desqualifica (ex: "Entendemos, não entraremos mais em contato") |
| Mensagem por IA | Deixa a IA gerar a mensagem de despedida contextualizada |
ℹ️ Informação: O bot percebe sozinho quando a pessoa pede para não receber mais mensagens ("não quero mais receber", "pare de enviar"). Nesses casos, desqualifica o contato e para de enviar.
