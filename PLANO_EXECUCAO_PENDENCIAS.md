# Plano de Execução e Pendências Finais — Trabalho Final (SI-2024 / UNIFESSPA)

Guia operacional focado exclusivamente no **que ainda falta executar** até a entrega no SIGAA (**12/12/2026**) e a apresentação presencial (**15/12/2026**).

---

## 1. Ajuste de Ambiente e Versionamento (Imediato)

- [ ] **Instalar a dependência pendente no ambiente local:** no Python atual falta apenas `plotly` (ou instalar o pacote completo):
  ```powershell
  pip install -r requirements.txt
  ```
- [ ] **Commitar as atualizações pendentes no Git** (`.gitignore`, 7 notebooks adaptados às 3 subpastas de `data/raw/`, `DOCUMENTACAO_PROJETO.md` e este plano):
  ```powershell
  git add .gitignore notebooks/ DOCUMENTACAO_PROJETO.md PLANO_EXECUCAO_PENDENCIAS.md
  git commit -m "Atualiza notebooks para subpastas 2021-2026, gitignore e documentacao"
  git push
  ```

---

## 2. Execução do Pipeline Completo sobre os Dados Reais (`2021–2026`)

> **Atenção ao volume:** `data/raw/Focos_Pará/` possui ~**5,77 milhões de registros** (`2021–2026`). Execute em ordem e feche abas pesadas durante a execução do notebook `01` e `04`.

- [ ] **Rodar `notebooks/00_coleta_e_validacao_bdqueimadas.ipynb`** (`Restart & Run All`)
  - Saída esperada: `outputs/tables/dicionario_atributos.csv`
- [ ] **Rodar `notebooks/00b_perguntas_norteadoras_e_setup.ipynb`** (`Restart & Run All`)
  - Saída esperada: `outputs/tables/divisao_grupo.csv`
- [ ] **Rodar `notebooks/01_preprocessamento_e_limpeza.ipynb`** (`Restart & Run All`)
  - Saídas esperadas:
    - `data/processed/bdqueimadas_para_tratado.csv` (já sem duplicatas da sobreposição de dez/2025 e sem sentinelas `-999`)
    - `outputs/tables/resumo_limpeza.csv`
- [ ] **Rodar `notebooks/02_consultas_e_filtros.ipynb`** (`Restart & Run All`)
  - Saídas esperadas:
    - `outputs/tables/consulta_foco_local.csv`
    - `outputs/tables/consulta_condicoes_criticas.csv`
    - `outputs/tables/consulta_biomas.csv`
    - `outputs/tables/contexto_brasil_estados.csv`
- [ ] **Rodar `notebooks/03_agrupamentos_e_estatisticas.ipynb`** (`Restart & Run All`)
  - Saídas esperadas:
    - `outputs/tables/top10_municipios.csv`
    - `outputs/tables/pivot_ano_mes.csv`
    - `outputs/tables/sazonalidade_mensal.csv`
    - `outputs/tables/faixas_seca_risco_frp.csv`
    - `outputs/tables/ciclo_horario_gmt3.csv`
- [ ] **Rodar `notebooks/04_visualizacoes_e_mapa.ipynb`** (`Restart & Run All`)
  - Saídas esperadas em `outputs/figures/`:
    - `01_serie_temporal_mensal.png` (`300 dpi`)
    - `02_top10_municipios.png` (`300 dpi`)
    - `03_heatmap_ano_mes.png` (`300 dpi`)
    - `04_dispersao_seca_risco_frp.png` (`300 dpi`)
    - `05_boxplot_frp_top5.png` (`300 dpi`)
    - `06_mapa_estatico_para.png` (`300 dpi`)
    - `06_mapa_interativo_para.html` (Folium)
- [ ] *(Opcional)* Salvar os notebooks **com as saídas renderizadas** após `Restart & Run All`, facilitando a avaliação do professor.

---

## 3. Montagem da Apresentação (`slides/`, 11 Slides — PDF e PPTX)

Conforme a página 2 do edital da UNIFESSPA, os slides devem sintetizar obrigatoriamente: **domínio escolhido, base de dados, técnicas/algoritmos utilizados, resultados obtidos, conclusões derivadas e referências**.

