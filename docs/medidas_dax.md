# Medidas DAX

Documentação das **38 medidas de negócio** (tabela `Medidas`) e das **6 medidas de título dinâmico** (tabela `medidas_titulos`) do relatório.

**Convenções**

- **Receita líquida (RL)** = receita bruta menos desconto, considerando só pedidos com status **Concluída**.
- **Lucro (R$)** = RL menos custo. **Margem de lucro %** = lucro / RL.
- Os valores de conferência foram calculados de forma independente a partir dos dados limpos. "2024" e "2025" referem-se ao ano selecionado na segmentação, e "Total" ao relatório sem filtro de ano.
- As funções de tempo usam `Dim_Calendario[Data]` (tabela marcada como tabela de datas).

---

## 1. Básicas

### 01 receita bruta
```dax
01 receita bruta = CALCULATE(SUM(Fato_Vendas[Receita Bruta]), FILTER(Fato_Vendas,Fato_Vendas[Status] = "Concluída"))
```
Soma da receita bruta (quantidade x valor unitário, calculada no Power Query) dos pedidos concluídos.
**Conferência:** 2024 R$ 18.755.530,40 · 2025 R$ 22.679.158,05 · Total R$ 41.434.688,45

### 02 desconto bruto
```dax
02 desconto bruto = CALCULATE(SUM(Fato_Vendas[Vl do Desconto]),FILTER(Fato_Vendas,Fato_Vendas[Status] = "Concluída")) 
```
Soma do desconto concedido (receita bruta da linha x percentual de desconto) nos pedidos concluídos.
**Conferência:** 2024 R$ 923.411,99 · 2025 R$ 1.129.874,77 · Total R$ 2.053.286,76

### 03 % de desconto
```dax
03 % de desconto = DIVIDE([02 desconto bruto],[01 receita bruta])
```
Desconto como percentual da receita bruta.
**Conferência:** 2024 4,92% · 2025 4,98% · Total 4,96%

### 04 receita liquida
```dax
04 receita liquida = [01 receita bruta] - [02 desconto bruto] 
```
Receita bruta menos desconto. É a base da maior parte das outras medidas.
**Conferência:** 2024 R$ 17.832.118,41 · 2025 R$ 21.549.283,28 · Total R$ 39.381.401,69

### 05 custo total
```dax
05 custo total = CALCULATE(SUMX(Fato_Vendas,Fato_Vendas[Qtd] * RELATED(Dim_Produtos[Custo Unitário])),FILTER(Fato_Vendas,Fato_Vendas[Status] = "Concluída"))
```
Quantidade x custo unitário do cadastro de produtos. Usa um **iterador** (`SUMX`) com `RELATED`, porque o custo está na dimensão. O filtro de status garante que receita e custo cubram os mesmos pedidos.
**Conferência:** 2024 R$ 12.822.412,53 · 2025 R$ 14.788.277,77 · Total R$ 27.610.690,30

### 06 lucro R$
```dax
06 lucro R$ = [04 receita liquida] - [05 custo total]
```
**Conferência:** 2024 R$ 5.009.705,88 · 2025 R$ 6.761.005,51 · Total R$ 11.770.711,39

### 07 % de margem de lucro
```dax
07 % de margem de lucro = DIVIDE([06 lucro R$],[04 receita liquida],0)
```
**Conferência:** 2024 28,09% · 2025 31,37% · Total 29,89%

### 08 qtd pedidos distintos concluidos
```dax
08 qtd pedidos distintos concluidos = CALCULATE(DISTINCTCOUNT(Fato_Vendas[Pedido]),FILTER(Fato_Vendas, Fato_Vendas[Status] = "Concluída"))
```
Um pedido tem várias linhas, por isso a contagem é **distinta**.
**Conferência:** 2024 18.413 · 2025 20.624 · Total 39.037

### 09 qtd vendida total
```dax
09 qtd vendida total = CALCULATE(SUM(Fato_Vendas[Qtd]), FILTER(Fato_Vendas,Fato_Vendas[Status] = "Concluída")) 
```
**Conferência:** 2024 59.770 · 2025 67.677 · Total 127.447

### 10 ticket medio
```dax
10 ticket medio = DIVIDE([04 receita liquida],[08 qtd pedidos distintos concluidos],0) 
```
**Conferência:** 2024 R$ 968,45 · 2025 R$ 1.044,86 · Total R$ 1.008,82

### 11 qtd pedidos distintos total
```dax
11 qtd pedidos distintos total = DISTINCTCOUNT(Fato_Vendas[Pedido])
```
Pedidos de **todos os status**. É o denominador das taxas de cancelamento e devolução.
**Conferência:** 2024 20.000 · 2025 22.500 · Total 42.500

