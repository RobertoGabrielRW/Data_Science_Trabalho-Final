# Documentação Consolidada do Projeto — Trabalho Final (Ciência de Dados)

Documento de alinhamento entre as exigências oficiais do **Trabalho Final** e tudo o que já foi estruturado, extraído e implementado no repositório.

---

## 1. Identificação Oficial (Conforme Documento Base)

- **Instituição:** Universidade Federal do Sul e Sudeste do Pará (UNIFESSPA)
- **Unidade:** Instituto de Geociências e Engenharias (IGE) — Faculdade de Sistemas de Informação (FSI)
- **Disciplina:** Inteligência Artificial — **Turma:** SI-2024
- **Professor:** Adam D. F. dos Santos
- **Avaliação:** Trabalho Final (**10 pontos**)
- **Cronograma Oficial:**
  - **Abertura:** `10/11/2026`
  - **Entrega via SIGAA (`.zip`):** `12/12/2026`
  - **Apresentação presencial:** `15/12/2026`

---

## 2. Enquadramento da Trilha e da Base Escolhida

O documento base define duas trilhas possíveis (*Machine Learning* ou *Data Science*). Este projeto segue a trilha de **Ciência de Dados (Data Science)**, utilizando uma das bases oficiais sugeridas na página 5 do edital:

- **Base escolhida:** **BDQueimadas (INPE / TerraBrasilis)** — classificada no edital como de **complexidade média–alta**.
- **Objetivo descrito no edital:** *"analisar a evolução espacial e temporal dos focos de queimadas, com ênfase no Pará, podendo cruzar os dados com informações climáticas ou de desmatamento"*.
- **Fontes oficiais utilizadas:**
  - Portal BDQueimadas / TerraBrasilis: `https://terrabrasilis.dpi.inpe.br/queimadas/bdqueimadas/`
  - Servidor de Dados Abertos do INPE (COIDS): `https://dataserver-coids.inpe.br/queimadas/queimadas/focos/csv/`

---

## 3. Matriz de Conformidade: Exigências do Edital × O que Já Foi Feito

| Requisito do Documento Base | Como Está Atendido no Projeto | Status |
| --- | --- | --- |
| **Base com complexidade média–alta** | Série histórica completa **2021–2026** do BDQueimadas (INPE), com ~**5,77 milhões** de registros só no Pará, além das séries da Amazônia Legal e Amazônia Internacional. | Concluído |
| **Pré-processamento (transformação, criação/exclusão de variáveis)** | Notebook `01_preprocessamento_e_limpeza.ipynb`: conversão de sentinelas `-999` para `NaN`, validação de coordenadas do Pará, remoção de duplicatas exatas e espaço-temporais, conversão de `datahora` para `datetime` e engenharia de `ano`, `mes`, `nome_mes`, `dia`, `hora`, `hora_local` (GMT-3), `trimestre`, `ano_mes`, `periodo_climatico` (`Seco` vs. `Chuvoso`), `faixa_seca` e `nivel_risco`. | Código pronto (próximo passo: rodar em 2021–2026) |
| **Consultas / seleções** | Notebook `02_consultas_e_filtros.ipynb`: foco regional/local (**Marabá** — sede da UNIFESSPA —, São Félix do Xingu, Altamira, Novo Progresso e Parauapebas), condições climáticas críticas (`diasemchuva > 30` e `riscofogo > 0.8`), comparação de biomas/contexto nacional e eventos extremos de `FRP` (`>= P95`). | Código pronto |
| **Agrupamentos** | Notebook `03_agrupamentos_e_estatisticas.ipynb`: `groupby` Top 10 municípios + curva de concentração (Pareto 50%/80%), tabela dinâmica (`pivot_table`) `ano × mes`, sazonalidade mensal/climática, faixas de estiagem cruzadas com `riscofogo` e `frp`, correlações (Pearson e Spearman) e ciclo horário `GMT-3`. | Código pronto |
| **Visualização gráfica** | Notebook `04_visualizacoes_e_mapa.ipynb`: 6 gráficos em `300 dpi` (série temporal mensal, barras Top 10, heatmap `Ano × Mês`, dispersão estiagem × risco × FRP, boxplot de `FRP` nos Top 5 e mapa estático de densidade) + mapa geoespacial interativo em HTML (`Folium`). | Código pronto |
| **Códigos reproduzíveis** | 7 notebooks validados (`nbformat 4` + sintaxe Python `AST` + smoke test), divididos em formato modular (`00` a `04`) e versão unificada (`BDQueimadas_Para_Projeto_Completo.ipynb`), além de `requirements.txt` e `README.md`. | Concluído |
| **Apresentação (PDF ou PPTX)** | Deve sintetizar: domínio escolhido, base de dados, técnicas/algoritmos exploratórios utilizados, resultados obtidos, conclusões derivadas e referências. | Pendente (após gerar gráficos/tabelas reais) |
| **Entrega no SIGAA (`.zip` único)** | 1 integrante envia o `.zip` contendo slides, códigos e base (ou **link oficial** caso exceda o limite do SIGAA, como previsto na página 1 do edital), com o nome de todos os integrantes (máx. 4). | Pendente (`12/12/2026`) |
| **Apresentação presencial obrigatória** | Todos os integrantes do grupo apresentam presencialmente na data oficial. | Pendente (`15/12/2026`) |

