![alt text](image-5.png)
![alt text](image-4.png)

## 1. Esboço visual — o que tenho, onde e o que procuro?

**Matéria:** Temática 2 — circuitos elétricos; associação de condensadores (aulas 4 e 5).

O desenho inicial reproduz as ligações do enunciado. Acrescentaram-se os identificadores $C_1$ a $C_7$ e os nós internos E e F, que não estavam nomeados no original. Não se alterou nenhuma ligação. As cores distinguem o lado esquerdo, direito e central. O símbolo de duas placas paralelas representa um condensador, não uma resistência.

As três alíneas são **três medições independentes do mesmo circuito**, mudando apenas o par de terminais externos. Não se ligam os restantes nós a uma fonte ou entre si. Não foram indicadas tensões, cargas armazenadas ou polaridades: não é necessário inventá-las para calcular capacidades equivalentes.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado / leitura da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «No circuito seguinte calcule a capacidade equivalente» | Pretende-se substituir toda a rede por um único condensador que seja eletricamente equivalente entre dois terminais. | Identificar as associações em série e em paralelo e aplicar as fórmulas de capacidade equivalente. |
| «18 pF» (ramo superior esquerdo, A–B) | ✅ (1) $C_1=18\,\mathrm{pF}$ | Integra o percurso esquerdo de B a D; fica diretamente entre A e B na alínea b). |
| «18 pF» (ramo vertical esquerdo, A–E) | ✅ (2) $C_2=18\,\mathrm{pF}$ | Está em série com $C_3$ porque E não é terminal externo nem tem outras ligações. |
| «18 pF» (ramo inferior esquerdo, E–D) | ✅ (3) $C_3=18\,\mathrm{pF}$ | Forma com $C_2$ uma associação em série de A a D. |
| «4 pF» (ramo vertical central, B–D) | ✅ (4) $C_4=4\,\mathrm{pF}$ | Está em paralelo com o percurso direito B–C–F–D: ambos ligam B e D. |
| «6 pF» (ramo superior direito, B–C) | ✅ (5) $C_5=6\,\mathrm{pF}$ | Integra o percurso direito em série. |
| «6 pF» (ramo vertical direito, C–F) | ✅ (6) $C_6=6\,\mathrm{pF}$ | Integra o percurso direito em série. |
| «6 pF» (ramo inferior direito, F–D) | ✅ (7) $C_7=6\,\mathrm{pF}$ | Integra o percurso direito em série. |
| «Entre os pontos B e D.» | ✅ (8) Terminais B e D; 🟧 [5] $C_{BD}=?$ | Existem três percursos entre B e D: esquerdo, central e direito. |
| «Entre os pontos A e B.» | ✅ (9) Terminais A e B; 🟧 [7] $C_{AB}=?$ | Existe um percurso direto A–B e um indireto A–D–B. |
| «Entre os pontos A e D.» | ✅ (10) Terminais A e D; 🟧 [9] $C_{AD}=?$ | Existe um percurso A–E–D e um indireto A–B–D. |

### 2.1. Conceitos novos para compreender a figura

- **Condensador:** componente que permite armazenar carga elétrica nas placas e energia elétrica. A capacidade $C$ relaciona a carga com a diferença de potencial. A sebenta `Aula 4_5.pdf`, p. 4 (diapositivos 14 a 16), apresenta esta definição.
- **Capacidade equivalente:** capacidade de um condensador único que reproduz a relação entre carga e tensão nos dois terminais da rede.
- **Nó:** conjunto de pontos ligados por condutores ideais, sem condensador entre eles. Os dois lados de um condensador não são o mesmo nó.
- **Série:** dois condensadores consecutivos partilham um nó interno sem outras ligações nem terminal externo. No modelo usual de condensadores inicialmente descarregados, as cargas em módulo são iguais e as tensões somam-se (sebenta, p. 5, diapositivo 17).
- **Paralelo:** os condensadores, ou os conjuntos equivalentes, têm os mesmos dois nós terminais; a tensão é igual e as cargas fornecidas aos conjuntos somam-se (sebenta, p. 5, diapositivo 18).