| Slide | Título Sugerido | Conteúdo / Artefato do Projeto | Integrante Sugerido |
| :---: | --- | --- | --- |
| **01** | Capa | Título, UNIFESSPA/IGE/FSI, Disciplina IA (SI-2024), Prof. Adam D. F. dos Santos, nomes completos dos integrantes, data (`15/12/2026`). | Todos (abertura) |
| **02** | Domínio e Perguntas Norteadoras | Relevância ambiental/regional no Pará e as 4 perguntas norteadoras (`P1` a `P4`). | Integrante 1 |
| **03** | Base de Dados (BDQueimadas / INPE) | Recorte `2021–2026` (~5,77M focos no Pará), 3 escalas (`Pará`, `Amazônia Legal`, `Amazônia Internacional`), atributos principais e satélites. | Integrante 1 |
| **04** | Pré-processamento e Limpeza | Números de `resumo_limpeza.csv`: remoção de `-999`, duplicatas (incluindo sobreposição), validação geográfica e engenharia de variáveis (`periodo_climatico`, `hora_local`, `faixa_seca`). | Integrante 1 |
| **05** | Evolução Temporal e Sazonalidade (`P1`) | `01_serie_temporal_mensal.png` + `03_heatmap_ano_mes.png` (destaque para o pico histórico de `2024` e concentração no período seco `Jun–Nov`). | Integrante 2 |
| **06** | Contexto Nacional e Foco Local (`P2`) | `contexto_brasil_estados.csv` (Pará líder nacional) + `consulta_foco_local.csv` (Marabá, São Félix do Xingu, Altamira, Novo Progresso, Parauapebas). | Integrante 2 |
| **07** | Ranking Municipal e Concentração Pareto (`P2`) | `02_top10_municipios.png` + curva/índice de concentração (quantos municípios concentram 50% e 80% do estado). | Integrante 3 |
| **08** | Estiagem, Risco de Fogo e Intensidade `FRP` (`P3`) | `04_dispersao_seca_risco_frp.png` + `faixas_seca_risco_frp.csv` + correlação Spearman (`diasemchuva` × `riscofogo` vs. `frp`). | Integrante 3 |
| **09** | Distribuição de `FRP` e Ciclo Horário (`P3`/`P4`) | `05_boxplot_frp_top5.png` + achados de `ciclo_horario_gmt3.csv` (assimetria do `FRP` e viés de sensores) e comparativo de biomas (`Amazônia` vs. `Cerrado`). | Integrante 4 |
| **10** | Distribuição Geoespacial no Pará | `06_mapa_estatico_para.png` + demonstração rápida ao vivo do `06_mapa_interativo_para.html` no navegador. | Integrante 4 |
| **11** | Conclusões e Referências | Respostas objetivas a `P1–P4`, limitações (múltiplos satélites vs. `AQUA_M-T`) e referências oficiais (INPE / TerraBrasilis, Pandas, Seaborn, Folium). | Todos (fechamento) |

- [ ] Exportar a apresentação em **PPTX** e **PDF** dentro de `slides/`.

---

## 4. Preparação do `.zip` para o SIGAA (Prazo: `12/12/2026`)

Como os CSVs completos em `data/raw/` ultrapassam 2,7 GB, use a regra explícita da página 1 do edital (*"Caso a base de dados exceda o tamanho máximo permitido para envio via SIGAA, envie apenas um link para ela"*).

- [ ] Criar um arquivo `LINK_BASE_DADOS.txt` na raiz do `.zip` contendo:
  ```text
  Projeto: Análise Exploratória de Queimadas no Pará (2021-2026) — BDQueimadas / INPE
  Integrantes: [Nome 1], [Nome 2], [Nome 3], [Nome 4]

  Links oficiais da base de dados (INPE):
  - Portal TerraBrasilis / BDQueimadas: https://terrabrasilis.dpi.inpe.br/queimadas/bdqueimadas/
  - Dataserver COIDS (CSV anual todos os satélites 2021-2025): https://dataserver-coids.inpe.br/queimadas/queimadas/focos/csv/anual/Brasil_todos_sats/
  - Dataserver COIDS (CSV anual América do Sul sat. referência 2021-2025): https://dataserver-coids.inpe.br/queimadas/queimadas/focos/csv/anual/AMS_sat_ref/
  - Dataserver COIDS (CSV mensal 2026): https://dataserver-coids.inpe.br/queimadas/queimadas/focos/csv/mensal/
  - Repositório GitHub do grupo: https://github.com/RobertoGabrielRW/Data_Science_Trabalho-Final
  ```
- [ ] Montar o arquivo compactado único (ex.: `TrabalhoFinal_IA_SI2024_BDQueimadas_Para.zip`) contendo:
  - `slides/` (PDF e PPTX finais)
  - `notebooks/` (todos os notebooks executados sem erros)
  - `outputs/figures/` e `outputs/tables/` (gráficos `300 dpi`, mapa HTML e tabelas CSV)
  - `README.md`, `DOCUMENTACAO_PROJETO.md`, `requirements.txt` e `LINK_BASE_DADOS.txt`
- [ ] **Apenas 1 integrante** realiza o envio no SIGAA até `12/12/2026`, listando o **nome completo de todos os integrantes** (máximo 4) no envio e na capa.

---

## 5. Ensaio e Apresentação Presencial (Prazo: `15/12/2026`)

- [ ] Definir o tempo de fala de cada integrante (todos devem apresentar obrigatoriamente).
- [ ] Realizar 1 ensaio cronometrado completo (incluindo abertura do mapa HTML `06_mapa_interativo_para.html`).
- [ ] Salvar backup dos slides (PDF + PPTX) e do mapa HTML em **nuvem (Google Drive) + pendrive**.
