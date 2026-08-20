# Notebook

### M
# Tratamento Integrado das Bases — VAI Store

## Objetivo

Este notebook consolida o tratamento das quatro bases utilizadas no projeto:

- Vendas;
- Disponibilidade;
- Histórico de Lead Time;
- Promoções.

O objetivo é aplicar um processo padronizado de qualidade de dados, garantindo
consistência de nomes, tipos, datas, SKUs, valores ausentes e duplicidades antes
da integração das bases e das etapas de modelagem.

Os valores extremos são identificados, mas não removidos automaticamente, pois
podem representar eventos reais de negócio, como picos de demanda ou atrasos
logísticos.

### M
## 1. Carregamento das bases

### C
`python
import pandas as pd
import numpy as np
import re
import seaborn as sns
import matplotlib.pyplot as plt

pd.set_option("display.max_columns", None)
pd.set_option("display.float_format", lambda x: f"{x:,.3f}")
`

### M
Carrega os quatro arquivos CSV originais (vendas, disponibilidade, lead time e promoções), mantendo o separador `;` e o encoding `utf-8-sig` usados pelo processo de anonimização.

### C
`python
# Caminhos dos arquivos

PATH_VENDAS = "dados/VendasBootcamp_ANON.csv"
PATH_DISP = "dados/DisponibilidadeBootcamp_ANON.csv"
PATH_LEAD = "dados/HistoricoLeadBootcamp_ANON.csv"
PATH_PROMO = "dados/BASE_PROMOCOES_BOOTCAMP_ANON.csv"

# PATH_VENDAS = "VendasBootcamp_ANON.csv"
# PATH_DISP = "DisponibilidadeBootcamp_ANON.csv"
# PATH_LEAD = "HistoricoLeadBootcamp_ANON.csv"
# PATH_PROMO = "BASE_PROMOCOES_BOOTCAMP_ANON.csv"


# Carregamento

df_vendas = pd.read_csv(
    PATH_VENDAS,
    sep=";",
    encoding="utf-8-sig"
)

df_disp = pd.read_csv(
    PATH_DISP,
    sep=";",
    encoding="utf-8-sig"
)

df_lead = pd.read_csv(
    PATH_LEAD,
    sep=";",
    encoding="utf-8-sig"
)

df_promo = pd.read_csv(
    PATH_PROMO,
    sep=";",
    encoding="utf-8-sig"
)
`

### M
Confere a volumetria inicial (linhas x colunas) de cada base recém-carregada.

### C
`python
bases = {
    "Vendas": df_vendas,
    "Disponibilidade": df_disp,
    "Lead Time": df_lead,
    "Promoções": df_promo
}

for nome, base in bases.items():
    print(
        f"{nome:20s} | "
        f"{base.shape[0]:>6} linhas | "
        f"{base.shape[1]:>2} colunas"
    )
`

### M
## 2. Padronização de colunas e variáveis

### M
Função utilitária para padronizar os nomes das colunas: remove acentuação, converte para maiúsculas, troca espaços por `_` e o símbolo `%` por `PERC`. Em seguida, ela é aplicada às quatro bases.

### C
`python
import unicodedata

def padronizar_colunas(df):
    df = df.copy()

    novas_colunas = []

    for coluna in df.columns:

        # Remove acentos
        coluna = unicodedata.normalize(
            "NFKD", coluna
        ).encode(
            "ascii", "ignore"
        ).decode("utf-8")

        # Maiúsculas
        coluna = coluna.upper().strip()

        # Espaços -> _
        coluna = coluna.replace(" ", "_")

        # Caracteres especiais
        coluna = coluna.replace("%", "PERC")

        novas_colunas.append(coluna)

    df.columns = novas_colunas

    return df
`

### C
`python
df_vendas = padronizar_colunas(df_vendas)
df_disp = padronizar_colunas(df_disp)
df_lead = padronizar_colunas(df_lead)
df_promo = padronizar_colunas(df_promo)
`

### M
Uniformiza o nome da coluna de descrição do produto entre as bases (todas passam a se chamar `PRODUTO`), já que cada arquivo original usa um rótulo diferente para o mesmo campo.

### C
`python
df_vendas.rename(
    columns={"NOME_DO_PRODUTO": "PRODUTO"},
    inplace=True
)

df_disp.rename(
    columns={"DESCRICAO": "PRODUTO"},
    inplace=True
)

df_lead.rename(
    columns={"DESCRICAO": "PRODUTO"},
    inplace=True
)
`

### M
Função de diagnóstico que resume, para uma base: nº de linhas/colunas, nulos por coluna, duplicidades completas, SKUs únicos e tipos de dado. Aplicada às quatro bases para o diagnóstico inicial de qualidade.

### C
`python
def diagnostico_base(df, nome):

    print("=" * 60)
    print(nome.upper())
    print("=" * 60)

    print(f"Linhas: {df.shape[0]}")
    print(f"Colunas: {df.shape[1]}")

    print("\nNulos:")
    print(df.isna().sum())

    print("\nDuplicidades completas:")
    print(df.duplicated().sum())

    if "SKU" in df.columns:
        print("\nSKUs únicos:")
        print(df["SKU"].nunique())

    print("\nTipos:")
    print(df.dtypes)
`

### C
`python
diagnostico_base(df_vendas, "Vendas")
diagnostico_base(df_disp, "Disponibilidade")
diagnostico_base(df_lead, "Lead Time")
diagnostico_base(df_promo, "Promoções")
`

### M
Padroniza o campo `SKU` (string, sem espaços, maiúsculo) em todas as bases, garantindo chaves compatíveis para os merges das próximas etapas.

### C
`python
for df in [
    df_vendas,
    df_disp,
    df_lead,
    df_promo
]:

    df["SKU"] = (
        df["SKU"]
        .astype("string")
        .str.strip()
        .str.upper()
    )
`

### C
`python
# Convertendo colunas de alta cardinalidade para "category" para economizar RAM
if "FORNECEDOR" in df_lead.columns:
    df_lead["FORNECEDOR"] = df_lead["FORNECEDOR"].astype("category")

if "CATEGORIA" in df_disp.columns:
    df_disp["CATEGORIA"] = df_disp["CATEGORIA"].astype("category")

`

### M
Verifica se os SKUs seguem o padrão esperado `SKU_####` e quantos registros fogem desse padrão em cada base.

### C
`python
for nome, df in {
    "Vendas": df_vendas,
    "Disponibilidade": df_disp,
    "Lead Time": df_lead,
    "Promoções": df_promo
}.items():

    padrao_sku = df["SKU"].str.match(
        r"^SKU_\d{4}$",
        na=False
    )

    print(
        nome,
        "| SKUs:",
        df["SKU"].nunique(),
        "| Fora do padrão:",
        (~padrao_sku).sum()
    )
`

### M
Remove espaços extras do nome do produto (`PRODUTO`) em todas as bases.

### C
`python
for df in [
    df_vendas,
    df_disp,
    df_lead,
    df_promo
]:

    df["PRODUTO"] = (
        df["PRODUTO"]
        .astype("string")
        .str.strip()
    )
`

### C
`python
# Convertendo colunas de alta cardinalidade para "category" para economizar RAM
if "FORNECEDOR" in df_lead.columns:
    df_lead["FORNECEDOR"] = df_lead["FORNECEDOR"].astype("category")

if "CATEGORIA" in df_disp.columns:
    df_disp["CATEGORIA"] = df_disp["CATEGORIA"].astype("category")
`

### M
## 3. Conversão dos tipos de dados

### M
Converte as colunas de data (em texto ou no formato `YYYYMMDD`) para `datetime`, e as colunas numéricas (quantidades, atendimento, pedidos, disponibilidade, lead time, desconto) para tipos numéricos. Em ambos os casos, `errors="coerce"` transforma valores inválidos em nulos, que serão tratados na etapa seguinte.

### C
`python
df_vendas["DATA_DA_VENDA"] = pd.to_datetime(
    df_vendas["DATA_DA_VENDA"],
    format="%Y-%m-%d",
    errors="coerce"
)

df_disp["ANOMES"] = pd.to_datetime(
    df_disp["ANOMES"].astype(str),
    format="%Y%m%d",
    errors="coerce"
)

df_disp.rename(
    columns={"ANOMES": "DATA"},
    inplace=True
)

df_lead["DT_PEDIDO"] = pd.to_datetime(
    df_lead["DT_PEDIDO"],
    format="%Y-%m-%d",
    errors="coerce"
)

df_lead["DT_RECEB"] = pd.to_datetime(
    df_lead["DT_RECEB"],
    format="%Y-%m-%d",
    errors="coerce"
)

df_promo["INICIO"] = pd.to_datetime(
    df_promo["INICIO"],
    format="%Y-%m-%d",
    errors="coerce"
)

df_promo["FIM"] = pd.to_datetime(
    df_promo["FIM"],
    format="%Y-%m-%d",
    errors="coerce"
)

df_vendas["QUANTIDADE_VENDIDA"] = pd.to_numeric(
    df_vendas["QUANTIDADE_VENDIDA"],
    errors="coerce"
).round(3)

df_disp["ATEND"] = pd.to_numeric(
    df_disp["ATEND"],
    errors="coerce"
).astype("Int64")

df_disp["PEDIDOS"] = pd.to_numeric(
    df_disp["PEDIDOS"],
    errors="coerce"
).astype("Int64")

df_disp["DISP"] = pd.to_numeric(
    df_disp["DISP"],
    errors="coerce"
)
`

### C
`python
for coluna in ["QTD_PED", "QTD_REC", "LT"]:

    df_lead[coluna] = pd.to_numeric(
        df_lead[coluna],
        errors="coerce"
    )

df_promo["PERC_DESCONTO"] = pd.to_numeric(
    df_promo["PERC_DESCONTO"],
    errors="coerce"
)

`

### M
## 4. Validação da qualidade dos dados

### M
Verifica duplicidades por chave de negócio: SKU + DATA em Disponibilidade e em Vendas, e registro completo em Lead Time.

### C
`python
print(
    "Duplicidades em Disponibilidade (SKU + DATA):",
    df_disp.duplicated(
        subset=["SKU", "DATA"]
    ).sum()
)

print(
    "Duplicidades completas em Lead Time:",
    df_lead.duplicated().sum()
)

print(
    "Duplicidades em Vendas (SKU + DATA):",
    df_vendas.duplicated(
        subset=["SKU", "DATA_DA_VENDA"]
    ).sum()
)
`

### M
Remove duplicidades exatas na base de Promoções e, quando a mesma promoção (SKU/produto/período) aparece mais de uma vez com descontos diferentes, mantém o maior desconto informado.

### C
`python
df_promo = (
    df_promo
    .drop_duplicates()
    .reset_index(drop=True)
)

chave_promocao = [
    "SKU",
    "PRODUTO",
    "INICIO",
    "FIM"
]

df_promo = (
    df_promo
    .groupby(
        chave_promocao,
        as_index=False,
        dropna=False
    )
    .agg({
        "PERC_DESCONTO": "max"
    })
)
`

### M
Identifica promoções cuja data de início é posterior à data de término e, em seguida, corrige o problema invertendo `INICIO` e `FIM` nesses registros.

### C
`python
datas_invertidas = (
    df_promo["INICIO"] >
    df_promo["FIM"]
)

print(
    "Promoções com datas invertidas:",
    datas_invertidas.sum()
)
`

### C
`python
df_promo.loc[
    datas_invertidas,
    ["INICIO", "FIM"]
] = (
    df_promo.loc[
        datas_invertidas,
        ["FIM", "INICIO"]
    ].to_numpy()
)

print(
    "Datas invertidas restantes:",
    (df_promo["INICIO"] > df_promo["FIM"]).sum()
)
`

### M
Valida regras básicas de negócio em cada base: vendas com quantidade zerada/negativa, atendimento negativo, pedidos zerados/negativos, `ATEND` maior que `PEDIDOS`, disponibilidade fora do intervalo [0,1], lead time e quantidades negativas, e descontos ausentes ou fora do intervalo [0,1].

