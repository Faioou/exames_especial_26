![alt text](image-31.png)
![alt text](image-30.png)

**Física Aplicada — Temática 2: circuitos elétricos (aulas 4 e 5).**

O esquema representa três experiências alternativas, e não três circuitos ligados entre si. O objetivo é saber de quanto a leitura de um voltímetro real se afasta da tensão que existia antes de o ligar.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Amperímetros e voltímetros são utilizados nos circuitos elétricos para medir a corrente elétrica assim com a tensão elétrica» | Amperímetro mede corrente; voltímetro mede diferença de potencial. | Identificar a grandeza medida: tensão, não corrente. |
| «o voltímetro (que é sempre colocado em paralelo) deveria ter uma resistência interna infinita» | Voltímetro ideal não desvia corrente; real tem resistência finita. | Ao ligá-lo, a resistência medida e a resistência interna ficam em paralelo: usar a expressão de associação em paralelo. |
| «tensão elétrica nos terminais de uma resistência de 100 kΩ» | ✅ (1) $R_1=100\,\mathrm{k\Omega}$; tensão procurada entre A e B. | Aplicar $V=RI$ à resistência ou ao conjunto equivalente entre A e B. |
| «ligada em série a uma fonte de 6,0 V» | ✅ (2) $V_s=6,0\,\mathrm V$. A fonte alimenta a rede. | Usar a lei de Ohm e a lei das malhas para calcular a corrente da fonte. |
| «e a uma outra resistência de 200 kΩ» | ✅ (3) $R_2=200\,\mathrm{k\Omega}$. | Somar as resistências que estão efetivamente em série. |
| «um dos voltímetros tem uma resistência interna de 100 kΩ» | ✅ (4) $R_{V1}=100\,\mathrm{k\Omega}$. | Calcular a associação $R_1$ em paralelo com $R_{V1}$. |
| «e o outro uma resistência interna de 10,0 MΩ» | ✅ (5) $R_{V2}=10,0\,\mathrm{M\Omega}$. | Repetir com o segundo voltímetro, sem o primeiro ligado. |
| «Qual o desvio percentual do valor medido relativamente ao valor real?» | Comparar a tensão medida de cada instrumento com a tensão sem instrumento. | Definição matemática de variação relativa em percentagem (não é uma fórmula física adicional). |

**Conceito novo — efeito de carga do voltímetro.** Um voltímetro real oferece um caminho adicional para a corrente entre os mesmos terminais da resistência medida. Por isso, modifica o circuito que pretende medir. Quanto maior a sua resistência interna, menor tende a ser essa alteração.

**Confirmação na sebenta `Aula 4_5.pdf`:** página 7 (diapositivo 25, «Equipamentos de Medida»): o voltímetro aparece em paralelo com uma resistência e com resistência interna aproximadamente infinita; o amperímetro aparece em série e com resistência interna aproximadamente nula. Página 3, diapositivos 10–12: leis de Kirchhoff e associações de resistências em série e paralelo. Página 2, diapositivo 6: relação entre tensão, resistência e corrente.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fonte ideal, com tensão nos terminais de 6,0 V independente da carga. | Não é fornecida resistência interna da fonte. | Usar a mesma tensão nas três montagens. |
| (Y) | Fios ideais e resistências óhmicas constantes; regime contínuo estabelecido. | Só são dadas resistências e uma tensão contínua; não há dados de transitórios. | Aplicar as associações e a lei de Ohm. |
| (Z) | Cada voltímetro é ligado isoladamente em paralelo com $R_1$ e representado pela sua resistência de entrada. | O exercício compara dois instrumentos; a ligação simultânea daria outra experiência. | Calcular dois desvios distintos. |
| (W) | Instrumentos indicam corretamente a tensão efetivamente existente nos seus terminais, sem erro adicional de calibração. | O enunciado só fornece resistências internas. | Isolar o erro devido ao efeito de carga. |

A polaridade da fonte e os nomes A/B e R1/R2 foram escolhidos no desenho para explicar a montagem. Não são dados adicionais. A é o terminal de maior potencial no desenho. O desvio pedido será apresentado em módulo, mas também se indica o seu sinal relativo: as leituras são inferiores ao valor real. Não existem dados de resolução ou exatidão do visor.

