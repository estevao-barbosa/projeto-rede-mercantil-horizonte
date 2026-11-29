# Dashboard de Vendas, Metas e Margem | Rede Mercantil Horizonte

Relatório gerencial em **Power BI** construído a partir de arquivos Excel com dados sujos: ETL em **Power Query**, modelo em **estrela**, **38 medidas de negócio e 6 de títulos dinâmicos em DAX** e **5 páginas** de análise com navegação por botões.

> **Transparência:** este é um **projeto de estudo**. Os dados são **fictícios** (gerados para treino) e o escopo e as regras de negócio partem de um **enunciado de exercício**. O tratamento, o modelo, o DAX e o relatório foram feitos por mim, e os resultados foram **validados contra os números de referência do enunciado**.

---

## Perguntas de negócio

1. Como estão as vendas e a margem em relação ao ano anterior e à meta?
2. Quais filiais, categorias, produtos, vendedores e canais puxam o resultado?
3. Onde estão os desvios (descontos, cancelamentos e devoluções)?

## Prévia

| | |
|---|---|
| ![Visão Executiva](docs/paginas/01_visao_executiva.png) | ![Meta x Realizado](docs/paginas/02_meta_x_realizado.png) |
| ![Produtos e Categorias](docs/paginas/03_produtos_e_categorias.png) | ![Vendedores e Canais](docs/paginas/04_vendedores_e_canais.png) |
| ![Qualidade da Operação](docs/paginas/05_qualidade_da_operacao.png) | [Relatório completo em PDF](docs/relatorio.pdf) |

## Resultados principais

| Indicador | 2024 | 2025 | Total |
|---|---|---|---|
| Receita líquida | R$ 17.832.118 | R$ 21.549.283 | R$ 39.381.402 |
| Margem de lucro (% da receita líquida) | 28,09% | 31,37% | 29,89% |
| Pedidos concluídos | 18.413 | 20.624 | 39.037 |
| Ticket médio | R$ 968,45 | R$ 1.044,86 | R$ 1.008,82 |
| Atingimento da meta | 99,25% | 98,44% | 98,81% |
| Taxa de cancelamento | 4,98% | 5,19% | 5,09% |
| Taxa de devolução | 2,95% | 3,15% | 3,05% |

## Insights

- **Crescimento:** a receita líquida cresceu **20,85%** de 2024 para 2025, e a margem subiu de 28,09% para 31,37%. Dezembro/2025 foi **53% acima** da média mensal do ano.
- **Meta:** a rede ficou em **98,81%** da meta acumulada. Só **Horizonte Vitória** a superou (100,30%). **Serra e Rio de Janeiro** respondem por **57% do gap** total (-R$ 269,9 mil de -R$ 474,6 mil) e têm os menores atingimentos (97,12% e 97,80%).
- **Mix de produtos:** Eletrodomésticos, Informática e Eletrônicos geram **58,4% da receita**, mas só **45,5% do lucro**, com margens de 21% a 25%. **Papelaria** tem a maior margem (43,5%) e a menor participação (9,9%). **Móveis** é a categoria que mais gera lucro (23,8% do total).
- **Canais:** a **Loja Física** responde por 54,7% da receita, e o **ticket médio é praticamente igual em todos os canais** (de R$ 988 a R$ 1.015): o canal muda o volume, não o valor do pedido.
- **Pagamento:** cartão de crédito representa 43,8% da receita, e crédito mais Pix somam 67,9%.
- **Vendedores:** os 10 melhores respondem por cerca de 33% da receita. Há **R$ 777,7 mil (2%)** em vendas sem vendedor identificado.
- **Operação:** cancelamento (5,09%) e devolução (3,05%) são **estáveis e semelhantes entre filiais** (4,8% a 5,3% e 2,6% a 3,3%). A oscilação mensal por filial é, em grande parte, ruído estatístico: cada filial-mês tem de 250 a 430 pedidos.
- **Desconto:** o desconto médio é estável, em torno de **5% da receita bruta** (4,8% a 5,2% ao mês), e a margem também não oscila.

## Arquitetura

```mermaid
flowchart LR
    A[4 arquivos Excel<br/>vendas 2024/2025, cadastros, metas] --> B[Power Query<br/>Fonte > Staging > Dimensões e Fatos]
    B --> C[Modelo estrela<br/>2 fatos + 5 dimensões]
    C --> D[DAX<br/>38 medidas + 6 títulos]
    D --> E[Relatório Power BI<br/>5 páginas]
```

![Modelo estrela](docs/modelo_estrela.png)

**Tabelas do modelo**

