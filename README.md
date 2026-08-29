# Agrupamento de Músicas do Spotify com K-means

> **Aplicação de aprendizado não supervisionado para identificação e interpretação de padrões em características musicais.**

## Sobre o projeto

Este projeto aplica técnicas de **aprendizado não supervisionado** para identificar padrões e agrupar músicas do Spotify de acordo com suas características musicais.

O processo foi desenvolvido com o algoritmo **K-means**, utilizando nove variáveis numéricas relacionadas às características das músicas. Após a formação dos grupos, os clusters foram analisados com base em seus perfis musicais e na distribuição dos gêneros presentes no conjunto de dados.

O projeto foi desenvolvido em um notebook interativo, contemplando desde a exploração e o tratamento dos dados até a interpretação dos clusters e a exportação do dataset final.

---

## Objetivos

- Explorar e avaliar a qualidade dos dados;
- Tratar registros duplicados;
- Integrar os datasets de características musicais e gêneros;
- Selecionar as variáveis utilizadas no agrupamento;
- Padronizar as características numéricas;
- Avaliar diferentes valores de `K` com a Curva do Cotovelo e o Coeficiente de Silhueta;
- Utilizar o Diagrama de Silhueta para avaliar visualmente a configuração selecionada;
- Aplicar o algoritmo K-means;
- Analisar a distribuição dos registros entre os clusters;
- Comparar as características musicais médias dos grupos;
- Investigar os gêneros mais representativos em cada cluster;
- Interpretar os perfis encontrados;
- Exportar o resultado final com a classificação das músicas.

---

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## Estrutura dos dados

O projeto utiliza dois datasets complementares:

### `musicas_spotify_features.csv`

Contém as características musicais das faixas:

- `track_id`
- `explicit`
- `danceability`
- `energy`
- `loudness`
- `speechiness`
- `acousticness`
- `instrumentalness`
- `liveness`
- `valence`
- `tempo`

### `musicas_spotify_track-genre.csv`

Contém:

- `track_id`
- `track_genre`

Os datasets foram integrados por meio da coluna `track_id`.

---

## Variáveis utilizadas no agrupamento

Foram selecionadas nove características numéricas:

```text
danceability
energy
loudness
speechiness
acousticness
instrumentalness
liveness
valence
tempo
```

As variáveis `track_id` e `track_genre` não foram utilizadas como entrada do algoritmo K-means.

Antes do agrupamento, os dados foram padronizados com o `StandardScaler`, garantindo que variáveis com escalas diferentes não exercessem influência desproporcional no cálculo das distâncias.

---

## Metodologia

O fluxo principal do projeto foi:

```text
Carregamento dos dados
        ↓
Exploração inicial
        ↓
Verificação da qualidade
        ↓
Tratamento de registros duplicados
        ↓
Integração dos datasets
        ↓
Seleção das variáveis
        ↓
Padronização dos dados
        ↓
Avaliação de diferentes valores de K
        ↓
Curva do Cotovelo
        ↓
Coeficiente de Silhueta
        ↓
Diagrama de Silhueta
        ↓
Definição de K = 8
        ↓
Aplicação do K-means
        ↓
Análise dos clusters
        ↓
Análise dos gêneros
        ↓
Interpretação dos perfis
        ↓
Exportação do resultado final
```

---

## Definição do número de clusters

Foram avaliados valores de `K` entre 2 e 10.

A análise combinou:

- **Curva do Cotovelo**, baseada na inércia;
- **Coeficiente de Silhueta**, utilizado para avaliar a qualidade da separação entre os grupos;
- **Diagrama de Silhueta**, utilizado para avaliar visualmente a distribuição dos coeficientes de silhueta na configuração selecionada.

### Resultados

| Número de Clusters | Inércia | Coeficiente de Silhueta |
|---:|---:|---:|
| 2 | 803.309,12 | 0,2641 |
| 3 | 713.498,32 | 0,1624 |
| 4 | 644.437,43 | 0,1703 |
| 5 | 581.818,24 | 0,1787 |
| 6 | 531.886,04 | 0,1892 |
| 7 | 482.661,49 | 0,1944 |
| **8** | **454.963,97** | **0,1961** |
| 9 | 429.611,62 | 0,1809 |
| 10 | 412.108,63 | 0,1687 |

Embora o maior Coeficiente de Silhueta tenha sido obtido para `K = 2`, essa configuração representa uma segmentação bastante ampla do conjunto de dados.

Entre as alternativas com maior número de grupos, `K = 8` apresentou o maior Coeficiente de Silhueta. Além disso, a partir desse ponto, os ganhos adicionais na redução da inércia tornam-se menores e o Coeficiente de Silhueta diminui para `K = 9` e `K = 10`.

Por esse motivo, foi selecionada a configuração:

```text
K = 8 clusters
```

---

## Perfis interpretativos dos clusters

A análise das características musicais e dos gêneros mais representativos permitiu definir os seguintes perfis interpretativos:

| Cluster | Perfil interpretativo |
|---:|---|
| 0 | Perfil acústico e diversificado |
| 1 | Perfil de alta intensidade sonora |
| 2 | Perfil instrumental e acústico |
| 3 | Perfil de conteúdo falado e comédia |
| 4 | Perfil enérgico com gêneros brasileiros |
| 5 | Perfil de andamento acelerado e dançante |
| 6 | Perfil eletrônico de andamento acelerado |
| 7 | Perfil de alto andamento e intensidade |

Os nomes possuem caráter **interpretativo e descritivo**, representando os padrões identificados a partir das características presentes nos dados.

Um dos resultados mais evidentes foi observado no **Cluster 3**, no qual o gênero `comedy` representa aproximadamente **85%** dos registros.

---

## Resultado final

O projeto gerou o arquivo:

```text
spotify_clusters_resultado.csv
```

O dataset final possui:

- **113.550 registros**
- **13 colunas**
- Uma coluna adicional chamada `cluster`, indicando o grupo atribuído a cada música pelo algoritmo K-means.

---

## Estrutura recomendada do repositório

```text
spotify-kmeans-clustering/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── musicas_spotify_features.csv
│   └── musicas_spotify_track-genre.csv
│
├── notebooks/
│   └── spotify_kmeans_clustering.ipynb
│
└── results/
    └── spotify_clusters_resultado.csv
```

---

## Como executar o projeto

### 1. Clone o repositório

```bash
git clone <URL_DO_REPOSITORIO>
```

### 2. Acesse a pasta do projeto

```bash
cd spotify-kmeans-clustering
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Execute o notebook

Abra o arquivo localizado em:

```text
notebooks/spotify_kmeans_clustering.ipynb
```

Os datasets devem estar disponíveis na pasta `data/`. Caso necessário, ajuste os caminhos de leitura no notebook.

---

## Possibilidades para trabalhos futuros

- Aplicação de técnicas de redução de dimensionalidade, como PCA;
- Criação de visualizações bidimensionais dos clusters;
- Comparação com outros algoritmos de agrupamento, como DBSCAN e agrupamento hierárquico;
- Análise mais aprofundada da relação entre os clusters e os gêneros musicais;
- Desenvolvimento de um sistema de recomendação baseado nos perfis identificados.

---

## Autor

**Elisio Malaco Martins Neto**

Engenheiro Químico | Ciência de Dados | Inteligência Artificial
