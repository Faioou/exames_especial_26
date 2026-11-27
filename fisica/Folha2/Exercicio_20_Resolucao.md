![alt text](image-9.png)
![alt text](image-8.png)

*Física Aplicada — Temática 2: circuitos elétricos em corrente contínua. Resolução para estudo e preparação de exame.*

## 1. Leitura do esquema

O circuito tem três ramos entre os nós A e B. O ramo esquerdo contém uma fonte de 10 V e uma resistência de 6 Ω; o central contém uma resistência de 2 Ω; o direito contém uma resistência de 1 Ω, uma fonte de 14 V e duas resistências de 6 Ω em paralelo. Designa-se por E o nó inferior direito (não confundir com a força eletromotriz, que se representa por $\mathcal E$).

Um **nó** é um ponto de ligação onde pode haver divisão de corrente. Um **ramo** é um percurso entre nós; uma **malha** é um percurso fechado. As setas $I_1,I_2,I_3$ são as referências da figura, não a garantia dos sentidos reais. Uma corrente negativa significa que circula no sentido contrário à seta escolhida.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou elemento da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Considere o circuito elétrico representado na figura» | Duas fontes, resistências e nós comuns A e B | Lei de Ohm e leis dos nós e das malhas de Kirchhoff |
| Figura: «10 V» | ✅ (1) $\mathcal E_L=10\,\mathrm V$; placa longa em D, curta em A | Ao atravessar A → D há subida de potencial de 10 V |
| Figura: «14 V» | ✅ (2) $\mathcal E_R=14\,\mathrm V$; placa longa em C, curta em E | Ao atravessar E → C há subida de potencial de 14 V |
| Figura: «6 Ω» no ramo esquerdo | ✅ (3) $R_L=6\,\Omega$ | Queda de potencial pela lei de Ohm |
| Figura: «2 Ω» no ramo central | ✅ (4) $R_M=2\,\Omega$ | Queda de potencial pela lei de Ohm |
| Figura: «1 Ω» no ramo direito | ✅ (5) $R_T=1\,\Omega$ | Resistência em série com o conjunto equivalente inferior direito |
| Figura: «6 Ω» no paralelo inferior direito, em cima | ✅ (6) $R_P=6\,\Omega$ | Comparar os nós de ligação: B e E |
| Figura: «6 Ω» no paralelo inferior direito, em baixo | ✅ (7) $R_Q=6\,\Omega$ | Mesmo par de nós B e E: associação em paralelo |
| Figura: setas $I_1,I_2,I_3$ | ✅ (8) $I_1$: B → A; $I_2$: A → D → B; $I_3$: B → E → C → A (total no conjunto paralelo) | Escrever os sinais da lei dos nós e das quedas de potencial |
| «A resistência equivalente do ramo da fonte de 14 V» | 🟧 [2] $R_R$ a calcular, após 🟧 [1] $R_{PQ}$ | Primeiro paralelo, depois série; não incluir as outras resistências |
| «As correntes $I_1$, $I_2$ e $I_3$» | 🟧 [3], [4], [5] correntes algébricas a calcular | Três equações independentes: um nó e duas malhas |
| «A tensão elétrica entre os pontos C e D» | 🟧 [7] $V_{CD}=V_C-V_D$ a calcular, após 🟧 [6] $V_{CA}$ | Diferença de potencial com ordem definida; lei de Ohm e soma de variações |

### 2.1. Confirmação nas sebentas

- **Aula 4_5.pdf, p. 2 do PDF, diapositivos 5 e 6:** lei de Ohm e resistência de um condutor.
- **Aula 4_5.pdf, p. 3 do PDF, diapositivo 9:** força eletromotriz e tensão aos terminais da bateria. A tensão é igual à f.e.m. se a resistência interna for nula.
- **Aula 4_5.pdf, p. 3, diapositivo 10:** lei dos nós (corrente que entra igual à que sai) e lei das malhas (soma algébrica das variações de potencial igual a zero).
- **Aula 4_5.pdf, p. 3, diapositivos 11 e 12:** resistências em série e em paralelo, respetivamente.

