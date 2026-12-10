# Ciência de Dados na Prática — Diagnóstico Real e Fundamentos no Caso BDQueimadas (Pará, 2021–2026)

Este documento explica **por que apenas 2026 apareceu nos gráficos** (um caso real e clássico de *perda silenciosa de dados* em Ciência de Dados) e detalha **o que é Ciência de Dados de fato** aplicada ao projeto de Queimadas no Pará.

---

## 1. Por que apenas 2026 apareceu nos gráficos? (Diagnóstico Real)

Ao inspecionar `data/raw/Focos_Pará/` e `data/processed/bdqueimadas_para_tratado.csv`, encontramos **exatamente** o que causou o problema:

1. **Dois formatos de data diferentes vindos do próprio INPE:**
   - O arquivo exportado do portal TerraBrasilis (`focos_AmericaDoSul_Brasil_Para_2025-12-09_2026-12-09.csv`) grava datas com **barras (`/`)**:
     `2025/12/09 00:00:00`
   - Os arquivos anuais do Dataserver INPE (`focos_para_todos_sats_2021.csv` até `2025.csv`) gravam datas no padrão ISO com **hífens (`-`)**:
     `2021-12-01 16:32:00`
2. **Ordem alfabética + comportamento do Pandas 3.0:**
   - Ao listar os arquivos ordenados alfabeticamente, `focos_AmericaDoSul_...` (`A`) veio **antes** de `focos_para_todos_sats_2021.csv` (`p`).
   - No **Pandas 3.0**, `pd.to_datetime(df["datahora"], errors="coerce")` (sem `format="mixed"`) infere um único formato a partir da primeira linha (`%Y/%m/%d %H:%M:%S`).
   - Consequência: **todas as ~4,66 milhões de linhas de `2021–2025` (com hífen `-`) falharam no formato inferido, viraram `NaT` (nulo) e foram silenciosamente descartadas em `dropna(subset=["datahora"])`**!
   - Por isso sobraram apenas `1.131.798` registros (`21.140` de dez/2025 e `1.110.658` de 2026).

### Como foi corrigido nos notebooks
Em todos os notebooks (`00`, `01`, `02`, `03`, `04` e unificado), o parsing foi atualizado para:

```python
df["datahora"] = pd.to_datetime(
    df["datahora"].astype(str).str.replace("/", "-", regex=False),
    format="mixed",
    errors="coerce",
)
```

> **Ação necessária para atualizar os gráficos:** basta reexecutar **`01_preprocessamento_e_limpeza.ipynb`** (para regenerar `data/processed/bdqueimadas_para_tratado.csv` com todos os anos `2021–2026`) e depois rodar novamente `02`, `03` e `04`.

---

## 2. O que é Ciência de Dados *de fato* neste projeto?

Muita gente confunde Ciência de Dados com "abrir um CSV e plotar gráficos bonitos". Na prática profissional e acadêmica, **Ciência de Dados é o processo científico e sistemático de transformar dados brutos, ruidosos e heterogêneos em conhecimento confiável e acionável**.

Veja como cada pilar real da Ciência de Dados aparece concretamente neste trabalho:

### Pilar 1 — Perguntas e Hipóteses Guiadas pelo Domínio
Antes do código, define-se **o que queremos descobrir** sobre a realidade do Pará:
- **Temporal (`P1`):** O fogo é aleatório ou segue uma janela sazonal rígida? Houve anos anômalos (ex.: El Niño em `2024`)?
- **Espacial (`P2`):** O problema é uniforme nos 144 municípios ou hiperconcentrado em poucos polos (efeito Pareto)?
- **Físico-Climático (`P3`):** Mais dias sem chuva realmente geram incêndios mais intensos (`FRP`), ou apenas aumentam a probabilidade (`riscofogo`)?
- **Escala e Biomas (`P4`):** Qual o peso do Pará dentro da Amazônia Legal e do Brasil?

### Pilar 2 — Engenharia e Qualidade de Dados (*Data Wrangling*)
Na vida real, **60% a 80% do trabalho** está aqui — e o bug das datas que acabamos de resolver é a prova viva disso:
- **Harmonização de schemas heterogêneos:** integrar colunas com nomes diferentes para o mesmo conceito (`DataHora` vs `data_pas`, `DiaSemChuva` vs `numero_dias_sem_chuva`, `RiscoFogo` vs `risco_fogo`) e formatos de data distintos (`/` vs `-`).
- **Detecção de valores sentinela (`-999`):** o INPE usa `-999` para indicar "sem medição". Se um analista esquecer de converter `-999` em `NaN`, a média de `diasemchuva` e `riscofogo` fica matematicamente corrompida (negativa!).
- **Validação de domínio físico e geográfico:** garantir que `riscofogo ∈ [0, 1]`, `frp ≥ 0` e que `latitude`/`longitude` estejam dentro dos limites reais do Pará.
- **Deduplicação e sobreposição temporal:** ao juntar a série anual `2021–2025` com o recorte `2025-12-09`–`2026-12-09`, há 23 dias sobrepostos em dez/2025. A deduplicação por `(datahora, latitude, longitude, satelite)` impede contagem dupla.
- **Auditoria de perda silenciosa:** sempre conferir `contagem antes × depois` (`resumo_limpeza.csv`) e distribuição por ano logo após a limpeza!

