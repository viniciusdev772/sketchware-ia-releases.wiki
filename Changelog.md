# Changelog

Resumo das mudanças recentes mais relevantes pra quem usa o app (não é log completo de código).

# v8.0.0, build 20260919.1919

[Baixar o APK](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v8.0.0-build.20260919.1919/app-release.apk)

Atualizar o app de dentro do app ficou muito mais rápido, e a tela Sobre parou de oferecer duas
portas para a mesma coisa.

## O download da atualização agora é nosso

O APK tem quase 180 MB, e até aqui ele vinha por uma conexão só, na fila do gerenciador de
downloads do Android, que divide a banda com o que mais estiver baixando.

1. Agora o app abre até seis conexões ao mesmo tempo, cada uma puxando um pedaço diferente do
   arquivo. Em rede boa a diferença é de minutos.
2. A tela mostra o progresso de verdade: quanto já baixou, o tamanho total e a velocidade naquele
   instante. Dá para cancelar a qualquer momento.
3. Se um pedaço falhar no meio, ele tenta de novo continuando de onde parou, em vez de recomeçar o
   download inteiro.
4. O arquivo vai para a pasta do próprio app, então nenhuma permissão de armazenamento é pedida.

## A instalação avisa quando dá errado

Antes o app entregava o APK para o instalador do sistema e não ficava sabendo de mais nada: se a
instalação falhasse, a tela simplesmente voltava, sem explicação. Agora a instalação é acompanhada
do começo ao fim e uma falha aparece como falha.

As checagens de antes continuam: tamanho, checksum e assinatura são conferidos antes de qualquer
coisa ser instalada, e um arquivo que não seja um Sketchware IA assinado é descartado.

## Uma única porta para buscar atualização

A tela Sobre tinha o botão *Check for Updates*, que só abria a página de releases no navegador, e
logo abaixo o item *Buscar Atualizações*, que usava o atualizador de dentro do app. Ficou só o
botão, que faz tudo sem sair do app — e agora ele aparece em português.

---

# v8.0.0, build 20260906.1323

[Baixar o APK](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v8.0.0-build.20260906.1323/app-release.apk)

Dá para trazer um projeto do Android Studio inteiro para dentro do app, com as telas montadas e
a lógica virando blocos de verdade. E o Logic Agent aprendeu a escrever Java, inclusive uma
Activity inteira que vira blocos em seguida.

## Traga um projeto do Android Studio para dentro do app

A novidade principal desta build. Pelo menu da aba Projects, em Importar projeto Android
(experimental), você escolhe o ZIP de um projeto Java e XML e ele vira um projeto do Sketchware.

1. As telas vêm inteiras. Os layouts XML são lidos e remontados no Editor de Layout, com os widgets
   nas posições certas, e não como uma imagem ou um arquivo solto.
2. A lógica vira blocos de verdade. O `onCreate` de cada Activity é lido de ponta a ponta, e o que
   dá para expressar em blocos vira bloco: as variáveis, os `if`, os laços, as chamadas do dia a
   dia.
3. Cada `setOnClickListener` vira o evento de clique daquele botão, no lugar certo. Funciona nas
   três formas que o código real usa: classe anônima, lambda, e o `implements OnClickListener` com
   um `switch` no `v.getId()`.
4. Métodos auxiliares sem argumento que o `onCreate` chama são abertos ali mesmo, então a lógica não
   se perde atrás de um `private void setupViews()`.
5. Nada é descartado em silêncio. A linha que não vira bloco fica visível como bloco de código
   fonte, dentro do evento onde ela estava. A tela fica editável e continua rodando igual.

### Firebase entra como componente, não como código

1. O `google-services.json` do projeto é lido, e a biblioteca Firebase já vem configurada com a URL
   do banco, a chave e o bucket.
2. Os campos `FirebaseAuth` e `DatabaseReference` da Activity viram componentes de verdade, com os
   blocos nativos de login, cadastro, recuperação de senha e escrita no banco.
3. O corpo de um `addOnCompleteListener` é levado para o evento de conclusão do componente, que é
   onde o Sketchware guarda isso. O `task.isSuccessful()` vira o argumento `success` do evento e a
   mensagem de erro vira `errorMessage`, sem você mexer em nada.

### Correções encontradas testando projetos reais do GitHub

Foram oito projetos abertos de verdade no celular, e cada erro abaixo derrubava uma tela inteira.

1. Layout antigo, de antes do AndroidX, era jogado fora inteiro. Agora entra normal, mesmo com uma
   raiz que este app não conhece.
