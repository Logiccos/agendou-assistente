# API pública do Agendou

Para sistemas próprios (site, ERP, CRM). Para usar pelo Claude ou ChatGPT, o conector basta e não precisa de chave.

- Endereço: `https://api.agendou.io/api/public/v1`
- Autenticação: cabeçalho `Authorization: Bearer lk_...`
- A chave é criada por administrador no menu **Integrações** e aparece uma única vez. Guarde em variável de ambiente no servidor; nunca no navegador, em aplicativo ou em repositório.
- Quase todos os caminhos levam o código do agente (`instance_id`). Descubra com `GET /instancias` e use um com status `ATIVA`.

| Método e caminho | Para quê | Campos |
|---|---|---|
| GET `/instancias` | listar agentes | |
| GET `/{instance_id}/agendamentos` | listar | `data_inicio`, `data_fim` (AAAA-MM-DD), `profissional_id`, `status`, `page`, `limit` (até 100) |
| GET `/{instance_id}/agendamentos/{id}` | ver um | |
| POST `/{instance_id}/agendamentos` | criar | obrigatórios: `profissional_id`, `servico_id`, `cliente_nome`, `cliente_telefone`, `cliente_email`, `data_hora` (ISO 8601); opcionais: `observacoes`, `codigo_pais` (padrão 55) |
| PUT `/{instance_id}/agendamentos/{id}` | remarcar | `data_hora` |
| DELETE `/{instance_id}/agendamentos/{id}` | cancelar (o registro é mantido) | `motivo` opcional |
| GET `/{instance_id}/profissionais` | listar | `id`, `nome`, `servico_id` |
| GET `/{instance_id}/servicos` | listar | |
| GET `/{instance_id}/formas-pagamento` | listar | |
| GET `/{instance_id}/convenios` | listar | |
| GET `/{instance_id}/horarios-disponiveis` | horários livres | `profissional_id`, `servico_id`, `data` |
| GET `/{instance_id}/clientes` | procurar | `telefone`, `nome`, `page`, `limit` |
| POST `/{instance_id}/clientes` | criar | `nome` e `telefone` obrigatórios |
| PUT `/{instance_id}/clientes/{id}` | atualizar | `nome`, `telefone`, `email`, `codigo_pais` (pelo menos um); 409 = já existe outro cliente com esse WhatsApp |
| POST `/{instance_id}/webhook/chatbot` | outro chatbot repassa a mensagem do cliente | obrigatórios: `telefone`, `mensagem`; opcional: `acao` (`agendar`, `consultar`, `cancelar`, `transferir`). Devolve `resposta` e `acao_executada` |

Status de agendamento: `agendado`, `confirmado`, `concluido`, `cancelado`, `nao_compareceu`.

```bash
curl "https://api.agendou.io/api/public/v1/instancias" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Load the real key from an environment variable. Never write it out or ask for it in chat.

Caminho recomendado para agendar: listar agentes, profissionais e serviços; consultar `horarios-disponiveis`; criar o agendamento; se vier 409, consultar os horários de novo.

| Código | Significado | O que fazer |
|---|---|---|
| 400 | dado inválido, fora do expediente ou telefone sem WhatsApp | corrigir o campo indicado |
| 401 | chave ausente, inválida ou expirada | conferir o cabeçalho ou criar outra chave |
| 404 | não encontrado | conferir os códigos e o agente |
| 409 | horário ocupado | oferecer outro |
| 429 | limite de uso | esperar e tentar com intervalo crescente |

Resposta certa vem como `{"success": true, "data": ...}`; listas trazem `pagination` (`page`, `limit`, `total`, `total_pages`). Erro vem com `success: false`, `error`, `message` e, às vezes, `details` por campo. Documentação completa: https://agendou.io/api-docs

Limite por minuto: Grátis 30, Essencial 60, Profissional 120, Business 300. Passou, responde 429.

A chave vale para uma empresa só. Vazou: a pessoa apaga e cria outra em **Integrações**.

Quem não programa: explique o que dá para fazer com um exemplo ("o site mostra seus horários livres e o cliente marca por lá") e escreva o pedido pronto para o programador, com os caminhos que ele vai usar. Quem programa: entregue o exemplo na linguagem dele, com a chave lida de variável de ambiente. A API não faz pagamento, troca de plano, exclusão de dados, gestão de usuários nem conexão de WhatsApp.

## Aviso de lembretes (webhook)
Em **Conexão › ChatBot** ou **Integrações**, informe um endereço HTTPS que responda 200. O Agendou envia um POST com `event: "appointment_reminder"`, `tipo` (`30d`, `7d`, `48h`, `150min`), `deal_id`, `cliente`, `data_agendada`, `profissional` e `servico`.
