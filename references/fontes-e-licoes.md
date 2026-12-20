# Fontes e lições por post

Destilado dos 33 posts da coleção **Design** dos salvos do Instagram de @thalescalgarotto (organizada em 2026-12-20), mais 1 post incorporado a pedido dele (marcado no fim). 
30 posts tinham ensinamentos aproveitáveis; 3 eram só vitrine/meme e estão marcados como tal. 
Resumos com palavras próprias; os links levam aos posts originais.

## @reui_io — Ações em linhas de tabela sem poluir
- Fonte: https://www.instagram.com/reel/DhHU-yZF1kz/
- Ensinamentos:
  - Anti-padrão: colocar muitos botões com rótulo em cada linha (no exemplo, 8: ver, editar, excluir, enviar e-mail, copiar e-mail, exportar, mudar status, arquivar). Cada rótulo exige leitura, ocupa largura e empurra as outras colunas para fora da tela.
  - Regra prática "3 ícones + 1 menu": manter visíveis só as 3 ações principais e mais frequentes da linha; no exemplo, ver, editar e excluir.
  - Trocar o texto dessas ações principais por ícones familiares e reconhecíveis de relance, que ocupam bem menos largura que botões rotulados.
  - Oito ícones visíveis continuam sendo demais: mover as ações secundárias (no exemplo, as outras 5) para um menu overflow "..." (três pontos). Isso cria hierarquia clara sem perder nenhuma ação.
  - Todo ícone precisa de tooltip com o nome da ação no hover, para ninguém precisar adivinhar o significado.
  - Verificação: passar o mouse em cada ícone e confirmar visualmente (ex.: screenshot) que cada tooltip aparece com o nome certo.
  - Fixar a coluna de ações como última coluna da tabela (pinned), para ela ficar sempre acessível mesmo com rolagem horizontal das demais colunas. Referência citada: bloco Customers (data-grid-base-1) do ReUI Pro, em reui.io.

## @oluan.cstr — 10 jeitos de tirar a "cara de IA" da barra de menu do app
- Fonte: https://www.instagram.com/reel/DhF-grStUlc/
- Ensinamentos:
  - Anti-padrão: barra inferior genérica padrão com 5 ícones rotulados (Home, Explore, Add, Alerts, Profile) sem nenhum comportamento ou refinamento — é o visual que denuncia app gerado por IA.
  - Encolher a barra de menu ao rolar a tela para baixo e fazê-la voltar ao rolar para cima, devolvendo espaço ao conteúdo.
  - Usar barra flutuante em formato de pílula (pill), descolada das bordas, com o marcador deslizando até a aba tocada.
  - Botão central que cresce e se expande virando um menu com 4 ações, em vez de ser só um botão de "adicionar".
  - Permitir deslizar para os lados (swipe horizontal) para trocar de aba, sem obrigar o toque no ícone.
  - Animar os ícones ao toque, dando feedback imediato da interação.
  - Colocar a busca na parte de baixo da tela, no alcance do dedão (thumb zone), em vez de no topo.
  - Menu lateral que empurra a tela (push) em vez de apenas sobrepor, mantendo o contexto visual.
  - Toque longo (segurar) numa aba abre atalhos daquela seção.
  - Título grande que encolhe ao rolar a tela (large title colapsável).
  - Gesto de deslizar para voltar (swipe back) a partir de qualquer parte da tela, não só da borda.
  - Ao pedir navegação para uma IA, especificar esses comportamentos nominalmente no prompt; sem pedir, ela entrega a barra genérica.

## @jorgedaweb — 10 microtransições de UI (parte 2)
- Fonte: https://www.instagram.com/reel/DhEIbF3B7s2/
- Ensinamentos:
  - Princípio geral: movimento dá vida à tela e o detalhe é o que diferencia o produto; IA não cria essas transições se você não pedir cada uma explicitamente.
  - Modo escuro que espalha: a troca de tema se expande a partir do botão clicado, como tinta se espalhando, em vez de trocar instantaneamente.
  - Número que gira: contadores animam o valor subindo (ex.: de 1.248 até 12.640) em vez de mostrar o número final estático.
  - Texto que decifra: efeito de caracteres embaralhados que se resolvem até formar o texto final (decode/scramble).
  - Arrastar que levanta: ao arrastar um card para reordenar, ele sobe (escala/elevação), a sombra cresce e a lista abre espaço para ele.
  - Fotos em leque: fotos empilhadas que se abrem em leque ao passar o mouse.
  - Pilha de notificações: notificações agrupadas numa pilha que se abre/expande ao interagir.
  - Arrastar para o lado: swipe lateral revela ações escondidas no item da lista.
  - Certinho que se desenha: o check de confirmação é desenhado com animação de traço, não aparece pronto.
  - Carrossel com profundidade: cards laterais menores e borrados, card central nítido e maior, criando sensação de profundidade.
  - Apagar que fecha: ao excluir um item, a linha some e a lista fecha o buraco animando os itens seguintes para cima.

## @jorgedaweb — 10 microtransições de UI (parte 1)
- Fonte: https://www.instagram.com/reel/DhBkty8hMb9/
- Ensinamentos:
  - Princípio geral: são transições que a IA não faz por padrão; é preciso pedir cada uma pelo nome/comportamento no prompt.
  - Botão de ligar que estica: toggle/switch com deformação elástica ao alternar.
  - Segurar para confirmar: ações destrutivas (ex.: "segure pra apagar") exigem pressionar e segurar, com progresso visível, em vez de um clique único.
  - Botão ímã: botão que é atraído levemente em direção ao cursor quando ele se aproxima.
  - Navbar que desliza: o indicador da aba ativa desliza suavemente entre as opções (ex.: Dia / Semana / Mês / Ano) em vez de pular.
  - Carregamento de conteúdo: estado de loading do conteúdo tratado como transição desenhada (skeleton/entrada suave), não tela vazia ou spinner solto.
  - Botão que vira barra de progresso: o próprio botão da ação se transforma na barra de progresso do carregamento.
  - Menu que nasce de um botão: o menu se expande a partir do botão que o abriu, mantendo a origem visual do clique.
  - Busca que abre suave: campo de busca que se expande animado ao ser acionado.
  - Progresso que acompanha: indicador de progresso que acompanha a rolagem/leitura da página.
  - Coração de líquido: botão de like com preenchimento líquido animado ao favoritar.

