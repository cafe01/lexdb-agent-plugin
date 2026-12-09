---
name: conferir-citacoes
description: Confira as citações de jurisprudência de uma peça, sentença, parecer ou trecho colado — da própria advogada ou da outra parte — contra os julgados do LexDB, citação por citação. Use quando pedirem para conferir, checar ou validar julgados citados, ou ao revisar uma peça antes de protocolar.
---

# Conferir citações

O trabalho: dizer, para cada julgado citado, se ele está no acervo, se os dados batem e se o trecho entre aspas está no
texto. É o uso na peça da outra parte (o que ela cita existe e diz isso?), na sentença, no modelo antigo do escritório e
na revisão final da própria peça, em que relator e data de julgados parecidos se trocam.

Ferramentas: `conferir_citacoes`, `ler_julgado`, `buscar_julgados` e `consultar_catalogo` (o prefixo varia por host).

## 1. Extraia as citações

Leia o texto inteiro e liste cada referência a julgado, súmula ou tema, uma por linha, com o que a peça afirma dela:

- tribunal e número (`REsp 1.234.567/SP`, `AgInt no AREsp 2.004.684/SP`, `AC 1001234-56.2021.8.26.0100`), órgão,
  relator, data de julgamento ou de publicação (diga qual, se a peça disser);
- o trecho entre aspas, se houver;
- a proposição que a peça apoia nela, em uma linha.

Não corrija nada nesta fase. Citação repetida conta uma vez. Se forem muitas, diga quantas são e comece pelas que
sustentam o pedido principal.

## 2. Passe-as por `conferir_citacoes`

Em lotes de até 20, cada citação com os campos que a peça dá: `tribunal`, `processo`, `orgao`, `relator`,
`data_julgamento` ou `data_publicacao`, `trecho`. O incidente ("AgInt no", "EDcl no") não entra no `processo`: o
número localiza o processo, e a data citada escolhe o julgado dentro dele. Data que a peça não diz se é de julgamento
ou de publicação: mande como a mais provável pelo estilo da citação ("j." é julgamento, "DJe" é publicação).
Súmula e tema vão em `precedente` (`"Súmula 603/STJ"`, `"Tema 1.000/STJ"`), com o tribunal no texto e o `trecho` quando a
peça transcreve o enunciado ou a tese.

A resposta, por citação:
- **`achou`** com o `julgado`: cada campo citado volta `confere`, `diverge` (com o valor do acervo) ou
  `nao_verificavel` (o tribunal não serve aquele campo); o trecho volta está no texto, com diferenças (com a passagem
  real) ou não está no texto que temos, e `so_ementa` quando o acervo só tem a ementa.
- **`achou` sem `julgado`**: o processo está no acervo, mas nenhum julgado dele tem o que a peça cita; o campo vem
  `diverge` com os valores dos julgados que existem, e `outros` os lista. Pode ser erro da citação ou um julgado do
  processo que o acervo não tem: leia os `outros` antes de concluir.
- **`ambiguo`**: mais de um julgado do processo serve; `outros` os lista. Leia e escolha pelo que a peça afirma.
- **`nao_encontrado`**: com a cobertura daquele tribunal (o período por julgamento e por publicação) e um `aviso`.
  Se a resposta pedir o tribunal, repita com ele.
- **`fora_da_cobertura`**: a data citada está fora do período que o acervo serve daquele tribunal. Não achar não diz
  nada sobre a citação: classifique como "Fora da cobertura", nunca como suspeita.
- Só o número, sem outro campo, lista os julgados do processo.

Citação sem número, só com trecho: `conferir_citacoes` procura a frase na ementa e no dispositivo do tribunal informado (até
três por chamada). Fora disso, `buscar_julgados` no tribunal citado com termos distintivos da ementa transcrita e
`julgamento {de, ate}` em volta da data. Termo parecido em outro processo não é o julgado citado.

## 3. Confira o conteúdo

`conferir_citacoes` confere o dado e a letra; o sentido é seu. Com o julgado achado, `ler_julgado` pelo id:

- **A proposição**: leia ementa e dispositivo e, se preciso, a passagem do voto. O julgado decide o que a peça diz
  que ele decide? A passagem é fundamento adotado, não alegação de parte, transcrição de outro julgado ou voto
  vencido? O resultado foi o mesmo (provido, desprovido, parcialmente)?
- **O peso**: o tribunal conheceu e decidiu o mérito, ou não conheceu (reexame de prova, falta de
  prequestionamento)? Agravo que não conhece não sustenta a tese, e citá-lo como se sustentasse é divergência.
- **Súmula ou tema**: `conferir_citacoes` diz se existe no cadastro, o enunciado ou a tese, a situação de hoje, a suspensão em
  vigor e se o trecho está no enunciado. A peça que cita como vigente o que está cancelado, revisado ou superado
  diverge; a que cita tema afetado com suspensão leva o fato ao lado. Para a questão e o caso-líder, `consultar_precedentes`.
  `nao_reconhecido` com `sem_tribunal`: repita com o tribunal.

## 4. Entregue um quadro

Uma linha por citação, nesta ordem de gravidade:

| Situação | Quando |
|---|---|
| **Diverge** | Achou, e um campo, o trecho, a proposição ou o peso não bate. Diga o que a peça diz e o que o julgado diz. |
| **Precedente cancelado ou suspenso** | Súmula ou tema que o cadastro dá por cancelado, revisado, superado ou afetado com suspensão, com a data e o sucessor. |
| **Não encontrado no acervo** | Dentro da cobertura, e as buscas não acharam. Diga o que foi tentado. |
| **Fora da cobertura** | Tribunal ou período que o acervo não serve. |
| **Confere** | Número, campos, trecho e proposição batem. |

Para cada uma: a citação como está na peça, o link do LexDB e a `citacao` pronta quando achou, e a correção sugerida
quando divergir.

**Nunca escreva "falso", "inexistente" ou "inventado".** O acervo é de acórdãos colegiados, a partir de certa data em
cada tribunal; o que ele não tem pode existir. Quem conclui sobre a outra parte é a advogada. Na peça própria, proponha
a correção ou a troca por julgado que o acervo confirma.

## Peça própria antes de protocolar

Confira tudo, não por amostra. Depois de corrigir, refaça a linha da citação corrigida. Se o host tiver subagentes,
deixe outra mente conferir a peça sem o raciocínio de quem a escreveu: ela recebe só o texto e devolve as divergências.

## Na entrega

- Na conversa, todo julgado, tema ou súmula do LexDB vai com `([LexDB](link))`, nunca com id; nunca na peça ou na
  minuta. Regra na skill `pesquisar-jurisprudencia`, "Na conversa, a marca do LexDB com link".
- Comece pelo resumo: quantas conferem, quantas divergem, quantas não foram achadas ou estão fora da cobertura.
- Toda chamada conta uma consulta; a que falha não conta. Cada `conferir_citacoes` e cada busca contam na cota, mesmo o lote em que
  nada foi achado. Pare de procurar uma citação depois de duas ou três buscas bem formuladas e registre "não encontrado".
