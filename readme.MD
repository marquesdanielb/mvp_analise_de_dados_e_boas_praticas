# Análise Exploratória e Pré-processamento do Spotify: Atributos de Áudio, Gêneros e Popularidade

**MVP — Análise de Dados e Boas Práticas (PUC-Rio)**
**Autor:** Daniel Marques Barbosa  
**Matrícula:** 4052026000102  
**Versão:** v1.0 (20/12/2026)

---

## Links de Entrega

* **Google Colab (leitura e escrita):** [Abrir notebook no Google Colab](https://colab.research.google.com/drive/11zOaip6emiVgvvm2o22ZhtYvC1YQqYq8)
* **Dataset original (Kaggle):** [Spotify Tracks Dataset — Maharshi Pandya](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)

---

## 1. Sobre o Projeto

Este projeto realiza uma análise exploratória de dados (EDA) e o pré-processamento documentado do **Spotify Tracks Dataset** (114.000 registros distribuídos uniformemente em 114 gêneros musicais). O objetivo é compreender a distribuição dos atributos acústicos, investigar associações com a popularidade e preparar uma base limpa (`df_limpo`) para eventuais análises futuras.

Por se tratar de uma análise estritamente descritiva e exploratória (sem treinamento de modelos preditivos), a divisão `train_test_split` não se aplica neste MVP.

### Perguntas / Hipóteses Investigadas
* **H1:** Faixas com maior energia (`energy`), volume (`loudness`) e dançabilidade (`danceability`) apresentam associação positiva com a popularidade (`popularity`) no catálogo?
  * *Resultado:* **Não foi observada associação linear relevante** no catálogo geral (`loudness`: r = 0,0504; `danceability`: r = 0,0354; `energy`: r = 0,0011; `instrumentalness`: r = -0,0951).
* **H2:** Os perfis de áudio — especialmente `energy`, `acousticness`, `valence` e `tempo` (BPM) — diferenciam claramente grupos de gêneros musicais distintos?
  * *Resultado:* **Sim.** Os atributos médios de áudio e o volume (`loudness`) separam de forma nítida gêneros contrastantes (ex.: `classical` vs. `heavy-metal`, `hip-hop` em `danceability` e `samba` em `valence`).

---

## 2. Estrutura do Repositório

```text
├── readme.MD                                 # Documentação principal do projeto
├── mvp_analise_de_dados_e_boas_praticas.ipynb # Notebook completo (EDA, pré-processamento D1-D3 e conclusões)
└── spotify_tracks.csv                        # Dataset original (renomeado de dataset.csv do Kaggle)
```

---

## 3. Resumo do Pré-processamento

* **Base original (`df_raw`):** 114.000 linhas × 21 colunas (3 valores ausentes concentrados em metadados e duplicidades entre gêneros).
* **D1 (Deduplicação):** remoção de 24.259 duplicatas de `track_id` (`keep="first"`), mantendo 89.741 registros.
* **D2 (Limpeza e inconsistências):** descarte da coluna de índice `Unnamed: 0` e remoção de 158 registros afetados por nulos em metadados, `duration_ms <= 0` e/ou `tempo == 0`.
* **D3 (Valores extremos):** manutenção dos extremos legítimos do domínio musical em `duration_ms` (139 faixas > 15 min) e `loudness` (644 faixas < -30 dB e 68 > 0 dB).
* **Base final (`df_limpo`):** **89.583 linhas × 20 colunas**, sem nulos, sem duplicatas de `track_id` e sem valores fisicamente inconsistentes.

---

## 4. Como Reproduzir

1. Abra o notebook pelo link do Google Colab acima (ou baixe o `.ipynb` deste repositório).
2. Os dados são carregados automaticamente via URL `raw` deste repositório público — não é necessário upload local ou autenticação.
3. No menu do Colab, clique em **Ambiente de execução → Executar tudo** (ou **Executar tudo** na barra superior) para reproduzir todas as análises, gráficos e verificações.

---

## 5. Tecnologias Utilizadas

* Python 3.12
* pandas, NumPy
* Matplotlib, Seaborn
* Google Colab / Jupyter Notebook