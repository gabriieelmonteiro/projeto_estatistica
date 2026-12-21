# Análise de frete grátis — Olist

## Objetivo

Este projeto avalia a viabilidade financeira de uma promoção de frete grátis em pedidos do marketplace Olist. A análise compara a elegibilidade por valor mínimo de compra entre as regiões brasileiras e estima o custo por 1.000 pedidos. O Sudeste é considerado a região candidata ao piloto; as demais regiões são avaliadas para entender em quais faixas de compra a promoção poderia respeitar o teto de R$ 15.000 por 1.000 pedidos.

## Estrutura do projeto

```text
projeto_estatistica/
├── 1.datas/
│   ├── 1-raw/
│   │   ├── olist_customers_dataset.csv
│   │   ├── olist_order_items_dataset.csv
│   │   └── olist_orders_dataset.csv
│   └── 2-processed/            # reservado para dados derivados
├── 2.notebooks/
│   └── carregamento_analise.ipynb
├── src/                        # reservado para código Python reutilizável
├── .gitignore
├── pyproject.toml
└── README.md
```

Os CSVs brutos estão versionados para que o notebook possa ser executado sem uma etapa separada de download. O `.gitignore` exclui ambientes virtuais, caches, arquivos temporários e conteúdo gerado em `1.datas/2-processed/`.

## Dados e preparação

O notebook carrega três arquivos do conjunto público de e-commerce da Olist:

- `olist_orders_dataset.csv`: pedidos e datas de compra;
- `olist_order_items_dataset.csv`: itens, preços e fretes;
- `olist_customers_dataset.csv`: clientes e siglas de estado.

`order_purchase_timestamp` é convertido para datetime. Para a análise principal, são mantidos pedidos com identificador, status `delivered` e data de compra entre 01/01/2018 e 01/09/2018, inclusive. Os itens são agregados por `order_id`, somando `price` como `valor_produtos` e `freight_value` como `frete`. A tabela agregada é ligada aos pedidos por `order_id` e aos clientes por `customer_id`. As UFs são mapeadas para as cinco regiões do Brasil.

O critério inicial de elegibilidade é `valor_produtos >= R$ 99`. A coluna `frete_caro` marca pedidos em que o frete total supera o valor total dos produtos. As medidas de proporção consideram pedidos como unidades observacionais.

## Como executar

Requer Python compatível com `pyproject.toml` (Python 3.14 ou superior) e `uv`.

```powershell
uv sync
uv run python -m ipykernel install --user --name projeto-estatistica --display-name "Python (projeto-estatistica)"
```

Abra `2.notebooks/carregamento_analise.ipynb` no VS Code e selecione o kernel **Python (projeto-estatistica)**. Execute as células em ordem. O notebook procura os dados a partir da raiz do projeto ou da pasta `2.notebooks`.

## Análises realizadas

1. **Leitura e junção:** carregamento das tabelas, conversão de data, agregação de itens por pedido e associação ao estado e região do cliente.
2. **Elegibilidade:** contagem e proporção de pedidos elegíveis e não elegíveis para frete grátis, no Brasil e por região.
3. **Frete médio:** média do frete por pedido no Brasil e por região, com intervalos t de 95%.
4. **Proporções regionais:** intervalos de confiança de Wilson de 95% para as proporções elegível e não elegível.
5. **Custo por 1.000 pedidos:** custo estimado como `1.000 × proporção elegível × frete médio elegível`. O cenário pessimista usa o limite superior do IC de Wilson para a proporção e o limite superior do IC t para o frete médio. A regra `aprova` verifica se esse custo pessimista não supera R$ 15.000.
6. **Comparação regional:** diferença do frete médio elegível entre Nordeste e Sudeste, com intervalo t de Welch de 95%.
7. **Frete caro:** proporção nacional com IC de Wilson e comparação dos ICs Wald (`normal`) e Wilson nas cinco UFs com menos pedidos.
8. **Limites de compra alternativos:** cenários de R$ 99, R$ 150, R$ 200 e R$ 250 para Norte, Nordeste, Centro-Oeste e Sul. Em cada cenário são recalculadas proporção e IC Wilson, frete médio elegível e IC t, custo estimado e pessimista.
9. **Planejamento amostral para o Sudeste:** estima o tamanho necessário para margens de ±R$ 1 no frete médio elegível e ±2 pontos percentuais na proporção de elegíveis, com 95% de confiança.

## Principais resultados

### Cenário inicial: mínimo de R$ 99