As páginas são as do ficheiro PDF, não os números dos diapositivos. As fórmulas físicas usadas adiante encontram-se todas no **Formulário.pdf, p. 1**. As relações adicionais são deduções algébricas destas fórmulas e leituras da figura.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fontes ideais, sem resistência interna | A figura só indica as tensões e resistências exteriores | Usar 10 V e 14 V como diferenças de potencial fixas nos terminais |
| (Y) | Fios ideais e resistências óhmicas constantes | Modelo de circuito concentrado apresentado na sebenta | Considerar cada nó equipotencial e aplicar lei de Ohm |
| (Z) | Regime estacionário de corrente contínua | Fontes representadas por símbolos de bateria e rede apenas resistiva; procura-se uma corrente de cada ramo | Aplicar as leis de Kirchhoff no modelo indicado |

Não é a ausência de um tempo no enunciado que prova o regime estacionário: trata-se do modelo habitual de uma rede resistiva alimentada por fontes contínuas. A indicação de 10 V e 14 V é direta; a idealidade das fontes é uma hipótese. Sem as resistências internas, não seria possível corrigir o modelo para fontes reais.

O sentido de referência das correntes está fornecido pela figura ✅ (8); não é uma hipótese sobre os sentidos reais. O nó E e os nomes das resistências são escolhas de notação didática.

## 4. Fórmulas do formulário e unidades

### 4.1. Resistências em paralelo — Formulário.pdf, p. 1

$$
\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}
$$

Justificação: ✅ (6), (7), a figura liga os dois resistores aos mesmos nós B e E. Hipóteses (Y), (Z). Os dois têm a mesma diferença de potencial, mas as correntes dividem-se.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente | Ω |
| $R_i$ | Resistência de cada elemento | Ω |
| $i$ | Índice de soma | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_{eq}=R_{PQ}$ | Ω | Ω | 🟧 [1] a calcular |
| $R_P$ | Ω | Ω | 6 ✅ (6) |
| $R_Q$ | Ω | Ω | 6 ✅ (7) |
| $i$ | — | — | Dois elementos P e Q |

### 4.2. Resistências em série — Formulário.pdf, p. 1

$$
R_{eq}=\sum_iR_i
$$

