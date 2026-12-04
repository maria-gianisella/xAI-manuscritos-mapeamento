# Resumo Consolidado da Extração CIMO (20 Estudos Primários)

Arquivo de planilha para Excel: [matriz_extracao_cimo.csv]

## Números-Chave para a Seção III (Resultados)
* **Total de estudos incluídos:** **20** (`E1`–`E20`) — 20 da busca em bases + 0 do *snowballing*.
* **Distribuição temporal (2021–2026):** 2021 (`0`), 2022 (`1`), 2023 (`1`), 2024 (`3`), 2025 (`7`), 2026 (`8`).
* **Tipo de veículo:** **13 conferências (65%)** e **7 periódicos (35%)**.
* **Domínio da escrita (C1):**
  * Escrita infantil / neurodesenvolvimento (dislexia, disgrafia ou dificuldades de aprendizagem): **10 estudos (50%)** — `E4`, `E10`, `E11`, `E12`, `E13`, `E16`, `E17`, `E18`, `E19`, `E20`.
  * Dígitos ou caracteres manuscritos gerais (alfabetos latino, bengali, assamês, grego, hindi): **7 estudos (35%)** — `E1`, `E2`, `E3`, `E7`, `E8`, `E14`, `E15`.
  * Palavras manuscritas gerais / médicas (árabe online, receitas médicas): **2 estudos (10%)** — `E5`, `E6`.
  * Escrita adulta com comprometimento motor (Parkinson/tremor): **1 estudo (5%)** — `E9`.
* **Técnicas de xAI predominantes (I2 / M1):**
  * **Grad-CAM / Grad-CAM++ / Score-CAM** (*post-hoc* baseada em gradiente/CAM): **14 estudos (70%)** (`E1`, `E4`, `E5`, `E7`, `E8`, `E9`, `E10`, `E11`, `E12`, `E14`, `E16`, `E17`, `E19`, `E20`).
  * **LIME / SHAP / OSA / Integrated Gradients** (*post-hoc* perturbação / atribuição): **7 estudos (35%)** (`E3`, `E5`, `E6`, `E10`, `E13`, `E18`, `E20` — vários combinam mais de uma técnica).
  * **Mecanismos Intrínsecos (Atenção / Propriedades / EDI):** **8 estudos (40%)** (`E2`, `E8`, `E9`, `E13`, `E15`, `E17`, `E18`, `E19`).
* **Granularidade da escrita (M2):**
  * Dígito ou caractere isolado: **11 estudos (55%)** (`E1`, `E2`, `E3`, `E4`, `E7`, `E8`, `E9`, `E10`, `E11`, `E14`, `E15`).
  * Palavra isolada: **3 estudos (15%)** (`E5`, `E6`, `E20`).
  * Linha / frase / texto contínuo / página completa: **6 estudos (30%)** (`E12`, `E13`, `E16`, `E17`, `E18`, `E19`).
* **Avaliação da explicabilidade (O2):**
  * **Apenas inspeção visual qualitativa** (ou relato textual sem figura, caso de `E12`): **15 estudos (75%)** (`E1`, `E3`, `E4`, `E5`, `E6`, `E8`, `E9`, `E10`, `E11`, `E12`, `E14`, `E15`, `E16`, `E17`, `E20`).
  * **Métrica quantitativa própria ou validação indireta (sem avaliação humana):** **2 estudos (10%)** — `E2` (métrica $X_d$) e `E19` (correlação/ganho de fusão com EDI).
  * **Avaliação humana (sem métricas padrão de fidelidade xAI):** **2 estudos (10%)** — `E7` (50 participantes em 2 *surveys* para dígitos assameses) e `E18` (feedback qualitativo em piloto de 12 alunos).
  * **Métricas quantitativas padrão de xAI (Fidelity, Stability, Sparsity) + avaliação humana estruturada com professores:** **apenas 1 estudo (5%)** — `E13` (Chebbi et al., 2026 — MELD-Trust, 12 professores/especialistas).
* **Métricas de reconhecimento (O1):** **0 estudos** reportam `CER` ou `WER` — 100% avaliam a tarefa como classificação (Acurácia, F1-score, Precisão, Recall, AUC).

---

## Tabela Sintética (`E1`–`E20`)

