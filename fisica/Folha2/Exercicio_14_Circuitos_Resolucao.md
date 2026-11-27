![alt text](image-23.png)
![alt text](image-20.png)
![alt text](image-21.png)
![alt text](image-22.png)

**Matéria:** Temática 2 — corrente contínua, associações de resistências, condensadores e circuitos RC. **Fontes:** `Formulário.pdf`, p. 1; `Aula 4_5.pdf`, pp. 3–6 (páginas físicas do PDF; indicam-se também os diapositivos).

## 1. Esboço visual — o que temos, onde e o que procuramos?

A figura mostra um comutador que liga a placa superior do condensador a A **ou** a B, nunca aos dois simultaneamente. A placa inferior está ligada ao condutor inferior. Na posição A, a bateria carrega o condensador através das duas resistências de 2 kΩ. Na posição B, a bateria fica isolada pelo comutador, e o condensador descarrega pela rede direita. O facto de o condutor inferior ser comum não fecha, por si só, o circuito da bateria durante a descarga.

Atribuí os nomes $R_1$ a $R_8$ às resistências para evitar confundir componentes com o mesmo valor. O traço cheio do comutador representa A; o tracejado indica a alternativa B. A polaridade do condensador indicada no esquema estabelece-se durante a carga; inicialmente a tensão é nula. Os símbolos [n] seguem a ordem de cálculo, incluindo valores intermédios.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou leitura da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um condensador de 5,0 µF, descarregado» | ✅ (1) $C=5,0\,\mu\mathrm F$; ✅ (2) $Q(0)=0\,\mathrm C$ | Converter a capacidade e usar $V=Q/C$; a carga começa em zero. |
| «bateria cuja força eletromotriz é 10,0 V» | ✅ (3) $\mathcal E=10,0\,\mathrm V$ | A tensão limite é igual à da fonte ideal; aplicar Kirchhoff e Ohm. |
| Figura, duas resistências marcadas «2,0 kΩ» | ✅ (4) $R_1=2,0\,\mathrm{k\Omega}$; ✅ (5) $R_2=2,0\,\mathrm{k\Omega}$ | Têm os mesmos dois nós: paralelo. |
| Figura, resistência superior direita «1,0 Ω» | ✅ (6) $R_3=1,0\,\Omega$ | Em série com o conjunto direito. |
| Figura, resistência vertical central direita «2,0 Ω» | ✅ (7) $R_4=2,0\,\Omega$ | Paralelo com o percurso que contém $R_5$ e o par inferior. |
| Figura, resistência vertical superior direita «1,0 Ω» | ✅ (8) $R_5=1,0\,\Omega$ | Em série com o equivalente de $R_6$ e $R_7$. |
| Figura, duas resistências verticais inferiores «2,0 Ω» | ✅ (9) $R_6=2,0\,\Omega$; ✅ (10) $R_7=2,0\,\Omega$ | Paralelo: partilham ambos os nós. |
| Figura, resistência horizontal inferior «1,0 Ω» | ✅ (11) $R_8=1,0\,\Omega$ | Em série com a rede de descarga. |
| «interruptor é colocado na posição A inicia-se a sua carga» | ✅ (12) Comutador em A; circuito de carga | A resistência de descarga não intervém. Determinar [2]. |
| «resistência equivalente do circuito de carga e do circuito de descarga» | 🟧 [2] $R_c$ e 🟧 [6] $R_d$ a calcular | Reduzir cada rede separadamente. |
| «Imediatamente após o instante t=0s» | ✅ (13) $t_c=0\,\mathrm s$ (instante inicial, lado direito do limite) | 🟧 [7] corrente inicial pela lei de Ohm e malha. |
| «após terminar o processo de carga» | Estado final da carga | 🟧 [8–10] corrente, tensão e carga finais. |
| «constante de tempo do circuito de carga» | 🟧 [11] $\tau_c$ a calcular | Aplicar $\tau=R_{eq}C$ ao percurso A. |
| «quando a carga armazenada no condensador é metade do valor máximo» | ✅ (14) $Q/Q_{\max}=1/2$ (adimensional) | 🟧 [12–14] calcular carga, tensão e corrente nesse instante. |
| «Após o condensador estar carregado o interruptor é colocado na posição B» | ✅ (15) Início da descarga, $t_d=0\,\mathrm s$ | 🟧 [15–16] corrente inicial e constante de tempo de descarga. |
| «Faça um gráfico da função i(t) nos instantes de tempo τ, 2τ, 3τ» | ✅ (16) $t/\tau=1,2,3$ | 🟧 [17–19] correntes de descarga; [20–22] carga como complemento. |

### Conceitos novos confirmados nas sebentas

