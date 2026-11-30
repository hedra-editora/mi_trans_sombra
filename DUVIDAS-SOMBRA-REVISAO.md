# *Os cantos do homem-sombra* (mi_trans_sombra) — revisão de fechamento

**Estado em 5 ago. 2026:** nove emendas aplicadas e **staged** (só os `.tex`; o
commit é do Luan). Compila igual ao `HEAD` — 48 pp, zero `Missing character`,
os mesmos 13 overfull/underfull.

Este documento cobre **só a revisão de texto**. As pendências antigas do sombra
— o glifo `ɨ` com grave na Formular, que trava a capa, e as perguntas de
ortografia hup ao organizador — continuam onde estavam, em
**`DUVIDAS-HUP-sombra.md`**. Nada aqui as toca.

**A pendência 1b do `REIMPRESSAO-MI.md` está fechada:** os créditos do sombra
saíram da forma antiga e agora batem com os outros nove.

---

## 1. Emendas aplicadas (staged)

### O atrasado de 03/08 (pendência 1b)

| # | Onde | O quê |
|---|------|-------|
| 1.1 | `2-creditos.tex:12` | coedição "{Suzana Salama}" → "{Suzana Salama **e Ana Laura Appy**}" |
| 1.2 | `2-creditos.tex:13` | assistência "{Paulo Henrique Pompermaier e **Ana Laura Appy**}" → "{… e **Luan Maitan**}" |

Com isso os **dez** livros da coleção passam a ter os mesmos créditos.

### Concordância e regência

| # | Onde | Antes → depois |
|---|------|----------------|
| 1.3 | `NOTA.tex:5` | "acampam à beira **do** igarapés" → "à beira **dos** igarapés" |
| 1.4 | `TEXTO.tex:118` | o "Canto **do** cutia" → o "Canto **da** cutia". *Cutia* é feminino, e o glossário do próprio livro traz o verbete; os outros três títulos da mesma lista ("Canto grande", "Canto do Umari", "Canto da gente-sombra") estão certos |
| 1.5 | `GLOSSARIO.tex` | "cujo **o** nome científico é" → "**cujo** nome científico é". O *cujo* já traz o artigo dentro |
| 1.6 | `NOTA.tex:5` | "como a *gente-sombra*, *gente-onça* e **a** *gente-árvore*" → artigo também antes de *gente-onça* |

### Aritmética do alfabeto hup

| # | Onde | O quê |
|---|------|-------|
| 1.7 | `HUP.tex:11-13` | "Ramirez propõe que o alfabeto hup tem **25 letras** […] **Entre elas**, dezesseis são consoantes, nove são vogais **e onze são consoantes laringalizadas**" → "…dezesseis são consoantes **e** nove são vogais. **Há ainda** onze consoantes laringalizadas: …" |

