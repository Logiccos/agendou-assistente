# Triagem de Serviços

## O que é triagem e quando usar

### Triagem de serviços
A triagem é um fluxo de perguntas guiadas que o bot segue para descobrir qual serviço o cliente precisa — sem que o cliente precise saber o nome técnico do serviço.

### Exemplo prático
Clínica estética com 10 tratamentos diferentes:

- Bot: "Qual sua principal preocupação? (1) Rugas (2) Manchas (3) Acne (4) Flacidez"
- Cliente: "Rugas"
- Bot: "Qual região? (1) Rosto (2) Pescoço (3) Mãos"
- Cliente: "Rosto"
- Bot identifica → Botox Facial → oferece horários

### Quando usar triagem

- Quando tem muitos serviços e o cliente se confunde com a lista
- Quando os nomes são técnicos (cliente não sabe pedir "Limpeza tipo II")
- Quando serviços diferentes resolvem problemas similares

### Quando NÃO usar

- Poucos serviços com nomes simples (ex: "Corte", "Barba", "Coloração")
- Clientes que já sabem exatamente o que querem
ℹ️ Requisito: A triagem precisa ter pelo menos 1 serviço cadastrado. Pode ser usada mesmo com um único serviço — útil para coletar informações antes de agendar.

## O editor visual de triagem (canvas)

### Editor visual
O AgendouIA tem um editor visual em canvas onde você cria a triagem arrastando e conectando blocos (nós).

### Tipos de nós

| Tipo | Função |
|---|---|
| Pergunta | Faz uma pergunta ao cliente com opções de resposta |
| Serviço | Direciona para um serviço específico (nó final) |
| Desqualificação | Informa que não há serviço adequado |
| Condição | Ramifica o fluxo baseado em lógica |

### Funcionalidades do editor

- Zoom: de 20% até 300% (scroll do mouse ou botões +/-)
- Arrastar: mova nós pelo canvas livremente
- Multi-seleção: selecione vários nós para mover ou deletar
- Copiar/Colar: duplique nós ou grupos
- Desfazer/Refazer: Ctrl+Z / Ctrl+Y
- Auto-salvamento: salva automaticamente enquanto edita

### Comportamento automático

- Se um serviço vinculado à triagem for desativado, a triagem é atualizada automaticamente
- Se todos os serviços de destino ficarem indisponíveis, a triagem é desativada

## Modo sequencial vs conversacional

### Modos de triagem

| Aspecto | Sequencial | Conversacional |
|---|---|---|
| Previsibilidade | Alta — cada passo é fixo | Média — IA adapta |
| Naturalidade | Menor — parece formulário | Maior — parece conversa |
| Respostas aceitas | Apenas opções pré-definidas | Texto livre também |
| Pode pular perguntas | Não | Sim, se info já fornecida |
| Ideal para | Saúde, jurídico (compliance) | Beleza, fitness, consultoria |