- **Série e paralelo:** `Aula 4_5.pdf`, p. 3, diapositivos 11–12. Em série, a corrente é a mesma nos componentes de um percurso sem derivações. Em paralelo, os componentes têm os mesmos dois nós e a mesma tensão. Não basta estarem desenhados lado a lado.
- **Condensador:** p. 4, diapositivos 14–16. Armazena cargas de sinais opostos nas duas placas; $Q$ representa o módulo da carga de uma placa, não a soma algébrica das duas.
- **Carga RC:** p. 5, diapositivos 19–20. A tensão do condensador cresce e a corrente decresce. A p. 6, diapositivo 21, define a constante de tempo e considera a carga praticamente completa após cinco constantes de tempo.
- **Descarga RC:** p. 6, diapositivos 22–23. A tensão e a intensidade da corrente diminuem exponencialmente; a corrente de descarga tem sentido contrário ao da carga na placa superior.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Bateria ideal (resistência interna desprezável), condutores e comutador ideais | O enunciado não fornece resistência interna nem dos fios | Usar apenas as resistências desenhadas e $\mathcal E$ como tensão da fonte. |
| (Y) | Resistências óhmicas constantes e condensador ideal sem fugas, inicialmente descarregado | Modelo RC e dados (1)–(2) | Aplicar as relações do formulário com capacidade e resistência constantes. |
| (Z) | A e B são posições mutuamente exclusivas do comutador | A figura e o texto indicam mudança de posição | Separar as redes de carga e descarga. |
| (W) | Carga completa idealizada por $t\to\infty$ antes da descarga | O enunciado diz que o condensador está carregado | Tomar a tensão inicial da descarga igual à tensão limite obtida em c). |
| (T) | O relógio da descarga recomeça em zero ao passar a B; a corrente é medida no seu sentido natural em cada fase | «nesse preciso instante» e a função de h) | Não misturar os tempos nem os sinais das duas fases. |
| (H) | h) refere-se principalmente à descarga, pois segue f) e g); inclui-se também o gráfico de carga | A frase não explicita a fase | Responder sem ocultar a ambiguidade. |

Carga exatamente completa é um limite, não um instante finito. Pela convenção prática da sebenta (p. 6, diap. 21), $5\tau$ aproxima a carga final a menos de 1%. Na resolução usa-se o limite (W), como sugerido pelas respostas fornecidas. A corrente inicial de descarga é finita e a tensão do condensador não salta ao comutar: com corrente finita e $i=dq/dt$ (formulário, p. 1), a carga é contínua, e $V=Q/C$ implica continuidade da tensão.

## 4. Fórmulas do formulário, unidades SI e valores de aplicação

Todas as fórmulas físicas abaixo estão na **p. 1 do Formulário.pdf**. As relações entre as grandezas de cada malha são deduzidas dessas fórmulas; a álgebra, as conversões e a avaliação da exponencial são operações matemáticas, não novas leis físicas.

### 4.1. Associação em paralelo

Expressão original (formulário, p. 1):

$$
\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}
$$

**Justificação:** ✅ (4–5), (7–10), figura; (X), (Y), (Z). A p. 3, diap. 12, da sebenta mostra a associação.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente | Ω |
| $R_i$ | Resistência de cada ramo | Ω |
| $i$ | Índice do ramo | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $R_{eq}$ | Ω | Ω | [2], [3], [5] a calcular |
| $R_i$ | Ω | kΩ ou Ω | (4–5), (7–10); conjuntos intermédios a calcular |
| $i$ | — | — | Índice de soma, não corrente |


### 4.2. Associação em série

Expressão original (formulário, p. 1):

$$
R_{eq}=\sum_i R_i
$$

**Justificação:** ✅ (6–11), figura; (X), (Y), (Z). Sebenta p. 3, diap. 11.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente | Ω |
| $R_i$ | Resistência de cada componente ou conjunto em série | Ω |
| $i$ | Índice do componente | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $R_{eq}$ | Ω | Ω | [4], [6] a calcular |
| $R_i$ | Ω | Ω | (6), (8), (11) e derivados [3], [5] a calcular |
| $i$ | — | — | Índice de soma |


### 4.3. Lei das malhas

Expressão original (formulário, p. 1):

$$
\sum_i V_i=0
$$

**Justificação:** ✅ (3), (12–15); (X), (Z), (T). Sebenta p. 3, diap. 10, e pp. 5–6, diap. 19 e 22.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de potencial de cada elemento | V |
| $i$ | Índice do elemento | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_i$ | V | V | Fonte (3), quedas no resistor e condensador a calcular |
| $i$ | — | — | Índice de soma |


### 4.4. Lei de Ohm

Expressão original (formulário, p. 1):

$$
V=RI
$$

**Justificação:** ✅ (3–11), (13–15); (X), (Y), (Z). Sebenta p. 2, diap. 8, e p. 5, diap. 19.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial no resistor | V |
| $R$ | Resistência do percurso | Ω |
| $I$ | Intensidade da corrente | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V$ | V | V | A calcular por Kirchhoff ou condição inicial |
| $R$ | Ω | Ω | [2], [6] a calcular |
| $I$ | A | A ou mA | [7], [8], [14], [15] a calcular |


### 4.5. Tensão e carga do condensador

Expressão original (formulário, p. 1):

$$
V=\frac{Q}{C}
$$

**Justificação:** ✅ (1–3), (14); (Y), (W). Sebenta p. 4, diap. 14–16.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Tensão do condensador | V |
| $Q$ | Módulo da carga de uma placa | C |
| $C$ | Capacidade | F |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V$ | V | V | Inicial nula por (2); [9], [13] a calcular |
| $Q$ | C | C ou µC | Inicial (2); [10], [12] a calcular |
| $C$ | F | F | 5,0 µF (1), converter [1] |


### 4.6. Constante de tempo

Expressão original (formulário, p. 1):

$$
\tau=R_{eq}C
$$

**Justificação:** ✅ (1), (12), (15); (X), (Y), (Z). Sebenta p. 6, diap. 21.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\tau$ | Constante de tempo | s |
| $R_{eq}$ | Resistência equivalente da fase | Ω |
| $C$ | Capacidade | F |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\tau$ | s | s, ms ou µs | [11], [16] a calcular |
| $R_{eq}$ | Ω | Ω | [2], [6] a calcular |
| $C$ | F | F | (1), [1] a calcular |


### 4.7. Evolução da tensão na carga

Expressão original (formulário, p. 1):

$$
V(t)=V_{\mathrm{máxima}}(1-e^{-t/\tau})
$$

