# Técnicas, Métodos Estatísticos e Algoritmos de Ciência de Dados Aplicados

Documento técnico de comprovação metodológica da trilha de **Ciência de Dados (Data Science)** para o Trabalho Final da disciplina de Inteligência Artificial (UNIFESSPA — SI-2024), detalhando **cada técnica, método estatístico e algoritmo computacional** efetivamente implementado nos notebooks e scripts do projeto **BDQueimadas / Pará (`2021–2026`)**.

---

## 1. Enquadramento Metodológico: Pipeline KDD (*Knowledge Discovery in Databases*)

O projeto segue rigorosamente o ciclo completo de **Descoberta de Conhecimento em Bases de Dados (KDD)** sobre uma base massiva real (~**5,77 milhões** de registros tratados no Pará e **28,9 milhões** no recorte nacional `2021–2026`):

1. **Seleção e Integração de Dados:** consolidação multi-anual (`2021–2026`) e multi-escala (`Pará`, `Amazônia Legal`, `Brasil` e `Amazônia Internacional`).
2. **Pré-processamento e Limpeza:** harmonização de schemas, tratamento de sentinelas (`-999`), validação de domínio físico/geográfico e deduplicação.
3. **Transformação (*Feature Engineering*):** derivação temporal (`GMT-3`), variáveis climáticas e discretização em faixas.
4. **Análise Exploratória e Estatística:** consultas booleanas compostas, *Split-Apply-Combine*, análise de concentração (Pareto), estatística robusta (mediana/quantis) e correlação paramétrica/não-paramétrica.
5. **Controle de Viés e Validação:** análise de sensibilidade por sensor (`Todos os Satélites` vs. `AQUA_M-T`) e reconciliação entre bases.
6. **Visualização Científica e Geoespacial:** *resampling* temporal, transformação logarítmica, *hexagonal binning*, *HeatMap* e *MarkerCluster*.

---

## 2. Engenharia e Limpeza de Dados (`00` e `01`)

### 2.1. Harmonização de Schemas e Normalização Unicode (`NFKD`)
- **Problema real:** arquivos exportados do portal TerraBrasilis e do Dataserver COIDS do INPE utilizam nomes de colunas diferentes (`DataHora` vs. `data_pas`; `DiaSemChuva` vs. `numero_dias_sem_chuva`; `RiscoFogo` vs. `risco_fogo`) e variações de acentuação/caixa em municípios e biomas (`PARÁ`/`Pará`, `São Félix do Xingu`/`SAO FELIX DO XINGU`).
- **Técnica aplicada:**
  - Mapeamento determinístico de aliases (`COLUMN_ALIASES`) e remoção de colunas duplicadas.
  - Decomposição canônica Unicode **`NFKD`** (`unicodedata.normalize`) com remoção de marcas diacríticas (`unicodedata.combining`) para matching exato sem falsos negativos.
  - Fallback automático de codificação (`utf-8-sig` → `utf-8` → `latin-1`) e delimitador (`,` / `;`).

### 2.2. Parsing Heterogêneo de Timestamps (`format="mixed"`)
- **Problema real:** coexistência de datas com barras (`2025/12/09 00:00:00`) e formato ISO com hífens (`2021-12-01 16:32:00`), que causava perda silenciosa de `4,66 milhões` de linhas (`2021–2025`) sob inferência rígida no Pandas 3.0.
- **Técnica aplicada:** padronização vetorizada `/` → `-` combinada com `pd.to_datetime(..., format="mixed", errors="coerce")`, reduzindo datas inválidas (`NaT`) para **zero** em todos os `5.793.011` registros brutos.

### 2.3. Tratamento de Valores Sentinela e Regras de Sanidade Física/Geográfica
- **Detecção de Sentinelas:** conversão explícita do código de erro do INPE (`-999` → `NaN`), corrigindo **`55.477`** registros em `diasemchuva` e **`33.407`** em `riscofogo` (evitando distorção severa de médias e correlações).
- **Restrições de Domínio Físico:** validação de `riscofogo` no intervalo `[0, 1]`, `diasemchuva ≥ 0`, `precipitacao ≥ 0` e `frp ≥ 0`.
- **Filtro Espacial (*Bounding Box*):** validação de coordenadas geográficas dentro da envoltória do estado do Pará (`latitude ∈ [-10.5, 3.0]` e `longitude ∈ [-59.5, -45.5]`).

### 2.4. Deduplicação *Hash-Based* em Dois Níveis
- **Nível 1 (Duplicatas Exatas):** remoção de `290` linhas 100% idênticas via tabela hash (`drop_duplicates()`).
- **Nível 2 (Deduplicação Espaço-Temporal):** aplicada **após** a padronização de `datahora`, usando a chave composta `(datahora, latitude, longitude, satelite)`, eliminando **`21.852`** registros duplicados (incluindo a janela sobreposta entre `2025-12-09` e `2025-12-31`), consolidando a base em **`5.770.869`** registros únicos.