---

## 2. Operação

### 12 % de cancelamento
```dax
12 % de cancelamento = 

VAR qtd_pedidos_cancelados = CALCULATE(DISTINCTCOUNT(Fato_Vendas[Pedido]),FILTER(Fato_Vendas,Fato_Vendas[Status] = "Cancelada"))

RETURN
DIVIDE(qtd_pedidos_cancelados,[11 qtd pedidos distintos total],0)
```
Pedidos cancelados sobre o total de pedidos (todos os status).
**Conferência:** 2024 4,98% · 2025 5,19% · Total 5,09%

### 13 % de devolucao
```dax
13 % de devolucao = 

VAR qtd_pedidos_devolvidos = CALCULATE(DISTINCTCOUNT(Fato_Vendas[Pedido]),FILTER(Fato_Vendas,Fato_Vendas[Status] = "Devolvida")) 

RETURN
DIVIDE(qtd_pedidos_devolvidos,[11 qtd pedidos distintos total],0)
```
**Conferência:** 2024 2,95% · 2025 3,15% · Total 3,05%

---

## 3. Inteligência de tempo

### 14 receita liquida ano anterior
```dax
14 receita liquida ano anterior = CALCULATE([04 receita liquida],SAMEPERIODLASTYEAR(Dim_Calendario[Data]))
```
**Conferência:** com 2025 selecionado, R$ 17.832.118,41 (a RL de 2024).

### 15 % crecescimento receita liquida yoy
```dax
15 % crecescimento receita liquida yoy = 
DIVIDE([04 receita liquida]-[14 receita liquida ano anterior],
[14 receita liquida ano anterior])
```
Sem terceiro argumento no `DIVIDE`, para o resultado ficar **em branco** (e não 0%) quando não existe ano anterior.
**Conferência:** 2025 contra 2024 = 20,85%.

### 16 receita liquida acumulada no ano
```dax
16 receita liquida acumulada no ano = TOTALYTD([04 receita liquida],Dim_Calendario[Data])
```
**Conferência:** acumulado até mar/2025 = R$ 4.268.904,78.

### 17 receita liquida mes anterior
```dax
17 receita liquida mes anterior = CALCULATE([04 receita liquida],DATEADD(Dim_Calendario[Data],-1,MONTH))
```
Atravessa a virada de ano: com 2025 selecionado, janeiro mostra a RL de dezembro/2024.
**Conferência:** jan/2025 = R$ 2.303.682.

### 18 varicao % RL mes anterior
```dax
18 varicao % RL mes anterior = DIVIDE([04 receita liquida] - [17 receita liquida mes anterior],[17 receita liquida mes anterior])
```
**Conferência:** jan/2025 = -39,42%. Em jan/2024 fica em branco.

### 19 media movel RL 3 meses
```dax
19 media movel RL 3 meses = 
VAR UltimaData = MAX(Dim_Calendario[Data])
VAR InicioJanela = EDATE(DATE(YEAR(UltimaData), MONTH(UltimaData), 1), -2)
VAR Total3M =
    CALCULATE(
        [04 receita liquida],
        REMOVEFILTERS(Dim_Calendario),
        Dim_Calendario[Data] >= InicioJanela,
        Dim_Calendario[Data] <= UltimaData
    )
VAR QtdMeses =
    CALCULATE(
        DISTINCTCOUNT(Dim_Calendario[Início do Mês]),
        REMOVEFILTERS(Dim_Calendario),
        Dim_Calendario[Data] >= InicioJanela,
        Dim_Calendario[Data] <= UltimaData
    )
RETURN
    DIVIDE(Total3M, QtdMeses)
```
Média da RL dos últimos 3 meses. O `REMOVEFILTERS(Dim_Calendario)` é necessário para a janela **não ser cortada pela segmentação de ano** (sem isso, jan/2025 só enxergaria os meses de 2025). Em jan e fev/2024 a janela é incompleta (1 e 2 meses), e a média usa os meses que existem.
**Conferência:** com 2025 selecionado, jan R$ 1.897.443 (média de nov/24, dez/24 e jan/25) · fev R$ 1.653.568 · mar R$ 1.422.968 · dez R$ 2.434.300.

---

## 4. Meta

### 20 meta
```dax
20 meta = SUM(Fato_Metas[Meta])
```
As metas existem **só por filial e mês**. Em visuais por categoria, vendedor ou canal, repetem o total.
**Conferência:** 2024 R$ 17.966.000 · 2025 R$ 21.890.000 · Total R$ 39.856.000

### 21 atingimento % da meta
```dax
21 atingimento % da meta = DIVIDE([04 receita liquida],[20 meta],0)
```
**Conferência:** 2024 99,25% · 2025 98,44% · Total 98,81%