**Atenção:** as regras de capacidade são diferentes das de resistência. Condensadores em paralelo somam-se diretamente; em série, somam-se os inversos. Não usar a regra das resistências em série para condensadores em série.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Condensadores ideais e lineares, com capacidades constantes; fios ideais. | É o modelo de associação estudado nas aulas; não há dados sobre perdas. | Aplicar as regras do formulário e tratar cada fio contínuo como um nó. |
| (Y) | Cada alínea é independente; só o par solicitado é ligado externamente, sem curto-circuitar os restantes pontos. | O enunciado muda explicitamente os terminais de medição. | Determinar quais os nós que podem ser eliminados por associação em série. |
| (Z) | Nós internos flutuantes com carga líquida inicial nula na demonstração usual das regras. | É a situação ilustrada nos diapositivos 17 e 18. | Justificar a igualdade das cargas em série; a capacidade incremental de uma rede linear não depende de cargas iniciais fixas. |

**Limitação:** as tensões e cargas reais de cada condensador não são fornecidas. Apenas calcularemos as capacidades equivalentes solicitadas. A ausência de uma tensão numérica não impede a aplicação das regras de associação.

## 4. Fórmulas do formulário, símbolos e SI

Fonte principal: `Formulário.pdf`, p. 1, linha de fórmulas dos condensadores. As três expressões abaixo foram confirmadas nessa página. A fundamentação física consta de `Aula 4_5.pdf`, p. 4 (diapositivos 14–16) e p. 5 (diapositivos 17–18).

### 4.1. Fórmula F1 — definição de capacidade

Expressão original (formulário, p. 1):

$$V=\frac{Q}{C}$$

Justificação: «capacidade equivalente» e os dados ✅ (1)–(7); hipóteses (X), (Y), (Z). A relação serve para compreender o significado de capacidade, não para introduzir uma tensão fictícia no exercício.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial entre terminais | V |
| $Q$ | Carga numa placa, em módulo quando se usa $V$ em módulo | C (coulomb) |
| $C$ | Capacidade elétrica | F (farad) |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V$ | V | V | Não fornecido; mantém-se simbólico |
| $Q$ | C | C | Não fornecido; mantém-se simbólico |
| $C$ | F | pF | ✅ (1)–(7) ou equivalente a calcular |

### 4.2. Fórmula F2 — associação em série

Expressão original (formulário, p. 1):

$$\frac{1}{C_{eq}}=\sum_i\frac{1}{C_i}$$

