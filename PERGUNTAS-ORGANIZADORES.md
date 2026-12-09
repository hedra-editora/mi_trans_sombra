# *Os cantos do homem-sombra* — perguntas aos organizadores

Saiu do consolidado de **5 ago. 2026** (`PERGUNTAS-ORGANIZADORES-MI.md`, que reunia os dez livros da coleção por interlocutor), repartido por livro em **30 nov. 2026**. Interlocutor(es): **Patience Epps e Danilo Paiva Ramos**.

Convenção: **[aberto]** = ninguém decidiu; **[aplicado, confirmar]** = entrou no
livro por decisão do Luan e vale confirmar antes de imprimir.

---

*Os cantos do homem-sombra*. As cinco primeiras estão abertas desde 31 jul. e
uma delas trava a capa — o tipógrafo só pode desenhar o glifo depois que a
grafia estiver decidida.

### a) *b’atɨ́b’*: agudo (vocês) ou grave (o dicionário)?  **[aberto]**

O *Dicionário Hup* de Henri Ramirez registra **b’atɨ̀b’** com **grave** (p. 45).
Vocês confirmaram **B’atɨ́b’** com **agudo**, e assim está nas sete ocorrências
do livro. Para *pɨnɨ̀g* o livro e o dicionário coincidem.

**→ Se mudar para grave:** trocar U+0301→U+0300 em `TEXTO.tex` 65, 66, 126, 127,
248, 258, 325 e `FEITO.tex` 9 — **e no glifo novo da capa**.

### b) A capitular da l. 325 perdeu o apóstrofo?  **[aberto]**

`\letra{B}{atɨ́b’}` imprime **Batɨ́b’**, sem o apóstrofo depois do B. As outras
seis ocorrências são **b’atɨ́b’**.

### c) O espaço depois da vogal tonal é intencional?  **[aberto]**

A mesma palavra aparece ora separada, ora junta:

| como está | onde | forma junta existente |
|---|---|---|
| **pɨ́ g** | l. 27, 28, 33, 35, 180 | **pɨ́g** (67, 124), **Pɨ́g** (93) |
| **Bɨ́ g!** | l. 123 | — |
| **tɨ́ h** | l. 128 | **tɨh** (325) |

### d) A distinção agudo/grave antiga era real?  **[aberto]**

Na conversão preservamos o que estava no arquivo: 18 marcas agudas embaixo
viraram **agudo** em cima; as 3 graves viraram **grave** — as três no mesmo
canto, **Dë̀h** e **hõ̀p** (l. 95) e **të̀gët** (l. 180).

### e) *Hupd’äh nɨh Pɨnɨ̀gd’äh* (`FEITO.tex:7`)  **[aberto]**

O grave foi aplicado por ser a mesma raiz de *pɨnɨ̀g*, sem instrução direta.

### f) Os narradores têm dois nomes  **[aberto]**

✓ **Ponciano resolvido em 9/12/2026**, por informação do editor: o nome é **Ponciano Ramos Salustiano**, e entrou em todas as ocorrências (créditos, ficha, rosto, “Como foi feito”, EPUB; agradecimentos do *Hupd’äh*; fonte dos excertos no capítulo de Paiva do *Xamanismos*; publicidade do modelo, do *Alice* e do *Gato preto*). Mário Pires × “Mario Andrade Pires” segue aberto.

| | créditos | "Como foi feito" |
|---|---|---|
| primeiro | "**Mário** Pires" | "senhor **Mario Andrade** Pires" (sem acento) |
| segundo | "Ponciano **Socot**" | "senhor Ponciano **Salustiano Ramos**" |

O acento de *Mário*/*Mario* é divergência simples. **Socot × Salustiano Ramos**
é outra coisa: nome hup ao lado do nome de registro, ou erro?

### g) *Ponciano Salustiano Ramos* aparece também no xamanismos  **[informativo]**

O mesmo senhor assina os cantos citados no capítulo do Danilo em *Xamanismos
ameríndios* (`TEXT0_05-AUDICOES_PAIVA.tex`). Vale alinhar a forma do nome entre
os dois livros.

---

## Nota de método

Nenhuma grafia de língua indígena foi alterada nesta revisão, salvo os dois
casos do *O surgimento da noite* (1.4 d e e) que o Luan mandou corrigir — e
aqueles eram **caracteres inválidos**, um `?` literal e um til descolado, não
escolha ortográfica.

A regra que seguimos está registrada no `REIMPRESSAO-MI.md`: *"não deduza grafia
de língua indígena a partir de frequência no corpus nem de coerência interna;
pergunte ao organizador."* Ela nasceu de dois erros cometidos em julho, no
próprio *Os cantos do homem-sombra*.
