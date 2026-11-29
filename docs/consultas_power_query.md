# Consultas do Power Query (ETL)

Documentação do ETL: **28 consultas** organizadas em quatro camadas. Cada consulta tem uma tabela com as decisões de tratamento ("o que faz" e "por quê") e, ao final, o código M completo.

## Visão geral

```
Excel (4 arquivos) ──► Fonte (Src_) ──► Staging (Stg_) ──► Dimensões (Dim_) e Fatos (Fato_) ──► Modelo
```

| Grupo | Função | Carga no modelo |
|---|---|---|
| **Fonte** (8) | Lê o arquivo bruto, sem nenhum tratamento | Não |
| **Staging** (10) | Limpa e padroniza cada fonte | Não |
| **Dimensões** (5) | Tabelas de contexto (cliente, produto, vendedor, filial, calendário) | Sim |
| **Fatos** (2) | `Fato_Vendas` e `Fato_Metas` | Sim |
| Outras (3) | `Medidas` e `medidas_titulos` (guardam as medidas DAX) e o parâmetro `dados` | Sim / parâmetro |

**Parâmetro `dados`:** caminho da pasta com os arquivos Excel (por exemplo, `C:\projeto_bi_vendas\dados`, sem barra no final). Todas as consultas `Src_` leem os arquivos a partir dele. Para rodar em outro computador, altere esse valor em *Transformar dados > Gerenciar parâmetros*.

**Convenção de nomes:** `Src_` (fonte) · `Stg_` (staging) · `Dim_` (dimensão) · `Fato_` (fato).

## Mapa das consultas

| Consulta | Grupo | Origem | O que entrega |
|---|---|---|---|
| `Src_Vendas_2024` / `Src_Vendas_2025` | Fonte | `vendas_2024.xlsx` / `vendas_2025.xlsx` (aba Vendas) | Tabela bruta, com linhas de título e rodapé |
| `Src_Clientes`, `Src_Filiais`, `Src_Produtos`, `Src_Vendedores` | Fonte | `cadastros.xlsx` (uma aba cada) | Cadastros brutos |
| `Src_Metas_2024` / `Src_Metas_2025` | Fonte | `metas.xlsx` (uma aba por ano) | Metas brutas, em formato largo |
| `Stg_Vendas_2024` | Staging | `Src_Vendas_2024` | 37.286 linhas limpas |
| `Stg_Vendas_2025` | Staging | `Src_Vendas_2025` | 42.415 linhas limpas |
| `Stg_Clientes` | Staging | `Src_Clientes` + `Cliente_Sem_Cadastro` | 4.001 clientes (4.000 + "Não Cadastrado") |
| `Stg_Filiais` | Staging | `Src_Filiais` | 8 filiais |
| `Stg_Produtos` | Staging | `Src_Produtos` | 120 produtos |
| `Stg_Vendedores` | Staging | `Src_Vendedores` + `Vendedor_Sem_Cadastro` | 41 vendedores (40 + "Não Identificado") |
| `Stg_Metas_2024` / `Stg_Metas_2025` | Staging | `Src_Metas_*` | 96 linhas cada (8 filiais x 12 meses) |
| `Cliente_Sem_Cadastro`, `Vendedor_Sem_Cadastro` | Staging | Tabelas digitadas (Inserir Dados) | Linha de apoio para vendas órfãs |
| `Dim_Clientes`, `Dim_Filiais`, `Dim_Produtos`, `Dim_Vendedores` | Dimensões | Referência às consultas `Stg_` correspondentes | Dimensões do modelo |
| `Dim_Calendario` | Dimensões | Datas de `Fato_Vendas` | 731 dias (2024 e 2025) |
| `Fato_Vendas` | Fatos | `Stg_Vendas_2024` + `Stg_Vendas_2025` + `Stg_Clientes` | 79.701 linhas |
| `Fato_Metas` | Fatos | `Stg_Metas_2024` + `Stg_Metas_2025` | 192 linhas |

---

## Stg_Vendas_2024

**Entrada:** `vendas_2024.xlsx`, com 3 linhas de título acima do cabeçalho, rodapé "Total de registros exportados" e 37.882 linhas no arquivo.