## 4. Fórmulas originais do formulário e unidades SI

Todas as expressões físicas usadas abaixo constam da **página 1 do `Formulário.pdf` (Física Aplicada 2024/2025)**. As relações adicionais são deduzidas dessas expressões ou são conversões/definições matemáticas.

### F1 — Associação em série

**Expressão original — Formulário, p. 1:**

$$
R_{eq}=\sum_i R_i
$$

**Justificação:** ✅ (1), (3), e «ligada em série»; também ✅ (4), (5) após redução em paralelo.

**Hipóteses:** (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $R_{eq}$ | Resistência equivalente | Ω |
| $R_i$ | Resistência de cada elemento em série | Ω |
| $i$ | Índice da soma | — |

**Tabela de aplicação (antes dos cálculos):**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- |
| $R_{eq}$ | Ω | Ω | [1], [5], [10] — a calcular |
| $R_i$ | Ω | Ω | ✅ (1), (3) ou [4], [9] — a calcular |
| $i$ | — | — | Cada elemento da associação |

### F2 — Associação em paralelo

**Expressão original — Formulário, p. 1:**

$$
\frac1{R_{eq}}=\sum_i\frac1{R_i}
$$

**Justificação:** «voltímetro ... colocado em paralelo» e ✅ (1), (4), (5).

**Hipóteses:** (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $R_{eq}$ | Resistência equivalente do conjunto | Ω |
| $R_i$ | Resistência de cada ramo | Ω |
| $i$ | Índice dos ramos | — |

**Tabela de aplicação (antes dos cálculos):**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- |
| $R_{eq}$ | Ω | Ω | [4], [9] — a calcular |
| $R_i$ | Ω | Ω | ✅ (1), (4), (5) |
| $i$ | — | — | Dois ramos em cada montagem |

### F3 — Lei de Ohm

**Expressão original — Formulário, p. 1:**

$$
V=RI
$$

**Justificação:** ✅ (1)–(5) e a tensão a medir.

**Hipóteses:** (X), (Y), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $V$ | Diferença de potencial | V |
| $R$ | Resistência do elemento ou equivalente | Ω |
| $I$ | Corrente que passa pelo elemento ou conjunto | A |

**Tabela de aplicação (antes dos cálculos):**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- |
| $V$ | V | V | 6,0 ✅ (2); [3], [7], [12] — a calcular |
| $R$ | Ω | Ω | ✅ (1) ou [1], [4], [5], [9], [10] — a calcular |
| $I$ | A | A | [2], [6], [11] — a calcular |

### F4 — Lei dos nós de Kirchhoff

**Expressão original — Formulário, p. 1:**

$$
\sum_i I_i=0
$$

**Justificação:** Ligação do voltímetro em paralelo com a resistência medida.

**Hipóteses:** (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $I_i$ | Correntes algébricas que chegam/saem de um nó | A |
| $i$ | Índice das correntes | — |

**Tabela de aplicação (antes dos cálculos):**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- |
| $I_i$ | A | A | Corrente da fonte [6], [11]; correntes dos ramos para verificação |
| $i$ | — | — | Ramos ligados ao nó A |

### F5 — Lei das malhas de Kirchhoff

**Expressão original — Formulário, p. 1:**

$$
\sum_i V_i=0
$$

**Justificação:** Fonte de 6,0 V ✅ (2), rede de resistências e malha fechada.

**Hipóteses:** (X), (Y).

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $V_i$ | Variações algébricas de potencial | V |
| $i$ | Índice dos elementos da malha | — |

**Tabela de aplicação (antes dos cálculos):**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- |
| $V_i$ | V | V | Fonte 6,0 ✅ (2); quedas de tensão a calcular |
| $i$ | — | — | Fonte e resistências |

### M1 — Definição matemática do desvio percentual

Não é uma fórmula física do formulário: é a definição matemática da comparação relativa solicitada no enunciado.

$$
\delta=\frac{V_{med}-V_{real}}{V_{real}}\times100\%,\qquad D=|\delta|
$$

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $V_{med}$ | Tensão medida | V |
| $V_{real}$ | Tensão sem instrumento (referência) | V |
| $\delta$ | Desvio relativo com sinal, em percentagem | Adimensional (%) |
| $D$ | Módulo do desvio | Adimensional (%) |
| 100 | Fator de expressão percentual | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_{med}$ | V | V | [7] ou [12], a calcular |
| $V_{real}$ | V | V | [3], a calcular |
| $\delta,D$ | 1 | % | [8], [13], a calcular |
| 100 | 1 | — | Conversão para percentagem |

## 5. Conversões e tabelas por objeto

Usaremos ohms, volts e amperes nos cálculos, conservando a precisão. Os prefixos são relações de unidades, não fórmulas físicas: $1\,\mathrm{k\Omega}=10^3\,\Omega$; $1\,\mathrm{M\Omega}=10^6\,\Omega$; $1\,\mu\mathrm A=10^{-6}\,\mathrm A$.

### Fonte

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Tensão | $V_s$ | ✅ (2) 6,0 V | Já em SI | 6,0 V |
| Corrente | $I_s$ | [2], [6], [11] | Lei de Ohm | A calcular |

### Resistência a medir

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_1$ | ✅ (1) 100 kΩ | $100\times10^3$ Ω | $100\,000\,\Omega$ |
| Tensão | $V_{AB}$ | [3], [7], [12] | Lei de Ohm | A calcular |

### Resistência em série

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_2$ | ✅ (3) 200 kΩ | $200\times10^3$ Ω | $200\,000\,\Omega$ |

### Voltímetro 1

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência interna | $R_{V1}$ | ✅ (4) 100 kΩ | $100\times10^3$ Ω | $100\,000\,\Omega$ |
| Tensão medida | $V_{med,1}$ | [7] | Lei de Ohm | A calcular |
| Desvio | $D_1$ | [8] | Definição matemática | A calcular |

### Voltímetro 2

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência interna | $R_{V2}$ | ✅ (5) 10,0 MΩ | $10,0\times10^6$ Ω | $10\,000\,000\,\Omega$ |
| Tensão medida | $V_{med,2}$ | [12] | Lei de Ohm | A calcular |
| Desvio | $D_2$ | [13] | Definição matemática | A calcular |

### Conjuntos do circuito

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Total sem instrumento | $R_{tot,0}$ | [1] | Série | A calcular |
| Paralelo com voltímetro 1 | $R_{p1}$ | [4] | Paralelo | A calcular |
| Total com voltímetro 1 | $R_{tot,1}$ | [5] | Série | A calcular |
| Paralelo com voltímetro 2 | $R_{p2}$ | [9] | Paralelo | A calcular |
| Total com voltímetro 2 | $R_{tot,2}$ | [10] | Série | A calcular |

## 6. Resolução sequencial

### Parte I — Determinar a tensão real (sem voltímetro)

O valor real referido no enunciado é o que existe antes de ligar o instrumento. Sem voltímetro, só há uma malha, pelo que a corrente é a mesma nas duas resistências (lei dos nós, F4). Não se deve calcular o erro relativamente à tensão de 6,0 V da fonte: essa tensão não é a tensão entre os terminais de $R_1$.

### 🟧 [1] Resistência equivalente sem voltímetro

**1. Fórmula original e isolamento da incógnita**

F1, formulário p. 1, (Y): 

$$
R_{eq}=\sum_i R_i
$$

 A soma tem dois elementos, $R_{tot,0}=R_1+R_2$.

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $R_{tot,0}$ | A calcular | Ω | [1] |
| $R_1$ | 100 000 | Ω | ✅ (1) |
| $R_2$ | 200 000 | Ω | ✅ (3) |
| $i$ | 1, 2 | — | Dois elementos |

**3. Substituição e cálculos**

$$
R_{tot,0}=100\,000\,\Omega+200\,000\,\Omega=300\,000\,\Omega
$$

**4. Resultado [1]**

$$
\boxed{R_{tot,0}=300\,000\,\Omega}
$$

**5. Ligação ao passo seguinte:** Calcular a corrente que passa nas duas resistências.

### 🟧 [2] Corrente no circuito sem voltímetro

**1. Fórmula original e isolamento da incógnita**

F3, formulário p. 1, (X), (Y): 

$$
V=RI\quad\Rightarrow\quad I=\frac VR
$$

 Pela lei das malhas F5, a tensão no conjunto é a da fonte.

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $V_s$ | 6,0 | V | ✅ (2) |
| $R_{tot,0}$ | 300 000 | Ω | [1] |
| $I_0$ | A calcular | A | [2] |

**3. Substituição e cálculos**

$$
I_0=\frac{6,0\,\mathrm V}{300\,000\,\Omega}=2,0\times10^{-5}\,\mathrm A
$$

**4. Resultado [2]**

$$
\boxed{I_0=20\,\mu\mathrm A}
$$

**5. Ligação ao passo seguinte:** Usar a corrente em R1 para determinar a tensão de referência.

### 🟧 [3] Tensão real na resistência de 100 kΩ

**1. Fórmula original e isolamento da incógnita**

F3, formulário p. 1, (Y): 

$$
V=RI
$$

 Aplicada exclusivamente a $R_1$.

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $V_{real}$ | A calcular | V | [3] |
| $R_1$ | 100 000 | Ω | ✅ (1) |
| $I_0$ | $2,0	imes10^{-5}$ | A | [2] |

**3. Substituição e cálculos**

$$
V_{real}=100\,000\,\Omega\times2,0\times10^{-5}\,\mathrm A=2,0\,\mathrm V
$$

**4. Resultado [3]**

$$
\boxed{V_{real}=2,0\,\mathrm V}
$$

**5. Ligação ao passo seguinte:** Esta tensão é a referência para ambas as percentagens.

### Parte II — Primeiro voltímetro (100 kΩ)

O instrumento é ligado entre A e B, os mesmos dois nós de $R_1$. Os dois elementos ficam em paralelo; têm a mesma tensão, mas a corrente da fonte divide-se. O conjunto equivalente fica em série com $R_2$. Não se pode somar diretamente $R_{V1}$ e $R_1$.

### 🟧 [4] Resistência equivalente do paralelo 1

**1. Fórmula original e isolamento da incógnita**

F2, formulário p. 1, (Y), (Z): 

$$
\frac1{R_{eq}}=\sum_i\frac1{R_i}
$$

 Para dois ramos: 

$$
\frac1{R_{p1}}=\frac1{R_1}+\frac1{R_{V1}}\quad\Rightarrow\quad R_{p1}=\frac{R_1R_{V1}}{R_1+R_{V1}}
$$

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $R_{p1}$ | A calcular | Ω | [4] |
| $R_1$ | 100 000 | Ω | ✅ (1) |
| $R_{V1}$ | 100 000 | Ω | ✅ (4) |
| $i$ | Dois ramos | — | Topologia |

**3. Substituição e cálculos**

$$
\frac1{R_{p1}}=\frac1{100\,000\,\Omega}+\frac1{100\,000\,\Omega}
$$

 

$$
\frac1{R_{p1}}=2,0\times10^{-5}\,\Omega^{-1}\quad\Rightarrow\quad R_{p1}=50\,000\,\Omega
$$

**4. Resultado [4]**

$$
\boxed{R_{p1}=50\,000\,\Omega}
$$

**5. Ligação ao passo seguinte:** Substituir o paralelo por uma única resistência equivalente, sem mudar os terminais A e B.

### 🟧 [5] Resistência total com o voltímetro 1

**1. Fórmula original e isolamento da incógnita**

F1, formulário p. 1, (Y): 

$$
R_{eq}=\sum_i R_i\quad\Rightarrow\quad R_{tot,1}=R_2+R_{p1}
$$

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $R_{tot,1}$ | A calcular | Ω | [5] |
| $R_2$ | 200 000 | Ω | ✅ (3) |
| $R_{p1}$ | 50 000 | Ω | [4] |
| $i$ | Dois elementos | — | Topologia |

**3. Substituição e cálculos**

$$
R_{tot,1}=200\,000\,\Omega+50\,000\,\Omega=250\,000\,\Omega
$$

**4. Resultado [5]**

$$
\boxed{R_{tot,1}=250\,000\,\Omega}
$$

**5. Ligação ao passo seguinte:** Calcular a corrente da fonte, que atravessa R2 antes de se dividir.

### 🟧 [6] Corrente total com o voltímetro 1

**1. Fórmula original e isolamento da incógnita**

F3, formulário p. 1, (X), (Y): 

$$
V=RI\quad\Rightarrow\quad I_{s1}=\frac{V_s}{R_{tot,1}}
$$

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $I_{s1}$ | A calcular | A | [6] |
| $V_s$ | 6,0 | V | ✅ (2) |
| $R_{tot,1}$ | 250 000 | Ω | [5] |

**3. Substituição e cálculos**

$$
I_{s1}=\frac{6,0\,\mathrm V}{250\,000\,\Omega}=2,4\times10^{-5}\,\mathrm A
$$

**4. Resultado [6]**

$$
\boxed{I_{s1}=24\,\mu\mathrm A}
$$

**5. Ligação ao passo seguinte:** Determinar a tensão comum do paralelo; esta corrente não é a corrente individual em R1.

### 🟧 [7] Tensão medida pelo voltímetro 1

**1. Fórmula original e isolamento da incógnita**

F3, formulário p. 1, (Y), (Z), (W): 

$$
V=RI\quad\Rightarrow\quad V_{med,1}=R_{p1}I_{s1}
$$

 A tensão do equivalente é a mesma que a de cada ramo original, porque os terminais são os mesmos.

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $V_{med,1}$ | A calcular | V | [7] |
| $R_{p1}$ | 50 000 | Ω | [4] |
| $I_{s1}$ | $2,4	imes10^{-5}$ | A | [6] |

**3. Substituição e cálculos**

$$
V_{med,1}=50\,000\,\Omega\times2,4\times10^{-5}\,\mathrm A=1,2\,\mathrm V
$$

**4. Resultado [7]**

$$
\boxed{V_{med,1}=1,2\,\mathrm V}
$$

**5. Ligação ao passo seguinte:** Comparar com os 2,0 V do circuito sem instrumento.

### 🟧 [8] Desvio percentual do primeiro voltímetro

**1. Fórmula original e isolamento da incógnita**

M1, definição matemática: 

$$
\delta_1=\frac{V_{med,1}-V_{real}}{V_{real}}\times100\%,\quad D_1=|\delta_1|
$$

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $V_{med,1}$ | 1,2 | V | [7] |
| $V_{real}$ | 2,0 | V | [3] |
| $\delta_1,D_1$ | A calcular | % | [8] |
| 100 | 100 | — | Conversão percentual |

**3. Substituição e cálculos**

$$
\delta_1=\frac{1,2-2,0}{2,0}\times100\%=\frac{-0,8}{2,0}\times100\%=-40\%
$$

 

$$
D_1=|-40\%|=40\%
$$

**4. Resultado [8]**

$$
\boxed{D_1=40\%}
$$

**5. Ligação ao passo seguinte:** Retirar o primeiro voltímetro e repetir a análise para o segundo, sem alterar a referência [3].

**Resposta do primeiro caso:** 40% abaixo do valor real. Coincide com o professor.

### Parte III — Segundo voltímetro (10,0 MΩ)

O primeiro voltímetro já não está ligado. A topologia é idêntica à do caso anterior, mas o segundo instrumento oferece uma resistência interna muito maior.

### 🟧 [9] Resistência equivalente do paralelo 2

**1. Fórmula original e isolamento da incógnita**

F2, formulário p. 1, (Y), (Z): 

$$
\frac1{R_{eq}}=\sum_i\frac1{R_i}
$$

 Para dois ramos: 

$$
\frac1{R_{p2}}=\frac1{R_1}+\frac1{R_{V2}}\quad\Rightarrow\quad R_{p2}=\frac{R_1R_{V2}}{R_1+R_{V2}}
$$

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $R_{p2}$ | A calcular | Ω | [9] |
| $R_1$ | 100 000 | Ω | ✅ (1) |
| $R_{V2}$ | 10 000 000 | Ω | ✅ (5) |
| $i$ | Dois ramos | — | Topologia |

**3. Substituição e cálculos**

$$
\frac1{R_{p2}}=\frac1{100\,000\,\Omega}+\frac1{10\,000\,000\,\Omega}
$$

 

$$
\frac1{R_{p2}}=10^{-5}+10^{-7}=1,01\times10^{-5}\,\Omega^{-1}
$$

 

$$
R_{p2}=\frac{10\,000\,000}{101}\,\Omega=99\,009,900990\ldots\,\Omega
$$

**4. Resultado [9]**

$$
\boxed{R_{p2}=99\,009,900990\ldots\,\Omega}
$$

**5. Ligação ao passo seguinte:** Substituir o paralelo por uma única resistência equivalente, sem mudar os terminais A e B.

### 🟧 [10] Resistência total com o voltímetro 2

**1. Fórmula original e isolamento da incógnita**

F1, formulário p. 1, (Y): 

$$
R_{eq}=\sum_iR_i\quad\Rightarrow\quad R_{tot,2}=R_2+R_{p2}
$$

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $R_{tot,2}$ | A calcular | Ω | [10] |
| $R_2$ | 200 000 | Ω | ✅ (3) |
| $R_{p2}$ | $10\,000\,000/101$ | Ω | [9], valor exato |
| $i$ | Dois elementos | — | Topologia |

**3. Substituição e cálculos**

$$
R_{tot,2}=200\,000+\frac{10\,000\,000}{101}=\frac{30\,200\,000}{101}\,\Omega
$$

 

$$
R_{tot,2}=299\,009,900990\ldots\,\Omega
$$

**4. Resultado [10]**

$$
\boxed{R_{tot,2}=299\,009,900990\ldots\,\Omega}
$$

**5. Ligação ao passo seguinte:** Calcular a corrente total mantendo a fração exata.

### 🟧 [11] Corrente total com o voltímetro 2

**1. Fórmula original e isolamento da incógnita**

F3, formulário p. 1, (X), (Y): 

$$
V=RI\quad\Rightarrow\quad I_{s2}=\frac{V_s}{R_{tot,2}}
$$

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $I_{s2}$ | A calcular | A | [11] |
| $V_s$ | 6,0 | V | ✅ (2) |
| $R_{tot,2}$ | $30\,200\,000/101$ | Ω | [10] |

**3. Substituição e cálculos**

$$
I_{s2}=\frac{6,0\,\mathrm V}{(30\,200\,000/101)\,\Omega}=\frac{606}{30\,200\,000}\,\mathrm A
$$

 

$$
I_{s2}=2,0066225166\ldots\times10^{-5}\,\mathrm A
$$

**4. Resultado [11]**

$$
\boxed{I_{s2}\approx20,066225166\,\mu\mathrm A}
$$

**5. Ligação ao passo seguinte:** Calcular a tensão entre A e B, conservando a fração.

### 🟧 [12] Tensão medida pelo voltímetro 2

**1. Fórmula original e isolamento da incógnita**

F3, formulário p. 1, (Y), (Z), (W): 

$$
V=RI\quad\Rightarrow\quad V_{med,2}=R_{p2}I_{s2}
$$

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $V_{med,2}$ | A calcular | V | [12] |
| $R_{p2}$ | $10\,000\,000/101$ | Ω | [9] |
| $I_{s2}$ | $606/30\,200\,000$ | A | [11] |

**3. Substituição e cálculos**

$$
V_{med,2}=\frac{10\,000\,000}{101}\,\Omega\times\frac{606}{30\,200\,000}\,\mathrm A
$$

 

$$
V_{med,2}=\frac{300}{151}\,\mathrm V=1,986754966887\ldots\,\mathrm V
$$

**4. Resultado [12]**

$$
\boxed{V_{med,2}=1,986754966887\ldots\,\mathrm V}
$$

**5. Ligação ao passo seguinte:** Não arredondar para 1,99 V antes de calcular o desvio.

### 🟧 [13] Desvio percentual do segundo voltímetro

**1. Fórmula original e isolamento da incógnita**

M1, definição matemática: 

$$
\delta_2=\frac{V_{med,2}-V_{real}}{V_{real}}\times100\%,\quad D_2=|\delta_2|
$$

**2. Valores e origem**

| Símbolo | Valor | Unidade | Origem |
| --- | --- | --- | --- |
| $V_{med,2}$ | $300/151$ | V | [12] |
| $V_{real}$ | 2,0 | V | [3] |
| $\delta_2,D_2$ | A calcular | % | [13] |
| 100 | 100 | — | Conversão percentual |

**3. Substituição e cálculos**

$$
\delta_2=\frac{300/151-2}{2}\times100\%=\frac{-2/151}{2}\times100\%=-\frac{100}{151}\%
$$

 

$$
\delta_2=-0,6622516556\ldots\%\quad\Rightarrow\quad D_2=0,6622516556\ldots\%
$$

**4. Resultado [13]**

$$
\boxed{D_2\approx0,66\%}
$$

**5. Ligação ao passo seguinte:** Comparar com a resposta do professor e verificar o circuito.

**Resposta do segundo caso:** aproximadamente 0,66% abaixo do valor real (ou 0,7% com uma casa decimal).

**Comparação com o professor:** o enunciado apresenta 0,5%. É possível reproduzir esse valor se arredondarmos antecipadamente $V_{med,2}$ para 1,99 V:

$$
D_{2,\mathrm{arred}}=\frac{2,00-1,99}{2,00}\times100\%=0,5\%.
$$

Essa diferença é compatível com arredondamento intermédio, mas não sabemos se foi efetivamente o procedimento do professor. Sem arredondamento intermédio, o resultado é 0,66225…%. Não existe no enunciado indicação de um voltímetro com resolução de 0,01 V que obrigue a fazer esse arredondamento. Por isso, a resposta física do modelo é **0,66%**, não 0,5%.

## 7. Verificação e interpretação física

### Verificação das leis de Kirchhoff

F4 e F5, formulário p. 1, e F3 (lei de Ohm). Nos nós, a corrente da fonte é a soma das correntes em R1 e no voltímetro; na malha, a tensão da fonte é a soma das duas quedas de tensão. As correntes e tensões abaixo são verificações posteriores dos resultados, não dados diretos.

| Símbolo | Valor no caso 1 | Valor no caso 2 | Unidade e origem |
|---|---|---|---|
| $I_s$ | 24 | 20,066225… | µA, [6], [11] |
| $V_{AB}$ | 1,2 | 1,986754… | V, [7], [12] |
| $R_1$ | 100 000 | 100 000 | Ω, ✅ (1) |
| $R_V$ | 100 000 | 10 000 000 | Ω, ✅ (4), (5) |
| $R_2$ | 200 000 | 200 000 | Ω, ✅ (3) |
| $V_s$ | 6,0 | 6,0 | V, ✅ (2) |
| $I_{R1},I_V,V_{R2}$ | A verificar | A verificar | A, A, V |

Pela lei de Ohm, $I_{R1}=V_{AB}/R_1$ e $I_V=V_{AB}/R_V$.

- Caso 1: $I_{R1}=1,2/100\,000=12\,\mu\mathrm A$ e $I_V=1,2/100\,000=12\,\mu\mathrm A$. Soma: $24\,\mu\mathrm A$, igual a [6]. Pela lei de Ohm, $V_{R2}=200\,000\times24\times10^{-6}=4,8\,\mathrm V$. Lei das malhas: $6,0-4,8-1,2=0$ V.
- Caso 2: $I_{R1}=(300/151)/100\,000=19,86754967\ldots\,\mu\mathrm A$ e $I_V=(300/151)/10\,000\,000=0,198675497\ldots\,\mu\mathrm A$. Soma: $20,066225166\ldots\,\mu\mathrm A$, igual a [11]. $V_{R2}=200\,000\times I_{s2}=606/151\,\mathrm V$. Lei das malhas: $6-(606/151)-(300/151)=0$ V.

### Verificação por dedução algébrica independente das contas intermédias

Partindo de F1, F2 e F3, a corrente da fonte é $I_s=V_s/(R_2+R_p)$ e a tensão medida é $V_{med}=R_p I_s$, sendo $R_p=R_1R_V/(R_1+R_V)$. Sem voltímetro, $V_{real}=V_s R_1/(R_1+R_2)$. São deduções, não fórmulas novas a memorizar.

Substituindo essas expressões na definição M1 e simplificando (todas as resistências são positivas):

$$
\frac{D}{100\%}=1-\frac{V_{med}}{V_{real}}=\frac{R_1R_2}{R_1R_2+R_V(R_1+R_2)}.
$$

| Símbolo | Valor | Unidade/origem |
|---|---|---|
| $R_1$ | 100 | kΩ, ✅ (1) |
| $R_2$ | 200 | kΩ, ✅ (3) |
| $R_V$ | 100 ou 10 000 | kΩ, ✅ (4), (5) |
| $D$ | A confirmar | %, [8], [13] |

É lícito usar kΩ nesta razão porque o fator de conversão quadrático cancela-se no numerador e denominador.

$$
D_1=\frac{100\times200}{100\times200+100(100+200)}\times100\%=40\%
$$

$$
D_2=\frac{100\times200}{100\times200+10\,000(100+200)}\times100\%=\frac{100}{151}\%\approx0,66225\%.
$$

### Unidades, sinais e caso limite

- $\Omega+\Omega=\Omega$ (série); $1/\Omega+1/\Omega=1/\Omega$ (paralelo).
- Pela lei de Ohm, V/Ω = A e Ω·A = V. Na comparação percentual, V/V é adimensional.
- As tensões medidas são positivas no referencial do esquema, mas os desvios com sinal são negativos: as duas leituras subestimam a tensão real.
- O voltímetro de 100 kΩ tem resistência igual à de R1, desviando uma parte substancial da corrente. O de 10 MΩ tem resistência 100 vezes maior que R1 e desvia muito menos corrente.
- Quando $R_V\to\infty$, pela associação em paralelo $1/R_p=1/R_1+1/R_V\to1/R_1$, ou seja, $R_p\to R_1$. A montagem regressa ao circuito sem instrumento e o desvio tende para zero. Isto confirma o modelo do voltímetro ideal da sebenta (p. 7, diap. 25).

## 8. Resumo para o exame

**Matéria?** Circuitos de corrente contínua, associação de resistências, lei de Ohm, efeito de carga de instrumentos de medida.

**Fórmulas?** Série $R_{eq}=\sum_iR_i$, paralelo $1/R_{eq}=\sum_i1/R_i$, lei de Ohm $V=RI$, leis de Kirchhoff (formulário p. 1). Desvio relativo: definição matemática, não fórmula física adicional.

**Hipóteses?** Fonte ideal, resistências constantes, cada instrumento ligado separadamente em paralelo, sem erro adicional de calibração.

| Grandeza | Sem voltímetro | Voltímetro 1 | Voltímetro 2 |
|---|---|---|---|
| Tensão em R1 | 2,0 V [3] | 1,2 V [7] | 1,986754… V [12] |
| Desvio em módulo | — | **40% [8]** | **0,66% [13]** |
| Professor | — | 40% (coincide) | 0,5% (reproduzível por arredondamento intermédio) |

**O que memorizar?** Um voltímetro é ligado em paralelo; idealmente a resistência interna é infinita. Um amperímetro é ligado em série; idealmente a resistência interna é nula. Identificar os nós antes de reduzir o circuito, calcular primeiro a tensão sem instrumento e só arredondar no final. Corrente total e corrente individual num ramo paralelo não são a mesma coisa.

## 9. Ficheiros e pré-visualização

Este Markdown utiliza um caminho relativo para o PNG, que acompanha o ficheiro no ZIP. A versão JPEG é uma alternativa de visualização. Extraia todos os ficheiros para a mesma pasta, abra o Markdown no VS Code e pressione **Ctrl + Shift + V**. As expressões usam delimitadores LaTeX `$...$` e `

$$
...
$$

`.

**Fontes consultadas:** `Formulário.pdf`, p. 1; `Aula 4_5.pdf`, p. 2 (diap. 6), p. 3 (diap. 10–12), p. 7 (diap. 25); enunciado e figura do exercício 10.