**Justificação:** ✅ (2), (3), (12), (13); (X), (Y), (W). Sebenta p. 5, diap. 19–20.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V(t)$ | Tensão instantânea | V |
| $V_{max}$ | Tensão limite | V |
| $t$ | Tempo desde o início da fase | s |
| $\tau$ | Constante de tempo | s |
| $e$ | Base dos logaritmos naturais | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V(t)$ | V | V | Condição inicial e [9] a calcular |
| $V_{max}$ | V | V | (3), (X), [9] a calcular |
| $t$ | s | s | (13), variável |
| $\tau$ | s | s | [11] a calcular |
| $e$ | — | — | Constante matemática |


### 4.8. Evolução da tensão na descarga

Expressão original (formulário, p. 1):

$$
V(t)=V_{\mathrm{máxima}}e^{-t/\tau}
$$

**Justificação:** ✅ (15–16); (W), (T). Sebenta p. 6, diap. 22–23.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V(t)$ | Tensão instantânea | V |
| $V_{max}$ | Tensão inicial da descarga | V |
| $t$ | Tempo desde a comutação para B | s |
| $\tau$ | Constante de tempo de descarga | s |
| $e$ | Base dos logaritmos naturais | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V(t)$ | V | V | Variável |
| $V_{max}$ | V | V | [9] a calcular |
| $t$ | s | s | (15–16) |
| $\tau$ | s | s | [16] a calcular |
| $e$ | — | — | Constante matemática |


### 4.9. Evolução da carga e continuidade

Expressão original (formulário, p. 1):

$$
q(t)=q_{total}(1-e^{-t/\tau});\quad q(t)=q_{total}e^{-t/\tau};\quad i=\frac{dq}{dt}
$$

**Justificação:** ✅ (2), (12), (14–15); (Y), (W), (T). Sebenta p. 5, diap. 19–20, e p. 6, diap. 22–23.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $q(t)$ | Carga instantânea da placa positiva | C |
| $q_{total}$ | Carga máxima ou inicial da descarga | C |
| $t$ | Tempo da fase | s |
| $\tau$ | Constante de tempo da fase | s |
| $e$ | Base dos logaritmos naturais | — |
| $i$ | Corrente algébrica na placa positiva | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q(t)$ | C | C | (2), [12] a calcular |
| $q_{total}$ | C | C | [10] a calcular |
| $t$ | s | s | (13), (15–16) |
| $\tau$ | s | s | [11], [16] a calcular |
| $e$ | — | — | Constante matemática |
| $i$ | A | A | Pode ser negativa na descarga |


### 4.10. Evolução da intensidade da corrente

Expressão original (formulário, p. 1):

$$
i(t)=I_0e^{-t/\tau}
$$

**Justificação:** ✅ (13), (15–16); (X), (Y), (T), (H). Sebenta p. 5, diap. 20, e p. 6, diap. 23.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $i(t)$ | Corrente no sentido de referência da fase | A |
| $I_0$ | Corrente inicial da fase | A |
| $t$ | Tempo desde o início da fase | s |
| $\tau$ | Constante de tempo da fase | s |
| $e$ | Base dos logaritmos naturais | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $i(t)$ | A | A ou mA | [17–22] a calcular |
| $I_0$ | A | A | [7], [15] a calcular |
| $t$ | s | s, ms ou µs | (16), múltiplos de τ |
| $\tau$ | s | s, ms ou µs | [11], [16] a calcular |
| $e$ | — | — | Constante matemática |


## 5. Tabelas por componente e conjunto

Cada componente é identificado pelo desenho. As tabelas são o inventário **antes dos cálculos**; os resultados são preenchidos na secção 6. Não é necessário converter cada resistência de 2 kΩ separadamente: a associação pode ser feita em kΩ, convertendo o equivalente para Ω antes das contas SI.

**Bateria**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Força eletromotriz | $\mathcal E$ | 10,0 V ✅ (3) | Nenhuma | 10,0 V |


**Condensador**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C$ | 5,0 µF ✅ (1) | Multiplicar por 10⁻⁶ | [1] a calcular |


**Condensador — estado inicial**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q(0)$ | Descarregado ✅ (2) | Nenhuma | 0 C |


**R1 (carga superior)**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_1$ | 2,0 kΩ ✅ (4) | Manter kΩ na associação | 2,0 kΩ |


**R2 (carga inferior)**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_2$ | 2,0 kΩ ✅ (5) | Manter kΩ na associação | 2,0 kΩ |


**R3 (descarga superior)**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_3$ | 1,0 Ω ✅ (6) | Nenhuma | 1,0 Ω |


**R4 (descarga vertical central)**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_4$ | 2,0 Ω ✅ (7) | Nenhuma | 2,0 Ω |


**R5 (descarga vertical superior)**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_5$ | 1,0 Ω ✅ (8) | Nenhuma | 1,0 Ω |


**R6 (descarga inferior esquerda)**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_6$ | 2,0 Ω ✅ (9) | Nenhuma | 2,0 Ω |


**R7 (descarga inferior direita)**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_7$ | 2,0 Ω ✅ (10) | Nenhuma | 2,0 Ω |


**R8 (descarga horizontal inferior)**

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_8$ | 1,0 Ω ✅ (11) | Nenhuma | 1,0 Ω |

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Rede de carga | $R_c$ | (4–5) | Paralelo | [2] a calcular |
| Par inferior | $R_{67}$ | (9–10) | Paralelo | [3] a calcular |
| Percurso direito | $R_{567}$ | (8), [3] | Série | [4] a calcular |
| Rede interior direita | $R_p$ | (7), [4] | Paralelo | [5] a calcular |
| Rede de descarga | $R_d$ | (6), (11), [5] | Série | [6] a calcular |