| ID | Autor(es) e Ano | Veículo | Domínio (C1) | Granularidade (M2) | Arquitetura DL (I1) | Técnica(s) xAI (I2) | Validação xAI (O2) |
|---|---|---|---|---|---|---|---|
| **E1** | Shawon et al. (2022) | IEEE STI (Conf.) | Dígitos bengali | Dígito isolado | CNN customizada | Grad-CAM | Inspeção visual |
| **E2** | Whitten et al. (2023) | IEEE CCWC (Conf.) | Caracteres/dígitos gerais | Caractere/dígito isolado | MLP, CNN, ResNet50 (particionada) | Property-Based XAI + KB | Métrica própria ($X_d$) + qualitativa |
| **E3** | Azimi et al. (2024) | IJDAR (Per.) | Caracteres/equações online | Traço online (caractere) | Ensemble 16 modelos DL (LSTM, InceptionTime etc.) | LIME-for-time | Inspeção visual |
| **E4** | Robaa et al. (2024) | IEEE JAC-ECC (Conf.) | Escrita infantil (dislexia) | Caractere isolado | MobileNetV3 (Small/Large) | Grad-CAM | Inspeção visual |
| **E5** | Sunil Reddy J et al. (2024) | IEEE ICERCS (Conf.) | Receitas médicas manuscritas | Palavra isolada | VGG16 + MobileNetV2 + CNN + BiLSTM | SHAP, IG, Grad-CAM | Inspeção visual |
| **E6** | Alothman et al. (2025) | IEEE ICOIN (Conf.) | Escrita árabe online (imagem) | Palavra isolada | CNN customizada | LIME | Inspeção visual |
| **E7** | Dutta & Muppalaneni (2025) | Evolving Systems (Per.) | Dígitos assameses | Dígito isolado | DigiNet (CNN) | Grad-CAM + Guided Backprop | Avaliação humana (50 participantes) |
| **E8** | Efat et al. (2025) | IEEE ICMI (Conf.) | Alfabeto grego manuscrito | Caractere isolado | GreekNet / TADN (DenseNet-121 + 3 CNNs + Atenção) | Grad-CAM + Atenção (CA, SEA, SA) | Inspeção visual |
| **E9** | Kayalvizhi et al. (2025) | IEEE ICSCN (Conf.) | Escrita motora comprometida | Caractere isolado | Attention-Enhanced CNN | Grad-CAM++ + Dual Attention | Inspeção visual |
| **E10** | Lestari et al. (2025) | CMBN (Per.) | Escrita infantil (dislexia) | Caractere isolado | Custom LiteBinaryNet-CNN | Grad-CAM, OSA | Inspeção visual |
| **E11** | Makhija (2025) | IEEE GINOTECH (Conf.) | Escrita infantil (dislexia) | Caractere isolado | MobileNetV3-Small | Grad-CAM | Inspeção visual |
| **E12** | Mohanapriya et al. (2025) | IEEE ICSTSN (Conf.) | Escrita infantil (dislexia) | Patches de texto | EfficientNet + Atenção + Handcrafted | Grad-CAM (citado/sem figura) | Apenas relato textual (sem figura) |
| **E13** | Chebbi et al. (2026) | SN Comput. Sci. (Per.) | Escrita infantil (dif. aprendizagem) | Texto contínuo (imagem 2D) | MELD-Trust (2D-CNN + 1D-CNN/LSTM + Atenção) | DeepSHAP, LIME, IG + Atenção | Quantitativa (Fidelity/Stability/Sparsity) + 12 professores |
| **E14** | Krishna et al. (2026) | IEEE IDCIoT (Conf.) | Dígitos gerais (tempo real) | Dígito isolado | CNN customizada / TFLite | Grad-CAM | Inspeção visual |
| **E15** | Majhi & Kumar (2026) | IEEE OTCON (Conf.) | Caracteres hindi semelhantes | Caractere isolado | CNN Multi-escala + CRA | Critical Region Attention (CRA) | Inspeção visual |
| **E16** | Okawa (2026) | IEEE Access (Per.) | Escrita infantil (disgrafia) | Traço online → imagem multilinhas | SERA-CNN (Residual + SE Attention) | Grad-CAM, UMAP | Inspeção visual |
| **E17** | Pamungkas et al. (2026) | JISEBI (Per.) | Escrita infantil (disgrafia) | Linha/frase contínua | Dual-Stream CNN + Trajectory-Transformer | Grad-CAM, Self-Attention, t-SNE | Inspeção visual |
| **E18** | Shamili et al. (2026) | IEEE ICCIDS (Conf.) | Escrita infantil (dislexia multimodal) | Texto contínuo | GAFN (5-layer CNN + Wav2Vec 2.0 + BERT) | SHAP + Gated Attention | Piloto humano qualitativo (12 alunos) |
| **E19** | Sreekumar et al. (2026) | IEEE I5CPS (Conf.) | Escrita infantil (disgrafia) | Linha/frase escaneada | ResNet-18 + Logistic Regression | Score-CAM + índice EDI | Inspeção visual + validação indireta (fusão EDI) |
| **E20** | Sturm et al. (2026) | Res. Dev. Disabil. (Per.) | Escrita infantojuvenil (dislexia) | Palavra isolada | Custom CNN + GRU + Attention | Grad-CAM, LIME, PCA/t-SNE | Inspeção visual |
