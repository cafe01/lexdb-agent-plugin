---
name: preparar-decisao
description: Trabalho do gabinete (juiz, desembargador, assessoria) sobre um processo, com o LexDB — triagem do que vincula e de tema afetado com suspensão, conferência das citações das duas partes, o quadro do que as partes invocaram e a minuta ainda não enfrentou (CPC, art. 489, § 1º, VI) e como decide o órgão que revisa. Use quando o pedido vier do gabinete ou falar em triagem, sobrestamento, minuta de sentença, voto ou decisão. Entrega fatos e quadros; a decisão é do juiz.
---

# Preparar a decisão

O trabalho: dar ao gabinete os fatos que a decisão de um processo precisa enfrentar. Sobrestar, aplicar, distinguir e
superar é juízo de quem decide. Entregue o quadro, nunca a conclusão: nada de "o processo deve ser suspenso", "o
precedente não se aplica" ou "é caso de distinguir".

Ferramentas: `precedentes`, `conferir`, `buscar`, `ler` e `catalogo`. O método de pesquisa é o de
`pesquisar-jurisprudencia` e a conferência de julgado é a de `conferir-citacoes`. Aqui está só o que o gabinete faz a
mais.

## Sigilo do processo

As peças, a minuta e os dados das partes ficam no agente. Ao servidor vão só:

- números de precedente, em `precedentes.itens` (`"Tema 1.289/STJ"`);
- citações estruturadas, em `conferir`: tribunal, número do julgado citado, órgão, relator, datas e o trecho que a
  peça atribui a ele, entre aspas;
- termos de busca jurídicos, escritos como o tribunal escreve.

Nunca vão: a peça ou a minuta, nem trechos delas que não sejam a transcrição atribuída a um julgado; nome, documento
ou qualificação das partes; valores e fatos do caso; o número do processo em julgamento. Diga isso quando o gabinete
perguntar: o servidor registra as chamadas da conta, e é só isso que ele vê.

## (a) Triagem do processo

1. Leia a inicial e a contestação, ou o recurso e as contrarrazões. Anote as questões de direito, o tribunal, o ramo,
   o grau e a fase (se há recurso especial ou extraordinário interposto, por exemplo).
2. Para cada questão, `precedentes` com `texto` nos termos do tribunal e `tribunais` (o do caso, o superior do ramo e
   o STF). Numa chamada à parte, os números que as peças invocam, em `itens`, até 20.
3. Ponha a `questao` (e a delimitação em `detalhes`, quando houver) de cada candidato ao lado da questão do processo.
   Tema com questão vizinha não é o tema do processo; diga o grau de aderência e o porquê.
4. **Suspensão antes de tudo.** Para cada tema com `suspensoes`, compare o fato oficial com o processo:
   - o `ambito` alcança o tribunal do processo?
   - o `alcance`, no texto da fonte, alcança o grau e a fase? "Recursos especiais e agravos em recurso especial" não
     é o mesmo que "em primeiro e segundo graus";
   - `desde` e `ato`; o `fim`, com `origem` e `base`; `mantida_por_ato`. Quando o fim vem da `regra_legal`, mostre a
     regra ao lado da falta de ato, sem dizer se a suspensão acabou.
5. Entregue primeiro os temas com suspensão cujo texto pode alcançar o processo: o `alcance` transcrito, o ato, a
   `url_oficial` e a pergunta ao juiz. Depois, por questão, o que vincula (CPC, art. 927), com a situação e desde
   quando.

## (b) Conferência das duas partes

Uma peça por vez, com o método de `conferir-citacoes`. Extraia tudo o que a peça cita (julgados, súmulas, temas e
trechos entre aspas) e passe por `conferir` em lotes de 20. Súmula e tema vão em `precedente`, com o `trecho` quando a
peça transcreve a tese.

Um relatório por peça, nesta ordem:

1. diverge: campo, trecho ou proposição, com o que a peça diz e o que o acervo ou o cadastro dá;
2. precedente cancelado, revisado, superado ou afetado com suspensão, com a data e o sucessor;
3. não encontrado, com a cobertura do tribunal ou o `cadastro_ate`;
4. confere.

Escreva "diverge" e "não encontrado no acervo", nunca "falso" ou "má-fé": quem qualifica a conduta da parte é o juiz.

## (c) O quadro do art. 489, § 1º, VI

O dispositivo fala em "enunciado de súmula, jurisprudência ou precedente invocado pela parte". O quadro cobre tudo o
que as partes invocaram, não só o precedente qualificado.

1. **A lista.** De (b), cada súmula, tema e julgado comum invocado, com a parte e a proposição que ela tira dele.
2. **Súmula e tema.** `precedentes` em lote: tese ou enunciado, questão, situação e o caso-líder em `processos`. Os
   fundamentos determinantes estão no voto condutor do caso-líder: `ler` pelo `id` com `consulta` nos termos da
   questão; o `ler` confirma o papel em `precedentes`. Sem `id`, o caso-líder não está no acervo: diga isso e indique
   a `url_oficial`.
3. **Julgado comum.** `conferir` o localiza; `ler` dá a ementa, o órgão, as datas e o dispositivo, que diz se decidiu
   o mérito.
4. **A minuta.** Leia-a no agente e marque cada item: enfrenta (cita e dá a razão de seguir ou afastar), só menciona,
   ou não enfrenta.

| Invocado | Por quem | O que a parte tira dele | Tese ou ementa, situação | Fundamento determinante (passagem lida) | Na minuta |
|---|---|---|---|---|---|

O precedente cancelado ou superado também se enfrenta: o fato oficial (data, ato, sucessor) é o material da
superação, e a redação é do juiz.

## (d) Quem revisa

O órgão que julga o recurso contra a decisão (a câmara ou a turma do tribunal, a turma do superior) o gabinete sabe;
se não, pergunte. `buscar` com `limite: 0`, os `tribunais` e `filtros.orgaos` desse órgão e os termos da questão: as
facetas dão a distribuição por ano e por `remissao`. Com `filtros.aplica` (`["Tema 1.289/STJ"]`), os acórdãos do órgão
que citam o precedente. Leia alguns antes de afirmar como o órgão decide: citar não diz se aplicou ou afastou.
Entregue números e duas ou três ementas lidas. Não preveja o resultado do recurso.

## Na entrega

- Abra com a suspensão, se houver; depois, o que mais pesa na decisão.
- Cada fato do cadastro vai com a `url_oficial` e o dia da `fotografia`.
- `precedentes` e `conferir` contam uma consulta por chamada, o lote inteiro; `ler` e `catalogo` são livres.
- Exemplos dos fluxos, com precedentes reais: [references/casos.md](references/casos.md).
