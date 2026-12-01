---
name: pesquisar-jurisprudencia
description: Pesquise jurisprudência brasileira pelo LexDB para uma questão jurídica ou uma fundamentação, com catálogo, busca lexical e leitura focada, e entregue uma nota de pesquisa conferida. Use quando as ferramentas MCP do LexDB estiverem disponíveis. Para o caso, a peça e as citações de um texto há skills próprias (entender-caso, produzir-peca, conferir-citacoes).
---

# Pesquisar jurisprudência com o LexDB

Ferramentas: `catalogo`, `buscar` e `ler` (o prefixo varia por host). Não invente ferramenta, filtro ou campo.

## O método

1. **Delimite e escolha os tribunais.** Escreva para você a questão, a parte, o tribunal do caso e a data de corte.
   Chame `catalogo` uma vez por pesquisa: sem filtro dá uma linha por tribunal com o `ramo` (`data`: `j` julgamento,
   `p` publicação, `j87` misto); com `tribunais`, o recorte servido e os campos que a fonte dá. Tribunal fora do
   acervo não se prova por busca vazia.
   `buscar` exige `filtros.tribunais`, e não há busca no acervo inteiro. Escolha antes de buscar:
   - o tribunal do caso;
   - os superiores do ramo: STJ na justiça estadual e na federal, TST no trabalho, TSE no eleitoral, STM no militar;
   - o STF.

   Para ver como decidem outros tribunais do mesmo ramo, nomeie-os também (os TJs, os TRFs ou os TRTs, pelo `ramo` do
   `catalogo`). Cada tribunal a mais custa tempo; o ramo inteiro só quando a questão pede o panorama.
2. **Comece pelo vinculante.** Busque súmula, tema repetitivo, repercussão geral, IRDR ou IAC sobre a questão no
   tribunal superior competente, nomeado em `tribunais` (`"Tema 1234"`, `"recurso repetitivo"`, `"repercussão geral"`, `súmula`), e leia o
   acórdão que fixa a tese. O acervo não diz a situação de hoje do precedente (cancelado, revisto, afetado com
   suspensão): diga isso ao usuário e indique a página oficial do tribunal para confirmar.
   <!-- fatia 3: este passo passa a usar a ferramenta de precedentes (tese, situação, afetação, suspensão). -->
3. **Veja a distribuição antes de ler.** `buscar` com `limite: 0` devolve só `facetas` (total, tribunal, ano, tipo);
   `facetas: true` traz a distribuição junto com os itens. Elas contam documentos com todos os termos. Vá ao
   tribunal do caso e, nos itens, ao órgão que vai julgar (`orgao`, onde a fonte dá).
   <!-- fatia 4: filtros e facetas de órgão, classe e relator. -->
4. **Escreva como o tribunal escreve** (abaixo).
5. **Leia focado** e confirme que a passagem é fundamento adotado (abaixo).
6. **Procure o contrário, de propósito.** Uma busca com os termos da tese oposta (`-` para tirar o que polui), no
   mesmo tribunal e no superior. Divergência entre órgãos é informação, não ruído.
7. **Confira cada citação antes de entregar**: `ler` pelo id e `ler` com `consulta` do trecho citado. Confira
   tribunal, órgão, classe, número, relator e data contra `metadados`; use a `citacao` pronta. Citação que não nasceu
   no LexDB (peça alheia, modelo antigo, memória do modelo) se confere com `conferir-citacoes`. Se não achar, diga
   "não encontrado no acervo" e a cobertura daquele tribunal, nunca "inexistente".
   <!-- fatia 4: este passo passa a usar a ferramenta de conferência por número e trecho. -->
8. **Cite poucos, fortes e diferentes entre si**: de dois a quatro por ponto central, de órgãos, graus ou posições
   diferentes. Itens com `iguais` alto são ementa de modelo: uma posição só, com a contagem.
9. **Saiba o que vincula quem** (abaixo).
10. **Pare quando a questão estiver sustentada.** Mais buscas por citações equivalentes custam cota e contexto.

## As duas variantes

- **Advogado.** A tese vem antes. A pesquisa a sustenta ou a contradiz; o contrário encontrado no passo 6 é o que a
  outra parte vai citar, e a peça precisa responder a ele ou distingui-lo.
- **Juiz e assessoria.** O vinculante e a suspensão são o primeiro passo, antes de qualquer acórdão: processo afetado
  com suspensão não se julga. A distribuição do tribunal e do órgão serve à fundamentação: ao invocar precedente,
  mostre que o caso se ajusta a ele; ao afastar, mostre a distinção ou a superação (CPC, art. 489, § 1º, V e VI).

