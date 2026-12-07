# Material Suplementar — Mapeamento Sistemático da Literatura (xAI + Reconhecimento de Manuscritos)

Este repositório reúne o material suplementar do artigo:

> **Inteligência Artificial Explicável no Reconhecimento de Manuscritos e na Análise da Escrita Infantil: Um Mapeamento Sistemático da Literatura**  
> Maria Eduarda Guedes Pinto Gianisella e Simone Bello Kaminski Aires  
> Programa de Pós-Graduação em Ciência da Computação (PPGCC) — Universidade Tecnológica Federal do Paraná (UTFPR)

---

## Visão Geral do Protocolo

* **Diretrizes metodológicas:** Petersen et al. (2015), *checklist* **PRISMA-ScR** (Tricco et al., 2018), *framework* **CIMO** (Denyer et al., 2008) e *snowballing* (Wohlin, 2014).
* **Bases bibliográficas:** IEEE Xplore, ACM Digital Library, Scopus e Web of Science.
* **Recorte temporal:** 01/01/2021 a 10/11/2026 (busca inicial realizada em 10/11/2026).
* **Fluxo de seleção:** `474` registros brutos (`386` da busca primária + `88` da busca complementar) → `64` duplicados removidos (Zotero) → `410` registros únicos triados (Rayyan) → `26` pré-selecionados (`5` excluídos em reunião de consenso) → `21` avaliados em texto integral (`1` excluído por `CI2`) → `20` estudos-semente + `0` incorporados via *backward/forward snowballing* = **`20` estudos primários incluídos (`E1`–`E20`)**.

---

## Conteúdo do Repositório

### Protocolo e Dados Extraídos
| Arquivo | Descrição |
|---|---|
| [`checklist_prisma_scr.md`](checklist_prisma_scr.md) | *Checklist* oficial PRISMA-ScR de 22 itens (20 essenciais + 2 opcionais) mapeado às seções do artigo. |
| [`log_snowballing.md`](log_snowballing.md) | Registro auditável do *backward* e *forward snowballing* (9 referências rastreadas no recorte 2021–2026, com justificativas de exclusão/duplicidade). |
| [`matriz_extracao_cimo.csv`](matriz_extracao_cimo.csv) | Matriz completa de extração de dados dos 20 estudos incluídos (`E1`–`E20`) estruturada nas dimensões CIMO (codificação UTF-8 com BOM e separador `;`, compatível com Microsoft Excel e LibreOffice Calc). |
| [`resumo_extracao_cimo.md`](resumo_extracao_cimo.md) | Consolidação quantitativa e tabela sintética dos achados (`E1`–`E20`) utilizados nas análises do artigo. |

### Figuras e Visualizações
| Arquivo | Descrição |
|---|---|
| [`fluxograma_prisma_scr.png`](fluxograma_prisma_scr.png) | Fluxograma PRISMA-ScR completo utilizado no artigo (Fig. 1). |
| [`fluxograma_prisma_scr_resumo.png`](fluxograma_prisma_scr_resumo.png) | Versão resumida e de alta legibilidade do fluxograma PRISMA-ScR para apresentação em slides. |
| [`evolucao_temporal.png`](evolucao_temporal.png) | Distribuição temporal dos 20 estudos primários incluídos (2021–2026) por tipo de veículo de publicação (Fig. 2). |
| [`bubble_plot.png`](bubble_plot.png) | Mapa de bolhas (*bubble plot*) relacionando famílias de xAI à granularidade da escrita e ao domínio de aplicação (Fig. 3). |

---

## Nota de Direitos Autorais

Por restrições de direitos autorais das editoras (IEEE, Springer, Elsevier e demais veículos), os textos completos em PDF dos 20 estudos primários não são redistribuídos neste repositório. Todos os estudos estão devidamente referenciados por título, autores e DOI na seção de Referências do artigo e na matriz de extração.