| Etapa (no código) | O que faz | Por quê |
|---|---|---|
| `Linhas superiores removidas` e `Cabeçalhos Promovidos1` | Descarta as 3 linhas de título e promove o cabeçalho certo | O ERP exporta título e data de extração acima da tabela |
| `linhas removidas` | Mantém só linhas em que `Pedido` começa com `PED-` | Remove linhas em branco e o rodapé de uma vez |
| `Tipo Alterado2` | Converte `Data Venda` para data | Parte das datas vem como texto |
| `Valor Substituído` | `ID Vendedor` nulo vira `V000` | A venda não pode sumir; a dimensão tem a linha "Não Identificado" |
| `Valor Substituído1` | `Desconto` nulo vira 0 | Desconto vazio significa sem desconto |
| `Valor Substituído2` | `Forma Pgto` nula vira "Não identificado" | Preserva a venda e deixa a lacuna visível |
| `Dividir Coluna por Delimitador` até `Colunas Renomeadas` | Extrai o número de `Qtd` ("3 un" vira 3) | A coluna mistura número e texto |
| `linhas removidas2` | Descarta quantidade menor ou igual a zero | Erro de lançamento (cópias extras com quantidade zero ou negativa) |
| `Colocar Cada Palavra Em Maiúscula` até `Valor Substituído3` | Padroniza `Status` (caixa, espaços e acento) | Evita "Concluída" e "concluida" como valores diferentes |
| `Colocar Cada Palavra Em Maiúscula1` até `Valor Substituído5` | Padroniza `Canal` | Idem; resulta em 4 canais |
| `Tipo Alterado4` | `Vl Unit` como moeda (decimal fixo) | Evita erro de ponto flutuante em valores monetários |
| `Texto Aparado2`, `Texto Limpo`, `Texto em Maiúscula` | Padroniza `ID Produto` | Garante a ligação com o cadastro (120 produtos) |
| `Duplicatas Removidas` | `Table.Distinct` na linha inteira | Exportação duplicada do ERP |
| `Personalização Adicionada` e `Personalização Adicionada1` | Cria `Receita Bruta` e `Vl do Desconto` | Valores por linha, usados pelas medidas |

**Resultado esperado:** 37.286 linhas e 18.413 pedidos concluídos.

<details>
<summary>Ver código M</summary>

```m
let
    Fonte = Src_Vendas_2024,
    #"Linhas superiores removidas" = Table.Skip(Fonte,3),
    #"Cabeçalhos Promovidos1" = Table.PromoteHeaders(#"Linhas superiores removidas",[promoteallscalars = true]),
    #"Tipo Alterado1" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos1",{{"Pedido", type text}, {"Data Venda", type any}, {"ID Cliente", type text}, {"ID Produto", type text}, {"ID Vendedor", type text}, {"ID Filial", type text}, {"Qtd", type any}, {"Vl Unit", type number}, {"Desconto", type number}, {"Status", type text}, {"Canal", type text}, {"Forma Pgto", type text}}),
    #"linhas removidas" = Table.SelectRows(#"Tipo Alterado1", each [Pedido] <> null and Text.StartsWith([Pedido],"PED-")),
    #"Tipo Alterado2" = Table.TransformColumnTypes(#"linhas removidas",{{"Data Venda", type date}}),
    #"Valor Substituído" = Table.ReplaceValue(#"Tipo Alterado2",null,"V000",Replacer.ReplaceValue,{"ID Vendedor"}),
    #"Valor Substituído1" = Table.ReplaceValue(#"Valor Substituído",null,0,Replacer.ReplaceValue,{"Desconto"}),
    #"Valor Substituído2" = Table.ReplaceValue(#"Valor Substituído1",null,"Não identificado",Replacer.ReplaceValue,{"Forma Pgto"}),
    #"Dividir Coluna por Delimitador" = Table.SplitColumn(Table.TransformColumnTypes(#"Valor Substituído2", {{"Qtd", type text}}, "pt-BR"), "Qtd", Splitter.SplitTextByDelimiter(" ", QuoteStyle.Csv), {"Qtd.1", "Qtd.2"}),
    #"Tipo Alterado3" = Table.TransformColumnTypes(#"Dividir Coluna por Delimitador",{{"Qtd.1", Int64.Type}, {"Qtd.2", type text}}),
    #"Colunas Removidas" = Table.RemoveColumns(#"Tipo Alterado3",{"Qtd.2"}),
    #"Colunas Renomeadas" = Table.RenameColumns(#"Colunas Removidas",{{"Qtd.1", "Qtd"}}),
    #"linhas removidas2" = Table.SelectRows(#"Colunas Renomeadas", each [Qtd] > 0),
    #"Colocar Cada Palavra Em Maiúscula" = Table.TransformColumns(#"linhas removidas2",{{"Status", Text.Proper, type text}}),
    #"Texto Aparado" = Table.TransformColumns(#"Colocar Cada Palavra Em Maiúscula",{{"Status", Text.Trim, type text}}),
    #"Valor Substituído3" = Table.ReplaceValue(#"Texto Aparado","Concluida","Concluída",Replacer.ReplaceText,{"Status"}),
    #"Colocar Cada Palavra Em Maiúscula1" = Table.TransformColumns(#"Valor Substituído3",{{"Canal", Text.Proper, type text}}),
    #"Texto Aparado1" = Table.TransformColumns(#"Colocar Cada Palavra Em Maiúscula1",{{"Canal", Text.Trim, type text}}),
    #"Valor Substituído4" = Table.ReplaceValue(#"Texto Aparado1","Loja Fisica","Loja Física",Replacer.ReplaceText,{"Canal"}),
    #"Valor Substituído5" = Table.ReplaceValue(#"Valor Substituído4","E-Commerce","Ecommerce",Replacer.ReplaceText,{"Canal"}),
    #"Tipo Alterado4" = Table.TransformColumnTypes(#"Valor Substituído5",{{"Vl Unit", Currency.Type}}),
    #"Texto Aparado2" = Table.TransformColumns(#"Tipo Alterado4",{{"ID Produto", Text.Trim, type text}}),
    #"Texto Limpo" = Table.TransformColumns(#"Texto Aparado2",{{"ID Produto", Text.Clean, type text}}),
    #"Texto em Maiúscula" = Table.TransformColumns(#"Texto Limpo",{{"ID Produto", Text.Upper, type text}}),
    #"Duplicatas Removidas" = Table.Distinct(#"Texto em Maiúscula"),
    #"Personalização Adicionada" = Table.AddColumn(#"Duplicatas Removidas", "Receita Bruta", each [Vl Unit] * [Qtd]),
    #"Colunas Renomeadas1" = Table.RenameColumns(#"Personalização Adicionada",{{"Desconto", "Desconto %"}}),
    #"Personalização Adicionada1" = Table.AddColumn(#"Colunas Renomeadas1", "Vl do Desconto", each [Receita Bruta] * [#"Desconto %"]),
    #"Tipo Alterado5" = Table.TransformColumnTypes(#"Personalização Adicionada1",{{"Receita Bruta", Currency.Type}, {"Vl do Desconto", Currency.Type}})
in
    #"Tipo Alterado5"
```