## Escreva como o tribunal escreve

- A busca é lexical: palavras, não sentidos. Use os termos da ementa, não a pergunta do cliente.
  Bom: `"plano de saúde" (negativa OR recusa) "home care"`. Ruim: uma frase de petição com doze palavras.
- Termos soltos são todos exigidos. `"frase"` exige a sequência; `OR`, `AND`, `-exclusão` e parênteses valem.
- Se o E achar pouco, a página se completa com itens que casam parte dos termos e vem `relaxada`: são pistas, não
  resultado. `ordem: "data"` nunca relaxa.
- Singular e plural irregulares não se juntam: `("dano moral" OR "danos morais")`,
  `(decisão OR decisões)`.
- Muitos resultados pedem frase, menos tribunais ou filtro (`graus`, `tipos`, `periodo {de, ate}`). Poucos pedem
  menos termos, `OR` ou mais tribunais do ramo. `ramos` não é filtro de `buscar`: o ramo serve para escolher as siglas. Paginar (`proximo_cursor`, até 500) quase nunca compensa: reformule.
- Casar só em `voto` ou `corpo` (`casou_em`) costuma ser citação incidental; prefira o que casa na ementa ou no
  dispositivo.

## Leia focado

- `ler` sem `partes` traz ementa, dispositivo e o índice das `secoes` com o tamanho. Basta para decidir se serve.
- `ler` com `consulta` devolve até cinco passagens, cada uma com `papel` e `posicao`. Para ler em volta, `ler` com
  `posicao` (e `janela`, padrão 2000). `partes` (`relatorio`, `voto`, `voto_vencido`, `integra`…) só quando precisar dos
  fatos ou da razão de decidir; texto longo vem em `pagina`.
- Fundamento adotado não é alegação de parte, transcrição de outro julgado nem voto vencido. O papel `voto_vencido`
  só aparece onde o texto foi segmentado; em `outro` ou `corpo`, confira pelo contexto.

## O que vincula quem

- Vinculam todos os juízes e tribunais: súmula vinculante e controle concentrado do STF; tese de repercussão geral,
  de recurso repetitivo do STJ ou do TST, de IAC e de IRDR (CPC, art. 927, I a III); a do IRDR, no território do
  tribunal que a fixou.
- Devem ser observados: súmulas do STF em matéria constitucional e do STJ em matéria infraconstitucional e a orientação do plenário ou do órgão
  especial a que o juiz está vinculado (art. 927, IV e V). Súmulas e OJs do TST orientam a Justiça do Trabalho.
- Acórdão de turma ou câmara persuade; não vincula. Turma recursal não vincula a justiça comum; a TNU uniformiza nos
  juizados federais.
- Decisão monocrática (`tipo: monocratica`) pesa menos que o colegiado e não forma precedente.

## Duas mentes

Para peça ou fundamentação que vai ser entregue, separe quem escreve de quem confere. Se o host tiver subagentes,
use dois; se não, faça a revisão como uma passada separada, depois da minuta.

- **A primeira** segue o método e redige. Entrega a minuta e uma lista: para cada citação, id do LexDB, tribunal,
  órgão, número, data, a passagem lida e o que ela decide em uma linha.
- **A segunda** recebe só a minuta e a lista, não o raciocínio. Refaz o passo 7 em cada citação, confere que a
  passagem é fundamento adotado e se o julgado enfrenta a questão, faz uma busca pelo contrário e devolve só as
  divergências.

## Na entrega

Quando o pedido é a pesquisa em si, entregue uma nota em Markdown. Abra com a resposta direta à questão; depois, na
medida do necessário: a questão, o recorte (tribunais, período, data de corte) e as premissas; os fundamentos, com a
referência junto à afirmação que sustentam; os contrapontos e as distinções que podem mudar a conclusão; a conclusão
prática e o que depende de informação que falta. Atue pela parte, se houver uma, sem esconder o que a contraria.

- Separe o que foi lido do que só apareceu na busca; este não é autoridade conferida.
- Para cada citado: tribunal, órgão, número, data, id do LexDB e o que decide. Não invente relator, endereço ou teor.
- Diga o que o acervo não cobre. Ausência na busca não prova ausência na jurisprudência.
- `buscar` conta na cota (a página seguinte, o vazio, a mesma consulta repetida em 60 minutos e a chamada sem
  `tribunais`, que volta como erro, não contam); `ler` e `catalogo` são livres.