## 6. Resolução — fórmula → valores → substituição → resultado


### Alínea a) — Resistências equivalentes de carga e descarga

### 🟧 [1] Converter a capacidade (para as contas seguintes)

**Fórmula original / relação:**

$$
1\,\mu\mathrm F=10^{-6}\,\mathrm F\quad\text{(conversão SI)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $C$ | 5,0 | µF | ✅ (1) |
| $C$ | A calcular | F | [1] |

**Substituição e cálculos:**

$$
C=5,0\times10^{-6}\,\mathrm F
$$

**Resultado [1]:**

$$
\boxed{C=5,0\times10^{-6}\,\mathrm F}
$$

**Ligação:** Será utilizada nas alíneas c), d) e g).

### 🟧 [2] Equivalente da carga

(X), (Y), (Z): os dois resistores de 2 kΩ têm os mesmos nós. Em A não há percurso fechado à direita.

**Fórmula original / relação:**

$$
\frac1{R_{eq}}=\sum_i\frac1{R_i}\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $R_c$ | A calcular | Ω | [2] |
| $R_1$ | 2,0 | kΩ | ✅ (4) |
| $R_2$ | 2,0 | kΩ | ✅ (5) |
| $i$ | 1, 2 | — | Índices |

**Substituição e cálculos:**

$$
\begin{aligned}\frac1{R_c}&=\frac1{2,0\,\mathrm{k\Omega}}+\frac1{2,0\,\mathrm{k\Omega}}\\&=1,0\,\mathrm{k\Omega}^{-1}\\R_c&=1,0\,\mathrm{k\Omega}=1,0\times10^3\,\Omega\end{aligned}
$$

**Resultado [2]:**

$$
\boxed{R_c=1000\,\Omega}
$$

**Ligação:** Passamos à rede de descarga.

### 🟧 [3] Equivalente do par inferior direito

(X), (Y), (Z): os terminais superiores e inferiores de R6 e R7 são comuns.

**Fórmula original / relação:**

$$
\frac1{R_{eq}}=\sum_i\frac1{R_i}\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $R_{67}$ | A calcular | Ω | [3] |
| $R_6$ | 2,0 | Ω | ✅ (9) |
| $R_7$ | 2,0 | Ω | ✅ (10) |
| $i$ | 6, 7 | — | Índices |

**Substituição e cálculos:**

$$
\frac1{R_{67}}=\frac1{2,0\,\Omega}+\frac1{2,0\,\Omega}=1,0\,\Omega^{-1}
$$

**Resultado [3]:**

$$
\boxed{R_{67}=1,0\,\Omega}
$$

**Ligação:** Associar este equivalente a R5.

### 🟧 [4] Equivalente do percurso direito

(X), (Y), (Z): após substituir o paralelo inferior, a corrente em R5 é a mesma que no equivalente R67.

**Fórmula original / relação:**

$$
R_{eq}=\sum_iR_i\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $R_{567}$ | A calcular | Ω | [4] |
| $R_5$ | 1,0 | Ω | ✅ (8) |
| $R_{67}$ | 1,0 | Ω | [3] |
| $i$ | Dois elementos | — | Índices |

**Substituição e cálculos:**

$$
R_{567}=1,0\,\Omega+1,0\,\Omega=2,0\,\Omega
$$

**Resultado [4]:**

$$
\boxed{R_{567}=2,0\,\Omega}
$$

**Ligação:** Comparar este percurso com R4.

### 🟧 [5] Equivalente da rede interior direita

(X), (Y), (Z): R4 e o percurso direito ligam os mesmos dois nós.

**Fórmula original / relação:**

$$
\frac1{R_{eq}}=\sum_i\frac1{R_i}\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $R_p$ | A calcular | Ω | [5] |
| $R_4$ | 2,0 | Ω | ✅ (7) |
| $R_{567}$ | 2,0 | Ω | [4] |
| $i$ | Dois ramos | — | Índices |

**Substituição e cálculos:**

$$
\frac1{R_p}=\frac1{2,0\,\Omega}+\frac1{2,0\,\Omega}=1,0\,\Omega^{-1}
$$

**Resultado [5]:**

$$
\boxed{R_p=1,0\,\Omega}
$$

**Ligação:** Somar as resistências exteriores de descarga.

### 🟧 [6] Equivalente completo da descarga

(X), (Y), (Z): R3, Rp e R8 são percorridos pela mesma corrente total.

**Fórmula original / relação:**

$$
R_{eq}=\sum_iR_i\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $R_d$ | A calcular | Ω | [6] |
| $R_3$ | 1,0 | Ω | ✅ (6) |
| $R_p$ | 1,0 | Ω | [5] |
| $R_8$ | 1,0 | Ω | ✅ (11) |
| $i$ | Três elementos | — | Índices |

**Substituição e cálculos:**

$$
R_d=1,0\,\Omega+1,0\,\Omega+1,0\,\Omega=3,0\,\Omega
$$

**Resultado [6]:**

$$
\boxed{R_d=3,0\,\Omega}
$$

**Ligação:** Usar R_c para a carga e R_d para a descarga.

> **Resposta final da alínea a):**  $R_c=1,0\,\mathrm{k\Omega}$ e $R_d=3,0\,\Omega$. O professor não publicou a resposta de a); os valores são confirmados indiretamente nas alíneas b), d), f) e g). O circuito equivalente A é bateria de 10 V, resistência de 1 kΩ e condensador de 5 µF em série; o equivalente B é condensador de 5 µF e resistência de 3 Ω em malha fechada, sem bateria.


