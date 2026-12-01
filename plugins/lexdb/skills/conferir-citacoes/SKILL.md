---
name: conferir-citacoes
description: Confira as citações de jurisprudência de uma peça, sentença, parecer ou trecho colado — da própria advogada ou da outra parte — contra os julgados do LexDB, citação por citação. Use quando pedirem para conferir, checar ou validar julgados citados, ou ao revisar uma peça antes de protocolar.
---

# Conferir citações

O trabalho: dizer, para cada julgado citado, se ele está no acervo, se os dados batem e se o trecho entre aspas está no
texto. É o uso na peça da outra parte (o que ela cita existe e diz isso?), na sentença, no modelo antigo do escritório e
na revisão final da própria peça, em que relator e data de julgados parecidos se trocam.

Ferramentas: `catalogo`, `buscar` e `ler` (o prefixo varia por host).
<!-- fatia 4: a ferramenta `conferir` localiza pelo número e responde campo a campo, em lote; este roteiro passa a usá-la. -->

## 1. Extraia as citações

Leia o texto inteiro e liste cada referência a julgado, súmula ou tema, uma por linha, com o que a peça afirma dela:

- tribunal, classe e número (`REsp 1.234.567/SP`, `AC 1001234-56.2021.8.26.0100`), órgão, relator, data;
- o trecho entre aspas, se houver;
- a proposição que a peça apoia nela, em uma linha.

Não corrija nada nesta fase. Citação repetida conta uma vez. Se forem muitas, diga quantas são e comece pelas que
sustentam o pedido principal.

## 2. Localize cada uma

1. `catalogo` com os tribunais citados: se o tribunal ou o período não estão no acervo, a citação fica **fora da
   cobertura**, e isso não diz nada sobre ela.
2. `buscar` no tribunal citado, com termos da ementa que a peça transcreve ou parafraseia (a busca casa em ementa e
   dispositivo, não no número do processo) e `periodo` em volta da data citada. Se houver trecho entre aspas, busque-o
   como `"frase"` curta e distintiva, não a frase inteira.
3. Para cada candidato, `ler` pelo id e compare `metadados` com a citação: número, classe, órgão, relator, data.
   O mesmo número pode ter vários julgados (apelação, embargos, agravo interno): `mesmo_processo` avisa.

Achou quando o número confere. Termo parecido em outro processo não é o julgado citado.

## 3. Confira o conteúdo

Com o julgado achado:

- **Trecho entre aspas**: `ler` com `consulta` do trecho. Está no texto, está com diferenças (mostre a passagem real) ou
  não está no texto que temos. Ignore diferença de acento, caixa, quebra de linha e pontuação; com reticências, confira
  os pedaços.
- **A proposição**: leia ementa e dispositivo e, se preciso, a passagem do voto. O julgado decide o que a peça diz
  que ele decide? Confira se a passagem é fundamento adotado, não alegação de parte, transcrição de outro julgado ou
  voto vencido. Verifique se o resultado foi o mesmo (provido, desprovido, parcialmente).
- **Súmula ou tema**: o acervo ainda não diz a situação de hoje (vigente, cancelado, afetado com suspensão). Leia o
  acórdão que fixou a tese, se estiver no acervo, e diga que a situação precisa ser confirmada na página oficial do
  tribunal.
<!-- fatia 3: `precedentes` dá a situação oficial de súmulas e temas. -->

## 4. Entregue um quadro

Uma linha por citação, nesta ordem de gravidade:

| Situação | Quando |
|---|---|
| **Diverge** | Achou, e um campo, o trecho ou a proposição não bate. Diga o que a peça diz e o que o julgado diz. |
| **Não encontrado no acervo** | Dentro da cobertura, e as buscas não acharam. Diga o que foi tentado. |
| **Fora da cobertura** | Tribunal ou período que o acervo não serve. |
| **Confere** | Número, campos, trecho e proposição batem. |

Para cada uma: a citação como está na peça, o id do LexDB e a `citacao` pronta quando achou, e a correção sugerida
quando divergir.

**Nunca escreva "falso", "inexistente" ou "inventado".** O acervo é de acórdãos colegiados, a partir de certa data em
cada tribunal; o que ele não tem pode existir. Quem conclui sobre a outra parte é a advogada. Na peça própria, proponha
a correção ou a troca por julgado que o acervo confirma.

## Peça própria antes de protocolar

Confira tudo, não por amostra. Depois de corrigir, refaça a linha da citação corrigida. Se o host tiver subagentes,
deixe outra mente conferir a peça sem o raciocínio de quem a escreveu: ela recebe só o texto e devolve as divergências.

## Na entrega

- Comece pelo resumo: quantas conferem, quantas divergem, quantas não foram achadas ou estão fora da cobertura.
- Cada busca conta na cota; `ler` e `catalogo` são livres. Pare de procurar uma citação depois de duas ou três buscas
  bem formuladas e registre "não encontrado".
