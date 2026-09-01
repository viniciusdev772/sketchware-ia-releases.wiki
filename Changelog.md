# Changelog

Resumo das mudanças recentes mais relevantes pra quem usa o app (não é log completo de código).

---

# 🚀 v8.0.0 — build 20260901.2020 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v8.0.0-build.20260901.2020/app-release.apk)

**A maior versão do Sketchware IA até agora.** Seis lojas de conteúdo dentro do app, os dois
agentes de IA unificados em um chat só, a loja de Projetos funcionando pela primeira vez e todo o
sistema de créditos refeito.

## 🏪 Cinco lojas de conteúdo novas

Conteúdo pronto pra baixar e aplicar, cada loja no lugar onde ela faz sentido — não existe uma tela
central de "loja" que você precisa procurar:

| Loja | Onde fica |
|---|---|
| **Bibliotecas locais** | botão em *Gerenciar Bibliotecas Locais* |
| **Snippets de lógica** | item de menu no *Editor de Lógica* |
| **Receitas de IA** | opções de envio do chat de IA |
| **Custom Views** | item de menu no *Editor de Layout* |
| **Temas** | ao lado do tema aleatório em *Configurações do Projeto* |

- **Snippet de lógica aplica sem gastar cota.** Os blocos entram direto no evento aberto, sem
  nenhuma chamada de IA.
- **Ver antes de aplicar.** Tocar num Custom View abre uma prévia com o layout renderizado na hora,
  montado numa árvore vazia — nunca nas suas views. Só o botão *Aplicar* mexe na sua tela. Na loja
  de Receitas de IA, o toque abre o prompt inteiro pra você ler; antes ele ia direto pro chat e
  gastava cota sem ninguém ter lido a receita.
- **Publicar é um formulário por loja**, não um campo de JSON: o Snippet captura os blocos do evento
  que você está editando, o Custom View captura a tela inteira e mostra a prévia visual junto do XML
  gerado, e o Tema tem cinco campos de cor com amostra ao vivo.
- **Miniaturas de verdade.** Publicar um Custom View renderiza a própria view e manda a imagem.
  Onde não existe imagem, entra um bloco colorido com a inicial do título no lugar do boneco
  genérico do Android.
- **Estado vazio com saída**: ícone, explicação e o botão *Publicar o primeiro*.

## 📦 Loja de Projetos: funcionando pela primeira vez

A aba *Store* chamava uma API de terceiro (sketchub.in) atrás de uma chave que nunca esteve
configurada, e o botão de download era um texto fixo dizendo "indisponível no momento". Nada ali
funcionava.

- Agora roda no nosso próprio backend. Baixar um projeto traz o `.swb` — o mesmo formato do
  Backup/Restauração do app — e restaura como um projeto novo na sua lista.
- **Publicar um projeto** pelo menu do próprio projeto: ele é empacotado igual a um backup, as telas
  reais do app são capturadas e enviadas junto, e a primeira captura vira a imagem do cartão.
- **Tela redesenhada**: carregando, vazio e erro com botão de tentar de novo, puxar-para-atualizar,
  seções que somem quando não têm nada (o cabeçalho *Editor's Choice* não fica mais pairando sobre
  o vazio), cartão com autor, downloads e tamanho, e a barra de busca — que era decorativa e rolava
  pra fora da tela — fixa e ligada à busca de verdade.
- Corrigidos dois bugs achados testando em aparelho real (MIUI/Android 15): um `SecurityException`
  do gerenciador de downloads e um caso em que o download terminava mas o projeto nunca era
  restaurado.

## 💬 Os dois agentes num chat só

- **Acabou a delegação escondida.** O AI Designer não repassa mais a tarefa pro Logic Agent por
  baixo dos panos. No lugar, o chat tem um seletor **Design | Lógica** e, ao escolher Lógica, um
  menu com os eventos da tela — configurados primeiro, views antes de componentes.
- **Um chip de contexto** diz quem responde e, no modo Lógica, em qual evento a lógica vai ser
  escrita. Escolher o evento é o que seleciona o agente, então o estado "Lógica sem evento" — que o
  botão de enviar rejeitava — deixou de existir.