### C
`python
print("VENDAS")
print(
    "Quantidade <= 0:",
    (df_vendas["QUANTIDADE_VENDIDA"] <= 0).sum()
)

print("\nDISPONIBILIDADE")
print(
    "ATEND negativo:",
    (df_disp["ATEND"] < 0).sum()
)

print(
    "PEDIDOS <= 0:",
    (df_disp["PEDIDOS"] <= 0).sum()
)

print(
    "ATEND > PEDIDOS:",
    (df_disp["ATEND"] > df_disp["PEDIDOS"]).sum()
)

print(
    "DISP fora de [0,1]:",
    (~df_disp["DISP"].between(0, 1)).sum()
)

print("\nLEAD TIME")
print(
    "LT negativo:",
    (df_lead["LT"] < 0).sum()
)

print(
    "QTD_PED negativa:",
    (df_lead["QTD_PED"] < 0).sum()
)

print(
    "QTD_REC negativa:",
    (df_lead["QTD_REC"] < 0).sum()
)

print("\nPROMOÇÕES")

# Quantidade de descontos ausentes
nulos_desconto = df_promo["PERC_DESCONTO"].isna().sum()

# Valores realmente fora do intervalo,
# desconsiderando os NaNs
fora_intervalo = (
    df_promo["PERC_DESCONTO"].notna()
    &
    ~df_promo["PERC_DESCONTO"].between(0, 1)
).sum()

print("Descontos ausentes:", nulos_desconto)
print("Descontos fora de [0,1]:", fora_intervalo)
`

### M
Confere a consistência interna das bases recalculando `DISP` (ATEND/PEDIDOS) e `LT` (DT_RECEB − DT_PEDIDO) e comparando com os valores originais, para detectar divergências entre o campo informado e o campo calculado.

### C
`python
disp_calculada = (
    df_disp["ATEND"] /
    df_disp["PEDIDOS"]
)

erro_disp = (
    df_disp["DISP"] -
    disp_calculada
).abs()

print(
    "Registros com DISP divergente:",
    (erro_disp > 1e-6).sum()
)

lt_calculado = (
    df_lead["DT_RECEB"] -
    df_lead["DT_PEDIDO"]
).dt.days

print(
    "Lead times divergentes:",
    (df_lead["LT"] != lt_calculado).sum()
)
`

### M
## 5. Tratamentos específicos por base e identificação de valores extremos:

### M
Função de detecção de outliers pelo método do IQR (1,5x o intervalo interquartil). É aplicada por SKU às vendas e aos pedidos de disponibilidade, e de forma geral ao lead time, criando colunas de flag — os valores extremos são sinalizados, não removidos.

### C
`python
def flag_outlier_iqr(serie):

    q1 = serie.quantile(0.25)
    q3 = serie.quantile(0.75)

    iqr = q3 - q1

    limite_inferior = q1 - 1.5 * iqr
    limite_superior = q3 + 1.5 * iqr

    return (
        (serie < limite_inferior) |
        (serie > limite_superior)
    )

df_vendas["OUTLIER_VENDAS"] = (
    df_vendas
    .groupby("SKU")["QUANTIDADE_VENDIDA"]
    .transform(flag_outlier_iqr)
)

df_disp["OUTLIER_PEDIDOS"] = (
    df_disp
    .groupby("SKU")["PEDIDOS"]
    .transform(flag_outlier_iqr)
)

df_lead["OUTLIER_LT"] = (
    flag_outlier_iqr(
        df_lead["LT"]
    )
)
`

### M
Compara o conjunto de SKUs presentes em cada uma das quatro bases, para identificar SKUs que aparecem em uma base mas estão ausentes em outra.

### C
`python
sets_sku = {
    "Vendas": set(df_vendas["SKU"]),
    "Disponibilidade": set(df_disp["SKU"]),
    "Lead Time": set(df_lead["SKU"]),
    "Promoções": set(df_promo["SKU"])
}

for nome, skus in sets_sku.items():
    print(
        nome,
        "->",
        len(skus),
        "SKUs"
    )

todos_skus = set.union(*sets_sku.values())

for nome, skus in sets_sku.items():
    faltantes = todos_skus - skus

    print(
        f"{nome:20s} | "
        f"SKUs ausentes: {len(faltantes)}"
    )
`

### M
## 6. Validação cruzada entre as bases

### M
Monta um catálogo SKU → PRODUTO a partir de cada base e cruza todos eles (merge outer) para checar se a descrição do produto é consistente entre as quatro fontes.

### C
`python
catalogo_vendas = (
    df_vendas[
        ["SKU", "PRODUTO"]
    ]
    .drop_duplicates()
)

catalogo_disp = (
    df_disp[
        ["SKU", "PRODUTO"]
    ]
    .drop_duplicates()
)

catalogo_lead = (
    df_lead[
        ["SKU", "PRODUTO"]
    ]
    .drop_duplicates()
)

catalogo_promo = (
    df_promo[
        ["SKU", "PRODUTO"]
    ]
    .drop_duplicates()
)
`

### C
`python
catalogo = (
    catalogo_vendas
    .rename(columns={"PRODUTO": "PRODUTO_VENDAS"})
    .merge(
        catalogo_disp.rename(
            columns={"PRODUTO": "PRODUTO_DISP"}
        ),
        on="SKU",
        how="outer"
    )
    .merge(
        catalogo_lead.rename(
            columns={"PRODUTO": "PRODUTO_LEAD"}
        ),
        on="SKU",
        how="outer"
    )
    .merge(
        catalogo_promo.rename(
            columns={"PRODUTO": "PRODUTO_PROMO"}
        ),
        on="SKU",
        how="outer"
    )
)

display(catalogo.head())
`

### M
## 7. Resumo final

### M
Consolida em uma única tabela as principais métricas de qualidade (linhas, colunas, SKUs, nulos, duplicados) das quatro bases após o tratamento.

### C
`python
resumo_final = pd.DataFrame({
    "Base": [
        "Vendas",
        "Disponibilidade",
        "Lead Time",
        "Promoções"
    ],

    "Linhas": [
        len(df_vendas),
        len(df_disp),
        len(df_lead),
        len(df_promo)
    ],

    "Colunas": [
        df_vendas.shape[1],
        df_disp.shape[1],
        df_lead.shape[1],
        df_promo.shape[1]
    ],

    "SKUs": [
        df_vendas["SKU"].nunique(),
        df_disp["SKU"].nunique(),
        df_lead["SKU"].nunique(),
        df_promo["SKU"].nunique()
    ],

    "Nulos": [
        df_vendas.isna().sum().sum(),
        df_disp.isna().sum().sum(),
        df_lead.isna().sum().sum(),
        df_promo.isna().sum().sum()
    ],

    "Duplicados_Completos": [
        df_vendas.duplicated().sum(),
        df_disp.duplicated().sum(),
        df_lead.duplicated().sum(),
        df_promo.duplicated().sum()
    ]
})

display(resumo_final)
`

### M
Exporta as quatro bases tratadas para novos arquivos CSV, que serão utilizados nas próximas etapas de EDA e modelagem.

### C
`python
df_vendas.to_csv(
    "dados/VendasBootcamp_TRATADA.csv",
    sep=";",
    index=False,
    encoding="utf-8-sig"
)

df_disp.to_csv(
    "dados/DisponibilidadeBootcamp_TRATADA.csv",
    sep=";",
    index=False,
    encoding="utf-8-sig"
)

df_lead.to_csv(
    "dados/HistoricoLeadBootcamp_TRATADA.csv",
    sep=";",
    index=False,
    encoding="utf-8-sig"
)

df_promo.to_csv(
    "dados/PromocoesBootcamp_TRATADA.csv",
    sep=";",
    index=False,
    encoding="utf-8-sig"
)

print("✓ Quatro bases tratadas e exportadas.")
`

### M
Revisão final da distribuição de `PERC_DESCONTO` após o tratamento, para confirmar a faixa de valores válidos antes de seguir para a EDA de promoções.

### C
`python
print(df_promo["PERC_DESCONTO"].describe())

print(
    df_promo["PERC_DESCONTO"]
    .sort_values()
    .unique()
)
`

### M
# EDA — Impacto das Promoções sobre a Demanda

Nesta etapa, as bases de vendas e promoções serão analisadas em conjunto para responder:

1. Os produtos vendem mais durante períodos promocionais?
2. Qual é o impacto médio de uma promoção sobre a demanda?
3. Descontos maiores estão associados a maiores volumes de venda?
4. É possível utilizar a relação entre desconto e demanda para auxiliar no tratamento dos descontos ausentes?

### M
Constrói um painel completo SKU x data (todas as combinações possíveis nas datas em que a empresa operou) e agrega as vendas diárias por SKU — base necessária para diferenciar corretamente dias sem venda de dados ausentes.

### C
`python
# Datas em que existe movimentação na base de vendas
datas_ativas = sorted(
    df_vendas["DATA_DA_VENDA"]
    .dropna()
    .unique()
)

# SKUs existentes
skus = sorted(
    df_vendas["SKU"]
    .dropna()
    .unique()
)

# Criar todas as combinações SKU x data
painel_vendas = (
    pd.MultiIndex
    .from_product(
        [skus, datas_ativas],
        names=["SKU", "DATA"]
    )
    .to_frame(index=False)
)

vendas_diarias = (
    df_vendas
    .groupby(
        ["SKU", "DATA_DA_VENDA"],
        as_index=False
    )
    .agg(
        VENDAS=("QUANTIDADE_VENDIDA", "sum")
    )
    .rename(
        columns={"DATA_DA_VENDA": "DATA"}
    )
)
`

### M
Une o painel completo às vendas diárias agregadas; dias ativos da empresa sem registro de venda para um SKU são tratados como venda zero (e não como dado ausente).

### C
`python
painel_vendas = painel_vendas.merge(
    vendas_diarias,
    on=["SKU", "DATA"],
    how="left"
)

# Nos dias ativos da empresa, ausência do SKU será considerada venda zero
painel_vendas["VENDAS"] = (
    painel_vendas["VENDAS"]
    .fillna(0)
)
`

### M
Expande cada promoção (que tem um período de início/fim) em uma linha por dia corrido, restringindo o resultado aos dias em que há movimentação de vendas na base.

### C
`python
promo_diaria = df_promo.copy()

promo_diaria["DATA"] = promo_diaria.apply(
    lambda linha: pd.date_range(
        linha["INICIO"],
        linha["FIM"],
        freq="D"
    ),
    axis=1
)

promo_diaria = (
    promo_diaria
    .explode("DATA")
    .reset_index(drop=True)
)

promo_diaria = promo_diaria[
    promo_diaria["DATA"].isin(datas_ativas)
].copy()
`

### M
Agrega, por SKU e dia, o número de promoções simultâneas ativas e o maior desconto vigente, além de marcar o dia como em promoção (`EM_PROMO`).

### C
`python
promo_diaria = (
    promo_diaria
    .groupby(
        ["SKU", "DATA"],
        as_index=False
    )
    .agg(
        N_PROMO_ATIVAS=("PERC_DESCONTO", "size"),
        PERC_DESCONTO=("PERC_DESCONTO", "max"),
        DESCONTOS_CONHECIDOS=("PERC_DESCONTO", "count")
    )
)

promo_diaria["EM_PROMO"] = 1
`

### M
Merge das bases vendas e promocoes


### C
`python
base_eda_promo = painel_vendas.merge(
    promo_diaria,
    on=["SKU", "DATA"],
    how="left"
)

base_eda_promo["EM_PROMO"] = (
    base_eda_promo["EM_PROMO"]
    .fillna(0)
    .astype(int)
)

base_eda_promo["VENDEU"] = (
    base_eda_promo["VENDAS"] > 0
).astype(int)
`

### M
Compara, entre dias com e sem promoção, a venda média, a mediana e a probabilidade de haver venda (um indicador indireto de ruptura/disponibilidade).

### C
`python
resumo_promocao = (
    base_eda_promo
    .groupby("EM_PROMO")
    .agg(
        SKU_DIAS=("SKU", "size"),
        VENDA_MEDIA=("VENDAS", "mean"),
        VENDA_MEDIANA=("VENDAS", "median"),
        PROBABILIDADE_VENDA=("VENDEU", "mean")
    )
)

resumo_promocao["PROBABILIDADE_VENDA"] *= 100

display(resumo_promocao)
`

### M
Calcula o uplift médio agregado de vendas entre dias em promoção e dias normais.

### C
`python
media_sem_promo = resumo_promocao.loc[
    0, "VENDA_MEDIA"
]

media_com_promo = resumo_promocao.loc[
    1, "VENDA_MEDIA"
]

uplift_promocao = (
    media_com_promo /
    media_sem_promo
) - 1

print(
    f"Uplift médio associado à promoção: "
    f"{uplift_promocao:.1%}"
)
`

### M
Análise por SKU