### 2.5. Processamento *Out-of-Core* por *Chunking* (Streaming)
- Para auditar os **`28.928.816`** registros da série nacional (`2021–2026`, 27 UFs) sem estourar a memória RAM, utilizou-se leitura em blocos (*chunked streaming* com `chunksize = 300.000`–`400.000`) e agregação incremental em dicionários de contagem, mantendo complexidade espacial constante em relação ao tamanho total dos arquivos ($O(\text{chunk})$).

---

## 3. Engenharia de Variáveis (*Feature Engineering*) e Discretização (`01`)

| Variável Criada | Técnica / Regra | Objetivo Analítico |
| --- | --- | --- |
| `ano`, `mes`, `nome_mes`, `dia`, `trimestre`, `ano_mes` | Decomposição temporal de `datetime64[ns]` | Permitir agregações anuais, mensais e tabelas dinâmicas `ano × mes`. |
| `hora` e `hora_local` | Deslocamento de fuso (`UTC - 3h`, horário do Pará) | Identificar picos diários reais de detecção e viés orbital dos sensores. |
| `periodo_climatico` | Binarização orientada pelo domínio (`Jun–Nov` = `Seco`; `Dez–Mai` = `Chuvoso`) | Contrastar a sazonalidade amazônica (`94,85%` dos focos no período seco). |
| `faixa_seca` | **Discretização por faixas (*Binning*)** via `pd.cut`: `0–5`, `6–15`, `16–30`, `31–60`, `>60` dias | Avaliar a resposta não-linear de `riscofogo` e `frp` à progressão da estiagem. |
| `nivel_risco` | **Discretização semântica** via `pd.cut`: `Baixo` (`≤0.3`), `Médio` (`≤0.6`), `Alto` (`≤0.8`), `Crítico` (`>0.8`) | Segmentar eventos críticos para suporte à decisão. |

---

## 4. Consultas, Agregações e Estatística Analítica (`02` e `03`)

### 4.1. Filtragem Booleana Composta e Detecção de Extremos por Quantil
- **Foco Local (5 municípios-chave):** seleção vetorial insensível a acentos (`Altamira`, `São Félix do Xingu`, `Novo Progresso`, `Marabá` e `Parauapebas`), somando `1.648.981` focos (`28,57%` do estado).
- **Condições Climáticas Críticas:** interseção lógica `(diasemchuva > 30) & (riscofogo > 0.8)`, isolando `592.903` eventos extremos (`10,27%` da base).
- **Detecção Não-Paramétrica de Extremos de Intensidade:** uso do **Percentil 95 (`P95 = 124,60 MW`)** para identificar os `262.691` focos de maior potência radiativa (`FRP` máximo observado: `4.755,8 MW`).

### 4.2. Paradigma *Split-Apply-Combine* (`groupby` e `pivot_table`)
- Agregações multi-métrica simultâneas (`count`, `mean`, `median`, `quantile(0.90)`) por município, mês, período climático, bioma, faixa de seca, satélite e hora local.
- Construção da **tabela dinâmica (`pivot_table`) `ano × mes`** com totais marginais e taxa de variação percentual interanual (`pct_change`).

### 4.3. Análise de Concentração Espacial (Princípio de Pareto)
- Ordenação decrescente de frequências por município seguida de soma acumulada percentual (`cumsum() / total * 100`), demonstrando alta concentração espacial: apenas **11 municípios** (de 144) concentram **~50%** dos focos e **32 municípios** concentram **~80%** em `2021–2026`.

### 4.4. Estatística Robusta a Assimetria e Correlação (Pearson vs. Spearman)
- **Justificativa estatística:** variáveis físicas como `FRP` possuem forte assimetria positiva (*heavy-tailed distribution*), onde outliers extremos elevam artificialmente a média. Por isso, o projeto adota **Mediana (`P50`)**, **Quartis (`IQR`)**, **P90/P95** e **Coeficiente de Assimetria (*Skewness*)** em conjunto com a média.
- **Comparação de Correlações:**
  - **Correlação de Pearson ($r$):** mede dependência estritamente linear:
    $$r = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum (x_i - \bar{x})^2 \sum (y_i - \bar{y})^2}}$$
    Resultado (`2021–2026`): `diasemchuva × riscofogo = 0,367` | `diasemchuva × frp = 0,004`.
  - **Correlação de Postos de Spearman ($\rho$):** mede relação monotônica sobre os *ranks* (robusta a outliers e não-linearidade):
    $$\rho = 1 - \frac{6 \sum d_i^2}{n(n^2 - 1)}$$
    Resultado (`2021–2026`): `diasemchuva × riscofogo = 0,608` | `diasemchuva × frp = -0,010`.
  - **Descoberta científica comprovada:** o salto de `0,367` (Pearson) para `0,608` (Spearman) prova que a relação entre estiagem e risco de fogo é **monotônica crescente, porém não-linear** (satura perto de `1,0` após 15–30 dias sem chuva). Já a correlação praticamente nula com `FRP` (`-0,010`) comprova que a energia liberada pelo foco depende mais da carga de biomassa/combustível e do sensor do que apenas dos dias sem chuva.