### Alínea b) — Corrente inicial de carga

Percorrendo a malha no sentido da corrente, sobe-se o potencial na bateria e desce-se no resistor e no condensador. Pela lei das malhas e lei de Ohm (formulário, p. 1), deduzimos

$$\mathcal E-R_c I_c-V_C=0\quad\Rightarrow\quad I_c=\frac{\mathcal E-V_C}{R_c}.$$

Este resultado vale na posição A e sob (X), (Y), (Z). A tensão inicial do condensador é nula pois $V_C(0)=Q(0)/C=0\,\mathrm V$ (formulário, p. 1; (1), (2)). Não é uma hipótese de curto-circuito permanente: é uma condição instantânea.

### 🟧 [7] Corrente fornecida pela fonte em t=0+

**Fórmula original / relação:**

$$
\sum_i V_i=0;\quad V=RI\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $I_c(0)$ | A calcular | A | [7] |
| $\mathcal E$ | 10,0 | V | ✅ (3) |
| $V_C(0)$ | 0 | V | ✅ (2), [1], V=Q/C |
| $R_c$ | 1000 | Ω | [2] |
| $i$ | Elementos da malha | — | Índice |

**Substituição e cálculos:**

$$
I_c(0)=\frac{10,0\,\mathrm V-0\,\mathrm V}{1000\,\Omega}=0,0100\,\mathrm A
$$

**Resultado [7]:**

$$
\boxed{I_c(0)=10\,\mathrm{mA}}
$$

**Ligação:** Determinar as grandezas no estado final.

> **Resposta final da alínea b):** $10\,\mathrm{mA}$, fornecidos pela bateria no sentido de carga. Coincide com o professor.


### Alínea c) — Estado final da carga

### 🟧 [8] Corrente final

(W): carga ideal completa no limite. Não é necessário antecipar o valor de τ.

**Fórmula original / relação:**

$$
i(t)=I_0 e^{-t/\tau}\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $i(t)$ | A calcular no limite | A | [8] |
| $I_0$ | 0,0100 | A | [7] |
| $t$ | Tende a infinito | s | (W) |
| $	au$ | Positiva e finita; valor a calcular | s | [11], por R_c>0 e C>0 |
| $e$ | Base natural | — | Constante |

**Substituição e cálculos:**

$$
\lim_{t\to\infty}0,0100\,\mathrm A\, e^{-t/\tau_c}=0\,\mathrm A
$$

**Resultado [8]:**

$$
\boxed{I_{c,\infty}=0\,\mathrm A}
$$

**Ligação:** Com corrente nula, não há queda de tensão no resistor.

### 🟧 [9] Tensão final do condensador

**Fórmula original / relação:**

$$
\sum_i V_i=0;\quad V=RI\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $V_{C,\max}$ | A calcular | V | [9] |
| $\mathcal E$ | 10,0 | V | ✅ (3) |
| $R_c$ | 1000 | Ω | [2] |
| $I_{c,\infty}$ | 0 | A | [8] |
| $i$ | Elementos | — | Índice |

**Substituição e cálculos:**

$$
V_{C,\max}=\mathcal E-R_cI_{c,\infty}=10,0\,\mathrm V-(1000\,\Omega)(0\,\mathrm A)
$$

**Resultado [9]:**

$$
\boxed{V_{C,\max}=10,0\,\mathrm V}
$$

**Ligação:** Usar a capacidade para obter a carga máxima.

### 🟧 [10] Carga total armazenada

**Fórmula original / relação:**

$$
V=\frac QC\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $Q_{\max}$ | A calcular | C | [10] |
| $C$ | 5,0 × 10⁻⁶ | F | [1] |
| $V_{C,\max}$ | 10,0 | V | [9] |

**Substituição e cálculos:**

$$
Q_{\max}=CV_{C,\max}=(5,0\times10^{-6}\,\mathrm F)(10,0\,\mathrm V)=50\times10^{-6}\,\mathrm C
$$

**Resultado [10]:**

$$
\boxed{Q_{\max}=50\,\mu\mathrm C}
$$

**Ligação:** Completámos o estado final de carga.

> **Resposta final da alínea c):** $I=0\,\mathrm{mA}$, $V_C=10,0\,\mathrm V$, $Q=50\,\mu\mathrm C$. Coincide com o professor. As placas têm +Q e −Q; a carga algébrica do condensador inteiro é nula.


### Alínea d) — Constante de tempo de carga

### 🟧 [11] Constante de tempo de carga

(X), (Y), (Z). τ caracteriza a velocidade de evolução, não o tempo de carga completa. Em τ a carga atinge cerca de 63% do valor final.

**Fórmula original / relação:**

$$
\tau=R_{eq}C\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $	au_c$ | A calcular | s | [11] |
| $R_c$ | 1000 | Ω | [2] |
| $C$ | 5,0 × 10⁻⁶ | F | [1] |

**Substituição e cálculos:**

$$
\tau_c=(1000\,\Omega)(5,0\times10^{-6}\,\mathrm F)=5,0\times10^{-3}\,\mathrm s
$$

**Resultado [11]:**

$$
\boxed{\tau_c=5,0\,\mathrm{ms}}
$$

**Ligação:** Analisar o estado a meia carga.

> **Resposta final da alínea d):** $5,0\,\mathrm{ms}$, coincide com o professor.


### Alínea e) — Corrente quando o condensador está a meia carga

### 🟧 [12] Carga correspondente a metade do máximo

**Fórmula original / relação:**

