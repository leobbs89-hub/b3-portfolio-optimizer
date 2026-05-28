# 📈 Otimização de Portfólio de Ações da B3

Projeto de construção e otimização de portfólio de ações brasileiras (B3) utilizando **clusterização K-Means** para seleção de ativos representativos e **otimização multiobjetivo SMS-EMOA** para encontrar a fronteira de Pareto risco-retorno.

---

## 🧠 Metodologia

O pipeline segue as seguintes etapas:

```
Universo de Ações (B3)
        ↓
Coleta de Dados Históricos (yfinance)
        ↓
Cálculo de Retorno Médio e Variância
        ↓
Clusterização K-Means
(seleção do k ótimo via Davies-Bouldin Score)
        ↓
Seleção do Ativo Representativo por Cluster
(mais próximo ao centroide)
        ↓
Otimização Multiobjetivo (SMS-EMOA)
(Fronteira de Pareto: minimizar risco / maximizar retorno)
        ↓
Portfólio com Maior Índice de Sharpe
        ↓
Backtest vs. IBOVESPA (2024)
```

---

## 📁 Estrutura do Repositório

```
portfolio-otimizacao-b3/
│
├── notebook.ipynb        # Notebook principal com toda a análise
├── requirements.txt      # Dependências do projeto
├── .gitignore            # Arquivos ignorados pelo Git
└── README.md             # Este arquivo
```

---

## 🚀 Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/portfolio-otimizacao-b3.git
cd portfolio-otimizacao-b3
```

### 2. Crie um ambiente virtual (recomendado)

```bash
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Execute o notebook

```bash
jupyter notebook notebook.ipynb
```

---

## 📦 Dependências Principais

| Biblioteca   | Finalidade                                      |
|--------------|-------------------------------------------------|
| `yfinance`   | Download de dados históricos de ações           |
| `pandas`     | Manipulação de dados tabulares                  |
| `numpy`      | Computação numérica                             |
| `scikit-learn` | Clusterização K-Means e métricas             |
| `pymoo`      | Otimização multiobjetivo (SMS-EMOA)             |
| `cvxpy`      | Otimização convexa (suporte)                    |
| `matplotlib` | Visualização dos resultados                     |

---

## 📊 Resultados

O notebook gera as seguintes visualizações:

- **Davies-Bouldin Score** por número de clusters → determina o `k` ótimo
- **Scatter plot** dos clusters de ações (retorno médio × variância)
- **Fronteira de Pareto** (volatilidade × retorno esperado) com o portfólio de maior Sharpe destacado
- **Comparativo de retorno acumulado** do portfólio selecionado vs. IBOVESPA (2024)

---

## ⚙️ Parâmetros Configuráveis

No notebook, os seguintes parâmetros podem ser ajustados:

| Parâmetro        | Descrição                                  | Padrão       |
|------------------|--------------------------------------------|--------------|
| `start_date`     | Início do período de treinamento           | `2023-01-01` |
| `end_date`       | Fim do período de treinamento              | `2023-12-31` |
| `cluster_range`  | Intervalo de clusters testados             | `range(2,25)`|
| `selic`          | Taxa Selic anual usada como risk-free rate | `0.1304`     |
| `tickers`        | Lista de ativos do universo de ações       | ~280 da B3   |

---

## 📌 Observações

- Os dados são baixados diretamente via `yfinance`. Ativos com valores ausentes (NaN) são removidos automaticamente do universo.
- A taxa livre de risco utilizada é a **Selic média de 2023** convertida para base diária.
- O algoritmo **SMS-EMOA** é uma variante do NSGA-II focada em maximizar o hipervolume da fronteira de Pareto.
- O backtest é realizado com dados de **2024**, fora do período de treinamento.

---

## 📄 Licença

Este projeto está sob a licença MIT. Consulte o arquivo `LICENSE` para mais detalhes.