## @craftwork.design — 9 kits de UI React para chat e agentes de IA
- Fonte: https://www.instagram.com/p/DhBFyK_iJmq/
- Ensinamentos:
  - Não reconstruir do zero interfaces de chat com streaming, chamadas de ferramenta (tool calls), blocos de voz e UI generativa; usar kits prontos de componentes React.
  - AI Elements: componentes React oficiais para o Vercel AI SDK.
  - Craftwork AI UI: 65+ blocos animados de chat de IA, loaders e prompts.
  - assistant-ui: primitivas React de produção para interfaces de agentes.
  - HextaUI: blocos de chat com streaming, tool calls e voz para shadcn/ui.
  - prompt-kit: blocos básicos para apps de chat e prompt de IA.
  - CopilotKit: copilotos de IA dentro do app e UI generativa para React.
  - NLUX: UI conversacional open-source para qualquer backend de IA.
  - OpenUI: padrão aberto e biblioteca de componentes para UI generativa.
  - Chat SDK: SDK TypeScript unificado para bots e cards de agentes.
  - Critério de escolha: casar o kit com a stack (Vercel AI SDK, shadcn/ui, backend próprio) e com o tipo de bloco necessário (streaming, tool calls, voz, generativo), em vez de misturar vários kits na mesma tela.

## @jorgedaweb — Hero dinâmico em 6 passos
- Fonte: https://www.instagram.com/reel/Dg8i3CMiuM2/
- Ensinamentos:
  - Passo 1: começar com a imagem em tela cheia (full-bleed), ocupando todo o hero.
  - Passo 2: deixar o título gigante, de ponta a ponta da largura, posicionado no topo.
  - Passo 3: jogar a descrição/subtítulo lá para baixo, separando título e texto de apoio nas extremidades verticais.
  - Passo 4: quebrar o título em uma palavra por linha.
  - Passo 5: desalinhar as palavras de propósito — primeira palavra à esquerda, última à direita e a do meio no centro — criando tensão e movimento na composição.
  - Passo 6: aplicar desfoque de movimento (motion blur) na imagem de fundo, mantendo as letras bem nítidas; o contraste entre fundo borrado em movimento e texto afiado é o que dá dinamismo.
  - Anti-padrão: hero estático com imagem contida, título centralizado de tamanho comum e subtítulo colado nele.

## @craftwork.design — 9 bibliotecas de UI "anti-slop"
- Fonte: https://www.instagram.com/p/Dg71a12jQsU/
- Ensinamentos:
  - Para fugir do visual genérico de IA ("slop"), usar bibliotecas de componentes React animados e refinados em vez dos componentes padrão sem customização.
  - Spell UI (spell.sh): componentes refinados com foco em dark mode.
  - Craftwork Components (craftwork.design/components): 1.200+ componentes animados.
  - Aceternity UI (ui.aceternity.com): blocos animados com sensação tátil.
  - 8bitcn (8bitcn.com): componentes retrô em pixel art 8-bit, para identidade visual marcante.
  - Cult UI (cult-ui.com): 150+ componentes animados no estilo shadcn.
  - Smooth UI (smoothui.dev): microinterações guiadas por física (physics-driven).
  - Planes (useplanes.com): 250+ componentes React animados, pensados também para uso por agentes de IA.
  - Magic UI (magicui.design): 150+ componentes animados voltados a design engineers.
  - Park UI (park-ui.com): componentes acessíveis baseados em Ark UI — a opção quando acessibilidade é prioridade.
  - Critério de escolha: definir primeiro o caráter desejado (dark refinado, retrô, físico, acessível) e adotar uma biblioteca coerente com ele, em vez de misturar estilos.

## @talescavalcanti.ia — 19 princípios de UX e animação
- Fonte: https://www.instagram.com/reel/Dg3DnFGOvo9/
- Ensinamentos:
  - Exagero (exaggeration): o feedback importante deve ser maior que o normal para ser percebido.
  - Origem do toque (origin awareness): o elemento que abre deve crescer a partir do ponto onde foi clicado.
  - Stagger: elementos entram um depois do outro em sequência, não todos ao mesmo tempo.
  - Comprimir e esticar (squash and stretch): achatar no impacto e esticar em movimento, dando peso e elasticidade.
  - Efeito elástico (rubber banding): ao passar do limite (ex.: fim da rolagem), estica e volta com efeito de mola.
  - Limiar de Doherty: a resposta do sistema deve vir em menos de 400 ms para manter o usuário engajado.
  - Antecipação (anticipation): um pequeno recuo/preparação antes do movimento principal.
  - Lei de Fitts: alvo maior e mais perto do ponto de partida é mais rápido e fácil de clicar; dimensionar e posicionar alvos importantes de acordo.
  - Entrada e saída suaves (slow in, slow out): animação acelera no início e freia no fim (easing); nunca velocidade constante/linear.
  - Lei de Hick: quanto mais opções apresentadas, mais lenta a decisão; reduzir e agrupar escolhas.
  - Continuidade (follow-through): detalhes e partes secundárias continuam se movendo um instante depois que o elemento principal para.
  - Arcos (arcs): elementos que viajam pela tela devem seguir trajetórias em curva, não linhas retas mecânicas.
  - Efeito Von Restorff: o item diferente dos demais é o que se nota e se lembra; usar destaque visual com parcimônia para o que importa.
  - Tempo (timing): animação de interface deve ficar abaixo de 300 ms.
  - Movimento interrompível (interruptible motion): o usuário precisa conseguir cancelar/reverter no meio da animação, sem esperar ela terminar.
  - Ação secundária (secondary action): um detalhe animado que reforça a ação principal sem competir com ela.
  - Volume (solid drawing): dar profundidade ao que é chapado, com luz, sombra ou interação.
  - Frequência de uso: quanto mais usado é um elemento, menos animação ele deve ter (animação em ação repetida o tempo todo vira atrito).
  - Regra do pico e fim (peak-end rule): a pessoa lembra do melhor momento e do final da experiência; caprichar nesses dois pontos.