$$
Q_{1/2}=\frac{Q_{\max}}2\quad\text{(condição do enunciado)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $Q_{1/2}$ | A calcular | µC | [12] |
| $Q_{\max}$ | 50 | µC | [10] |
| Fração | 1/2 | — | ✅ (14) |

**Substituição e cálculos:**

$$
Q_{1/2}=\frac{50\,\mu\mathrm C}{2}=25\,\mu\mathrm C
$$

**Resultado [12]:**

$$
\boxed{Q_{1/2}=25\times10^{-6}\,\mathrm C}
$$

**Ligação:** Determinar a tensão nesse instante.

### 🟧 [13] Tensão do condensador a meia carga

**Fórmula original / relação:**

$$
V=\frac QC\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $V_{1/2}$ | A calcular | V | [13] |
| $Q_{1/2}$ | 25 × 10⁻⁶ | C | [12] |
| $C$ | 5,0 × 10⁻⁶ | F | [1] |

**Substituição e cálculos:**

$$
V_{1/2}=\frac{25\times10^{-6}\,\mathrm C}{5,0\times10^{-6}\,\mathrm F}=5,0\,\mathrm V
$$

**Resultado [13]:**

$$
\boxed{V_{1/2}=5,0\,\mathrm V}
$$

**Ligação:** Determinar a queda no resistor e a corrente.

### 🟧 [14] Corrente a meia carga

O condensador já apresenta uma tensão que se opõe à fonte na malha de carga. Por isso não podemos dividir diretamente 10 V por R_c.

**Fórmula original / relação:**

$$
\sum_iV_i=0;\quad V=RI\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $I_{1/2}$ | A calcular | A | [14] |
| $\mathcal E$ | 10,0 | V | ✅ (3) |
| $V_{1/2}$ | 5,0 | V | [13] |
| $R_c$ | 1000 | Ω | [2] |
| $i$ | Elementos | — | Índice |

**Substituição e cálculos:**

$$
I_{1/2}=\frac{\mathcal E-V_{1/2}}{R_c}=\frac{10,0\,\mathrm V-5,0\,\mathrm V}{1000\,\Omega}=5,0\times10^{-3}\,\mathrm A
$$

**Resultado [14]:**

$$
\boxed{I_{1/2}=5,0\,\mathrm{mA}}
$$

**Ligação:** Depois aguarda-se a carga completa e passa-se para B.

> **Resposta final da alínea e):** $5,0\,\mathrm{mA}$, coincide com o professor. A meia carga não corresponde a metade de τ nem a metade do tempo total de carga.


### Alínea f) — Corrente inicial de descarga

### 🟧 [15] Corrente total imediatamente após a comutação

(X), (Y), (Z), (W), (T). A bateria está desligada da malha. O próprio condensador atua como fonte temporária: a corrente sai da sua placa positiva.

**Fórmula original / relação:**

$$
\sum_iV_i=0;\quad V=RI\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $I_d(0)$ | A calcular | A | [15] |
| $V_d(0)$ | 10,0 | V | [9], (W), continuidade |
| $R_d$ | 3,0 | Ω | [6] |
| $i$ | Elementos | — | Índice |

**Substituição e cálculos:**

$$
\begin{aligned}V_d(0)-R_d I_d(0)&=0\\I_d(0)&=\frac{10,0\,\mathrm V}{3,0\,\Omega}\\&=3,333333\ldots\,\mathrm A\end{aligned}
$$

**Resultado [15]:**

$$
\boxed{I_d(0)\approx3,3\,\mathrm A}
$$

**Ligação:** Calcular a constante de tempo de descarga, conservando 10/3 A para o gráfico.

> **Resposta final da alínea f):** $3,3\,\mathrm A$, coincide com o professor. É a corrente total da rede, não a corrente de um único ramo interno.


### Alínea g) — Constante de tempo de descarga

### 🟧 [16] Constante de tempo de descarga

(X), (Y), (Z): utiliza-se a resistência de descarga, e não a resistência de carga.

**Fórmula original / relação:**

$$
\tau=R_{eq}C\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $	au_d$ | A calcular | s | [16] |
| $R_d$ | 3,0 | Ω | [6] |
| $C$ | 5,0 × 10⁻⁶ | F | [1] |

**Substituição e cálculos:**

$$
\tau_d=(3,0\,\Omega)(5,0\times10^{-6}\,\mathrm F)=15\times10^{-6}\,\mathrm s
$$

**Resultado [16]:**

$$
\boxed{\tau_d=15\,\mu\mathrm s}
$$

**Ligação:** Calcular os pontos da curva de corrente.

> **Resposta final da alínea g):** $15\,\mu\mathrm s$, coincide com o professor.


### Alínea h) — Gráfico de i(t) nos instantes τ, 2τ e 3τ

Como h) surge após as perguntas sobre a descarga, a resposta principal é a curva de **descarga**, medida desde a passagem a B (H), (T). Para cada ponto, $t=k\tau$, sendo $k=1,2,3$; portanto $-t/\tau=-k$. A função é contínua, pelo que desenhamos a curva exponencial e assinalamos os três pontos pedidos, em vez de ligar os pontos por segmentos retos.

### 🟧 [17] Corrente de descarga em 1τ

**Fórmula original / relação:**

$$
i(t)=I_0e^{-t/\tau}\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $i(t)$ | A calcular | A | [17] |
| $I_0$ | 10/3 | A | [15], não arredondado |
| $t$ | 1 × 15 = 15 | µs | ✅ (16), [16] |
| $	au$ | 15 | µs | [16] |
| $e$ | Base natural | — | Constante |

**Substituição e cálculos:**

$$
i(1\tau_d)=\frac{10}{3}\,\mathrm A\,e^{-\frac{15\,\mu\mathrm s}{15\,\mu\mathrm s}}=\frac{10}{3}e^{-1}\,\mathrm A\approx1{,}226265\,\mathrm A
$$