Conferi a conta: as 25 letras listadas se dividem mesmo em **16 consoantes**
(b, ç, d, g, h, j, k, m, n, p, r, s, t, w, y e a oclusão glotal) e **9 vogais**
(a, ä, e, ë, i, ɨ, o, ö, u). Os onze laringalizados (b', d', r'…) **não estão
entre as 25** — são dígrafos com apóstrofo. Do jeito que estava, o "entre elas"
somava 36 letras num alfabeto de 25.

### Nomenclatura e marcação

| # | Onde | Antes → depois |
|---|------|----------------|
| 1.8 | `NOTA.tex:20` | "aprendam a ler e escrever na **língua hupd’äh**" → "na **língua hup**". As outras cinco ocorrências do livro dizem "língua hup"; *Hupd’äh* é o povo |
| 1.9 | `TEXTO.tex:119` | o "Canto do **Umarí**" → "**Umari**", como no verbete do glossário |
| 1.10 | `PRETAS.tex:3` | "Universidade do Texas `\textsc{(ut)}`" → "`(\textsc{ut})`". Os parênteses estavam **dentro** do versalete; nas duas siglas seguintes da mesma página ("(Unifal--\textsc{mg})", "(\textsc{pgta}--Hup)") estão fora |
| 1.11 | `GLOSSARIO.tex` | "`\textit{Poraqueira sp}`" → "`\textit{Poraqueira}` sp." — em nome científico, o "sp." fica no redondo e leva ponto |

---

## 2. Decisões pendentes

### 2a. Os dois narradores têm nomes diferentes nos créditos e no "Como foi feito"

| | créditos (`2-creditos.tex:8`) | `FEITO.tex` |
|---|---|---|
| primeiro narrador | "**Mário** Pires" | "senhor **Mario Andrade** Pires" (sem acento) |
| segundo narrador | "Ponciano **Socot**" | "senhor Ponciano **Salustiano Ramos**" |

O acento de *Mário*/*Mario* é divergência simples. Já **Socot** × **Salustiano
Ramos** é outra coisa: ou é nome hup ao lado do nome de registro, ou um dos dois
está errado. Não mexi — é nome de pessoa e depende do Danilo Paiva Ramos ou da
Patience Epps.

### 2b. `NOTA.tex:3` — números

"moravam de **15 a 50** pessoas nas aldeias […] podem abrigar até **200**
pessoas". Pela norma da casa (por extenso até dezenove, mais dezenas e centenas
redondas) seria "de quinze a cinquenta" e "até duzentas". Mas são faixas
comparativas, em que os algarismos ajudam a leitura, e a própria norma admite
"grafia alternada quando conveniente". Não mexi; decidir.

Na mesma linha: "A população total **é cerca de** 1 500 pessoas" — a forma
cuidada é "é **de** cerca de".

### 2c. `NOTA.tex:13` — "Desde 2001, os professores Hupd’äh **começaram**"

*Desde* pede duração; com o pretérito perfeito pontual soa truncado. Ou "**A
partir de** 2001, começaram", ou "Desde 2001, os professores **participam**".

### 2d. `TEXTO.tex:48` — "encontraram **com** seres da gente-sombra"

A `NOTA.tex:5`, falando da mesma coisa, usa o verbo transitivo ("os Hupd’äh
**encontrem** outros tipos de gente"). Aqui entrou a regência oral.

### 2e. `PRETAS.tex:5` — "Unifal**--**\textsc{mg}" e "\textsc{pgta}**--**Hup"

Meia-risca em sigla composta, onde o esperado é hífen. Aparece em vários livros
da coleção (`\textsc{cesta}--\textsc{usp}` no atanasio, "hupd’äh--português" na
`NOTA.tex:22` deste), então é escolha que atravessa a coleção — não mexi em
nenhuma.

---

## 3. O que **não** foi tocado, de propósito

- **O glifo `ɨ` com grave na Formular** e o título das capas
  (`1-fronte.tex:63`, `3-rosto.tex:45`). Continua travado no tipógrafo. Ver
  `DUVIDAS-HUP-sombra.md`, pendência 1.
- **Os sete espaços soltos depois da vogal acentuada** no `TEXTO.tex` — `pɨ́ g`
  (l. 27, 28, 33, 35, 180), `Bɨ́ g!` (l. 123), `tɨ́ h` (l. 128). São a pergunta 3
  do `DUVIDAS-HUP-sombra.md`, aberta com o organizador.
- **`FEITO.tex:7` — `Hupd’äh nɨh Pɨnɨ̀gd’äh`**, com o grave aplicado por analogia
  com *pɨnɨ̀g* e não por instrução direta. Também aguarda o organizador.
- **A capitular `\letra{B’}{atɨ́b’}`** e todas as demais questões de tom.
- **O filtro Lua do `LIVRO.tex`** (`process_input_buffer`) e o
  `RawFeature={-ccmp}`. Não remover nem converter os `.tex` para a forma
  composta.

---

## 4. Falsos alarmes — não "corrija"

- **`HUP.tex:3` — `adotou"-se`**. O `"-` é o atalho de hifenização do babel, não
  aspas soltas. Imprime "adotou-se".
- **As páginas pretas do `TEXTO.tex:5-42`** (`\pagecolor{black}` +
  `\color{white}`) são o desenho dos dois cantos de abertura.
- **`TEXTO.tex:280` — "Esse foi o primeiro homem hup"** — anafórico e correto.
- **A quarta capa e o resumo do `TEXTO.tex:48`** dizem a mesma coisa com
  palavras diferentes; é assim de propósito, um é orelha e o outro é abertura.
- **Os quatro títulos de canto** em português (l. 118-119) batem com os quatro em
  hup (l. 126-127).
- **ISBN 978-65-89705-73-4** — dígito verificador confere.