Justificação: os percursos da figura ✅ (1)–(7), nos quais os nós intermédios não têm ligação externa (Y). Hipóteses (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $C_{eq}$ | Capacidade equivalente do conjunto | F |
| $C_i$ | Capacidade de cada condensador ou conjunto | F |
| $i$ | Índice de cada elemento da associação | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $C_{eq}$ | F | pF | A calcular: 🟧 [1], [3], [4], [6], [8] |
| $C_i$ | F | pF | ✅ (1)–(7) e equivalentes calculadas nos passos precedentes |
| $i$ | — | — | Índices dos elementos em série em cada passo |

**Porque é que se somam os inversos?** A sebenta, p. 5, diapositivo 17, mostra que $Q_1=Q_2=Q$ e $V=V_1+V_2$. Usando F1:

$$\frac{Q}{C_{eq}}=\frac{Q}{C_1}+\frac{Q}{C_2}$$

Para uma carga de teste não nula, divide-se por $Q$:

$$\frac1{C_{eq}}=\frac1{C_1}+\frac1{C_2}$$

A relação generaliza-se aos restantes elementos em série. Esta é uma dedução, não uma fórmula física externa ao formulário.

### 4.3. Fórmula F3 — associação em paralelo

Expressão original (formulário, p. 1):

$$C_{eq}=\sum_i C_i$$

Justificação: os percursos que partilham os mesmos dois terminais na figura ✅ (8), ✅ (9), ✅ (10). Hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $C_{eq}$ | Capacidade equivalente do conjunto | F |
| $C_i$ | Capacidade de cada condensador ou conjunto | F |
| $i$ | Índice de cada elemento da associação | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $C_{eq}$ | F | pF | A calcular: 🟧 [2], [5], [7], [9] |
| $C_i$ | F | pF | ✅ (1)–(7) e resultados anteriores |
| $i$ | — | — | Índices dos percursos paralelos |

A sebenta, p. 5, diapositivo 18, indica que $V_1=V_2=V$ e $Q=Q_1+Q_2$. Isolando $Q$ em F1, temos $Q=CV$:

$$C_{eq}V=C_1V+C_2V$$

Para uma tensão de teste não nula, divide-se por $V$:

$$C_{eq}=C_1+C_2$$

**Não confundir:** o índice $i$ do somatório não representa uma corrente. Não são necessárias as leis de Ohm nem de Kirchhoff para correntes neste exercício.

## 5. Unidades, tabelas por objeto e sequência de incógnitas

### 5.1. Conversão para o Sistema Internacional

O prefixo pico significa $10^{-12}$ (sebenta `1_aula inicial.pdf`, p. 10, diapositivo 19).

$$1\,\mathrm{pF}=10^{-12}\,\mathrm{F}$$

Como todos os condensadores estão em pF e as fórmulas são homogéneas, podemos escolher pF para os cálculos. Por exemplo, em série, cada inverso tem unidade $\mathrm{pF}^{-1}$ e o inverso da soma volta a ter unidade pF. Não se misturam valores em F e pF na mesma conta.

### 5.2. Condensadores individuais — dados e conversões

#### Condensador $C_1$ — A–B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C_1$ | 18 pF ✅ (1) | $18\times10^{-12}$ F | $18\times10^{-12}$ F (18 pF) |
| Terminais | — | Figura | Identificação dos nós | A–B |

#### Condensador $C_2$ — A–E

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C_2$ | 18 pF ✅ (2) | $18\times10^{-12}$ F | $18\times10^{-12}$ F (18 pF) |
| Terminais | — | Figura | Identificação dos nós | A–E |

#### Condensador $C_3$ — E–D

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C_3$ | 18 pF ✅ (3) | $18\times10^{-12}$ F | $18\times10^{-12}$ F (18 pF) |
| Terminais | — | Figura | Identificação dos nós | E–D |

#### Condensador $C_4$ — B–D

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C_4$ | 4 pF ✅ (4) | $4\times10^{-12}$ F | $4\times10^{-12}$ F (4 pF) |
| Terminais | — | Figura | Identificação dos nós | B–D |

#### Condensador $C_5$ — B–C

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C_5$ | 6 pF ✅ (5) | $6\times10^{-12}$ F | $6\times10^{-12}$ F (6 pF) |
| Terminais | — | Figura | Identificação dos nós | B–C |

#### Condensador $C_6$ — C–F

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C_6$ | 6 pF ✅ (6) | $6\times10^{-12}$ F | $6\times10^{-12}$ F (6 pF) |
| Terminais | — | Figura | Identificação dos nós | C–F |

#### Condensador $C_7$ — F–D

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C_7$ | 6 pF ✅ (7) | $6\times10^{-12}$ F | $6\times10^{-12}$ F (6 pF) |
| Terminais | — | Figura | Identificação dos nós | F–D |

### 5.3. Conjuntos e totais — plano antes de calcular

| Conjunto | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Percurso direito B–C–F–D | $C_{567}$ | ✅ (5), (6), (7) | Série | 🟧 [1] A calcular |
| Conjunto central + direito | $C_{BD,d}$ | ✅ (4), [1] | Paralelo | 🟧 [2] A calcular |
| Percurso A–E–D | $C_{23}$ | ✅ (2), (3) | Série | 🟧 [3] A calcular |
| Percurso esquerdo B–A–E–D | $C_{BD,e}$ | ✅ (1), [3] | Série | 🟧 [4] A calcular |
| Total B–D | $C_{BD}$ | [2], [4] | Paralelo | 🟧 [5] A calcular |
| Percurso indireto A–D–B | $C_{AB,ind}$ | [3], [2] | Série | 🟧 [6] A calcular |
| Total A–B | $C_{AB}$ | ✅ (1), [6] | Paralelo | 🟧 [7] A calcular |
| Percurso indireto A–B–D | $C_{AD,ind}$ | ✅ (1), [2] | Série | 🟧 [8] A calcular |
| Total A–D | $C_{AD}$ | [3], [8] | Paralelo | 🟧 [9] A calcular |

## 6. Resolução sequencial

# Alínea a) — Capacidade equivalente entre B e D

Os terminais são B e D (✅ (8)). Os pontos A, C, E e F são agora internos. Observando a figura inicial, há três percursos:

- Esquerda: B–A–E–D ($C_1,C_2,C_3$).
- Centro: B–D ($C_4$).
- Direita: B–C–F–D ($C_5,C_6,C_7$).

Os três percursos ligam os mesmos dois nós terminais, por isso são paralelos **entre si**. Primeiro é necessário simplificar o interior de cada percurso. A simplificação central + direita será conservada para as alíneas seguintes.

### 🟧 [1] — Simplificar o percurso direito

**Objetivo:** determinar $C_{567}$. C e F têm apenas duas ligações internas; logo os três condensadores estão em série.

**1. Fórmula original (F2, Formulário.pdf, p. 1):**

$$\frac{1}{C_{eq}}=\sum_i\frac{1}{C_i}$$

**2. Valores e origem (SI: F; unidade escolhida: pF):**

| Símbolo | Valor e unidade | Origem/referência |
|---|---|---|
| $C_{eq}=C_{567}$ | A calcular (pF) | 🟧 [1] |
| $C_5$ | 6 pF | ✅ (5) |
| $C_6$ | 6 pF | ✅ (6) |
| $C_7$ | 6 pF | ✅ (7) |
| $i$ | Índice dos elementos (adimensional) | Conjunto identificado na figura |

Aplicam-se (X), (Y) e, para a demonstração em série, (Z).

**3. Substituição e cálculos:**


$$\frac1{C_{567}}=\frac1{6\,\mathrm{pF}}+\frac1{6\,\mathrm{pF}}+\frac1{6\,\mathrm{pF}}$$

$$\frac1{C_{567}}=\frac36\,\mathrm{pF}^{-1}=\frac12\,\mathrm{pF}^{-1}$$

$$C_{567}=\frac{1}{(1/2)\,\mathrm{pF}^{-1}}=2\,\mathrm{pF}$$

**4. Resultado [1]:**

$$\boxed{C_{567}=2\,\mathrm{pF}}$$

**5. Ligação ao próximo passo:** Este condensador equivalente liga B a D, exatamente como o condensador central.

### 🟧 [2] — Combinar o centro com o percurso direito

**Objetivo:** determinar $C_{BD,d}$. Os dois elementos têm os mesmos nós B e D, portanto estão em paralelo.

**1. Fórmula original (F3, Formulário.pdf, p. 1):**

$$C_{eq}=\sum_i C_i$$

**2. Valores e origem (SI: F; unidade escolhida: pF):**

| Símbolo | Valor e unidade | Origem/referência |
|---|---|---|
| $C_{eq}=C_{BD,d}$ | A calcular (pF) | 🟧 [2] |
| $C_4$ | 4 pF | ✅ (4) |
| $C_{567}$ | 2 pF | 🟧 [1] |
| $i$ | Índice dos elementos (adimensional) | Conjunto identificado na figura |

Aplicam-se (X), (Y) e, para a demonstração em série, (Z).

**3. Substituição e cálculos:**


$$C_{BD,d}=C_4+C_{567}$$

$$C_{BD,d}=4\,\mathrm{pF}+2\,\mathrm{pF}=6\,\mathrm{pF}$$

**4. Resultado [2]:**

$$\boxed{C_{BD,d}=6\,\mathrm{pF}}$$

**5. Ligação ao próximo passo:** Guardar [2]: representa apenas o centro e a direita, não toda a rede B–D. Será reutilizado em b) e c).