- O menu virou uma lista Material 3 de verdade: ícone por linha, selo *configurado*, e o alvo atual
  destacado. Ele abre por cima do campo de texto, em vez de cobrir o editor inteiro.
- Sobraram cerca de **190dp de altura** pra conversa: o modo saiu de cima da lista de mensagens, e
  as explicações viraram dica de toque longo em vez de parágrafo fixo.
- **O botão Parar agora para de verdade.** Antes ele marcava a tarefa como cancelada e mesmo assim
  terminava o turno e aplicava as mudanças.
- Sem a delegação aninhada, o Logic Agent recebeu de volta a criação de Custom View e a inspeção de
  eventos, que ficavam desligadas no turno delegado.

## 🎟️ Créditos e limites refeitos

- **Não existe mais cota grátis nem recompensa diária.** Um código de resgate é a única forma de
  somar tokens na conta. O saldo resgatado não expira e não reinicia.
- **A janela virou um teto de sessão de 5 milhões de tokens**, contando tudo o que foi gasto dentro
  dela. Ter saldo alto não aumenta esse teto — ele decide a velocidade, não o total.
- **Limites empilhados**: além da sessão, agora existem um limite semanal e um mensal. Cada um é
  independente, com contador e reinício próprios, porque uma semana estourada não diz nada sobre a
  sessão.
- **Tela "Seus tokens" nova**: lista todos os limites em vigor, marca qual deles está segurando o
  total e explica a diferença que um número sozinho não conta — janela esgotada reabre no relógio,
  saldo zerado só um código resolve.
- **Aviso de custo por modelo.** Um modelo pode custar várias vezes o próprio número de tokens. O
  aviso agora aparece embaixo do seletor de modelo, na hora da escolha, e não depois da cobrança.
- Corrigido: a linha de cota mostrava **"0 restantes"** sempre que o saldo do plano cobria a sessão
  inteira, enquanto a tela de detalhes, a um toque de distância, mostrava milhões disponíveis.
- Corrigido: a mesma quantia era contada duas vezes na linha de resumo, somando saldo do plano com
  um total que já o incluía.

## 🐞 Outras correções

- Um snippet inserido no primeiro bloco de um evento vazio era salvo corretamente, mas sumia da tela
  ao recarregar o editor. O bug era antigo e afetava também a aplicação manual da IA, o Modo
  Automático e as execuções em segundo plano.
- Itens das lojas de Bibliotecas, Receitas e Custom Views vinham com identificador em branco e eram
  silenciosamente descartados de todas as listas.

---


## v7.2.0 — build 20260830.0052 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v7.2.0-build.20260830.0052/app-release.apk)

### Pergunta da IA com visual próprio

- A pergunta que a IA faz ao usuário agora é renderizada em um componente com suporte a estilo
  próprio. Cada chamada pode receber cores, gradiente, animação, frase de efeito e um ícone
  específico, definidos pela própria IA no momento da pergunta.
- O conteúdo enviado pela IA é tratado como texto puro em todos os campos. Não existe caminho para
  inserir código ou marcação através do estilo ou das perguntas.

## v7.2.0 — build 20260830.0034 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v7.2.0-build.20260830.0034/app-release.apk)

### Pergunta da IA em lote

- A ferramenta de pergunta ao usuário passa a aceitar várias perguntas em uma única chamada, cada
  uma com resposta livre, escolha única ou múltipla escolha, conforme a necessidade.
- Entradas com pequenas inconsistências são corrigidas automaticamente pelo aplicativo, sem exigir
  uma nova rodada de comunicação com o modelo.

## v7.2.0 — build 20260830.0021 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v7.2.0-build.20260830.0021/app-release.apk)

### Aviso de evento incompleto no Logic Agent

- Corrigido um caso em que o Logic Agent trocava de evento durante uma tarefa do Modo Automático e
  finalizava sem aplicar nenhuma alteração no novo evento, reportando a tarefa como concluída mesmo
  assim. Agora o aplicativo identifica essa situação e avisa qual evento ficou pendente.