### Pilar 3 — Engenharia de Variáveis (*Feature Engineering*)
Dados brutos raramente respondem perguntas sozinhos. Criamos variáveis que traduzem o fenômeno físico para análise:
- `periodo_climatico` (`Seco`: Jun–Nov vs. `Chuvoso`: Dez–Mai) — captura o regime amazônico.
- `hora_local` (`UTC - 3h`) — permite interpretar o comportamento humano/climático no horário real do Pará.
- `faixa_seca` (`0–5`, `6–15`, `16–30`, `31–60`, `>60` dias) e `nivel_risco` — transformam variáveis contínuas em faixas interpretáveis para tomada de decisão.

### Pilar 4 — Estatística Robusta (Não cair na armadilha da Média)
Um erro clássico em projetos iniciantes é resumir tudo pela **média aritmética**:
- No BDQueimadas, o **`FRP` (Potência Radiativa do Fogo)** tem distribuição **fortemente assimétrica à direita**: a grande maioria dos focos tem intensidade baixa/moderada (mediana ~`9 MW`), mas poucos incêndios extremos ultrapassam `3.000 MW`, puxando a média para ~`36 MW` (4× maior que a mediana!).
- **Ciência de Dados de verdade** usa **Mediana**, **Quartis (Boxplot)** e **Percentis extremos (`P90`, `P95`)** para descrever fenômenos assimétricos.
- Da mesma forma, usa **Correlação de Spearman** (baseada em postos/ordem, robusta a outliers e relações não lineares) junto com **Pearson** (estritamente linear).

### Pilar 5 — Pensamento Crítico sobre Viés de Medição (*Sensor Bias*)
Este é um dos pontos que mais diferenciam uma análise madura em banca:
- **Todos os satélites vs. Satélite de Referência (`AQUA_M-T`):**
  - Ao somar **todos os satélites** (`GOES-19`, `NOAA-20`, `NOAA-21`, `NPP-375`, `AQUA_M-T`, etc.), um mesmo incêndio ativo pode ser detectado dezenas de vezes no mesmo dia (especialmente por satélites geoestacionários como o `GOES-19`, que varrem a cada 10 minutos). Além disso, sensores novos entraram em operação ao longo de `2021–2026` (ex.: `NOAA-21`, `GOES-19`), o que pode inflar artificialmente os números absolutos nos anos mais recentes!
  - Já o **Satélite de Referência (`AQUA_M-T`)** tem passagem orbital consistente ao longo dos anos, sendo o padrão científico do INPE para comparar tendências interanuais sem viés de novos sensores.
  - **Boa prática:** documentar essa diferença na apresentação e, se possível, comparar a curva de `Todos os Satélites` com a curva do `AQUA_M-T`.

### Pilar 6 — Descoberta de Conhecimento e *Storytelling*
Na etapa final, a Ciência de Dados responde **"e daí?"**:
- **Correlação não é causalidade simples:** nos dados reais do Pará, `diasemchuva` tem forte relação com `riscofogo` (Spearman `0,55`), mas relação quase nula com `frp` (`-0,01`). A conclusão científica é rica: *a estiagem aumenta drasticamente a susceptibilidade à ignição, mas a energia liberada pelo fogo (`FRP`) depende da carga de biomassa/combustível local e do sensor que observou o foco*.
- **Concentração espacial (Pareto):** mostrar que poucos municípios (ex.: ~11 de 144) concentram metade dos focos permite direcionar fiscalização e combate de forma orientada a dados (*data-driven*), em vez de dispersar recursos igualmente pelo estado inteiro.

---

## 3. Resumo para Usar na Apresentação (Fala de Alto Impacto)

> *"Na prática, Ciência de Dados não é apenas gerar gráficos: durante a integração das séries 2021–2026 do INPE, identificamos divergências de schema, valores sentinela (`-999`), sobreposição de datas, formatos incompatíveis de timestamp e viés de sensores orbitais. Somente após auditar, limpar e escolher métricas estatísticas adequadas (como mediana, P90 e Spearman) conseguimos extrair conclusões confiáveis sobre a sazonalidade, concentração municipal e intensidade das queimadas no Pará."*