| Tipo | Tabela | Granularidade |
|---|---|---|
| Fato | `Fato_Vendas` | Uma linha por item de pedido (79.701 linhas) |
| Fato | `Fato_Metas` | Uma linha por filial e mês (192 linhas) |
| Dimensão | `Dim_Calendario` | Um dia (01/01/2024 a 31/12/2025, 731 dias) |
| Dimensão | `Dim_Clientes` | Cliente (4.001, incluindo o "Não Cadastrado") |
| Dimensão | `Dim_Produtos` | Produto (120) |
| Dimensão | `Dim_Vendedores` | Vendedor (41, incluindo o "Não Identificado") |
| Dimensão | `Dim_Filiais` | Filial (8) |

Todos os relacionamentos são **1 para muitos, em uma direção** (da dimensão para a fato). Não há relacionamento entre dimensões. `Dim_Calendario[Data]` filtra `Fato_Vendas` e `Fato_Metas`, e `Dim_Filiais` também filtra as duas fatos.

## Dados de entrada e problemas tratados

Os arquivos foram feitos para se comportar como exportações reais de ERP: **sujos, inconsistentes e com armadilhas**. O que encontrei e a decisão que tomei (código em [`docs/consultas_power_query.md`](docs/consultas_power_query.md)):

| Problema | Onde | Decisão |
|---|---|---|
| Linhas de título e rodapé do ERP no topo e no fim (3 no 2024, 2 no 2025, rodapé "Total de registros") | Vendas, Metas | Removidas antes de promover o cabeçalho; só ficam linhas que começam com `PED-` |
| Nomes de colunas diferentes entre 2024 e 2025 | Vendas | Renomeados para o mesmo padrão antes de acrescentar |
| Duplicatas exatas (≈ 450 em 2024 e ≈ 510 em 2025) | Vendas | Removidas (`Table.Distinct`) |
| Quantidade zero ou negativa (≈ 150 e ≈ 170) | Vendas | Linhas descartadas (erro de lançamento) |
| Quantidade como texto ("3 un") e datas em texto | Vendas | Texto extraído para número; datas convertidas |
| Valor unitário em texto ("1234,56", "R$ 1.234,56") | Vendas | Convertido com a localidade pt-BR |
| **Desconto em escalas diferentes** (0,10 em 2024; 10 em 2025; "10%" em texto) | Vendas | Padronizado como fração (2025 dividido por 100) |
| Desconto vazio | Vendas | Tratado como 0% |
| Vendedor vazio (≈ 2% das vendas) | Vendas | Vira `V000`, com a linha "Não Identificado" na dimensão (a receita não some) |
| Forma de pagamento vazia (≈ 2%) | Vendas | "Não identificado" |
| Cliente da venda inexistente no cadastro (≈ 220 vendas) | Vendas | Associado ao cliente `C00000` ("Não Cadastrado") |
| Status, canal e ID de produto em variações de caixa, acento e espaço | Vendas | Padronizados (3 status, 4 canais, 120 produtos) |
| Produtos, clientes, vendedores e filiais com cadastros duplicados | Cadastros | Duplicatas removidas por chave |
| Categoria sem acento ou em maiúsculas; custo em texto com "R$" | Produtos | Padronizadas; custo convertido |
| Tipo (PF/PJ), UF, cidade e segmento inconsistentes | Clientes | Padronizados; segmento vazio vira "Não Informado" |
| Metas em formato largo (um mês por coluna), com linha TOTAL e meses em texto ("jan/24") | Metas | Linha TOTAL removida, `Unpivot` das colunas e conversão do mês para data (dia 1) |

## Medidas DAX

38 medidas de negócio organizadas em: **básicas** (receita, desconto, custo, lucro, margem, pedidos, ticket), **operação** (cancelamento e devolução), **inteligência de tempo** (ano anterior, YoY, acumulado no ano, mês anterior, média móvel de 3 meses), **meta** (atingimento, gap, cor do status), **análise** (participação, ranking) e 6 medidas de **título dinâmico**. A documentação completa, com código, explicação e valor de conferência, está em [`docs/medidas_dax.md`](docs/medidas_dax.md).

## Páginas do relatório

1. **Visão Executiva:** cartões de KPI, lucro do mês contra o mês anterior com variação, receita líquida contra o ano anterior (com as médias anuais) e tabela mensal com média móvel de 3 meses. Segmentações de categoria e filial e botões de ano (2024 e 2025).
2. **Meta x Realizado:** receita contra meta por filial, gap em R$ (cascata) e matriz de atingimento por filial e mês com formatação condicional.
3. **Produtos e Categorias:** participação na receita, margem por categoria e subcategoria (matriz expansível), participação no lucro e top 10 produtos por margem em R$.
4. **Vendedores e Canais:** ranking de vendedores, receita por canal, por forma de pagamento e ticket médio por canal.
5. **Qualidade da Operação:** composição da receita bruta (desconto, custo e lucro) e taxas de cancelamento e devolução por filial e mês.

