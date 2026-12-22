# FiscalAPI: coleção Postman e OpenAPI

Coleção Postman pronta para testar a API da FiscalAPI: consulta de inscrição estadual (SINTEGRA) nos 27 estados, CNPJ na Receita Federal, certidões (CND estadual, CND Federal, CNDT, CRF/FGTS) e XML de NF-e pela chave de acesso, com exemplos de resposta. Importe o arquivo, cole a chave e envie. Documentação: [docs.fiscalapi.com.br](https://docs.fiscalapi.com.br).

Coleção Postman e especificação OpenAPI 3.1 da [FiscalAPI](https://fiscalapi.com.br), com os produtos abaixo. A NFC-e está na OpenAPI e ainda não tem pasta na coleção: importe o `openapi-publico.json` ou veja [como consultar](#consultar-nfc-e-pela-chave).

| Arquivo | O que é |
|---|---|
| `FiscalAPI.postman_collection.json` | Coleção Postman v2.1, com exemplos de resposta (sucesso e erros) |
| `openapi-publico.json` | OpenAPI 3.1 dos endpoints públicos da API |

A coleção também está publicada no Postman: [FiscalAPI na Postman API Network](https://www.postman.com/fiscalapi-2630264/workspace/fiscalapi). Dá para abrir direto no navegador ou fazer um fork para o seu workspace.

## Produtos

| Produto | O que a API devolve | Documentação |
|---|---|---|
| [Inscrição estadual](https://fiscalapi.com.br/consulta-inscricao-estadual/) | Inscrições por CPF, CNPJ ou IE, em uma UF ou nos 27 estados | [Por UF](https://docs.fiscalapi.com.br/docs/consulta-ie/consultar-ie) · [Todos os estados](https://docs.fiscalapi.com.br/docs/consulta-ie/consultar-ie-todos) |
| [CNPJ](https://fiscalapi.com.br/consulta-cnpj/) | Cadastro na Receita Federal, com o [regime tributário](https://fiscalapi.com.br/consulta-regime-tributario-cnpj/) | [CNPJ](https://docs.fiscalapi.com.br/docs/enriquecimento/consultar-cnpj) |
| [Simples Nacional](https://fiscalapi.com.br/consulta-simples-nacional/) | Situação no Simples Nacional e no SIMEI | [Simples Nacional](https://docs.fiscalapi.com.br/docs/enriquecimento/consultar-simples-nacional) |
| [CND estadual](https://fiscalapi.com.br/cnd-estadual/) | Certidão de débitos estaduais (ICMS) | [CND estadual](https://docs.fiscalapi.com.br/docs/cnd/consultar-cnd) |
| [CND Federal](https://fiscalapi.com.br/cnd-federal/) | Certidão da Receita Federal e da PGFN | [CND Federal](https://docs.fiscalapi.com.br/docs/certidoes-federais/consultar-cnd-federal) |
| [CNDT](https://fiscalapi.com.br/cndt/) | Certidão de débitos trabalhistas | [CNDT](https://docs.fiscalapi.com.br/docs/certidoes-federais/consultar-cndt) |
| [CRF/FGTS](https://fiscalapi.com.br/crf-fgts/) | Certificado de regularidade do FGTS | [CRF/FGTS](https://docs.fiscalapi.com.br/docs/certidoes-federais/consultar-crf-fgts) |
| [NF-e por chave](https://fiscalapi.com.br/nfe-por-chave/) | XML completo da nota, com o certificado A1 de um participante | [NF-e com certificado](https://docs.fiscalapi.com.br/docs/nfe/consultar-nfe-chave) |
| [XML de NF-e sem certificado](https://fiscalapi.com.br/xml-nfe-sem-certificado/) | XML com os dados da nota, só com a chave de acesso | [NF-e sem certificado](https://docs.fiscalapi.com.br/docs/nfe/consultar-nfe-xml-sem-certificado) |
| [NFC-e por chave](https://fiscalapi.com.br/consulta-nfce/) | Cupom fiscal eletrônico: nota completa ou só a situação (só na OpenAPI) | [Nota completa](https://docs.fiscalapi.com.br/docs/nfce/consultar-nfce) · [Situação](https://docs.fiscalapi.com.br/docs/nfce/consultar-nfce-situacao) |
| [CT-e por chave](https://fiscalapi.com.br/cte-por-chave/) | XML completo do CT-e, com o certificado A1 de um participante | [CT-e](https://docs.fiscalapi.com.br/docs/cte/consultar-cte-xml) |
| [NFS-e por chave](https://fiscalapi.com.br/consulta-nfse/) | Nota de serviço do padrão nacional, sem certificado | [Consulta de NFS-e](https://docs.fiscalapi.com.br/docs/nfse/consultar-nfse) |
| [Emissão de NFS-e](https://fiscalapi.com.br/emissao-nfse/) | Emissão no padrão nacional, com o certificado A1 da empresa | [Emissão de NFS-e](https://docs.fiscalapi.com.br/docs/emissao-nfse/visao-geral) |
| [Monitor de NF-e](https://fiscalapi.com.br/monitor-nfe/) | Aviso por webhook quando a nota é cancelada ou recebe evento | [Monitor de NF-e](https://docs.fiscalapi.com.br/docs/monitor-nfe/visao-geral) |
| [DIFAL de saída](https://fiscalapi.com.br/consulta-difal/) (Beta) | Notas com DIFAL, situação da guia e valor em aberto por UF de destino, com o certificado do emitente | [DIFAL](https://docs.fiscalapi.com.br/docs/difal/consultar-difal-saida) |
| [CNIR/CAFIR](https://fiscalapi.com.br/cnir-cafir/) | Imóveis rurais na Receita Federal | [CNIR](https://docs.fiscalapi.com.br/docs/cnir/imoveis-rurais) |
| SIGEF | Parcelas certificadas no INCRA | [SIGEF](https://docs.fiscalapi.com.br/docs/sigef/parcelas) |
| [CAR](https://fiscalapi.com.br/consulta-car/) | Imóvel no Cadastro Ambiental Rural e o entorno | [CAR](https://docs.fiscalapi.com.br/docs/car/imovel) |
| [ONR](https://fiscalapi.com.br/consulta-onr/) | Imóvel no registro de imóveis, entorno e cartório competente | [ONR](https://docs.fiscalapi.com.br/docs/onr/imovel) |
| [Triagem IBS/CBS do produtor rural](https://fiscalapi.com.br/triagem-ibs-cbs-produtor-rural/) | Nível de indício de 1 a 4 pelo CPF, no corpo da requisição | [Triagem](https://docs.fiscalapi.com.br/docs/triagem-ibs-cbs/produtor-rural) |

A coleção traz ainda o perfil consolidado do produtor rural (`GET /api/perfil-produtor`).

## Como usar

1. Crie sua conta em [app.fiscalapi.com.br](https://app.fiscalapi.com.br) e copie a chave de API no painel.
2. No Postman, clique em **Import** e escolha `FiscalAPI.postman_collection.json` (ou `openapi-publico.json`).
3. Na coleção, abra **Variables** e cole a chave em `apiKey`, na coluna *Current value*.
4. Envie qualquer requisição. A chave vai no cabeçalho `X-API-Key`.

**Monitor de NF-e:** preencha `webhookUrl` e `chaveNfe` nas variáveis e rode a pasta na ordem: cadastrar o webhook (guarde o `segredo`), monitorar chaves, enviar um aviso de teste. A descrição da pasta mostra o corpo do aviso e como verificar a assinatura `X-FiscalAPI-Assinatura`.

**Emissão de NFS-e:** rode a pasta na ordem: enviar o certificado A1 (escolha o `.pfx` em **Body** e preencha `senhaCertificado`), cadastrar a empresa (o `id` vai para `empresaId`), configurar o webhook com `webhookUrlNfse` (guarde o `segredo`), emitir em homologação (o `id` vai para `notaId`), consultar e baixar o XML e o DANFSe. Em produção, troque `ambiente` e use uma `referencia` nova por nota. A descrição da pasta mostra o corpo do aviso e como verificar a assinatura (o mesmo esquema do Monitor de NF-e).

Pela API, toda consulta pede plano ou saldo de recarga, a partir de R$ 50 por mês. As 10 consultas grátis do mês são só no painel: teste lá antes de assinar. Sem plano nem saldo, a API responde `402` (`LIMITE_ATINGIDO`). Sem chave, `403` (`API_KEY_ERROR`). Planos, limites e consumo de créditos estão na [documentação](https://docs.fiscalapi.com.br/docs/referencia/plans-and-limits).

## Consultar NFC-e pela chave

No Postman, clique em **Import** e cole este cURL, ou importe o `openapi-publico.json`, que traz as duas rotas da NFC-e (cupom fiscal eletrônico, modelo 65). Não precisa de certificado; troque `sua-chave` pela sua chave de API:

```bash
curl --max-time 100 -X POST "https://api.fiscalapi.com.br/api/consultar-nfce" \
  -H "X-API-Key: sua-chave" \
  -H "Content-Type: application/json" \
  -d '{"chave":"35261199999999000191650010000000011000000017"}'
```

A chave de acesso do exemplo é fictícia: com a [chave de homologação](https://docs.fiscalapi.com.br/docs/getting-started/homologacao) (`fapi_test_`), ela devolve um cupom de teste, sem custo. Trate a resposta pelo campo `status`: em `ok`, `situacao.codigo` vem `autorizada` ou `cancelada` (ou `desconhecida`, se não deu para conferir na hora) e `nota` traz `emitente`, `itens`, `valor_total` e `pagamentos`. Os outros valores são `nao_encontrado`, `erro` e `uf_indisponivel`.

| Rota | O que volta | Estados | Starter | Pro | Enterprise |
|---|---|---|---|---|---|
| [`POST /api/consultar-nfce`](https://docs.fiscalapi.com.br/docs/nfce/consultar-nfce) | Nota completa: emitente, itens, totais, pagamentos e situação | 24 (em AC, ES e RR, só a situação) | R$ 0,20 | R$ 0,13 | R$ 0,07 |
| [`POST /api/consultar-nfce-situacao`](https://docs.fiscalapi.com.br/docs/nfce/consultar-nfce-situacao) | Se o cupom existe, está autorizado ou foi cancelado | 27 | R$ 0,04 | R$ 0,025 | R$ 0,01 |

Preço por nota encontrada, com os créditos do plano. Nota não encontrada e falha não são cobradas. As duas rotas cobrem, em geral, notas dos últimos 6 meses; em SC e na PB, a nota completa vai até 5 anos. Limite por conta: 30 consultas por minuto e 6 ao mesmo tempo, somando as duas rotas.

## SDKs

- Python: [fiscalapi-python](https://github.com/fiscalapi-br/fiscalapi-python)
- Node.js / TypeScript: [fiscalapi-node](https://github.com/fiscalapi-br/fiscalapi-node)
- PHP: [fiscalapi-php](https://github.com/fiscalapi-br/fiscalapi-php)
- n8n: [n8n-nodes-fiscalapi](https://github.com/fiscalapi-br/n8n-nodes-fiscalapi)

## Links

- Documentação: [docs.fiscalapi.com.br](https://docs.fiscalapi.com.br)
- Guias (Excel, Google Sheets, n8n, Make, Power Automate, Python, Node.js, PHP): [docs.fiscalapi.com.br/docs/guias](https://docs.fiscalapi.com.br/docs/guias)
- Especificação OpenAPI sempre atualizada: [docs.fiscalapi.com.br/openapi.json](https://docs.fiscalapi.com.br/openapi.json)
- Servidor MCP: [fiscalapi-br/fiscalapi-mcp](https://github.com/fiscalapi-br/fiscalapi-mcp)
- Para desenvolvedores: [fiscalapi.com.br/desenvolvedores](https://fiscalapi.com.br/desenvolvedores/)

## Licença

MIT. Suporte: contato@fiscalapi.com.br