Na base analisada há **52.783 pedidos**, dos quais **23.917 (45,31%)** são elegíveis. O IC Wilson de 95% da proporção nacional é **44,89%–45,74%**. O frete médio dos elegíveis é **R$ 30,84**, com IC t de 95% **R$ 30,45–R$ 31,24**. Para cada 1.000 pedidos, o custo estimado é **R$ 13.975,45** e o custo pessimista é **R$ 14.286,84**, abaixo do teto definido.

| Região | Elegíveis (IC Wilson 95%) | Frete médio elegível (IC t 95%) | Custo pessimista / 1.000 | Resultado pelo teto |
|---|---:|---:|---:|:---:|
| Centro-Oeste | 48,09% (46,34%–49,85%) | R$ 34,98 (R$ 33,30–R$ 36,65) | R$ 18.270,66 | Acima |
| Nordeste | 52,43% (51,00%–53,86%) | R$ 47,16 (R$ 44,98–R$ 49,34) | R$ 26.576,34 | Acima |
| Norte | 55,43% (52,10%–58,71%) | R$ 55,13 (R$ 51,45–R$ 58,82) | R$ 34.532,10 | Acima |
| Sudeste | 43,64% (43,13%–44,15%) | R$ 26,82 (R$ 26,45–R$ 27,19) | R$ 12.004,75 | Dentro |
| Sul | 46,81% (45,67%–47,95%) | R$ 32,81 (R$ 31,85–R$ 33,77) | R$ 16.194,52 | Acima |

Pelo critério financeiro definido, o Sudeste é a única região que fica abaixo de R$ 15.000 no cenário pessimista com o limite de R$ 99. A diferença de frete médio elegível **Nordeste − Sudeste** é **R$ 20,34**, com IC de Welch de 95% **R$ 18,13–R$ 22,55**; portanto, o intervalo não contém zero.

### Limites alternativos nas regiões fora do piloto

Entre os valores testados, o menor limite que passa no teto é **R$ 200 no Nordeste**, **R$ 150 no Centro-Oeste** e **R$ 150 no Sul**. No Norte, nem R$ 250 passa: o custo pessimista é **R$ 16.757,84 por 1.000 pedidos**. Isso não determina o limite mínimo exato entre os valores testados; seria necessário refinar a busca, especialmente no Norte.

### Planejamento do piloto

Com as estimativas históricas do Sudeste, a margem de ±R$ 1 para o frete médio requer aproximadamente **2.208 pedidos elegíveis**. A margem de ±2 pontos percentuais para a proporção requer aproximadamente **2.363 pedidos totais**. Usando a proporção histórica de elegíveis (43,64%), o código estima cerca de **5.065 pedidos totais** para atingir, em expectativa, 2.208 elegíveis e satisfazer as duas metas.

## Conclusões e próximos passos

Os dados históricos apoiam testar primeiro a promoção no Sudeste, pois seu custo pessimista estimado por 1.000 pedidos fica abaixo do teto de R$ 15.000. Nas outras regiões, limites mínimos maiores reduzem a proporção elegível e podem trazer o custo estimado para dentro do teto; no Norte, os valores testados ainda não bastam.

Essas estimativas são descritivas e usam pedidos de 2018. Elas pressupõem que o comportamento observado não muda com a promoção. Na prática, a oferta pode alterar o tamanho do carrinho, a quantidade de pedidos e a adesão ao benefício. O próximo passo recomendado é um piloto controlado no Sudeste, comparando grupos com e sem promoção e acompanhando custo real, conversão, valor do carrinho e margem de contribuição. Atualize os cenários com resultados do piloto antes de expandir ou definir limites nas demais regiões.

## Limitações

- Os resultados refletem o período de janeiro a setembro de 2018 e podem não representar custos, comportamento ou operação atuais.
- A amostra histórica descreve pedidos observados; sem experimento, não identifica o efeito causal da promoção.
- O custo pessimista multiplica os limites superiores dos ICs individuais de proporção e frete. Esse cálculo segue a regra operacional usada neste projeto, mas não constitui, por si só, um intervalo conjunto com cobertura garantida de 95%.
- O planejamento de amostra usa a proporção e o desvio padrão históricos, não aplica correção para população finita e converte o número de elegíveis necessário em pedidos totais pela proporção esperada. O total calculado não garante que a amostra contenha exatamente o número-alvo de elegíveis.
- Os limites alternativos avaliados são discretos (R$ 99, R$ 150, R$ 200 e R$ 250); um limite mínimo preciso exige testar valores adicionais.