---

## 4. Detalhamento de Tudo o que Já Foi Feito no Repositório

### 4.1. Estrutura do Repositório e Controle de Versão (Git)
- Criada toda a arquitetura padrão de ciência de dados (`data/raw`, `data/processed`, `notebooks`, `outputs/figures`, `outputs/tables`, `slides`).
- Configurado o `.gitignore` incluindo `data/raw/**/*.csv`, `data/raw/**/*.zip`, `data/processed/*.csv` e saídas geradas em `outputs/`, impedindo o versionamento acidental de arquivos de centenas de megabytes.
- Realizados os commits iniciais da estrutura e da adaptação dos notebooks no branch `main`.

### 4.2. Coleta e Organização dos Dados Reais (`2021–2026`)
Os dados oficiais do INPE foram extraídos e distribuídos em **3 recortes espaciais** dentro de `data/raw/`, permitindo analisar o Pará em profundidade e contextualizá-lo na Amazônia Legal e na Amazônia Internacional:

#### A. `data/raw/Focos_Pará/` (Recorte principal — Todos os satélites)
| Ano | Arquivo | Registros | Tamanho |
| --- | --- | ---: | ---: |
| `2021` | `focos_para_todos_sats_2021.csv` | `552.436` | `51,21 MB` |
| `2022` | `focos_para_todos_sats_2022.csv` | `941.883` | `90,10 MB` |
| `2023` | `focos_para_todos_sats_2023.csv` | `1.009.590` | `98,11 MB` |
| `2024` | `focos_para_todos_sats_2024.csv` | `1.824.366` | `180,39 MB` |
| `2025` | `focos_para_todos_sats_2025.csv` | `332.780` | `32,53 MB` |
| `2026` *(+ dez/2025)* | `focos_AmericaDoSul_Brasil_Para_2025-12-09_2026-12-09.csv` | `1.131.956` | `101,83 MB` |

> **Observação técnica:** A sobreposição parcial entre `2025-12-09` e `2025-12-31` nos dois últimos arquivos é eliminada automaticamente pela etapa de deduplicação no notebook `01`.

#### B. `data/raw/Focos_Amazônia_legal/` (Contexto regional — Todos os satélites, 9 estados)
- `2021`: `2.643.936` registros (`252,73 MB`)
- `2022`: `3.505.832` registros (`343,67 MB`)
- `2023`: `3.376.794` registros (`338,50 MB`)
- `2024`: `6.248.211` registros (`631,53 MB`)
- `2025`: `2.023.096` registros (`203,93 MB`)
- `2026` *(Brasil inteiro)*: `3.717.148` registros (`344,86 MB`)

#### C. `data/raw/Focos_Bioma_Amazonia_Internacional/` (Contexto pan-amazônico — Satélite de referência `AQUA_M-T`)
- `2021`: `153.582` registros (`17,75 MB`)
- `2022`: `212.568` registros (`24,74 MB`)
- `2023`: `201.566` registros (`23,31 MB`)
- `2024`: `315.984` registros (`37,01 MB`)
- `2025`: `110.135` registros (`12,70 MB`)
- `2026`: `140.314` registros (`19,75 MB`)

> **Regra do SIGAA sobre tamanho da base:** Como o conjunto completo ultrapassa 2,7 GB em disco, o edital (página 1) autoriza expressamente: *"Caso a base de dados exceda o tamanho máximo permitido para envio via SIGAA, envie apenas um link para ela"*. Assim, no `.zip` final basta incluir um arquivo `LINK_BASE_DADOS.txt` com os links oficiais do TerraBrasilis e do Dataserver INPE (e, opcionalmente, o link do repositório GitHub).

