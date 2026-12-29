# Teste A/B: Retenção e Engajamento no Jogo Cookie Cats

## Sobre o projeto

Este projeto analisa um experimento A/B realizado no jogo mobile **Cookie Cats**, desenvolvido pela Tactile Entertainment. O objetivo é investigar se alterar a posição do primeiro bloqueio (*gate*) do nível 30 para o nível 40 influencia a retenção e o engajamento dos jogadores.

O estudo utiliza dados de 90.189 jogadores, comparando dois grupos:

- `gate_30`: primeiro bloqueio no nível 30 (grupo de controle).
- `gate_40`: primeiro bloqueio no nível 40 (grupo experimental).

A análise busca responder: **adiar o primeiro bloqueio contribui para aumentar a retenção e o engajamento dos jogadores?**

## Objetivos

- Comparar a retenção dos jogadores no primeiro e no sétimo dia após a instalação.
- Investigar diferenças no número de rodadas jogadas.
- Avaliar a significância estatística e a relevância prática dos resultados.
- Elaborar recomendações com base nas evidências encontradas.

## Tecnologias utilizadas

- Python
- Pandas e NumPy
- Matplotlib e Seaborn
- SciPy
- Jupyter Notebook

## Base de dados

A base contém 90.189 registros e cinco variáveis:

| Variável | Descrição |
|---|---|
| `userid` | Identificador único do jogador. |
| `version` | Grupo experimental (`gate_30` ou `gate_40`). |
| `sum_gamerounds` | Número de rodadas jogadas nos primeiros 14 dias. |
| `retention_1` | Indica se o jogador retornou no primeiro dia. |
| `retention_7` | Indica se o jogador retornou no sétimo dia. |

**Fonte:** [Mobile Games A/B Testing – Cookie Cats (Kaggle)](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing).

## Etapas da análise

1. **Preparação dos dados:** carregamento da base, compreensão das variáveis e verificação da qualidade dos dados.
2. **Análise exploratória:** distribuição dos jogadores entre os grupos, comportamento de engajamento e identificação de padrões e valores extremos.
3. **Análise experimental:** comparação das taxas de retenção D1 e D7 e do número de rodadas jogadas.
4. **Testes estatísticos:** aplicação do teste Qui-Quadrado para retenção e do teste de Mann-Whitney para engajamento.
5. **Interpretação:** avaliação dos valores-p, intervalos de confiança e tamanhos de efeito para apoiar as conclusões.

## Resultados

### Retenção de jogadores

| Indicador | gate_30 | gate_40 | Diferença |
|---|---:|---:|---:|
| Retenção D1 | 44,82% | 44,23% | +0,59 p.p. |
| Retenção D7 | 19,02% | 18,20% | +0,82 p.p. |

**Retenção no primeiro dia (D1)**

- Valor-p: 0,075505.
- Não foi identificada diferença estatisticamente significativa entre os grupos, considerando o nível de significância de 5%.

**Retenção no sétimo dia (D7)**

- Valor-p: 0,001601.
- Foi identificada diferença estatisticamente significativa, com resultado favorável ao grupo `gate_30`.
- O tamanho de efeito (V de Cramér = 0,0105) indica uma diferença de magnitude muito pequena.

### Engajamento dos jogadores

A comparação do número de rodadas jogadas foi realizada pelo teste não paramétrico de Mann-Whitney, considerando a distribuição assimétrica da variável.

| Indicador | gate_30 | gate_40 |
|---|---:|---:|
| Mediana de rodadas | 17 | 16 |

- Valor-p: 0,050209.
- Diferença entre medianas: 1 rodada.
- Rank-biserial: 0,0075.

O resultado não atingiu significância estatística ao nível de 5%, embora esteja próximo desse limite. O tamanho de efeito indica uma diferença muito pequena entre os grupos.

## Visualizações dos dados

### Distribuição da quantidade de rodadas por jogador considerando outliers

![Boxplot do número de rodadas](imgs/boxplot_rodadas.png)

### Distribuição de rodadas jogadas até o percentil 99

![Distribuição de rodadas até o percentil 99](imgs/distribuicao_rodadas_ate_percentil_99.png)

### Comparação das taxas de retenção

![Comparação da retenção por versão](imgs/comparacao_retencao_versao.png)


## Conclusões e recomendações

Os resultados não apresentam evidências de que mover o primeiro bloqueio do nível 30 para o nível 40 proporcione melhorias na retenção ou no engajamento dos jogadores.

A retenção no sétimo dia foi estatisticamente maior no grupo `gate_30`, embora a magnitude da diferença tenha sido pequena. Para a retenção no primeiro dia e o número de rodadas jogadas, não foram encontradas diferenças estatisticamente significativas.

Diante dos resultados, **os dados não sustentam a mudança do primeiro bloqueio para o nível 40**. A versão com o bloqueio no nível 30 apresentou desempenho ligeiramente superior na retenção de longo prazo.

## Limitações da análise

- A análise considera apenas as métricas disponíveis na base, sem informações sobre compras, receita ou desinstalações.
- A variável `sum_gamerounds` representa o número de rodadas jogadas, não o nível efetivamente alcançado pelo jogador.
- A distribuição do número de rodadas apresenta valores extremos. Eles foram mantidos na análise; o percentil 99 foi utilizado como referência em visualizações específicas.
- A diferença estatística observada na retenção D7 apresenta tamanho de efeito muito pequeno, portanto sua relevância prática deve ser interpretada com cautela.

## Como reproduzir o projeto

1. Clone este repositório:

   ```bash
   git clone https://github.com/YumiiOnoue/teste_ab_game.git
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd teste_ab_game
   ```

3. Instale as bibliotecas necessárias:

   ```bash
   pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
   ```

4. Abra o notebook:

   ```bash
   jupyter notebook notebooks/testeAB_game.ipynb
   ```

5. Execute as células em sequência. A base de dados utilizada está disponível na pasta `data/`.

## Estrutura do projeto

```text
teste_ab_game/
│
├── data/
│   └── cookie_cats.csv
│
├── imgs/
│   ├── boxplot_rodadas.png
│   ├── comparacao_retencao_versao.png
│   └── distribuicao_rodadas_ate_percentil_99.png
│
├── notebooks/
│   └── testeAB_game.ipynb
│
├── .gitignore
├── LICENSE
└── README.md
```