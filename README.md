# MVP — Análise Exploratória e Pré-processamento (NPI-40)

Análise exploratória e pré-processamento de respostas ao **Narcissistic Personality Inventory (NPI-40)**, o instrumento de autorrelato mais utilizado para medir o **narcisismo subclínico (traço)** — aqui sob a ótica **DSM / comportamental**, não psicanalítica. O trabalho termina na preparação dos dados: não há treino nem comparação de modelos.

> O NPI mede a expressão **grandiosa e normal** do traço e **não serve para diagnóstico** de Transtorno de Personalidade Narcisista.

## Problema e unidade de observação

Cada linha representa **uma pessoa** que respondeu ao questionário online uma única vez: 40 itens de escolha forçada (`Q1`–`Q40`), sexo (`gender`), idade (`age`), tempo de resposta (`elapse`) e o escore total (`score`). O objetivo é **descritivo**: diagnosticar a qualidade da base, descrever distribuições e relações relevantes, e deixar os dados limpos e documentados.

## Hipóteses

- **H1 (idade):** o escore de narcisismo associa-se **negativamente** à idade (mais alto em adultos jovens).
- **H2 (sexo):** homens apresentam, em média, **escore total mais alto** que mulheres.

Ambas são tratadas de forma exploratória — associações, sem inferência causal.

## Estrutura do notebook

1. **Escolha dos dados e definição do problema** — problema, hipóteses, objetivo analítico, fonte e dicionário das variáveis.
2. **Análise exploratória** — dimensões, tipos, ausências, duplicidades, inconsistências, valores extremos, distribuições e relações (com interpretação após cada figura).
3. **Pré-processamento e decisões (D1–D3)** — ausências disfarçadas de `0`, idades implausíveis (com **comparação efetiva** entre regras de limpeza) e tempo de resposta; mais separação treino/teste e prevenção de vazamento.
4. **Conclusão** — retomada de H1 e H2, limitações, próximos passos, referências e declaração de uso de IA.
5. **Checklist de entrega.**

## Arquivos

- [`MVP_NPI.ipynb`](MVP_NPI.ipynb) — notebook completo e executado.
- [`MVP_NPI.pdf`](MVP_NPI.pdf) — versão em PDF do notebook executado.

## Como reproduzir

Abra `MVP_NPI.ipynb` no Google Colab e rode **Ambiente de execução → Executar tudo**. Os dados são lidos de uma **URL pública** (espelho do OpenPsychometrics no GitHub), sem upload, contas ou credenciais. Uma semente aleatória (`RANDOM_STATE = 42`) garante reprodutibilidade.

## Dados

Open Source Psychometrics Project — *Narcissistic Personality Inventory responses* (2012). Espelho usado: <https://github.com/haghish/openpsychometrics> (pasta `NPI`). Respostas anônimas, disponibilizadas para fins de ensino e pesquisa. Amostra online autosselecionada — **não representativa** da população geral.

## Dependências

Python, `pandas`, `numpy`, `matplotlib`, `scikit-learn`, `scipy` (versões fixadas na seção de *setup* do notebook).

## Referências

- Raskin, R., & Terry, H. (1988). *A principal-components analysis of the NPI.* JPSP, 54(5), 890–902.
- Ackerman, R. A. et al. (2011). *What does the NPI really measure?* Assessment, 18(1), 67–87.
- Grijalva, E. et al. (2015). *Gender differences in narcissism: a meta-analytic review.* Psychological Bulletin, 141(2), 261–310.
- Weidmann, R. et al. (2023). *Age and gender differences in narcissism.* JPSP, 124(6), 1277–1298.
- American Psychiatric Association (2013/2022). *DSM-5 / DSM-5-TR.*