### C
`python
vendas_por_sku = (
    base_eda_promo
    .groupby(
        ["SKU", "EM_PROMO"]
    )["VENDAS"]
    .mean()
    .unstack()
    .rename(
        columns={
            0: "MEDIA_SEM_PROMO",
            1: "MEDIA_COM_PROMO"
        }
    )
)

vendas_por_sku["UPLIFT"] = (
    vendas_por_sku["MEDIA_COM_PROMO"] /
    vendas_por_sku["MEDIA_SEM_PROMO"]
) - 1

display(
    vendas_por_sku
    .sort_values(
        "UPLIFT",
        ascending=False
    )
)
`

### M
Resume quantos SKUs, dentre os que tiveram promoção e venda-base válida, apresentaram uplift positivo de vendas.

### C
`python
total_skus = vendas_por_sku["UPLIFT"].notna().sum()

skus_positivos = (
    vendas_por_sku["UPLIFT"] > 0
).sum()

print(
    f"{skus_positivos} de {total_skus} SKUs "
    "apresentaram maior venda média durante promoções."
)
`

### M
Mede a correlação (Pearson e Spearman) entre o percentual de desconto e a quantidade vendida, considerando apenas os dias de promoção com desconto conhecido.

### C
`python
promo_desconto_conhecido = (
    base_eda_promo[
        (base_eda_promo["EM_PROMO"] == 1)
        &
        (base_eda_promo["PERC_DESCONTO"].notna())
    ]
    .copy()
)

corr_pearson = (
    promo_desconto_conhecido[
        ["PERC_DESCONTO", "VENDAS"]
    ]
    .corr(method="pearson")
    .iloc[0, 1]
)

corr_spearman = (
    promo_desconto_conhecido[
        ["PERC_DESCONTO", "VENDAS"]
    ]
    .corr(method="spearman")
    .iloc[0, 1]
)

print(
    f"Correlação de Pearson: {corr_pearson:.3f}"
)

print(
    f"Correlação de Spearman: {corr_spearman:.3f}"
)
`

### M
Visualiza a relação entre desconto e quantidade vendida em um gráfico de dispersão.

### C
`python
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 6))

plt.scatter(
    promo_desconto_conhecido["PERC_DESCONTO"] * 100,
    promo_desconto_conhecido["VENDAS"],
    alpha=0.20
)

plt.title(
    "Relação entre percentual de desconto e vendas"
)

plt.xlabel(
    "Percentual de desconto (%)"
)

plt.ylabel(
    "Quantidade vendida"
)

plt.grid(
    alpha=0.2
)

plt.show()
`

### M
Repete o gráfico de dispersão anterior, agora com uma linha de tendência ajustada por regressão linear simples, para visualizar a direção da relação entre desconto e venda.

### C
`python
x = (
    promo_desconto_conhecido[
        "PERC_DESCONTO"
    ] * 100
)

y = promo_desconto_conhecido[
    "VENDAS"
]

coeficientes = np.polyfit(
    x,
    y,
    1
)

linha = np.poly1d(
    coeficientes
)

plt.figure(figsize=(10, 6))

plt.scatter(
    x,
    y,
    alpha=0.15,
    label="Observações"
)

plt.plot(
    x.sort_values(),
    linha(x.sort_values()),
    linewidth=2,
    label="Tendência linear"
)

plt.xlabel("Desconto (%)")
plt.ylabel("Quantidade vendida")

plt.title(
    "Desconto promocional × quantidade vendida"
)

plt.legend()
plt.grid(alpha=0.2)

plt.show()
`

### M
Em vez de comparar o volume absoluto (influenciado pelo mix de SKUs), calcula o uplift relativo de cada observação em promoção frente à venda-base histórica do próprio SKU, e mede a correlação desse uplift com o desconto aplicado.

### C
`python
# ============================================================
# Relação entre desconto e uplift de vendas por SKU
# ============================================================

# 1. Calcular a venda média de cada SKU fora de promoção
baseline_sku = (
    base_eda_promo[
        base_eda_promo["EM_PROMO"] == 0
    ]
    .groupby("SKU", as_index=False)
    .agg(
        VENDA_BASE=("VENDAS", "mean")
    )
)


# 2. Recriar a base de promoções com desconto conhecido
# Isso evita problemas caso a célula seja executada várias vezes
promo_desconto_conhecido = (
    base_eda_promo[
        (base_eda_promo["EM_PROMO"] == 1) &
        (base_eda_promo["PERC_DESCONTO"].notna())
    ]
    .copy()
)


# 3. Adicionar a venda média histórica sem promoção
promo_desconto_conhecido = (
    promo_desconto_conhecido
    .merge(
        baseline_sku,
        on="SKU",
        how="left",
        validate="many_to_one"
    )
)


# 4. Evitar divisão por zero
promo_desconto_conhecido["VENDA_BASE"] = (
    promo_desconto_conhecido["VENDA_BASE"]
    .replace(0, np.nan)
)


# 5. Calcular uplift relativo
promo_desconto_conhecido["UPLIFT_RELATIVO"] = (
    promo_desconto_conhecido["VENDAS"] /
    promo_desconto_conhecido["VENDA_BASE"]
) - 1


# 6. Calcular correlações

corr_uplift_pearson = (
    promo_desconto_conhecido[
        ["PERC_DESCONTO", "UPLIFT_RELATIVO"]
    ]
    .corr(method="pearson")
    .iloc[0, 1]
)

corr_uplift_spearman = (
    promo_desconto_conhecido[
        ["PERC_DESCONTO", "UPLIFT_RELATIVO"]
    ]
    .corr(method="spearman")
    .iloc[0, 1]
)


print(
    "Correlação de Pearson:",
    round(corr_uplift_pearson, 3)
)

print(
    "Correlação de Spearman:",
    round(corr_uplift_spearman, 3)
)
`

### M
# EDA — Fator Humano (Timing de Compra)

O problema central é:

> *Os próprios compradores erram o momento de emissão do pedido de compra, atrasando a
> reposição do estoque. O ponto de pedido calculado e o ponto de pedido praticado
> frequentemente divergem.*

A exploração está organizada em torno da seguinte questão:

> **Existe padrão nos atrasos de emissão de pedido por SKU, fornecedor ou período?**

Aqui o objetivo é
puramente exploratório: entender o comportamento de emissão de pedidos ao longo do tempo,
por SKU e por fornecedor, e levantar sinais que serão úteis para a modelagem posterior.


### C
`python
CINZA = "#4C4C4C"
AZUL  = "#2E5FA3"
LARANJA = "#D9812C"
VERDE = "#3E8E5A"
VERMELHO = "#B0413E"
`

### M
## 2. Carregamento das bases

### C
`python
lead_time = df_lead.copy()
vendas = df_vendas.copy()
disponibilidade = df_disp.copy()

print(f"Lead Time: {lead_time.shape[0]} linhas | {lead_time['SKU'].nunique()} SKUs | "
      f"{lead_time['FORNECEDOR'].nunique()} fornecedores | {lead_time['N_PED'].nunique()} pedidos distintos")
print(f"Período de emissão: {lead_time['DT_PEDIDO'].min().date()} a {lead_time['DT_PEDIDO'].max().date()}")
print(f"Vendas: {vendas.shape[0]} linhas | {vendas['SKU'].nunique()} SKUs")
print(f"Disponibilidade: {disponibilidade.shape[0]} linhas | {disponibilidade['SKU'].nunique()} SKUs")
lead_time.head()
`

### M
**Observação sobre a granularidade:** cada `N_PED` (número de pedido) representa um
único documento de compra, emitido em uma única data e junto a um único fornecedor, mas pode
conter mais de um SKU (em média ~1,8 SKU por pedido). Isso é importante para a análise por
fornecedor e por período, onde os pedidos devem ser deduplicados por `N_PED` antes de olhar
datas de emissão — caso contrário, um mesmo pedido seria contado várias vezes.

Também vale registrar que 39 dos 150 SKUs foram comprados de mais de um fornecedor ao longo
do período — a análise "por SKU" abaixo olha o ritmo de emissão de pedidos do produto como um
todo (independente de qual fornecedor foi usado em cada ocasião), enquanto a análise "por
fornecedor" olha a régua de compras de cada fornecedor.

### M
## 3. Ritmo de emissão de pedidos: intervalo entre pedidos consecutivos

Como não existe, nas bases disponibilizadas, um campo direto de "atraso na emissão do
pedido", o primeiro passo aqui é caracterizar o **ritmo
real** com que os pedidos são emitidos: a cada quantos dias, em média, um novo pedido é
colocado para o mesmo SKU, e o quão regular (ou irregular) esse ritmo é.

Um ritmo muito irregular (alto desvio-padrão / coeficiente de variação) é, em si, um
indício do "fator humano": se a reposição fosse puramente orientada por regra (ponto de
pedido fixo, baseado em lead time e demanda), o intervalo entre pedidos de um mesmo SKU
tenderia a ser mais estável — variando principalmente com a sazonalidade da demanda.

### C
`python
lt_sku = lead_time.sort_values(["SKU", "DT_PEDIDO"]).copy()
lt_sku["intervalo_dias"] = lt_sku.groupby("SKU")["DT_PEDIDO"].diff().dt.days

intervalos_validos = lt_sku["intervalo_dias"].dropna()
print(intervalos_validos.describe())

fig, ax = plt.subplots(figsize=(8, 4.5))
sns.histplot(intervalos_validos, bins=40, color=AZUL, ax=ax)
ax.axvline(intervalos_validos.median(), color=VERMELHO, linestyle="--",
           label=f"Mediana = {intervalos_validos.median():.0f} dias")
ax.axvline(intervalos_validos.mean(), color=LARANJA, linestyle="--",
           label=f"Média = {intervalos_validos.mean():.1f} dias")
ax.set_title("Distribuição do intervalo entre pedidos consecutivos (mesmo SKU)")
ax.set_xlabel("Dias entre um pedido e o próximo pedido do mesmo SKU")
ax.set_ylabel("Nº de ocorrências")
ax.legend()
plt.tight_layout()
plt.show()
`

### M
A distribuição é fortemente assimétrica à direita: metade dos reabastecimentos
acontece em até ~2 a 3 semanas, mas há uma cauda longa de casos em que um SKU passa mais de
2-3 meses sem um novo pedido — o que é um forte candidato a gerar rupturas, especialmente em
produtos de giro mais rápido.

### M
## 4. Padrão por SKU

Para cada SKU, calculamos a média, o desvio-padrão e o **coeficiente de variação (CV =
desvio / média)** do intervalo entre pedidos. Um CV alto indica um SKU cujo ritmo de
reposição é pouco consistente ao longo do tempo (ora pedidos próximos, ora intervalos muito
longos) — um sinal direto de comportamento de compra pouco padronizado.

### C
`python
resumo_sku = (
    lt_sku.groupby("SKU")["intervalo_dias"]
    .agg(n_pedidos="count", intervalo_medio="mean", intervalo_mediano="median", desvio_padrao="std")
    .dropna()
)
resumo_sku["cv"] = resumo_sku["desvio_padrao"] / resumo_sku["intervalo_medio"]
resumo_sku = resumo_sku[resumo_sku["n_pedidos"] >= 3]  # CV pouco confiável com poucas observações

print(f"SKUs com pelo menos 3 pedidos (base para o CV): {len(resumo_sku)}")
resumo_sku[["intervalo_medio", "desvio_padrao", "cv"]].describe()
`

### C
`python
top_cv_sku = resumo_sku.sort_values("cv", ascending=False).head(15)

fig, ax = plt.subplots(figsize=(8, 6))
sns.barplot(x=top_cv_sku["cv"], y=top_cv_sku.index, color=LARANJA, ax=ax)
ax.set_title("Top 15 SKUs com maior irregularidade no intervalo entre pedidos")
ax.set_xlabel("Coeficiente de variação do intervalo entre pedidos")
ax.set_ylabel("SKU")
plt.tight_layout()
plt.show()

top_cv_sku[["n_pedidos", "intervalo_medio", "desvio_padrao", "cv"]]
`

### M
Alguns SKUs concentram poucos pedidos ao longo de 24 meses, com intervalos que vão de
poucos dias a vários meses — um padrão consistente com pedidos "reativos" (feitos quando o
problema já apareceu) em vez de pedidos programados de forma consistente.

### M
## 5. Padrão por fornecedor

Aqui a unidade de análise passa a ser o pedido (`N_PED`), deduplicado, para não contar o
mesmo documento de compra várias vezes quando ele engloba múltiplos SKUs.