## @_produteco — 20 leis de UX
- Fonte: https://www.instagram.com/reel/Dg21m6eNYas/
- Ensinamentos:
  - Lei de Fitts: alvo grande e perto é mais rápido de acertar; botões principais devem ser grandes e próximos do fluxo do olhar/mão.
  - Lei de Hick: muitas opções tornam a decisão mais lenta; reduzir escolhas visíveis e oferecer "ver mais" para o restante.
  - Lei de Jakob: o familiar funciona; usuários esperam que seu site/app se comporte como os outros que já conhecem (ex.: elementos clássicos onde sempre ficam).
  - Lei de Miller: quebrar informação em pedaços (chunking); ex.: telefone exibido como (11) 98765-4321 em vez de 11987654321.
  - Lei de Tesler (conservação da complexidade): a parte difícil fica com o sistema, não com o usuário; ex.: digitar o CEP preenche rua e cidade automaticamente.
  - Lei de Postel: ser tolerante na entrada; aceitar variações de formato do usuário (ex.: R$ 1.000 ou R$ 1000) e normalizar internamente.
  - Lei de Weber: mudanças são percebidas em proporção ao valor original (R$ 1.000 → R$ 1.001 passa despercebido; R$ 2 → R$ 3 parece absurdo); considerar isso em preços e ajustes.
  - Limiar de Doherty: responder em até 400 ms para manter o ritmo da interação.
  - Efeito Von Restorff: o item visualmente diferente é o lembrado; destacar só o que deve ser notado.
  - Efeito estética-usabilidade: interface bonita parece mais fácil de usar e gera mais tolerância a problemas; capricho visual é funcional, não enfeite.
  - Regra do pico-fim: ficam na memória o auge e o final da experiência; projetar bem o melhor momento e o encerramento.
  - Efeito de posição serial: o começo e o fim de uma lista são lembrados, o meio some; colocar itens importantes nas pontas (ex.: numa barra com Início, Busca, Pedidos, Cupons, Perfil).
  - Gradiente de meta: perto da meta, a pessoa acelera; mostrar progresso e o quanto falta (ex.: "falta 1 café pro grátis").
  - Princípio de Pareto: poucas causas geram quase todo o efeito (20% das funções concentram 80% do uso); priorizar esse núcleo.
  - Navalha de Occam: entre soluções que fazem o mesmo, ficar com a mais simples.
  - Gestalt — Proximidade: o que está perto vira grupo; usar espaçamento para agrupar sem precisar de caixas.
  - Gestalt — Semelhança: elementos iguais (cor, forma, tamanho) são lidos como grupo.
  - Gestalt — Região comum: elementos dentro da mesma caixa/fundo são lidos como grupo.
  - Gestalt — Continuidade: o olho segue linhas e alinhamentos; alinhar elementos para guiar a leitura.
  - Gestalt — Fechamento: a mente completa o que falta; formas incompletas ainda são percebidas como inteiras, permitindo ícones e layouts mais leves.

## @okauanbattista — 12 interrupções que quebram o UX do app
- Fonte: https://www.instagram.com/reel/DgpyMT4RFfz/
- Ensinamentos:
  - Princípio: interrupções do celular são inevitáveis no uso real; o app precisa salvar estado e restaurar a experiência, em vez de perder o que o usuário fez. Testar cada cenário abaixo antes de lançar.
  - Ligação no meio do pagamento: não duplicar nem perder a transação; ao voltar, mostrar o status real do pagamento.
  - Bateria acaba enquanto salva: persistir rascunhos continuamente, não só no botão "salvar".
  - Trocar de app durante upload: upload deve continuar/retomar em segundo plano, não travar no meio (ex.: parado em "4 de 12" para sempre).
  - Sair para copiar código de autenticação: ao voltar, o campo e a sessão devem estar como estavam (e idealmente ler o código automaticamente).
  - Tela bloqueia durante vídeo: pausar e retomar do mesmo ponto ao desbloquear.
  - Face ID/biometria falha: oferecer caminho alternativo (senha/PIN) sem travar o usuário.
  - Modo de economia de energia ativado com o app em uso: degradar animações/tarefas pesadas sem quebrar o fluxo.
  - Alarme dispara durante o uso: ao dispensar o alarme, o app volta exatamente ao estado anterior.
  - Abrir a Central de Controle / gestos do sistema: interrupções breves não podem reiniciar telas nem formulários.
  - Notificação aparece sobre um botão importante: não depender de um único ponto tocável sem alternativa; o layout deve tolerar overlays do sistema.
  - App fechado em segundo plano pelo sistema: o sistema pode encerrar cenas suspensas a qualquer momento para recuperar recursos (ciclo de vida do UIKit); salvar estado para restauração completa ao reabrir.
  - Usuário volta depois de 3 dias sem usar: sessão expirada deve ter caminho de retorno claro, preservando contexto e dados já preenchidos.
  - Anti-padrão: assumir uso contínuo e sem interrupções ("vibe code" que só funciona no caminho feliz); tudo que foi editado e se perde numa interrupção é falha de UX.

