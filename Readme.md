# Risco de Doença Cardíaca com Naive Bayes
 
Trabalho N2 de **Probabilidade e Estatística** (Computação). O projeto estima a probabilidade de um paciente ter doença cardíaca a partir de 8 dados clínicos, usando um classificador **Naive Bayes** treinado com o dataset público *Heart Failure Prediction*.
 
O sistema tem três partes: um modelo estatístico, uma API que o expõe e uma página web onde o usuário preenche os dados e vê o resultado e a explicação.
 
> **Aviso:** projeto acadêmico. O resultado é uma estimativa estatística e **não substitui avaliação médica**. A probabilidade retornada é a saída do modelo, não um risco clínico calibrado.
 
## Sumário
 
- [Visão geral](#visão-geral)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como rodar](#como-rodar)
- [O dataset](#o-dataset)
- [Variáveis usadas no modelo](#variáveis-usadas-no-modelo)
- [O modelo](#o-modelo)
- [API](#api)
- [Front-end](#front-end)
- [Testes e qualidade de código](#testes-e-qualidade-de-código)
- [Limitações](#limitações)
- [Equipe](#equipe)
- [Referências](#referências)
## Visão geral
 
```
┌──────────────────┐   POST /answer/    ┌──────────────────────────┐
│  View/index.html │ ─────────────────▶ │  FastAPI (back_n2/app.py) │
│  formulário web  │   POST /explain/   │                          │
│                  │ ◀───────────────── │  Pipeline scikit-learn   │
└──────────────────┘   JSON             │  (.joblib) + CategoricalNB│
                                        └──────────────────────────┘
```
 
1. O usuário preenche o formulário no navegador.
2. O front-end envia os dados para a API (`/answer/` para a previsão e `/explain/` para a explicação).
3. A API valida a entrada com Pydantic, monta um `DataFrame` e executa a Pipeline treinada, que já faz todo o pré-processamento.
4. O resultado volta como JSON e é exibido com as probabilidades de cada classe e o peso de cada variável na decisão.
## Estrutura do repositório
 
```
.
├── Model/
│   └── back_N2/                   # Back-end (Python, Poetry)
│       ├── back_n2/
│       │   ├── app.py             # Aplicação FastAPI, carga do modelo e rotas
│       │   ├── schemas.py         # Schemas Pydantic (entrada e saída)
│       │   └── artifacts/
│       │       ├── model_naive_bayes.joblib   # Pipeline treinada
│       │       ├── contrato.json              # Campos, categorias e exemplo
│       │       ├── metricas_teste.json        # Métricas e matriz de confusão
│       │       └── model_naive_bayes.json     # Metadados do treino
│       ├── tests/                 # Testes (pytest) e previsões de referência
│       ├── pyproject.toml         # Dependências e configuração das ferramentas
│       ├── poetry.lock
│       └── README.md              # Documentação detalhada do back-end
└── View/
    └── index.html                 # Front-end (HTML, CSS e JS em um único arquivo)
```
 
Mais detalhes do back-end estão em [`Model/back_N2/README.md`](Model/back_N2/README.md).
 
## Como rodar
 
**Pré-requisitos:** Python 3.12 ou superior e [Poetry](https://python-poetry.org/).
 
### 1. Back-end
 
```bash
git clone https://github.com/JoaopedroQR/trabalho_N2_computacao_probabilidade_estatistica.git
cd trabalho_N2_computacao_probabilidade_estatistica/Model/back_N2
 
poetry install
poetry run poe serve
```
 
O servidor sobe em `http://127.0.0.1:8000`. A documentação interativa (Swagger) fica em `http://127.0.0.1:8000/docs`.
 
### 2. Front-end
 
Com a API rodando, abra o arquivo `View/index.html` no navegador. Se preferir servir por HTTP:
 
```bash
cd View
python -m http.server 5500
# acesse http://127.0.0.1:5500
```
 
O front-end chama a API em `http://127.0.0.1:8000`. Para mudar o endereço, edite a constante `API_URL` no início do `<script>` de `index.html`. A API já libera CORS para qualquer origem.
 
## O dataset
 
[Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) (fedesoriano, Kaggle, 2021):
 
- **918 pacientes**, **11 variáveis clínicas** e uma variável alvo (`HeartDisease`: 1 = doença, 0 = normal).
- Resultado da fusão de cinco bases clássicas de cardiologia: Cleveland, Hungarian, Switzerland, Long Beach VA e Stalog.
- Licença Open Database License (ODbL).
- Problema de **classificação binária**: prever, a partir de exames simples, quem tem doença cardíaca. A ideia é apoiar a triagem e a detecção precoce, já que a doença cardíaca é uma das principais causas de morte no mundo.
## Variáveis usadas no modelo
 
A seleção progressiva (*forward selection*, validação cruzada de 3 partições, métrica F1) escolheu 8 das 11 variáveis.
 
| Variável | Descrição | Valores |
| --- | --- | --- |
| `ST_Slope` | Inclinação do segmento ST no pico do exercício | `Up`, `Flat`, `Down` |
| `ChestPainType` | Tipo de dor no peito | `TA` (angina típica), `ATA` (atípica), `NAP` (não anginosa), `ASY` (assintomático) |
| `ExerciseAngina` | Angina induzida por exercício | `Y`, `N` |
| `Sex` | Sexo registrado | `M`, `F` |
| `FastingBS` | Glicemia em jejum acima de 120 mg/dl | `1` (sim), `0` (não) |
| `RestingECG` | Eletrocardiograma em repouso | `Normal`, `ST` (anormalidade ST-T), `LVH` (hipertrofia ventricular) |
| `RestingBP` | Pressão arterial em repouso (mm Hg) | `0` a `300` (`0` = não medida) |
| `Cholesterol` | Colesterol sérico (mg/dl) | `0` a `1000` (`0` = não medido) |
 
**Ficaram de fora:** `Age`, `MaxHR` e `Oldpeak`. Isso não quer dizer que sejam irrelevantes para a doença, apenas que não melhoraram o F1 do modelo nesta busca.
 
## O modelo
 
- **Algoritmo:** `CategoricalNB` (scikit-learn), com `alpha=1.0` (suavização de Laplace).
- **Divisão dos dados:** 80% treino (734 pacientes) e 20% teste (184 pacientes), estratificada, com `random_state=42`.
- **Pré-processamento (dentro da Pipeline salva no `.joblib`):**
  - `Cholesterol` e `RestingBP`: o valor `0` é tratado como ausente, imputado pela mediana e depois dividido em até 5 faixas por quantis.
  - Variáveis categóricas: `OrdinalEncoder` com a ordem fixa do contrato (os códigos não representam intensidade).
### Como o Naive Bayes decide
 
O modelo guarda, para cada valor de cada variável, a probabilidade desse valor em cada classe. A decisão é uma soma em escala logarítmica:
 
```
log-odds = log(P(doença) / P(sem doença))  +  Σ contribuição de cada variável
```
 
Contribuição positiva empurra a previsão para "doença" e negativa para "sem doença". É isso que a rota `/explain/` devolve, e é a base do gráfico de pesos do front-end. O método assume que as variáveis são **condicionalmente independentes** dada a classe, o que simplifica a conta mas raramente é verdade na prática.
 
### Desempenho no conjunto de teste (184 pacientes)
 
| Métrica | Valor |
| --- | --- |
| Acurácia | 0,880 |
| Precisão | 0,885 |
| Recall | 0,902 |
| F1 | 0,893 |
 
Matriz de confusão (linhas = real, colunas = previsto):
 
|  | Previsto sem doença | Previsto com doença |
| --- | --- | --- |
| **Real sem doença** | 70 | 12 |
| **Real com doença** | 10 | 92 |
 
## API
 
### `POST /answer/`
 
Recebe os dados do paciente e retorna a previsão. Responde com `201 Created`. Valores fora dos aceitos, campos ausentes ou tipos errados retornam `422`.
 
**Requisição:**
 
```bash
curl -X POST http://127.0.0.1:8000/answer/ \
  -H "Content-Type: application/json" \
  -d '{
    "sTSlope": "Flat",
    "cholesterol": 217,
    "fastingBS": 1,
    "restingECG": "ST",
    "restingBP": 139,
    "sex": "M",
    "exerciseAngina": "Y",
    "chestPainType": "ATA"
  }'
```
 
| Campo | Tipo | Valores aceitos |
| --- | --- | --- |
| `sTSlope` | `str` | `Up`, `Flat`, `Down` |
| `cholesterol` | `int` | `0` a `1000` (`0` = não medido) |
| `fastingBS` | `int` | `0` ou `1` |
| `restingECG` | `str` | `Normal`, `ST`, `LVH` |
| `restingBP` | `int` | `0` a `300` (`0` = não medida) |
| `sex` | `str` | `M`, `F` |
| `exerciseAngina` | `str` | `N`, `Y` |
| `chestPainType` | `str` | `TA`, `ATA`, `NAP`, `ASY` |
 
**Resposta:**
 
```json
{
  "status": "Presença de Doença Cardíaca",
  "risk_level": "Alto Risco",
  "probability": 0.93
}
```
 
| Campo | Descrição |
| --- | --- |
| `status` | `"Presença de Doença Cardíaca"` ou `"Resultado Normal"` |
| `risk_level` | `"Alto Risco"` ou `"Baixo Risco"` |
| `probability` | Probabilidade da classe positiva (doença), arredondada em 2 casas |
 
### `POST /explain/`
 
Recebe o mesmo corpo de `/answer/` e mostra quanto cada variável empurrou a previsão, em log-odds.
 
```json
{
  "prior": 0.21,
  "contributions": {
    "sTSlope": 1.37,
    "chestPainType": -1.99,
    "exerciseAngina": -0.83
  }
}
```
 
(O exemplo está abreviado: a resposta real traz as 8 variáveis.) `prior` é o log-odds inicial, antes de olhar qualquer variável. A soma de `prior` com todas as contribuições é o log-odds final.
 
## Front-end
 
Página única (`View/index.html`), sem dependências externas:
 
- **Previsão:** formulário com explicações ("?") para cada pergunta, botão para preencher um exemplo, resultado com a probabilidade das duas classes e o motivo da decisão (via `/explain/`).
- **Entenda:** explica o dataset, o peso de cada variável no modelo e as variáveis que ficaram de fora.
- **Desempenho:** métricas e matriz de confusão do conjunto de teste.
- Histórico da sessão e alternância entre tema claro e escuro.
## Testes e qualidade de código
 
Dentro de `Model/back_N2`:
 
| Comando | O que faz |
| --- | --- |
| `poetry run poe lint` | Roda o `ruff check` |
| `poetry run poe format` | Aplica `ruff check --fix` e `ruff format` |
| `poetry run poe test` | Roda lint, pytest com cobertura e gera o relatório HTML em `htmlcov/` |
| `poetry run poe serve` | Inicia o servidor de desenvolvimento |
 
Os testes cobrem previsões de alto e baixo risco, valores zerados, entradas inválidas ou ausentes e a compatibilidade do schema com o `contrato.json`. Um teste também reenvia as 184 linhas de teste pela API e confere que as classes previstas são as mesmas calculadas no treino.
 
## Limitações
 
- Base pequena (918 pacientes), vinda da fusão de hospitais diferentes. Os resultados **não validam uso clínico**.
- O conjunto de teste já foi consultado em versões anteriores do projeto, então a avaliação é interna e exploratória.
- A seleção progressiva é gulosa e não garante o melhor subconjunto de variáveis.
- O Naive Bayes assume independência entre as variáveis dada a classe, o que simplifica o modelo mas não reflete a realidade clínica.
- O arquivo `.joblib` só é garantido com as **mesmas versões** de scikit-learn, pandas e numpy usadas no treino (fixadas no `pyproject.toml`).
## Equipe
 
- **Joao Pedro Queiroz** — modelo, API e documentação do back-end.
- **pablosantiago-ar** — front-end e rota `/explain/`.
## Referências
 
- Soriano, F. (2021). *Heart Failure Prediction Dataset*. Kaggle. <https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction>
- [Documentação do scikit-learn: Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html)
- [Documentação do FastAPI](https://fastapi.tiangolo.com/)
 