# Agentes (Chatbots)

## O que é um agente no AgendouIA

### O que é um agente
No AgendouIA, um agente é o seu robô de atendimento automatizado (chatbot). Ele é quem conversa com seus clientes, identifica o que eles precisam, consulta a agenda e faz agendamentos — tudo automaticamente.

### Pense no agente como um atendente virtual
Assim como você contrataria uma recepcionista para atender o telefone, o agente é a sua "recepcionista digital" que atende seus clientes. Mas ele trabalha 24 horas por dia, 7 dias por semana, sem férias.

### O que cada agente tem de próprio (tudo é independente)

- WhatsApp próprio — cada agente tem seu número de WhatsApp conectado
- Lista de serviços — os serviços daquele agente específico
- Equipe de profissionais — os profissionais que atendem por aquele agente, com suas agendas
- Configuração de IA — nome do bot, tom de voz, estilo de conversa
- CRM separado — contatos e negócios são isolados por agente
- Calendário próprio — agendamentos separados
- Retomadas de contato — regras de reengajamento independentes
- Triagem — fluxo de perguntas personalizado

### Exemplos de uso

| Cenário | Quantos agentes? | Por quê? |
|---|---|---|
| Salão de beleza com 1 unidade e 5 profissionais | 1 agente | Um negócio, um WhatsApp, uma equipe |
| Clínica com 2 filiais em cidades diferentes | 2 agentes | Cada filial tem endereço, equipe e WhatsApp próprios |
| Profissional com consultório + aulas online | 2 agentes | São operações completamente diferentes |
| Dentista com 3 especialidades no mesmo consultório | 1 agente | Mesmo local, mesma equipe — especialidades são serviços, não agentes |
Erro comum: Criar um agente para cada serviço. Não faça isso! Um agente suporta múltiplos serviços e múltiplos profissionais. Crie agentes separados apenas quando são operações verdadeiramente independentes (WhatsApp diferente, equipe diferente).

## Status do agente: Ativo, Pausado, Pendente

### Status do agente
Cada agente pode estar em um dos seguintes status:

| Status | O que significa | Bot responde? |
|---|---|---|
| Ativo | O agente está funcionando normalmente. WhatsApp conectado e bot atendendo. | Sim |
| Pendente de Configuração | Agente recém-criado, ainda sem WhatsApp conectado. | Não (sem WhatsApp) |
| Pausado | WhatsApp permanece conectado mas o bot NÃO processa mensagens. Útil para manutenção ou férias. | Não ⏸️ |

### Quando pausar um agente?

- Férias ou recesso — quer que mensagens cheguem mas o bot não responda
- Fazendo ajustes grandes na configuração — quer garantir que o bot não responda errado
- Temporariamente sem equipe disponível
ℹ️ Importante: Quando pausado, as mensagens chegam no WhatsApp normalmente, mas o bot não responde. Mensagens recebidas durante a pausa NÃO são processadas quando você reativar. Se precisa fazer ajustes rápidos (mudar tom de voz, adicionar serviço), pode fazer com o agente ativo — as alterações são aplicadas imediatamente.

## Configurar informações do negócio

### Informações do negócio
As informações do negócio são por agente. Cada agente pode ter dados diferentes (útil para filiais).

### Campos disponíveis

| Campo | O que é | Como o bot usa |
|---|---|---|
| Nome da empresa | Nome comercial do negócio | Se apresenta: "Bem-vindo à [nome]" |
| Tipo de empresa | Autônomo ou Empresa | Se autônomo, não pergunta "com quem deseja agendar" |
| Segmento | Área de atuação (saúde, beleza, etc.) | Contextualiza as respostas da IA |
| Descrição do negócio | Texto livre sobre seu negócio (até 10.000 caracteres) | Principal fonte de conhecimento da IA sobre você |
| Endereço | Localização do negócio | Responde quando perguntam "Onde fica?" |
| Telefone do responsável | Contato do administrador (verificado via WhatsApp) | Recebe alertas do sistema |

### Tipo: Autônomo vs Empresa

- Autônomo: O bot entende que há um único profissional. Não pergunta "com quem deseja agendar" e agenda direto.
- Empresa: O bot entende que há equipe. Pode perguntar preferência por profissional.

### A descrição é fundamental
A descrição do negócio é o texto mais importante que você vai preencher. A IA usa esse texto para:

- Responder perguntas sobre seu negócio ("Vocês aceitam cartão?", "Tem estacionamento?")
- Entender o contexto do seu mercado
- Argumentar com clientes indecisos
O que incluir na descrição:

- O que seu negócio faz e para quem
- Diferenciais ("Únicos na região com tecnologia X")
- Regras especiais ("Menores de idade somente acompanhados")
- Informações frequentes (formas de pagamento, estacionamento, acessibilidade)

### Extração de endereço por IA
Você pode colar o endereço completo em um campo e a IA separa automaticamente em rua, número, bairro, cidade, estado e CEP.

## Canais de atendimento: WhatsApp e outros

### Canais de atendimento
Cada agente opera em um canal de comunicação. O WhatsApp é o canal principal, mas o sistema suporta outros.

### Canais disponíveis

| Canal | Como conectar | Requer |
|---|---|---|
| WhatsApp | Escanear QR Code com celular | Número de celular com WhatsApp |
| WebChat | Ativação direta (sem conexão manual) | Nada — fica ativo imediatamente |
| Embed | Widget para embutir no seu site | Um site para colocar o código |
| API | Integração programática | Conhecimento técnico |

### Diferença importante

- WhatsApp: precisa conectar manualmente via QR Code. Começa como "Pendente de Configuração" até conectar.
- Outros canais: ficam ativos imediatamente após criar o agente. Não precisam de conexão manual.
ℹ️ Informação: O canal do agente é definido na criação e não pode ser alterado depois. Se precisa de WhatsApp E WebChat, crie 2 agentes.
