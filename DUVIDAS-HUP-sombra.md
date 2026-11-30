# *Os cantos do homem-sombra* — pendências para verificar (semana de 3 ago. 2026)

Estado em **31 jul. 2026, fim do dia**: tudo o que dependia só de nós está commitado
(último commit `56c4326`). O miolo segue a regra nova do organizador — tons **em
cima**, empilhados sobre trema/til, **sem ponto no `ɨ` tonal** — conferido contra o
*Dicionário Hup* de Henri Ramirez (`mi_trans_sombra/Dicionario Hup.pdf`).

O que sobrou depende de três pessoas: o **organizador** (perguntas 1–5), o
**tipógrafo** (item 6) e o **Luan** (item 7).

---

## Perguntas ao organizador

### 1. Acento de *b’atɨ́b’*: agudo (você) ou grave (dicionário)?

O dicionário registra a palavra com **grave** (p. 45):

> **b’atɨ̀b’** [empréstimo do tukano] ♦ 1. b’atɨ̀b’ *n. ind.* duende silvestre,
> espírito do morto […] *var.* **b’aktɨ̀b’**.

Você nos confirmou **B’atɨ́b’** com **agudo**, e assim está nas 7 ocorrências do
livro. Para *pɨnɨ̀g* o livro e o dicionário coincidem (grave; o dicionário distingue
**pɨníg** verbo × **pɨnìg** substantivo).

**→ Se mudar para grave:** trocar U+0301→U+0300 nas 7 ocorrências (`TEXTO.tex` 65,
66, 126, 127, 248, 258, 325 e `FEITO.tex` 9) e no futuro glifo da capa.

### 2. Capitular da linha 325: falta o apóstrofo?

`TEXTO.tex:325` abre trecho com `\letra{B}{atɨ́b’}` → imprime **Batɨ́b’**, sem o
apóstrofo depois do B. As outras seis ocorrências são **b’atɨ́b’**.

**→ Se sim:** `\letra{B’}{atɨ́b’}`, como a linha 65.

### 3. Espaço depois da vogal tonal: intencional ou resíduo?

A mesma palavra aparece ora separada, ora junta:

| como está | onde (TEXTO.tex) | forma junta existente |
|---|---|---|
| **pɨ́ g** | 27, 28, 33, 35, 180 | **pɨ́g** (67, 124), **Pɨ́g** (93) |
| **Bɨ́ g!** | 123 (capitular: `\letra{B}{ɨ́ g!}`) | — |
| **tɨ́ h** | 128 | **tɨh** (325) |

> linha 27 — Sã́p nowot **pɨ́ g** · linha 67 — **pɨ́g** tëganah. · linha 128 — mah **tɨ́ h** yamah!

**→ Se resíduo:** fechar os sete espaços.

### 4. Conversão agudo/grave: a distinção antiga era real?

Na conversão preservei o que estava no arquivo: 18 marcas agudas embaixo viraram
**agudo** em cima; as 3 graves embaixo viraram **grave** — todas as três no mesmo
canto: **Dë̀h** e **hõ̀p** (linha 95), **të̀gët** (linha 180).

**→ Se era tudo uma marca só:** dizer qual, e unifico.

### 5. *Hupd’äh nɨh Pɨnɨ̀gd’äh* (`FEITO.tex:7`)

Apliquei o grave por ser a mesma raiz de *pɨnɨ̀g*, sem instrução direta.

**→ Confirmar.**

---

## 6. Tipógrafo: um glifo novo na Formular

As capas (`1-fronte.tex:63` e `3-rosto.tex:45`) ainda imprimem a grafia antiga
`B’atɨ́b’ yám pɨnɪg` (o segundo tom com a marca embaixo, hoje abolida). Falta na
`fonts/Formular-regular-mi.otf` **um único glifo: `ɨ` com grave, sem ponto** — o de
agudo já existe (U+0269, sem ponto, correto) e o U+026A (marca embaixo) ficou
obsoleto. Sugestão: colocar o novo no próprio U+026A ou num codepoint livre; o que
for, me avisar para ajustar as duas linhas.

**→ Quando a fonte chegar:** trocar o caractere final de `pɨnɪg` nas duas linhas,
recompilar, conferir os dois títulos com zoom (já há procedimento nos históricos).
Atenção: só a **regular** tem os glifos especiais.

---

## 7. Luan: o `ɨ̃` sem barra nos três yanomami

Fora deste livro, mas descoberto por causa dele: cantos, passaros e terra imprimem
`ĩ` onde deveria ser `ɨ̃` (centenas de ocorrências; p.ex. “Hĩa” por “Hɨ̃a”, passaros
p. 34). A correção de uma linha por livro foi testada, provada inócua e **revertida
a seu pedido** em 31/07 — decisão editorial em aberto. Detalhes na seção 2b do
`REIMPRESSAO-MI.md`.

---

## Referência rápida

- Fonte da verdade geral: `REIMPRESSAO-MI.md` (nesta pasta).
- Dicionário: `mi_trans_sombra/Dicionario Hup.pdf` — tons só nos **cabeçalhos** das
  entradas; ler as páginas como **imagem** (a extração de texto usa códigos privados
  de fonte). Páginas úteis: 29 (regra geral), 45 (b’atɨ̀b’), 142 (pɨnìg/pɨníg).
- No repositório: os `.tex` usam Unicode canônico `ɨ`+acento; um filtro Lua no
  `LIVRO.tex` compõe o `ɨ` tonal sem ponto na hora de compilar. **Não** converter o
  texto para a forma composta nem remover o filtro ou o `-ccmp`.