### 4.3. Pipeline de Notebooks Implementados e Validados
Todos os notebooks detectam automaticamente os CSVs nas três subpastas de `data/raw/`, padronizam nomes de colunas e aliases do INPE (`DataHora`/`data_pas` → `datahora`, etc.) e fazem comparação sem acentos para nomes de municípios e biomas:

1. `notebooks/00_coleta_e_validacao_bdqueimadas.ipynb` — Validação estrutural dos CSVs exportados, checagem de período/satélites/anomalias e geração de `outputs/tables/dicionario_atributos.csv`.
2. `notebooks/00b_perguntas_norteadoras_e_setup.ipynb` — Formalização das 4 perguntas norteadoras (P1–P4), verificação de bibliotecas, criação de diretórios e divisão do grupo (`outputs/tables/divisao_grupo.csv`).
3. `notebooks/01_preprocessamento_e_limpeza.ipynb` — Limpeza de `-999`, nulos, coordenadas e duplicatas; criação das variáveis temporais e climáticas; exportação da base tratada.
4. `notebooks/02_consultas_e_filtros.ipynb` — Filtros do foco local (incluindo Marabá), condições climáticas críticas, contexto Brasil/Amazônia e extremos de `FRP`.
5. `notebooks/03_agrupamentos_e_estatisticas.ipynb` — Estatísticas descritivas, Top 10 + Pareto, tabela dinâmica `ano × mes`, sazonalidade, faixas de estiagem × risco × `FRP`, correlações e ciclo horário `GMT-3`.
6. `notebooks/04_visualizacoes_e_mapa.ipynb` — 6 gráficos em `300 dpi` + mapa interativo HTML (`Folium`).
7. `notebooks/BDQueimadas_Para_Projeto_Completo.ipynb` — Versão unificada pronta para `Restart & Run All`.

### 4.4. Achados Preliminares Já Confirmados nos Dados Reais (`2025-12` a `2026-12`)
- **Liderança nacional do Pará:** `1.131.956` dos `3.717.148` focos do Brasil (`30,45%` do país), quase o triplo do 2º colocado (Maranhão, `10,43%`) e do 3º (Mato Grosso, `10,29%`).
- **Sazonalidade extrema:** `92,95%` dos focos ocorreram no período seco (`Jun–Nov`), com **outubro (`37,13%`)** e **novembro (`29,61%`)** somando `66,74%` do total.
- **Concentração espacial (Pareto):** apenas **11 municípios** (dos 144) concentraram ~50% dos focos e **29 municípios** concentraram ~80%.
- **Salto histórico em 2024:** na série completa `2021–2026` já extraída, `2024` aparece como o grande pico histórico no Pará (`1.824.366` focos) e na Amazônia Legal (`6.248.211` focos).

---

## 5. Próximos Passos até a Entrega (`12/12/2026`) e Apresentação (`15/12/2026`)

1. **Commit da configuração atual** (`.gitignore`, notebooks adaptados às 3 pastas e esta documentação).
2. **Executar o pipeline completo (`01` → `02` → `03` → `04`)** sobre a série completa **2021–2026** do Pará (`~5,77 milhões` de registros), gerando todas as tabelas em `outputs/tables/` e os gráficos/mapa em `outputs/figures/`.
3. **Montar a apresentação (10 a 12 slides em PDF/PPTX)** cobrindo os 6 tópicos exigidos na página 2 do edital:
   - Domínio escolhido (queimadas na Amazônia Paraense)
   - Base de dados (BDQueimadas / INPE, 2021–2026, 3 escalas espaciais)
   - Técnicas/etapas aplicadas (pré-processamento, consultas, agrupamentos, estatísticas e visualização)
   - Resultados obtidos (tabelas e gráficos em `300 dpi` + mapa interativo)
   - Conclusões derivadas (respondendo P1–P4)
   - Referências utilizadas (INPE / TerraBrasilis, documentação Python/Pandas/Folium)
4. **Empacotar o `.zip` único para o SIGAA (`12/12/2026`)** com slides, notebooks executados e arquivo de links oficiais da base de dados + nomes completos dos integrantes.
5. **Ensaiar a divisão de falas** para a apresentação presencial obrigatória de todos os membros (`15/12/2026`).
