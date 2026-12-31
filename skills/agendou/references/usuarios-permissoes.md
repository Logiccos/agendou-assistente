# Usuários e Permissões

## Hierarquia de usuários: Proprietário, Administrador, Usuário

### Hierarquia de usuários
O AgendouIA tem 3 níveis de acesso. O sistema usa 2 papéis (Administrador e Usuário), mais o status especial de Proprietário.

### Os 3 níveis

| Nível | Quem é | Pode convidar? | Pode gerenciar? | Pode mudar plano? | Pode ser removido? |
|---|---|---|---|---|---|
| Proprietário | Quem criou a conta/empresa | Sim | Sim (tudo) | Sim | Não |
| Administrador | Gestores com acesso total | Sim | Sim (tudo) | Não | Sim |
| Usuário | Operadores com acesso limitado | Não | Depende da permissão | Não | Sim |

### Proprietário
O proprietário não é um papel separado — é o Administrador que criou a conta. Ele tem um badge "Proprietário" no painel e não pode ser editado nem removido por ninguém.

### Administrador
Acesso total: vê todos os agentes, todos os profissionais, pode convidar e remover outros usuários, pode editar todas as configurações.

### Usuário
Acesso restrito. Não pode convidar nem gerenciar outros membros. O que vê depende das permissões configuradas.

### A permissão "Pode Editar"
Usuários podem ter a permissão de edição ativada ou não:

- Com edição (Usuário Editor): pode criar agendamentos, alterar status de negócios, configurar agente — mas respeitando os agentes que tem acesso
- Sem edição: apenas visualização — vê agenda e negócios mas não altera nada
No painel, aparece como: "Administrador", "Usuário" ou "Usuário (Editor)"

## Como convidar membros da equipe

### Convidando membros

- Usuários no menu → "Enviar Convite"
- Informe o e-mail do convidado
- Escolha o papel: Administrador ou Usuário
- Se Usuário, configure:
- Pode editar? — checkbox
- Tipo de acesso: Por Agente ou Por Profissional
- Agentes permitidos: selecione quais agentes pode ver (se acesso por agente)
- Profissionais permitidos: selecione quais profissionais pode ver (se acesso por profissional)

- Clique em "Enviar"

### O que acontece após enviar

- O convidado recebe e-mail com link de acesso
- Se já tem conta no AgendouIA, o acesso é vinculado automaticamente
- Se não tem conta, cria uma pelo link
- O convite expira em 7 dias
- Convites pendentes podem ser reenviados ou cancelados

### Controle de acesso granular
Acesso por Agente: o usuário vê apenas os agentes (chatbots) selecionados, com todos os profissionais dentro deles.
Acesso por Profissional: o usuário vê apenas profissionais específicos — ideal para profissionais que só devem ver sua própria agenda.

### Exemplo prático
Clínica com 3 profissionais: ├── Dr. João → acesso "Por Profissional" → vê só sua agenda ├── Dra. Maria → acesso "Por Profissional" → vê só sua agenda └── Recepcionista → acesso "Por Agente" → vê tudo do agente
