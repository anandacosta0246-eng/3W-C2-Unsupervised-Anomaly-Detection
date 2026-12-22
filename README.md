# 3W C2 — Unsupervised anomaly detection in offshore wells

**Ananda do Socorro Correa da Costa** · UFPA · CPGF - Programa de Pós-Graduação em Geofísica · PPGGF0123 · 2026.2 · Bloco C / C2

## Leia primeiro

- [Relatório individual — 3W V5](3W_C2_Individual_Report.ipynb): resultados, tabelas agregadas e figuras arquivadas, sem treinamento.
- [Instruções de reprodução](docs/REPRODUCAO.md)
- [Tabelas e métricas agregadas](tables/) · [Figuras originais](figures/)

## Questão de pesquisa e protocolo

Avaliar a generalização de cinco detectores treinados exclusivamente em janelas normais: Isolation Forest, PCA T², PCA SPE, One-Class SVM e LSTM Autoencoder. A partição V5 do 3W Dataset 2.0.0 inclui 32 poços de desenvolvimento (31 representados nas janelas), oito poços independentes de teste e 147.490 janelas de teste alinhadas com C1. O limiar principal P95 é congelado a partir de 167.677 janelas normais de desenvolvimento. A janela tem 100 amostras, passo 50, cinco sensores.

## Notebooks computacionais

- [01. Análise dos dados](notebooks/3W_C2_01_Data_Analysis.ipynb)
- [02. Pré-processamento](notebooks/3W_C2_02_Preprocessing.ipynb)
- [03. Aprendizado de máquina](notebooks/3W_C2_03_Machine_Learning.ipynb)
- [04. Aprendizado profundo](notebooks/3W_C2_04_Deep_Learning.ipynb)
- [05. Validação cruzada](notebooks/3W_C2_05_Cross_Validation.ipynb)
- [06. Modelos finais e congelamento](notebooks/3W_C2_06_Final_Models.ipynb)
- [07. Avaliação independente, análise temporal e consolidação](notebooks/3W_C2_07_Test_Evaluation_Consolidation.ipynb)

## Resultados principais no teste independente — P95

| Detector | AUROC | AP | F1 | MCC | Recall | FPR |
|---|---:|---:|---:|---:|---:|---:|
| Isolation Forest | 0.5650 | 0.3492 | 0.2855 | -0.0011 | 0.2682 | 0.2693 |
| PCA T² | 0.6603 | 0.4677 | 0.4163 | 0.3353 | 0.2940 | 0.0524 |
| PCA SPE | 0.6118 | 0.3407 | 0.3575 | 0.0806 | 0.3520 | 0.2721 |
| OCSVM | 0.5211 | 0.4018 | 0.3579 | -0.0631 | 0.4976 | 0.5658 |
| LSTM Autoencoder | 0.3422 | 0.2322 | 0.4715 | 0.0516 | 0.9913 | 0.9759 |

PCA T² apresentou o melhor equilíbrio de discriminação e controle de falsos positivos, embora a sensibilidade tenha sido limitada. O alto recall da LSTM veio acompanhado de FPR de 97,59%. A análise temporal causal é complementar e não representa comprovação de antecipação física.

## Dados e limitações

Os dados devem ser obtidos junto ao [3W Dataset 2.0.0 (Figshare)](https://doi.org/10.6084/m9.figshare.29205836.v1); o [repositório C1](https://github.com/anacunh/3W-C1-UFPA-2026-2) registra a referência compartilhada de partição e janelas. Esta distribuição não inclui dados brutos, modelos, tensores, manifestos individuais, escores ou previsões por janela. As saídas dos notebooks computacionais foram removidas da cópia pública; o relatório publica apenas evidência agregada. Os notebooks foram reorganizados sem reexecutar os treinamentos; o relatório foi verificado a partir dos artefatos originais. Leia as limitações metodológicas no relatório.
