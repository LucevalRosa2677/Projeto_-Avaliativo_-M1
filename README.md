# Pipeline Preditivo de Churn — E-commerce (Setor de Varejo)

Projeto Avaliativo M1 — Ciência de Dados: ETL, Análise Exploratória, Feature Engineering e Machine Learning (KNN e Árvore de Decisão).

## Descrição do problema de negócio

Um aplicativo de vendas (e-commerce) precisa **prever quais clientes estão prestes a abandonar a plataforma** (`Churn = 1`) para que a área de retenção possa agir de forma proativa, oferecendo cupons de desconto **antes** que o cliente efetivamente cancele ou pare de comprar.

O dilema central de negócio que este projeto responde é:

> **O que custa mais caro para o aplicativo: dar um cupom de desconto para quem já ia continuar comprando normalmente (Falso Positivo), ou perder um cliente em definitivo sem tentar retê-lo (Falso Negativo)?**

Esse trade-off orientou tanto as escolhas técnicas do pipeline (ex: priorização de recall no tuning de hiperparâmetros) quanto o veredito final de qual modelo colocar em produção.

## Base de dados

https://drive.google.com/file/d/1Gcdv7zg4BDquToRBdRwIDksHicJPO0dd/view?usp=sharing

- Arquivo: `E Commerce Dataset.xlsx - E Comm (1).csv`
- 5.630 clientes, 20 colunas (variável alvo: `Churn`)
- Desbalanceamento forte: ~83,2% não-churn vs. ~16,8% churn

## Resumo executivo — principais insights da EDA

- **Sem linhas duplicadas**, porém com **categorias redundantes** em colunas de texto (ex: `"CC"`/`"Credit Card"`, `"COD"`/`"Cash on Delivery"`, `"Mobile"`/`"Mobile Phone"`, `"Phone"`/`"Mobile Phone"`), um clássico problema de "dados sujos" que foi padronizado antes da modelagem.
- **7 colunas com valores ausentes** (4–5,5% cada), todas assimétricas — o que direcionou a imputação predominantemente para a **mediana** (mais robusta a outliers), com exceção de `HourSpendOnApp`, cuja distribuição é aproximadamente simétrica e foi imputada pela **média**.
- **Forte desbalanceamento da variável alvo** (83%/17%), tratado com **SMOTE aplicado exclusivamente no conjunto de treino**, evitando vazamento de dados (*data leakage*).
- **Nenhuma variável isolada tem correlação forte com `Churn`** no mapa de calor de Pearson — o poder preditivo vem da combinação de múltiplas variáveis, o que reforça a importância da Feature Engineering e de modelos não-lineares.
- Criada a variável derivada **`cashback_por_pedido`** (`CashbackAmount / OrderCount`), que isola o benefício médio por pedido recebido pelo cliente.
- Outliers foram tratados de forma seletiva: colunas com poucos valores extremos isolados (< 2% da base) foram limitadas via *winsorização* (IQR); colunas com muitos "outliers" legítimos (ex: `OrderCount`, `CouponUsed`, `CashbackAmount`) foram mantidas intactas, por representarem comportamento real de clientes de alto engajamento — sinal valioso para prever churn.

## Modelagem e resultados

Foram testadas 4 configurações de cada algoritmo, comparando métricas de Treino vs. Teste para diagnosticar overfitting:

| Modelo | Configuração | Acurácia (Teste) | Recall Churn (Teste) | Precisão Churn (Teste) | F1 Churn (Teste) |
|---|---|---|---|---|---|
| KNN | K = 3 (melhor) | 89,6% | 96,3% | 62,5% | 0,758 |
| Árvore de Decisão | max_depth = None (melhor) | 95,5% | 91,1% | 83,6% | 0,872 |

- No **KNN**, `K=3` apresentou o menor gap treino-teste e o melhor F1 — à medida que `K` aumenta, a precisão cai ainda mais (o recall se mantém sempre alto, mas às custas de muitos Falsos Positivos).
- Na **Árvore**, profundidades rasas (3, 5, 7) **subajustaram** os dados (recall estagnado em ~0,68-0,69). Apenas com profundidade **ilimitada** o modelo capturou os padrões de churn de forma satisfatória, generalizando bem no teste (gap de apenas 4,5 p.p.) apesar de memorizar 100% do treino.

## Veredito final: qual modelo vai para produção?

Em um negócio de recorrência como e-commerce, um **Falso Negativo (perder o cliente sem agir)** tende a ser muito mais custoso do que um **Falso Positivo (dar um cupom para quem ficaria de qualquer forma)** — o primeiro implica perder todo o valor futuro do cliente (LTV) e arcar com o alto custo de aquisição de um substituto; o segundo tem custo pequeno, conhecido e limitado ao valor do cupom.

Ainda assim, recomenda-se colocar em produção a **Árvore de Decisão (`max_depth=None`)**, pois:

1. Já cobre **91,1%** dos clientes que realmente cancelariam (recall alto), perdendo apenas 10 clientes a mais que o KNN em 190 casos reais de churn.
2. Tem **melhor equilíbrio geral** (F1 = 0,872) e desperdiça menos de um terço dos cupons em comparação ao KNN (34 vs. 110 Falsos Positivos), preservando muito mais margem.
3. É **interpretável** — permite extrair regras de decisão explícitas, essenciais para o time de CRM/Retenção construir campanhas direcionadas.
4. É **muito mais eficiente e simples de operar em escala** (decisão em O(profundidade) por cliente, sem necessidade de manter um `StandardScaler` nem recalcular distâncias contra toda a base de treino a cada nova previsão).

**Ressalva:** se a área financeira confirmar que o LTV do cliente é dramaticamente superior ao custo do cupom, recomenda-se recalibrar o limiar de decisão (`predict_proba`) da própria Árvore para favorecer ainda mais o recall, em vez de trocar para o KNN.

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook churn_pipeline.ipynb
```

Todo o pipeline (EDA → limpeza → feature engineering → split/balanceamento/escalonamento → modelagem → avaliação de negócio) está documentado passo a passo, com justificativas textuais em células Markdown, no notebook `churn_pipeline.ipynb`.
