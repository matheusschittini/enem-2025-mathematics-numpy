# Análise exploratória do desempenho em Matemática no ENEM 2025

Projeto de análise exploratória de dados desenvolvido em Python para investigar o desempenho em Matemática no Exame Nacional do Ensino Médio (ENEM) 2025, utilizando NumPy e microdados oficiais do INEP.

## Motivação

O projeto foi desenvolvido com o objetivo de consolidar conhecimentos em NumPy por meio de sua aplicação em uma base de dados real, conciliando meus interesses em Matemática, Educação, Estatística e Ciência de Dados.

## Objetivos

- Aplicar conceitos fundamentais de NumPy na análise de dados.
- Investigar a distribuição das notas de Matemática.
- Comparar o desempenho entre unidades federativas e municípios de aplicação da prova.
- Analisar diferenças de desempenho por dependência administrativa da escola.
- Comparar o desempenho entre escolas urbanas e rurais.

## Metodologia

A análise utiliza os microdados oficiais do ENEM 2025, disponibilizados pelo INEP. O arquivo de resultados utilizado contém 4.810.772 registros e 70 variáveis.

Foram realizadas etapas de seleção de variáveis, tratamento de valores ausentes, filtragem e agregação dos dados, utilizando Python e NumPy.

Após a remoção dos valores ausentes, foram consideradas 3.260.336 notas válidas de Matemática, definidas como aquelas que apresentam um valor numérico não ausente na variável `NU_NOTA_MT`.

## Tecnologias utilizadas

- Python
- NumPy
- Google Colab

## Resultados

As notas de Matemática apresentaram média de 519,98 pontos, mediana de 500,00 pontos e desvio padrão de 127,64 pontos.

Aproximadamente 53,96% das notas válidas concentraram-se entre 400 e 600 pontos.

As análises por características escolares consideraram 1.292.603 registros com informações disponíveis. A análise municipal contemplou 1.805 municípios de aplicação da prova, identificados por seus respectivos códigos.

Foram observadas diferenças de desempenho entre categorias geográficas e escolares.

Os resultados possuem caráter descritivo e não devem ser interpretados como evidência de relações causais. As análises geográficas consideram o local de aplicação da prova, não necessariamente o local de residência ou escolarização dos participantes.

## Acesso ao projeto

[Visualizar notebook](analise_enem_2025_matematica.ipynb)

## Como executar

1. Baixe os microdados oficiais do ENEM 2025 no portal do INEP.
2. Localize o arquivo `RESULTADOS_2025.csv`.
3. Abra o notebook no Google Colab.
4. Armazene a base de dados no Google Drive e ajuste a variável `results_path` conforme a localização do arquivo.
5. Execute as células em ordem.

A base de dados original não está incluída neste repositório devido ao seu tamanho.

## Referência

Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP). Microdados do ENEM 2025.

[Acessar portal de microdados do INEP](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados)
