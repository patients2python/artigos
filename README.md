# Radar de artigos em atenção primária

Página pública com artigos científicos novos sobre atenção primária, tirados do PubMed toda segunda-feira: https://patients2python.github.io/artigos/

## De onde vêm os dados

`index.html` lê a aba `artigos` de uma planilha pública, "Radar de artigos - público" (id `1CR6p_tOpFpWIQZ8S7N2T4ppSa0uvUIFoZVtmFz3NLxs`, aberta a quem tem o link), com as colunas:

`data_entrada | titulo_pt | titulo_original | revista | ano | tipo_estudo | achado | tema | pmid | doi | link`

Cada edição semanal repete a mesma `data_entrada` (AAAA-MM-DD). As colunas `data_entrada` e `pmid` ficam como texto. A página remove repetidos pelo `pmid` e guarda até 8 edições: abre na mais recente e deixa escolher as anteriores (ou todas) no seletor de edição. No topo há um radar dos artigos por tema e edição e, abaixo, um panorama por tema, tipo de estudo e edição, que também filtra a lista. Se a planilha não responder, usa a edição gravada na própria página.

## Publicação

GitHub Pages, ramo `main`, pasta raiz. Não há etapa de build: o HTML é servido como está.

## Veja também

- Radar de editais: https://patients2python.github.io/editais/
- Radar de vagas: https://patients2python.github.io/vagas/
- Resumo diário de saúde: https://patients2python.github.io/noticias/
