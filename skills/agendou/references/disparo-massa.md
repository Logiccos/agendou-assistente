# Disparo em Massa

## Como funciona o disparo em massa

### Disparo em massa
O disparo envia uma mensagem para vários contatos via WhatsApp. Quando alguém responde, o bot assume a conversa automaticamente.

### Fluxo

- Você cria uma campanha com lista de contatos e mensagem
- O sistema envia com intervalos automáticos (evita bloqueio do WhatsApp)
- Quando um contato responde, o bot assume e segue o fluxo normal

### Pré-requisitos

- WhatsApp real conectado (modo de teste não permite)
- Agente ativo

### Opções da campanha

- Pré-selecionar profissional: agendamentos da campanha vão direto para um profissional específico
- Pré-selecionar serviço: o bot pula a etapa de identificação e oferece horários direto
Recomendação: Máximo de 50 contatos por campanha por dia. Campanhas maiores podem causar limitação ou bloqueio pelo WhatsApp. O sistema exibe aviso para campanhas grandes.

## Criar campanha e adicionar contatos

### Criando uma campanha

- Disparo no menu → "Nova Campanha"
- Configure: nome, mensagem, profissional (opcional), serviço (opcional)
- Adicione contatos:
- Manual: digite nome e telefone um a um
- CSV: importe arquivo com colunas nome e telefone (formato: 5511999887766)

- Configure filtros de envio:
- Pular desqualificados — não envia para quem pediu para parar de receber mensagens
- Pular conversa ativa — não envia para quem já está conversando com o bot
- Pular já interagiu — não envia para quem já falou com o bot antes

- Revise e "Iniciar"

### Status de cada contato

| Status | Significado |
|---|---|
| Pendente | Na fila, aguardando envio |
| Validando | Verificando se número tem WhatsApp |
| Enviado | Mensagem enviada com sucesso |
| Falha | Erro no envio |
| Número inválido | Não é um número de WhatsApp válido |
| Tem conversa | Pulado porque já tem conversa ativa |
