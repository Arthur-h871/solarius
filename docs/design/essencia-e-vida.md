# Essência de fé e vida (rascunho)

Status: rascunho de 03/12/2026, a partir do Milanote antigo e das decisões em `docs/decisions.md`. Números marcados **(a testar)** vêm do Milanote e não foram validados em jogo.

## Em uma frase
Lumi tem **vida** e **essência de fé**. A essência é uma **sobrevida** (o dano a consome primeiro) e também o recurso que as habilidades gastam. Cada tipo de habilidade se relaciona de um jeito com ela.

## Regras

### Dano
- Dano vai primeiro para a **essência**. Só quando ela acaba (ou passa do que sobra) a **vida** é atingida. Se o excedente do golpe passa para a vida: **(a decidir)**.

### Recuperação (estilo Halo)
- A essência **só regenera depois de alguns segundos sem tomar dano nem gastar essência**, e então volta **+2 por segundo (a testar)**. O tempo de espera: **(a testar)**.
- Passivas podem melhorar a regeneração; habilidades de pacto podem piorá-la.

### Tamanho
- Começa em **0 a 50 (a testar)**; pode crescer com upgrades.

### Estados por nível de essência (a testar)
| Essência | Estado | Efeito |
| --- | --- | --- |
| Acima de 50% | Normal | Sem penalidade. |
| Abaixo de 50% | Pânico 1 | Um pouco mais lento; recebe 110% de dano. |
| Abaixo de 25% | Pânico 2 | Recebe 150% de dano; habilidades demoram +20% para recarregar. |

- Existem habilidades e itens que reduzem os efeitos colaterais do pânico. Eles tornam possível uma **build de essência baixa** (canhão de vidro: mais dano, menos defesa).

## Como cada tipo usa a essência

| Tipo | Custo | Cooldown | Relação com a essência |
| --- | --- | --- | --- |
| **Base** | Pouco ou nenhum | Baixo (menos de 3s) | A magia do dia a dia. Quase não mexe na essência. |
| **Graça** | **Nenhum em essência** (só cooldown) | Médio | Rende mais com essência **alta**, com multiplicadores extras para essência **perfeita**. A build conservadora. |
| **Pacto** | Muito (essência e, nas mais fortes, **vida**) | Alto | Rende mais com essência **baixa**. A build agressiva e arriscada. |

- Graça sem custo de essência evita que usar a habilidade derrube o próprio multiplicador.
- "Essência perfeita" = **(a definir)**: cheia, ou uma faixa acima de um limite (por exemplo, 90%).

## Em aberto
- [ ] O excedente de dano que passa da essência vai para a vida?
- [ ] Tempo de espera da regeneração.
- [ ] Definição de "essência perfeita".
- [ ] O que acontece com a essência quando uma habilidade de pacto gasta vida e essência ao mesmo tempo (ordem).
- [ ] Como a cura de vida funciona (a retomada do Milanote, "ao causar dano recupera vida", continua?).
- [ ] Como o jogador lê duas barras e o estado de pânico na tela (HUD).
- [ ] Números base: tamanho, dano, recargas.