### 🟧 [3] — Simplificar A–E–D

**Objetivo:** determinar $C_{23}$. O nó E é interno e não tem nenhuma outra ligação. Os dois condensadores estão em série em todas as alíneas.

**1. Fórmula original (F2, Formulário.pdf, p. 1):**

$$\frac{1}{C_{eq}}=\sum_i\frac{1}{C_i}$$

**2. Valores e origem (SI: F; unidade escolhida: pF):**

| Símbolo | Valor e unidade | Origem/referência |
|---|---|---|
| $C_{eq}=C_{23}$ | A calcular (pF) | 🟧 [3] |
| $C_2$ | 18 pF | ✅ (2) |
| $C_3$ | 18 pF | ✅ (3) |
| $i$ | Índice dos elementos (adimensional) | Conjunto identificado na figura |

Aplicam-se (X), (Y) e, para a demonstração em série, (Z).

**3. Substituição e cálculos:**


$$\frac1{C_{23}}=\frac1{18\,\mathrm{pF}}+\frac1{18\,\mathrm{pF}}$$

$$\frac1{C_{23}}=\frac2{18}\,\mathrm{pF}^{-1}=\frac19\,\mathrm{pF}^{-1}$$

$$C_{23}=\frac1{(1/9)\,\mathrm{pF}^{-1}}=9\,\mathrm{pF}$$

