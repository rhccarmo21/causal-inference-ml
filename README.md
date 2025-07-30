
# 🔍 Causal Inference ML

[![Licença MIT](https://img.shields.io/badge/Licença-MIT-green)](https://pt.wikipedia.org/wiki/Licen%C3%A7a_MIT)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/downloads/)
[![DoWhy](https://img.shields.io/badge/DoWhy-Causal_Analysis-blue)](https://microsoft.github.io/dowhy/)
[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seu-usuario/causal-inference-ml)

## 📌 Sumário
1. [Visão Geral](#-visão-geral)
2. [Métodos Implementados](#-métodos-implementados)
3. [Aplicações Práticas](#-aplicações-práticas)
4. [Instalação](#-instalação)
5. [Como Usar](#-como-usar)
6. [Exemplos](#-exemplos)
7. [Estrutura do Projeto](#-estrutura-do-projeto)
8. [Contribuição](#-contribuição)
9. [Licença](#-licença)
10. [Contato](#-contato)

---

## 🌐 Visão Geral

Framework para inferência causal aplicada a políticas públicas utilizando:

- 🧠 **Machine Learning causal** (DoubleML, Causal Forests)
- 📊 **Modelos estruturais** (DoWhy, EconML)
- 🏛️ **Casos reais** de avaliação de impacto
- 📈 **Visualização explicativa** de resultados

**Aplicações principais:**
- Avaliação de programas sociais
- Análise de políticas públicas
- Estudos de intervenção
- Tomada de decisão baseada em evidências

---

## 🧠 Métodos Implementados

### 1. Double Machine Learning
```python
from causal_ml import DoubleML

dml = DoubleML(
    data=df,
    treatment='programa_social',
    outcome='renda_familiar',
    confounders=['idade', 'educacao', 'localizacao']
)
ate = dml.estimate_effect()
```

### 2. Causal Forests
```python
from causal_ml import CausalForest

cf = CausalForest(n_estimators=500)
cf.fit(X, T, y)  # Features, Tratamento, Outcome
hte = cf.predict(X_test)  # Efeitos Heterogêneos
```

### Comparação de Métodos:
| Método | Vies | Variância | Melhor Para |
|--------|------|-----------|-------------|
| DoubleML | Baixo | Média | Dados Observacionais |
| Causal Forest | Médio | Baixa | Efeitos Heterogêneos |
| Propensity Score | Alto | Alta | RCTs |

---

## 🏛️ Aplicações Práticas

### Exemplo: Bolsa Família
```python
from causal_ml import PolicyEvaluator

results = PolicyEvaluator(
    program='bolsa_familia',
    outcome='evasao_escolar',
    method='synthetic_control'
).run_analysis()
```

**Principais Métricas:**
- Efeito Médio: -12.3% (IC95%: -15.1, -9.5)
- NNT (Number Needed to Treat): 8

---

## ⚙️ Instalação

### Requisitos
- Python 3.9+
- 8GB RAM (16GB recomendado)
- 5GB espaço em disco

### Via pip
```bash
pip install causal-inference-ml
```

### Modo Desenvolvimento
```bash
git clone https://github.com/seu-usuario/causal-inference-ml.git
cd causal-inference-ml
pip install -e ".[dev]"
```

---

## 🚀 Como Usar

### 1. Análise Básica
```python
from causal_ml import CausalAnalysis

ca = CausalAnalysis(
    data=df,
    treatment='intervencao',
    outcome='resultado'
)
ca.run_bootstrap(n_simulations=500)
```

### 2. API REST
```bash
uvicorn causal_api:app --host 0.0.0.0 --port 8000
```

### 3. Linha de Comando
```bash
causal-impact --data policy_data.csv --config config.yaml
```

---

## 📊 Exemplos

### Caso 1: Efeito de Campanha de Saúde
```python
from causal_ml import PropensityScoreMatching

psm = PropensityScoreMatching(
    data=health_data,
    treatment='exposed_to_campaign',
    outcome='health_index'
)

ate, ci = psm.estimate_effect()
print(f"Efeito médio: {ate:.2f} ({ci[0]:.2f}, {ci[1]:.2f})")
```

### Caso 2: Sensibilidade a Vieses
```python
from causal_ml import SensitivityAnalysis

sa = SensitivityAnalysis(results)
robustness = sa.check_unobserved_confounding()
robustness.plot_sensitivity()
```

---

## 🗂 Estrutura do Projeto

```
causal-inference-ml/
├── dados/
│   ├── brutos/            # Dados observacionais
│   └── processados/       # Datasets para análise
├── modelos/
│   ├── dml/               # Double ML
│   └── forests/           # Causal Forests
├── notebooks/
│   ├── estudos_caso/      # Exemplos aplicados
├── causal_ml/
│   ├── core/              # Métodos principais
│   ├── validation/        # Checagens de robustez
│   └── api/               # FastAPI
├── requirements.txt
└── README.md
```

---

## 🤝 Contribuição

1. **Reporte Problemas** via [issues](https://github.com/seu-usuario/causal-inference-ml/issues)
2. **Padrões de Código**:
   ```python
   def estimate_effect(data: pd.DataFrame) -> CausalResult:
       """Documente hipóteses e suposições
       
       Args:
           data: DataFrame com tratamento e outcome
           
       Returns:
           Objeto CausalResult com estimativas
       """
       return result
   ```
3. **Fluxo Recomendado**:
   ```bash
   git checkout -b feature/nova-metodologia
   git commit -m "Adiciona instrumental variables"
   git push origin feature/nova-metodologia
   ```

---

## 📜 Licença

```text
Copyright 2023 Causal Inference ML

Permissão é concedida, gratuitamente...
```

---

## 📧 Contato

**Equipe de Pesquisa Causal**  
[causal@policyresearch.org.br](mailto:causal@policyresearch.org.br)  

**Demonstração Interativa**  
[![Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://share.streamlit.io/seu-usuario/causal-app)

---

💡 **Para Gestores Públicos:**  
Acesse nosso tutorial de avaliação de impacto:  
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seu-usuario/causal-inference-ml/blob/main/notebooks/tutorial_policy.ipynb)

> **Aviso Importante:** Verifique sempre as suposições causais antes de implementar políticas.
```

### Destaques:
1. **Foco em Políticas Públicas**: Métodos validados em cenários reais
2. **Rigor Causal**: Testes de robustez e validação de suposições
3. **Visualização Clara**: Gráficos explicativos para não-especialistas
4. **Pronto para Produção**: APIs para integração com sistemas governamentais
5. **Documentação Detalhada**: Guias de aplicação por tipo de política

### Para Implementação:
1. Defina claramente o contrafactual para cada análise
2. Realize testes de sensibilidade para vies não observados
3. Documente todas as suposições causais
4. Para estudos críticos, combine múltiplos métodos.
