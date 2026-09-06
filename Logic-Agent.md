# Logic Agent

Assistente de IA que edita a lógica em blocos do seu projeto (a parte de "quando o botão for clicado, faz isso") a partir de pedidos em texto.

## O que ele faz

- Cria variáveis, componentes e blocos de evento/ação.
- Aplica as mudanças uma operação por vez, com preview ao vivo no editor.
- Pergunta antes de adivinhar quando o pedido é ambíguo, com opções pra tocar ou campo de texto.
- Escreve vários eventos da mesma tela na mesma conversa, não só o que você abriu. Vale em qualquer
  modo: fora do Modo Automático, tudo o que ele mexeu é gravado junto no seu toque em Aplicar.
- Roda em Modo Automático pra tarefas maiores, continuando sozinho até terminar.
- No Modo Automático, pode pedir ao AI Designer pra criar ou ajustar um widget que falta, sem você
  precisar trocar de tela.
- No Modo de Planejamento, primeiro explora o projeto e mostra um plano pra você aprovar (ou dar
  feedback) antes de aplicar qualquer coisa.

## Escrever em Java, terminar em blocos

Às vezes é mais fácil descrever a lógica como código do que como uma sequência de operações. O
agente aceita isso, e o resultado continua sendo blocos editáveis no editor visual.

- Ele traduz um trecho de Java em blocos. O que não tem bloco correspondente é recusado e
  explicado, nunca enfiado no seu projeto como código cru.
- Ele pode escrever uma Activity inteira e converter o arquivo em blocos em seguida, com a mesma
  conversão usada pelo importador de projetos do Android Studio. Serve pra montar uma tela grande
  de uma vez.
- Ele pode ler de volta o Java que os blocos dele geram, então confere o que realmente vai compilar
  em vez de confiar na memória.
- Pra o que blocos não expressam mesmo (uma classe de apoio, um adaptador, uma View customizada),
  ele escreve um arquivo Java ou Kotlin de verdade no projeto, na mesma árvore que o Gerenciador de
  Java mostra. Esse arquivo entra no APK compilado e na exportação pro Android Studio.

## Componentes e eventos que ele alcança

- Firebase Realtime Database, Firebase Auth e Firebase Storage, com os eventos de conclusão de cada
  um (login, cadastro, escrita, upload, download).
- Anúncios do AdMob, Interstitial e Rewarded, com os eventos de carregamento e de recompensa.
- RequestNetwork, Intent, Dialog, ProgressDialog, Timer, MediaPlayer, arquivos e o resto dos
  componentes seguros.
- Os eventos dos widgets, e não só o clique: `onNavigationItemSelected` do BottomNavigationView,
  os três de TabLayout, os de ViewPager e RecyclerView, `onQueryTextSubmit` do SearchView,
  `onSwipeRefreshLayout`, os do PatternLockView, e o clique longo.

## Limites

- Só usa blocos permitidos (lista de segurança); blocos perigosos (código Java/XML direto, imports customizados etc.) são bloqueados por padrão.
- Java entra no projeto como arquivo, nunca colado dentro de um bloco. Não existe bloco de código
  fonte disponível pra ele.
- Ele só mexe na tela que você abriu. Não alcança outra tela, XML, recursos, dependências nem
  configurações do projeto.
- Uso é limitado pelos tokens resgatados na conta e pelas janelas de sessão, semana e mês.

---
Pra tarefas de layout, veja [[AI-Designer]]. Cota de uso: [[Conta-e-Login]] e [[Planos-e-Ativacao]].