### 22 diferenca R$ da RL e meta
```dax
22 diferenca R$ da RL e meta = [04 receita liquida] - [20 meta]
```
**Conferência:** 2024 -R$ 133.881,59 · 2025 -R$ 340.716,72 · Total -R$ 474.598,31

### 23 status da meta
```dax
23 status da meta = 

VAR atingimento = [21 atingimento % da meta]

VAR teste = SWITCH(TRUE(),ISBLANK(atingimento), BLANK(),atingimento >= 1,"Atingida",atingimento >= 0.90, "Atenção", atingimento <0.90, "Abaixo")

VAR cor = IF(teste = "Atingida","#00468C",IF(teste = "Atenção","","#F60008"))

RETURN
cor
```
Classifica o atingimento (**Atingida** a partir de 100%, **Atenção** de 90% a 99,99% e **Abaixo** abaixo de 90%) e **devolve o código hexadecimal da cor** usada na formatação condicional da matriz de atingimento: azul para atingida, sem cor para atenção e vermelho para abaixo.

### 29 gap RL X meta
```dax
29 gap RL X meta = [04 receita liquida] - [20 meta] 
```
Mesmo cálculo da medida 22, usada no gráfico de cascata por filial.
**Conferência:** Vitória +R$ 21 mil · Serra -R$ 143 mil · Total -R$ 475 mil.

---

## 5. Análise (participação e ranking)

Todas usam `ALLSELECTED`: o denominador respeita as segmentações escolhidas pelo leitor, e a soma das linhas exibidas fecha em 100%.

### 24 representacao % da RL p filial
```dax
24 representacao % da RL p filial = DIVIDE([04 receita liquida],CALCULATE([04 receita liquida],ALLSELECTED(Dim_Filiais[Filial])),0)
```

### 25 representacao % RL p categoria
```dax
25 representacao % RL p categoria = DIVIDE([04 receita liquida], CALCULATE([04 receita liquida],ALLSELECTED(Dim_Produtos[Categoria])),0)
```
**Conferência:** Eletrodomésticos 20,17% · Informática 20,13% · Móveis 19,32% · Eletrônicos 18,06% · Casa e Decoração 12,43% · Papelaria e Escritório 9,89%.

### 30 representacao % RL p subcategoria
```dax
30 representacao % RL p subcategoria = DIVIDE([04 receita liquida], CALCULATE([04 receita liquida], ALLSELECTED(Dim_Produtos[Subcategoria])),0)
```
Na matriz de categoria e subcategoria, mostra a participação **dentro da categoria**.
**Conferência:** Cozinha = 38,66% de Eletrodomésticos e 20,49% de Casa e Decoração.

### 31 representacao % RL p produtos
```dax
31 representacao % RL p produtos = 
DIVIDE(
    [04 receita liquida],
    CALCULATE([04 receita liquida], ALLSELECTED(Dim_Produtos)),
    0
)
```
Remove **todos** os filtros da tabela de produtos (categoria e subcategoria) e devolve a participação sobre o total. Foi necessária porque a medida 25, em uma subcategoria, usaria o total da subcategoria no denominador.
**Conferência:** Eletrodomésticos 20,17% e, dentro dela, Cozinha 7,80%.

### 36 representacao % margem de lucro p categoria
```dax
36 representacao % margem de lucro p categoria = DIVIDE([06 lucro R$], CALCULATE([06 lucro R$],ALLSELECTED(Dim_Produtos[Categoria])),0)
```
Participação de cada categoria no **lucro** (usada no treemap).
**Conferência:** Móveis 23,78% · Eletrodomésticos 17,14% · Casa e Decoração 16,29% · Informática 15,62% · Papelaria 14,39% · Eletrônicos 12,78%.

### 26 rank RL p filial
```dax
26 rank RL p filial = RANKX(ALL(Dim_Filiais[Filial]),[04 receita liquida])
```
**Conferência:** Horizonte Vitória em 1º (R$ 7,07 mi).

### 27 rank RL p vendedor
```dax
27 rank RL p vendedor = 
IF(
    ISINSCOPE(Dim_Vendedores[Nome]) && SELECTEDVALUE(Dim_Vendedores[ID Vendedor]) <> "V000",
    RANKX(
        FILTER(ALL(Dim_Vendedores[Nome],Dim_Vendedores[ID Vendedor]),Dim_Vendedores[ID Vendedor] <> "V000"),[04 receita liquida]
    ),""
)
```
Ranking de vendedores que **exclui o "Não Identificado" (V000)** do cálculo e da exibição, e deixa a linha de total em branco (`ISINSCOPE`).
**Conferência:** 1º Felipe Gomes Mendes (R$ 1.477.887), 2º Lucas Correia Nascimento (R$ 1.407.193), 3º Mariana Correia Silva (R$ 1.366.001).