Justificação: ✅ (5), (6), (7). Depois de substituir o paralelo por um único elemento, a corrente total $I_3$ atravessa a resistência superior e o equivalente inferior. A fonte ideal não acrescenta resistência (X). Hipóteses (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente | Ω |
| $R_i$ | Resistência de cada elemento | Ω |
| $i$ | Índice de soma | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_{eq}=R_R$ | Ω | Ω | 🟧 [2] a calcular |
| $R_T$ | Ω | Ω | 1 ✅ (5) |
| $R_{PQ}$ | Ω | Ω | 🟧 [1] a calcular |
| $i$ | — | — | Dois elementos equivalentes |

### 4.3. Lei de Ohm — Formulário.pdf, p. 1

$$
V=RI
$$

Justificação: as resistências ✅ (3) a (7) e as correntes de referência ✅ (8). Hipóteses (Y), (Z). Para uma resistência atravessada no sentido de referência da corrente, a variação de potencial (final menos inicial) é $-RI$; no sentido contrário é $+RI$. Isto decorre de $V=RI$ tomando V como a queda no sentido da corrente de referência.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial nos terminais | V |
| $R$ | Resistência | Ω |
| $I$ | Corrente algébrica | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V$ | V | V | Quedas $R_L I_2$, $R_M I_1$, $R_R I_3$; $V_{CA}$ 🟧 [6] a calcular |
| $R$ | Ω | Ω | $R_L=6$ ✅ (3); $R_M=2$ ✅ (4); $R_T=1$ ✅ (5); $R_R$ 🟧 [2] a calcular |
| $I$ | A | A | $I_1,I_2,I_3$ 🟧 [3], [4], [5] a calcular |

### 4.4. Lei dos nós de Kirchhoff — Formulário.pdf, p. 1

$$
\sum_i I_i=0
$$

Justificação: ✅ (8); A é nó de união dos três ramos. Hipóteses (Y), (Z). Convenciona-se corrente que entra positiva, corrente que sai negativa. Não se somam apenas os módulos.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_i$ | Corrente algébrica em cada ramo | A |
| $i$ | Índice do ramo | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_1$ | A | A | 🟧 [3] a calcular; entra em A |
| $I_2$ | A | A | 🟧 [4] a calcular; sai de A |
| $I_3$ | A | A | 🟧 [5] a calcular; entra em A |
| $i$ | — | — | Três ramos de A |

### 4.5. Lei das malhas de Kirchhoff — Formulário.pdf, p. 1

$$
\sum_i V_i=0
$$

Justificação: existem dois percursos fechados independentes, com fontes ✅ (1), (2) e resistências ✅ (3) a (7). Hipóteses (X), (Y), (Z). A variação de potencial de uma fonte ideal é positiva ao passar de − para + e negativa ao passar de + para −. Nas resistências usa-se a lei de Ohm com os sinais do percurso. O sentido de percurso da malha pode ser escolhido livremente, mas tem de ser mantido ao longo da equação.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de potencial em cada elemento | V |
| $i$ | Índice dos elementos da malha | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_i$ nas fontes | V | V | $+10$ no percurso A → D ✅ (1); $+14$ no percurso E → C ✅ (2) |
| $V_i$ nas resistências | V | V | $\pm RI$, lei de Ohm, com valores das resistências ✅ (3)–(7) e 🟧 [2]; correntes a calcular |
| $i$ | — | — | Elementos de cada percurso fechado |

## 5. Unidades, incógnitas e organização por componente

Todos os valores numéricos já estão em unidades SI (V, Ω, A). Não há conversões de prefixos. A relação $1\,\Omega=1\,\mathrm{V/A}$ resulta da lei de Ohm.

### 5.1. Fonte esquerda

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| F.e.m. | $\mathcal E_L$ | ✅ (1) 10 V | Nenhuma | 10 V |
| Polaridade | — | ✅ (1) | Placa longa positiva | D positivo, A negativo |
| Corrente | $I_2$ | ✅ (8), 🟧 [4] | Kirchhoff | A calcular |

### 5.2. Resistência esquerda

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Resistência | $R_L$ | ✅ (3) 6 Ω | Nenhuma | 6 Ω |
| Corrente | $I_2$ | 🟧 [4] | Mesma corrente da fonte esquerda | A calcular |

### 5.3. Resistência central

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Resistência | $R_M$ | ✅ (4) 2 Ω | Nenhuma | 2 Ω |
| Corrente | $I_1$ | 🟧 [3] | Kirchhoff | A calcular |

### 5.4. Fonte direita

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| F.e.m. | $\mathcal E_R$ | ✅ (2) 14 V | Nenhuma | 14 V |
| Polaridade | — | ✅ (2) | Placa longa positiva | C positivo, E negativo |
| Corrente | $I_3$ | 🟧 [5] | Kirchhoff | A calcular |

### 5.5. Resistência superior direita

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Resistência | $R_T$ | ✅ (5) 1 Ω | Nenhuma | 1 Ω |
| Corrente | $I_3$ | 🟧 [5] | Mesmo ramo da fonte direita | A calcular |
| Tensão | $V_{CA}$ | 🟧 [6] | Lei de Ohm | A calcular |

### 5.6. Resistência inferior direita superior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Resistência | $R_P$ | ✅ (6) 6 Ω | Nenhuma | 6 Ω |
| Nós | — | Figura | Leitura dos fios | B e E |

### 5.7. Resistência inferior direita inferior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Resistência | $R_Q$ | ✅ (7) 6 Ω | Nenhuma | 6 Ω |
| Nós | — | Figura | Leitura dos fios | B e E |

### 5.8. Conjuntos e respostas

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Paralelo inferior direito | $R_{PQ}$ | ✅ (6), (7) | Associação em paralelo | 🟧 [1] a calcular |
| Ramo direito | $R_R$ | ✅ (5), 🟧 [1] | Associação em série | 🟧 [2] a calcular |
| Corrente central | $I_1$ | Figura ✅ (8) | Resolver sistema | 🟧 [3] a calcular |
| Corrente esquerda | $I_2$ | Figura ✅ (8) | Resolver sistema | 🟧 [4] a calcular |
| Corrente direita | $I_3$ | Figura ✅ (8) | Resolver sistema | 🟧 [5] a calcular |
| Tensão superior direita | $V_{CA}$ | ✅ (5), 🟧 [5] | Lei de Ohm | 🟧 [6] a calcular |
| Tensão pedida | $V_{CD}$ | ✅ (1), 🟧 [6] | Soma de diferenças de potencial | 🟧 [7] a calcular |

---

## 6. Resolução passo a passo

# Alínea a) Resistência equivalente do ramo da fonte de 14 V

### 🟧 [1] Equivalente das duas resistências de 6 Ω

**Objetivo:** substituir apenas o conjunto B–E por uma resistência equivalente. Os dois elementos partilham os mesmos nós; o facto de estarem desenhados um acima do outro não é a razão do paralelo. A razão são os nós comuns.

**Fórmula original (Formulário.pdf, p. 1):**

$$\frac1{R_{eq}}=\sum_i\frac1{R_i}$$

Aplicação de ✅ (6), (7), hipóteses (Y), (Z).

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R_{eq}=R_{PQ}$ | A calcular | Ω | 🟧 [1] |
| $R_P$ | 6 | Ω | ✅ (6) |
| $R_Q$ | 6 | Ω | ✅ (7) |
| $i$ | P, Q | — | Dois resistores |

**Substituição:**

$$\frac1{R_{PQ}}=\frac1{6\,\Omega}+\frac1{6\,\Omega}$$

**Cálculos:**

$$\frac1{R_{PQ}}=\frac{2}{6}\,\Omega^{-1}=\frac13\,\Omega^{-1}$$

Invertendo ambos os membros:

$$\boxed{R_{PQ}=3\,\Omega}$$

**Resultado [1]:** 3 Ω, inferior a cada uma das resistências de 6 Ω, como se espera de uma associação em paralelo.

**Próximo passo:** juntar este equivalente à resistência superior de 1 Ω.

### 🟧 [2] Resistência equivalente do ramo direito

**Objetivo:** obter a resistência total do ramo A–C–E–B que contém a fonte de 14 V. Após a redução do paralelo, ambos os elementos resistivos conduzem a corrente total $I_3$. Não há derivação para fora desse ramo nos nós C e E. A fonte ideal não introduz resistência própria.

**Fórmula original (Formulário.pdf, p. 1):**

$$R_{eq}=\sum_i R_i$$

Aplicação de ✅ (5), [1] e hipóteses (X), (Y), (Z).

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R_{eq}=R_R$ | A calcular | Ω | 🟧 [2] |
| $R_T$ | 1 | Ω | ✅ (5) |
| $R_{PQ}$ | 3 | Ω | 🟧 [1] |
| $i$ | T, PQ | — | Dois equivalentes em série |

**Substituição e cálculo:**

$$R_R=R_T+R_{PQ}=1\,\Omega+3\,\Omega=4\,\Omega$$

**Resposta da alínea a) [2]:**

