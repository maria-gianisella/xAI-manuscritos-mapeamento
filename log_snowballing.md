# Registro de Snowballing (Backward e Forward)

**Conjunto semente (*seed set*):** 20 estudos primários aprovados na avaliação de elegibilidade (`E1`–`E20`).  
**Critérios aplicados aos candidatos:** exatamente os mesmos `CI1`–`CI5` e `CE1`–`CE5` da triagem principal (período 2021–2026, revisão por pares, *Deep Learning* em reconhecimento/análise de escrita manuscrita + implementação efetiva de xAI).

---

## 1. Backward Snowballing (Rastreamento Retroativo nas Referências dos 20 Artigos)

Durante a inspeção das listas de referências dos 20 artigos incluídos, foram identificados **7 referências** no recorte 2021–2026 com termos associados a escrita manual e explicabilidade:

| # | Referência Identificada | Citada em | Decisão | Justificativa (CI/CE) |
|---|---|---|---|---|
| 1 | Shawon, Tanvir & Alam (2022) — *Bengali Handwritten Digit Recognition using CNN with Explainable AI* (IEEE STI) | `E7`, `E9` | **Excluído (Duplicado)** | `CE1` — já incluído no conjunto semente (`E1`). |
| 2 | Whitten, Wolff & Papachristou (2023) — *Explainable Neural Network Recognition of Handwritten Characters* (IEEE CCWC) | `E7` | **Excluído (Duplicado)** | `CE1` — já incluído no conjunto semente (`E2`). |
| 3 | Azimi et al. (2023/2024) — *Improving accuracy and explainability of online handwritten character recognition* (IJDAR) | `E7` | **Excluído (Duplicado)** | `CE1` — já incluído no conjunto semente (`E3`). |
| 4 | Robaa et al. (2024) — *Explainable AI in Handwriting Detection for Dyslexia Using Transfer Learning* (IEEE JAC-ECC) | `E10`, `E20` | **Excluído (Duplicado)** | `CE1` — já incluído no conjunto semente (`E4`). |
| 5 | Efat, Hasan & Zibran (2025) — *GreekNet: Handwritten Greek Alphabet Recognition Using Explainable Parallel CNN with Attention Mechanisms* (IEEE ICMI) | `E9` | **Excluído (Duplicado)** | `CE1` — já incluído no conjunto semente (`E8`). |
| 6 | Parziale et al. (2021) — *Cartesian genetic programming for diagnosis of Parkinson disease through handwriting analysis: Performance vs. interpretability issues* (Artif. Intell. Med.) | `E9` | **Excluído** | `CI2` / Fora de escopo — utiliza Programação Genética Cartesiana (não *Deep Learning*) e foca em diagnóstico de Parkinson (domínio neurodegenerativo excluído). |
| 7 | Ralekar et al. (2024) — *Development of character recognition model inspired by visual explanations* (IEEE Trans. Artif. Intell., vol. 5, no. 3, pp. 1362–1372) | `E7` | **Excluído** | `CE2` / `CI2` — foca em reconhecimento de caracteres Devanagari impressos/distorcidos guiado por *eye-tracking*, sem componente de escrita manuscrita. |
| 8 | Whitten, Wolff & Papachristou (2021) — *Explainable artificial intelligence methodology for handwritten applications* (IEEE NAECON 2021, pp. 277–282) | `E2` | **Excluído (Versão preliminar superada)** | Versão preliminar de conferência (restrita ao MNIST) dos mesmos autores, estendida e incorporada integralmente em `E2` (CCWC 2023, MNIST + EMNIST + poda de dados). |
| 9 | Bhargava, Anand & Bhatt (2023) — *Interpretable deep learning models for handwriting analysis: a survey* (citado em `E12`) | `E12` | **Excluído** | `CE5` — estudo secundário (*survey*) e referência bibliográfica não verificável (identificador de página/artigo `124567`). |

**Total incorporado via Backward Snowballing:** **0 artigos**.

---

## 2. Forward Snowballing (Rastreamento Prospectivo de Citações Posteriores)

Foi realizado rastreamento prospectivo de trabalhos recentes (2024–2026) que citam os artigos mais antigos/seminais do conjunto semente (`E1`–`E4`), bem como busca cruzada por citações recentes em bases abertas/indexadores:

* Os artigos revisados por pares que citam o conjunto semente e atendem aos critérios `CI1`–`CI5` **já haviam sido capturados** pelas buscas primária e complementar (por exemplo, `E7`, `E8`, `E9`, `E10`, `E20`).
* Trabalhos adicionais identificados no rastreamento prospectivo corresponderam a *preprints* sem revisão por pares (arXiv / Preprints.org — excluídos por `CI1`), estudos de aprendizado de máquina tabular clássico (excluídos por `CI2`) ou revisões de escopo/literatura (excluídos por `CE5`).

**Total incorporado via Forward Snowballing:** **0 artigos**.

---

## 3. Síntese Final do Snowballing
* **Candidatos únicos avaliados fora da busca inicial:** 4 (2 excluídos na triagem inicial por fora de escopo/revisão — Parziale et al. 2021 e Bhargava et al. 2023; 2 avaliados em elegibilidade — Ralekar et al. 2024 e Whitten et al. 2021).
* **Novos estudos incorporados ao corpus final:** **0**.
* **Corpus final consolidado:** **20 estudos primários (`E1`–`E20`)**.