Os títulos das páginas são dinâmicos e mostram o ano e a cidade selecionados.

### Navegação

A navegação entre as páginas é feita por botões, sem depender das abas do Power BI:

| Página | Botões |
|---|---|
| 1. Visão Executiva | Seta para a direita (próxima página) e **Ir Para o Final do Relatório** |
| 2, 3 e 4 | Seta para a esquerda (volta uma página) e seta para a direita (avança uma página) |
| 5. Qualidade da Operação | Seta para a esquerda (volta uma página) e **Ir Para o Começo do Relatório** |

Todas as páginas têm os botões **2024** e **2025** no canto superior direito para filtrar o ano.

### Tema e paleta de cores

O relatório usa um tema escuro próprio, em [`relatorio/Tema_Horizonte_Dark.json`](relatorio/Tema_Horizonte_Dark.json) (fundo `#1E1E1E`, cartões e visuais `#2B2B2B`). A paleta de dados segue a mesma ordem das cores dos gráficos:

| Cor | Hex | Uso principal |
|---|---|---|
| 1 | `#00468C` | Receita líquida, desconto, meta atingida |
| 2 | `#B47E00` | Meta, ano anterior, custo |
| 3 | `#B687AC` | Linhas de variação e atingimento, lucro |
| 4 | `#F6DB7B` | Apoio |
| 5 | `#FB8281` | Apoio |
| 6 | `#8FB8DE` | Apoio |
| 7 | `#F4D25A` | Apoio |
| 8 | `#A4DDEE` | Apoio |

Para aplicar o tema em outro arquivo: *Exibir > Temas > Procurar temas*.

## Validação

Conferi o relatório contra os números de referência do enunciado, e todos bateram:

| Conferência | Resultado |
|---|---|
| Linhas após a limpeza (Vendas 2024 / 2025) | 37.286 / 42.415 (`Fato_Vendas`: 79.701) |
| Receita líquida 2024 / 2025 | R$ 17.832.118,41 / R$ 21.549.283,28 |
| Meta total 2024 / 2025 | R$ 17.966.000 / R$ 21.890.000 |
| `Dim_Clientes` / `Fato_Metas` | 4.001 / 192 linhas |
| Média móvel de jan/2025 | R$ 1.897.443 (média de nov/24, dez/24 e jan/25) |

## Como reproduzir

1. Baixe esta pasta (inclui os arquivos Excel em `dados/`).
2. Abra `relatorio/relatorio_vendas.pbix` no **Power BI Desktop**.
3. Se aparecer erro de arquivo não encontrado: *Transformar dados > Gerenciar parâmetros*, altere o parâmetro **`dados`** para a pasta onde estão os Excel (por exemplo, `C:\projeto_bi_vendas\dados`, sem barra no final) e clique em **Atualizar**.

## Estrutura do repositório

```
projeto-rede-mercantil-horizonte/
├── README.md
├── dados/                      (4 arquivos Excel, todos fictícios)
├── relatorio/                  (.pbix e tema JSON)
└── docs/
    ├── modelo_estrela.png
    ├── paginas/                (um print por página)
    ├── relatorio.pdf
    ├── medidas_dax.md
    └── consultas_power_query.md
```

## Limitações conhecidas e próximos passos

- **Segmentação de ano:** a página 1 usa seleção única (as comparações de tempo precisam de um ano só) e abre em 2025. As páginas 2 a 5 abrem em "Todos os anos" e **não sincronizam** a segmentação com as demais. Nessas páginas, as linhas por mês somam 2024 e 2025.
- **Interatividade a acrescentar:** drill-through por filial, tooltip personalizado e variação contra o ano anterior no cartão de receita.
- **Conversão do mês das metas** (texto "jan/24" para data) usa a **localidade do Power BI** (pt-BR). Em outro computador com localidade diferente, pode interpretar o mês de outra forma. A alternativa é montar a data com `#date(ano, mês, 1)`.
- **Calendário dinâmico:** `Dim_Calendario` é gerada a partir das datas de `Fato_Vendas` e fica dependente dela.
- **Metas:** só existem por filial e mês. Em visuais por categoria, vendedor ou canal, não devem ser usadas.
- **Taxas por filial e mês** vêm de poucos pedidos (250 a 430). A oscilação mensal não deve ser lida como tendência.

## Tecnologias

Power BI Desktop · Power Query (M) · DAX · Modelagem dimensional (esquema estrela) · Excel (fonte de dados)

## Autor

**Estêvão** · [LinkedIn](https://www.linkedin.com/in/estevao-tannus-barbosa/) · [GitHub](github.com/estevao-barbosa)