$$\boxed{R_R=4\,\Omega}$$

Coincide exatamente com a resposta do professor. Não se trata da resistência equivalente de todo o circuito. O ramo continua a conter a fonte de 14 V.

**Próximo passo:** usar $R_R$ nas equações das malhas. Não aplicar simplesmente $I_3=14/4$, pois existe uma segunda fonte e um ramo central que determinam a tensão entre A e B.

---

# Alínea b) Correntes $I_1$, $I_2$ e $I_3$

### 🟧 [3] Determinar a corrente central $I_1$ por um sistema de equações

**Objetivo:** construir três equações com as três incógnitas e isolar primeiro $I_1$.

**Fórmulas originais (Formulário.pdf, p. 1):**

$$\sum_i I_i=0,\qquad \sum_i V_i=0,\qquad V=RI$$

Aplicação de ✅ (1)–(8), [2], hipóteses (X), (Y), (Z). A lei dos nós e das malhas está explicada no diapositivo 10 da Aula 4_5.pdf (p. 3).

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I_1$ | A calcular | A | 🟧 [3]; referência B → A |
| $I_2$ | A calcular | A | 🟧 [4]; referência A → D → B |
| $I_3$ | A calcular | A | 🟧 [5]; referência B → E → C → A |
| $\mathcal E_L$ | 10 | V | ✅ (1) |
| $\mathcal E_R$ | 14 | V | ✅ (2) |
| $R_L$ | 6 | Ω | ✅ (3) |
| $R_M$ | 2 | Ω | ✅ (4) |
| $R_R$ | 4 | Ω | 🟧 [2] |
| $V_i$ | Subidas nas fontes e quedas $RI$ | V | A determinar pelas equações |
| $i$ | Índice de soma | — | Ramos ou elementos percorridos |