</details>

---

## Stg_Vendas_2025

**Entrada:** `vendas_2025.xlsx`, exportado de **outra versão do ERP**: 2 linhas de título (e não 3), **nomes de colunas diferentes** e o desconto em **escala inteira** (10 significa 10%).

| Etapa (no código) | O que faz | Por quê |
|---|---|---|
| `Linhas Superiores Removidas` e `Cabeçalhos Promovidos` | Descarta as 2 linhas de título e promove o cabeçalho | Layout diferente do arquivo de 2024 |
| `Colunas Renomeadas` | Renomeia as 12 colunas para o padrão de 2024 (`Nº Pedido` vira `Pedido`, `Valor Unitário` vira `Vl Unit` etc.) | Sem isso, o *Acrescentar* criaria colunas duplicadas |
| `Linhas Filtradas` | Mantém só linhas de pedido (`PED-`) | Remove linhas em branco e o rodapé |
| `Valor Substituído`, `Valor Substituído1`, `Valor Substituído5` | Vendedor nulo vira `V000`, desconto nulo vira 0 e forma de pagamento nula vira "Não identificado" | Mesmas regras de 2024 |
| `Dividir Coluna por Delimitador` até `Linhas Filtradas1` | Extrai o número de `Qtd` e descarta quantidade menor ou igual a zero | Mesmas regras de 2024 |
| `Colocar Cada Palavra Em Maiúscula` até `Valor Substituído4` | Padroniza `Status` e `Canal` | Mesmas regras de 2024 |
| `Tipo Alterado3` | `Vl Unit` como moeda | Inclui valores em texto no formato "R$ 1.234,56" |
| **`Coluna dividida`** | **Divide o desconto por 100** | **Em 2025, 10 significa 10%; em 2024, 0,10. Sem isso, a receita líquida fica errada** |
| `Personalização Adicionada` e `Personalização Adicionada1` | Cria `Receita Bruta` e `Vl do Desconto` | Mesma lógica de 2024 |
| `Duplicatas Removidas` | `Table.Distinct` na linha inteira | Exportação duplicada |

**Resultado esperado:** 42.415 linhas e 20.624 pedidos concluídos.

<details>
<summary>Ver código M</summary>