### 28 tiket medio sem filtro
```dax
28 tiket medio sem filtro = CALCULATE(DIVIDE([04 receita liquida],[08 qtd pedidos distintos concluidos],0),ALL(Dim_Calendario[Ano]))
```
Ticket médio ignorando o filtro de ano, para comparações independentes da segmentação.

---

## 6. Apoio aos visuais da Visão Executiva

### 32 custo mes anterior
```dax
32 custo mes anterior = CALCULATE([05 custo total], DATEADD(Dim_Calendario[Data],-1,MONTH))
```

### 33 variacao % do custo mes anterior
```dax
33 variacao % do custo mes anterior = DIVIDE([05 custo total] - [32 custo mes anterior],[32 custo mes anterior],0)
```

### 34 lucro mes anterior R$
```dax
34 lucro mes anterior R$ = CALCULATE([06 lucro R$], DATEADD(Dim_Calendario[Data],-1,MONTH))
```
**Conferência:** jan/2025 = lucro de dez/2024 (R$ 639 mil).

### 35 variacao % do lucro mes anterior
```dax
35 variacao % do lucro mes anterior = DIVIDE([06 lucro R$] - [34 lucro mes anterior R$],[34 lucro mes anterior R$])
```
Variação mensal do lucro (linha do gráfico "Lucro Mês Atual x Lucro Mês Anterior").
**Conferência (2025):** jan -31,82% · fev -7,70% · mar +25,95% · abr -5,06% · mai +22,68% · jun -19,33% · jul +4,84% · ago +10,03% · set -5,25% · out +22,23% · nov +25,20% · dez +8,77%.

---

## 7. Taxas da rede (referência para as filiais)

### 37 taxa de cancelamento rede
```dax
37 taxa de cancelamento rede = 
CALCULATE([12 % de cancelamento],
    REMOVEFILTERS(Dim_Filiais),
        ALLEXCEPT(Dim_Calendario,Dim_Calendario[Ano]))
```
Taxa de cancelamento da **rede inteira**: remove o filtro de filial e de mês, mas mantém o ano.
**Conferência:** Todos 5,09% · 2024 4,98% · 2025 5,19%.

### 38 taxa de devolucao rede
```dax
38 taxa de devolucao rede = 
CALCULATE([13 % de devolucao],
    REMOVEFILTERS(Dim_Filiais),
        ALLEXCEPT(Dim_Calendario,Dim_Calendario[Ano]))
```
**Conferência:** Todos 3,05% · 2024 2,95% · 2025 3,15%.

---

## 8. Títulos dinâmicos (tabela `medidas_titulos`)

### 01 ano
```dax
01 ano = 

VAR total_anos = COUNTROWS(ALL(Dim_Calendario[Ano]))
VAR ano_sel = COUNTROWS(VALUES(Dim_Calendario[Ano]))

VAR ano =
IF(
    ano_sel = total_anos, "Todos os anos",
    CONCATENATEX(VALUES(Dim_Calendario[Ano]),Dim_Calendario[Ano], ", ",Dim_Calendario[Ano], ASC)
)

RETURN
ano
```
Mostra "Todos os anos" quando nenhum ano está filtrado e, caso contrário, os anos selecionados.

### 02 titulo visao executiva
```dax
02 titulo visao executiva = 

VAR total_cidades = COUNTROWS(ALL(Dim_Filiais[Cidade]))
VAR cidade_sel = COUNTROWS(VALUES(Dim_Filiais[Cidade]))

VAR cidade = 
SWITCH(
    TRUE(),
    cidade_sel = total_cidades, "Todas as Cidades",
    cidade_sel <=3, CONCATENATEX(VALUES(Dim_Filiais[Cidade]),Dim_Filiais[Cidade], ", ",Dim_Filiais[Cidade], ASC),
    cidade_sel & " cidades"
)

RETURN
" Visão Executiva" & " | " & cidade & " | " & [01 ano]
```
Exemplo: `Visão Executiva | Todas as Cidades | 2025`. Com 4 ou mais cidades selecionadas, mostra a quantidade ("5 cidades").

### 03 a 06: títulos das demais páginas
```dax
03 titulo Meta x Realizado = " Meta x Realizado" & " | " & [01 ano]
```
```dax
04 Produtos e Categorias = "Produtos e Categorias" & " | " & [01 ano]
```
```dax
05 Vendedores e Canais = "Vendedores e Canais" & " | " & [01 ano]
```
```dax
06 Qualidade da Operação = "Qualidade da Operação" & " | " & [01 ano] 
```
