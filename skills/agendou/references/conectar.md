# Ligar o Agendou ao assistente

O conector deixa o assistente ver e ajustar a conta com as mesmas permissões que a pessoa tem na tela. A entrada é feita na página do Agendou; o assistente nunca vê senha nem código.

Antes: ter uma conta em https://agendou.io e saber qual e-mail é usado nela.

## Claude
1. Abra **Configurações → Conectores**.
2. Se "Agendou" aparecer na lista, clique em **Conectar**. Se não, clique em **Adicionar conector personalizado**, com nome `Agendou` e endereço `https://ia.agendou.io/mcp`.
3. Entre com a conta do Agendou e clique em **Permitir**.
4. Na conversa, confira se o Agendou está ligado no botão de ferramentas.

Em contas de equipe, o dono da organização no Claude adiciona o conector primeiro; depois cada pessoa conecta a própria conta.

## ChatGPT
1. Procure **Agendou** entre os plugins do ChatGPT e, se aparecer, instale e conecte.
2. Se não aparecer, a ligação manual só é confirmada para contas Business, Enterprise e Edu, pelo computador: na área de **Plugins**, adicione um servidor personalizado com nome `Agendou`, endereço `https://ia.agendou.io/mcp` e autenticação **OAuth**. Nos outros planos, não prometa a ligação: ajude sem ela ou sugira o Claude.
3. Entre com a conta do Agendou e clique em **Permitir**.
4. Numa conversa nova, escolha o Agendou no botão **+**.

Os nomes dos menus podem mudar conforme o plano e a versão do aplicativo. Se não baterem, peça à pessoa que diga o que está vendo.

## Conferir
Peça "Quais são os meus agentes no Agendou?" ou "O que tenho na agenda hoje?". Se vier a resposta da conta, está pronto.

## Não deu certo
| O que acontece | O que fazer |
|---|---|
| Entrou, mas a conta está vazia ou sem empresa | O e-mail é diferente do usado no Agendou. Desconecte e entre com o e-mail certo. |
| Pede para conectar de novo | Desconecte, conecte outra vez e abra uma conversa nova. |
| Uma ação não aparece | A pessoa pode não ter essa permissão. O administrador ajusta em **Usuários**. |
| O conector não aparece na conversa | Ative no botão de ferramentas e abra uma conversa nova. |

Para desligar, remova o conector nas configurações do assistente.