```m
let
    Fonte = Src_Vendas_2025,
    #"Linhas Superiores Removidas" = Table.Skip(Fonte,2),
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(#"Linhas Superiores Removidas", [PromoteAllScalars=true]),
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"Nº Pedido", type text}, {"Dt Venda", type any}, {"Cod Cliente", type text}, {"Cod Produto", type text}, {"Cod Vendedor", type text}, {"Cod Filial", type text}, {"Quantidade", type any}, {"Valor Unitário", type number}, {"Desconto (%)", Int64.Type}, {"Situação", type text}, {"Canal de Venda", type text}, {"Forma de Pagamento", type text}}),
    #"Colunas Renomeadas" = Table.RenameColumns(#"Tipo Alterado",{{"Nº Pedido", "Pedido"}, {"Dt Venda", "Data Venda"}, {"Cod Cliente", "ID Cliente"}, {"Cod Produto", "ID Produto"}, {"Cod Vendedor", "ID Vendedor"}, {"Cod Filial", "ID Filial"}, {"Quantidade", "Qtd"}, {"Valor Unitário", "Vl Unit"}, {"Desconto (%)", "Desconto %"}, {"Situação", "Status"}, {"Canal de Venda", "Canal"}, {"Forma de Pagamento", "Forma Pgto"}}),
    #"Linhas Filtradas" = Table.SelectRows(#"Colunas Renomeadas", each [Pedido] <> null and Text.Contains([Pedido], "PED-")),
    #"Tipo Alterado1" = Table.TransformColumnTypes(#"Linhas Filtradas",{{"Data Venda", type date}}),
    #"Texto em Maiúscula" = Table.TransformColumns(#"Tipo Alterado1",{{"ID Produto", Text.Upper, type text}}),
    #"Texto Aparado" = Table.TransformColumns(#"Texto em Maiúscula",{{"ID Produto", Text.Trim, type text}}),
    #"Valor Substituído" = Table.ReplaceValue(#"Texto Aparado",null,"V000",Replacer.ReplaceValue,{"ID Vendedor"}),
    #"Dividir Coluna por Delimitador" = Table.SplitColumn(Table.TransformColumnTypes(#"Valor Substituído", {{"Qtd", type text}}, "pt-BR"), "Qtd", Splitter.SplitTextByDelimiter(" ", QuoteStyle.Csv), {"Qtd.1", "Qtd.2"}),
    #"Tipo Alterado2" = Table.TransformColumnTypes(#"Dividir Coluna por Delimitador",{{"Qtd.1", Int64.Type}, {"Qtd.2", type text}}),
    #"Colunas Removidas" = Table.RemoveColumns(#"Tipo Alterado2",{"Qtd.2"}),
    #"Linhas Filtradas1" = Table.SelectRows(#"Colunas Removidas", each [Qtd.1] > 0),
    #"Valor Substituído1" = Table.ReplaceValue(#"Linhas Filtradas1",null,0,Replacer.ReplaceValue,{"Desconto %"}),
    #"Colocar Cada Palavra Em Maiúscula" = Table.TransformColumns(#"Valor Substituído1",{{"Status", Text.Proper, type text}}),
    #"Texto Aparado1" = Table.TransformColumns(#"Colocar Cada Palavra Em Maiúscula",{{"Status", Text.Trim, type text}}),
    #"Valor Substituído2" = Table.ReplaceValue(#"Texto Aparado1","Concluida","Concluída",Replacer.ReplaceText,{"Status"}),
    #"Colocar Cada Palavra Em Maiúscula1" = Table.TransformColumns(#"Valor Substituído2",{{"Canal", Text.Proper, type text}}),
    #"Texto Aparado2" = Table.TransformColumns(#"Colocar Cada Palavra Em Maiúscula1",{{"Canal", Text.Trim, type text}}),
    #"Valor Substituído3" = Table.ReplaceValue(#"Texto Aparado2","Loja Fisica","Loja Física",Replacer.ReplaceText,{"Canal"}),
    #"Valor Substituído4" = Table.ReplaceValue(#"Valor Substituído3","E-Commerce","Ecommerce",Replacer.ReplaceText,{"Canal"}),
    #"Valor Substituído5" = Table.ReplaceValue(#"Valor Substituído4",null,"Não identificado",Replacer.ReplaceValue,{"Forma Pgto"}),
    #"Colunas Renomeadas1" = Table.RenameColumns(#"Valor Substituído5",{{"Qtd.1", "Qtd"}}),
    #"Tipo Alterado3" = Table.TransformColumnTypes(#"Colunas Renomeadas1",{{"Vl Unit", Currency.Type}}),
    #"Coluna dividida" = Table.TransformColumns(#"Tipo Alterado3", {{"Desconto %", each _ / 100, type number}}),
    #"Personalização Adicionada" = Table.AddColumn(#"Coluna dividida", "Receita Bruta", each [Vl Unit] * [Qtd]),
    #"Personalização Adicionada1" = Table.AddColumn(#"Personalização Adicionada", "Vl do Desconto", each [Receita Bruta] * [#"Desconto %"]),
    #"Tipo Alterado4" = Table.TransformColumnTypes(#"Personalização Adicionada1",{{"Receita Bruta", Currency.Type}, {"Vl do Desconto", Currency.Type}}),
    #"Duplicatas Removidas" = Table.Distinct(#"Tipo Alterado4")
in
    #"Duplicatas Removidas"
```

</details>

---

## Fato_Vendas

Junta os dois anos e garante que **nenhuma venda fique sem cliente**.

| Etapa | O que faz | Por quê |
|---|---|---|
| `Fonte` | `Table.Combine` de `Stg_Vendas_2024` e `Stg_Vendas_2025` | Une os dois anos (79.701 linhas) |
| `Consultas Mescladas` e `Stg_Clientes Expandido` | Junção externa esquerda com `Stg_Clientes` pelo `ID Cliente` | Descobre quais vendas têm cliente que não existe no cadastro |
| `Coluna Condicional Adicionada` | Se não encontrou o cliente, usa `C00000` ("Não Cadastrado") | Cerca de 220 vendas têm ID inexistente; a receita não pode sumir |
| `Colunas Removidas` e `Tipo Alterado` | Remove as colunas auxiliares e deixa `ID Cliente Final` como texto | Mantém a fato limpa |
| `Colunas Reordenadas` | Define a ordem final das colunas | Organização |

<details>
<summary>Ver código M</summary>

