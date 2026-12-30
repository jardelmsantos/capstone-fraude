<div align="center">

# 🛡️ Capstone: Detecção de Fraudes em E-commerce

### Análise exploratória e engenharia de dados para entender e combater fraudes em transações online

![Python](https://img.shields.io/badge/Python-3.15-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.1-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.11-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13-4c72b0)
![uv](https://img.shields.io/badge/uv-gerenciador-DE5FE9?logo=astral&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

</div>

---

## 📑 Sumário

1. [Resumo executivo](#-resumo-executivo)
2. [Contexto e problema de negócio](#-contexto-e-problema-de-negócio)
3. [Objetivos](#-objetivos)
4. [Os dados](#-os-dados)
5. [Arquitetura do pipeline](#-arquitetura-do-pipeline)
6. [Stack tecnológica e justificativas](#-stack-tecnológica-e-justificativas)
7. [Estrutura do repositório](#-estrutura-do-repositório)
8. [Metodologia, etapa por etapa](#-metodologia-etapa-por-etapa)
9. [Principais insights](#-principais-insights)
10. [Diagnóstico do modelo de fraude atual](#-diagnóstico-do-modelo-de-fraude-atual)
11. [Decisões técnicas e trade-offs](#-decisões-técnicas-e-trade-offs)
12. [Limitações conhecidas e débito técnico](#-limitações-conhecidas-e-débito-técnico)
13. [Roadmap](#-roadmap)
14. [Como reproduzir](#-como-reproduzir)
15. [Autor](#-autor)

---

## 🎯 Resumo executivo

Este projeto analisa **150.000 transações de e-commerce** feitas entre **08/03/2020 e 21/04/2020** em vários países da América Latina e do mundo. O objetivo é entender **quando, onde e como as fraudes acontecem** e preparar uma base limpa e confiável para modelagem preditiva.

| Indicador | Valor |
| :--- | ---: |
| Transações analisadas | **150.000** |
| Taxa de fraude | **5,0%** (7.500 transações) |
| Valor total fraudado | **$ 547.271,12** |
| Participação das fraudes no valor transacionado | **8,4%** |
| Ticket médio de fraude × legítima | **$ 72,97 × $ 41,97** (+74%) |
| AUC-ROC do score de fraude atual | **0,726** |

**Conclusões principais:**

- 🌙 **Compras de madrugada (0h–5h) têm 2,4× mais fraude** (11,3% contra 4,7% no resto do dia).
- 📄 **Não entregar o documento 1 multiplica o risco por 4,2×** (16,1% contra 3,8%). É o sinal individual mais forte encontrado.
- 💰 **O risco cresce com o valor:** compras acima de $ 500 têm **15% de fraude**, 3× a média.
- 🇧🇷 **O Brasil concentra o maior volume e a maior taxa** (5,5%), à frente da Argentina (3,7%) e do grupo "Outros" (2,5%).
- 🤖 **O modelo de fraude em produção tem poder discriminativo moderado** (AUC 0,726). Há espaço claro para um modelo próprio que use os sinais acima.

---

## 💼 Contexto e problema de negócio

Fraudes em pagamentos online geram **dois tipos de prejuízo** com consequências opostas:

| Erro | O que acontece | Impacto |
| :--- | :--- | :--- |
| **Falso negativo**: a fraude passa | *Chargeback*, perda da mercadoria, taxas da adquirente | Prejuízo financeiro direto |
| **Falso positivo**: um cliente legítimo é bloqueado | Venda perdida, atrito, cliente que não volta | Perda de receita e de reputação |

O problema é **altamente desbalanceado**: só 1 em cada 20 transações é fraude. Por isso a acurácia simples é uma métrica enganosa: um modelo que marca *tudo* como legítimo acerta 95% e não serve para nada. A análise deste projeto foi pensada com esse desbalanceamento em mente, olhando **taxas de fraude por segmento** em vez de contagens absolutas.

---

## 🧭 Objetivos

1. **Integrar** três fontes heterogêneas (Excel, CSV e JSON) em uma base única e consistente.
2. **Garantir a qualidade dos dados**: tipagem, duplicatas, valores nulos e padronização de categorias.
3. **Criar variáveis** com valor de negócio (dia da semana, hora, agrupamento de países, documentos binários).
4. **Fazer análises univariadas e bivariadas** para encontrar os padrões de fraude.
5. **Avaliar o modelo de fraude existente** (`score_fraude_modelo`) como *baseline*.
6. **Preparar o terreno** para uma etapa futura de modelagem supervisionada.

---

## 🗃️ Os dados

### Fontes brutas (`1.data/1.raw/`)

| Arquivo | Formato | Linhas | Conteúdo | Desafio de leitura |
| :--- | :--- | ---: | :--- | :--- |
| `compras_marco.xlsx` | Excel | 76.961 | Transações de março/2020 | Precisa de `openpyxl` |
| `compras_abril.csv` | CSV | 73.289 | Transações de abril/2020 | Separador `;` e decimal `,` (padrão brasileiro) |
| `documentos.json` | JSON | 150.000 | Documentos entregues em cada compra | Chave em *camelCase* (`idCompra`), valores `Y`/`N`/`null` |

### Dicionário de dados

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `id_compra` | int | Identificador único da transação (chave de junção) |
| `score_1` … `score_10` | numérico | Variáveis de risco **anonimizadas**, vindas de provedores e regras internas |
| `score_fraude_modelo` | int (0–100) | Score de risco do modelo antifraude atual |
| `pais` | categórica | País de origem da compra (52 países na base bruta) |
| `produto` | texto | Descrição livre do produto (~127 mil valores distintos) |
| `categoria_produto` | categórica | Categoria do produto, com hash (8.324 categorias) |
| `data_compra` | datetime | Data e hora da transação |
| `valor_compra` | float | Valor da compra em $ |
| `entrega_doc_1/2/3` | binária | Se o cliente entregou cada documento de verificação |
| `fraude` | binária | **Variável alvo**: 1 = fraude confirmada, 0 = legítima |

**Variáveis criadas na engenharia:**

| Coluna | Como é feita | Por quê |
| :--- | :--- | :--- |
| `dia_semana` | `data_compra.dt.dayofweek` com mapa para nomes em PT-BR | Captura padrões semanais de comportamento |
| `hora_compra` | `data_compra.dt.strftime('%H:%M')` | Captura padrões de horário (por exemplo, madrugada) |
| `pais_agrupado` | BR, AR e "Outros" | Reduz a cardinalidade e evita conclusões tiradas de amostras minúsculas |

### Bases processadas (`1.data/2.processed/`)

| Arquivo | Linhas × Colunas | Papel |
| :--- | :--- | :--- |
| `dados_marco_abril.csv` | 150.250 × 21 | Base integrada, **antes** da limpeza (checkpoint) |
| `dados_compras.csv` | 150.000 × 13 | Visão **transacional**: o quê, quando, onde, documentos e alvo |
| `fraudes_scores.csv` | 150.000 × 13 | Visão de **risco**: scores anonimizados, score do modelo e alvo |

> A base final foi dividida em duas visões **ligadas por `id_compra`**, como uma tabela fato e uma tabela de features. Isso separa os atributos de negócio, que analistas e áreas de negócio leem, dos sinais técnicos de risco, que alimentam a modelagem.

---

## 🏗️ Arquitetura do pipeline

```mermaid
flowchart LR
    subgraph RAW["📥 1.data/1.raw"]
        A[compras_marco.xlsx]
        B[compras_abril.csv]
        C[documentos.json]
    end

    subgraph NB1["📓 01 · Carregamento"]
        D["concat()<br/>março + abril"]
        E["merge(how='left')<br/>on id_compra"]
    end

    subgraph NB2["📓 02 · Limpeza e features"]
        F[Tipagem datetime]
        G[Remoção de 250 duplicatas]
        H[Imputação de nulos]
        I[Encoding Y/N → 1/0]
        J[Feature engineering]
    end

    subgraph PROC["💾 1.data/2.processed"]
        K[(dados_marco_abril.csv)]
        L[(dados_compras.csv)]
        M[(fraudes_scores.csv)]
    end

    subgraph EDA["📊 03–04 · Análises"]
        N[Univariada]
        O[Bivariada]
    end

    A --> D
    B --> D
    D --> E
    C --> E
    E --> K --> F --> G --> H --> I --> J
    J --> L
    J --> M
    L --> N
    M --> N
    L --> O
    M --> O
```

Cada notebook **lê de um checkpoint em disco e grava em outro**. Assim cada etapa pode ser reexecutada sozinha, a depuração fica mais fácil e a análise não depende do estado da memória de uma sessão anterior.

---

## 🧰 Stack tecnológica e justificativas

| Ferramenta | Para que foi usada | Por que essa escolha |
| :--- | :--- | :--- |
| **Python 3.15** | Linguagem base | É o padrão da indústria para ciência de dados, com o ecossistema mais maduro para análise, visualização e machine learning |
| **uv** (+ `uv.lock`) | Ambiente virtual e dependências | Muito mais rápido que `pip`/`poetry`. O *lockfile* garante **reprodutibilidade exata**: qualquer pessoa recria o mesmo ambiente, versão por versão |
| **pandas 3.x** | Leitura, integração, limpeza e agregações | API declarativa para dados tabulares (`concat`, `merge`, `groupby`, `pivot`, `melt`). A versão 3 traz *Copy-on-Write* e o tipo `str` nativo, mais seguros e eficientes |
| **NumPy** | Operações vetorizadas e transformação logarítmica | É a base numérica do pandas. Foi usado em `np.log10` para tratar a assimetria dos valores |
| **openpyxl** | *Engine* de leitura do `.xlsx` | O `pd.read_excel` depende dele para ler o formato Excel moderno |
| **Matplotlib** | Histogramas, barras e painéis em *subplots* | Controle fino de cada elemento do gráfico, necessário para painéis personalizados como os 7 *subplots* por dia da semana |
| **Seaborn** | Boxplots, heatmaps e barras agrupadas por `hue` | Gráficos estatísticos com pouco código, integrado ao pandas e com boas paletas (`Reds`, `coolwarm`) |
| **Jupyter Notebook** | Ambiente de análise | Junta código, resultado e narrativa num só lugar, o formato ideal para análise exploratória e para comunicar o raciocínio |

---

## 📂 Estrutura do repositório

```text
capstone-fraude/
├── 1.data/
│   ├── 1.raw/                       # Dados brutos (imutáveis, nunca editados)
│   │   ├── compras_marco.xlsx
│   │   ├── compras_abril.csv
│   │   └── documentos.json
│   └── 2.processed/                 # Saídas dos notebooks (checkpoints)
│       ├── dados_marco_abril.csv
│       ├── dados_compras.csv
│       └── fraudes_scores.csv
├── 2.notebooks/
│   ├── 1-carregamento-dados.ipynb   # Ingestão e integração
│   ├── 2-limpeza-dados.ipynb        # Qualidade de dados e features
│   ├── 3-analise-univariada.ipynb   # Distribuições individuais
│   └── 4-analise_bivariada.ipynb    # Relações com a variável alvo
├── src/capstone_fraude/             # Pacote Python (base para código reutilizável)
├── pyproject.toml                   # Metadados e dependências
├── uv.lock                          # Versões travadas
└── .python-version                  # Versão do Python do projeto
```

A estrutura segue o princípio do **dado bruto imutável**: nada em `1.raw/` é sobrescrito. Toda transformação gera um artefato novo em `2.processed/`, e qualquer resultado pode ser refeito a partir da origem.

---

## 🔬 Metodologia, etapa por etapa

### 📓 01 · Carregamento e integração de dados

**O que foi feito**

1. Leitura das três fontes, cada uma com sua estratégia:
   - `pd.read_excel()` para março.
   - `pd.read_csv(sep=";", decimal=",")` para abril. O parâmetro `decimal=","` é essencial: sem ele, valores como `0,7996` são lidos como texto.
   - `pd.read_json()` para os documentos.
2. Padronização dos nomes de colunas com `.rename()` (`idCompra` vira `id_compra`, `doc1` vira `entrega_doc_1` e assim por diante), adotando *snake_case* em todo o projeto.
3. **Empilhamento vertical** com `pd.concat([marco, abril], ignore_index=True)`, já que as duas bases têm o mesmo esquema. Resultado: 150.250 linhas.
4. **Junção horizontal** com `pd.merge(how='left', on='id_compra')`, equivalente a um `LEFT JOIN` em SQL.

**Por que `LEFT JOIN`?** A transação é a unidade de análise. O *left join* garante que **nenhuma compra se perca** caso falte o registro de documentos. Um *inner join* descartaria essas compras em silêncio e enviesaria a base.

---

### 📓 02 · Limpeza, qualidade de dados e engenharia de features

| Problema encontrado | Diagnóstico | Tratamento | Justificativa |
| :--- | :--- | :--- | :--- |
| `data_compra` como texto | `dtype: str` | `pd.to_datetime()` | Permite extrair hora, dia da semana e fazer filtros temporais |
| **250 linhas duplicadas** | `df.duplicated().sum()` | `drop_duplicates(keep='first')` | Duplicatas inflam contagens e distorcem taxas. Depois da remoção, `id_compra` volta a ser chave única (150.000) |
| `pais` nulo (194) | `isna().sum()` | `"Desconhecido"` | Preserva a linha e torna explícita a ausência, que pode ser um sinal de risco |
| `entrega_doc_2` nulo (108.857) | Ausência de registro | `"N"`, convertido depois para `0` | Interpretação de negócio: sem registro de entrega, o documento é tratado como não entregue |
| Nulos nos scores 2, 3, 4, 6, 9 e 10 | Até 12.984 (8,7%) | **Mediana** | A mediana é **robusta a outliers**, o que importa porque `score_3` vai de 0,16 a milhões. A média seria puxada pelos extremos |
| Scores com vírgula decimal | Lidos como `str` | `.str.replace(',', '.')` e `pd.to_numeric()` | Necessário para qualquer cálculo estatístico |
| Documentos em `Y`/`N` | Tipo texto | `.map({'Y': 1, 'N': 0})` | Codificação binária: permite calcular a taxa de entrega com `mean()` e já fica pronta para modelagem |
| 52 países, com cauda longa | 2 países têm 96% do volume | BR, AR e **"Outros"** | Países com 1 a 10 compras geram taxas de fraude sem significância estatística. O agrupamento estabiliza as estimativas |

**Engenharia de features temporais.** Fraude tem forte componente comportamental e horário: fraudadores tendem a agir quando há menos monitoramento humano. Extrair `dia_semana` e `hora_compra` transforma um *timestamp* bruto em sinais que a análise consegue interpretar.

**Separação em duas visões.** No fim, a base é dividida em `dados_compras` (atributos de negócio) e `fraudes_scores` (sinais de risco), ligadas por `id_compra`. Essa modelagem dimensional simplifica o consumo por públicos diferentes.

---

### 📓 03 · Análise univariada

Pergunta central: **como cada variável se distribui isoladamente?**

| Tipo de variável | Gráfico escolhido | Por quê |
| :--- | :--- | :--- |
| Numérica (`valor_compra`) | Histograma, histograma em **escala log** e boxplot | Mostram concentração, dispersão e outliers |
| Categórica (`fraude`, `pais_agrupado`) | Gráfico de barras | Mostra a contagem ou proporção de cada grupo |

**Destaques técnicos:**

- **Assimetria forte de `valor_compra`**: média $ 43,52, mediana $ 20,61, máximo $ 3.696,35. A distribuição tem cauda longa à direita. O histograma linear esconde a estrutura dos dados, então foi aplicada a **transformação `log10`**, que revela uma distribuição aproximadamente **log-normal**. Esse padrão é típico de valores monetários.
- **Boxplot com recorte em $ 0–200** para enxergar a caixa, já que os outliers comprimem a escala.
- **Confirmação do desbalanceamento** com `value_counts(normalize=True)`: 95% legítimas e 5% fraudes.
- **Filtros booleanos compostos** (`&`, `|`, `~`) para investigar casos específicos. Exemplo: fraudes acima de $ 500 feitas de madrugada concentram-se em **eletrônicos de alto valor e alta liquidez** (iPhone, MacBook, drones DJI, placas de vídeo RTX), produtos fáceis de revender.

---

### 📓 04 · Análise bivariada

Pergunta central: **como cada variável se relaciona com a fraude?**

| Técnica | Aplicação |
| :--- | :--- |
| `groupby().agg(['mean','median','count','min','max'])` | Perfil de valor de fraudes × legítimas |
| `groupby(['dia_semana','hora'])` e `pivot()` | Matriz de taxa de fraude de 7 dias × 24 horas |
| `sns.heatmap(cmap='Reds')` | Mapa de calor de risco temporal |
| Painel de 7 *subplots* (barras + linha + médias + pico) | Evolução da taxa por hora em cada dia da semana |
| `melt()` e `sns.barplot(hue='fraude')` | Comparação da taxa de entrega de documentos por classe |
| Matriz de correlação de Pearson e heatmap `coolwarm` | Relação linear entre os scores e o alvo |

Durante a análise também são usadas as transformações `pivot`/`stack`/`melt` entre formato **largo** e **longo**, porque cada biblioteca de visualização espera um formato diferente.

---

## 💡 Principais insights

### 1. Fraudes têm ticket maior, puxado pela cauda

| | Média | Mediana | Máximo |
| :--- | ---: | ---: | ---: |
| Legítima | $ 41,97 | $ 20,18 | $ 3.696,35 |
| **Fraude** | **$ 72,97** | **$ 25,87** | $ 3.424,81 |

A diferença entre as **médias** (+74%) é bem maior que a diferença entre as **medianas** (+28%). Isso indica que o efeito vem de **poucas fraudes de valor muito alto**, e não de um deslocamento da distribuição inteira. As fraudes são 5% das transações, mas **8,4% do valor transacionado**.

### 2. O risco cresce de forma monotônica com o valor

| Faixa de valor | Taxa de fraude | Volume |
| :--- | ---: | ---: |
| $ 0 – 10 | 4,2% | 41.116 |
| $ 10 – 50 | 4,5% | 79.677 |
| $ 50 – 100 | 5,8% | 16.492 |
| $ 100 – 500 | 8,8% | 11.679 |
| **$ 500+** | **15,0%** | 1.036 |

### 3. A madrugada é a janela de maior risco

| Período | Taxa de fraude |
| :--- | ---: |
| 06h – 23h | 4,7% |
| **00h – 05h** | **11,3%** (2,4×) |

O heatmap de dia × hora mostra células com **mais de 20% de fraude** na madrugada. A sexta-feira às 3h passa de **27%**. Isso é consistente com a hipótese de que fraudadores agem quando há menos revisão manual.

### 4. Documentos são sinais fortes de legitimidade

| Documento | Fraude, se **não** entregue | Fraude, se entregue | Risco relativo |
| :--- | ---: | ---: | ---: |
| `entrega_doc_1` | **16,1%** | 3,8% | **4,2×** |
| `entrega_doc_3` | 7,6% | 2,9% | 2,6× |
| `entrega_doc_2` | 4,7% | 6,5% | ⚠️ ver nota |

> ⚠️ **Nota sobre `entrega_doc_2`:** o resultado contraintuitivo (mais fraude quando o documento foi entregue) é **um artefato da imputação**. Na base bruta, as compras **sem registro** (`null`) de `doc_2` têm 2,1% de fraude, e as **com registro** (`Y` ou `N`) têm **12,8%**. A ausência do campo carrega informação. Ao juntar `null` com `N`, esse sinal se perde. Ver [Roadmap](#-roadmap).

### 5. Geografia

| País | Taxa de fraude | Volume |
| :--- | ---: | ---: |
| 🇧🇷 BR | **5,5%** | 111.628 |
| 🇦🇷 AR | 3,7% | 31.964 |
| 🌎 Outros | 2,5% | 6.408 |

### 6. Correlação dos scores com a fraude

Os scores anonimizados têm **correlação linear fraca** com o alvo. Os mais relevantes são `score_9` (−0,12), `score_10` (−0,09) e `score_4` (−0,08), além do próprio `score_fraude_modelo` (+0,17). Como o alvo é binário, o Pearson aqui equivale à correlação ponto-bisserial e **só captura relações lineares**. Modelos não lineares, como árvores e *gradient boosting*, tendem a extrair mais desses sinais.

---

## 🤖 Diagnóstico do modelo de fraude atual

O `score_fraude_modelo` (0–100) foi avaliado como **baseline**:

| Métrica | Valor |
| :--- | ---: |
| **AUC-ROC** | **0,726** |
| Score mediano das legítimas | 47 |
| Score mediano das fraudes | 85 |

**Trade-off por ponto de corte:**

| Corte (score ≥) | % de transações bloqueadas | Precisão | Recall |
| ---: | ---: | ---: | ---: |
| 50 | 48,5% | 7,9% | 76,4% |
| 70 | 28,5% | 12,1% | 69,1% |
| 90 | 8,5% | 22,6% | 38,5% |

**Leitura de negócio:** para pegar ~70% das fraudes, o modelo atual precisa bloquear ou revisar **quase 30% de todas as compras**, e quase 9 de cada 10 bloqueios recaem sobre clientes legítimos. Esse custo de atrito justifica construir um modelo próprio que incorpore os sinais encontrados (documentos, horário, valor e país).

---

## ⚖️ Decisões técnicas e trade-offs

| Decisão | Alternativa considerada | Por que essa escolha |
| :--- | :--- | :--- |
| Mediana na imputação dos scores | Média, constante sentinela (−999), remoção | Robusta a outliers e mantém 100% das linhas. **Trade-off:** apaga o sinal de ausência (ver Limitações) |
| `drop_duplicates(keep='first')` | Agregar as duplicatas | As 250 duplicatas são cópias **idênticas em todas as colunas**, então não há informação a agregar |
| `LEFT JOIN` com os documentos | `INNER JOIN` | Nenhuma transação pode ser perdida |
| Agrupar países em BR, AR e Outros | Top-N, *target encoding* | Simples, interpretável e estatisticamente estável para EDA |
| Escala log no histograma de valor | Remover outliers | Mostra a estrutura sem descartar dados reais, que são justamente os casos de maior risco |
| Taxa de fraude (`mean` do alvo) em vez de contagem | Contagem absoluta | Com dados desbalanceados, a contagem confunde volume com risco |
| Checkpoints em CSV entre notebooks | Pipeline em memória | Reexecução independente por etapa e rastreabilidade |

---

## 🚧 Limitações conhecidas e débito técnico

Uma análise madura deixa suas limitações explícitas. Estes são os pontos já mapeados:

**Qualidade dos dados**

- **Perda do sinal de ausência:** imputar `entrega_doc_2` e os scores apagou informação preditiva. Na base bruta, `score_2` nulo tem 6,4% de fraude contra 4,9% e `score_4` nulo tem 7,9% contra 5,0%.
- **Tipos inconsistentes nos CSVs processados:** `valor_compra`, `score_5` e `score_8` são gravados com vírgula decimal e precisam ser convertidos de novo na leitura dos notebooks 03 e 04.
- **Coluna `pais`:** na versão atual de `dados_compras.csv`, a coluna `pais` já está agrupada (BR, AR, Outros), igual a `pais_agrupado`. O detalhe por país se perdeu nessa base.
- **Imputação antes da separação treino/teste:** para a fase de modelagem, a mediana precisa ser calculada **só no treino**, para evitar *data leakage*.

**Engenharia**

- Caminhos absolutos do Windows no notebook 01 (`C:\Users\...`) impedem a execução em outras máquinas.
- Algumas células do notebook 01 fazem referência a variáveis inexistentes (`marco`, `april.ahead()`), o que quebra a execução de ponta a ponta (*Run All*).
- O arquivo `gitignore` está sem o ponto inicial (`.gitignore`), então o Git **não o reconhece**.
- A lógica vive só em notebooks. O pacote `src/capstone_fraude/` ainda é um esqueleto.

**Estatística**

- Os dados cobrem só ~6 semanas, no início da pandemia de COVID-19 (mar–abr/2020), um período atípico de comportamento de consumo. Os padrões podem não se generalizar.
- Algumas células do heatmap de dia × hora (madrugada) têm poucas observações. Taxas extremas ali devem ser lidas com intervalos de confiança.

---

## 🗺️ Roadmap

- [ ] **Qualidade de dados**
  - [ ] Criar *flags* de ausência (`score_2_nulo`, `doc_2_sem_registro`) antes de imputar
  - [ ] Gravar os processados em **Parquet**, que preserva tipos, comprime e é mais rápido de ler
  - [ ] Manter o país original junto com `pais_agrupado`
- [ ] **Engenharia de software**
  - [ ] Trocar caminhos absolutos por `pathlib` relativo à raiz do projeto
  - [ ] Levar a lógica de limpeza para `src/capstone_fraude/` como funções testáveis
  - [ ] Testes com `pytest` e validação de esquema com `pandera`
  - [ ] Renomear `gitignore` para `.gitignore`
- [ ] **Análise**
  - [ ] Testes de significância (χ², Mann-Whitney) e intervalos de confiança para as taxas
  - [ ] Análise por `categoria_produto` e NLP leve sobre `produto` (palavras-chave como "iPhone" ou "lacrado")
  - [ ] Informação mútua e correlação de Spearman para relações não lineares
- [ ] **Modelagem**
  - [ ] Separação treino/teste **temporal** (treino em março, teste em abril) para simular produção
  - [ ] Baseline com Regressão Logística, seguida de LightGBM/XGBoost
  - [ ] Tratamento do desbalanceamento (`class_weight`, *threshold tuning*)
  - [ ] Métricas adequadas: **PR-AUC**, Recall@k e curva de custo financeiro
  - [ ] Interpretabilidade com **SHAP**
  - [ ] Comparação direta com o `score_fraude_modelo` (AUC 0,726)

---

## ▶️ Como reproduzir

### Pré-requisitos

- [uv](https://docs.astral.sh/uv/) instalado
- Python 3.15 (o `uv` instala automaticamente, se necessário)

### Passo a passo

```bash
# 1. Clonar o repositório
git clone <url-do-repositorio>
cd capstone-fraude

# 2. Criar o ambiente e instalar as dependências travadas no uv.lock
uv sync

# 3. Abrir o Jupyter
uv run jupyter notebook
```

### Ordem de execução

Os notebooks precisam rodar **em sequência**, porque cada um consome o artefato do anterior:

```text
1-carregamento-dados.ipynb  →  dados_marco_abril.csv
2-limpeza-dados.ipynb       →  dados_compras.csv + fraudes_scores.csv
3-analise-univariada.ipynb  →  (análises)
4-analise_bivariada.ipynb   →  (análises)
```

> 💡 Os dados brutos devem estar em `1.data/1.raw/`. Se não estiverem versionados, peça os arquivos ao responsável pelo projeto.

---

## 👤 Autor

**Jardel Santos**
Projeto Capstone em Ciência de Dados

<!-- Adicione aqui seus links: -->
<!-- [LinkedIn](https://www.linkedin.com/in/jardel-santos-570bb222a/) · [GitHub](https://github.com/jardelmsantos) -->

---

<div align="center">
<sub>Feito com 🐍 Python, ☕ café e muita curiosidade sobre dados.</sub>
</div>