## @graficao_ — 6 mentiras que gráficos contam em apresentações
- Fonte: https://www.instagram.com/p/DgczJStEe1H/
- Ensinamentos:
  - Princípio: a diferença do slide sênior não é o design, é não deixar o gráfico mentir; sempre mostrar base, período e denominador.
  - Mês pela metade: não comparar período parcial com período fechado sem avisar (ex.: vendas de dezembro "-97%" porque o mês ainda não acabou); rotular dados parciais ou comparar períodos equivalentes.
  - Acumulado que só sobe: gráfico de base acumulada de clientes sempre cresce e esconde a queda de clientes novos; mostrar também a série do período (novos por mês).
  - Percentual de quase nada: "+300%" pode ser sair de 2 para 8 vendas, enquanto outro cresceu muito mais em números absolutos; acompanhar percentuais dos valores absolutos e da base.
  - Região "campeã" que só tem mais loja: comparar totais entre regiões de tamanhos diferentes engana; normalizar pela base (ex.: vendas por loja), o que pode inverter o ranking.
  - Média que esconde: média de entrega de 3 dias pode esconder que 15% esperam 10 dias; mostrar distribuição, mediana e/ou percentis e a cauda, não só a média.
  - Círculo que quadruplica: ao representar valores com círculos, a área cresce com o quadrado do raio; dobrar o valor (R$ 1 mi → R$ 2 mi) desenhando o dobro do diâmetro faz parecer 4x. Escalar pela área, ou preferir barras, cujo comprimento é proporcional ao valor.

## @thgaldino — Barra de busca aberta no mobile
- Fonte: https://www.instagram.com/reel/DgbXhtLB2Nn/
- Ensinamentos:
  - Em e-commerce mobile, prefira campo de busca sempre visível e aberto a apenas um ícone de lupa: em análise de 100 milhões de sessões no celular (Moovweb, via VentureBeat), quem via a barra aberta tinha 75% mais chance de buscar — de 8 para 14 em cada 100 usuários.
  - A barra aberta vence em três frentes: é mais fácil de encontrar, exige 1 passo até digitar (contra 2 da lupa: tocar no ícone e depois digitar) e lembra o usuário de que a busca existe, em vez de sumir no meio dos ícones.
  - Quem busca é o visitante de maior intenção: já sabe o que quer (ex.: "tênis corrida 42"), vai direto ao resultado e ao carrinho. Quem não busca navega por categorias/filtros e tende a se perder no menu.
  - Use placeholder descritivo no campo (ex.: "Buscar tênis, marcas, tamanhos") para sinalizar o que pode ser buscado.
  - Anti-padrão/exceção: não aplique como regra universal. Em loja com poucos produtos, a barra aberta pode só ocupar espaço de tela. Antes de mudar, rode um teste A/B no seu contexto.

## @talescavalcanti.ia — 10 detalhes de UI
- Fonte: https://www.instagram.com/reel/DgapbbLt8qD/
- Ensinamentos:
  - Raio concêntrico: card arredondado dentro de card arredondado — o raio interno é o raio externo menos o padding. Sem essa conta, os cantos ficam visualmente tortos/desalinhados.
  - Bordas com transparência: evite borda em cor hexadecimal sólida, que briga com o fundo; use cor com alfa (rgba) para a borda se misturar com qualquer fundo atrás dela.
  - Paleta em OKLCH: monte escalas de cor em OKLCH em vez de HSL, porque o brilho calculado pelo HSL não corresponde ao brilho percebido pelo olho; OKLCH mantém luminosidade percebida mais uniforme entre tons.
  - Gradiente em OKLCH: interpole gradientes no espaço OKLCH para evitar o meio cinza/lavado típico da interpolação comum; a cor se mantém viva do início ao fim.
  - Traço do ícone no peso da fonte: a espessura do traço (stroke) do ícone deve acompanhar o peso tipográfico ao lado — ícone de traço fininho junto a texto em negrito parece estranho.
  - Máscara com fade em carrossel: em vez de corte seco na borda do carrossel/lista horizontal, aplique máscara com fade (gradiente de transparência) nas extremidades para suavizar e sinalizar que há mais conteúdo.
  - Blur na troca de ícone: durante a transição entre estados/ícones, aplique um leve blur intermediário para a troca parecer mais suave e natural.
  - Profundidade no dark mode: no modo escuro a sombra praticamente desaparece; crie hierarquia/profundidade com superfícies progressivamente mais claras para elementos elevados.
  - `dvh` no mobile: troque `100vh` por `dvh` (dynamic viewport height) para evitar conflito com as barras do navegador móvel (ex.: Safari), que fazem o layout pular ou cortar conteúdo.
  - `mix-blend-mode: multiply` em foto de produto com fundo branco: o branco desaparece e a foto se integra ao fundo da página sem precisar recortar a imagem.

## @falandocomdaniel — Triângulo invisível em menus (menu-aim)
- Fonte: https://www.instagram.com/reel/DgVGg70sfIJ/
- Ensinamentos:
  - Problema: em menu com submenu lateral, o usuário move o mouse na diagonal, em linha reta até o alvo (Lei de Fitts: tempo cresce com distância e diminui com tamanho do alvo, T = a + b·log2(1 + D/W)); no caminho, o cursor cruza outra categoria e o submenu troca no meio do trajeto.
  - Anti-padrão 1 — atraso fixo (hover delay): esperar ~0,5 s antes de trocar evita a troca acidental, mas cobra meio segundo de todo mundo e deixa a navegação lenta.
  - Anti-padrão 2 — exigir "andar no corredor" (mover só na horizontal e depois na vertical): caminho estreito é lento e propenso a erro (Steering Law, Accot & Zhai, 1997: tempo cresce com comprimento/largura do túnel, T = a + b·(A/W)).
  - Solução — triângulo invisível (menu-aim): ao abrir o submenu, trace linhas imaginárias da posição atual do cursor até o canto superior e o canto inferior do submenu, formando um triângulo. Enquanto o mouse se move dentro do triângulo, segure o submenu aberto por ~300 ms, pois ele provavelmente está a caminho dele.
  - Se o cursor sair do triângulo ou parar de se mover, troque de submenu imediatamente, sem atraso para quem está apenas navegando pelas categorias.
  - Implementações/referências: técnica criada por Bruce Tognazzini na Apple em 1986 para os menus hierárquicos do Mac, popularizada pela Amazon, explicada por Ben Kamens em 2013 ("Breaking down Amazon's mega dropdown"); bibliotecas como jQuery-menu-aim e componentes como Radix UI aplicam o padrão. Fontes citadas: NN/g (Timing Guidelines e Steering Law).
  - Princípio geral: bom UX antecipa a intenção e faz o problema desaparecer antes de o usuário percebê-lo.

