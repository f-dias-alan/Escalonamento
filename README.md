# Prática 1: Escalonamento de processos

Matrícula: 20241094040036 · código de conferência: FCD9 · quantum do RR: 3 · nice: 9

## Carga

| Processo | Chegada | Duração | Prioridade |
|---|---|---|---|
| P1 | 0 | 4 | 3 |
| P2 | 2 | 5 | 4 |
| P3 | 3 | 5 | 3 |
| P4 | 5 | 6 | 4 |
| P5 | 5 | 7 | 2 |

## Gantt (código corrigido)

Formato: `instante [processo] instante`.

```
FCFS, SJF, SRTF: 0 [P1] 4 [P2] 9 [P3] 14 [P4] 20 [P5] 27
RR (q=3):        0 [P1] 3 [P2] 6 [P3] 9 [P1] 10 [P4] 13 [P5] 16 [P2] 18 [P3] 20 [P4] 23 [P5] 27
PRIO:            0 [P1] 4 [P3] 5 [P5] 12 [P3] 16 [P2] 21 [P4] 27
```

## Métricas (retorno / espera / resposta)

| Processo | FCFS, SJF, SRTF | RR | PRIO |
|---|---|---|---|
| P1 | 4 / 0 / 0 | 10 / 6 / 0 | 4 / 0 / 0 |
| P2 | 7 / 2 / 2 | 16 / 11 / 1 | 19 / 14 / 14 |
| P3 | 11 / 6 / 6 | 17 / 12 / 3 | 13 / 8 / 1 |
| P4 | 15 / 9 / 9 | 18 / 12 / 5 | 22 / 16 / 16 |
| P5 | 22 / 15 / 15 | 22 / 15 / 8 | 7 / 0 / 0 |
| **Média** | **11,8 / 6,4 / 6,4** | **16,6 / 11,2 / 3,4** | **13,0 / 7,6 / 6,2** |
| **Trocas de contexto** | **4** | **9** | **5** |

## Defeitos encontrados e corrigidos


### 1. Quantum do RR não reiniciava (linha 151)

Antes: `cur = retira(escolhe(a, p));`

Depois: a mesma linha, seguida de `fatia = 0;`

Conceito: no Round Robin, cada vez que um processo recebe a CPU ele tem direito a um quantum inteiro.

| RR | Antes | Depois |
|---|---|---|
| Início do Gantt | `0 [P1] 3 [P2] 4 [P3] 5 [P1] 6` | `0 [P1] 3 [P2] 6 [P3] 9 [P1] 10` |
| Trocas de contexto | 23 | 9 |

### 2. Espera calculada como resposta (linha 120)

Antes: `return p->inicio - p->chegada;`

Depois: `return retorno(p) - p->duracao;`

Conceito: espera é todo o tempo na fila de prontos, inclusive após uma preempção. Resposta é só o tempo até a primeira execução.

Prova na prioridade: a espera de P3 passou de 1 para 8 (1 antes de começar e 7 enquanto P5 executava). A média passou de 6,20 para 7,60.

## Comparação entre o programa original e o corrigido

| Algoritmo | Processo / métrica | Original | Corrigido |
|---|---|---|---|
| RR | trocas de contexto | 23 | 9 |
| RR | retorno médio | 16,80 | 16,60 |
| RR | resposta média | 1,40 | 3,40 |
| RR | espera média | 1,40 | 11,20 |
| PRIO | espera de P3 | 1 | 8 |
| PRIO | espera média | 6,20 | 7,60 |

## Perguntas do relatório

**1. Menor espera e menor resposta médias.** A menor espera foi 6,4, empate entre FCFS, SJF e SRTF. A menor resposta foi 3,4, do RR. O RR coloca cada processo na CPU cedo, mas os interrompe, e eles voltam a esperar na fila.

**2. Processo mais prejudicado no FCFS.** P5: espera 15 e retorno 22. No SJF não melhorou, pois é o mais longo (7) e fica por último. No RR a primeira execução vem antes (resposta 8 em vez de 15), mas espera e retorno continuam 15 e 22.

**3. Preempção no SRTF.** Não houve. Em cada chegada, o processo em execução tinha tempo restante menor que o dos recém-chegados: em t=2, P1 tinha 2 contra 5 de P2; em t=3, 1 contra 5 de P3; em t=5, P2 tinha 4 contra 6 de P4 e 7 de P5.

**4. Trocas de contexto.** O RR teve 5 a mais que o FCFS (9 contra 4). Numa máquina real, cada troca gasta tempo salvando e restaurando registradores e executando o escalonador, além de perder eficiência de cache e TLB. O simulador considera esse custo zero.

**5. Linux real.** Percentuais esperados pelos pesos (nice 0 = 1024, nice 9 = 137):

| Caso | Esperado |
|---|---|
| nice 0 × 9 | 88,2% × 11,8% |
| nice 0 × 9 × 9 | 78,9% × 10,6% × 10,6% |
| nice 9 × 9 | 50% × 50% |

N × N dá meio a meio porque os dois pesos são iguais, e cada um fica com peso / (2 × peso) = 50%, qualquer que seja N. A comparação com o medido está abaixo.

<!-- medicoes -->

### Medições (pid, %medido, %esperado, trocas involuntárias)

```
2 processos na CPU 0 por 5.0 s
pid     nice   peso   peso(/proc)  CPU(s)   %medido  %esperado   invol.
32         0   1024          1024    4.41     88.1%      88.2%      168
33         9    137           137    0.59     11.9%      11.8%      149
3 processos na CPU 0 por 5.0 s
pid     nice   peso   peso(/proc)  CPU(s)   %medido  %esperado   invol.
35         0   1024          1024    3.95     78.7%      78.9%      272
36         9    137           137    0.54     10.8%      10.6%      133
37         9    137           137    0.53     10.5%      10.6%      132
2 processos na CPU 0 por 5.0 s
pid     nice   peso   peso(/proc)  CPU(s)   %medido  %esperado   invol.
38         9    137           137    2.50     50.0%      50.0%      625
39         9    137           137    2.50     50.0%      50.0%      626
```

As porcentagens medidas bateram com as previstas, com diferença máxima de 0,2 ponto. Os PIDs e as trocas involuntárias estão na tabela acima.