## v7.2.0 — build 20260829.2342 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v7.2.0-build.20260829.2342/app-release.apk)

### Logic Agent mais confiável na montagem de blocos

- A documentação interna usada pelo Logic Agent foi revisada e ampliada, com a ordem exata de
  parâmetros de blocos como RequestNetwork, Firebase e Timer, além das regras de encadeamento de
  blocos de controle como condicional, repetição e seleção múltipla.
- Identificado e documentado um comportamento silencioso do Firebase Auth, em que os blocos de
  criação e login de usuário não geram nenhum código quando o campo de email ou senha recebe um
  texto vazio.

## v7.2.0 — build 20260829.2300 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v7.2.0-build.20260829.2300/app-release.apk)

### Correção de blocos órfãos no Logic Agent

- Corrigido um problema em que a remoção ou a edição de um bloco no Logic Agent podia deixar outro
  bloco solto e sem conexão no evento, mesmo depois da operação concluída com sucesso.

## v7.2.0 — build 20260829.2223 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v7.2.0-build.20260829.2223/app-release.apk)

### Correção do RequestNetwork

- Corrigido um problema em que os eventos onResponse e onErrorResponse do RequestNetwork podiam
  abrir sem os blocos de argumento correspondentes, tanto no editor visual quanto quando criados
  pelo próprio Logic Agent.

## v7.2.0 — build 20260829.1842 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v7.2.0-build.20260829.1842/app-release.apk)

### Logic Agent mais eficiente no Modo Automático

- Removido `continue_task`. Antes, cada "próximo passo" do Modo Automático encerrava a tarefa e
  começava outra do zero, reenviando todo o contexto e o prompt. Agora o Logic Agent troca de foco
  entre eventos já configurados dentro da **mesma** tarefa, então uma tarefa que mexe em vários
  eventos (ex: configurar login do Firebase e depois tratar o resultado) roda numa única passada,
  gastando bem menos cota.
- Corrigido o mesmo mecanismo pra reconhecer corretamente os eventos de `RequestNetwork`,
  `FirebaseStorage`, Giroscópio, GPS e Bluetooth. Eventos que disparam repetidamente, como leitura
  contínua de sensor, não são mais tratados como se fossem uma resposta única.
- Corrigido um bug em que o AI Designer delegando uma tarefa pro Logic Agent (Modo Automático)
  desativava sem avisar a troca de foco entre eventos. Isso fazia o agente configurar parte da
  lógica e pedir pra você terminar manualmente no editor um evento que ele já podia ter concluído
  sozinho, como popular `onCreateUserComplete` do Firebase Auth. Agora funciona igual a um turno
  normal do Logic Agent.

### Colaboração entre AI Designer e Logic Agent

- Novo: o Logic Agent pode pedir ao AI Designer pra criar ou ajustar um widget que falta, sem o
  usuário precisar trocar de tela. A lógica continua no mesmo turno, já com o novo widget
  disponível.

### Modo de Planejamento

- Quando você aprova um plano da IA, ela já parte pra aplicar na hora. Não precisa mais mandar
  pedir de novo depois de aprovar.
- O plano agora vem bonitinho, formatado em lista numerada, em vez de texto cru. Também tem um
  campo separado pra você dar feedback apontando um passo específico, se quiser ajustar algo antes
  de aprovar.

### Traduções

- O resumo "O que isso muda" (lista de operações aplicadas pela IA) agora aparece em português.

## v7.1.0 — build 20260827.2238 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v7.1.0-build.20260827.2238/app-release.apk)

### Firebase Auth + Firebase DB (Logic Agent)

- Novo evento **onWriteComplete** do Firebase DB, com sucesso/erro tratados direto no bloco de
  lógica.
- Corrige paridade de argumentos de evento entre Firebase Auth e Firebase DB.
- O Logic Agent pode redirecionar `continue_task` pra outro evento — por exemplo, terminar num
  evento de conclusão que acabou de ser registrado na mesma tarefa.
