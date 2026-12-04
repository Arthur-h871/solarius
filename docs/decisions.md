# Solarius — Log de decisões

Fonte da verdade do que está **decidido**, **em aberto** e **descartado**. Lore: `docs/lore/`. Mecânicas: `docs/design/`.
Origem do design de habilidades: Milanote antigo (prints e export `habilidades.docx` de 03/12/2026). Onde este log discordar do Milanote, vale este log.

## Decidido em 03/12/2026

### Produção
- Engine: **Unity**. Nenhum código existe ainda.
- Repositório: GitHub (a criar). Docs e projeto no mesmo repo.
- Ordem: fechar um **núcleo sólido** de design antes de seguir, sem esquecer o que já existe no Milanote.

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
- **Pacto = acordo, e o dono dos acordos maliciosos é Sith.** Sith fez acordos com o rei e com os Umbra; ao ver Lumi indo bem, tentou fazer acordos com ele também. Alguns acordos não eram um aperto de mão, mas o **uso de uma habilidade**. Logo, pactos vêm dos **pergaminhos** (de Sith). Também podem vir de **condenar almas Umbra** e de **lutas específicas**, que Sith coloca de propósito no caminho de Lumi.
- **Graça**: não é vendida pelos Umbra. Vem de **ajudar/salvar determinados Umbra**, que dão uma graça ao serem salvos. Os Illumar não dão pelo único motivo de estarem **mortos**.
- **Não existem Umbra que negociem com Lumi**: todos foram infectados pelo acordo com Sith e viraram as bestas que iniciaram a guerra.
- **Os Umbra não têm moeda de troca e não deveriam ter.** O estilo de vida deles é inspirado no comunismo (sem moeda nem Estado, até certo ponto). Um dos motivos do exílio era ameaçar o sistema econômico que beneficiava o rei, que demonizou o "comunismo" para enaltecer o "capitalismo" (quem controlava a mídia se beneficiava). Giovanna acreditava nesse sistema, e ele funcionou no início da sociedade.
- Ideia (a confirmar): o **castelo** é descoberto tarde e oferece pactos diferentes e/ou mais fortes, para preservar o sentimento de "descobri um lugar que me dá algo foda".

- **Salvar = purificar.** Purificar dá graça (às vezes); condenar dá pacto (às vezes).
- **Comerciantes Illumar continuam vendendo graça por dízimo.**
- **Pactos como contrato**: o jogador assina um pergaminho (de Sith) e paga o preço. Não precisa de comerciante.

### Essência de fé e vida (a testar)
- **Decidido (03/12): essência como sobrevida.** Lumi **mantém a barra de vida**. Se tiver essência de fé, o dano vai primeiro para a essência. As habilidades gastam essência; as mais fortes (pactos) podem gastar vida também. Evita o jogador se matar sem querer ou ficar vulnerável demais.
- **Graça não gasta essência** (só cooldown), para não derrubar o próprio multiplicador.
- **Regeneração estilo Halo**: a essência só volta depois de um tempo sem tomar dano nem gastar. Detalhes em `docs/design/essencia-e-vida.md`.
- Alternativa anterior (guardada): essência como a **única** barra (tomar dano = perder essência). O Arthur lembra de a essência já ter sido a vida do jogador em algum momento.
- É por isso que pacto rende com essência baixa e é perigoso: um erro te deixa com ~10% da vida original, e errar o golpe que ia finalizar custa caro. O risco vem de a vida estar em jogo.
- No Milanote a essência funcionava como a alma de HK (recurso à parte da vida). O Milanote é só registro e será reescrito.
- Consequências a resolver ao fechar o sistema: regeneração de +2/s (incompatível com essência = vida), cura (ex.: retomada), custo de habilidades como dano a si mesmo, cards que citam "vida" e "essência" separadas, pânico em essência baixa.
- Quase nada do Milanote virou código, então reescrever é barato.

### Moedas
- **Dízimo**: nome da moeda antes chamada "oferendas de fé". Mantido.