## @storytellingcomdados — Consertando um gráfico de linhas (caso Pix)
- Fonte: https://www.instagram.com/reel/DgPyETMCLRK/
- Ensinamentos:
  - Rótulo direto na linha: elimine a legenda distante (que faz o olho ir e voltar entre legenda e linhas) e coloque o nome de cada série na ponta da própria linha.
  - Cor só no destaque: em vez de uma cor para cada uma das 6 séries ("caixa de lápis"), pinte apenas a série protagonista (Pix em vermelho) e deixe todas as outras em cinza.
  - Remova ruído de fundo: tire a zebra (faixas alternadas) do fundo e as linhas de grade que não carregam informação.
  - Título que conta a história: troque título genérico/descritivo ("Evolução dos meios de pagamento no Brasil") por título-conclusão ("O Pix já é mais da metade das transações no Brasil"), com subtítulo indicando a métrica (% do número de transações, sem saques).
  - Linha de referência com significado: adicione linha tracejada no marco relevante (50%) para o leitor ver o cruzamento do limiar.
  - Anote os números-chave no gráfico: no exemplo (dados do Banco Central, 2015–2025), Pix chegou a 54% das transações em 2025, contra 15% do cartão de crédito e 11% do débito, em cerca de cinco anos desde o lançamento.
  - Critério de qualidade: gráfico correto e legível não basta; ele precisa contar a conclusão sem dar trabalho ao leitor.

## @so.creation25 — Proporção áurea na composição
- Fonte: https://www.instagram.com/reel/DgK6MtkJgBu/
- Ensinamentos:
  - Use a proporção áurea (grade/espiral de Fibonacci) como estrutura de composição: sobreponha a grade ao canvas e alinhe foto, título e blocos a ela para obter equilíbrio percebido como natural pelo olho.
  - Construa a hierarquia a partir da grade: no pôster de exemplo, a foto em preto e branco ocupa a porção inferior alinhada à espiral, o título grande e pesado ("NEW YORK") domina o topo ocupando toda a largura, e elementos pequenos de apoio vão para os cantos.
  - Contraste pontual de cor: base monocromática (preto/branco) com acentos pequenos e saturados (amarelo em ícone e em caixa de texto, caixa preta com texto amarelo) para guiar o olhar sem competir com o título.
  - Blocos de informação secundária compactos: dados como "EST. 1624" e lista de bairros em caixa pequena no canto; pergunta de destaque em caixa no canto oposto, equilibrando a diagonal da composição.
  - Remova a grade de construção ao final e confira o resultado limpo (inclusive em mockup impresso) antes de fechar.
  - Postura de processo: IA é ferramenta de preenchimento; sensibilidade e critério de composição são o diferencial humano — não aceite layout genérico gerado sem estrutura intencional.

## @storytellingcomdados — Mostrar o que importa: cinza + destaque
- Fonte: https://www.instagram.com/p/DgH3PA0FiGW/
- Ensinamentos:
  - Princípio central: o mesmo gráfico pode só mostrar os números ou mostrar o que importa neles; a diferença é deixar o resto em cinza e usar cor apenas no elemento que deve ser notado.
  - Distância até a meta: pinte o espaço (gap) entre meta e realizado e escreva quanto falta (ex.: −18%), em vez de só plotar as duas séries.
  - Tempo de recuperação: pinte cada queda até a linha voltar ao pico anterior e anote quantos dias levou a recuperação (ex.: 23 dias e 9 dias).
  - Concentração: pinte os poucos itens que somam a maior parte e junte-os com uma chave/colchete com o total (ex.: os 3 maiores itens somam 60% do total).
  - Linha de corte: trace a linha do mínimo aceitável, pinte quem ficou abaixo dela e mostre o percentual de cada grupo (ex.: 8%, 36% e 56%).
  - Escolha a versão pelo uso: gráfico completo e colorido serve para explorar dados; gráfico com cinza + destaque anotado serve para apresentar e decidir. Números do exemplo são ilustrativos; técnica inspirada nos carrosséis de @chartosaur.

## @uiux.subash — Redesign de site SaaS (caso Worktail)
- Fonte: https://www.instagram.com/p/Df4ZZOOmRS5/
- Ensinamentos:
  - Redesign não é só refresh visual: repense hierarquia de conteúdo, layout das seções, apresentação das funcionalidades, navegação e como as partes da experiência se conectam.
  - Critério de decisão em redesign: defina explicitamente o que fica, o que sai, o que ganha mais atenção e por quê — é esse raciocínio que transforma troca de visual em comunicação de produto.
  - Torne as capacidades do produto fáceis de entender sem sobrecarregar o visitante de informação: priorize e sequencie em vez de mostrar tudo de uma vez.
  - O site deve refletir a identidade do produto (no caso, uma plataforma SaaS de RH/HRM) com experiência visual coesa entre seções.
  - Em dashboards, destaque o dado relevante dentro do gráfico (ex.: mês de maio ressaltado com 78% no gráfico de taxa de presença) em vez de tratar todos os pontos igual.
  - Listas de pessoas ganham leitura com avatar/foto e selo (pill) de data colorido, em vez de só texto; o mesmo vale para solicitações pendentes com avatares.
  - Cards de status (ex.: folha de pagamento) funcionam melhor como lista expandida de períodos com mini-gráfico de tendência do que como cards isolados por mês.
  - Confira os dados de mockup antes de publicar (o próprio carrossel exibe uma data impossível, "May 32") — erro em dado fictício mina a credibilidade do redesign.

