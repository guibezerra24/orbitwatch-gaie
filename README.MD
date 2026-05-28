# 🔥 OrbitWatch — Predição de Risco de Queimadas via Dados Satelitais

**Global Solution 2026 · FIAP · Generative AI for Engineering**

---

## 👥 Integrantes

| Nome | RM |
|------|----|
| GUilherme Rezende Bezerra | RM 98508 |
| Gustavo Brisqui | RM  97969|
| Matheus Brisqui | RM  97892|

---

## 📌 Contexto do Problema

O Brasil concentra uma das maiores incidências de queimadas do mundo. O sistema QUEIMADAS do INPE realiza varreduras com intervalos de até 12 horas — tempo suficiente para que um foco se expanda sem resposta. O OrbitWatch reduz esse gap ao classificar automaticamente focos de calor detectados pelo satélite VIIRS (NASA) em **alto ou baixo risco**, permitindo alertas mais ágeis para agricultores e defesa civil.

---

## 📡 Fonte dos Dados

- **API:** [NASA FIRMS — Fire Information for Resource Management System](https://firms.modaps.eosdis.nasa.gov/api/area/)
- **Satélite:** VIIRS S-NPP (Near Real-Time)
- **Cobertura:** Brasil (`-73.98,-33.75,-34.79,5.27`)
- **Período:** últimos 5 dias (janela máxima da API NRT)
- **Volume:** ~6.900 registros com 14 atributos por coleta

---

## 🔬 Metodologia

### 1. Definição do Problema
Classificação binária: dado um foco de calor detectado pelo satélite, ele representa **alto risco** (`frp ≥ percentil 75`) ou **baixo risco**?

### 2. Features Utilizadas

| Feature | Descrição |
|---------|-----------|
| `latitude` / `longitude` | Posição geográfica do foco |
| `bright_ti4` / `bright_ti5` | Temperatura de brilho nos canais infravermelhos (K) |
| `scan` / `track` | Tamanho do pixel do sensor |
| `acq_time` | Horário de aquisição da imagem |
| `day_of_year` | Dia do ano (sazonalidade) |
| `is_day` | Detecção diurna ou noturna |
| `confidence_num` | Confiança da detecção (baixa=0, nominal=1, alta=2) |

### 3. Pré-processamento
- Conversão de `acq_date` para `day_of_year`
- Encoding de variáveis categóricas (`daynight`, `confidence`)
- Criação do target binário via percentil 75 do FRP
- Remoção de nulos
- `StandardScaler` aplicado na Regressão Logística

### 4. Modelos Testados

| Modelo | Accuracy | AUC-ROC |
|--------|----------|---------|
| Random Forest | 85% | **0.9012** |
| Regressão Logística | 83% | 0.8793 |

### 5. Modelo Escolhido
**Random Forest** — melhor AUC-ROC (0.90), maior precisão e recall na classe de alto risco.

---

## 📊 Resultados

### Matriz de Confusão
![Confusion Matrix](confusion_matrix.png)

### SHAP — Interpretabilidade
![SHAP Summary](shap_summary.png)

**Variáveis mais influentes:**
- `bright_ti4` e `bright_ti5`: temperatura de brilho são os maiores preditores de risco — quanto maior a temperatura, maior a probabilidade de alto risco
- `scan`: pixels maiores indicam focos mais extensos
- `acq_time` e `is_day`: focos diurnos em horários de pico de temperatura tendem a ser mais intensos

---

## 🚀 Como Executar

### Pré-requisitos
```bash
pip install -r requirements.txt
```

### Rodar o Notebook
```bash
jupyter notebook notebook.ipynb
```
Execute todas as células em ordem.

### Rodar a Aplicação Gradio
A última célula do notebook sobe a interface automaticamente no navegador via `app.launch()`.

---
### Link da aplicação no ar
>link da aplcação: https://huggingface.co/spaces/Gui24/orbitwatch

## 📁 Estrutura do Repositório

```
orbitwatch-gaie/
├── notebook.ipynb          # Pipeline completo de ML
├── model_random_forest.pkl # Modelo treinado
├── scaler.pkl              # Scaler para Regressão Logística
├── confusion_matrix.png    # Matriz de confusão dos modelos
├── shap_summary.png        # Gráfico SHAP de interpretabilidade
├── requirements.txt        # Dependências do projeto
└── README.md               # Este arquivo
```

---

## 🔗 Conexão com a Indústria Espacial

O projeto consome diretamente dados do satélite **VIIRS S-NPP** da NASA em tempo quase real, transformando telemetria orbital em inteligência acionável na superfície. Demonstra como dados espaciais abertos podem ser usados para proteger vidas e territórios sem depender de infraestrutura proprietária.

**ODS conectado:** ODS 13 — Ação Climática · ODS 2 — Agricultura Sustentável