---

## 5. Rigor Metodológico: Controle de Viés de Sensor e Reconciliação

### 5.1. Análise de Sensibilidade contra *Sensor Bias* (`Todos os Satélites` vs. `AQUA_M-T`)
- Como a constelação do INPE incorporou novos satélites ao longo de `2021–2026` (ex.: `NOAA-21`, `GOES-19`), somar todos os sensores pode introduzir viés temporal e espacial.
- Para validar a robustez das conclusões nacionais, todos os rankings foram executados em **dupla checagem** (`Todos os Satélites` = `28.928.816` focos vs. satélite de referência `AQUA_M-T` = `1.130.856` focos):
  - **Bioma Amazônia:** `49,06%` (todos) vs. `48,17%` (`AQUA_M-T`) — liderança estável.
  - **Região Norte (IBGE):** `44,52%` (todos) vs. `43,87%` (`AQUA_M-T`) — liderança estável.
  - **Amazônia Legal (9 UFs):** `71,03%` (todos) vs. `67,79%` (`AQUA_M-T`) — liderança estável.

### 5.2. Validação Cruzada de Integridade (*Cross-Check*)
- O total anual do Pará filtrado a partir da série nacional (`27 UFs`) foi confrontado com a base dedicada `Focos_Pará/`, apresentando **diferença igual a zero** nos 6 anos (`2021–2026`), além de `0` estados não mapeados no agrupamento oficial das 5 regiões do IBGE.

---

## 6. Algoritmos de Visualização Científica e Geoespacial (`04`)

| Visualização Gerada | Algoritmo / Técnica Gráfica | Problema que Resolve |
| --- | --- | --- |
| `01_serie_temporal_mensal.png` | **Reamostragem temporal (`resample("MS")`)** + anotação de extremo global (`idxmax`) | Revela tendência interanual, ciclos sazonais e o pico histórico de `09/2024` (`633.060` focos). |
| `02_top10_municipios.png` | Ranking horizontal ordenado com rótulos absolutos e relativos (`%`) | Evidencia a concentração nos municípios líderes (`Altamira`, `São Félix do Xingu`, `Novo Progresso`). |
| `03_heatmap_ano_mes.png` | **Matriz de calor bidimensional (`Seaborn Heatmap`)** sobre `pivot_table` | Compara simultaneamente 72 meses (`6 anos × 12 meses`) em uma única grade visual. |
| `04_dispersao_seca_risco_frp.png` | **Amostragem aleatória estratificada/fixa (`random_state=42`, $n=15.000$)** + **transformação $\log(1 + \text{FRP})$** + limiares de corte (`30` e `0.8`) | Evita *overplotting* em 5,77M de pontos e torna visível a variação de `FRP` em escala de cor. |
| `05_boxplot_frp_top5.png` | **Boxplot em escala logarítmica (`yscale="log"`)** sem outliers extremos | Compara medianas e dispersão interquartil (`IQR`) de `FRP` entre os Top 5 municípios sem esmagamento visual. |
| `06_mapa_estatico_para.png` | ***Hexagonal Binning* 2D (`hexbin`) com contagem em escala $\log_{10}$** | Representa densidade espacial de milhões de coordenadas geográficas com alta fidelidade. |
| `06_mapa_interativo_para.html` | **Mapa de Calor por Kernel (`Folium HeatMap`)** + **Clusterização Espacial Dinâmica (`MarkerCluster`)** sobre `OpenStreetMap` | Permite exploração interativa das manchas de calor e inspeção individual dos Top 200 focos por `FRP`. |

---

## 7. Resumo Pronto para Slide ("Técnicas e Algoritmos Utilizados")

> - **Engenharia de Dados:** harmonização multi-schema, normalização Unicode `NFKD`, parsing temporal `format="mixed"`, remoção de sentinelas (`-999`), deduplicação *hash-based* espaço-temporal e processamento *streaming* (*chunking*) em `28,9M` de registros.
> - **Feature Engineering:** conversão `UTC → GMT-3`, classificação sazonal (`Seco`/`Chuvoso`) e discretização (*binning*) de estiagem e risco.
> - **Estatística e Mineração Exploratória:** *Split-Apply-Combine* (`groupby`/`pivot_table`), curva de Pareto (`50%`/`80%`), estatística robusta (`Mediana`, `IQR`, `P90`, `P95`), correlação **Pearson vs. Spearman** e controle de **viés de sensor (`Todos` vs. `AQUA_M-T`)**.
> - **Visualização Geoespacial:** *resampling* mensal, *heatmap* `Ano × Mês`, escala logarítmica, *hexagonal binning* 2D, *Kernel HeatMap* e *MarkerCluster* (`Folium` / `OpenStreetMap`).