### C
`python
pedidos_forn = (
    lead_time.drop_duplicates("N_PED")[["N_PED", "FORNECEDOR", "DT_PEDIDO"]]
    .sort_values(["FORNECEDOR", "DT_PEDIDO"])
)
pedidos_forn["intervalo_dias"] = pedidos_forn.groupby("FORNECEDOR")["DT_PEDIDO"].diff().dt.days

resumo_forn = (
    pedidos_forn.groupby("FORNECEDOR")["intervalo_dias"]
    .agg(n_pedidos="count", intervalo_medio="mean", desvio_padrao="std")
    .dropna()
)
resumo_forn["cv"] = resumo_forn["desvio_padrao"] / resumo_forn["intervalo_medio"]
resumo_forn = resumo_forn[resumo_forn["n_pedidos"] >= 3]

print(f"Fornecedores com pelo menos 3 pedidos: {len(resumo_forn)} de {lead_time['FORNECEDOR'].nunique()}")
resumo_forn[["intervalo_medio", "desvio_padrao", "cv"]].describe()
`

### C
`python
top_cv_forn = resumo_forn.sort_values("cv", ascending=False).head(15)

fig, ax = plt.subplots(figsize=(8, 6))
sns.barplot(x=top_cv_forn["cv"], y=top_cv_forn.index, color=VERDE, ax=ax)
ax.set_title("Top 15 fornecedores com maior irregularidade no intervalo entre pedidos")
ax.set_xlabel("Coeficiente de variação do intervalo entre pedidos")
ax.set_ylabel("Fornecedor")
plt.tight_layout()
plt.show()

top_cv_forn[["n_pedidos", "intervalo_medio", "desvio_padrao", "cv"]]
`

### M
A irregularidade não está concentrada em um pequeno grupo de fornecedores "problema":
ela aparece distribuída, o que sugere que o fator dominante é mesmo o comportamento de compra
(processo interno) e não uma característica específica de poucos fornecedores. Isso reforça a
hipótese de que o problema é de **timing de decisão do comprador**, e não apenas de
performance de fornecedoreS

### M
## 6. Padrão por período

### 6.1 Dia da semana de emissão do pedido

### C
`python
pedidos_forn["dia_semana"] = pedidos_forn["DT_PEDIDO"].dt.day_name()
ordem_dias = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
nomes_pt = {"Monday": "Segunda", "Tuesday": "Terça", "Wednesday": "Quarta", "Thursday": "Quinta",
            "Friday": "Sexta", "Saturday": "Sábado", "Sunday": "Domingo"}

contagem_dia = pedidos_forn["dia_semana"].value_counts().reindex(ordem_dias)
contagem_dia.index = [nomes_pt[d] for d in contagem_dia.index]

fig, ax = plt.subplots(figsize=(8, 4.5))
sns.barplot(x=contagem_dia.index, y=contagem_dia.values, color=AZUL, ax=ax)
ax.set_title("Pedidos emitidos por dia da semana")
ax.set_xlabel("")
ax.set_ylabel("Nº de pedidos")
plt.tight_layout()
plt.show()

contagem_dia
`

### M
Os pedidos se concentram fortemente em dias úteis, com destaque para quarta-feira
(cerca de um quarto de todos os pedidos do período), enquanto fins de semana respondem por
menos de 3% das emissões. Isso é coerente com um processo de compra **rotineiro** — pedidos
feitos em determinados dias da semana por hábito/agenda do comprador — em vez de um processo
estritamente reativo ao nível de estoque, que não teria motivo para concentrar-se em dias
específicos.

### M
### 6.2 Evolução do intervalo entre pedidos: 2024 vs. 2025

### C
`python
lt_sku["ano"] = lt_sku["DT_PEDIDO"].dt.year

evolucao_ano = lt_sku.groupby("ano")["intervalo_dias"].agg(
    n_pedidos="count", intervalo_medio="mean", intervalo_mediano="median", desvio_padrao="std"
)
print(evolucao_ano)

cv_sku_ano = (
    lt_sku.groupby(["SKU", "ano"])["intervalo_dias"]
    .agg(media="mean", desvio="std")
    .reset_index()
)
cv_sku_ano["cv"] = cv_sku_ano["desvio"] / cv_sku_ano["media"]
cv_medio_ano = cv_sku_ano.groupby("ano")["cv"].mean()
print()
print("CV médio por SKU, por ano:")
print(cv_medio_ano)
`

### C
`python
fig, axes = plt.subplots(1, 2, figsize=(11, 4.5))

evolucao_ano[["intervalo_medio", "desvio_padrao"]].plot(
    kind="bar", ax=axes[0], color=[AZUL, LARANJA]
)
axes[0].set_title("Intervalo entre pedidos: média e desvio-padrão")
axes[0].set_xlabel("Ano")
axes[0].set_ylabel("Dias")
axes[0].tick_params(axis="x", rotation=0)
axes[0].legend(["Média", "Desvio-padrão"])

pedidos_por_mes = lead_time.drop_duplicates("N_PED").set_index("DT_PEDIDO").resample("ME").size()
axes[1].plot(pedidos_por_mes.index, pedidos_por_mes.values, marker="o", color=VERDE)
axes[1].set_title("Nº de pedidos emitidos por mês")
axes[1].set_xlabel("")
axes[1].set_ylabel("Nº de pedidos")
axes[1].tick_params(axis="x", rotation=45)

plt.tight_layout()
plt.show()
`

### M
O intervalo médio entre pedidos de um mesmo SKU **cresceu de ~28 para ~35 dias** de
2024 para 2025, e o desvio-padrão cresceu ainda mais (de ~30 para ~42 dias) — ou seja, os
pedidos passaram a ser espaçados de forma mais longa **e** mais imprevisível. O CV médio por
SKU, porém, se manteve praticamente estável entre os dois anos (~0,73), o que indica que o
aumento não veio de um novo padrão de irregularidade, e sim de um deslocamento geral do ritmo
de compra para intervalos mais longos — o que é coerente com o aumento do desvio-padrão do
lead time (de 6,8 para 11,0 dias) observado no mesmo período: com entregas mais lentas e mais
imprevisíveis, o intervalo entre necessidade de reposição e pedido efetivo tende a se
alongar.

### M
### 6.3 Padrão por categoria de produto (corte complementar)

### C
`python
categorias_sku = disponibilidade[["SKU", "CATEGORIA"]].drop_duplicates("SKU")
resumo_sku_cat = resumo_sku.reset_index().merge(categorias_sku, on="SKU", how="left")

cv_por_categoria = (
    resumo_sku_cat.groupby("CATEGORIA")["cv"]
    .agg(cv_medio="mean", n_skus="count")
    .sort_values("cv_medio", ascending=False)
)
cv_por_categoria
`

### M
Não há uma categoria isolada que concentre toda a irregularidade — ela aparece
espalhada entre categorias, com variação moderada na média do CV. Isso reforça, de novo, que
o fenômeno parece estar mais ligado ao processo de compra em si do que a características
específicas de um grupo de produtos.

### M
## 7. Um proxy exploratório para "atraso na emissão do pedido"

A pergunta-guia fala em **atraso** na emissão do pedido — o que pressupõe comparar a data em
que o pedido *deveria* ter sido emitido com a data em que ele *de fato* foi emitido. O cálculo
formal do ponto de pedido ideal (que envolve lead time, demanda e estoque de segurança) é o
objeto da próxima etapa do case. Ainda assim, é possível construir aqui um **proxy simples**
apenas para efeito exploratório:

1. Estimar a **demanda diária média** de cada SKU a partir da base de Vendas (quantidade
   total vendida dividida pelo número de dias corridos entre a primeira e a última venda do
   SKU no período).
2. Calcular quantos dias de cobertura cada pedido efetivamente comprado (`QTD_PED`)
   representaria, dado esse ritmo médio de vendas: `cobertura_dias = QTD_PED / demanda_dia`.
3. Comparar essa cobertura com o intervalo real observado até o **próximo** pedido do mesmo
   SKU. Se o intervalo real for maior que a cobertura teórica, o pedido anterior "acabaria"
   antes que o próximo fosse colocado — um sinal (não uma prova) de que o próximo pedido
   poderia ter sido emitido mais cedo.

**Limitações importantes desse proxy** (por isso ele é tratado aqui como sinal exploratório, e
não como conclusão): ele ignora estoque de segurança e estoque remanescente de ciclos
anteriores, assume demanda constante ao longo do tempo (sem sazonalidade) e não considera o
próprio lead time de entrega. A quantificação correta será feita na etapa de modelagem do
Ponto de Pedido (segunda questão-guia do Pilar 2).

### C
`python
demanda_sku = (
    vendas.groupby("SKU")
    .agg(qtd_total=("QUANTIDADE_VENDIDA", "sum"),
         primeira_venda=("DATA_DA_VENDA", "min"),
         ultima_venda=("DATA_DA_VENDA", "max"))
)
demanda_sku["dias_calendario"] = (demanda_sku["ultima_venda"] - demanda_sku["primeira_venda"]).dt.days + 1
demanda_sku["demanda_dia_media"] = demanda_sku["qtd_total"] / demanda_sku["dias_calendario"]

proxy = lead_time.sort_values(["SKU", "DT_PEDIDO"]).copy()
proxy["proximo_pedido"] = proxy.groupby("SKU")["DT_PEDIDO"].shift(-1)
proxy["dias_ate_proximo_pedido"] = (proxy["proximo_pedido"] - proxy["DT_PEDIDO"]).dt.days
proxy = proxy.merge(demanda_sku[["demanda_dia_media"]], on="SKU", how="left")
proxy["cobertura_dias_pedido"] = proxy["QTD_PED"] / proxy["demanda_dia_media"]
proxy["gap_dias"] = proxy["dias_ate_proximo_pedido"] - proxy["cobertura_dias_pedido"]
proxy["sinal_possivel_atraso"] = proxy["gap_dias"] > 0

proxy_validos = proxy.dropna(subset=["dias_ate_proximo_pedido"]).copy()
pct_atraso = proxy_validos["sinal_possivel_atraso"].mean() * 100

print(f"Pedidos analisados (com um próximo pedido registrado no período): {len(proxy_validos)}")
print(f"Pedidos com sinal de possível atraso: {proxy_validos['sinal_possivel_atraso'].sum()} ({pct_atraso:.1f}%)")
proxy_validos[["cobertura_dias_pedido", "dias_ate_proximo_pedido", "gap_dias"]].describe()
`

### C
`python
fig, ax = plt.subplots(figsize=(6.5, 6.5))
amostra = proxy_validos.sample(min(500, len(proxy_validos)), random_state=42)
cores = amostra["sinal_possivel_atraso"].map({True: VERMELHO, False: AZUL})
ax.scatter(amostra["cobertura_dias_pedido"], amostra["dias_ate_proximo_pedido"],
           c=cores, alpha=0.5, s=25)
lim = min(amostra[["cobertura_dias_pedido", "dias_ate_proximo_pedido"]].quantile(0.98))
ax.plot([0, lim], [0, lim], color=CINZA, linestyle="--", linewidth=1,
        label="Cobertura = intervalo real (referência)")
ax.set_xlim(0, lim)
ax.set_ylim(0, lim)
ax.set_xlabel("Cobertura teórica do pedido (dias)")
ax.set_ylabel("Dias reais até o próximo pedido")
ax.set_title("Cobertura teórica vs. intervalo real até o próximo pedido")
handles = [plt.Line2D([0], [0], marker='o', color='w', markerfacecolor=VERMELHO, markersize=8, label='Sinal de possível atraso'),
           plt.Line2D([0], [0], marker='o', color='w', markerfacecolor=AZUL, markersize=8, label='Sem sinal de atraso'),
           plt.Line2D([0], [0], color=CINZA, linestyle='--', label='Cobertura = intervalo real')]
ax.legend(handles=handles, loc="upper left", fontsize=8)
plt.tight_layout()
plt.show()
`

### M
Pontos **acima da linha de referência** são casos em que o pedido anterior, pela
cobertura estimada, já teria esgotado antes que o próximo pedido fosse colocado. Isso ocorre
em cerca de **45% dos pedidos analisados** — uma proporção relevante, que sugere que o atraso
na emissão não é um evento raro, mas um padrão recorrente no processo de compra atual.

### C
`python
atraso_por_sku = (
    proxy_validos.groupby("SKU")["sinal_possivel_atraso"]
    .agg(pct_pedidos_com_sinal="mean", n_pedidos="count")
)
atraso_por_sku = atraso_por_sku[atraso_por_sku["n_pedidos"] >= 3].sort_values(
    "pct_pedidos_com_sinal", ascending=False
)
atraso_por_sku.head(15)
`

