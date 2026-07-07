# Aplicação de técnicas de explicabilidade na vocalização das espécies Vanellus chilensis e Glaucidium brasilianum

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Grad-CAM](https://img.shields.io/badge/Explainability-Grad--CAM-orange)](https://arxiv.org/abs/1610.02391)

## Sumário
- [Dataset](#dataset)
- [Modelo](#modelo)
- [Como Executar](#como-executar)
- [Artigo Medium](#artigo-medium)
- [Referências](#referências)

## Dataset
Baixe o dataset em https://www.kaggle.com/competitions/birdclef-2026/data.

Na pasta `train_audio`, copie apenas as pastas `fepowl` e `soulap1` para a pasta `data` do projeto.

## Modelo
Disponibilizados no Hugging Face:

[Modelo sem Windowing](https://huggingface.co/Rafael-aaf/explainability_fepowl_soulap1_no_windowing)

- Épocas: 20
- Acurácia de validação final: 75.38%
- Melhor acurácia de validação: 77.39% (época 14 e 19)

[Modelo com Windowing](https://huggingface.co/Rafael-aaf/explainability_fepowl_soulap1_windowing)

- Épocas: 20
- Acurácia de validação final: 95.70%
- Melhor acurácia de validação: 97.31% (época 14)

## Como executar

1. Instale as dependências:

```bash
pip install -r requirements.txt
```

2. Na raiz do projeto, crie a pasta `data` com a seguinte estrutura:

```text
data/
├── fepowl/
└── soulap1/
```

3. Execute os notebooks do projeto.

## Artigo Medium
link: [Aplicação de técnicas de explicabilidade na vocalização de aves](https://medium.com/@rafael.f3101/aplica%C3%A7%C3%A3o-de-t%C3%A9cnicas-de-explicabilidade-na-vocaliza%C3%A7%C3%A3o-de-aves-3a00393d2112?sharedUserId=rafael.f3101)

## Referências
- FARUQUI, Zubair; MCINTIRE, Mackenzie S.; DUBEY, Rahul; MCENTEE, Jay. Explainability of CNN Based Classification Models for Acoustic Signal. In: IEEE INTERNATIONAL CONFERENCE ON TOOLS WITH ARTIFICIAL INTELLIGENCE (ICTAI), 2025. Disponível em: https://doi.org/10.48550/arXiv.2509.08717
- SELVARAJU, Ramprasaath R.; COGSWELL, Michael; DAS, Abhishek; VEDANTAM, Ramakrishna; PARIKH, Devi; BATRA, Dhruv. Grad-CAM: Visual Explanations from Deep Networks via Gradient-Based Localization. In: IEEE INTERNATIONAL CONFERENCE ON COMPUTER VISION (ICCV), 2017, Venice. Proceedings [...]. IEEE, 2017. p. 618–626. Disponível em: https://doi.org/10.1109/ICCV.2017.74
- PÉREZ-GRANADOS, Cristian; SCHUCHMANN, Karl-L.; MARQUES, Marinez I. Passive acoustic monitoring of the Ferruginous Pygmy-Owl (Glaucidium brasilianum) over a complete annual cycle: seasonality and monitoring recommendations. Studies on Neotropical Fauna and Environment, v. 58, n. 2, 2021. Disponível em: https://doi.org/10.1080/01650521.2021.1933699
- JAHN, Olaf; GANCHEV, Todor D.; MARQUES, Marinez I.; SCHUCHMANN, Karl-L. Automated sound recognition provides insights into the behavioral ecology of a tropical bird. PLOS ONE, v. 12, n. 1, 2017. Disponível em: https://doi.org/10.1371/journal.pone.0169041