**Resultado [17]:**

$$
\boxed{i(1\tau_d)\approx 1{,}226\,\mathrm A}
$$

**Ligação:** Passar ao ponto seguinte.

### 🟧 [18] Corrente de descarga em 2τ

**Fórmula original / relação:**

$$
i(t)=I_0e^{-t/\tau}\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $i(t)$ | A calcular | A | [18] |
| $I_0$ | 10/3 | A | [15], não arredondado |
| $t$ | 2 × 15 = 30 | µs | ✅ (16), [16] |
| $	au$ | 15 | µs | [16] |
| $e$ | Base natural | — | Constante |

**Substituição e cálculos:**

$$
i(2\tau_d)=\frac{10}{3}\,\mathrm A\,e^{-\frac{30\,\mu\mathrm s}{15\,\mu\mathrm s}}=\frac{10}{3}e^{-2}\,\mathrm A\approx0{,}451118\,\mathrm A
$$

**Resultado [18]:**

$$
\boxed{i(2\tau_d)\approx 0{,}451\,\mathrm A}
$$

**Ligação:** Passar ao ponto seguinte.

### 🟧 [19] Corrente de descarga em 3τ

**Fórmula original / relação:**

$$
i(t)=I_0e^{-t/\tau}\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $i(t)$ | A calcular | A | [19] |
| $I_0$ | 10/3 | A | [15], não arredondado |
| $t$ | 3 × 15 = 45 | µs | ✅ (16), [16] |
| $	au$ | 15 | µs | [16] |
| $e$ | Base natural | — | Constante |

**Substituição e cálculos:**

$$
i(3\tau_d)=\frac{10}{3}\,\mathrm A\,e^{-\frac{45\,\mu\mathrm s}{15\,\mu\mathrm s}}=\frac{10}{3}e^{-3}\,\mathrm A\approx0{,}165957\,\mathrm A
$$

**Resultado [19]:**

$$
\boxed{i(3\tau_d)\approx 0{,}166\,\mathrm A}
$$

**Ligação:** Construir o gráfico de descarga.

![Gráfico da corrente de descarga](Grafico_Descarga_Exercicio_14_Circuitos.png)

| Instante | Tempo desde B | i(t) (A) | Referência |
|---|---|---|---|
| 0 | 0 µs | 3,333333… | [15] |
| τ | 15 µs | 1,226 | [17] |
| 2τ | 30 µs | 0,451 | [18] |
| 3τ | 45 µs | 0,166 | [19] |


> **Resposta final da alínea h) principal:** $i(t)=(10/3)\,e^{-t/(15\,\mu\mathrm s)}\,\mathrm A$ (t na mesma unidade de τ). Os três pontos estão no gráfico e na tabela. Não foi fornecida resposta oficial para h).


#### Complemento: curva de carga, caso h) se refira à posição A

A mesma fórmula do formulário aplica-se, mas com a corrente inicial [7] e a constante de tempo [11], em vez de [15] e [16].

### 🟧 [20] Corrente de carga em 1τ

**Fórmula original / relação:**

$$
i(t)=I_0e^{-t/\tau}\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $i(t)$ | A calcular | mA | [20] |
| $I_0$ | 10 | mA | [7] |
| $t$ | 5 | ms | ✅ (16), [11] |
| $	au$ | 5,0 | ms | [11] |
| $e$ | Base natural | — | Constante |

**Substituição e cálculos:**

$$
i(1\tau_c)=10\,\mathrm{mA}\,e^{-\frac{5\,\mathrm{ms}}{5\,\mathrm{ms}}}=10e^{-1}\,\mathrm{mA}
$$

**Resultado [20]:**

$$
\boxed{i(1\tau_c)\approx3{,}679\,\mathrm{mA}}
$$

**Ligação:** Passar ao ponto seguinte.

### 🟧 [21] Corrente de carga em 2τ

**Fórmula original / relação:**

$$
i(t)=I_0e^{-t/\tau}\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $i(t)$ | A calcular | mA | [21] |
| $I_0$ | 10 | mA | [7] |
| $t$ | 10 | ms | ✅ (16), [11] |
| $	au$ | 5,0 | ms | [11] |
| $e$ | Base natural | — | Constante |

**Substituição e cálculos:**

$$
i(2\tau_c)=10\,\mathrm{mA}\,e^{-\frac{10\,\mathrm{ms}}{5\,\mathrm{ms}}}=10e^{-2}\,\mathrm{mA}
$$

**Resultado [21]:**

$$
\boxed{i(2\tau_c)\approx1{,}353\,\mathrm{mA}}
$$

**Ligação:** Passar ao ponto seguinte.

### 🟧 [22] Corrente de carga em 3τ

**Fórmula original / relação:**

$$
i(t)=I_0e^{-t/\tau}\quad\text{(formulário, p. 1)}
$$

| Símbolo | Valor | Unidade escolhida | Origem |
|---|---|---|---|
| $i(t)$ | A calcular | mA | [22] |
| $I_0$ | 10 | mA | [7] |
| $t$ | 15 | ms | ✅ (16), [11] |
| $	au$ | 5,0 | ms | [11] |
| $e$ | Base natural | — | Constante |

**Substituição e cálculos:**

$$
i(3\tau_c)=10\,\mathrm{mA}\,e^{-\frac{15\,\mathrm{ms}}{5\,\mathrm{ms}}}=10e^{-3}\,\mathrm{mA}
$$

**Resultado [22]:**

$$
\boxed{i(3\tau_c)\approx0{,}498\,\mathrm{mA}}
$$