### M
## 8. Cruzamento exploratório com a disponibilidade

Como checagem adicional, comparamos a disponibilidade média (`DISP`) do SKU na janela em que,
segundo o proxy, o estoque já estaria teoricamente zerado (entre a data estimada de esgotamento
e o próximo pedido), contra uma janela de controle equivalente para pedidos sem sinal de
atraso (os 7 dias que antecedem o próximo pedido).

### C
`python
registros = []
for _, linha in proxy_validos.iterrows():
    sku = linha["SKU"]
    if linha["sinal_possivel_atraso"]:
        data_esgotamento = linha["DT_PEDIDO"] + pd.to_timedelta(linha["cobertura_dias_pedido"], unit="D")
        inicio, fim = data_esgotamento, linha["proximo_pedido"]
    else:
        fim = linha["proximo_pedido"]
        inicio = fim - pd.Timedelta(days=7)
    janela = disponibilidade[
        (disponibilidade["SKU"] == sku)
        & (disponibilidade["DATA"] >= inicio)
        & (disponibilidade["DATA"] < fim)
    ]
    if len(janela) > 0:
        registros.append({
            "sinal_possivel_atraso": linha["sinal_possivel_atraso"],
            "disp_media_na_janela": janela["DISP"].mean(),
        })

cruzamento = pd.DataFrame(registros)
resumo_cruzamento = cruzamento.groupby("sinal_possivel_atraso")["disp_media_na_janela"].agg(
    disponibilidade_media="mean", disponibilidade_mediana="median", n_janelas="count"
)
resumo_cruzamento
`

### M
A diferença de disponibilidade média entre as janelas com sinal de atraso e as janelas
de controle é pequena (poucos pontos percentuais). Isso **não invalida** o padrão de timing
identificado acima — ele é real e mensurável nos próprios dados de pedido — mas indica que o
proxy simplificado não é, sozinho, um bom preditor direto de ruptura. Faz sentido: o estoque
em um dado dia depende também do saldo remanescente de ciclos anteriores e do estoque de
segurança, que este proxy não captura. Isso reforça a necessidade da etapa seguinte do case —
um modelo de Ponto de Pedido que combine explicitamente lead time (Pilar 1), demanda e
promoções (Pilar 3) para, aí sim, quantificar o impacto do fator humano na disponibilidade.

### M
## 9. Síntese dos achados

Em resposta à questão-guia — *existe padrão nos atrasos de emissão de pedido por SKU,
fornecedor ou período?* — os principais achados desta EDA são:

- **Por período:** os pedidos se concentram fortemente em dias úteis, com pico em
  quarta-feira, e praticamente não ocorrem em fins de semana — um padrão mais compatível com
  rotina/agenda do comprador do que com reação direta ao nível de estoque. Além disso, o
  intervalo médio entre pedidos consecutivos do mesmo SKU aumentou de ~28 para ~35 dias entre
  2024 e 2025, com o desvio-padrão crescendo ainda mais rápido — o ritmo de compra ficou mais
  espaçado e menos previsível no mesmo período em que a volatilidade do lead time também
  aumentou.
- **Por SKU:** a variabilidade do intervalo entre pedidos (medida pelo coeficiente de
  variação) é alta de forma generalizada (mediana de CV ≈ 0,74), com um grupo de SKUs bem
  acima da mediana — candidatos naturais a receber atenção prioritária na etapa de
  modelagem do Ponto de Pedido.
- **Por fornecedor:** a irregularidade não se concentra em poucos fornecedores específicos;
  ela aparece distribuída de forma semelhante entre eles, o que aponta o processo interno de
  decisão de compra (e não a performance de um fornecedor isolado) como o fator mais
  relevante.
- **Proxy de possível atraso:** usando a cobertura teórica de cada pedido frente ao intervalo
  real até o próximo pedido, cerca de **45% dos pedidos** apresentam sinal de que o estoque
  do ciclo anterior se esgotaria antes da nova compra chegar — uma frequência alta demais
  para ser tratada como exceção.
- O cruzamento com a disponibilidade mostra uma associação fraca no nível agregado, o que é
  esperado dado que o proxy não modela estoque de segurança nem saldo remanescente — reforça
  que o próximo passo (Pilar 2, questão-guia 2: cálculo do Ponto de Pedido ideal por SKU) é
  necessário para transformar esse sinal em uma medida confiável de exposição ao fator
  humano.


### M
EDA: Pilar 1 — Volatilidade do Lead Time

### M
Sumarização dos dados com:
df_lead.info()
df_lead.head()
df_lead.shape
df_lead.describe()
df_lead.isnull().sum()

### C
`python
df_lead.info()
`

### C
`python
df_lead.head()
`

### C
`python
df_lead.shape
`

### C
`python
df_lead.describe()
`

### M
vimos que std (dispersão padrão média) é o problema, já que está muito alta em 9.69

### C
`python
df_lead.isnull().sum()
`

### C
`python
df_2024 = df_lead[df_lead['DT_PEDIDO'].dt.year == 2024]
df_2025 = df_lead[df_lead['DT_PEDIDO'].dt.year == 2025]
print("Lead Time — 2024")
print(df_2024['LT'].describe().round(2))
print("\n")
print("Lead Time — 2025")
print(df_2025['LT'].describe().round(2))
`

### M
ver o std nos dois anos 2024: 6.76 e 2025: 10.96

### C
`python
import seaborn as sns

df_lead['MES_ANO'] = df_lead['DT_PEDIDO'].dt.to_period('M').astype(str)

ordem_meses = sorted(df_lead['MES_ANO'].unique())

plt.figure(figsize=(18, 6))
sns.boxplot(data=df_lead, x='MES_ANO', y='LT', order=ordem_meses)

plt.title('Variação do Lead Time — Últimos 24 Meses')
plt.xlabel('Mês')
plt.ylabel('Lead Time (dias)')
plt.xticks(rotation=45, ha='right')

plt.tight_layout()
plt.show()
`

### M
gráfico box plot para cada mês
bolinhas são outliers
barra de cima é o max
barra de baixo min
barra central mediana (metade dos valores estão para baixo desse valor)
barra de baixo da caixa azul é o 1º quarti (25% dos valores)
barra de cima da caixa azul é o 3ª quarti (75% dos valores)
a caixa azul é os valores entre o 1ª quarti e 3ª quarti (metade dos valores, mas da faixa central)

### C
`python
pedidos_por_fornecedor = df_lead.groupby('FORNECEDOR')['N_PED'].count().reset_index()
pedidos_por_fornecedor.columns = ['FORNECEDOR', 'QTD_PEDIDOS']
pedidos_por_fornecedor = pedidos_por_fornecedor.sort_values('QTD_PEDIDOS', ascending=False)

print(pedidos_por_fornecedor['QTD_PEDIDOS'].describe().round(1))
print()
print(pedidos_por_fornecedor)

`

### M
sumarização dos dados para especularmos um valor mínimo de pedidos que um fornecedor deve ter para ser considerado na "disputa"

### C
`python
total = len(df_lead)
descartados = pedidos_por_fornecedor[pedidos_por_fornecedor['QTD_PEDIDOS'] < 10]['QTD_PEDIDOS'].sum()

print(f"Total de linhas: {total}")
print(f"Linhas descartadas (fornecedores com < 10 pedidos): {descartados}")
print(f"Percentual descartado: {descartados/total*100:.1f}%")

`

### M
estamos vendo o número e o percentual de quantas linhas não seriam consideradas com o valor 10

### C
`python
ranking_fornecedores = (
    df_lead.groupby('FORNECEDOR')['LT']
    .agg(QTD_PEDIDOS='count', MEDIA_LT='mean', DP_LT='std')
    .reset_index()
    .query('QTD_PEDIDOS >= 10')
    .sort_values('DP_LT', ascending=False)
    .round(2)
)
print(ranking_fornecedores.head(10))
`

### M
ranking dos fornecedores com maior dp

### C
`python
pedidos_por_produto = df_lead.groupby('SKU')['N_PED'].count().reset_index()
pedidos_por_produto.columns = ['SKU', 'QTD_PEDIDOS']
pedidos_por_produto = pedidos_por_produto.sort_values('QTD_PEDIDOS', ascending=False)

print(pedidos_por_produto['QTD_PEDIDOS'].describe().round(1))

`

### M
sumarização dos dados para descobrir um valor mínimo para quantos pedidos um produto tem que ter para ser considerado

### C
`python
total = len(df_lead)
descartados = pedidos_por_produto[pedidos_por_produto['QTD_PEDIDOS'] < 7]['QTD_PEDIDOS'].sum()

print(f"Total de linhas: {total}")
print(f"Linhas descartadas (produtos com < 7 pedidos): {descartados}")
print(f"Percentual descartado: {descartados/total*100:.1f}%")

`

### M
número e percentual de quantas linhas iriam ser descartadas

### C
`python
ranking_produtos = (
    df_lead.groupby('SKU')['LT']
    .agg(QTD_PEDIDOS='count', MEDIA_LT='mean', DP_LT='std')
    .reset_index()
    .query('QTD_PEDIDOS >= 7')
    .sort_values('DP_LT', ascending=False)
    .round(2)
)

print(ranking_produtos.head(10))
`

### M
ranking dos produtos com maior dp

### C
`python
# ============================================================
# EDA — EVOLUÇÃO DA DISPONIBILIDADE
# ============================================================

eda_disp = df_disp.copy()

eda_disp["MES_ANO"] = (
    eda_disp["DATA"]
    .dt.to_period("M")
    .astype(str)
)

disp_mensal = (
    eda_disp
    .groupby("MES_ANO", as_index=False)
    .agg(
        DISP_SIMPLES=("DISP", "mean"),
        ATEND_TOTAL=("ATEND", "sum"),
        PEDIDOS_TOTAL=("PEDIDOS", "sum")
    )
)

disp_mensal["DISP_PONDERADA"] = (
    disp_mensal["ATEND_TOTAL"] /
    disp_mensal["PEDIDOS_TOTAL"]
)

display(disp_mensal.head())
`

### C
`python
plt.figure(figsize=(14, 6))

plt.plot(
    disp_mensal["MES_ANO"],
    disp_mensal["DISP_SIMPLES"] * 100,
    marker="o",
    label="Disponibilidade simples"
)

plt.plot(
    disp_mensal["MES_ANO"],
    disp_mensal["DISP_PONDERADA"] * 100,
    marker="o",
    label="Disponibilidade ponderada"
)

plt.axhline(
    80,
    linestyle="--",
    label="Meta = 80%"
)

plt.xticks(rotation=45)

plt.xlabel("Mês")
plt.ylabel("Disponibilidade (%)")

plt.title(
    "Evolução mensal da disponibilidade"
)

plt.legend()
plt.grid(alpha=0.2)

plt.tight_layout()
plt.show()
`

### C
`python
disp_categoria = (
    eda_disp
    .groupby("CATEGORIA", as_index=False)
    .agg(
        DISP_SIMPLES=("DISP", "mean"),
        ATEND_TOTAL=("ATEND", "sum"),
        PEDIDOS_TOTAL=("PEDIDOS", "sum"),
        N_SKUS=("SKU", "nunique")
    )
)

disp_categoria["DISP_PONDERADA"] = (
    disp_categoria["ATEND_TOTAL"] /
    disp_categoria["PEDIDOS_TOTAL"]
)

disp_categoria = (
    disp_categoria
    .sort_values(
        "DISP_PONDERADA"
    )
)

display(disp_categoria)
`

### C
`python
plt.figure(figsize=(10, 7))

plt.barh(
    disp_categoria["CATEGORIA"],
    disp_categoria["DISP_PONDERADA"] * 100
)

plt.axvline(
    80,
    linestyle="--",
    label="Meta = 80%"
)

plt.xlabel("Disponibilidade ponderada (%)")
plt.ylabel("Categoria")

plt.title(
    "Disponibilidade ponderada por categoria"
)

plt.legend()
plt.tight_layout()

plt.show()
`

### C
`python
eda_demanda = base_eda_promo.copy()

eda_demanda["DIA_SEMANA_NUM"] = (
    eda_demanda["DATA"].dt.dayofweek
)

nomes_dias = {
    0: "Segunda",
    1: "Terça",
    2: "Quarta",
    3: "Quinta",
    4: "Sexta",
    5: "Sábado",
    6: "Domingo"
}

eda_demanda["DIA_SEMANA"] = (
    eda_demanda["DIA_SEMANA_NUM"]
    .map(nomes_dias)
)

demanda_dia_semana = (
    eda_demanda
    .groupby(
        ["DIA_SEMANA_NUM", "DIA_SEMANA"],
        as_index=False
    )
    .agg(
        VENDA_MEDIA=("VENDAS", "mean"),
        VENDA_MEDIANA=("VENDAS", "median")
    )
    .sort_values("DIA_SEMANA_NUM")
)

display(demanda_dia_semana)
`