## @appbrainy — Tela de agendamento de consulta
- Fonte: https://www.instagram.com/p/DfgiNAYlRp2/
- Ensinamentos:
  - Mostre o que a pessoa precisa decidir, não o calendário inteiro: se o usuário precisa de um horário, uma grade de mês completo ocupa o meio da tela à toa; troque por faixa plana de 7 dias com uma data selecionada claramente marcada.
  - Profissional como linha de destaque, não avatarzinho: em vez de foto em círculo de 48 px com currículo em fonte de 9 px, use linha com foto de 96 px (cabeça inteira, com respiro ao redor, sem logo sobre a foto), seguida de nome, especialidade, avaliação e preço da consulta (ex.: US$ 50).
  - Agrupe horários por período: organize os slots em "manhã" e "tarde", em grade de 4 colunas, em vez de 16 chips idênticos soltos; horários ocupados devem aparecer riscados, não simplesmente sumir nem parecer disponíveis.
  - CTA com o compromisso embutido: em vez de três botões iguais em caixa alta (confirmar/adicionar/cancelar com mesmo peso), um botão principal que repete a escolha ("Agendar 10:30") em barra fixa (sticky) com o preço ao lado.
  - Toggle de modalidade no topo (presencial/online) simplifica a navegação e contextualiza as opções seguintes.
  - Alvos de toque maiores e menos densidade de informação reduzem erro em fluxo de agendamento; cada tela deve ter uma ação primária óbvia.

## @jorgedaweb — Paletas ousadas de 3 cores
- Fonte: https://www.instagram.com/reel/DfdNaHTJd7S/
- Ensinamentos:
  - Fórmula de paleta: duas cores que já combinam bem + uma terceira cor de choque que faz o projeto ser notado. O par base dá harmonia; o acento inesperado cria o ponto de atenção.
  - Paleta 1: rosa vibrante #FC3B7F + bege claro #FEF1CF + azul forte #0032A8 (aplicada em site de streetwear).
  - Paleta 2: verde #01BD3E + creme #FDF7E6 + vermelho #E71506 (aplicada com tipografia display grande).
  - Paleta 3: azul #0131CD + branco #FFFFFF + verde neon #B9FC01 — combinação "normal" (azul e branco) ganha vida com o neon como acento.
  - Bege/creme como neutro quente de fundo suaviza cores saturadas melhor que branco puro em paletas ousadas.
  - Valide a paleta aplicada em mockup real (site, tipografia grande, branding), não só nos swatches isolados.

## @moxen.studio — Painel de detalhe ao lado da lista ("Costado")
- Fonte: https://www.instagram.com/reel/DfaV67lhm0n/
- Ensinamentos:
  - Padrão master-detail sem perder contexto: ao selecionar um item da lista/tabela, abra o detalhe em painel que entra pela direita, mantendo a lista visível ao lado, em vez de navegar para outra tela e perder a posição.
  - Navegação por teclado no painel: percorra os itens com `j` (próximo) e `k` (anterior) atualizando o detalhe, sem precisar clicar em cada linha — essencial em telas operacionais (ex.: lista de incidências/tickets).
  - O painel lateral preserva o contexto de comparação: o usuário vê onde está na lista enquanto lê o detalhe, reduzindo idas e voltas.
  - Implementação enxuta em HTML/CSS/JS separados (index.html, costado.css, costado.js), recurso nº 728 da biblioteca do estúdio, código em moxen.cl/recursos.

## @moxen.studio — Tabela personalizável pelo usuário ("Pilar")
- Fonte: https://www.instagram.com/reel/DfZe6zjhuZB/
- Ensinamentos:
  - Dê controle das colunas ao usuário em tabelas densas: menu "Colunas" para mostrar/ocultar cada coluna (ex.: Pedido, Estado, Canal, Região, Produto, Unidades, Importe, Desconto, Fecha).
  - Reordenar por arrastar: permitir arrastar o cabeçalho para mudar a ordem das colunas conforme a prioridade de cada usuário.
  - Largura ajustável: redimensionar colunas arrastando as divisórias do cabeçalho.
  - Fixar colunas (pin): opção de fixar colunas à esquerda/direita para manter identificadores visíveis durante rolagem horizontal.
  - Densidade ajustável: alternar entre densidade normal e compacta para caber mais linhas ou ganhar respiro, conforme o uso.
  - Princípio: tabela operacional deve se adaptar ao fluxo de cada usuário, não o contrário; implementação em HTML/CSS/JS (index.html, pilar.css, pilar.js), recurso nº 877, código em moxen.cl/recursos.

## @theleadgodx — Setup minimalista com dois monitores ultrawide
- Fonte: https://www.instagram.com/reel/Ddm71KVBijA/
- Sem ensinamento aproveitável: só vitrine estética de um setup de mesa, sem regra, passo ou técnica de interface.

## @moxen.studio — Dashboard personalizável "Parrilla" com widgets arrastáveis
- Fonte: https://www.instagram.com/reel/DfYMlgrBQiy/
- Ensinamentos:
  - Deixe cada usuário montar o próprio painel: widgets podem ser arrastados, soltos e reencaixados em posições diferentes de uma grade, em vez de um layout fixo imposto pelo produto.
  - Ao arrastar um widget, os vizinhos se afastam com efeito de mola (spring) para abrir espaço e depois voltam a encajar — o feedback físico mostra onde o item vai cair antes de soltar.
  - O redimensionamento acontece em passos discretos da rejilla (grid), não livremente em pixels: cada widget ocupa um número inteiro de células, o que mantém o alinhamento do painel.
  - Estruture a tela com uma área principal de widgets e uma barra lateral de controles com duas seções: "Widgets" (o que adicionar, ex.: latência, provas/testes, alertas, tarefas, atividade) e "Disposição" (arranjo do layout).
  - Misture tipos de widget no mesmo painel: número grande de KPI (ex.: vendas de hoje, $ 48.920), gráfico de barras (visitas por hora), percentual (conversão de 68%), heatmap de atividade e lista de tarefas.
  - Implementação de referência citada: recurso gratuito "Parrilla" da Moxen (moxen.cl/recursos), em HTML/CSS/JS puro, com arquivos separados `index.html`, `parrilla.css` e `parrilla.js` — ou seja, o comportamento de arrastar/redimensionar pode ser um módulo isolado, reutilizável fora de um framework.