**4. Resultado [3]:**

$$\boxed{C_{23}=9\,\mathrm{pF}}$$

**5. Ligação ao próximo passo:** O circuito original reduz-se a um triângulo de três capacidades: A–B, A–D e B–D (somente centro + direita).

### 🟧 [4] — Simplificar o percurso esquerdo B–A–D

**Objetivo:** determinar $C_{BD,e}$. Na alínea a), A não é terminal externo e no circuito reduzido só liga estes dois elementos. Estão em série.

**1. Fórmula original (F2, Formulário.pdf, p. 1):**

$$\frac{1}{C_{eq}}=\sum_i\frac{1}{C_i}$$

**2. Valores e origem (SI: F; unidade escolhida: pF):**

| Símbolo | Valor e unidade | Origem/referência |
|---|---|---|
| $C_{eq}=C_{BD,e}$ | A calcular (pF) | 🟧 [4] |
| $C_1$ | 18 pF | ✅ (1) |
| $C_{23}$ | 9 pF | 🟧 [3] |
| $i$ | Índice dos elementos (adimensional) | Conjunto identificado na figura |

Aplicam-se (X), (Y) e, para a demonstração em série, (Z).

**3. Substituição e cálculos:**


$$\frac1{C_{BD,e}}=\frac1{18\,\mathrm{pF}}+\frac1{9\,\mathrm{pF}}$$

$$\frac1{C_{BD,e}}=\frac{1+2}{18}\,\mathrm{pF}^{-1}=\frac16\,\mathrm{pF}^{-1}$$

$$C_{BD,e}=\frac1{(1/6)\,\mathrm{pF}^{-1}}=6\,\mathrm{pF}$$

**4. Resultado [4]:**

$$\boxed{C_{BD,e}=6\,\mathrm{pF}}$$

**5. Ligação ao próximo passo:** Restam dois conjuntos em paralelo entre B e D: [2] e [4].

### 🟧 [5] — Calcular a capacidade total B–D

**Objetivo:** determinar $C_{BD}$. Ambos os conjuntos ligam os terminais B e D.

**1. Fórmula original (F3, Formulário.pdf, p. 1):**

$$C_{eq}=\sum_i C_i$$

**2. Valores e origem (SI: F; unidade escolhida: pF):**

| Símbolo | Valor e unidade | Origem/referência |
|---|---|---|
| $C_{eq}=C_{BD}$ | A calcular (pF) | 🟧 [5] |
| $C_{BD,d}$ | 6 pF | 🟧 [2] |
| $C_{BD,e}$ | 6 pF | 🟧 [4] |
| $i$ | Índice dos elementos (adimensional) | Conjunto identificado na figura |

Aplicam-se (X), (Y) e, para a demonstração em série, (Z).

**3. Substituição e cálculos:**


$$C_{BD}=C_{BD,d}+C_{BD,e}$$

$$C_{BD}=6\,\mathrm{pF}+6\,\mathrm{pF}=12\,\mathrm{pF}$$

**4. Resultado [5]:**

$$\boxed{C_{BD}=12\,\mathrm{pF}}$$