**Ligação:** Construir o gráfico de carga.

![Gráfico da corrente de carga](Grafico_Carga_Exercicio_14_Circuitos.png)

| Instante | Tempo desde A | i(t) (mA) | Referência |
|---|---|---|---|
| 0 | 0 ms | 10 | [7] |
| τ | 5 ms | 3,679 | [20] |
| 2τ | 10 ms | 1,353 | [21] |
| 3τ | 15 ms | 0,498 | [22] |


> **Resposta final da alínea h) complementar:** Se a fase pretendida for a carga, $i(t)=10\,e^{-t/(5,0\,\mathrm{ms})}\,\mathrm{mA}$, com os pontos apresentados acima. Os gráficos mostram módulos; se mantivermos a referência do sentido de carga para a descarga, os valores da corrente de descarga ficam negativos.


## 7. Verificação e interpretação

- **Unidades:** $\mathrm V/\Omega=\mathrm A$; $\mathrm F\,\mathrm V=\mathrm C$; $\Omega\,\mathrm F=(\mathrm V/\mathrm A)(\mathrm C/\mathrm V)=\mathrm C/\mathrm A=\mathrm s$. O expoente $t/\tau$ não possui unidade.
- **Topologia:** $R_c$ é menor do que 2 kΩ, como esperado para dois resistores iguais em paralelo. A rede interior de descarga é 1 Ω; somando os dois resistores exteriores de 1 Ω resulta 3 Ω. Não há uma malha fechada que inclua simultaneamente a bateria e a descarga.
- **Conservação da corrente na descarga inicial (verificação por Ohm e Kirchhoff, p. 1):** a queda na rede interior é $R_p I_d=1\,\Omega\times (10/3)\,\mathrm A=10/3\,\mathrm V$. Cada percurso interior de 2 Ω recebe $5/3\,\mathrm A$. A soma é $10/3\,\mathrm A$, que coincide com [15]. As três quedas na malha equivalente são $10/3\,\mathrm V$ cada, totalizando 10 V.
- **Limites:** na carga, $V_C(0)=0$ e $i_c(0)=10\,\mathrm{mA}$; no limite $V_C=10\,\mathrm V$ e $i_c=0$. Na descarga $V_C$ começa em 10 V e tende a 0; a corrente começa em $10/3\,\mathrm A$ e tende a 0. A tensão não salta na comutação; a corrente pode mudar abruptamente devido à mudança da resistência da malha.
- **Diferença entre τ e tempo de carga:** pela sebenta, p. 6, diap. 21 e 23, após $5\tau$ a carga/descarga está praticamente completa (erro inferior a 1%). Se a comutação ocorrer exatamente nesse instante, a tensão inicial de descarga será ligeiramente menor do que 10 V, por um fator $1-e^{-5}\approx0,9933$ (relação de carga do formulário). Os resultados oficiais adotam a idealização (W), não uma comutação exatamente em $5\tau_c$.
- **Ordem de grandeza:** como $R_c\gg R_d$, para a mesma capacidade a descarga é muito mais rápida e a corrente inicial é muito maior. Não confundir 15 µs com 15 ms.

## 8. Resumo para o exame

**Matéria?** «condensador», «posição A», «posição B», «constante de tempo», «metade do valor máximo», «gráfico i(t)» identificam circuitos RC com duas configurações.

**Fórmulas?** Página 1 do formulário: associação série e paralelo para reduzir as redes; lei das malhas e Ohm para calcular correntes; $V=Q/C$ para relacionar tensão e carga; $\tau=R_{eq}C$ para as constantes de tempo; $i(t)=I_0e^{-t/\tau}$ para os gráficos. As expressões de tensão e carga exponenciais permitem interpretar os limites e a continuidade da tensão.

**Hipóteses?** (X) componentes ideais, (Y) RC linear, (Z) posições exclusivas, (W) carga completa idealizada, (T) relógio próprio de cada fase, (H) gráfico principal de descarga.

| Alínea | Resultado | Comparação com professor |
|---|---|---|
| a | $R_c=1,0\,\mathrm{k\Omega}$; $R_d=3,0\,\Omega$ | Não publicada; consistente com as demais |
| b | $10\,\mathrm{mA}$ | Coincide |
| c | $0\,\mathrm{mA}$; $10,0\,\mathrm V$; $50\,\mu\mathrm C$ | Coincide |
| d | $5,0\,\mathrm{ms}$ | Coincide |
| e | $5,0\,\mathrm{mA}$ | Coincide |
| f | $3,3\,\mathrm A$ | Coincide após arredondamento |
| g | $15\,\mu\mathrm s$ | Coincide |
| h | Descarga: 1,226 A; 0,451 A; 0,166 A nos três instantes. Carga (complemento): 3,679 mA; 1,353 mA; 0,498 mA | Não publicada |

**O que memorizar?** Identificar os nós antes de simplificar; redes de carga e descarga podem ser diferentes; aplicar Kirchhoff com sinais corretos; o condensador inicialmente descarregado tem tensão nula; no final ideal de carga a corrente é nula, não a tensão; o instante inicial da descarga conserva a tensão anterior; τ é característico, não o tempo de carga completa. Em h), usar o mesmo sistema de unidades no numerador e denominador de $t/\tau$.

## 9. Visualização no VS Code

Extrair o ZIP integralmente para uma pasta, abrir este Markdown e pressionar `Ctrl + Shift + V`. Os caminhos do esquema e dos gráficos são relativos e os nomes coincidem com os ficheiros incluídos. A versão JPEG é alternativa ao PNG. O visualizador do ChatGPT/VS Code na instalação do utilizador não pode ser testado diretamente.