```m
let
    Fonte = Table.Combine({Stg_Vendas_2024, Stg_Vendas_2025}),
    #"Consultas Mescladas" = Table.NestedJoin(Fonte, {"ID Cliente"}, Stg_Clientes, {"ID Cliente"}, "Stg_Clientes", JoinKind.LeftOuter),
    #"Stg_Clientes Expandido" = Table.ExpandTableColumn(#"Consultas Mescladas", "Stg_Clientes", {"ID Cliente"}, {"ID Cliente.1"}),
    #"Colunas Renomeadas" = Table.RenameColumns(#"Stg_Clientes Expandido",{{"ID Cliente.1", "ID Cliente Dim"}}),
    #"Coluna Condicional Adicionada" = Table.AddColumn(#"Colunas Renomeadas", "ID Cliente Final", each if [ID Cliente Dim] = null then "C00000" else [ID Cliente]),
    #"Colunas Removidas" = Table.RemoveColumns(#"Coluna Condicional Adicionada",{"ID Cliente", "ID Cliente Dim"}),
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Colunas Removidas",{{"ID Cliente Final", type text}}),
    #"Colunas Reordenadas" = Table.ReorderColumns(#"Tipo Alterado",{"Pedido", "Data Venda", "ID Cliente Final", "ID Produto", "ID Vendedor", "ID Filial", "Qtd", "Vl Unit", "Desconto %", "Status", "Canal", "Forma Pgto", "Receita Bruta", "Vl do Desconto"})
in
    #"Colunas Reordenadas"
```

</details>

---

## Stg_Clientes (Dim_Clientes)

**Entrada:** 4.040 linhas (40 duplicadas), tipo em "PF", "pf" e "Pessoa Física", UF em minúscula, cidade em maiúsculas ou com espaços, segmento vazio e datas de cadastro em texto.

| Etapa | O que faz | Por quê |
|---|---|---|
| `Colocar Cada Palavra Em Maiúscula`, `Valor Substituído` e `Valor Substituído1` | Padroniza `Tipo` para "Pessoa Física" e "Pessoa Jurídica" | Uma única grafia por valor |
| `Texto Aparado`, `Colocar Cada Palavra Em Maiúscula1` e `De minúsculo` | Padroniza `Cidade` ("Rio de Janeiro" e não "Rio De Janeiro") | Evita cidades duplicadas por caixa ou espaço |
| `Texto em Maiúscula` | `UF` em maiúsculas | Padronização |
| `Valor Substituído2` | Segmento vazio vira "Não Informado" | O cliente existe, só falta o segmento |
| `Tipo Alterado1` | Converte `Data Cadastro` para data | Parte vem em texto |
| `Duplicatas Removidas` | `Table.Distinct` por `ID Cliente` | A chave da dimensão precisa ser única |
| `Consulta Acrescentada` | Acrescenta a linha `C00000` ("Não Cadastrado") | Receber as vendas de clientes inexistentes no cadastro |

**Resultado esperado:** 4.001 linhas, todas com `ID Cliente` distinto.

<details>
<summary>Ver código M (Stg_Clientes)</summary>

```m
let
    Fonte = Src_Clientes,
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(Fonte, [PromoteAllScalars=true]),
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"ID Cliente", type text}, {"Nome", type text}, {"Tipo", type text}, {"Cidade", type text}, {"UF", type text}, {"Data Cadastro", type any}, {"Segmento", type text}}),
    #"Colocar Cada Palavra Em Maiúscula" = Table.TransformColumns(#"Tipo Alterado",{{"Tipo", Text.Proper, type text}}),
    #"Valor Substituído" = Table.ReplaceValue(#"Colocar Cada Palavra Em Maiúscula","Pf","Pessoa Física",Replacer.ReplaceText,{"Tipo"}),
    #"Valor Substituído1" = Table.ReplaceValue(#"Valor Substituído","Pj","Pessoa Jurídica",Replacer.ReplaceText,{"Tipo"}),
    #"Texto Aparado" = Table.TransformColumns(#"Valor Substituído1",{{"Cidade", Text.Trim, type text}}),
    #"Colocar Cada Palavra Em Maiúscula1" = Table.TransformColumns(#"Texto Aparado",{{"Cidade", Text.Proper, type text}}),
    #"De minúsculo" = Table.ReplaceValue(#"Colocar Cada Palavra Em Maiúscula1"," De "," de ",Replacer.ReplaceText,{"Cidade"}),
    #"Texto em Maiúscula" = Table.TransformColumns(#"De minúsculo",{{"UF", Text.Upper, type text}}),
    #"Valor Substituído2" = Table.ReplaceValue(#"Texto em Maiúscula",null,"Não Informado",Replacer.ReplaceValue,{"Segmento"}),
    #"Tipo Alterado1" = Table.TransformColumnTypes(#"Valor Substituído2",{{"Data Cadastro", type date}}),
    #"Duplicatas Removidas" = Table.Distinct(#"Tipo Alterado1", {"ID Cliente"}),
    #"Consulta Acrescentada" = Table.Combine({#"Duplicatas Removidas", Cliente_Sem_Cadastro})
in
    #"Consulta Acrescentada"
```

</details>

<details>
<summary>Ver código M (Cliente_Sem_Cadastro, tabela de apoio)</summary>

Linha digitada: `C00000` · `Não Cadastrado` · `Não Informado` (tipo, cidade, UF e segmento).

```m
let
    Fonte = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("i45WcjYAASUdJb/Di/MVnBNTEotLihJT8mEinnlp+UW5ZArExgIA", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [#"ID Cliente" = _t, Nome = _t, Tipo = _t, Cidade = _t, UF = _t, Segmento = _t]),
    #"Tipo Alterado" = Table.TransformColumnTypes(Fonte,{{"ID Cliente", type text}, {"Nome", type text}})
in
    #"Tipo Alterado"
```

</details>

---

## Stg_Vendedores (Dim_Vendedores)