### Carma e finais
- Rotas, nomes estilizados: **herdeira** (boa), **dúbia** (neutra), **genocida** (ruim).
- **4 finais, 3 rotas.** Na dúbia o jogador escolhe lutar contra Solarius ou pedir perdão.
- **Dúbia, lutar**: dá para vencer Solarius. Ela renasce o jogador incessantemente até ele a derrotar. Ao vencer, Lumi, que ainda tem parte da consciência (só fica totalmente inconsciente na rota genocida), deita ao lado do corpo da mãe, pede desculpas e **nunca mais sai de lá**. **Sith pega o cajado**: o desfecho do mundo é **idêntico ao da genocida**, mas Lumi mantém um pouco de consciência para se culpar pelo resto da eternidade.
- **Imagem final da genocida**: Sith pega o cajado de Solarius e o transforma em uma caneta antes da cena fechar e o jogo acabar.
- **Escolha punir/libertar em todo Umbra**, em quatro degraus: **inimigo comum → minichefe → subchefe → chefe**. Quanto maior o degrau, **mais carma** (positivo ou negativo) e **mais dízimo**, como o dinheiro que cai em jogos de ação.
- Inimigos comuns (também Umbra) **não obrigam** a escolha. Ao morrer, soltam uma **alma**: **atacá-la condena**; **interagir com uma ferramenta específica purifica** (estilo ferrão dos sonhos de HK). Minichefes, subchefes e chefes também podem ser purificados ou condenados.
- Time pequeno que já tem noção do tamanho do projeto: o escopo não é uma preocupação a levantar.
- **O que cada chefe dá é definido só pelo chefe.** Todo chefe, ao ser purificado ou condenado, entrega algo: um item, abre um caminho ou dá uma habilidade, como em qualquer outro jogo. Não há regra geral ligada ao domínio.

### Mapa (em arrumação)
- Estilo Hollow Knight, com densidade de chefes parecida (cerca de 1 a 2 chefes principais por região, mais minichefes).
- O mapa se divide em **duas seções quase iguais**: **Umbra** e **Illumar**, a Umbra **levemente menor**.
- A seção Umbra tem áreas próprias, o equivalente a **4 ou 5 áreas de HK**: em tamanho, algo como Caminho Verde + Jardins da Rainha + Ninho Profundo + Cânion da Névoa.
- **Cada seção tem um chefe principal** (o ancião do domínio dela) **mais subchefes e minichefes**. Ideia que o Arthur gostou: as áreas Umbra seguem a bíblia (as 3 fontes, a cidade, a fonte maior).

### Nomes
- **Devoção**: a energia que os devotos emanam ao crer em Solarius (antes "energia de fé", só um termo de explicação).
- **Essência de fé**: continua.

## Descartado
- **Os pecados**: 3 entidades da versão antiga que trancavam Solarius e protegiam os cristais do feitiço. Com Sith, a "besta que protege" virou "estrategista mentiroso que protege". O trecho do Milanote "boss que não seja maquinário ou pecado" é resquício.
- **Cristais** na barra de vida.
- **Covil periférico** como lugar onde os Umbra vendem pactos (contradiz a origem em Sith e o princípio abaixo).

## Princípios de design (do Arthur)
- Quanto mais antiga a versão do Solarius, menos culpados os Illumar. A versão atual cobre intolerância religiosa, então **a religião Illumar não pode parecer superior em nenhuma hipótese**. Decisões antigas do Milanote passam por esse filtro.
- A moralidade é **individual** (carma de Lumi), não de um povo (quem vende o quê).

## Em aberto

- [ ] **Essência como sobrevida:** os detalhes em aberto estão em `docs/design/essencia-e-vida.md`.
- [ ] **Farm de carma:** o que impede o jogador de matar de novo os mesmos inimigos que renascem e subir o carma sem limite.
- [ ] **Ferramenta de purificar:** quando é obtida, quanto tempo a alma fica no chão, se custa algo ou devolve algo (ideia: devolver essência).
- [ ] **Carma como um número só** (bom − ruim) ou dois contadores, e onde ficam os limites das 3 rotas.
- [ ] **Moedas por escolha:** purificar dá dízimo e condenar dá almas devoradas? (leitura atual, a confirmar)
- [ ] Ordem em que se percorrem as duas seções e o que o carma trava em cada uma.
- [ ] **Recompensas dos chefes:** o que depende da escolha (purificar/condenar) e o que não pode depender (progressão, para não travar nenhuma rota).
- [ ] De onde vem o **dízimo** agora que os Umbra não têm moeda: quem paga, e por que almas Illumar mortas ainda vendem graça.
- [ ] **Regra de "às vezes"**: quais purificações dão graça e quais condenações dão pacto.
- [ ] Papel das **almas devoradas** como moeda (com pactos como contrato) e dos **fragmentos de eco**.
- [ ] Pendências da bíblia (seção Pendências) seguem valendo.
