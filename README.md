# Projeto Data Science — Queimadas no Pará (BDQueimadas / INPE)

Análise exploratória e descoberta de conhecimento sobre os focos de calor registrados no estado do **Pará** entre **2021 e 2026**, utilizando dados oficiais do **BDQueimadas (INPE / TerraBrasilis)**.

> **Trilha:** Data Science (Análise Exploratória de Dados, sem foco em modelos preditivos)  
> **Fonte oficial:** [TerraBrasilis / BDQueimadas (INPE)](https://terrabrasilis.dpi.inpe.br/queimadas/bdqueimadas/)  
> **Quadro Trello do grupo:** [Projeto Data Science — Análise Exploratória](https://trello.com/b/0FWjFMpp/projeto-data-science-an%C3%A1lise-explorat%C3%B3ria)

---

## Perguntas Norteadoras

1. **P1 — Sazonalidade e Evolução Temporal:** Como os focos de queimadas no Pará evoluíram ao longo dos anos (`2021–2026`) e quais meses concentram os maiores picos?
2. **P2 — Distribuição Espacial e Municípios Críticos:** Quais municípios lideram o ranking estadual de focos de calor e qual o peso do Sudeste/Sudoeste paraense (com destaque para Marabá, São Félix do Xingu, Altamira, Novo Progresso e Parauapebas)?
3. **P3 — Estiagem, Risco de Fogo e Intensidade (`FRP`):** Qual a relação entre dias sem chuva (`diasemchuva`), risco de fogo (`riscofogo`) e potência radiativa do fogo (`frp`) em eventos críticos (`diasemchuva > 30` e `riscofogo > 0.8`)?
4. **P4 — Comparação entre Biomas:** Como o comportamento das queimadas difere entre os biomas **Amazônia** e **Cerrado** presentes no território paraense em volume, sazonalidade e intensidade?

---

## Estrutura do Repositório

```text
├── data/
│   ├── raw/
│   │   ├── .gitkeep
│   │   └── bdqueimadas_para.csv          # (ignorado no Git; baixar do TerraBrasilis)
│   └── processed/
│       ├── .gitkeep
│       └── bdqueimadas_para_tratado.csv  # (gerado pelo notebook 01)
├── notebooks/
│   ├── 00_coleta_e_validacao_bdqueimadas.ipynb
│   ├── 00b_perguntas_norteadoras_e_setup.ipynb
│   ├── 01_preprocessamento_e_limpeza.ipynb
│   ├── 02_consultas_e_filtros.ipynb
│   ├── 03_agrupamentos_e_estatisticas.ipynb
│   ├── 04_visualizacoes_e_mapa.ipynb
│   └── BDQueimadas_Para_Projeto_Completo.ipynb
├── outputs/
│   ├── figures/                          # PNGs (300 dpi) e mapa HTML interativo
│   │   └── .gitkeep
│   └── tables/                           # Tabelas resumidas e dicionário em CSV
│       └── .gitkeep
├── slides/                               # Apresentação final (PDF / PPTX)
│   └── .gitkeep
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Como Coletar os Dados no TerraBrasilis (BDQueimadas)

1. Acesse: https://terrabrasilis.dpi.inpe.br/queimadas/bdqueimadas/
2. Em **Filtros de Pesquisa**:
   - **Países / Estados:** Brasil → **Pará (PA)**
   - **Período:** `2021-01-01` até a data atual (`2026`)
   - **Satélites:** **Todos os satélites** (recomendado para demonstrar remoção de duplicatas/múltiplos sensores) ou satélite de referência **`AQUA_M-T`**
   - **Biomas:** Todos
3. Exporte os dados em formato **`.csv`**.
4. Salve o arquivo baixado em `data/raw/bdqueimadas_para.csv`.

---

## Configuração do Ambiente Local

```bash
# 1. Criar e ativar ambiente virtual (Windows PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# (Linux/macOS)
# python3 -m venv .venv && source .venv/bin/activate

# 2. Instalar dependências
pip install -r requirements.txt

# 3. Iniciar o Jupyter
jupyter notebook
```

> **Google Colab:** Você também pode enviar o arquivo `notebooks/BDQueimadas_Para_Projeto_Completo.ipynb` diretamente para o Google Colab e subir o `bdqueimadas_para.csv` na pasta `data/raw/`.

---

## Organização dos Notebooks

### Etapa de Preparação
- **`notebooks/00_coleta_e_validacao_bdqueimadas.ipynb`**: Valida estado (`Pará`), cobertura temporal, satélites (destacando `AQUA_M-T`), presença de sentinelas `-999`, nulos e duplicatas, e exporta `outputs/tables/dicionario_atributos.csv`.
- **`notebooks/00b_perguntas_norteadoras_e_setup.ipynb`**: Formaliza as 4 perguntas norteadoras, verifica bibliotecas instaladas, garante a estrutura de diretórios, confere colunas-chave e registra a divisão do grupo em `outputs/tables/divisao_grupo.csv`.

### Pipeline Modular (execução sequencial ou divisão entre integrantes)
- **`notebooks/01_preprocessamento_e_limpeza.ipynb`**: Converte sentinelas `-999` para `NaN`, trata nulos/duplicatas, converte `datahora` para `datetime`, cria `ano`, `mes`, `trimestre`, `periodo_climatico`, `faixa_seca` e `nivel_risco`, e exporta `data/processed/bdqueimadas_para_tratado.csv`.
- **`notebooks/02_consultas_e_filtros.ipynb`**: Realiza filtros estratégicos para o foco local (`Marabá`, `São Félix do Xingu`, `Altamira`, `Novo Progresso`, `Parauapebas`), condições críticas (`diasemchuva > 30` e `riscofogo > 0.8`), comparação por bioma (`Amazônia` vs. `Cerrado`) e extremos de `frp`.
- **`notebooks/03_agrupamentos_e_estatisticas.ipynb`**: Gera o Top 10 municípios, tabela dinâmica `ano × mes`, sazonalidade mensal, faixas de estiagem cruzadas com `riscofogo` e `frp`, e matriz de correlação.
- **`notebooks/04_visualizacoes_e_mapa.ipynb`**: Produz os 6 gráficos em `300 dpi` (série temporal, barras Top 10, heatmap `Ano × Mês`, dispersão seca × risco × FRP, boxplot Top 5 e mapa estático) mais o mapa interativo HTML (`folium`).

### Notebook Unificado
- **`notebooks/BDQueimadas_Para_Projeto_Completo.ipynb`**: Reúne todas as etapas comentadas em um único arquivo pronto para execução `Restart & Run All` no Jupyter ou Google Colab.

---

## Divisão Sugerida do Grupo (até 4 integrantes)

| Integrante | Responsabilidade Principal | Notebooks / Entregas |
| --- | --- | --- |
| Integrante 1 | Coleta, inspeção, limpeza (`-999`, nulos, duplicatas) e variáveis derivadas | `00`, `01` |
| Integrante 2 | Consultas estratégicas (Marabá/Sudeste Paraense, seca extrema, biomas) | `00b`, `02` |
| Integrante 3 | Agrupamentos (`groupby`, tabela dinâmica `ano × mes`, `frp` × seca) | `03`, parte do `04` |
| Integrante 4 | Visualizações finais, mapa geoespacial e coordenação dos slides (10–12 slides) | `04`, `slides/` |

---

## Prazos e Checklist de Entregas

- **2026-12-12 — Envio no SIGAA:** Arquivo `.zip` único (enviado por 1 integrante contendo o nome de todos os membros) com:
  - Slides finais (`PDF` ou `PPTX`) em `slides/`
  - Notebooks executados sem erros (`Restart & Run All`)
  - Base CSV (ou documento com o link oficial do TerraBrasilis caso ultrapasse o limite de tamanho do SIGAA)
- **2026-12-15 — Apresentação Presencial:** Participação de todos os integrantes + backup dos slides em PDF e PPTX.
