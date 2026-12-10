# Cenário Histórico Completo do INPE (`2003–2026`) e Destaque para os Recordes de `2024`

Este documento consolida a ampliação do projeto para **toda a série histórica oficial armazenada no servidor de dados abertos do INPE (`2003–2026`, 24 anos completos)**, combinando rigor científico contra viés de sensor com a análise detalhada em alta resolução de `2021–2026`.

---

## 1. Arquitetura de Duas Lentes (Por que isso eleva a Ciência de Dados)

Ao analisar mais de duas décadas de dados do INPE, existe uma armadilha metodológica clássica: a constelação `todos_satelites` recebeu novos sensores ao longo do tempo (`NPP-375`, `GOES-16`, `NOAA-20`, `NOAA-21`, `GOES-19`), impedindo comparações diretas entre 2004 e 2024 usando todos os sensores.

Para resolver isso com rigor científico, o projeto adota **duas lentes complementares**:

1. **Lente Histórica de 24 Anos (`2003–2026`, Satélite de Referência `AQUA_M-T`):**
   - Fonte: `dataserver-coids.inpe.br/.../anual/Brasil_sat_ref/` (`2003–2025`) + filtro `AQUA_M-T` em `2026`.
   - Garante comparabilidade justa entre décadas, permitindo calcular **média histórica de 24 anos**, **Z-Score**, **desvio `%`** e **ranking real de 2024** no Pará, no Brasil e nos Biomas.
2. **Lente de Alta Resolução Recente (`2021–2026`, Todos os Satélites):**
   - `5.770.869` focos tratados no Pará e `28.928.816` no Brasil (`27 UFs`).
   - Permite detalhamento fino por município, ciclo horário local (`GMT-3`), condições climáticas extremas (`diasemchuva > 30` e `riscofogo > 0.8`) e potência radiativa (`FRP`).

---

## 2. O Papel Histórico de `2024` — Os Recordes Reais Comprovados

### 2.1. Recorde dos Últimos 14 Anos (`2011–2026`) — #1 Absoluto
- **No Pará (`AQUA_M-T`):** `2024` registrou **`56.070` focos**, sendo o **maior volume dos últimos 14 anos (desde `2010`)** e ficando **`+30,96%` acima da média histórica de 24 anos** (`42.813` focos; `Z-score = +0,84`).
- **No Pará (`Todos os Satélites`, `2021–2026`):** `2024` atingiu **`1.824.365` focos**, disparado em **1º lugar** no sexênio — quase o dobro de `2022` (`941.882`) e `5,5×` mais que `2025` (`331.990`), com o pico mensal extremo em **setembro/2024 (`633.060` focos)**.
- **No Brasil (`AQUA_M-T`):** `2024` somou **`278.299` focos** (`8.144.823` em todos os satélites), também o **maior registro desde `2010`**, com o **Pará respondendo por `20,15%` de todo o país** no satélite de referência.

### 2.2. Posição de `2024` em Toda a Série de 24 Anos (`2003–2026`, `AQUA_M-T`)

| Posição (Pará) | Ano | Focos Pará (`AQUA_M-T`) | % do Brasil | Desvio vs. Média (24 anos) | Z-Score Histórico |
| :---: | :---: | ---: | ---: | ---: | ---: |
| **1º** | `2004` | `74.214` | `19,51%` | `+73,34%` | `+2,00` |
| **2º** | `2005` | `71.477` | `19,71%` | `+66,95%` | `+1,82` |
| **3º** | `2007` | `68.491` | `17,39%` | `+59,98%` | `+1,63` |
| **4º** | `2010` | `57.196` | `17,91%` | `+33,59%` | `+0,91` |
| **5º** | **`2024`** | **`56.070`** | **`20,15%`** | **`+30,96%`** | **`+0,84`** |

> **Insight Científico de Destaque:** `2024` rompeu um ciclo de 13 anos abaixo da marca de 50 mil focos (`AQUA_M-T`) no Pará (`2011–2023`), voltando aos patamares críticos da década de 2000 — e superou o **percentil 90 histórico (`P90`)** em setembro (`08_anomalia_mensal_2024_vs_media_historica.png`), impulsionado pela estiagem severa associada ao El Niño.

---

## 3. Epicentro Municipal de `2024` no Pará (`AQUA_M-T`)

Os 10 municípios paraenses que lideraram o ano recorde de `2024` no satélite de referência:

| Ranking | Município | Focos em `2024` (`AQUA_M-T`) |
| :---: | --- | ---: |
| **1º** | **São Félix do Xingu** | `7.356` |
| **2º** | **Altamira** | `5.996` |
| **3º** | **Novo Progresso** | `4.787` |
| **4º** | **Itaituba** | `3.333` |
| **5º** | **Portel** | `1.925` |
| **6º** | **Jacareacanga** | `1.701` |
| **7º** | **Ourilândia do Norte** | `1.625` |
| **8º** | **Cumaru do Norte** | `1.347` |
| **9º** | **Santana do Araguaia** | `1.222` |
| **10º** | **Moju** | `1.133` |

---

## 4. Artefatos Gerados para Este Cenário

### Tabelas (`outputs/tables/`)
- `historico_2003_2026_para_e_brasil_ref.csv` — Série anual + mensal (`2003–2026`, `AQUA_M-T`) do Pará e Brasil com desvio `%`, Z-Score e rankings históricos.
- `historico_2003_2026_biomas_ref.csv` — Série histórica de 24 anos por bioma brasileiro (`AQUA_M-T`).
- `destaque_2024_top15_municipios_para_ref.csv` — Top 15 municípios do Pará no ano recorde de `2024` (`AQUA_M-T`).

### Figuras em `300 dpi` (`outputs/figures/`)
- `07_historico_2003_2026_para_destaque_2024.png` — Gráfico de barras dos 24 anos do Pará (`AQUA_M-T`) com média histórica, banda de `±1σ` e destaque em vermelho para `2024`.
- `08_anomalia_mensal_2024_vs_media_historica.png` — Curva mensal de `2024` vs. média histórica (`2003–2023`), banda `P90` e comparação com `2026` (mostrando o deslocamento do pico de setembro em `2024` para outubro/novembro em `2026`!).
- `09_historico_2003_2026_biomas_brasil_destaque_2024.png` — Evolução de 24 anos dos biomas brasileiros com linha vertical destacando o pico sincronizado de `2024` na Amazônia, Cerrado e Pantanal.

### Notebook Dedicado
- `notebooks/05_serie_historica_2003_2026_e_recordes_2024.ipynb` — Notebook reproduzível que lê as tabelas históricas geradas, calcula os indicadores de anomalia de `2024` e renderiza os 3 gráficos acima.
