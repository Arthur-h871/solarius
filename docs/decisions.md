# Solarius — Log de decisões

Fonte da verdade do que está **decidido**, **em aberto** e **descartado**. Lore: `docs/lore/`. Mecânicas: `docs/design/`.
Origem do design de habilidades: Milanote antigo (prints e export `habilidades.docx` de 03/12/2026). Onde este log discordar do Milanote, vale este log.

## Decidido em 03/12/2026 e 04/12/2026

### Produção
- Engine: **Unity**. Nenhum código existe ainda.
- Repositório: https://github.com/Arthur-h871/solarius. Docs e projeto no mesmo repo.
- Ordem: fechar um **núcleo sólido** de design antes de seguir, sem esquecer o que já existe no Milanote.
- Time pequeno que já tem noção do tamanho do projeto: o escopo não é uma preocupação a levantar.

### Lux e domínios
- **Lux** é o nome da magia: a regente da matéria, a força do universo. Deixa de ser nome de tipo de habilidade.
- Três domínios (eixo **categoria**: o que a habilidade faz):
  - **Sintonia** (eco): coordena a relação entre planos. As mais fortes, ligadas ao segundo plano.
  - **Energia** (brasa): movimento da matéria. Ataque e movimentação, magias comuns.
  - **Vitalidade** (raiz): o ser. Passivas e suporte, só para si (jogo singleplayer).
- O mapeamento antigo (brasa = ataque, eco = movimento, raiz = passiva) está desatualizado para energia e sintonia.

### Tipos de habilidade (eixo separado da categoria)
- O **tipo** define custo, poder e forma de conseguir. A **categoria** define função. Os dois eixos são independentes e **ficam**.
- **Pacto**: a versão **corrupta** da magia, não só a arriscada. Custa algo, é muito forte e afeta o resto da gameplay; exige estratégia. Rende com essência **baixa**.
- **Base**: a magia barata e cotidiana. O jogador sofre sem elas.
- **Graça** (antigo tipo "lux"): a magia da **build conservadora**. Rende com essência **alta**, com multiplicadores extras para **essência perfeita**. É o espelho do pacto.

### De onde vem cada coisa
- **Pacto não se compra, se desbloqueia.** O dono dos acordos maliciosos é **Sith**: ao ver Lumi indo bem, passou a oferecer acordos também a ele. Alguns acordos não eram um aperto de mão, mas o **uso de uma habilidade**. Os pactos vêm de **contratos** (pergaminhos de Sith) espalhados pelo mundo, e de **lutas específicas** que Sith coloca no caminho de Lumi.
- **Contratos**: o jogador interage com o contrato, que **explica a habilidade** e **avisa que ele vai ganhar +x carma ruim**. Sith quer ao máximo que o jogador assine: "o que seria mais tentador do que de graça?".
- **Graça**: vem de **purificar/salvar determinados Umbra** (quem entrega é o chefe) e dos **comerciantes Illumar, por dízimo**. Os Illumar não dão graça salvando-os pelo único motivo de estarem **mortos**.
- **Não existem Umbra que negociem com Lumi**: todos foram infectados pelo acordo com Sith e viraram as bestas que iniciaram a guerra.
- **Os Umbra não têm moeda de troca e não deveriam ter.** O estilo de vida deles é inspirado no comunismo (sem moeda nem Estado, até certo ponto). Um dos motivos do exílio era ameaçar o sistema econômico que beneficiava o rei, que demonizou o "comunismo" para enaltecer o "capitalismo". Giovanna acreditava nesse sistema, e ele funcionou no início da sociedade.
- Ideia (a confirmar): o **castelo** é descoberto tarde e oferece pactos diferentes e/ou mais fortes, para preservar o sentimento de "descobri um lugar que me dá algo foda".