**Entrada:** 42 linhas (2 duplicadas), nomes com espaços extras (inclusive duplos, no meio) e datas de admissão em texto.

| Etapa | O que faz | Por quê |
|---|---|---|
| `Texto Aparado` | Remove espaços do começo e do fim de `Nome` e `Gerente` | Padronização |
| `Espaço duplo` | Troca dois espaços por um no `Nome` | O `Trim` não resolve espaço duplo no meio |
| `Tipo Alterado1` | Converte `Data Admissão` para data | Parte vem em texto |
| `Duplicatas Removidas` | `Table.Distinct` por `ID Vendedor` | Chave única |
| `Consulta Acrescentada` | Acrescenta `V000` ("Não Identificado") | Recebe as vendas sem vendedor |

**Resultado esperado:** 41 linhas.

<details>
<summary>Ver código M (Stg_Vendedores)</summary>

```m
let
    Fonte = Src_Vendedores,
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(Fonte, [PromoteAllScalars=true]),
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"ID Vendedor", type text}, {"Nome", type text}, {"ID Filial", type text}, {"Gerente", type text}, {"Data Admissão", type any}}),
    #"Texto Aparado" = Table.TransformColumns(#"Tipo Alterado",{{"Nome", Text.Trim, type text}, {"Gerente", Text.Trim, type text}}),
    #"Espaço duplo" = Table.ReplaceValue(#"Texto Aparado","  "," ",Replacer.ReplaceText,{"Nome"}),
    #"Tipo Alterado1" = Table.TransformColumnTypes(#"Espaço duplo",{{"Data Admissão", type date}}),
    #"Duplicatas Removidas" = Table.Distinct(#"Tipo Alterado1", {"ID Vendedor"}),
    #"Consulta Acrescentada" = Table.Combine({#"Duplicatas Removidas", Vendedor_Sem_Cadastro})
in
    #"Consulta Acrescentada"
```

</details>

<details>
<summary>Ver código M (Vendedor_Sem_Cadastro, tabela de apoio)</summary>

Linha digitada: `V000` · `Não Identificado` · `Não Identificado` (filial e gerente).

```m
let
    Fonte = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("i45WCjMwMFDSUfI7vDhfwTMlNa8kMy0zOTEln2ix2FgA", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [#"ID Vendedor" = _t, Nome = _t, #"ID Filial" = _t, Gerente = _t]),
    #"Tipo Alterado" = Table.TransformColumnTypes(Fonte,{{"ID Vendedor", type text}, {"Nome", type text}, {"ID Filial", type text}, {"Gerente", type text}})
in
    #"Tipo Alterado"
```

</details>

---

## Stg_Filiais (Dim_Filiais)

**Entrada:** 9 linhas (1 duplicada), região em "sudeste", "SUDESTE" e "Sudeste", e um nome de filial com espaço no fim.

| Etapa | O que faz | Por quê |
|---|---|---|
| `Duplicatas Removidas` | `Table.Distinct` por `ID Filial` | Chave única |
| `Colocar Cada Palavra Em Maiúscula` | `Região` em formato padrão | Evita "Sudeste" e "sudeste" como valores distintos |
| `Texto Aparado` | Remove o espaço do fim do nome da `Filial` | Padronização |

**Resultado esperado:** 8 linhas e 2 regiões.

<details>
<summary>Ver código M</summary>

```m
let
    Fonte = Src_Filiais,
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(Fonte, [PromoteAllScalars=true]),
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"ID Filial", type text}, {"Filial", type text}, {"Cidade", type text}, {"UF", type text}, {"Região", type text}}),
    #"Duplicatas Removidas" = Table.Distinct(#"Tipo Alterado", {"ID Filial"}),
    #"Colocar Cada Palavra Em Maiúscula" = Table.TransformColumns(#"Duplicatas Removidas",{{"Região", Text.Proper, type text}}),
    #"Texto Aparado" = Table.TransformColumns(#"Colocar Cada Palavra Em Maiúscula",{{"Filial", Text.Trim, type text}})
in
    #"Texto Aparado"
```

</details>

---

## Stg_Produtos (Dim_Produtos)

**Entrada:** 126 linhas (6 duplicadas), categorias sem acento ou em maiúsculas e custo unitário em texto ("R$ 1.234,56") em parte das linhas.

| Etapa | O que faz | Por quê |
|---|---|---|
| `Tipo Alterado` | Converte custo e preço para número | O custo em texto com "R$" é convertido pela localidade pt-BR |
| `Colocar Cada Palavra Em Maiúscula` e `E em minúsculo` | Padroniza a caixa da `Categoria` ("Papelaria e Escritório") | Variações de maiúsculas e minúsculas |
| `Coluna Condicional Adicionada` até `Colunas Renomeadas` | Restaura os acentos das categorias escritas sem acento | O M não remove nem adiciona acentos sozinho |
| `Tipo Alterado1` | Custo e preço como moeda (decimal fixo) | Valores monetários |
| `Duplicatas Removidas` | `Table.Distinct` por `ID Produto` | Chave única |
| `Colunas Reordenadas` | Coloca categoria e subcategoria juntas | Organização |