2. Botão virava TextView na importação, e junto com ele sumia o evento de clique.
3. Uma variável de texto era comparada como se fosse um Mapa, e a comparação nunca dava certo.
4. O nome de uma variável dentro de um bloco era tratado como texto puro, então `email está vazio`
   virava a comparação da palavra `email`, que nunca é vazia.
5. A inicialização do Firebase virava um bloco de atribuição de texto que não compilava.
6. Um `if` sem condição era aceito calado, e o teste inteiro sumia da tela.
7. Os blocos importados eram gravados com um nome que o editor não lia de volta.

## O Logic Agent agora escreve Java

1. Você pode pedir a lógica em Java e ela vira blocos. O agente traduz o que você descreveu, e o
   que não tem bloco correspondente é recusado e explicado, nunca enfiado como código cru.
2. O agente pode escrever um arquivo Java ou Kotlin inteiro no projeto, na mesma árvore que o
   Gerenciador de Java mostra. Serve para o que blocos não expressam: uma classe de apoio, um
   adaptador, uma View customizada.
3. Uma Activity inteira escrita assim pode virar blocos em seguida, usando a mesma conversão do
   importador. É o caminho para montar uma tela grande de uma vez, e o resultado continua sendo
   blocos editáveis no editor visual.
4. O agente consegue ler de volta o Java que os blocos dele geram, então ele confere o que
   realmente vai compilar em vez de confiar na memória.
5. Um turno só agora liga vários eventos da mesma tela. Antes ele ficava preso no evento que você
   abriu, e cada evento a mais era uma conversa nova, cobrada de novo.
6. Ler o valor de uma variável dentro de um bloco passou a ser possível. Sem isso, algo tão comum
   quanto `se o e-mail está vazio` não tinha forma em blocos.

### Mais componentes e mais blocos

1. O agente cria componentes de FirebaseStorage, com upload, download e os eventos de progresso.
2. Cria também os componentes de anúncio do AdMob, Interstitial e Rewarded, com os eventos de
   carregamento e de recompensa.
3. Blocos que carregam um listener dentro deles são remontados corretamente: o clique em View, os
   três botões de diálogo e a leitura de filhos do Firebase.
4. `try`, `switch`, `return` e `continue` escritos em Java viram os blocos equivalentes.

### Eventos dos widgets

1. O evento de clique longo não podia ser criado pelos agentes de jeito nenhum, por uma diferença
   de um espaço no nome interno dele. Agora funciona.
2. As runs em segundo plano ganharam os blocos de BottomNavigationView, TabLayout,
   SwipeRefreshLayout e CardView. Antes elas conseguiam criar o evento do menu inferior e depois
   não tinham bloco nenhum para mexer no widget.

## Outras correções

1. Os planos de tokens do servidor aparecem dentro dos agentes.
2. O seletor de arquivos não respondia quando você escolhia um arquivo só.
3. ZIP que começa com `./` na raiz agora é descompactado normalmente.

# v8.0.0, build 20260901.2020

