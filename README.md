# Predição de nível de obesidade

Tech Challenge da Fase 4 da pós-graduação em Data Analytics da FIAP (POSTECH), feito em grupo.

O projeto classifica o nível de obesidade em sete categorias, a partir de hábitos e medidas da pessoa, e oferece um aplicativo em Streamlit com predição e painel de análise.

## Resultado

O notebook `obesity_ml_corrigido.ipynb` separa as linhas originais das sintéticas e testa só com dados originais:

| Modelo | Validação cruzada | Teste |
|---|---:|---:|
| XGBoost | 98,6% | 100,0% |
| **LightGBM (escolhido)** | 98,3% | 97,2% |
| Random Forest | 98,6% | 93,5% |
| Regressão logística | 90,5% | 83,2% |
| SVM | 93,3% | 73,8% |

## Como ler esses números

- **O IMC quase responde à pergunta:** as categorias são definidas a partir de peso e altura, que o modelo recebe. A acurácia alta é esperada.
- **Dados sintéticos:** cerca de 75% das 2.111 linhas parecem geradas artificialmente. Parte delas pode ter sido criada a partir de linhas do teste.
- **Teste pequeno:** são 107 pessoas, e algumas categorias têm só uma ou duas.

## Estrutura

```text
app.py                       aplicativo em Streamlit
obesity_ml_corrigido.ipynb   treino, comparação e diagnóstico
Obesity.csv                  base pública usada no projeto
model/                       modelo e objetos usados pelo aplicativo
```

## Como executar

```bash
pip install -r requirements.txt
streamlit run app.py
```

Este é um estudo acadêmico e não substitui avaliação médica.

## Autoria

Trabalho em grupo de Isabella Rodrigues Sandes, Matheus de Oliveira, Tiago Rodrigues de Oliveira e Wesley Alexsander Lopes da Silva. O repositório do grupo é [mtshto/TechChallenge-Fase4](https://github.com/mtshto/TechChallenge-Fase4).