### C
`python
plt.figure(figsize=(9, 5))

plt.bar(
    demanda_dia_semana["DIA_SEMANA"],
    demanda_dia_semana["VENDA_MEDIA"]
)

plt.title(
    "Venda média por SKU segundo o dia da semana"
)

plt.xlabel("Dia da semana")
plt.ylabel("Quantidade média vendida")

plt.grid(
    axis="y",
    alpha=0.2
)

plt.show()
`

### C
`python
eda_demanda["MES_ANO"] = (
    eda_demanda["DATA"]
    .dt.to_period("M")
    .astype(str)
)

demanda_mensal = (
    eda_demanda
    .groupby("MES_ANO", as_index=False)
    .agg(
        DEMANDA_TOTAL=("VENDAS", "sum"),
        VENDA_MEDIA_SKU_DIA=("VENDAS", "mean")
    )
)

display(demanda_mensal)
`

### C
`python
plt.figure(figsize=(14, 6))

plt.plot(
    demanda_mensal["MES_ANO"],
    demanda_mensal["VENDA_MEDIA_SKU_DIA"],
    marker="o"
)

plt.xticks(rotation=45)

plt.xlabel("Mês")
plt.ylabel("Venda média por SKU/dia")

plt.title(
    "Evolução mensal da demanda"
)

plt.grid(alpha=0.2)

plt.tight_layout()
plt.show()
`

### C
`python
consistencia_pedido = (
    df_lead
    .groupby("N_PED")
    .agg(
        N_FORNECEDORES=("FORNECEDOR", "nunique"),
        N_DT_PEDIDO=("DT_PEDIDO", "nunique"),
        N_DT_RECEB=("DT_RECEB", "nunique"),
        N_LT=("LT", "nunique")
    )
)

pedidos_inconsistentes = consistencia_pedido[
    (consistencia_pedido["N_FORNECEDORES"] > 1) |
    (consistencia_pedido["N_DT_PEDIDO"] > 1) |
    (consistencia_pedido["N_DT_RECEB"] > 1) |
    (consistencia_pedido["N_LT"] > 1)
]

print(
    "Pedidos com inconsistências logísticas:",
    len(pedidos_inconsistentes)
)
`

### C
`python
# Quantificar qual tipo de inconsistência existe dentro dos pedidos

resumo_inconsistencias = pd.DataFrame({
    "TIPO": [
        "Mais de um fornecedor",
        "Mais de uma data de pedido",
        "Mais de uma data de recebimento",
        "Mais de um Lead Time"
    ],
    "QTD_PEDIDOS": [
        (consistencia_pedido["N_FORNECEDORES"] > 1).sum(),
        (consistencia_pedido["N_DT_PEDIDO"] > 1).sum(),
        (consistencia_pedido["N_DT_RECEB"] > 1).sum(),
        (consistencia_pedido["N_LT"] > 1).sum()
    ]
})

display(resumo_inconsistencias)
`

### C
`python
display(
    pedidos_inconsistentes
    .sort_values(
        ["N_FORNECEDORES", "N_DT_PEDIDO", "N_DT_RECEB", "N_LT"],
        ascending=False
    )
    .head(31)
)
`

### C
`python
# Mostrar todas as linhas originais dos pedidos inconsistentes

ids_inconsistentes = pedidos_inconsistentes.index

detalhe_inconsistencias = (
    df_lead[
        df_lead["N_PED"].isin(ids_inconsistentes)
    ]
    .sort_values(
        ["N_PED", "DT_PEDIDO", "DT_RECEB", "SKU"]
    )
)

display(
    detalhe_inconsistencias[
        [
            "N_PED",
            "SKU",
            "FORNECEDOR",
            "DT_PEDIDO",
            "DT_RECEB",
            "LT",
            "QTD_PED",
            "QTD_REC"
        ]
    ]
)
`

### C
`python
lead_pedido = (
    df_lead
    .groupby("N_PED", as_index=False)
    .agg(
        FORNECEDOR=("FORNECEDOR", "first"),
        DT_PEDIDO=("DT_PEDIDO", "first"),

        # Último recebimento do pedido
        DT_RECEB_FINAL=("DT_RECEB", "max"),

        # Lead Time até completar o pedido
        LT_PEDIDO=("LT", "max"),

        # Quantidades totais
        QTD_PED_TOTAL=("QTD_PED", "sum"),
        QTD_REC_TOTAL=("QTD_REC", "sum"),

        # Quantidade de SKUs
        N_SKUS=("SKU", "nunique"),

        # Quantas datas de recebimento existiram
        N_RECEBIMENTOS=("DT_RECEB", "nunique")
    )
)

lead_pedido["RECEBIMENTO_FRACIONADO"] = (
    lead_pedido["N_RECEBIMENTOS"] > 1
).astype(int)

ranking_fornecedores = (
    lead_pedido
    .groupby("FORNECEDOR")
    .agg(
        QTD_PEDIDOS=("N_PED", "nunique"),
        MEDIA_LT=("LT_PEDIDO", "mean"),
        MEDIANA_LT=("LT_PEDIDO", "median"),
        DP_LT=("LT_PEDIDO", "std"),
        MAX_LT=("LT_PEDIDO", "max"),
        PERC_FRACIONADOS=("RECEBIMENTO_FRACIONADO", "mean")
    )
    .reset_index()
)

ranking_fornecedores["PERC_FRACIONADOS"] *= 100
`

### C
`python
ranking_fornecedores = (
    lead_pedido
    .groupby("FORNECEDOR")
    .agg(
        QTD_PEDIDOS=("N_PED", "nunique"),
        MEDIA_LT=("LT_PEDIDO", "mean"),
        MEDIANA_LT=("LT_PEDIDO", "median"),
        DP_LT=("LT_PEDIDO", "std"),
        MAX_LT=("LT_PEDIDO", "max")
    )
    .reset_index()
)


MIN_PEDIDOS = 5


ranking_fornecedores_confiavel = (
    ranking_fornecedores[
        ranking_fornecedores["QTD_PEDIDOS"] >= MIN_PEDIDOS
    ]
    .sort_values(
        "DP_LT",
        ascending=False
    )
)


display(
    ranking_fornecedores_confiavel.head(15)
)
`

### C
`python
ranking_produtos = (
    df_lead
    .groupby("SKU")
    .agg(
        QTD_PEDIDOS=("N_PED", "nunique"),
        MEDIA_LT=("LT", "mean"),
        MEDIANA_LT=("LT", "median"),
        DP_LT=("LT", "std"),
        MAX_LT=("LT", "max")
    )
    .reset_index()
)

ranking_produtos = (
    ranking_produtos[
        ranking_produtos["QTD_PEDIDOS"] >= 7
    ]
    .sort_values(
        "DP_LT",
        ascending=False
    )
)

display(
    ranking_produtos.head(15)
)
`

### M
## Prever a quantidade vendida por SKU em cada dia, utilizando apenas informações disponíveis antes da data prevista e informações conhecidas antecipadamente, como o calendário promocional.

### C
`python
base_demanda = base_eda_promo.copy()

base_demanda = (
    base_demanda
    .sort_values(["SKU", "DATA"])
    .reset_index(drop=True)
)

print(base_demanda.shape)
display(base_demanda.head())
`

### C
`python
print("Período:")
print(base_demanda["DATA"].min())
print(base_demanda["DATA"].max())

print("\nSKUs:")
print(base_demanda["SKU"].nunique())

print("\nColunas:")
print(base_demanda.columns.tolist())
`

### C
`python
base_demanda["VENDAS"].describe(
    percentiles=[0.50, 0.75, 0.90, 0.95, 0.99]
)

print(
    "Percentual de dias com venda zero:",
    (base_demanda["VENDAS"] == 0).mean()
)

print(
    "Máximo:",
    base_demanda["VENDAS"].max()
)
`

### C
`python
plt.figure(figsize=(10, 5))

plt.hist(
    base_demanda["VENDAS"],
    bins=50
)

plt.xlabel("Quantidade vendida")
plt.ylabel("Frequência")
plt.title("Distribuição da demanda diária")

plt.show()
`

### C
`python
zeros_por_sku = (
    base_demanda
    .groupby("SKU")
    .agg(
        DIAS=("DATA", "count"),
        DIAS_ZERO=("VENDAS", lambda x: (x == 0).sum())
    )
)

zeros_por_sku["PERC_ZERO"] = (
    zeros_por_sku["DIAS_ZERO"] /
    zeros_por_sku["DIAS"]
)

display(
    zeros_por_sku
    .sort_values("PERC_ZERO", ascending=False)
    .head(20)
)
`

### C
`python
eda_lags = base_demanda.copy()

for lag in [1, 7, 14, 28]:

    eda_lags[f"LAG_{lag}"] = (
        eda_lags
        .groupby("SKU")["VENDAS"]
        .shift(lag)
    )

correlacoes_lags = {}

for lag in [1, 7, 14, 28]:

    corr = (
        eda_lags[
            ["VENDAS", f"LAG_{lag}"]
        ]
        .corr()
        .iloc[0, 1]
    )

    correlacoes_lags[f"LAG_{lag}"] = corr

correlacoes_lags

corr_lags_df = pd.DataFrame(
    correlacoes_lags.items(),
    columns=["LAG", "CORRELACAO"]
)

display(corr_lags_df)
`

### C
`python
promo_mes = (
    base_demanda[
        base_demanda["EM_PROMO"] == 1
    ]
    .assign(
        MES_ANO=lambda x:
            x["DATA"].dt.to_period("M").astype(str)
    )
    .groupby("MES_ANO")
    .size()
)

display(promo_mes)
`

### C
`python
plt.figure(figsize=(14, 5))

promo_mes.plot(kind="bar")

plt.ylabel("SKU-dias em promoção")
plt.xlabel("Mês")
plt.title("Distribuição das promoções ao longo do tempo")

plt.xticks(rotation=45)

plt.show()
`

### C
`python
#Engenharia de variaveis, lags, medias e desvio padrao

base_demanda["DIA_SEMANA"] = (
    base_demanda["DATA"].dt.dayofweek
)

base_demanda["DIA_MES"] = (
    base_demanda["DATA"].dt.day
)

base_demanda["MES"] = (
    base_demanda["DATA"].dt.month
)

base_demanda["SEMANA_ANO"] = (
    base_demanda["DATA"]
    .dt.isocalendar()
    .week
    .astype(int)
)

base_demanda["FIM_SEMANA"] = (
    base_demanda["DIA_SEMANA"]
    .isin([5, 6])
    .astype(int)
)

for lag in [1, 7, 14, 28]:

    base_demanda[f"LAG_{lag}"] = (
        base_demanda
        .groupby("SKU")["VENDAS"]
        .shift(lag)
    )


for janela in [7, 14, 28]:

    base_demanda[
        f"MEDIA_{janela}"
    ] = (
        base_demanda
        .groupby("SKU")["VENDAS"]
        .transform(
            lambda x:
            x.shift(1)
            .rolling(janela)
            .mean()
        )
    )

base_demanda["DP_28"] = (
    base_demanda
    .groupby("SKU")["VENDAS"]
    .transform(
        lambda x:
        x.shift(1)
        .rolling(28)
        .std()
    )
)
`

### C
`python
base_demanda["DESCONTO_AUSENTE"] = (
    (
        (base_demanda["EM_PROMO"] == 1)
        &
        (base_demanda["PERC_DESCONTO"].isna())
    )
    .astype(int)
)
`

### C
`python
features_sem_promo = [

    "SKU",
    "CATEGORIA",
    "SUBCATEGORIA",

    "DIA_SEMANA",
    "DIA_MES",
    "MES",
    "SEMANA_ANO",
    "FIM_SEMANA",

    "LAG_1",
    "LAG_7",
    "LAG_14",
    "LAG_28",

    "MEDIA_7",
    "MEDIA_14",
    "MEDIA_28",

    "DP_28"
]

features_com_promo = (
    features_sem_promo
    +
    [
        "EM_PROMO",
        "PERC_DESCONTO",
        "DESCONTO_AUSENTE"
    ]
)
`

