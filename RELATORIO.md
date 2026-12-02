# Relatório

## Identificação

- **Nome**: João Luis Scheffel Koller
- **Cartão UFRGS:** 00589701

## Dados utilizados

1. **Estabelecimentos, Cadastro Nacional de Pessoa Jurídica, Receita Federal**: https://arquivos.receitafederal.gov.br/index.php/s/YggdBLfdninEJX9?dir=/2026-10 
    * **Descrição curta**: A cada mês, a Receita Federal publica uma foto completa do Cadastro naquele dia,
    que contém todo CNPJ que já existiu, seja ativo seja já fechado. Assim, o dataset escolhido para o
    presente trabalho corresponde à publicação de outubro de 2026. Foram utilizados os 10 arquivos .csv que constam nas 10 pastas
    de Estabelecimentos0.zip a Estabelecimentos9.zip os quais registram cada unidade (matriz ou filial) de cada CNPJ. Os números 0 a 9 são pedaços da mesma tabela, com as mesmas colunas.
    Também foi usado o Motivos.zip, da mesma publicação, que traduz o código do motivo da situação cadastral em texto (por exemplo, 67 = "Registro cancelado").

## Código-fonte da visualização


- **Arquivo principal**:[visualizacao.ipynb](visualizacao.ipynb)

## Imagem da visualização gerada

![Visualização resultante](vis-risco.png)
![Visualização auxiliar](vis-meses.png)

## Descrição da visualização

### Legenda (*caption*)

Heatmap de coortes da taxa anual de baixa das empresas brasileiras, por ano de abertura (eixo y, linhas, 2005 a 2024) e ano do calendário (eixo x, colunas, 2006 a 2025). Cada célula mostra a porcentagem das empresas de uma coorte ainda não baixadas no início do ano que foram baixadas naquele ano; quanto mais escura a cor, maior a taxa. À direita, o número de empresas abertas em cada coorte, em milhares. Dados do CNPJ da Receita Federal (extração de outubro de 2026), só com matrizes e sem órgãos de governo, associações e condomínios.

### Conclusão demonstrada pela visualização

Em especial, a visualização revela que, em 2018, um número excessivo de empresas fundadas
de 2010 a 2014 ainda não baixadas foram baixadas. Assim, o percentual de empresas com os
anos de fundação mencionados baixadas em 2018 ficou entre 24% e 26%, sendo que
nos anos anteriores o mesmo número regulava entre 5% e 8%. Em uma primeira análise, pode-se
acreditar que esse crescimento expressivo de baixas dever-se-ia à recessão dos anos de 
2015 e 2016, cujo impacto nas corporações culminaria na sua baixa no ano de 2018. No entanto, em se olhando a imagem auxiliar [vis-meses.png](vis-meses.png), observamos que a maioria dos motivos de baixas de empresas em 2018 pertenceu à classe "Registro Cancelado", o que corresponde ao cancelamento de registro de diversos MEI's que não haviam
regularizado sua situação com a Receita Federal em anos anteriores. Essa medida foi planejada pelo governo brasileiro e essa grande baixa de registros ocorreu, pois incluía
MEI's que há anos já não declaravam nem pagavam. Trata-se, portanto, do cancelamento em massa de MEIs de 2018 planejada e conduzida pela Receita Federal.

Além disso, em linhas gerais, a visualização demonstra que empresas "novas" costumam
fechar mais frequentemente, decaindo, assim, a probabilidade de uma empresa ser fechada
à medida que distancia-se do seu ano de abertura. Ademais, desde 2005, o número de 
companhias abertas cresce. No entanto, percebemos que as células mais próximas
à diagonal tendem a aumentar de valor com o passar do tempo, o que significa que
cada vez mais um percentual maior de empresas recém formadas fecha-se.

Por fim, na coluna de 2015, as empresas abertas entre 2005 e 2007 têm um risco de baixa bem acima do normal: 11%, 7% e 6%, contra cerca de 2% nos anos vizinhos. As abertas a partir de 2008 não mostram esse salto. A causa tem o mesmo formato de 2018, porém
em escala menor: naquele ano, houve de igual forma diversas
baixas conduzidas pela Receita Federal em um único dia com o motivo "omissão contumaz", isto é, em linhas gerais, empresas que deixaram de cumprir obrigações por muitos anos seguidos.
