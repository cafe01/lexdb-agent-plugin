# LexDB Agent Plugin

Plugin `lexdb`: a conexão ao MCP do LexDB e as skills para pesquisar jurisprudência brasileira, ler os fundamentos e
conferir as citações. Claude e ChatGPT/Codex usam o mesmo conteúdo; os manifestos atendem a cada formato.

## Versão 0.5.0-dev: o núcleo

Esta versão acompanha o núcleo do LexDB: três ferramentas (`catalogo`, `buscar` e `ler`) sobre o banco novo, com
teto de 16 mil caracteres por resposta. `pesquisa` e `historico` deixaram de ser ferramentas: o servidor registra as
chamadas e o painel da conta mostra o histórico.

**Ainda não há servidor público.** O MCP declarado em [`plugins/lexdb/.mcp.json`](plugins/lexdb/.mcp.json) é a
bancada de testes na AWS, `https://lexdb-bancada.uaru-pound.ts.net/mcp`, alcançável só por quem está na tailnet
(Tailscale). Para o servidor local do compose, use `npm run prepare:local -- http://127.0.0.1:4192/mcp`. O plugin não
instala servidor, banco ou mineração. O endereço público entra quando houver servidor de produção.

## O que é instalado

- **`conectar-lexdb`**: autorizar a conta pelo fluxo do host, conferir o catálogo e começar.
- **`pesquisar-jurisprudencia`**: o método de pesquisa (delimitar, começar pelo vinculante, ver a distribuição, escrever
  como o tribunal escreve, ler focado, procurar o contrário, conferir, citar pouco e forte, saber o que vincula quem,
  parar), as variantes do advogado e do juiz, e o fluxo com duas mentes, uma que redige e outra que confere.
- **MCP `lexdb`**: `catalogo`, `buscar` e `ler`.

O pacote não traz chave, token ou credencial. O acesso é por OAuth do host ou, no desenvolvimento local, por uma chave
`lexdb_sk_` que o próprio usuário põe na configuração do host. O plugin não assina plano pelo usuário.

## Instalar no Claude Code

```sh
claude plugin marketplace add cafe01/lexdb-agent-plugin
claude plugin install lexdb@lexdb-agent-plugin
claude mcp login plugin:lexdb:lexdb
```

Para o checkout local, use o caminho absoluto no lugar de `cafe01/lexdb-agent-plugin`. As skills aparecem como
`/lexdb:conectar-lexdb` e `/lexdb:pesquisar-jurisprudencia`.

## Instalar no Codex

```sh
codex plugin marketplace add cafe01/lexdb-agent-plugin
codex plugin add lexdb@lexdb-agent-plugin
```

Abra uma nova sessão depois de instalar. Clientes hospedados na nuvem (Claude web, ChatGPT web) não alcançam
`127.0.0.1`: ficam para quando houver endereço público.

## Desenvolvimento

Sem dependências de execução. Com Node:

```sh
npm test
claude plugin validate --strict .
claude plugin validate --strict plugins/lexdb
```

- `npm run configure -- URL` muda o destino declarado. Aceita HTTPS público ou loopback (`http://127.0.0.1:PORTA/mcp`);
  recusa credenciais, query, fragmento e HTTP fora de loopback.
- `npm run prepare:local -- http://127.0.0.1:PORTA/mcp` gera em `.build/local-marketplace` uma cópia com outra porta,
  sem mexer no destino versionado. Não edite a cópia gerada.
- Ao trocar a origem do servidor, refaça a autorização. A origem da URL do plugin deve ser a mesma que o servidor
  anuncia nos metadados OAuth.

[VALIDATION.md](VALIDATION.md) guarda o que cada versão anterior demonstrou. O desenho do servidor e o método medido
ficam no repositório privado do portfólio, em `LexDB/`.
