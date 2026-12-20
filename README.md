# Gravidade e eletromagnetismo: compactação e distorção

Dois preprints conceituais, em português, que organizam em parâmetros
adimensionais simples a relação entre gravidade e campos eletromagnéticos,
nos dois sentidos:

| Pergunta | Trabalho | Parâmetro | DOI |
|---|---|---|---|
| Quanto o campo eletromagnético curva o espaço-tempo? (campo → geometria) | [Compactação gravitacional da energia eletromagnética](artigos/compactacao-gravitacional-em.pdf) | $C_{EM} = \dfrac{2G\,U_{EM}}{R\,c^4}$ | [10.5281/zenodo.21731675](https://doi.org/10.5281/zenodo.21731675) |
| Quanto o espaço-tempo curvo altera o campo eletromagnético? (geometria → campo) | [Distorção gravitacional de campos eletromagnéticos](artigos/distorcao-gravitacional-em.pdf) | $D_{EM} = \dfrac{2GM}{R\,c^2}$ | [10.5281/zenodo.21732040](https://doi.org/10.5281/zenodo.21732040) |

Autor: **Victor Augustus Duarte**, licenciado em Física pela Universidade
Cidade de São Paulo.

## Ler no navegador

Os dois artigos também podem ser lidos página por página, sem baixar o PDF,
no [Prisma](https://prisma-v.web.app/artigos/), o site gratuito de estudo do
autor:

- [Compactação gravitacional da energia eletromagnética](https://prisma-v.web.app/artigos/compactacao-gravitacional/)
- [Distorção gravitacional de campos eletromagnéticos](https://prisma-v.web.app/artigos/distorcao-gravitacional/)

Para a base de que os artigos partem (gravitação, eletromagnetismo e
relatividade, com fórmulas explicadas e simulações), veja as
[notas de Física do Prisma](https://prisma-v.web.app/notas/).

## Em linguagem simples

- **Toda energia pesa.** Pela relatividade geral, até a energia guardada num
  campo elétrico ou magnético deforma o espaço e o tempo, como uma massa.
  O primeiro trabalho propõe um número, $C_{EM}$, que diz o quanto um campo
  concentrado numa região de tamanho $R$ chega perto da escala de um buraco
  negro. Perto de 0: a gravidade do campo é desprezível. Perto de 1: já não
  dá para ignorá-la e é preciso resolver as equações completas.
- **O caminho inverso.** Perto de uma massa muito grande, a luz perde energia
  ao subir (fica mais vermelha), faz curva, e campos elétricos e magnéticos
  mudam de forma; se a massa gira, ela "torce" as linhas de campo magnético.
  O segundo trabalho reúne esses efeitos, todos já conhecidos, sob parâmetros
  do mesmo tipo, para comparar "quem afeta quem".

Nenhum dos dois propõe física nova: eles organizam resultados estabelecidos
da teoria de Einstein–Maxwell em parâmetros comparáveis. Cada artigo tem uma
tabela "o que a proposta afirma e o que não afirma".

## Conteúdo do repositório

```
artigos/
  compactacao-gravitacional-em.pdf   preprint de 20/07/2026 (8 p.)
  distorcao-gravitacional-em.pdf     preprint de 31/07/2026 (5 p.)
CITATION.cff                         dados de citação (botão "Cite this repository")
LICENSE                              CC BY 4.0
```

Os PDFs são idênticos aos publicados no Zenodo (mesmo checksum MD5).

## Como citar

Use o DOI de cada trabalho. Os DOIs acima sempre levam à versão mais recente
no Zenodo. Exemplo (ABNT):

> DUARTE, Victor Augustus. **Compactação gravitacional da energia
> eletromagnética**: definição quase-local, limites de escala e formulação em
> simetria esférica. Zenodo, 2026. Preprint. DOI: 10.5281/zenodo.21731675.

> DUARTE, Victor Augustus. **Distorção gravitacional de campos
> eletromagnéticos**: desvio para o vermelho, deflexão e formulação covariante em simetria
> esférica e em rotação. Zenodo, 2026. Preprint. DOI: 10.5281/zenodo.21732040.

## Versões

- **v2 (17/12/2026)**: revisão de linguagem nos dois artigos. Trocas de palavras
  ambíguas ou informais ("marginalmente", "torcida", "ingênuo", "rascunho") e de
  termos em inglês no meio do texto ("sourced", "redshift", "frame-dragging") por
  equivalentes em português. Nenhuma fórmula, resultado ou referência mudou.
- **v1 (01/08/2026)**: publicação original, ainda disponível no histórico de
  versões de cada registro no Zenodo.

## Como contribuir

- Achou um erro, uma referência que falta ou tem uma pergunta? Abra uma
  **issue**.
- O próximo passo apontado nos próprios artigos é aplicar os parâmetros a
  soluções exatas ou numéricas (Reissner–Nordström, universo de Melvin,
  estrelas magnetizadas, Copson–Linet exato). Cálculos e scripts nessa
  direção são bem-vindos por **pull request**.

## Licença

Texto dos artigos sob [Creative Commons Atribuição 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br):
pode copiar, adaptar e redistribuir, inclusive para fins comerciais, desde que
cite o autor e o DOI.