## @radaropensource — Planta técnica de componente de UI no estilo Apple (dimensional-drawing)
- Fonte: https://www.instagram.com/reel/DfAxoRjikCl/
- Ensinamentos:
  - Documente componentes de interface como uma prancha técnica de uma página, no estilo dos manuais dimensionais da Apple: o componente desenhado com medidas e rótulos, não só um print solto.
  - A ficha técnica deve medir e rotular explicitamente: paddings, gaps (espaçamentos), raios de borda (corner radii), camadas (layers) do layout e posicionamento dentro do viewport.
  - Entrada flexível para gerar a spec: apontar um arquivo do código do componente ou enviar um print/screenshot dele.
  - Ferramenta citada: projeto open source `dimensional-drawing` (GitHub, ~807 stars na época do post), que adiciona essa capacidade ao Claude; ele também transforma a folha de especificação final em vídeo animado, útil para apresentar o componente.
  - Ao medir, ignore o texto/conteúdo da tela e foque na geometria (espaçamentos, camadas, bordas arredondadas) — a spec é sobre estrutura, não sobre copy.

## @s._creates — Hero sections: do wireframe em blocos ao layout final
- Fonte: https://www.instagram.com/reel/DbDtc83gKEx/
- Ensinamentos:
  - Comece a hero section como wireframe de blocos simples coloridos (ex.: blocos laranja e verde marcando as áreas) e só depois substitua pelos elementos finais — a composição se resolve antes do acabamento visual.
  - Nos exemplos finais (moda, revista, evento streetwear), a fórmula é: foto de modelo/personagem em destaque ocupando grande parte da hero + manchete tipográfica enorme sobreposta ou ao lado (ex.: título em caixa alta ocupando várias linhas).
  - A manchete pode ser o próprio elemento gráfico principal: frases curtas em letras gigantes, quebradas em linhas, funcionam como imagem da hero mesmo com foto atrás.
  - Anti-padrão implícito: travar na hero por tentar decidir foto, fonte e layout ao mesmo tempo; separar a etapa de blocos (estrutura) da etapa visual destrava o processo.

## @eulucasduty — Sites "3D" virais com vídeo em frames + componentes animados
- Fonte: https://www.instagram.com/reel/Da3I4BIOFvP/
- Ensinamentos:
  - O "3D" dos sites virais geralmente não é 3D de verdade: é um vídeo dividido em vários frames, e esses frames servem como o elemento 3D da página (ex.: avançando conforme o scroll).
  - Receita: fundo/animação em vídeo + componentes de animação prontos, em vez de construir tudo do zero.
  - Ferramentas citadas, em ordem de preferência do autor:
    - **21st.dev** (tem MCP): biblioteca de componentes de site animado prontos (backgrounds, sidebars etc.); é a que ele mais usa porque, na avaliação dele, as outras prejudicam a conversão das landing pages.
    - **GSAP** (gsap.com, tem API): biblioteca JavaScript de animações e templates, indicada para animações baseadas em scroll.
    - **Anime.js** (tem API): motor de animações vetoriais, totalmente gratuito, com API mais simples e mais fácil de aprender que a do GSAP; faz praticamente o mesmo papel.
  - Critério de escolha: animação chamativa não pode custar conversão — prefira a biblioteca/componentes que mantêm a landing page vendendo, não só impressionando.
  - Para agentes de código: bibliotecas com API/MCP (GSAP, Anime.js, 21st.dev) permitem que a IA busque e monte os componentes animados em vez de inventar a animação do zero.

## @ae.visual.kevin — Menu de videogame como interface (barbearia gamificada com IA)
- Fonte: https://www.instagram.com/reel/DaLOqDGBu4N/
- Ensinamentos:
  - Estruture uma interface de serviço como menu de jogo em telas sequenciais: menu principal → seleção de personagem/profissional → seleção de item/serviço, com o destaque (highlight) percorrendo os itens.
  - Menu principal de exemplo, com ações nomeadas como comandos de jogo: "START CUT", "CONTINUE", "BOOK APPOINTMENT", "UPGRADES", "GALLERY", "QUIT" — a ação principal de negócio (agendar) entra como item do menu, não escondida.
  - Tela de seleção de profissional ("BARBER SELECT") lista os nomes em coluna, como seleção de personagem; tela de seleção de serviço ("HAIRCUT SELECT") mostra o resultado aplicado ao vivo no cliente conforme o item muda (ex.: low taper, mid fade, textured crop, modern mullet), ou seja: preview do resultado antes de confirmar.
  - Pipeline de produção citado: planejar os enquadramentos (shots) antes; gerar/transformar imagens com Nano Banana Pro e GPTimg2; animar a imagem estática em loop de menu com Seedance 2.0; editar no After Effects e fazer o sound design no Premiere Pro; tudo orquestrado via Magnific AI.
  - Para ir além da tela de loading/menu estático, inclua "gameplay": a interface precisa reagir e mostrar consequência da escolha, não só exibir opções.
  - Mostre o processo em painéis lado a lado (foto real → imagem gerada → resultado final) para o cliente/usuário entender a transformação.