**5. Ligação ao próximo passo:** A alínea a) termina aqui. Nas alíneas seguintes voltamos ao triângulo de [2], [3] e $C_1$, não ao total [5].

**Resposta final a):** $\boxed{C_{BD}=12\,\mathrm{pF}=1,2\times10^{-11}\,\mathrm F}$. Coincide com o professor.

# Alínea b) — Capacidade equivalente entre A e B

Agora A e B são os terminais (✅ (9)); D é um nó interno. Recuperamos o triângulo obtido após [2] e [3]:

| Ligação | Capacidade | Origem |
|---|---:|---|
| A–B | 18 pF | ✅ (1) |
| A–D | 9 pF | 🟧 [3] |
| B–D (somente centro e direita) | 6 pF | 🟧 [2] |

**Não utilizar 12 pF de [5] como se fosse o conjunto B–D.** Esse resultado contém o próprio condensador A–B e o percurso A–D; reutilizá-lo aqui contaria componentes duas vezes e eliminaria indevidamente o terminal A.

### 🟧 [6] — Simplificar o percurso indireto A–D–B

**Objetivo:** determinar $C_{AB,ind}$. D é agora interno e liga apenas estes dois conjuntos no triângulo. Estão em série.

**1. Fórmula original (F2, Formulário.pdf, p. 1):**

$$\frac{1}{C_{eq}}=\sum_i\frac{1}{C_i}$$

**2. Valores e origem (SI: F; unidade escolhida: pF):**

| Símbolo | Valor e unidade | Origem/referência |
|---|---|---|
| $C_{eq}=C_{AB,ind}$ | A calcular (pF) | 🟧 [6] |
| $C_{23}$ | 9 pF | 🟧 [3] |
| $C_{BD,d}$ | 6 pF | 🟧 [2] |
| $i$ | Índice dos elementos (adimensional) | Conjunto identificado na figura |

Aplicam-se (X), (Y) e, para a demonstração em série, (Z).

**3. Substituição e cálculos:**


$$\frac1{C_{AB,ind}}=\frac1{9\,\mathrm{pF}}+\frac1{6\,\mathrm{pF}}$$

$$\frac1{C_{AB,ind}}=\frac{2+3}{18}\,\mathrm{pF}^{-1}=\frac5{18}\,\mathrm{pF}^{-1}$$

$$C_{AB,ind}=\frac{18}{5}\,\mathrm{pF}=3,6\,\mathrm{pF}$$

**4. Resultado [6]:**

$$\boxed{C_{AB,ind}=3,6\,\mathrm{pF}}$$

**5. Ligação ao próximo passo:** O percurso indireto A–D–B tem os mesmos terminais que $C_1$.

### 🟧 [7] — Calcular a capacidade total A–B

**Objetivo:** determinar $C_{AB}$. Os percursos direto e indireto estão em paralelo.

**1. Fórmula original (F3, Formulário.pdf, p. 1):**

$$C_{eq}=\sum_i C_i$$

**2. Valores e origem (SI: F; unidade escolhida: pF):**

| Símbolo | Valor e unidade | Origem/referência |
|---|---|---|
| $C_{eq}=C_{AB}$ | A calcular (pF) | 🟧 [7] |
| $C_1$ | 18 pF | ✅ (1) |
| $C_{AB,ind}$ | 3,6 pF | 🟧 [6] |
| $i$ | Índice dos elementos (adimensional) | Conjunto identificado na figura |

Aplicam-se (X), (Y) e, para a demonstração em série, (Z).

**3. Substituição e cálculos:**


$$C_{AB}=C_1+C_{AB,ind}$$

$$C_{AB}=18\,\mathrm{pF}+3,6\,\mathrm{pF}=21,6\,\mathrm{pF}$$

**4. Resultado [7]:**

$$\boxed{C_{AB}=21,6\,\mathrm{pF}}$$

**5. Ligação ao próximo passo:** Conclui-se a alínea b); para c), volta-se ao triângulo, não ao total [7].

**Resposta final b):** $\boxed{C_{AB}=21,6\,\mathrm{pF}=2,16\times10^{-11}\,\mathrm F}$. Coincide com o professor.

# Alínea c) — Capacidade equivalente entre A e D

