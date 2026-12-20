---
name: design-saved-lessons
description: "Use when designing, coding, reviewing or redesigning any UI — web app, mobile app, landing page, dashboard, table, chart or design system. Applies distilled UI/UX, motion, dataviz and anti-generic-AI-look lessons from Thales's saved Design posts."
metadata:
  short-description: UI/UX lessons distilled from saved Design posts
---

# Design — lições dos salvos

Aplique estas lições ao projetar, codar, revisar ou redesenhar interfaces.
Elas foram destiladas dos 33 posts da coleção **Design** dos salvos do
Instagram de @thalescalgarotto (30 com ensinamentos aproveitáveis), mais
1 post de performance de CSS incorporado a pedido dele em 2026-12-20.
O detalhamento por post, com fontes, está em
[references/fontes-e-licoes.md](references/fontes-e-licoes.md) — consulte-o
quando precisar do porquê, de números ou de exemplos de uma regra.

## Fluxo de trabalho

1. **Antes de codar:** identifique a ação principal da tela, o que o usuário
   precisa decidir e o que pode sair. Redesign não é refresh visual: defina
   explicitamente o que fica, o que sai, o que ganha atenção e por quê.
2. **Estrutura antes do acabamento:** comece pelo wireframe em blocos
   (áreas, hierarquia, fluxo) e só depois foto, fonte e cor. Não tente
   decidir tudo ao mesmo tempo.
3. **Especifique comportamentos nominalmente:** IA entrega o genérico se
   você não pedir. Nomeie cada microinteração, estado e transição desejada
   em vez de pedir "uma UI bonita e moderna".
4. **Reaproveite antes de reconstruir:** componentes, ícones, gradientes e
   fluxos de referência prontos sobem o nível e economizam tempo (ver
   "Bibliotecas e recursos"). Case a biblioteca com a stack do projeto,
   adote **uma** linguagem coerente e não misture vários kits na mesma tela.
   Verifique licença, manutenção e peso antes de adicionar dependência.
5. **Revise com o checklist final** desta skill antes de entregar.

## Prioridades do Thales para o site (regras que vencem)

Em 2026-12-20 o Thales apontou cinco posts como os **principais conceitos
de melhoria que ele quer aplicar no site dele**. Quando houver conflito de
prioridade, estas regras vêm antes das demais seções: toda tela nova ou
redesenhada deve ser auditada contra elas, e o que não for aplicado deve
ser justificado (não simplesmente esquecido).

### 1. Microtransições nomeadas, não animação genérica