**1. Lei dos nós no ponto A.** Pelas setas fornecidas, $I_1$ e $I_3$ entram; $I_2$ sai.

$$\underbrace{I_1+I_3-I_2}_{\sum_i I_i}=0$$

$$\boxed{I_2=I_1+I_3}\tag{N}$$

**2. Malha esquerda: A → D → B → A.**

| Percurso | Elemento | Variação de potencial | Razão do sinal |
|---|---|---|---|
| A → D | Fonte de 10 V | $+\mathcal E_L$ | Terminal − para + |
| D → B | Resistência $R_L$ | $-R_L I_2$ | Mesmo sentido de referência de $I_2$ |
| B → A | Resistência $R_M$ | $-R_M I_1$ | Mesmo sentido de referência de $I_1$ |

Pela lei das malhas:

$$+\mathcal E_L-R_L I_2-R_M I_1=0$$

Substituição, com unidades:

$$10\,\mathrm V-(6\,\Omega)I_2-(2\,\Omega)I_1=0$$

$$\boxed{2I_1+6I_2=10}\tag{L}$$

Na última linha, as correntes são expressas numericamente em ampere e as tensões em volt. Esta convenção mantém-se no sistema abaixo.

**3. Malha direita: B → E → C → A → B.**

| Percurso | Elemento | Variação de potencial | Razão do sinal |
|---|---|---|---|
| B → E | Equivalente $R_{PQ}$ | $-R_{PQ} I_3$ | Mesmo sentido de referência de $I_3$ |
| E → C | Fonte de 14 V | $+\mathcal E_R$ | Terminal − para + |
| C → A | Resistência $R_T$ | $-R_T I_3$ | Mesmo sentido de referência de $I_3$ |
| A → B | Resistência $R_M$ | $+R_M I_1$ | Oposto à referência B → A |

Pela lei das malhas:

$$-R_{PQ}I_3+\mathcal E_R-R_T I_3+R_M I_1=0$$

Usando $R_R=R_{PQ}+R_T$ de [2]:

$$\mathcal E_R-R_R I_3+R_M I_1=0$$

Substituição:

$$14\,\mathrm V-(4\,\Omega)I_3+(2\,\Omega)I_1=0$$

$$\boxed{-2I_1+4I_3=14}\tag{R}$$

**4. Resolução algébrica.** Juntamos as três equações:

$$\begin{cases} I_2=I_1+I_3\\ 2I_1+6I_2=10\\ -2I_1+4I_3=14\end{cases}$$

Substituindo (N) em (L):

$$2I_1+6(I_1+I_3)=10$$

