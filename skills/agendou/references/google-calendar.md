# Google Calendar

## Como conectar o Google Calendar

### Integração com Google Calendar
A integração com Google Calendar permite que os agendamentos criados pelo bot apareçam automaticamente no Google Agenda do profissional — e vice-versa: eventos do Google Agenda bloqueiam horários no AgendouIA, evitando conflitos.
Importante: A conexão é feita por profissional, não por agente. Cada profissional conecta sua própria conta Google.

### Passo a passo

- Acesse o agente desejado e vá em Profissionais
- Clique no profissional que deseja conectar
- Na seção Google Calendar, clique em Conectar
- Uma janela do Google será aberta pedindo permissão de acesso
- Faça login com a conta Google do profissional e autorize
- Pronto! O status mudará para Ativa

### Status da conexão

| Status | Significado |
|---|---|
| Ativa | Sincronizando normalmente |
| Aguardando | Processando a conexão |
| Requer autenticação | A permissão expirou — é necessário reconectar |
| Inativa | Desconectada |

### O que é sincronizado

- AgendouIA → Google: agendamentos criados pelo bot ou manualmente aparecem no Google Agenda
- Google → AgendouIA: eventos do Google Agenda bloqueiam os horários correspondentes, impedindo que o bot agende no mesmo horário
ℹ️ Incluso no plano: A integração com Google Calendar está inclusa em todos os planos do AgendouIA, sem custo adicional. Basta conectar a conta Google de cada profissional.

## O profissional não está por perto: mande o convite
Na área do Google Agenda do profissional, clique em **Enviar convite** e informe o WhatsApp ou o e-mail dele. Ele abre o link, entra com a própria conta Google e autoriza. O convite tem validade e serve uma vez: venceu, mande outro. Ninguém passa senha para ninguém.

## Dúvidas comuns
- **Cada profissional conecta a dele.** Conectar a do dono não vale para a equipe.
- **Compromisso pessoal** no Google ocupa o horário no Agendou.
- **Não aparece no Google:** veja se o status é "Requer autenticação" e se conectou a conta Google certa.
- **Sem Google funciona?** Sim, o Agendou tem agenda própria.

## Desconectar ou reconectar o Google Calendar

### Desconectar o Google Calendar
Se precisar trocar a conta Google ou não quiser mais a sincronização:

- Acesse Profissionais no agente
- Clique no profissional conectado
- Na seção Google Calendar, clique em Desconectar
- Confirme a ação
Os agendamentos já criados no Google Agenda permanecem lá, mas novos agendamentos não serão mais sincronizados.

### Reconectar quando aparece "Requer autenticação"
Se o status mudar para Requer autenticação, significa que a permissão do Google expirou (isso pode acontecer periodicamente). Para resolver:

- Clique em Reconectar (ou desconecte e conecte novamente)
- Autorize novamente na janela do Google
- O status voltará para Ativa
Dica: Se o profissional trocou a senha do Google ou revogou o acesso manualmente nas configurações do Google, será necessário reconectar.

## Como funciona a sincronização na prática

### Sincronização na prática

### Quando o bot cria um agendamento

- Um evento é criado automaticamente no Google Agenda do profissional
- O evento contém o nome do cliente, serviço e horário
- Se o agendamento for cancelado no AgendouIA, o evento é removido do Google Agenda

### Quando o profissional cria um evento no Google

- O horário fica automaticamente indisponível no AgendouIA
- O bot não vai oferecer esse horário para clientes
- Isso vale para qualquer evento (reunião, compromisso pessoal, etc.)

### Conflitos
Se o profissional já tem algo no Google Agenda em determinado horário, o bot automaticamente pula aquele horário ao oferecer opções para o cliente. Isso evita dupla marcação.
Bidirecional: A sincronização funciona nos dois sentidos. Agendamentos do AgendouIA vão para o Google, e eventos do Google bloqueiam horários no AgendouIA.
