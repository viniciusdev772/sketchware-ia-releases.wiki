# Changelog

Resumo das mudanças recentes mais relevantes pra quem usa o app (não é log completo de código).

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