$$8I_1+6I_3=10\tag{L'}$$

Para eliminar $I_3$ e encontrar primeiro $I_1$, multiplicamos (L') por 2 e (R) por 3 (operações algébricas, não fórmulas físicas).

$$\begin{aligned}16I_1+12I_3&=20\\ -6I_1+12I_3&=42\end{aligned}$$

Subtraindo a segunda equação à primeira:

$$22I_1=-22$$

$$\boxed{I_1=-1\,\mathrm A}$$

**Resultado [3]:** módulo de 1 A, sentido real A → B (para baixo). O sinal negativo indica que a corrente real é oposta à referência, não que exista uma intensidade física negativa.

**Próximo passo:** obter $I_2$ por (L), sem alterar as referências originais.

### 🟧 [4] Corrente $I_2$ no ramo esquerdo

**Objetivo:** determinar a corrente que percorre a fonte de 10 V e a resistência esquerda.

**Fórmulas originais (Formulário.pdf, p. 1):**

$$\sum_iV_i=0,\qquad V=RI$$

Da malha esquerda (L), já demonstrada em [3], resulta:

$$I_2=\frac{\mathcal E_L-R_M I_1}{R_L}$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I_2$ | A calcular | A | 🟧 [4] |
| $\mathcal E_L$ | 10 | V | ✅ (1) |
| $R_M$ | 2 | Ω | ✅ (4) |
| $I_1$ | −1 | A | 🟧 [3] |
| $R_L$ | 6 | Ω | ✅ (3) |
| $V_i$ | $+\mathcal E_L,-R_M I_1,-R_L I_2$ | V | Malha L |
| $i$ | Três elementos | — | Índice de soma |

**Substituição e cálculos:**

$$I_2=\frac{10\,\mathrm V-(2\,\Omega)(-1\,\mathrm A)}{6\,\Omega}=\frac{12\,\mathrm V}{6\,\Omega}$$

$$\boxed{I_2=2\,\mathrm A}$$

**Resultado [4]:** sentido real igual ao da seta, A → D → B. A corrente atravessa a fonte de 10 V de − para +.

**Próximo passo:** determinar $I_3$ pela lei dos nós.

### 🟧 [5] Corrente $I_3$ no ramo direito

**Objetivo:** determinar a corrente total da fonte de 14 V, antes ou depois da divisão no paralelo.

**Fórmula original (Formulário.pdf, p. 1):**

$$\sum_i I_i=0$$

Do nó A (N): $I_1+I_3-I_2=0$, logo $I_3=I_2-I_1$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I_3$ | A calcular | A | 🟧 [5] |
| $I_2$ | 2 | A | 🟧 [4] |
| $I_1$ | −1 | A | 🟧 [3] |
| $i$ | Três ramos | — | Índice de soma |

**Substituição e cálculo:**

$$I_3=2\,\mathrm A-(-1\,\mathrm A)=3\,\mathrm A$$

$$\boxed{I_3=3\,\mathrm A}$$

**Resultado [5]:** sentido real igual ao da seta: B → E → C → A (B → E é o conjunto paralelo, não cada corrente individual).

### Resposta da alínea b)

$$\boxed{I_1=-1\,\mathrm A,\qquad I_2=2\,\mathrm A,\qquad I_3=3\,\mathrm A}$$

| Corrente | Intensidade (módulo) | Sentido real | Comparação com o professor |
|---|---|---|---|
| $I_1$ | 1 A | A → B | Coincide |
| $I_2$ | 2 A | A → D → B | Coincide |
| $I_3$ | 3 A | B → E → C → A | Coincide |

**Próximo passo:** determinar a diferença de potencial entre C e D.

---

# Alínea c) Tensão elétrica entre C e D

Adotamos a convenção $V_{CD}=V_C-V_D$: potencial de C relativamente a D. Uma tensão negativa significa que C tem potencial inferior ao de D. Não é o mesmo que pedir o módulo da tensão.

### 🟧 [6] Tensão entre C e A

**Objetivo:** calcular a diferença de potencial no resistor de 1 Ω.

**Fórmula original (Formulário.pdf, p. 1):**

$$V=RI$$

Como $I_3$ circula realmente de C para A, C tem potencial superior a A. A queda no sentido da corrente é $V_{CA}=R_T I_3$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $V=V_{CA}$ | A calcular | V | 🟧 [6] |
| $R=R_T$ | 1 | Ω | ✅ (5) |
| $I=I_3$ | 3 | A | 🟧 [5] |

**Substituição e cálculo:**

$$V_{CA}=(1\,\Omega)(3\,\mathrm A)=3\,\mathrm V$$

$$\boxed{V_{CA}=+3\,\mathrm V}$$

**Resultado [6]:** o potencial de C é superior ao de A em 3 V. O próximo passo usa a fonte esquerda, cuja polaridade fixa $V_D-V_A=10\,\mathrm V$.

### 🟧 [7] Determinar $V_{CD}$

**Objetivo:** obter o potencial de C relativamente a D pelo caminho C–A–D.

**Fórmula original (Formulário.pdf, p. 1):**

$$\sum_i V_i=0$$

A soma das variações de potencial ao fechar um percurso é zero; equivalentemente, diferenças de potencial somam-se por cancelamento algébrico do potencial intermédio. Assim, pela definição de diferença de potencial e a lei das malhas:

$$\begin{aligned}V_{CD}&=V_C-V_D\\&=(V_C-V_A)+(V_A-V_D)\\&=V_{CA}+V_{AD}\end{aligned}$$

Da leitura da fonte ideal (X), ✅ (1), $V_{AD}=-\mathcal E_L$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $V_{CD}$ | A calcular | V | 🟧 [7] |
| $V_{CA}$ | +3 | V | 🟧 [6] |
| $V_{AD}$ | −10 | V | ✅ (1), terminal positivo em D, hipótese (X) |
| $\mathcal E_L$ | 10 | V | ✅ (1) |
| $V_A,V_C,V_D$ | Absolutos não necessários | V | Cancelam-se ou só interessam diferenças |
| $V_i,i$ | Variações do percurso, índice | V, — | Lei das malhas |

**Substituição e cálculo:**

$$V_{CD}=3\,\mathrm V-10\,\mathrm V=-7\,\mathrm V$$

**Resposta da alínea c) [7]:**

$$\boxed{V_{CD}=-7\,\mathrm V}$$

O potencial de C é 7 V inferior ao de D. Se fosse pedida $V_{DC}$, a resposta seria +7 V; se fosse pedida apenas a magnitude, seria 7 V. O resultado coincide exatamente com o do professor.

---

## 7. Verificação e interpretação

### 7.1. Lei dos nós e das malhas

Reutilizando as fórmulas do formulário, p. 1, e os resultados [1]–[5]:

| Verificação | Substituição com os valores obtidos | Resultado |
|---|---|---|
| Nó A, $\sum_i I_i=0$ | $(-1+3-2)\,\mathrm A$ | 0 A |
| Malha esquerda, $\sum_i V_i=0$ | $[10-6(2)-2(-1)]\,\mathrm V$ | 0 V |
| Malha direita, $\sum_i V_i=0$ | $[14-4(3)+2(-1)]\,\mathrm V$ | 0 V |

A corrente de 3 A que chega a A pelo ramo direito divide-se em 2 A para o ramo esquerdo e 1 A para baixo, no ramo central. A corrente que entra é igual à que sai. Isto confirma o sentido real de $I_1$.

### 7.2. Verificação por potenciais nodais

Escolha conveniente: $V_B=0\,\mathrm V$ (referência arbitrária, não um dado novo). Pela lei de Ohm ($V=RI$, Formulário.pdf, p. 1), usando os valores [1]–[5] e as polaridades ✅ (1), (2):

| Símbolo | Origem | Operação | Resultado de verificação |
|---|---|---|---|
| $V_A$ | $R_M=2\,\Omega$, [3] | $V_A=V_B-R_M I_1=0-2(-1)$ | 2 V |
| $V_D$ | ✅ (1), (X) | $V_D=V_A+10=2+10$ | 12 V |
| $V_E$ | [1], [5] | $V_E=V_B-R_{PQ} I_3=0-3(3)$ | −9 V |
| $V_C$ | ✅ (2), (X) | $V_C=V_E+14=-9+14$ | 5 V |
| $V_{CD}$ | Diferença dos potenciais anteriores | $5-12$ | −7 V |

A resistência inferior esquerda confirma também $V_D-V_B=12\,\mathrm V=(6\,\Omega)(2\,\mathrm A)$. A tensão de C para A é $5-2=3\,\mathrm V$, conforme [6].

### 7.3. Divisão da corrente no paralelo (verificação adicional, não pedida)

Fórmula original (Formulário.pdf, p. 1): $V=RI$. Pela equipotencialidade dos nós (Y), $V_{BE}=V_B-V_E=9\,\mathrm V$ em ambas as resistências. As incógnitas adicionais desta verificação são $I_P$ e $I_Q$; as resistências são ✅ (6), (7). Isolando $I=V/R$:

$$I_P=\frac{9\,\mathrm V}{6\,\Omega}=1,5\,\mathrm A,\qquad I_Q=\frac{9\,\mathrm V}{6\,\Omega}=1,5\,\mathrm A$$

Ambas circulam B → E. A soma $1,5+1,5=3\,\mathrm A$ confirma [5] e a lei dos nós. Estes valores não são novas respostas exigidas, mas uma confirmação da redução efetuada.

### 7.4. Unidades e coerência

- Soma de resistências em Ω; soma dos inversos em Ω⁻¹; corrente em A; tensão em V.
- Pela lei de Ohm, $\Omega\cdot\mathrm A=\mathrm V$ e $\mathrm V/\Omega=\mathrm A$.
- Não se deve somar diretamente as duas fontes e dividir por todas as resistências: existe uma derivação no ramo central.
- O paralelo diminui a resistência equivalente; o conjunto em série aumenta-a.
- Os sinais negativos nas respostas não representam módulos negativos. Indicam sentido contrário à referência (corrente) ou potencial inferior ao ponto de comparação (tensão).

## 8. Resumo para o exame

| Pergunta | O que identificar |
|---|---|
| Matéria? | «resistência equivalente», «correntes», «tensão entre pontos», figura com duas fontes e três ramos → circuitos resistivos e Kirchhoff |
| Fórmulas? | Formulário.pdf p. 1: $1/R_{eq}=\sum_i1/R_i$ (mesmos nós); $R_{eq}=\sum_iR_i$ (mesma corrente); $V=RI$ (resistências); $\sum_i I_i=0$ (nó); $\sum_iV_i=0$ (malha) |
| Hipóteses? | (X) fontes ideais; (Y) fios ideais e resistores óhmicos; (Z) regime estacionário contínuo |
| O que memorizar? | Placa longa = +; ler nós antes de reduzir; definir setas e percurso; fonte − → + soma; resistência no sentido da corrente subtrai $RI$; corrente negativa inverte o sentido de referência |

### Respostas por alínea

| Alínea | Resultado | Professor |
|---|---|---|
| a) | $R_R=4\,\Omega$ | Coincide |
| b) | $I_1=-1\,\mathrm A$, $I_2=2\,\mathrm A$, $I_3=3\,\mathrm A$ | Coincide |
| c) | $V_{CD}=-7\,\mathrm V$ | Coincide |

**Estratégia de exame:** reduzir os paralelos evidentes, identificar os sentidos de referência, escrever a lei dos nós e duas malhas independentes, resolver o sistema sem alterar as setas e só no fim interpretar os sinais e calcular a tensão pedida.

## 9. Entrega para VS Code

Guardar este Markdown e `Esquema_Exercicio_20.png` na mesma pasta (o ZIP já inclui ambos e uma alternativa JPEG). Abrir o ficheiro no VS Code e selecionar `Ctrl + Shift + V` para visualizar as equações e o esquema. O caminho relativo, os formatos das imagens e o ZIP foram verificados; a pré-visualização na instalação local do VS Code não foi testada.