### Essência de fé e vida
- **Essência como sobrevida.** Lumi **mantém a barra de vida**. Se tiver essência de fé, o dano vai primeiro para a essência. As habilidades gastam essência; as mais fortes (pactos) podem gastar vida também. Evita o jogador se matar sem querer ou ficar vulnerável demais.
- **Graça não gasta essência** (só cooldown), para não derrubar o próprio multiplicador.
- **Regeneração estilo Halo**: a essência só volta depois de um tempo sem tomar dano nem gastar. Detalhes em `docs/design/essencia-e-vida.md`.
- **Essência é parecida com a alma de HK** (o recurso das magias), mas serve de sobrevida e **vem de matar, não de golpear**: **golpear não dá essência; derrotar um inimigo dá**. Não há motivo narrativo para isso. **Purificar dá bastante; condenar dá pouquíssima.** Além disso, regenera estilo Halo.
- **O combate é focado nas magias**, por isso existem as magias base (gastam pouca ou quase nenhuma essência). Um jogador poderia, em teoria, zerar o jogo sem dar um golpe com a arma.
- **Dízimo aumenta o máximo de essência** que o jogador consegue guardar.
- Alternativa descartada por ora: essência como a única barra (o Arthur lembra de ela já ter sido a vida do jogador).
- No Milanote a essência funcionava como a alma de HK. O Milanote é só registro e será reescrito.

### Carma
- Rotas, nomes estilizados: **herdeira** (boa), **dúbia** (neutra), **genocida** (ruim).
- **A forma convencional de conseguir carma só existe no reino Umbra** (as almas). No reino Illumar os inimigos são **maquinários** (sem alma). **Contratos** não se importam com o lugar onde estão e **só dão carma ruim** (ver "Dois medidores").
- **Escolha punir/libertar em todo Umbra**, em quatro degraus: **inimigo comum → minichefe → subchefe → chefe**. Quanto maior o degrau, **mais carma** (positivo ou negativo) e **mais dízimo**.
- Inimigos comuns (também Umbra) **não obrigam** a escolha. Ao morrer, soltam uma **alma**: **atacá-la condena**; **interagir com a ferramenta de purificar** (estilo ferrão dos sonhos de HK) **purifica**. Minichefes, subchefes e chefes também podem ser purificados ou condenados.
- **A ferramenta é obtida bem no começo**, antes da área Umbra. Antes dela não há o que purificar: só existem maquinários, e **só se purifica alma**, que só sobrou na área Umbra.
- **Misericórdia dá trabalho**: purificar exige uma ação extra, condenar é atacar.
- **Inimigos reaparecem** sempre que o jogador sai e entra de uma área, mas **só dão carma na primeira vez** que aquele inimigo morre. **Só o carma é limitado**: as almas, o dízimo e a essência continuam sendo dados sempre, como a alma e o geo em HK.
- **Purificar**: dá **carma bom**, **dízimo** e **bastante essência**. **Condenar**: dá **carma ruim** e **pouquíssima essência**.

#### Dois medidores de carma
- Dois medidores separados, de **0 a 100**: **carma bom** e **carma ruim**.
- **Um interfere no outro**: **2 pontos de carma ruim anulam 1 de carma bom**, e vice-versa. Ter 50 de cada equivale a ter 25 de cada.
- Se o jogador pegar **todo o carma que o mundo oferece, de forma dividida**, termina com metade de cada barra, o que na prática é quase nada.
- **Graça** rende com **carma bom alto e carma ruim baixo**. **Pacto** é o oposto.
- **Contratos só dão carma ruim.**
- **Requisitos de carma**: alguns contam o valor **bruto**, outros o **relativo** (depois do cancelamento 2 por 1).
- **Reino Umbra não tem moeda**: habilidades de lá **exigem carma bom** para serem desbloqueadas. O dízimo ali é **oferenda** e funciona como **multiplicador do carma bom**: com 20 de carma bom e 100 de dízimo, se 100 de dízimo derem +10%, o jogador pode pegar uma habilidade que pede 22.
- **Reino Illumar**: a habilidade **não pede carma**, só cobra o dízimo.
- **Dízimo cai sempre ao derrotar um chefe Umbra**: purificar dá **mais**, condenar dá **menos**.
- **Dízimo se gasta nos dois reinos, e cada reino vende coisas diferentes.**
  - **Reino Illumar: altares.** O dízimo compra **habilidades**.
  - **Reino Umbra: rodas de oração.** A cultura Umbra não tem altares: eles sentavam em roda, com velas e oferendas, e oravam ali. Lumi deixa o dízimo no **pote de oferendas** e acessa um **painel de trocas**. Como eles não têm moeda, as habilidades de lá **exigem carma bom**, e o dízimo ali é **oferenda** que multiplica o carma bom.
  - **Conforme o jogador purifica almas Umbra, vê cada vez mais almas participando das rodas de oração com ele, e pode interagir com elas.** Elas falam, dão lore, algumas dão itens ou dicas. **A maioria apenas lamenta.**
