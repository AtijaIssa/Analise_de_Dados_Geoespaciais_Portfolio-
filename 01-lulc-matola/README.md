# Uso e Cobertura do Solo na Cidade da Matola (2025)

## 1. Visão geral
Este projecto apresenta o mapeamento do uso e cobertura do solo (Land Use and Land Cover – LULC) da cidade da Matola, Moçambique, referente ao ano de 2025.

A análise utiliza imagens de satélite Sentinel-2 e técnicas de classificação supervisionada para identificar e quantificar as diferentes classes de cobertura do solo, produzindo informação geoespacial que pode apoiar o planeamento territorial e a gestão sustentável do território.

## 2. Objectivo
Mapear e analisar a distribuição espacial das diferentes classes de uso e cobertura do solo na cidade da Matola, em 2025.

## 3. Dados utilizados
- Imagens de satélite: Sentinel-2
- Período de referência: Julho de 2025
- Resolução espacial: 10 metros
- Fontes de dados: copernicus Data Space Ecosystem | Europe's eyes on Earth e Humanitarian Data Exchange (HDX)
- Sistema de coordenadas: WGS 84 / UTM Zona 36S (EPSG:32736)

## 4. Metodologia
A classificação foi realizada no QGIS, através de uma abordagem supervisionada, com o algoritmo de Máxima Verosimilhança (Maximum Likelihood).

Classes temáticas: vegetação aberta, infra-estruturas, vegetação densa, solo exposto e corpos de água.

**Amostras de treino:** 30 polígonos por classe (150 no total).

**Validação:** Algumas amostras por classe, interpretadas com recurso a imagens do Google Satélite. 

## 5. Resultados
![Mapa LULC da Matola](mapa_lulc_matola.jpg)

| Classe | Área (km²) | Percentagem |
|---|---:|---:|
| Vegetação aberta | 122,35 | 33,05% |
| Infra-estruturas | 105,28 | 28,44% |
| Vegetação densa | 81,50 | 22,01% |
| Solo exposto | 57,17 | 15,44% |
| Corpos de água | 3,93 | 1,06% |
| **Total** | **370,23** | **100%** |

## 6. Avaliação da classificação
- Exactidão global (Overall Accuracy): 89,7%
- Coeficiente Kappa: 0,86

## 7. Ferramentas utilizadas
- **QGIS:** processamento e classificação das imagens (Semi-automatic Classification Plugin)
- **Python:** elaboração do gráfico

## 8. Aplicações
- Análise da distribuição espacial da vegetação
- Identificação de áreas urbanizadas
- Monitorização da ocupação do solo
- Planeamento e gestão territorial


