# Profissionais

## Adicionar e gerenciar profissionais

### Profissionais
Profissionais são as pessoas que realizam os serviços. Cada profissional tem agenda própria e pode atender serviços diferentes.

### Campos do cadastro

| Campo | O que é | Obrigatório |
|---|---|---|
| Nome completo | Nome do profissional (2-255 caracteres) | Sim |
| Cargo | Função (ex: "Dentista", "Barbeiro", "Coach") | Não |
| Especialidade | Área de especialização | Não |
| E-mail | E-mail do profissional | Não |
| Telefone/WhatsApp | Para notificações de agendamento | Não |
| Descrição | Bio do profissional (até 10.000 caracteres) — a IA usa para apresentar o profissional | Não |
| Cor | Cor no calendário (formato hexadecimal #RRGGBB) | Não |
| Fuso horário | Timezone individual (ex: America/Sao_Paulo). Se não definido, herda do agente. | Não |
| Intervalo de segurança | Minutos entre agendamentos (buffer para preparação) | Não |

### Vinculação com serviços
Cada profissional é vinculado aos serviços que realiza. Na vinculação, você pode configurar por profissional:

- Tipo de preço: Fixo (mesmo preço para todos), Individual (preço específico deste profissional) ou Gratuito
- Valor: Preço do serviço com este profissional
- Permite desconto: Se este profissional aceita desconto, e o percentual máximo
- Permite parcelamento: Se aceita parcelamento, e o número máximo de parcelas (2 a 48)
Dica: Mesmo se você é autônomo, precisa cadastrar ao menos um profissional (você mesmo) e vincular aos serviços. Sem profissional, o bot não consegue ofertar horários.

### Na tela

1. No menu lateral, clique em "Meu Negócio". Depois, clique em "Profissionais".

2. Clique em "Adicionar Profissional". Preencha o nome, cargo e demais dados.

3. Configure os horários de trabalho do profissional: dias da semana e blocos de horário.

4. Vincule os serviços que este profissional realiza. Você pode definir preços individuais por profissional.

5. Clique em "Salvar". O profissional aparece na lista e o bot já pode agendar para ele.

## Horários de trabalho (expediente)

### Horários de trabalho
O expediente define quando cada profissional está disponível para agendamentos. O bot só oferece horários dentro do expediente configurado.

### Como funciona

- Cada dia da semana (domingo a sábado) pode ter horários configurados
- Cada dia pode ter múltiplos blocos (ex: 08:00-12:00 e 14:00-18:00 para intervalo de almoço)
- Dias sem horário são considerados folga
- Se não configurar nada, o padrão é segunda a sexta, 09:00 às 18:00

### Exemplo

| Dia | Bloco 1 | Bloco 2 |
|---|---|---|
| Segunda | 08:00 - 12:00 | 14:00 - 18:00 |
| Terça | 08:00 - 12:00 | 14:00 - 18:00 |
| Quarta | 08:00 - 12:00 | — |
| Quinta | 08:00 - 12:00 | 14:00 - 18:00 |
| Sexta | 08:00 - 12:00 | 14:00 - 18:00 |
| Sábado | 09:00 - 13:00 | — |
| Domingo | Folga | — |

### Intervalo de segurança
O intervalo de segurança adiciona um buffer entre agendamentos. Exemplo: serviço de 1h + intervalo de 15min = profissional fica ocupado por 1h15min.
Dica: Se o horário de almoço varia muito, ao invés de configurar no expediente fixo, use compromissos avulsos na agenda para bloquear o horário no dia correto.

### Na tela

1. Acesse Meu Negócio → Profissionais. Clique no profissional que deseja configurar.

2. Na seção "Horários de trabalho", selecione os dias da semana e defina os blocos de horário (ex: 08:00-12:00 e 14:00-18:00).

3. Para adicionar intervalo de almoço, crie dois blocos no mesmo dia (ex: 08:00-12:00 e 14:00-18:00).

4. Dias sem horário são automaticamente considerados folga. O bot não oferece horários nesses dias.

## Sincronizar com Google Calendar

### Google Calendar
Cada profissional pode conectar seu Google Calendar para sincronização bidirecional.

### O que a sincronização faz

- AgendouIA → Google Calendar: Agendamentos criados no AgendouIA aparecem no Google Calendar
- Google Calendar → AgendouIA: Eventos do Google Calendar são considerados "ocupados", impedindo o bot de agendar nesses horários

### Status possíveis

| Status | Significado | Ação |
|---|---|---|
| Ativa | Funcionando normalmente | Nenhuma |
| Aguardando | Processando sincronização inicial | Aguardar |
| Requer autenticação | Token expirou (acontece a cada 6-12 meses) | Reconectar conta Google |
| Inativa | Desativada | Ativar se desejado |

### Disponibilidade
A integração com Google Calendar está inclusa em todos os planos, sem custo adicional. Basta conectar a conta Google do profissional.
ℹ️ Importante: A sincronização é útil para profissionais que usam o Google Calendar no dia a dia. Compromissos pessoais (médico, reunião) automaticamente bloqueiam o horário no AgendouIA.