**Resultado esperado:** 120 produtos, 6 categorias, 27 subcategorias e 7 fornecedores.

<details>
<summary>Ver código M</summary>

```m
let
    Fonte = Src_Produtos,
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(Fonte, [PromoteAllScalars=true]),
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"ID Produto", type text}, {"Produto", type text}, {"Categoria", type text}, {"Subcategoria", type text}, {"Fornecedor", type text}, {"Custo Unitário", type number}, {"Preço de Tabela", type number}}),
    #"Colocar Cada Palavra Em Maiúscula" = Table.TransformColumns(#"Tipo Alterado",{{"Categoria", Text.Proper, type text}}),
    #"E em minúsculo" = Table.ReplaceValue(#"Colocar Cada Palavra Em Maiúscula", " E "," e ", Replacer.ReplaceText,{"Categoria"}),
    #"Coluna Condicional Adicionada" = Table.AddColumn(#"E em minúsculo", "Categoria1", each if [Categoria] = "Eletronicos" then "Eletrônicos" else if [Categoria] = "Informatica" then "Informática" else if [Categoria] = "Moveis" then "Móveis" else if [Categoria] = "Papelaria e Escritorio" then "Papelaria e Escritório" else [Categoria]),
    #"Colunas Removidas" = Table.RemoveColumns(#"Coluna Condicional Adicionada",{"Categoria"}),
    #"Colunas Renomeadas" = Table.RenameColumns(#"Colunas Removidas",{{"Categoria1", "Categoria"}}),
    #"Tipo Alterado1" = Table.TransformColumnTypes(#"Colunas Renomeadas",{{"Custo Unitário", Currency.Type}, {"Preço de Tabela", Currency.Type}, {"Categoria", type text}}),
    #"Duplicatas Removidas" = Table.Distinct(#"Tipo Alterado1", {"ID Produto"}),
    #"Colunas Reordenadas" = Table.ReorderColumns(#"Duplicatas Removidas",{"ID Produto", "Produto", "Subcategoria", "Categoria", "Fornecedor", "Custo Unitário", "Preço de Tabela"})
in
    #"Colunas Reordenadas"
```

</details>

---

## Stg_Metas_2024 e Stg_Metas_2025

**Entrada:** uma aba por ano, em **formato largo** (um mês por coluna), com 3 linhas de título, uma **linha TOTAL** no fim e meses como texto ("jan/24").

| Etapa | O que faz | Por quê |
|---|---|---|
| `Linhas Superiores Removidas` e `Linhas Inferiores Removidas` | Remove as 3 linhas de título e a linha TOTAL (última) | A linha TOTAL entraria no `Unpivot` como se fosse uma filial e dobraria a meta |
| `Cabeçalhos Promovidos` e `Tipo Alterado` | Promove o cabeçalho e tipa as colunas de mês como inteiro | Preparação para o `Unpivot` |
| `Outras Colunas Não Dinâmicas` | **Unpivot** das 12 colunas de mês, mantendo `ID Filial` e `Filial` | Transforma a tabela larga em uma linha por filial e mês |
| `Colunas Removidas` | Remove `Filial` (o nome vem da `Dim_Filiais`) | Mantém o modelo em estrela |
| `Tipo Alterado1` | Converte o texto "jan/24" para **data** (dia 1) e a meta para moeda | Permite ligar com `Dim_Calendario` |
| `Colunas Renomeadas` | `Atributo` vira `Mês` e `Valor` vira `Meta` | Nomes finais; precisam ser iguais nos dois anos |

**Resultado esperado:** 96 linhas por ano. Soma de `Meta`: R$ 17.966.000 em 2024 e R$ 21.890.000 em 2025.

> **Atenção:** a conversão de "jan/24" em data depende da **localidade do Power BI** (pt-BR). Veja as limitações conhecidas no `README`.

<details>
<summary>Ver código M (Stg_Metas_2024)</summary>

```m
let
    Fonte = Src_Metas_2024,
    #"Linhas Superiores Removidas" = Table.Skip(Fonte,3),
    #"Linhas Inferiores Removidas" = Table.RemoveLastN(#"Linhas Superiores Removidas",1),
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(#"Linhas Inferiores Removidas", [PromoteAllScalars=true]),
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"ID Filial", type text}, {"Filial", type text}, {"jan/24", Int64.Type}, {"fev/24", Int64.Type}, {"mar/24", Int64.Type}, {"abr/24", Int64.Type}, {"mai/24", Int64.Type}, {"jun/24", Int64.Type}, {"jul/24", Int64.Type}, {"ago/24", Int64.Type}, {"set/24", Int64.Type}, {"out/24", Int64.Type}, {"nov/24", Int64.Type}, {"dez/24", Int64.Type}}),
    #"Outras Colunas Não Dinâmicas" = Table.UnpivotOtherColumns(#"Tipo Alterado", {"ID Filial", "Filial"}, "Atributo", "Valor"),
    #"Colunas Reordenadas" = Table.ReorderColumns(#"Outras Colunas Não Dinâmicas",{"ID Filial", "Filial", "Valor", "Atributo"}),
    #"Colunas Removidas" = Table.RemoveColumns(#"Colunas Reordenadas",{"Filial"}),
    #"Tipo Alterado1" = Table.TransformColumnTypes(#"Colunas Removidas",{{"Atributo", type date}, {"Valor", Currency.Type}}),
    #"Colunas Renomeadas" = Table.RenameColumns(#"Tipo Alterado1",{{"Atributo", "Mês"}, {"Valor", "Meta"}})
in
    #"Colunas Renomeadas"
```