Agora A e D são os terminais (✅ (10)); B é interno. O mesmo triângulo de ✅ (1), [2] e [3] permite identificar um percurso direto A–D (equivalente dos dois condensadores do lado esquerdo) e um percurso indireto A–B–D.

### 🟧 [8] — Simplificar o percurso indireto A–B–D

**Objetivo:** determinar $C_{AD,ind}$. B é agora interno; no triângulo só liga os dois conjuntos deste percurso. Estão em série.

**1. Fórmula original (F2, Formulário.pdf, p. 1):**

$$\frac{1}{C_{eq}}=\sum_i\frac{1}{C_i}$$

**2. Valores e origem (SI: F; unidade escolhida: pF):**

| Símbolo | Valor e unidade | Origem/referência |
|---|---|---|
| $C_{eq}=C_{AD,ind}$ | A calcular (pF) | 🟧 [8] |
| $C_1$ | 18 pF | ✅ (1) |
| $C_{BD,d}$ | 6 pF | 🟧 [2] |
| $i$ | Índice dos elementos (adimensional) | Conjunto identificado na figura |

Aplicam-se (X), (Y) e, para a demonstração em série, (Z).

**3. Substituição e cálculos:**


$$\frac1{C_{AD,ind}}=\frac1{18\,\mathrm{pF}}+\frac1{6\,\mathrm{pF}}$$

$$\frac1{C_{AD,ind}}=\frac{1+3}{18}\,\mathrm{pF}^{-1}=\frac4{18}\,\mathrm{pF}^{-1}$$

$$C_{AD,ind}=\frac{18}{4}\,\mathrm{pF}=4,5\,\mathrm{pF}$$

**4. Resultado [8]:**

$$\boxed{C_{AD,ind}=4,5\,\mathrm{pF}}$$

**5. Ligação ao próximo passo:** O percurso indireto A–B–D está em paralelo com o conjunto [3], A–D.

### 🟧 [9] — Calcular a capacidade total A–D

**Objetivo:** determinar $C_{AD}$. Os dois percursos ligam os mesmos nós A e D.

**1. Fórmula original (F3, Formulário.pdf, p. 1):**

$$C_{eq}=\sum_i C_i$$

**2. Valores e origem (SI: F; unidade escolhida: pF):**

| Símbolo | Valor e unidade | Origem/referência |
|---|---|---|
| $C_{eq}=C_{AD}$ | A calcular (pF) | 🟧 [9] |
| $C_{23}$ | 9 pF | 🟧 [3] |
| $C_{AD,ind}$ | 4,5 pF | 🟧 [8] |
| $i$ | Índice dos elementos (adimensional) | Conjunto identificado na figura |

Aplicam-se (X), (Y) e, para a demonstração em série, (Z).

**3. Substituição e cálculos:**


$$C_{AD}=C_{23}+C_{AD,ind}$$

$$C_{AD}=9\,\mathrm{pF}+4,5\,\mathrm{pF}=13,5\,\mathrm{pF}$$

**4. Resultado [9]:**

$$\boxed{C_{AD}=13,5\,\mathrm{pF}}$$

**5. Ligação ao próximo passo:** Conclui-se a última alínea.

**Resposta final c):** $\boxed{C_{AD}=13,5\,\mathrm{pF}=1,35\times10^{-11}\,\mathrm F}$. Coincide com o professor.

## 7. Verificação e interpretação

### 7.1. Verificação independente por substituição das regras

Todas as verificações usam apenas F2 e F3 (formulário, p. 1) e as hipóteses (X), (Y), (Z). Os valores de $C_1$ a $C_7$ são os dados ✅ (1)–(7); as incógnitas já estão calculadas. Mantemos pF em todas as expressões abaixo, incluindo os inversos, por coerência dimensional.

**Alínea a):** calcular diretamente os dois percursos com três condensadores em série e somar o central:

$$C_{BD}=\left(\frac1{18}+\frac1{18}+\frac1{18}\right)^{-1}+4+\left(\frac16+\frac16+\frac16\right)^{-1}=6+4+2=12\,\mathrm{pF}$$

