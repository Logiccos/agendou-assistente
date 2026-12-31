# Serviços

## Criar e configurar serviços

### Cadastro de serviços
Serviços são o que você oferece. O bot identifica qual serviço o cliente precisa e oferece horários.

### Campos do serviço

| Campo | Descrição | Obrigatório | Limites |
|---|---|---|---|
| Nome | Nome do serviço | Sim | 2-255 caracteres |
| Descrição | Detalhes que a IA usa para explicar ao cliente | Não | Até 1.000 caracteres |
| Duração | Tempo do atendimento em minutos | Sim | 5 a 480 minutos (8 horas) |
| Preço | Valor do serviço | Não | Valor positivo |
| Preço convênio | Preço diferenciado para convênios | Não | Valor positivo |
| Categoria | Agrupamento livre (ex: "Estética", "Capilar") | Não | Até 100 caracteres |
| Modalidade | Presencial, Virtual ou Domiciliar | Não | Padrão: Presencial |
| Proposta de valor | Argumentos de venda para a IA usar | Não | Texto livre |
| Objeções comuns | Objeções e respostas pré-configuradas | Não | Lista de pares objeção/resposta |

### Ferramentas de IA no cadastro
O cadastro de serviços conta com botões de IA para ajudar:

- "Gerar Descrição" — a IA gera uma descrição do serviço automaticamente
- "Ajustar com IA" — melhora a descrição existente
- "Gerar Termos de Busca" — gera sinônimos e variações para o bot identificar melhor

### Na tela

1. No menu lateral, clique em "Meu Negócio". Depois, clique em "Serviços".

2. Clique em "Novo Serviço". Preencha nome, duração, preço e descrição.

3. Use os botões de IA: "Gerar Descrição" cria uma descrição automática, e "Gerar Termos de Busca" ajuda o bot a identificar o serviço.

4. Se necessário, configure a triagem — perguntas que o bot faz antes de agendar (ex: "É primeira vez?").

5. Clique em "Salvar". O serviço aparece na lista e o bot já pode oferecê-lo aos clientes.

## Modalidades: presencial, virtual, domiciliar

### Modalidades de serviço

| Modalidade | O que é | Como o bot trata |
|---|---|---|
| Presencial | Atendimento no endereço do negócio | Menciona o endereço na confirmação |
| Virtual | Atendimento remoto (videochamada) | Menciona que o link será enviado |
| Domiciliar | Atendimento no endereço do cliente | Pode perguntar endereço do cliente |

### Múltiplas modalidades
Um serviço pode ter mais de uma modalidade (ex: consulta presencial E virtual). Nesse caso, o bot pergunta ao cliente qual prefere.
ℹ️ Limitação: Se o serviço permite eventos em grupo (permite_evento), a modalidade domiciliar não é permitida — o sistema muda automaticamente para presencial.

## Objetivo: agendamento simples vs funil de vendas

### Objetivo do serviço

| Objetivo | Como funciona | Ideal para |
|---|---|---|
| Agendamento | Bot identifica serviço → oferece horários → agenda. Fluxo rápido e direto. | Corte de cabelo, consulta de retorno, aula regular |
| Funil | Bot qualifica o interessado, coleta informações, entende necessidades ANTES de agendar. | Consultoria, procedimento estético complexo, venda de alto valor |
Dica: Use "Agendamento" para 90% dos serviços. Use "Funil" apenas quando o serviço exige avaliação prévia ou é de alto valor.

## Variações e combinações de serviços

### Variações de serviço
Variações são versões do mesmo serviço com diferentes durações/preços.

- Exemplo: Massagem 30min (R$80) / 60min (R$140) / 90min (R$190)
- A IA pode decidir a variação automaticamente ou perguntar ao cliente

### Combinações de serviços
Combinações permitem agendar múltiplos serviços em sequência.

- Exemplo: "Corte + Barba" = 45min + 30min = 75 minutos
- O bot busca horários com tempo suficiente para todos os serviços
- Marcado no cadastro com is_combinacao = true

### Regras das combinações

- Serviços combinados devem ter a mesma modalidade
- O profissional deve realizar todos os serviços da combinação
- A duração é a soma das durações individuais

## Eventos e aulas em grupo

### Eventos em grupo
Alguns serviços atendem múltiplas pessoas ao mesmo tempo (aulas, workshops, eventos).

### Configuração

| Campo | O que faz |
|---|---|
| Permite evento | Ativa o modo de grupo para este serviço |
| Capacidade padrão | Número máximo de participantes por sessão |
| Capacidade ilimitada | Remove o limite de participantes |
| Permite lista de espera | Clientes podem entrar na fila quando lotado |

### Como funciona

- O bot oferece o mesmo horário para múltiplos clientes até atingir a capacidade
- Quando lotado, o status muda para "Lotado" (vermelho) no calendário
- Se lista de espera estiver ativa, clientes podem se inscrever para caso alguém cancele
ℹ️ Limitação: Serviços com evento em grupo NÃO podem ter modalidade "Domiciliar". O sistema troca automaticamente para "Presencial".