[Baixar o APK](https://github.com/viniciusdev772/sketchware-ia-releases/releases/download/v8.0.0-build.20260901.2020/app-release.apk)

A maior versão do Sketchware IA até agora. São seis lojas de conteúdo dentro do app, os dois
agentes de IA reunidos em um chat só, a loja de Projetos funcionando pela primeira vez e todo o
sistema de créditos refeito.

## Cinco lojas de conteúdo novas

Agora dá para baixar conteúdo pronto e aplicar no seu projeto. Cada loja fica dentro da tela onde
você já ia usar aquilo, então você não precisa procurar uma tela central de loja.

1. Bibliotecas locais, pelo botão em Gerenciar Bibliotecas Locais.
2. Snippets de lógica, pelo menu do Editor de Lógica.
3. Receitas de IA, pelas opções de envio do chat de IA.
4. Custom Views, pelo menu do Editor de Layout.
5. Temas, ao lado do tema aleatório em Configurações do Projeto.

O que isso muda na prática.

1. Baixar um snippet de lógica não gasta nada da sua cota. Os blocos entram direto no evento que
   você tem aberto, sem nenhuma chamada de IA.
2. Você vê antes de aplicar. Tocar em um Custom View abre uma prévia com o layout montado na hora,
   em uma tela vazia, nunca nas suas views. Só o botão Aplicar mexe no seu projeto.
3. Tocar em uma Receita de IA abre o prompt inteiro para você ler antes. Antes disso a receita ia
   direto para o chat e já gastava cota, sem você ter lido o que ela pedia.
4. Publicar virou um formulário simples em cada loja, no lugar de um campo de JSON. O snippet
   captura sozinho os blocos do evento que você está editando, o Custom View captura a tela e te
   mostra a prévia visual junto do XML, e o tema tem cinco campos de cor com amostra ao vivo.
5. As miniaturas passaram a ser imagens de verdade, renderizadas na hora de publicar. Quando um
   item não tem imagem, aparece um bloco colorido com a inicial do título no lugar do boneco
   genérico do Android.
6. Loja vazia agora te mostra o que fazer, com ícone, explicação e o botão Publicar o primeiro.

## A loja de Projetos funciona pela primeira vez

A aba Store buscava os projetos em um serviço de terceiro que nunca esteve configurado, e o botão
de baixar era um texto fixo dizendo que estava indisponível. Nada ali funcionava de verdade.

1. Agora a loja roda no nosso próprio servidor. Baixar um projeto traz o mesmo arquivo de backup
   que o app já usa em Backup e Restauração, e ele é restaurado como um projeto novo na sua lista.
2. Você pode publicar um projeto seu pelo menu dele. O app empacota igual a um backup, tira as
   telas reais do seu projeto e envia junto, e a primeira captura vira a imagem do card.
3. A tela foi redesenhada. Tem carregando, tem tela vazia, tem erro com botão de tentar de novo, e
   dá para puxar para atualizar. As seções sem nada dentro somem, então o título da seção de
   destaques não fica mais pairando sobre o vazio.
4. A barra de pesquisa era só um enfeite que rolava para fora da tela. Agora ela fica fixa no topo
   e abre a busca de verdade.
5. Dois problemas foram corrigidos em celular real, com MIUI e Android 15. Um deles derrubava o
   download com erro de permissão, e o outro deixava o download terminar sem nunca restaurar o
   projeto.

## Os dois agentes de IA em um chat só

1. Acabou a delegação escondida. Antes o AI Designer repassava a tarefa para o Logic Agent por
   baixo dos panos, sem você saber. Agora o chat tem um seletor de Design ou Lógica, e ao escolher
   Lógica aparece a lista dos eventos da sua tela.
2. Um chip no chat mostra quem vai responder e, no modo Lógica, em qual evento a lógica vai ser
   escrita. Escolher o evento já seleciona o agente, então não dá mais para ficar preso no estado
   de Lógica sem evento, que o botão de enviar recusava.
3. Esse menu virou uma lista de verdade, com ícone em cada linha, um selo dizendo quais eventos já
   estão configurados e destaque no evento escolhido. Ele abre em cima do campo de texto, no lugar
   de cobrir o editor inteiro.
4. Sobrou bastante espaço para a conversa. O seletor saiu de cima da lista de mensagens e as
   explicações viraram dica de toque longo, no lugar de um parágrafo fixo ocupando a tela.
5. O botão Parar agora para de verdade. Antes ele marcava a tarefa como cancelada e mesmo assim
   terminava e aplicava as mudanças no seu projeto.

## Créditos e limites refeitos

1. Não existe mais cota grátis nem recompensa diária. Um código de resgate passou a ser a única
   forma de colocar tokens na conta, e esse saldo não expira e não reinicia.
2. A janela de uso virou um teto de sessão de 5 milhões de tokens, contando tudo que foi gasto
   dentro dela. Ter muito saldo não aumenta esse teto. O saldo é o quanto você tem, o teto é a
   velocidade com que você pode gastar.
3. Agora existem três janelas empilhadas, de sessão, de semana e de mês. Cada uma conta sozinha e
   reinicia no seu próprio horário, então a semana ter acabado não diz nada sobre a sessão.
4. A tela Seus tokens é nova. Ela lista todas as janelas em vigor e marca qual delas está segurando
   você no momento. Isso importa porque zero por janela esgotada volta sozinho no relógio, e zero
   por saldo acabado só um código de resgate resolve.
5. Modelos que custam mais agora avisam antes. O aviso fica embaixo do seletor de modelo, na hora
   em que você escolhe, e não depois que a cobrança já aconteceu.
6. Foi corrigida a linha de cota que mostrava zero restantes sempre que o saldo do seu plano cobria
   a sessão inteira, enquanto a tela de detalhes, a um toque de distância, mostrava milhões
   disponíveis.
7. Foi corrigida também uma contagem dobrada nessa mesma linha, que somava o saldo do plano a um
   total que já incluía esse saldo.

## Outras correções

1. Um snippet colocado como primeiro bloco de um evento vazio era salvo certo, mas sumia da tela
   quando você recarregava o editor. O problema era antigo e também afetava as mudanças aplicadas
   pela IA, o Modo Automático e as execuções em segundo plano.
2. Itens das lojas de bibliotecas, receitas e Custom Views vinham sem identificador e eram
   descartados de todas as listas sem aviso nenhum.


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