- **O que cada chefe dá é definido só pelo chefe.** Todo chefe, ao ser purificado ou condenado, entrega algo: um item, abre um caminho ou dá uma habilidade, como em qualquer outro jogo.

### Finais
- **4 finais, 3 rotas.** Na dúbia o jogador escolhe lutar contra Solarius ou pedir perdão.
- **Dúbia, lutar**: dá para vencer Solarius. Ela renasce o jogador incessantemente até ele a derrotar. Ao vencer, Lumi, que ainda tem parte da consciência (só fica totalmente inconsciente na rota genocida), deita ao lado do corpo da mãe, pede desculpas e **nunca mais sai de lá**. **Sith pega o cajado**: o desfecho do mundo é **idêntico ao da genocida**, mas Lumi mantém um pouco de consciência para se culpar pelo resto da eternidade.
- **Imagem final da genocida**: Sith pega o cajado de Solarius e o transforma em uma caneta antes da cena fechar e o jogo acabar.

### Mapa (em arrumação)
- Estilo Hollow Knight, com densidade de chefes parecida (cerca de 1 a 2 chefes principais por região, mais minichefes).
- O mapa se divide em **duas seções quase iguais**: **Umbra** e **Illumar**, a Umbra **levemente menor**.
- A seção Umbra tem áreas próprias, o equivalente a **4 ou 5 áreas de HK**: em tamanho, algo como Caminho Verde + Jardins da Rainha + Ninho Profundo + Cânion da Névoa.
- **Cada seção tem um chefe principal** (o ancião do domínio dela) **mais subchefes e minichefes**. Ideia que o Arthur gostou: as áreas Umbra seguem a bíblia (as 3 fontes, a cidade, a fonte maior).

### Nomes
- **Devoção**: a energia que os devotos emanam ao crer em Solarius (antes "energia de fé", só um termo de explicação).
- **Essência de fé**: continua.
- **Dízimo**: a moeda (antes "oferendas de fé").

## Descartado
- **Os pecados**: 3 entidades da versão antiga que trancavam Solarius e protegiam os cristais do feitiço. Com Sith, a "besta que protege" virou "estrategista mentiroso que protege". O trecho do Milanote "boss que não seja maquinário ou pecado" é resquício.
- **Cristais** na barra de vida.
- **Covil periférico** como lugar onde os Umbra vendem pactos.
- **Almas devoradas** como moeda e condenar como fonte de pacto.

## Princípios de design (do Arthur)
- Quanto mais antiga a versão do Solarius, menos culpados os Illumar. A versão atual cobre intolerância religiosa, então **a religião Illumar não pode parecer superior em nenhuma hipótese**. Decisões antigas do Milanote passam por esse filtro.
- A moralidade é **individual** (carma de Lumi), não de um povo (quem vende o quê).

## Em aberto

- [ ] **Dízimo como multiplicador no Umbra**: o dízimo oferecido é **consumido** ou fica no pote? Há um **teto** para o multiplicador (dízimo é infinito por farm, então sem teto qualquer requisito de carma pode ser comprado)? Vale só para desbloquear, ou também para a força da graça e a rota?
- [ ] **Quais requisitos contam bruto e quais relativo**, e os **limites das 3 rotas** (sobre bruto ou relativo).
- [ ] **Chefes e essência**: golpear não dá essência e matar dá; durante uma luta de chefe só o Halo repõe (o Halo pausa ao gastar ou levar dano). Confirmar que a essência numa luta de chefe é um orçamento fixo.
- [ ] O que o **painel de trocas** das rodas de oração vende além de habilidades.
- [ ] Quanto tempo a alma fica no chão e quanto custa em tempo a purificação.
- [ ] **Essência como sobrevida**: os detalhes em aberto estão em `docs/design/essencia-e-vida.md`.
- [ ] **Recompensas dos chefes**: o que pode depender da escolha e o que não pode (progressão não pode travar nenhuma rota).
- [ ] Ordem em que se percorrem as duas seções.
- [ ] Papel dos **fragmentos de eco** (almas amnésicas).
- [ ] Pendências da bíblia (seção Pendências) seguem valendo. A de "origem da fé durante o jogo" **continua em aberto**: a essência é mecânica, não narrativa. Candidata a resposta: as almas que se juntam às rodas de oração conforme o jogador purifica (mais devoção, janela maior de Solarius).
