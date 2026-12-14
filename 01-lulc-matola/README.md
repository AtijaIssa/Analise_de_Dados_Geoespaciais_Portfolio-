Aqui está o texto completo, já com o mapa em JPG e as classes numa linha. Copia o bloco e substitui tudo no `README.md` do projecto:

```markdown
# Uso e Cobertura do Solo na Cidade da Matola (2025)

## 1. Visão Geral
Este projecto apresenta o mapeamento e a análise do uso e cobertura do solo (*Land Use and Land Cover – LULC*) na cidade da Matola, Moçambique, referente ao ano de 2025.

O estudo utiliza imagens de satélite Sentinel-2 e classificação supervisionada para identificar e quantificar as classes de cobertura do solo, fornecendo informação geoespacial relevante para o planeamento territorial e a gestão sustentável do território.

## 2. Objectivo
Mapear e analisar a distribuição espacial das classes de uso e cobertura do solo na cidade da Matola, em 2025.

## 3. Dados Utilizados
| Característica | Descrição |
|---|---|
| Satélite | Sentinel-2 |
| Período de referência | Julho de 2025 |
| Resolução espacial | 10 metros |
| Fontes de dados | Sentinel-2 e Humanitarian Data Exchange (HDX) |
| Sistema de coordenadas | WGS 84 / UTM Zona 36S (EPSG:32736) |

## 4. Metodologia
O processamento e a classificação foram realizados no QGIS, com o Semi-Automatic Classification Plugin (SCP) e o algoritmo de Máxima Verosimilhança (*Maximum Likelihood*).

Classes temáticas: vegetação aberta, infra-estruturas, vegetação densa, solo exposto e corpos de água.

Foram utilizados 30 polígonos de treino por classe (150 no total). A classificação foi avaliada com amostras de referência interpretadas em imagens do Google Earth.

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

## 6. Avaliação da Classificação
- **Exactidão global (*Overall Accuracy*):** 89,7%
- **Coeficiente Kappa:** 0,86

## 7. Ferramentas Utilizadas
- **QGIS:** processamento de dados geoespaciais
- **SCP:** classificação supervisionada
- **Python:** organização dos resultados e gráficos

## 8. Aplicações
- Análise da distribuição espacial da vegetação
- Identificação de áreas ocupadas por infra-estruturas
- Monitorização do uso e cobertura do solo
- Apoio ao planeamento e ordenamento territorial

## 9. Considerações Finais
O projecto demonstra a aplicação da Detecção Remota e dos Sistemas de Informação Geográfica na produção de informação temática sobre o território.

---
**Área de estudo:** Cidade da Matola, Moçambique

**Autora:** Atija Issa
```