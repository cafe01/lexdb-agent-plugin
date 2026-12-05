# Casos do gabinete

Três processos montados sobre precedentes reais do cadastro (fotografias do STJ e do CNJ/BNP de 04/12/2026). As
partes e os fatos são inventados; os números, as teses e as datas são da fonte. A resposta do servidor no dia pode
ser outra: vale o que ele devolver, não o que está aqui.

## 1. Tema afetado com suspensão (triagem e quem revisa)

**O processo.** Ação de indenização por dano moral de ex-jogador de futebol contra editora de jogo eletrônico que
usou nome e características dele, em primeiro grau no TJSP. A contestação alega prescrição e *supressio*.

**As chamadas.**

```json
{"texto": "\"ex-jogadores\" imagem \"danos morais\"", "tribunais": ["TJSP", "STJ", "STF"]}
```

**O que o cadastro dá.**

- **Tema 1.289/STJ**, repetitivo, `afetado_suspensao` desde 05/11/2024. Questão: competência, prescrição, *supressio*
  e dano à imagem nas ações de ex-jogadores pelo uso indevido da imagem. Suspensão `nacional` desde 05/11/2024, sem
  `fim`, alcance: "em primeiro e segundo graus, a tramitação dos processos, individuais ou coletivos, que versem sobre
  a mesma matéria [...]". Caso-líder REsp 2.112.558/SP, sem tese.
- **IRDR 45/TJSP**, mérito julgado, com suspensão no âmbito do TJSP desde 01/06/2021, dada como ativa pela fonte.

**A entrega.** Primeiro o aviso: o texto do alcance do Tema 1.289 menciona o primeiro grau e a matéria das questões da
contestação. O ato e a `url_oficial` vão junto, e a pergunta "sobrestar?" vai ao juiz. Depois, o IRDR 45/TJSP, com a
suspensão local e a tese, e a relação entre os dois, que a anotação do STJ registra.

**Quem revisa.** A câmara de direito privado que o gabinete indicar: `buscar` com `limite: 0`, `tribunais: ["TJSP"]`,
`orgaos: [câmara]` e `aplica: ["Tema 1.289/STJ", "IRDR 45/TJSP"]`. Saem os números por ano e duas ou três ementas
lidas, sem prever o resultado.

**Contraste de alcance.** O Tema 1.116/STJ (consignado de pessoa analfabeta) também está `afetado_suspensao`, mas o
alcance é "dos recursos especiais e agravos em recurso especial". Num processo em primeiro grau, o relatório transcreve
esse texto e não diz que o processo está suspenso, nem que não está.

## 2. Uma citação adulterada de cada parte (conferência)

**O processo.** Exibição de documentos contra banco, sob o CPC/2015.

**A inicial** transcreve o Tema 1.000/STJ: "poderá o juiz determinar sua exibição sob pena de multa".

```json
{"citacoes": [{"precedente": "Tema 1.000/STJ", "trecho": "poderá o juiz determinar sua exibição sob pena de multa"}]}
```

- **A tese no cadastro:** "[...] poderá o juiz, após tentativa de busca e apreensão ou outra medida coercitiva,
  determinar sua exibição sob pena de multa [...]". O trecho vem com diferenças (ou fora do texto), e a passagem
  real mostra a condição suprimida sem reticências. Diverge.
- **A situação:** `transitado`. A suspensão de 06/11/2018 tem `fim` em 01/07/2021 com `origem: regra_legal`, base no
  CPC, art. 1.040, III (publicação do paradigma), e sem ato de manutenção. Vai no relatório como fato e regra.

**A contestação** cita "REsp 1.763.462/MG, Rel. Min. Nancy Andrighi, Terceira Turma, j. 09/06/2021".

```json
{"citacoes": [{"tribunal": "STJ", "processo": "REsp 1.763.462/MG", "relator": "Nancy Andrighi",
  "orgao": "Terceira Turma", "data_julgamento": "2021-06-09"}]}
```

- O cadastro dá o REsp 1.763.462/MG como caso-líder do Tema 1.000/STJ, relator Paulo de Tarso Sanseverino,
  julgamento em 09/06/2021, pela Segunda Seção. Com o acórdão no acervo, relator e órgão vêm `diverge`; sem ele,
  `nao_encontrado`, e o cadastro já mostra a divergência. A peça apresenta como julgado de turma o caso-líder de um
  repetitivo.
- A Súmula 372/STJ, que a contestação também invoca, confere (vigente). Ela segue para o quadro do art. 489: o
  Tema 1.000 trata da exibição sob o CPC/2015.

**A entrega.** Dois relatórios, um por peça, cada um com a sua divergência em primeiro lugar. Nenhum adjetivo sobre a
parte.

## 3. Súmula e julgado comum não enfrentados (quadro do art. 489)

**O processo.** Correntista contra banco, pela retenção do salário na conta para pagar mútuo comum. A inicial invoca
a Súmula 603/STJ; o banco invoca o REsp 1.555.722/SP. A minuta julga procedente com base no CDC e não menciona nenhum
dos dois.

**As chamadas.** `precedentes` com `{"itens": ["Súmula 603/STJ"]}`; `conferir` com
`{"citacoes": [{"tribunal": "STJ", "processo": "REsp 1.555.722/SP"}]}`, que lista os julgados do processo; `ler` do
acórdão de mérito.

**O quadro.**

| Invocado | Por quem | O que a parte tira dele | Situação | Na minuta |
|---|---|---|---|---|
| Súmula 603/STJ | autor | vedada a retenção do salário para pagar mútuo comum | `cancelado` desde 27/08/2018 (`fonte`: o DJe); a página oficial registra o cancelamento pela Segunda Seção ao julgar o REsp 1.555.722/SP | não enfrenta |
| REsp 1.555.722/SP | réu | o que a ementa lida disser | julgado comum, Segunda Seção; ementa, datas e dispositivo pelo `ler` | não enfrenta |

O julgado do banco é o que cancelou a súmula do autor. O quadro os põe lado a lado, com a passagem do voto que
fundamenta o cancelamento. Seguir a súmula exigiria enfrentar o cancelamento, e afastar o julgado exigiria a
distinção. Escrever isso é do juiz.
