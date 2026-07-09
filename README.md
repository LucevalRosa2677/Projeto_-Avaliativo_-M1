# Pipeline Preditivo de Churn — E-commerce (Setor de Varejo)

Projeto Avaliativo M1 — Ciência de Dados: ETL, Análise Exploratória, Feature Engineering e Machine Learning (KNN e Árvore de Decisão).

## Descrição do problema de negócio

Um aplicativo de vendas (e-commerce) precisa **prever quais clientes estão prestes a abandonar a plataforma** (`Churn = 1`) para que a área de retenção possa agir de forma proativa, oferecendo cupons de desconto **antes** que o cliente efetivamente cancele ou pare de comprar.

O dilema central de negócio que este projeto responde é:

> **O que custa mais caro para o aplicativo: dar um cupom de desconto para quem já ia continuar comprando normalmente (Falso Positivo), ou perder um cliente em definitivo sem tentar retê-lo (Falso Negativo)?**

Esse trade-off orientará tanto as escolhas técnicas do pipeline (ex: priorização de recall no tuning de hiperparâmetros) quanto o veredito final de qual modelo colocar em produção.

## Base de dados

https://drive.google.com/file/d/1Gcdv7zg4BDquToRBdRwIDksHicJPO0dd/view?usp=sharing

- Arquivo: `E Commerce Dataset.xlsx - E Comm (1).csv`
- 5.630 clientes, 20 colunas (variável alvo: `Churn`)

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook churn_pipeline.ipynb
```

> Este README será atualizado ao longo do desenvolvimento, à medida que cada fase do pipeline (EDA → limpeza → feature engineering → split/balanceamento/escalonamento → modelagem → avaliação de negócio) for concluída.