### C
`python
base_modelo = (
    base_demanda[
        base_demanda["MEDIA_28"].notna()
        &
        base_demanda["LAG_28"].notna()
    ]
    .copy()
)

print(base_modelo.shape)

print(
    base_modelo["DATA"].min(),
    base_modelo["DATA"].max()
)
`

### C
`python
#Separaçao temporal

treino = base_modelo[
    base_modelo["DATA"] <= "2025-08-31"
].copy()

validacao = base_modelo[
    (base_modelo["DATA"] >= "2025-09-01")
    &
    (base_modelo["DATA"] <= "2025-10-31")
].copy()

teste = base_modelo[
    base_modelo["DATA"] >= "2025-11-01"
].copy()

print("Treino:", treino.shape)
print("Validação:", validacao.shape)
print("Teste:", teste.shape)
`

### C
`python
resumo_split = pd.DataFrame({

    "BASE": [
        "Treino",
        "Validação",
        "Teste"
    ],

    "MEDIA_VENDAS": [
        treino["VENDAS"].mean(),
        validacao["VENDAS"].mean(),
        teste["VENDAS"].mean()
    ],

    "PERC_PROMO": [
        treino["EM_PROMO"].mean(),
        validacao["EM_PROMO"].mean(),
        teste["EM_PROMO"].mean()
    ],

    "SKUS": [
        treino["SKU"].nunique(),
        validacao["SKU"].nunique(),
        teste["SKU"].nunique()
    ]
})

display(resumo_split)
`

### C
`python
validacao["PREV_LAG7"] = (
    validacao["LAG_7"]
)

validacao["PREV_MEDIA28"] = (
    validacao["MEDIA_28"]
)

from sklearn.metrics import (
    mean_absolute_error,
    mean_squared_error
)

def calcular_metricas(real, previsto):

    mae = mean_absolute_error(
        real,
        previsto
    )

    rmse = np.sqrt(
        mean_squared_error(
            real,
            previsto
        )
    )

    wape = (
        np.abs(real - previsto).sum()
        /
        np.abs(real).sum()
    )

    return {
        "MAE": mae,
        "RMSE": rmse,
        "WAPE": wape
    }
`

### C
`python
metricas_lag7 = calcular_metricas(
    validacao["VENDAS"],
    validacao["PREV_LAG7"]
)

metricas_media28 = calcular_metricas(
    validacao["VENDAS"],
    validacao["PREV_MEDIA28"]
)

print("LAG 7")
print(metricas_lag7)

print()

print("Média 28")
print(metricas_media28)
`

### M
## Implementaçao do RFR


### C
`python
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline

from sklearn.preprocessing import OneHotEncoder
from sklearn.impute import SimpleImputer

from sklearn.ensemble import RandomForestRegressor
`

### C
`python
variaveis_categoricas = [
    "SKU",
    "CATEGORIA",
    "SUBCATEGORIA"
]

variaveis_numericas_sem_promo = [
    coluna
    for coluna in features_sem_promo
    if coluna not in variaveis_categoricas
]
`

### C
`python
preprocessador_sem_promo = ColumnTransformer(

    transformers=[

        (
            "categoricas",

            OneHotEncoder(
                handle_unknown="ignore"
            ),

            variaveis_categoricas
        ),

        (
            "numericas",

            SimpleImputer(
                strategy="median"
            ),

            variaveis_numericas_sem_promo
        )
    ]
)
`

### C
`python
modelo_A = Pipeline(

    steps=[

        (
            "preprocessamento",
            preprocessador_sem_promo
        ),

        (
            "modelo",
            RandomForestRegressor(
                n_estimators=100,
                max_depth=12,
                min_samples_leaf=5,
                n_jobs=-1,
                random_state=42
            )
        )
    ]
)
`

### C
`python
cadastro_sku = (
    df_vendas[
        [
            "SKU",
            "CATEGORIA",
            "SUBCATEGORIA"
        ]
    ]
    .drop_duplicates()
    .copy()
)

print(
    "Linhas no cadastro:",
    len(cadastro_sku)
)

print(
    "SKUs únicos:",
    cadastro_sku["SKU"].nunique()
)
`

### C
`python
base_demanda = (
    base_demanda
    .merge(
        cadastro_sku,
        on="SKU",
        how="left",
        validate="many_to_one"
    )
)
`

### C
`python
print(
    base_demanda[
        [
            "SKU",
            "CATEGORIA",
            "SUBCATEGORIA"
        ]
    ]
    .isna()
    .sum()
)
`

### C
`python
display(
    base_demanda[
        [
            "DATA",
            "SKU",
            "CATEGORIA",
            "SUBCATEGORIA",
            "VENDAS",
            "EM_PROMO",
            "PERC_DESCONTO"
        ]
    ]
    .head(10)
)
`

### C
`python
base_modelo = (
    base_demanda[
        base_demanda["MEDIA_28"].notna()
        &
        base_demanda["LAG_28"].notna()
    ]
    .copy()
)
`

### C
`python
treino = base_modelo[
    base_modelo["DATA"] <= "2025-08-31"
].copy()


validacao = base_modelo[
    (base_modelo["DATA"] >= "2025-09-01")
    &
    (base_modelo["DATA"] <= "2025-10-31")
].copy()


teste = base_modelo[
    base_modelo["DATA"] >= "2025-11-01"
].copy()
`

### C
`python
print("Colunas necessárias para o modelo:")
print(features_sem_promo)

print("\nColunas ausentes no treino:")

colunas_ausentes = [
    coluna
    for coluna in features_sem_promo
    if coluna not in treino.columns
]

print(colunas_ausentes)
`

### C
`python
X_train_A = treino[
    features_sem_promo
]

y_train = treino["VENDAS"]

X_val_A = validacao[
    features_sem_promo
]

y_val = validacao["VENDAS"]

`

### C
`python
modelo_A.fit(
    X_train_A,
    y_train
)
`

### C
`python
pred_A = modelo_A.predict(
    X_val_A
)

pred_A = np.clip(
    pred_A,
    0,
    None
)
`

### C
`python
metricas_A = calcular_metricas(
    y_val,
    pred_A
)

metricas_A
`

### M
## Avaliacao do modelo b: com promoçao


### C
`python
variaveis_numericas_com_promo = [
    coluna
    for coluna in features_com_promo
    if coluna not in variaveis_categoricas
]
`

### C
`python
preprocessador_com_promo = ColumnTransformer(

    transformers=[

        (
            "categoricas",

            OneHotEncoder(
                handle_unknown="ignore"
            ),

            variaveis_categoricas
        ),

        (
            "numericas",

            SimpleImputer(
                strategy="median"
            ),

            variaveis_numericas_com_promo
        )
    ]
)
`

### C
`python
modelo_B = Pipeline(

    steps=[

        (
            "preprocessamento",
            preprocessador_com_promo
        ),

        (
            "modelo",
            RandomForestRegressor(
                n_estimators=100,
                max_depth=12,
                min_samples_leaf=5,
                n_jobs=-1,
                random_state=42
            )
        )
    ]
)
`

### C
`python
X_train_B = treino[
    features_com_promo
]

X_val_B = validacao[
    features_com_promo
]


`

### C
`python
modelo_B.fit(
    X_train_B,
    y_train
)
`

### C
`python
pred_B = modelo_B.predict(
    X_val_B
)

pred_B = np.clip(
    pred_B,
    0,
    None
)
`

### C
`python
metricas_B = calcular_metricas(
    y_val,
    pred_B
)

metricas_B
`

### C
`python
resultados = pd.DataFrame({

    "MODELO": [
        "LAG 7",
        "Média 28",
        "Random Forest sem promoção",
        "Random Forest com promoção"
    ],

    "MAE": [
        metricas_lag7["MAE"],
        metricas_media28["MAE"],
        metricas_A["MAE"],
        metricas_B["MAE"]
    ],

    "RMSE": [
        metricas_lag7["RMSE"],
        metricas_media28["RMSE"],
        metricas_A["RMSE"],
        metricas_B["RMSE"]
    ],

    "WAPE": [
        metricas_lag7["WAPE"],
        metricas_media28["WAPE"],
        metricas_A["WAPE"],
        metricas_B["WAPE"]
    ]
})

display(
    resultados
    .sort_values("WAPE")
)
`

### C
`python
validacao["PREV_SEM_PROMO"] = pred_A
validacao["PREV_COM_PROMO"] = pred_B

val_promo = validacao[
    validacao["EM_PROMO"] == 1
]

resultado_A_promo = calcular_metricas(
    val_promo["VENDAS"],
    val_promo["PREV_SEM_PROMO"]
)

resultado_B_promo = calcular_metricas(
    val_promo["VENDAS"],
    val_promo["PREV_COM_PROMO"]
)
`

### C
`python
print("Sem variáveis de promoção:")
print(resultado_A_promo)

print()

print("Com variáveis de promoção:")
print(resultado_B_promo)
`

### C
`python
validacao["PREV_MODELO"] = pred_B

serie_validacao = (
    validacao
    .groupby("DATA", as_index=False)
    .agg(
        REAL=("VENDAS", "sum"),
        PREVISTO=("PREV_MODELO", "sum")
    )
)
`

### C
`python
plt.figure(figsize=(14, 6))

plt.plot(
    serie_validacao["DATA"],
    serie_validacao["REAL"],
    label="Real"
)

plt.plot(
    serie_validacao["DATA"],
    serie_validacao["PREVISTO"],
    label="Previsto"
)

plt.xlabel("Data")
plt.ylabel("Quantidade vendida")

plt.title(
    "Demanda real × prevista"
)

plt.legend()
plt.grid(alpha=0.2)

plt.show()
`

### C
`python
erro_sku = (
    validacao
    .groupby("SKU")
    .apply(
        lambda x:
        pd.Series({

            "MAE":
                mean_absolute_error(
                    x["VENDAS"],
                    x["PREV_MODELO"]
                ),

            "WAPE":
                (
                    np.abs(
                        x["VENDAS"] -
                        x["PREV_MODELO"]
                    ).sum()
                    /
                    x["VENDAS"].sum()
                    if x["VENDAS"].sum() > 0
                    else np.nan
                )
        })
    )
    .reset_index()
)

display(
    erro_sku
    .sort_values(
        "WAPE",
        ascending=False
    )
    .head(15)
)
`

### M
## Modelagem do Lead Time

### C
`python
base_lt = df_lead[
    [
        "N_PED",
        "SKU",
        "FORNECEDOR",
        "QTD_PED",
        "DT_PEDIDO",
        "LT"
    ]
].copy()

base_lt = (
    base_lt
    .sort_values(
        ["DT_PEDIDO", "N_PED", "SKU"]
    )
    .reset_index(drop=True)
)

display(base_lt.head())

print(base_lt.shape)
`

### C
`python
print("Linhas:", len(base_lt))
print("Pedidos:", base_lt["N_PED"].nunique())
print("SKUs:", base_lt["SKU"].nunique())
print("Fornecedores:", base_lt["FORNECEDOR"].nunique())

print("\nNulos:")
print(base_lt.isna().sum())

print("\nDuplicidade N_PED + SKU:")
print(
    base_lt
    .duplicated(
        subset=["N_PED", "SKU"]
    )
    .sum()
)
`

### C
`python
display(
    base_lt["LT"].describe(
        percentiles=[
            0.50,
            0.75,
            0.90,
            0.95,
            0.99
        ]
    )
)
`

### C
`python
plt.figure(figsize=(10, 5))

plt.hist(
    base_lt["LT"],
    bins=40
)

plt.xlabel("Lead Time (dias)")
plt.ylabel("Frequência")

plt.title(
    "Distribuição do Lead Time"
)

plt.show()
`

### C
`python
historico_fornecedor = (
    base_lt
    .groupby("FORNECEDOR")
    .agg(
        N_OBSERVACOES=("LT", "size"),
        N_PEDIDOS=("N_PED", "nunique"),
        MEDIA_LT=("LT", "mean"),
        MEDIANA_LT=("LT", "median"),
        DP_LT=("LT", "std")
    )
    .sort_values(
        "N_PEDIDOS",
        ascending=False
    )
)

display(historico_fornecedor)
`

### C
`python
historico_fornecedor[
    "N_PEDIDOS"
].describe()
`

### C
`python
historico_sku = (
    base_lt
    .groupby("SKU")
    .agg(
        N_PEDIDOS=("N_PED", "nunique"),
        MEDIA_LT=("LT", "mean"),
        MEDIANA_LT=("LT", "median"),
        DP_LT=("LT", "std")
    )
    .sort_values(
        "N_PEDIDOS",
        ascending=False
    )
)

display(historico_sku)

print(
    historico_sku["N_PEDIDOS"]
    .describe()
)
`