Fontes: @jorgedaweb, partes 1 e 2
([parte 1](https://www.instagram.com/reel/DhBkty8hMb9/),
[parte 2](https://www.instagram.com/reel/DhEIbF3B7s2/)).
Princípio dos posts: movimento dá vida à tela, o detalhe diferencia o
produto, e **a IA não cria essas transições se você não pedir cada uma
explicitamente**. Portanto: ao implementar ou pedir UI, nomeie a transição
de cada elemento interativo; "adicione animações" não é especificação.

Catálogo obrigatório de referência (escolha pelo gatilho, não decore tudo):

- **Troca de estado/tema:** modo escuro que se espalha a partir do botão;
  toggle elástico que estica; indicador de aba que desliza entre opções;
  blur leve na troca de ícone.
- **Feedback de ação:** check que se desenha; like com preenchimento
  líquido; botão ímã atraído pelo cursor; segurar para confirmar ação
  destrutiva, com progresso visível (nunca clique único para apagar).
- **Números e texto:** contador que gira até o valor final; texto que
  decifra (scramble → texto) em títulos de destaque.
- **Listas e cards:** arrastar que levanta (escala + sombra, lista abre
  espaço); swipe que revela ações; apagar que fecha o buraco animando os
  itens seguintes; pilha de notificações que expande.
- **Mídia e carrosséis:** fotos em leque no hover; carrossel com
  profundidade (laterais menores e borrados, central nítido).
- **Carregamento e progresso:** skeleton/entrada suave em vez de tela
  vazia; botão da ação que vira a barra de progresso; progresso que
  acompanha a rolagem/leitura.
- **Origem espacial:** menu que nasce do botão que o abriu; busca que
  expande suave a partir do ícone.

Regras de aceite: duração < 300 ms com easing (nunca linear); animação
interrompível; respeitar `prefers-reduced-motion` com alternativa sem
movimento; elemento de uso frequente recebe menos animação, não mais;
nenhuma transição pode atrasar a ação principal nem custar conversão.
Se a tela tem elemento interativo sem transição nomeada, isso é pendência,
não detalhe opcional.

### 2. Navegação sem "cara de IA"

Fonte: @oluan.cstr
([reel](https://www.instagram.com/reel/DhF-grStUlc/)).
Anti-padrão: barra inferior genérica com 5 ícones rotulados
(Home/Explore/Add/Alerts/Profile) sem nenhum comportamento — é o visual
que denuncia app/site gerado por IA. A navegação principal deve ter
comportamento desenhado, escolhendo deste repertório o que couber no
contexto (web responsiva ou app):

- barra que encolhe ao rolar para baixo e volta ao rolar para cima,
  devolvendo espaço ao conteúdo;
- barra flutuante em pílula, descolada das bordas, com o marcador
  deslizando até a aba ativa;
- botão central de ação que cresce e expande virando menu de ações, em
  vez de ser só um "adicionar";
- swipe horizontal para trocar de aba/seção;
- ícones animados ao toque, com feedback imediato;
- busca na parte de baixo da tela, na zona do dedão, no mobile;
- menu lateral que empurra a tela (push) mantendo contexto, em vez de só
  sobrepor;
- toque longo numa aba abre atalhos daquela seção;
- título grande que colapsa ao rolar;
- gesto de voltar (swipe back) a partir de qualquer parte da tela.

Regra de aceite: descreva o comportamento da navegação em uma frase por
item escolhido antes de codar. Se a descrição for "barra com ícones",
está genérico demais — volte e escolha comportamentos nomeados.

### 3. Ações de tabela: 3 ícones + 1 menu

Fonte: @reui_io
([reel](https://www.instagram.com/reel/DhHU-yZF1kz/)).
Anti-padrão: muitos botões rotulados em cada linha (no exemplo, 8: ver,
editar, excluir, enviar e-mail, copiar e-mail, exportar, mudar status,
arquivar) — cada rótulo exige leitura, ocupa largura e empurra as outras
colunas para fora da tela. Oito ícones visíveis também são demais.

Regra: visíveis só as **3 ações principais e mais frequentes** da linha,
como ícones familiares reconhecíveis de relance (no exemplo: ver, editar,
excluir); todas as secundárias vão para o menu overflow "…". Todo ícone
com tooltip nomeando a ação no hover — verifique cada tooltip
visualmente. Coluna de ações fixada (pinned) como última coluna, sempre
acessível mesmo com rolagem horizontal. Isso cria hierarquia sem perder
nenhuma ação. Vale para qualquer lista densa com ações por item, não só
tabelas formais.

### 4. Performance de CSS: estilo fora do caminho de renderização

Fonte: @greatfrontend, caso GitHub/Primer
([post](https://www.instagram.com/p/DhA1H5QRW6i/)) — post que estava na
coleção Programação e foi incorporado aqui a pedido do Thales.
CSS-in-JS (ex.: styled-components) gera e injeta estilos em runtime
durante a renderização; com muitos componentes, isso encarece
carregamento, renderização no servidor e atualização de estilos. CSS
Modules mantém o estilo ao lado do componente sem geração em runtime: o
trabalho sai do JavaScript e vai para o CSS entregue. Resultado alegado
pelo post a partir de dados do GitHub: páginas do Primer com CSS Modules
renderizaram no servidor 55% mais rápido e inicializaram componentes 25%
mais rápido que com styled-components; enviar mais CSS deixou a página
mais rápida porque o custo estava no JS durante o render.

Regras de aplicação:

- **Diagnóstico antes de migrar:** faça profiling da página lenta e meça
  quanto do tempo de renderização é estilização; só migre se esse custo
  for relevante. Não troque a estratégia de CSS por moda.
- **Sem vencedor universal:** a escolha depende de quantidade de
  componentes, onde renderiza (servidor/cliente), necessidade de runtime
  (temas dinâmicos) e custo de migração. Conheça as alternativas
  (CSS Modules, BEM, utility-first) e justifique a escolha.
- **Migração segura:** feature flag, testes visuais e rollout gradual
  (time → staff → todos), como no método citado; remover props de estilo
  inline (`sx`) fez parte do ganho relatado.
- Design bonito que renderiza devagar falha na regra: performance de
  estilo é parte do design, e entra na revisão de toda tela pesada em
  componentes.

### Como auditar uma tela contra as prioridades

1. Liste os elementos interativos e a transição nomeada de cada um
   (item 1). Sem nome = pendência.
2. Descreva o comportamento da navegação (item 2). "Barra com ícones" =
   reprova.
3. Conte ações visíveis por linha/item (item 3). Mais de 3 + overflow =
   reprova; confira tooltips e coluna fixada.
4. Meça onde o tempo de renderização vai (item 4). Estilização em
   runtime relevante sem justificativa = pendência.
5. Reporte o que foi aplicado, o que ficou de fora e por quê — nunca
   entregue a tela como pronta escondendo um item não aplicado.

## Leis de UX (aplicar sempre)

- **Fitts:** alvo grande e perto é mais rápido de acertar. Ação principal
  grande, próxima do fluxo do olhar/mão e do dedão no mobile.
- **Hick:** muitas opções = decisão lenta. Reduza escolhas visíveis,
  agrupe e ofereça "ver mais" para o restante.
- **Jakob:** o familiar funciona. Comporte-se como os produtos que o
  usuário já conhece; inovação só onde ela paga o custo de aprendizado.
- **Miller (chunking):** quebre informação em pedaços — telefone como
  (11) 98765-4321, formulários em grupos, horários por período.
- **Tesler:** a complexidade fica com o sistema, não com o usuário
  (digitar o CEP preenche rua e cidade).
- **Postel:** aceite variações de formato na entrada (R$ 1.000 ou R$ 1000)
  e normalize internamente.
- **Weber:** mudanças são percebidas em proporção ao valor original;
  considere isso em preços e ajustes.
- **Doherty:** responda em até **400 ms** para manter o ritmo; se demorar,
  mostre progresso desenhado, não tela vazia.
- **Von Restorff:** o item diferente é o lembrado. Destaque visual é
  escasso: use só no que deve ser notado.
- **Estética-usabilidade:** interface bonita parece mais fácil e gera
  tolerância a problemas. Capricho visual é funcional.
- **Pico-fim:** ficam na memória o melhor momento e o final. Capriche
  nesses dois pontos (confirmação, sucesso, encerramento).
- **Posição serial:** começo e fim de lista são lembrados, o meio some.
  Itens importantes nas pontas (ex.: barra Início … Perfil).
- **Gradiente de meta:** mostre progresso e quanto falta
  ("falta 1 café pro grátis") para acelerar quem está perto da meta.
- **Pareto:** 20% das funções concentram ~80% do uso. Priorize esse núcleo.
- **Occam:** entre soluções equivalentes, a mais simples.
- **Gestalt:** proximidade, semelhança e região comum agrupam (espaçamento
  agrupa sem precisar de caixas); continuidade guia o olho por alinhamentos;
  fechamento permite formas incompletas e ícones mais leves.

## Animação e microinterações

Regras gerais:

- Animação de interface **abaixo de 300 ms**, com easing (acelera no início,
  freia no fim); nunca velocidade linear.
- **Origem do toque:** o que abre cresce a partir do ponto clicado.
- **Stagger:** elementos entram em sequência, não todos ao mesmo tempo.
- **Squash & stretch, antecipação, follow-through, arcos:** peso e vida —
  achata no impacto, pequeno recuo antes do movimento, detalhes param um
  instante depois, trajetórias em curva.
- **Rubber banding:** passar do limite estica e volta com mola.
- **Exagero e ação secundária:** feedback importante maior que o normal;
  detalhe animado reforça a ação principal sem competir com ela.
- **Volume:** profundidade com luz, sombra ou interação no que é chapado.
- **Interrompível:** o usuário cancela/reverte no meio, sem esperar acabar.
- **Frequência de uso:** quanto mais usado o elemento, **menos** animação.
  Animação em ação repetida o tempo todo vira atrito.

Repertório de microtransições (peça pelo nome; IA não faz por padrão):
modo escuro que se espalha a partir do botão; contador que gira até o valor;
texto que decifra (scramble → texto); arrastar que levanta (escala + sombra,
lista abre espaço); fotos em leque no hover; pilha de notificações que
expande; swipe que revela ações; check que se desenha; carrossel com
profundidade (laterais menores e borrados); apagar que fecha o buraco;
toggle elástico; segurar para confirmar ação destrutiva com progresso;
botão ímã atraído pelo cursor; indicador de aba que desliza; skeleton/
entrada suave no loading; botão que vira barra de progresso; menu que nasce
do botão; busca que expande suave; progresso que acompanha a rolagem;
like com preenchimento líquido; blur leve na troca de ícone/estado.

## Navegação e menus

- **Anti-padrão:** barra inferior genérica com 5 ícones rotulados sem
  comportamento — é a "cara de IA". Refinos que tiram essa cara: barra que
  encolhe ao rolar para baixo e volta ao subir; barra flutuante em pílula
  com marcador deslizando; botão central que expande em menu de ações;
  swipe horizontal entre abas; ícones animados ao toque; busca na zona do
  dedão; menu lateral que empurra a tela (push), não só sobrepõe; toque
  longo numa aba abre atalhos; título grande que colapsa ao rolar; swipe
  back de qualquer parte da tela.
- **Menus com submenu (menu-aim):** o mouse anda na diagonal até o submenu
  e cruza outra categoria no caminho. Não use atraso fixo (~0,5 s cobra de
  todo mundo) nem exija caminho em "L". Trace o triângulo invisível da
  posição do cursor aos cantos do submenu: enquanto o mouse se move dentro
  dele, segure o submenu por ~300 ms; saiu do triângulo ou parou, troque na
  hora. Referências: Tognazzini/Apple (1986), Amazon, Radix UI,
  jQuery-menu-aim.

## Tabelas, dashboards e telas operacionais

- **Ações de linha — regra "3 ícones + 1 menu":** muitos botões rotulados
  por linha empurram as colunas para fora da tela. Mantenha visíveis só as
  ~3 ações principais como ícones familiares, o resto num menu overflow
  "…". Todo ícone com tooltip no hover. Coluna de ações fixada (pinned)
  como última coluna.
- **Master-detail sem perder contexto ("Costado"):** selecionar item abre
  detalhe em painel que entra pela direita, lista visível ao lado.
  Navegação por teclado `j`/`k` percorre itens atualizando o detalhe.
- **Tabela personalizável ("Pilar"):** menu de colunas mostrar/ocultar,
  reordenar arrastando o cabeçalho, largura ajustável, fixar colunas
  (pin) e densidade normal/compacta. A tabela se adapta ao usuário.
- **Dashboard personalizável ("Parrilla"):** widgets arrastáveis numa
  grade; vizinhos se afastam com mola abrindo espaço; redimensionar em
  células inteiras da grade (não pixels livres) mantém alinhamento. Área
  principal + barra lateral "Widgets" / "Disposição". Misture KPI grande,
  barras, percentual, heatmap e lista de tarefas.
- **Busca em e-commerce mobile:** campo de busca sempre aberto vence o
  ícone de lupa (análise citada de 100 milhões de sessões: 75% mais chance
  de buscar, de 8 para 14 em cada 100). Quem busca tem maior intenção.
  Placeholder descritivo ("Buscar tênis, marcas, tamanhos"). Exceção:
  catálogo pequeno pode não justificar o espaço — teste A/B no contexto.

## Fluxos, formulários e resiliência

- **Mostre o que a pessoa precisa decidir, não tudo:** agendamento não
  precisa do calendário do mês inteiro; faixa de 7 dias com seleção clara.
  Profissional como linha de destaque (foto grande com respiro, nome,
  especialidade, avaliação, preço), horários agrupados por período
  (manhã/tarde) com ocupados riscados, toggle de modalidade no topo e CTA
  sticky que repete o compromisso ("Agendar 10:30") com preço ao lado.
  Uma ação primária óbvia por tela; botões com pesos diferentes conforme
  importância.
- **Interrupções são o uso real:** ligação no pagamento (não duplicar nem
  perder; mostrar status real ao voltar), bateria acabando (persistir
  rascunho continuamente), trocar de app no upload (continuar/retomar),
  sair para copiar código de autenticação (preservar campo e sessão; ler
  o código automaticamente se possível), tela bloqueando em vídeo (pausar
  e retomar do ponto), biometria falhando (alternativa sem travar),
  economia de energia (degradar sem quebrar), alarme/notificação/overlay
  do sistema (voltar ao mesmo estado), app morto em segundo plano
  (salvar estado para restauração completa) e retorno após dias (sessão
  expirada com caminho claro, preservando contexto). Anti-padrão: só
  funcionar no caminho feliz.

## Detalhes visuais de UI

- **Raio concêntrico:** raio interno = raio externo − padding.
- **Bordas com alfa** (rgba), não hex sólido brigando com o fundo.
- **Cor em OKLCH**, não HSL: luminosidade percebida uniforme entre tons.
  Gradientes também interpolados em OKLCH (evita meio cinza/lavado).
- **Stroke do ícone acompanha o peso da fonte** ao lado.
- **Fade nas bordas** de carrosséis/listas horizontais (máscara com
  gradiente) em vez de corte seco; sinaliza que há mais conteúdo.
- **Dark mode:** sombra some; profundidade com superfícies progressivamente
  mais claras para elementos elevados.
- **`dvh` em vez de `100vh`** no mobile (barras do navegador).
- **`mix-blend-mode: multiply`** integra foto de produto com fundo branco
  ao fundo da página sem recortar.
- **Paleta ousada de 3 cores:** duas que combinam + uma de choque que faz
  notar. Exemplos salvos: `#FC3B7F` + `#FEF1CF` + `#0032A8`;
  `#01BD3E` + `#FDF7E6` + `#E71506`; `#0131CD` + `#FFFFFF` + `#B9FC01`.
  Bege/creme como neutro quente suaviza saturados melhor que branco puro.
  Valide a paleta aplicada em mockup real, não só nos swatches.
- **Tipografia de luxo ("Old Money"):** serifada clássica refinada + sans
  limpa de linhas retas; contraste tradição × modernidade; espaçamentos
  generosos (luxo também é espaço em branco). Repertório citado: Cinzel,
  Baskerville Display, Merriweather, Droid Serif, Great Vibes, Parisienne,
  Sacramento, Allura. Exemplo de par de hotel de luxo: Glamour Absolute +
  Comme.
- **Composição:** proporção áurea/grade de Fibonacci como estrutura
  (alinhar foto, título e blocos; remover a grade e conferir limpo).
  Base monocromática com acentos pequenos e saturados guiando o olhar.
- **Hero dinâmico:** imagem full-bleed; título gigante de ponta a ponta no
  topo, uma palavra por linha, palavras desalinhadas de propósito
  (esquerda/centro/direita); descrição lá embaixo; motion blur no fundo
  com letras nítidas. Manchete pode ser o próprio elemento gráfico.
- **Documente componentes como prancha técnica:** uma página com medidas
  e rótulos de paddings, gaps, raios, camadas e posição no viewport
  (ferramenta citada: `dimensional-drawing`, open source).

## Visualização de dados

Honestidade primeiro — o gráfico sênior não deixa o dado mentir:

- Mostre **base, período e denominador**. Não compare mês parcial com mês
  fechado sem avisar; acumulado que só sobe esconde queda de novos
  (mostre também a série do período); "+300%" sem absolutos engana
  (2 → 8 vendas); compare regiões normalizando pela base (vendas por
  loja); média esconde cauda (mostre distribuição/mediana/percentis);
  círculos escalam pela **área**, não pelo diâmetro — ou prefira barras.
- **Cinza + destaque:** cor só no protagonista, resto em cinza. Rótulo
  direto na ponta da linha, sem legenda distante. Sem zebra nem grade que
  não carrega informação.
- **Título-conclusão**, não título genérico ("O Pix já é mais da metade
  das transações no Brasil"), com subtítulo da métrica. Linha de
  referência no marco relevante (ex.: 50%) e números-chave anotados.
- Técnicas de destaque: pintar o gap até a meta com quanto falta; pintar
  quedas até recuperar o pico com os dias; pintar os poucos itens que
  somam a maior parte com chave e total; linha de corte do mínimo com
  quem ficou abaixo pintado e percentuais por grupo.
- Versão colorida completa para explorar; cinza + destaque anotado para
  apresentar e decidir. Confira dados de mockup (data impossível mina a
  credibilidade).

## Anti-"slop": fugir do visual genérico de IA

- O genérico nasce de componente padrão sem customização + nenhum
  comportamento especificado. Defina caráter (dark refinado, retrô,
  físico, acessível, luxo) e adote uma biblioteca coerente com ele.
- Bibliotecas React animadas citadas: Spell UI (dark refinado), Craftwork
  Components (1.200+), Aceternity UI (tátil), 8bitcn (pixel art retrô),
  Cult UI (estilo shadcn), Smooth UI (microinterações com física), Planes
  (pensada também para agentes), Magic UI (design engineers), Park UI
  (acessível, Ark UI).
- Interfaces de chat/agentes de IA: não reconstruir streaming, tool calls,
  voz e UI generativa do zero. Kits citados: AI Elements (Vercel AI SDK),
  Craftwork AI UI, assistant-ui, HextaUI (shadcn/ui), prompt-kit,
  CopilotKit, NLUX, OpenUI, Chat SDK. Escolha pela stack e pelo bloco
  necessário.
- Sites "3D" virais: geralmente é vídeo dividido em frames avançando com
  o scroll, não 3D real. Ferramentas: 21st.dev (componentes animados, tem
  MCP), GSAP (scroll), Anime.js (grátis, API simples). Animação chamativa
  não pode custar conversão.
- Hero imersivo com IA: Figma (UI/animação) + Midjourney (imagem) +
  Google Flow (vídeo de fundo); mockups desktop/mobile lado a lado, zoom
  em detalhes para vender atmosfera.
- Interface gamificada: menu de jogo em telas sequenciais (principal →
  seleção de profissional/personagem → seleção de serviço) com preview do
  resultado aplicado ao vivo antes de confirmar; ação de negócio como
  item do menu, não escondida. Pipeline citado: Nano Banana Pro, GPTimg2,
  Seedance 2.0, After Effects, Premiere (sound design), Magnific AI.
- Recursos de apoio citados: Realtime Colors (paleta aplicada ao vivo),
  UI Verse (componentes HTML/CSS/Tailwind), Chamjo (fluxos completos de
  apps populares para benchmarking), Grainient Supply (gradientes com
  grão), Lummi AI 3D (ilustração 3D por IA), Phosphor Icons (uma família
  de ícones consistente), Screen Sizes (tamanhos reais de dispositivos).

## Checklist de revisão

Antes de entregar qualquer tela, responda:

0. A tela passa na auditoria das **Prioridades do Thales** (microtransições
   nomeadas, navegação sem cara de IA, 3 ícones + overflow, performance
   de CSS)? O que ficou de fora está justificado?
1. A ação principal é óbvia, grande e está onde a mão/olho espera?
2. Quantas opções competem na tela? Dá para reduzir/agrupar (Hick)?
3. O destaque visual está só no que importa (Von Restorff)?
4. Responde em até 400 ms ou mostra progresso desenhado?
5. Animações < 300 ms, com easing, origem no toque e interrompíveis?
   Elemento de uso frequente está com animação demais?
6. Tabelas: ações de linha ≤ 3 ícones + overflow, tooltips, coluna
   fixada? Usuário controla colunas/densidade se a tabela é operacional?
7. O que acontece se interromper no meio (ligação, bateria, troca de app,
   sessão expirada)? Estado salva e restaura?
8. Raios concêntricos, bordas com alfa, cor em OKLCH, stroke do ícone no
   peso da fonte, dark mode com superfícies em camadas, `dvh` no mobile?
9. Gráficos: base/período/denominador visíveis, título-conclusão, cor só
   no destaque, rótulos diretos, sem truque de escala?
10. Está com "cara de IA"? Qual comportamento/detalhe nomeado falta para
    tirar o genérico — e a animação está custando conversão ou usabilidade?