## @danielsnows — Hero de hotel de luxo com Figma + Midjourney + Google Flow
- Fonte: https://www.instagram.com/p/DZ6EoA4EdBj/
- Ensinamentos:
  - Stack de produção da hero: Figma para UI e animações, Midjourney para geração das imagens, Google Flow para gerar o vídeo de fundo.
  - Combine imagem estática gerada por IA com vídeo de fundo gerado por IA na mesma hero para dar movimento sem filmagem real.
  - Tipografia citada no conceito: Glamour Absolute e Comme — par de fontes display elegante para marca de luxo/hospitalidade.
  - Manchete curta e aspiracional como elemento central (conceito "arte de escapar" para resort costeiro), apoiada por subtexto de luxo/horizonte; blocos secundários repetem a promessa em caixa alta.
  - Apresente o conceito em mockups desktop e mobile lado a lado, e faça zoom em detalhes (janelas em arco, piscina infinita) para vender a atmosfera antes dos detalhes funcionais.
  - Estética de referência para luxo costeiro: tons quentes e suaves, luz de pôr do sol, muito respiro — a paleta vende o posicionamento premium.

## @samanastudios — Site imersivo de agência "web design em 2026"
- Fonte: https://www.instagram.com/reel/DYkQiVMtpuz/
- Sem ensinamento aproveitável: vitrine promocional de site de agência (dark mode, partículas, tipografia grande) sem método, regra ou passo reproduzível.

## @uiux_sumeet — Meme designer x programador e autopromoção
- Fonte: https://www.instagram.com/reel/DTVi_SUifOO/
- Sem ensinamento aproveitável: meme e anúncio dos próprios serviços; as qualidades citadas (rápido, responsivo, focado em conversão) são genéricas, sem técnica concreta.

## @kacio.filipe — 7 sites para parecer designer sênior
- Fonte: https://www.instagram.com/p/DLawSBmv4jF/
- Ensinamentos:
  - **Realtime Colors**: visualize a paleta de cores aplicada numa interface de verdade, ao vivo, antes de fechar as cores — testar cor em contexto, não em swatches isolados.
  - **UI Verse**: biblioteca open source de componentes animados em HTML/CSS/Tailwind prontos para copiar, em vez de animar cada elemento do zero.
  - **Chamjo**: navegue pelos fluxos completos de usuário de apps populares (ex.: Duolingo) para benchmarking funcional — estudar o fluxo inteiro de um app referência antes de desenhar o seu.
  - **Grainient Supply**: gradientes com textura de grão (grainy gradients) prontos, para fundos com acabamento premium sem montar o efeito manualmente.
  - **Lummi AI 3D**: geração de ilustrações 3D com aparência profissional por IA, sem modelar em 3D.
  - **Phosphor Icons**: conjunto de ícones consistente e personalizável — usar uma única família de ícones com peso/estilo ajustável mantém a interface coesa.
  - **Screen Sizes**: dimensões de telas de dispositivos para projetar interfaces responsivas com os tamanhos reais dos aparelhos.
  - Princípio geral: suba o nível do design e ganhe tempo nas tarefas operacionais apoiando-se em recursos prontos (componentes, ícones, gradientes, referências de fluxo) em vez de produzir tudo manualmente.

## @victorfortunatoo_ — Pares de fontes "Old Money" para percepção de luxo
- Fonte: https://www.instagram.com/reel/DKKUbQGxPA8/
- Ensinamentos:
  - O par de fontes certo eleva instantaneamente a percepção de luxo da marca; quando "nenhuma fonte fica boa", o problema costuma ser a combinação, não a fonte isolada.
  - Fórmula do par "Old Money": uma serifada clássica de traços refinados + uma sans-serif limpa de linhas retas. O contraste equilibra tradição e modernidade e transmite sofisticação sem esforço.
  - Mantenha espaçamentos generosos (letter-spacing e respiro entre elementos) para dar ar às letras e garantir leitura fluida — luxo também é espaço em branco.
  - Fontes mostradas na lista do post como repertório desse estilo: Great Vibes, Baskerville Display, Cinzel, Parisienne, Droid Serif, Merriweather, Sacramento e Allura (serifadas clássicas e scripts elegantes para títulos/assinaturas).
  - Anti-padrão: apertar o espaçamento ou misturar fontes do mesmo caráter sem contraste; sem contraste tradição × modernidade, o efeito premium some.

## @greatfrontend — GitHub: sair do CSS-in-JS para CSS Modules (incorporado a pedido do Thales)
- Fonte: https://www.instagram.com/p/DhA1H5QRW6i/
- Nota: este post estava na coleção Programação; entrou nesta skill em 2026-12-20 porque o Thales o apontou como um dos principais conceitos de melhoria para o site dele.
- Ensinamentos:
  - CSS-in-JS (ex.: styled-components) gera e injeta estilos em runtime durante a renderização; com muitos componentes, isso encarece carregamento, renderização no servidor e atualização de estilos. Vantagens que ele dava: suporte a TypeScript e estilos colocados junto ao componente.
  - CSS Modules mantém o estilo ao lado do componente, mas sem geração em runtime: o trabalho de estilização sai do JavaScript e vai para o CSS entregue.
  - Resultado alegado pelo post a partir de dados do GitHub: nas páginas do Primer, CSS Modules renderizaram no servidor 55% mais rápido e inicializaram componentes 25% mais rápido que styled-components; ganhos adicionais vieram de remover props `sx`. Enviar mais CSS deixou a página mais rápida porque o custo estava no JS durante o render.
  - Diagnóstico antes de migrar: faça profiling da página lenta e meça quanto do tempo de renderização é estilização; só migre se esse custo for relevante.
  - Método de migração citado: feature flag, testes visuais e rollout gradual (time → staff → todos); no caso relatado, rodízio de 8 engenheiros ao longo de 6 meses.
  - Não há vencedor universal: a escolha entre CSS Modules e CSS-in-JS depende de quantidade de componentes, onde renderiza (servidor/cliente), necessidade de runtime (temas dinâmicos etc.) e custo de migração. Alternativas a conhecer: BEM e utility-first.