</details>

<details>
<summary>Ver código M (Stg_Metas_2025)</summary>

```m
let
    Fonte = Src_Metas_2025,
    #"Linhas Superiores Removidas" = Table.Skip(Fonte,3),
    #"Linhas Inferiores Removidas" = Table.RemoveLastN(#"Linhas Superiores Removidas",1),
    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(#"Linhas Inferiores Removidas", [PromoteAllScalars=true]),
    #"Tipo Alterado" = Table.TransformColumnTypes(#"Cabeçalhos Promovidos",{{"ID Filial", type text}, {"Filial", type text}, {"jan/25", Int64.Type}, {"fev/25", Int64.Type}, {"mar/25", Int64.Type}, {"abr/25", Int64.Type}, {"mai/25", Int64.Type}, {"jun/25", Int64.Type}, {"jul/25", Int64.Type}, {"ago/25", Int64.Type}, {"set/25", Int64.Type}, {"out/25", Int64.Type}, {"nov/25", Int64.Type}, {"dez/25", Int64.Type}}),
    #"Outras Colunas Não Dinâmicas" = Table.UnpivotOtherColumns(#"Tipo Alterado", {"ID Filial", "Filial"}, "Atributo", "Valor"),
    #"Colunas Removidas" = Table.RemoveColumns(#"Outras Colunas Não Dinâmicas",{"Filial"}),
    #"Colunas Reordenadas" = Table.ReorderColumns(#"Colunas Removidas",{"ID Filial", "Valor", "Atributo"}),
    #"Tipo Alterado1" = Table.TransformColumnTypes(#"Colunas Reordenadas",{{"Atributo", type date}, {"Valor", Currency.Type}}),
    #"Colunas Renomeadas" = Table.RenameColumns(#"Tipo Alterado1",{{"Valor", "Meta"}, {"Atributo", "Mês"}}),
    #"Linhas Classificadas" = Table.Sort(#"Colunas Renomeadas",{{"Mês", Order.Ascending}, {"ID Filial", Order.Ascending}})
in
    #"Linhas Classificadas"
```

</details>

---

## Fato_Metas

Acrescenta `Stg_Metas_2024` e `Stg_Metas_2025` (*Acrescentar Consultas como Novas*), o equivalente a `Table.Combine({Stg_Metas_2024, Stg_Metas_2025})`. Colunas finais: `ID Filial`, `Meta` e `Mês`, com **192 linhas** e soma de R$ 39.856.000.

---

## Dim_Calendario

Tabela de datas **contínua, de 01/01/2024 a 31/12/2025 (731 dias)**, gerada a partir da menor e da maior data de `Fato_Vendas` (o calendário se estende sozinho quando entram dados de novos anos). As colunas de data (`Ano`, `Mês`, `Nome do Mês`, `Trimestre`, `Dia da Semana`, `Nome do Dia`) foram criadas pela interface do Power Query, e `Início do Mês` com `Date.StartOfMonth([Data])`.

No modelo, a tabela está marcada como **tabela de datas** (coluna `Data`), e `Nome do Mês` é classificado por `Mês`.

```m
let
   tabela_vendas = List.Buffer(Fato_Vendas[Data Venda]),
   min_date = List.Min(tabela_vendas),
   max_date = List.Max(tabela_vendas),
   min_year = Date.Year(min_date),
   max_year = Date.Year(max_date),
   initial_date = #date(min_year,1,1),
   end_date = #date(max_year,12,31),

   Duration = Duration.Days(end_date - initial_date) + 1,

   Fonte = List.Dates(initial_date,Duration,#duration(1,0,0,0))
   // ... em seguida: conversão para tabela, tipo Data e as colunas de data
in
   Fonte
```

> O trecho acima mostra a geração da lista de datas. As etapas seguintes (conversão para tabela e colunas de data) estão resumidas no parágrafo anterior.

---

## Consultas de fonte (`Src_`)

As oito consultas de fonte apenas leem o arquivo e a aba, **sem nenhum tratamento**, apontando para o parâmetro `dados`. Padrão:

```m
let
    Origem = Excel.Workbook(File.Contents(dados & "\vendas_2024.xlsx"), null, true),
    Vendas_Sheet = Origem{[Item="Vendas",Kind="Sheet"]}[Data]
in
    Vendas_Sheet
```

| Consulta | Arquivo | Aba |
|---|---|---|
| `Src_Vendas_2024` / `Src_Vendas_2025` | `vendas_2024.xlsx` / `vendas_2025.xlsx` | Vendas |
| `Src_Clientes`, `Src_Filiais`, `Src_Produtos`, `Src_Vendedores` | `cadastros.xlsx` | Clientes, Filiais, Produtos, Vendedores |
| `Src_Metas_2024` / `Src_Metas_2025` | `metas.xlsx` | Metas 2024 / Metas 2025 |
