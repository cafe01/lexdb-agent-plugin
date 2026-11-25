---
name: pesquisar-jurisprudencia
description: Pesquise jurisprudência brasileira pelo LexDB para uma questão jurídica ou fundamentação, com catálogo, busca lexical e leitura focada. Use quando as ferramentas MCP do LexDB estiverem disponíveis. A skill não conduz o caso nem redige a peça.
---

# Pesquisar jurisprudência com o LexDB

Use só as ferramentas que o servidor LexDB anunciar: `catalogo`, `buscar`, `ler`, `pesquisa` e `historico`. O prefixo
varia conforme o host. Não invente ferramentas, filtros ou campos.

## 1. Delimite antes de buscar

- Escreva para você a questão, a parte, o tribunal do caso e a data de corte.
- Chame `catalogo` com o recorte uma vez por pesquisa. Ele diz quais tribunais e períodos o acervo cobre, o que
  significa a data em cada base, quais tribunais estão `sem_busca` e se teses e súmulas estão cobertas
  (`precedentes`). Uma busca vazia num tribunal sem cobertura não prova nada.
- Filtros de `buscar` e `catalogo`: `tribunais`, `ramos`, `graus`, `tipos` e `periodo {de, ate}` (AAAA-MM-DD,
  inclusivo). Use os valores que o catálogo mostra. `referencia {base, id_nativo}` localiza um ato exato pelos
  `metadados` de `ler`.

## 2. Busque como o tribunal escreve

- O LexDB busca palavras, não sentidos. Use os termos que a ementa usaria, não a pergunta do cliente:
  - bom: `"plano de saúde" (negativa OR recusa) "home care"`;
  - ruim: uma frase de petição com 12 palavras.
- Todos os termos soltos são exigidos. Também valem `"frase"`, `OR`, `AND`, `-exclusão` e parênteses. Se o E
  achar menos que `limite` documentos, a página se completa com os que casam só parte dos termos: esses itens vêm
  com `relaxado: true` e a resposta traz `relaxada: true` e `total_relaxada`. Trate esses itens como pistas.
- O plural regular casa com o singular (dano/danos, recurso/recursos). Não casam -al/-ais, -el/-éis, -il/-eis,
  quase todo -ão/-ões (ação/ações, decisão/decisões) e palavras curtas (lei/leis): escreva
  `("dano moral" OR "danos morais")`. Sem isso, `total` e facetas subcontam.
- **Leia `total`, `facetas` e `cobertura` antes de paginar.** Elas vêm só na primeira página e contam documentos,
  inclusive ementas de modelo repetidas, refletindo o tamanho do acervo de cada tribunal. Muitos resultados pedem
  frase ou filtro. Poucos pedem menos termos ou `OR`. A faceta por tribunal mostra onde a questão é decidida; vá
  direto a esse tribunal. Na busca relaxada, `facetas_sobre: "relaxada"` avisa que as facetas contam o OU.
- Cada item traz `trecho` (a melhor passagem, termos entre ⟦ ⟧, com o `papel` de onde veio), `casou_em` e o início
  do `dispositivo`. Casar só em `fundamentacao` costuma ser citação incidental. Prefira itens que casam na ementa
  ou no dispositivo. `corpo` é texto não segmentado: confira com `ler`.
- `iguais {n, tribunais}` diz que há pelo menos n outros documentos com a mesma ementa, na vizinhança da página.
  n alto indica ementa de modelo, ou seja, posição repetida do mesmo órgão. Conte isso como **uma** posição, não
  como n precedentes.
- Paginar quase nunca compensa: reformule. Se paginar, envie `proximo_cursor` como `cursor` com os mesmos
  `consulta`, `filtros`, `ordem` e `limite` (padrão 10, até 50). A lista para em 500 resultados.
- `ordem: "data"` nunca relaxa. Sem `consulta`, a busca lista o recorte por data.

## 3. Leia focado e decida

- `ler` sem `partes` traz ementa, dispositivo e o `indice` das partes com o tamanho. Basta para decidir se o
  julgado serve.
- Para conferir um fundamento, use `ler` com `consulta`: devolve até 5 passagens onde os termos aparecem, com
  `papel` e `posicao`. Para ler em volta de uma passagem, use `ler` com `partes` de um só papel e essa `posicao`
  (`janela` padrão de 2000 caracteres).
- Abra `fundamentacao` ou `integra` só quando precisar dos fatos ou da razão de decidir. Se `estado_leitura` vier
  `em_preparacao`, a íntegra ainda não está pronta; não atribua ao julgado o que não leu.
- Antes de usar um julgado, confirme que a passagem é fundamento adotado, e não alegação de parte, transcrição de
  outro julgado ou voto vencido. As ferramentas não marcam voto vencido: confira no contexto da passagem.

## 4. Cite com critério

- **Cite só o que sustenta ou contradiz diretamente a questão do encargo.** Um julgado do mesmo campo que não
  enfrenta a questão não entra, por mais que tenha aparecido.
- Prefira poucos julgados fortes e diferentes entre si (tribunais e graus diferentes, posições opostas) a muitos
  iguais. Para cada ponto central, de dois a quatro bastam. Junte os de ementa igual num só, com a contagem.
- Separe o que foi lido (`ler`) do que só apareceu na busca. Este último não é autoridade conferida.
- Para cada citado, dê tribunal, data e id do LexDB, e diga em uma linha o que ele decide. `ler` traz em
  `metadados` o `id_nativo` e a `url_oficial` quando a fonte dá; não invente endereço, relator ou teor.
- Diga o que o acervo não cobre. Não conclua que algo não existe porque não apareceu.

## 5. Pesquisa, histórico e custo

- Para organizar um trabalho, crie `pesquisa({"acao":"criar","titulo":"..."})` e envie o id no campo `pesquisa` de
  cada `buscar`, inclusive nas páginas por cursor. Retome com `acao` `listar` ou `abrir`. Não crie uma pesquisa para
  cada pergunta.
- Antes de repetir uma busca, consulte `historico` (por `pesquisa`, ou `registro` para a resposta original). Ele não
  reexecuta nem cobra.
- Cada `buscar`, inclusive página por cursor, conta na cota do plano. `ler`, `catalogo`, `pesquisa` e `historico`
  são livres. Ao esgotar a cota, mostre o link de planos recebido e deixe a decisão com o usuário.
- Cada chamada custa contexto. Pare quando a questão estiver sustentada; não busque mais só para acumular citações
  equivalentes.