### C
`python
corr_qtd_lt = (
    base_lt[
        ["QTD_PED", "LT"]
    ]
    .corr(method="spearman")
    .iloc[0, 1]
)

print(
    "Correlação QTD_PED × LT:",
    round(corr_qtd_lt, 3)
)
`

### C
`python
plt.figure(figsize=(9, 5))

plt.scatter(
    base_lt["QTD_PED"],
    base_lt["LT"],
    alpha=0.3
)

plt.xlabel("Quantidade pedida")
plt.ylabel("Lead Time (dias)")

plt.title(
    "Quantidade pedida × Lead Time"
)

plt.show()
`

### C
`python
base_lt["ANO_PEDIDO"] = (
    base_lt["DT_PEDIDO"].dt.year
)

base_lt["MES_PEDIDO"] = (
    base_lt["DT_PEDIDO"].dt.month
)

base_lt["DIA_SEMANA_PEDIDO"] = (
    base_lt["DT_PEDIDO"].dt.dayofweek
)

base_lt["TRIMESTRE_PEDIDO"] = (
    base_lt["DT_PEDIDO"].dt.quarter
)
`

### C
`python
data_inicio = (
    base_lt["DT_PEDIDO"].min()
)

base_lt["DIAS_DESDE_INICIO"] = (
    base_lt["DT_PEDIDO"] -
    data_inicio
).dt.days
`

### C
`python
base_lt["LOG_QTD_PED"] = (
    np.log1p(
        base_lt["QTD_PED"]
    )
)
`

### C
`python
features_lt = [

    # Produto / fornecedor
    "SKU",
    "FORNECEDOR",

    # Pedido
    "LOG_QTD_PED",

    # Calendário
    "ANO_PEDIDO",
    "MES_PEDIDO",
    "DIA_SEMANA_PEDIDO",
    "TRIMESTRE_PEDIDO",

    # Tendência
    "DIAS_DESDE_INICIO"
]

target_lt = "LT"
`

### C
`python
treino_lt = base_lt[
    base_lt["DT_PEDIDO"]
    <= "2025-08-31"
].copy()


validacao_lt = base_lt[
    (
        base_lt["DT_PEDIDO"]
        >= "2025-09-01"
    )
    &
    (
        base_lt["DT_PEDIDO"]
        <= "2025-10-31"
    )
].copy()


teste_lt = base_lt[
    base_lt["DT_PEDIDO"]
    >= "2025-11-01"
].copy()
`

### C
`python
print(
    "Treino:",
    treino_lt.shape
)

print(
    "Validação:",
    validacao_lt.shape
)

print(
    "Teste:",
    teste_lt.shape
)

print(
    "SKUs treino:",
    treino_lt["SKU"].nunique()
)

print(
    "SKUs validação:",
    validacao_lt["SKU"].nunique()
)

print(
    "SKUs teste:",
    teste_lt["SKU"].nunique()
)
`

### C
`python
resumo_split_lt = pd.DataFrame({

    "BASE": [
        "Treino",
        "Validação",
        "Teste"
    ],

    "N": [
        len(treino_lt),
        len(validacao_lt),
        len(teste_lt)
    ],

    "LT_MEDIO": [
        treino_lt["LT"].mean(),
        validacao_lt["LT"].mean(),
        teste_lt["LT"].mean()
    ],

    "LT_MEDIANO": [
        treino_lt["LT"].median(),
        validacao_lt["LT"].median(),
        teste_lt["LT"].median()
    ],

    "DP_LT": [
        treino_lt["LT"].std(),
        validacao_lt["LT"].std(),
        teste_lt["LT"].std()
    ]
})

display(resumo_split_lt)
`

### C
`python
lt_mediana_global = (
    treino_lt["LT"].median()
)

validacao_lt[
    "PREV_GLOBAL"
] = lt_mediana_global
`

### C
`python
mediana_fornecedor = (
    treino_lt
    .groupby("FORNECEDOR")["LT"]
    .median()
)

validacao_lt[
    "PREV_FORNECEDOR"
] = (
    validacao_lt["FORNECEDOR"]
    .map(mediana_fornecedor)
    .fillna(lt_mediana_global)
)

mediana_sku = (
    treino_lt
    .groupby("SKU")["LT"]
    .median()
)

validacao_lt[
    "PREV_SKU"
] = (
    validacao_lt["SKU"]
    .map(mediana_sku)
    .fillna(
        validacao_lt[
            "PREV_FORNECEDOR"
        ]
    )
)
`

### C
`python
from sklearn.metrics import (
    mean_absolute_error,
    mean_squared_error,
    median_absolute_error
)

def metricas_lt(real, previsto):

    mae = mean_absolute_error(
        real,
        previsto
    )

    rmse = np.sqrt(
        mean_squared_error(
            real,
            previsto
        )
    )

    medae = median_absolute_error(
        real,
        previsto
    )

    return {
        "MAE": mae,
        "RMSE": rmse,
        "MedAE": medae
    }
`

### C
`python
metricas_global = metricas_lt(
    validacao_lt["LT"],
    validacao_lt["PREV_GLOBAL"]
)

metricas_fornecedor = metricas_lt(
    validacao_lt["LT"],
    validacao_lt["PREV_FORNECEDOR"]
)

metricas_sku = metricas_lt(
    validacao_lt["LT"],
    validacao_lt["PREV_SKU"]
)


print("Mediana global")
print(metricas_global)

print()

print("Mediana fornecedor")
print(metricas_fornecedor)

print()

print("Mediana SKU")
print(metricas_sku)
`

### C
`python
categoricas_lt = [
    "SKU",
    "FORNECEDOR"
]

numericas_lt = [
    "LOG_QTD_PED",
    "ANO_PEDIDO",
    "MES_PEDIDO",
    "DIA_SEMANA_PEDIDO",
    "TRIMESTRE_PEDIDO",
    "DIAS_DESDE_INICIO"
]
`

### C
`python
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline

from sklearn.preprocessing import (
    OneHotEncoder
)

from sklearn.impute import (
    SimpleImputer
)

from sklearn.ensemble import (
    RandomForestRegressor
)
`

### C
`python
preprocessador_lt = (
    ColumnTransformer(
        transformers=[

            (
                "categoricas",

                OneHotEncoder(
                    handle_unknown="ignore"
                ),

                categoricas_lt
            ),

            (
                "numericas",

                SimpleImputer(
                    strategy="median"
                ),

                numericas_lt
            )
        ]
    )
)
`

### C
`python
modelo_lt = Pipeline(

    steps=[

        (
            "preprocessamento",
            preprocessador_lt
        ),

        (
            "modelo",

            RandomForestRegressor(
                n_estimators=100,
                max_depth=10,
                min_samples_leaf=3,
                n_jobs=-1,
                random_state=42
            )
        )
    ]
)
`

### C
`python
X_train_lt = (
    treino_lt[
        features_lt
    ]
)

y_train_lt = (
    treino_lt["LT"]
)


X_val_lt = (
    validacao_lt[
        features_lt
    ]
)

y_val_lt = (
    validacao_lt["LT"]
)
`

### C
`python
modelo_lt.fit(
    X_train_lt,
    y_train_lt
)
`

### C
`python
pred_lt = (
    modelo_lt
    .predict(X_val_lt)
)

pred_lt = np.clip(
    pred_lt,
    0,
    None
)
`

### C
`python
metricas_modelo_lt = (
    metricas_lt(
        y_val_lt,
        pred_lt
    )
)

print(
    metricas_modelo_lt
)
`

### C
`python
comparacao_lt = pd.DataFrame({

    "MODELO": [
        "Mediana global",
        "Mediana fornecedor",
        "Mediana SKU",
        "Random Forest"
    ],

    "MAE": [
        metricas_global["MAE"],
        metricas_fornecedor["MAE"],
        metricas_sku["MAE"],
        metricas_modelo_lt["MAE"]
    ],

    "RMSE": [
        metricas_global["RMSE"],
        metricas_fornecedor["RMSE"],
        metricas_sku["RMSE"],
        metricas_modelo_lt["RMSE"]
    ],

    "MedAE": [
        metricas_global["MedAE"],
        metricas_fornecedor["MedAE"],
        metricas_sku["MedAE"],
        metricas_modelo_lt["MedAE"]
    ]
})

display(
    comparacao_lt
    .sort_values("MAE")
)
`

### C
`python
validacao_lt[
    "LT_PREVISTO"
] = pred_lt

validacao_lt[
    "ERRO_LT"
] = (
    validacao_lt["LT_PREVISTO"]
    -
    validacao_lt["LT"]
)

validacao_lt[
    "ERRO_ABS_LT"
] = (
    validacao_lt[
        "ERRO_LT"
    ].abs()
)
`

### C
`python
plt.figure(figsize=(8, 6))

plt.scatter(
    validacao_lt["LT"],
    validacao_lt["LT_PREVISTO"],
    alpha=0.5
)

limite = max(
    validacao_lt["LT"].max(),
    validacao_lt[
        "LT_PREVISTO"
    ].max()
)

plt.plot(
    [0, limite],
    [0, limite],
    linestyle="--"
)

plt.xlabel(
    "Lead Time real"
)

plt.ylabel(
    "Lead Time previsto"
)

plt.title(
    "Lead Time real × previsto"
)

plt.show()
`

### C
`python
validacao_lt[
    "SUBESTIMOU_LT"
] = (
    validacao_lt[
        "LT_PREVISTO"
    ]
    <
    validacao_lt["LT"]
).astype(int)

print(
    "Percentual de LT subestimado:",
    validacao_lt[
        "SUBESTIMOU_LT"
    ].mean()
)

print(
    "Erro médio quando subestima:",
    (
        validacao_lt.loc[
            validacao_lt[
                "SUBESTIMOU_LT"
            ] == 1,
            "LT"
        ]
        -
        validacao_lt.loc[
            validacao_lt[
                "SUBESTIMOU_LT"
            ] == 1,
            "LT_PREVISTO"
        ]
    ).mean()
)
`

### C
`python
erro_fornecedor_lt = (
    validacao_lt
    .groupby("FORNECEDOR")
    .agg(
        N=("LT", "size"),
        LT_REAL_MEDIO=("LT", "mean"),
        LT_PREV_MEDIO=(
            "LT_PREVISTO",
            "mean"
        ),
        MAE=(
            "ERRO_ABS_LT",
            "mean"
        ),
        PERC_SUBESTIMACAO=(
            "SUBESTIMOU_LT",
            "mean"
        )
    )
    .sort_values(
        "MAE",
        ascending=False
    )
)

display(
    erro_fornecedor_lt.head(15)
)
`

### C
`python
erro_sku_lt = (
    validacao_lt
    .groupby("SKU")
    .agg(
        N=("LT", "size"),
        LT_REAL_MEDIO=("LT", "mean"),
        LT_PREV_MEDIO=(
            "LT_PREVISTO",
            "mean"
        ),
        MAE=(
            "ERRO_ABS_LT",
            "mean"
        ),
        PERC_SUBESTIMACAO=(
            "SUBESTIMOU_LT",
            "mean"
        )
    )
    .sort_values(
        "MAE",
        ascending=False
    )
)

display(
    erro_sku_lt.head(15)
)
`

### C
`python
pct_erro_3dias = (
    validacao_lt[
        "ERRO_ABS_LT"
    ]
    <= 3
).mean()

print(
    f"Previsões com erro até 3 dias: "
    f"{pct_erro_3dias:.1%}"
)

pct_erro_5dias = (
    validacao_lt[
        "ERRO_ABS_LT"
    ]
    <= 5
).mean()

print(
    f"Previsões com erro até 5 dias: "
    f"{pct_erro_5dias:.1%}"
)
`

### C
`python
print(
    "SKUs novos na validação:",
    len(
        set(validacao_lt["SKU"])
        -
        set(treino_lt["SKU"])
    )
)

print(
    "Fornecedores novos na validação:",
    len(
        set(validacao_lt["FORNECEDOR"])
        -
        set(treino_lt["FORNECEDOR"])
    )
)

print(
    "SKUs novos no teste:",
    len(
        set(teste_lt["SKU"])
        -
        set(treino_lt["SKU"])
    )
)

print(
    "Fornecedores novos no teste:",
    len(
        set(teste_lt["FORNECEDOR"])
        -
        set(treino_lt["FORNECEDOR"])
    )
)
`