- O AI Designer pode delegar diretamente ao evento de conclusão de um componente Firebase, sem
  precisar passar por `continue_task`.
- O chat de IA continua funcionando normalmente depois de ser dispensado; o Logic Agent também
  passou a configurar o Firebase e criar novos eventos sozinho quando a tarefa pede.
- Prompt do AI Designer reforçado contra erros comuns de uso das ferramentas de
  delegação/aplicação/continuação de tarefa.
- Corrige ID de widget órfão em blocos de lógica: se um widget é removido e recriado com outro id,
  os blocos que ainda apontavam pro id antigo agora se auto-corrigem em vez de falhar.

### Estabilidade

- Corrige um crash ("does not support thinking") que acontecia com alguns modelos.
- A notificação de execução em segundo plano não fica mais parada em "Iniciando…" sem nenhum sinal
  de vida durante uma resposta demorada.
- Corrige um crash do Editor de Lógica ao abrir eventos legados de alguns componentes/projetos.

### Interface redesenhada (Material 3 Expressive)

- Novo visual dos chats do AI Designer e do Logic Agent, seguindo Material 3 Expressive
  (indicador de carregamento, chips, cantos e cores atualizados).
- Interface dos agentes de IA totalmente traduzida pra português.
- Botões de "Redefinir uso" e "Tem um código?" movidos pra dentro de Configurações de conexão.
- Cada projeto agora guarda **várias conversas salvas** — dá pra trocar, criar uma nova ou excluir
  uma conversa direto pela engrenagem.
- Animações fluidas em toda a interface dos agentes: as bolhas de mensagem entram com movimento
  suave, as janelas (bottom sheets) ganham efeito de profundidade — fundo desfocado de verdade e
  recuo em escala — com uma vibração sutil ao abrir/fechar, e a resposta do agente "revela" o texto
  saindo de um leve desfoque em vez de simplesmente aparecer.

### Outras melhorias

- Ícone de IA na barra de ferramentas visível em qualquer tema.
- Atividade da IA mais fácil de acompanhar.
- O Logic Agent roda tarefas delegadas de forma headless (sem abrir o editor) no Modo Automático.

## v7.0.0 — build 20260825.2150 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v7.0.0-build.20260825.2150/app-release.apk)

### AI Designer + Logic Agent

- O AI Designer agora pode delegar uma tarefa de lógica ao Logic Agent **sem abrir a tela do
  Editor de Lógica**.
- A delegação só aparece no **Modo Automático**. Nesse modo, o Logic Agent executa a tarefa em
  segundo plano, aplica imediatamente as alterações validadas e devolve ao AI Designer um resumo
  do que foi feito.
- O Modo Manual continua sem essa delegação automática: ele não inicia alterações de lógica por
  conta própria.
- Quando a tarefa precisa de um componente novo, o Modo Automático primeiro aplica o layout e
  depois continua a tarefa de lógica no componente já criado.
- A execução automática pode continuar por mais de uma etapa quando o agente indicar que ainda há
  trabalho pendente; cada etapa passa pela mesma validação antes de ser salva.
- Continuam valendo as proteções do Logic Agent: somente blocos permitidos são usados e ações
  protegidas não são removidas automaticamente.

### Estabilidade

- Corrige um crash no Editor de Lógica ao abrir eventos de determinados componentes ou projetos
  legados.

## v1.0.0 · [baixar](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v1.0.0/app-release.apk)

- Rebrand: novo nome (Sketchware IA), ícone e marca.
- Ativação de plano pago por código de resgate (bottom sheet).
- Recompensa diária de tokens resgatável manualmente, com aviso de elegibilidade.
- Sessão de login com renovação automática, revogação no logout e resumo de tokens pós-login.
- Modo Automático do Logic Agent rodando de forma contínua, com preview ao vivo bloco a bloco.
- Vários ajustes de estabilidade no AI Designer e Logic Agent (evita duplicar árvore de views, corrige opcodes, valida parâmetros de blocos novos).

Pra detalhe técnico de cada versão, veja as notas de cada uma na aba [Releases](../releases).