**Alínea b):** percurso direto de 18 pF e percurso em série com os dois condensadores de 18 pF e o conjunto central + direito de 6 pF [2]:

$$C_{AB}=18+\left(\frac1{18}+\frac1{18}+\frac16\right)^{-1}=18+3,6=21,6\,\mathrm{pF}$$

**Alínea c):** percurso dos dois condensadores de 18 pF e percurso em série com o condensador de 18 pF e o conjunto de 6 pF [2]:

$$C_{AD}=\left(\frac1{18}+\frac1{18}\right)^{-1}+\left(\frac1{18}+\frac16\right)^{-1}=9+4,5=13,5\,\mathrm{pF}$$

Os três resultados são confirmados por uma segunda escrita das associações sem utilizar os totais intermédios de cada alínea.

### 7.2. Verificação física e dimensional

| Teste | Verificação |
|---|---|
| Série | [1] = 2 pF é inferior a 6 pF; [3] = 9 pF é inferior a 18 pF; [4], [6], [8] são menores que qualquer capacidade que entra em cada respetiva associação. |
| Paralelo | [2] = 6 pF é maior do que 4 pF ou 2 pF; os totais [5], [7], [9] excedem cada parcela positiva. |
| Unidades | Em série, $1/C$ tem unidade $\mathrm F^{-1}$; ao inverter regressamos a F. Em paralelo somam-se capacidades com a mesma unidade. |
| Sinais | As capacidades dadas e todas as equivalentes são positivas; não se atribui sinal negativo a uma capacidade por causa da posição no circuito. |
| Topologia | Cada condensador original entra exatamente uma vez em cada redução total. Nenhum nó externo é eliminado. |
| Carga | A igualdade de cargas em série e a soma das cargas em paralelo foram justificadas na secção 4. Sem tensão aplicada não se obtêm cargas numéricas. |

### 7.3. Comparação com a solução do professor

| Alínea | Resultado calculado | Solução impressa | Comparação |
|---|---:|---:|---|
| a) | 12 pF | 12 pF | Coincide |
| b) | 21,6 pF | 21,6 pF | Coincide |
| c) | 13,5 pF | 13,5 pF | Coincide |

## 8. Resumo para o exame

**Matéria?** «Capacidade equivalente» e uma figura com condensadores: associação de condensadores, aulas 4 e 5, p. 5 (diapositivos 17 e 18).

**Fórmulas?** Do `Formulário.pdf`, p. 1:

$$V=\frac QC,\qquad \frac1{C_{eq}}=\sum_i\frac1{C_i}\quad\text{(série)},\qquad C_{eq}=\sum_i C_i\quad\text{(paralelo)}$$

**Hipóteses?** Componentes ideais (X), apenas os terminais pedidos ligados externamente (Y), modelo usual de carga dos nós internos para a demonstração (Z).

**Respostas por alínea?**

| a) B–D | b) A–B | c) A–D |
|---:|---:|---:|
| 🟧 [5] **12 pF** | 🟧 [7] **21,6 pF** | 🟧 [9] **13,5 pF** |

**O que memorizar?**

1. Identificar primeiro os dois terminais pedidos e os nós internos.
2. Não associar em série elementos cujo nó comum é um terminal externo ou tem uma derivação adicional.
3. Paralelo significa partilhar exatamente os mesmos dois nós.
4. Condensadores em série: somar inversos, depois inverter. Condensadores em paralelo: somar diretamente.
5. Se mudar o par de terminais, recuperar a rede original ou uma redução que preserve esses terminais. Não reutilizar uma capacidade equivalente total obtida para outros terminais.
6. Verificar sempre a unidade e se a associação em série é inferior à menor capacidade do grupo.

## 9. Ficheiros e visualização no VS Code

O esquema está incluído por caminho relativo. Extrair o ZIP para uma pasta, manter `Exercicio_22_Resolucao.md` e `Esquema_Exercicio_22.png` na mesma pasta, abrir o Markdown e usar `Ctrl + Shift + V`. O ficheiro JPEG é uma alternativa para a visualização da imagem. A pré-visualização local do VS Code não foi executada neste ambiente; foram verificadas a existência da imagem e a estrutura do ZIP.

