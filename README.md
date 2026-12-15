# Testes de Hipóteses em Saúde: Segurança de Fármacos

Primeiro projeto final da disciplina **Estatística Aplicada à Computação**. Os relatórios foram escritos em **Jupyter Notebook** e reúnem todo o código, os resultados e as análises realizadas.

---

## Contexto

A empresa farmacêutica **GlobalXYZ** concluiu um ensaio clínico randomizado e, para promover transparência e reprodutibilidade, disponibilizou o conjunto de dados para uma organização sem fins lucrativos voltada à segurança de medicamentos. Essa organização tem especial interesse nas **reações adversas ao medicamento** e quer saber se elas, caso existam, ocorrem em proporções significativas.

O arquivo `drug_safety.csv` foi obtido a partir do conjunto `safety.rda`, disponível em [Hbiostat](https://hbiostat.org), cortesia do Department of Biostatistics da Vanderbilt University. Ele contém cinco eventos adversos (dor de cabeça, dor abdominal, dispepsia, infecção do trato respiratório superior e DPOC), além de dados demográficos, sinais vitais e medidas laboratoriais. A razão entre observações do medicamento e do placebo é de **2 para 1**.

Para este projeto, o conjunto de dados foi modificado para refletir a presença/ausência de eventos adversos (`adverse_effects`) e o número de eventos adversos por indivíduo (`num_effects`).

### Dicionário de dados

| Coluna | Descrição |
|---|---|
| `sex` | Gênero do indivíduo |
| `age` | Idade do indivíduo |
| `week` | Semana do teste do medicamento |
| `trx` | Grupo de tratamento (`Drug`) ou controle (`Placebo`) |
| `wbc` | Contagem de glóbulos brancos |
| `rbc` | Contagem de glóbulos vermelhos |
| `adverse_effects` | Presença de pelo menos um evento adverso |
| `num_effects` | Número de eventos adversos experimentados por um indivíduo |

---

## Objetivos

1. Determinar se a proporção de efeitos adversos difere significativamente entre os grupos `Drug` e `Placebo`, salvando o p-value em `two_sample_p_value`.
2. Descobrir se o número de efeitos adversos é independente dos grupos de tratamento e controle, salvando o p-value em `num_effects_p_value`.
3. Verificar se há diferença significativa entre as idades dos grupos `Drug` e `Placebo`, salvando o p-value em `age_group_effects_p_value`.

Em todos os testes foi adotado nível de significância **α = 0,05**.

---

## Resultados

### 1. Comparação da proporção de efeitos colaterais (Teste Z para duas proporções)

- **H0:** as proporções de efeitos colaterais são iguais nos grupos Drug e Placebo.
- **H1:** as proporções são diferentes.

| Métrica | Valor |
|---|---|
| Proporção de efeitos adversos (Drug) | 9,546% |
| Proporção de efeitos adversos (Placebo) | 9,524% |
| Diferença | ≈ 0,022 ponto percentual |
| Estatística Z | 0,0452 |
| `two_sample_p_value` | 0,96393 |

**Conclusão:** como o p-value (0,96393) é superior a 0,05, **não rejeitamos H0**. Embora o grupo Drug tenha apresentado proporção ligeiramente superior, a diferença é mínima e sem significância estatística. Não há evidências de que o tratamento esteja associado a alteração na proporção de efeitos colaterais: a ocorrência de efeitos adversos é semelhante entre Drug e Placebo.

### 2. Associação entre tratamento e número de efeitos adversos (Teste Qui-Quadrado)

- **H0:** o número de efeitos adversos é independente do grupo de tratamento.
- **H1:** existe associação entre o número de efeitos adversos e o grupo de tratamento.

| Métrica | Valor |
|---|---|
| Estatística Qui-Quadrado | 1,7996 |
| `num_effects_p_value` | 0,61501 |

**Conclusão:** como o p-value (0,61501) é superior a 0,05, **não rejeitamos H0**. As frequências observadas não diferem de forma expressiva das esperadas sob independência, ou seja, não há associação estatisticamente significativa entre o tratamento recebido e a ocorrência de efeitos adversos.

### 3. Distribuição de idade entre Drug e Placebo (Shapiro-Wilk e Mann-Whitney U)

Primeiro foi feita uma análise visual das idades por histograma, seguida do teste de normalidade de **Shapiro-Wilk**:

| Grupo | p-value (Shapiro-Wilk) |
|---|---|
| Drug | 2,117245e-38 |
| Placebo | 2,236349e-29 |

Ambos os grupos **não apresentam distribuição normal**. Por isso, foi aplicado o teste não paramétrico **U de Mann-Whitney**.

- **H0:** não há diferença entre as distribuições de idade dos grupos Drug e Placebo.
- **H1:** há diferença entre as distribuições de idade dos grupos.

| Métrica | Valor |
|---|---|
| `age_group_effects_p_value` | 0,25696 |

**Conclusão:** como o p-value (0,25696) é superior a 0,05, **não rejeitamos H0**. Os grupos têm distribuições de idade comparáveis, sem evidência de que a idade seja um fator de desequilíbrio entre eles.

---

## Conclusão geral

Em nenhum dos três testes foram encontradas diferenças estatisticamente significativas:

- A proporção de efeitos adversos é semelhante entre Drug e Placebo.
- O número de efeitos adversos é independente do grupo de tratamento.
- Os grupos são comparáveis quanto à idade, o que reforça a validade da comparação entre eles.

Com base nos dados analisados, não há evidências de que o medicamento aumente a ocorrência de reações adversas em relação ao placebo.

---

## Estrutura do repositório

```
.
├── drug_safety.csv      # Conjunto de dados
├── notebook.ipynb       # Código, resultados e análises
└── README.md
```

> Ajuste os nomes dos arquivos conforme a estrutura real do seu repositório.

## Tecnologias

- Python
- Jupyter Notebook
- pandas, NumPy, SciPy, statsmodels, matplotlib/seaborn

## Como executar

```bash
git clone <url-do-repositorio>
cd <nome-do-repositorio>
pip install pandas numpy scipy statsmodels matplotlib seaborn jupyter
jupyter notebook
```

Em seguida, abra o notebook e execute as células em ordem.

## Fonte dos dados

Conjunto `safety.rda`, disponível em Hbiostat, cortesia do Department of Biostatistics da Vanderbilt University. Modificado para fins didáticos.
