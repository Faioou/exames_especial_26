![alt text](image-40.png)
![alt text](image-38.png)
![alt text](image-39.png)
# Exercício 6 — Fonte real e máxima transferência de potência

**Matéria:** circuitos elétricos de corrente contínua; fonte real, resistência interna, lei de Ohm, potência elétrica e efeito de Joule.

## 1. Leitura do esquema

O desenho foi reconstruído a partir do texto, pois o enunciado não fornece um circuito. A fonte real é modelada por uma fonte ideal de força eletromotriz (f.e.m.) $\mathcal E$ em série com a sua resistência interna $R_{\mathrm{in}}$. A resistência externa $R$ é a **carga**. Os terminais A e B pertencem à fonte real e à carga. A seta é a referência positiva da corrente convencional. Cada valor de $R$ corresponde a uma montagem diferente, e não a cinco resistências ligadas simultaneamente.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «uma resistência R é ligada a uma fonte de tensão elétrica com uma resistência interna Rin e uma determinada f.e.m.» | Fonte real e carga; existe uma resistência interna que limita a corrente | Modelar as duas resistências em série e aplicar a lei das malhas e a lei de Ohm. |
| «Rin =75 Ω» | ✅ (1) $R_{\mathrm{in}}=75\,\Omega$ | Determina a resistência interna em todas as montagens. |
| «f.e.m. = 10 V» | ✅ (2) $\mathcal E=10\,\mathrm V$ | Tensão da fonte ideal do modelo, não necessariamente tensão nos terminais da carga. |
| «energia elétrica por unidade de tempo que é transferida para a resistência R» | Procura-se a potência na carga, $P_R$ | A definição $P=\Delta E/\Delta t$ identifica a grandeza; $P=VI$ permite calculá-la. |
| «25 Ω, 50 Ω, 75 Ω, 100 Ω e 125 Ω» | ✅ (3)–(7), respetivamente os cinco valores de $R$ | Repetir a resolução para cada montagem, mantendo a fonte e a resistência interna. |
| «O que conclui?» | Comparar potências | Identificar o maior valor entre os cinco casos, sem confundi-lo com a demonstração geral. |
| «Mostre que o máximo de potência elétrica transferida à resistência R se verifica quando R = Rin.» | Incógnita geral: condição que maximiza $P_R$ | Deduzir a função $P_R(R)$ a partir das fórmulas anteriores e demonstrar o máximo matematicamente. |

**Conceito novo — f.e.m. versus tensão nos terminais:** a f.e.m. representa a energia transformada por unidade de carga na fonte. A tensão entregue à carga é inferior à f.e.m. quando a fonte fornece corrente e tem resistência interna positiva. A resistência interna também dissipa energia.

**Conceito novo — potência:** é a energia transferida em cada unidade de tempo. Um watt é um joule por segundo. O exercício não pede a energia total em joules, pois não fornece a duração de funcionamento. Não é necessário inventar um intervalo de tempo.

### Confirmação na sebenta do professor

- `Aula 4_5.pdf`, p. 2, diapositivos 5 e 6: lei de Ohm e resistência de um condutor.
- `Aula 4_5.pdf`, p. 2, diapositivo 8: efeito de Joule, potência $P=VI$ e formas deduzidas para resistências.
- `Aula 4_5.pdf`, p. 3, diapositivo 9: f.e.m. e esquema da fonte com resistência interna em série; tensão terminal em circuito aberto igual à f.e.m.
- `Aula 4_5.pdf`, p. 3, diapositivos 10 e 11: lei das malhas e associação de resistências em série (mesma corrente).

As páginas referem-se às páginas do PDF e os diapositivos aos números impressos nas apresentações. As fórmulas físicas utilizadas abaixo constam da página 1 de `Formulário.pdf`; as restantes expressões são deduções algébricas ou matemáticas.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fonte modelada por f.e.m. constante em série com resistência interna constante e positiva | Enunciado fornece uma f.e.m. e uma resistência interna; modelo da sebenta, p. 3, diap. 9 | Representar a fonte real e deduzir a corrente. |
| (Y) | Carga óhmica, passiva, de resistência constante e não negativa | É descrita como resistência de valor dado | Aplicar $V=RI$ e estudar a potência em função de $R$. |
| (Z) | Fios ideais e funcionamento em corrente contínua no estado estável, sem elementos de armazenamento relevantes | Só são fornecidas a fonte e resistências; trata-se de um modelo resistivo | Usar uma única corrente na malha e as leis de Kirchhoff. A ausência de tempo, por si só, não prova regime estacionário. |
| (W) | Os cinco valores de R são ensaiados separadamente, sem alteração da fonte | «quando esta assume os seguintes valores» | Comparar corretamente as potências. |

Não são conhecidas a tecnologia da fonte, a sua potência nominal nem os limites térmicos. A conclusão de potência máxima vale para este modelo, não constitui uma recomendação universal de operação de uma fonte real.

## 4. Fórmulas do formulário, justificação e unidades

### F1 — Definição de potência

Original, `Formulário.pdf`, p. 1:

$$P=\frac{\Delta E}{\Delta t}$$

Justificação: «energia elétrica por unidade de tempo». Hipóteses: (Z), para interpretar a potência constante no modelo.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $P$ | Potência | W |
| $\Delta E$ | Energia transferida | J |
| $\Delta t$ | Intervalo de tempo | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P_R$ | W | W, depois mW | A calcular [4, 8, 12, 16, 20] |
| $\Delta E$ | J | J | Não fornecida; não é necessário calcular separadamente |
| $\Delta t$ | s | s | Não fornecido; não é necessário para calcular $P_R$ |

### F2 — Resistências em série

Original, `Formulário.pdf`, p. 1:

$$R_{eq}=\sum_i R_i$$

Justificação: fonte real e resistência externa (✅ (1), (3)–(7)); no esquema, existe um percurso único de corrente. Hipóteses (X), (Y), (Z), (W). Ver sebenta p. 3, diap. 11. Para este circuito, a expressão deduzida é $R_t=R_{\mathrm{in}}+R$.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $R_{eq}$ ou $R_t$ | Resistência total da malha | Ω |
| $R_i$ | Resistência de cada elemento | Ω |
| $i$ | Índice da soma (não é a corrente nesta fórmula) | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_t$ | Ω | Ω | A calcular [1, 5, 9, 13, 17] |
| $R_{\mathrm{in}}$ | Ω | Ω | 75, ✅ (1) |
| $R$ | Ω | Ω | 25, 50, 75, 100 ou 125; ✅ (3)–(7) |
| $i$ | — | — | Índice dos dois resistores |

### F3 — Lei de Ohm

Original, `Formulário.pdf`, p. 1:

$$V=RI$$

Justificação: a presença de resistências (✅ (1), (3)–(7)) permite relacionar corrente e queda de tensão. Hipóteses (X), (Y), (Z). Sebenta p. 2, diap. 5–6.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial no resistor | V |
| $R$ | Resistência | Ω |
| $I$ | Intensidade da corrente | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_R$ | V | V | A calcular [3, 7, 11, 15, 19] |
| $V_{\mathrm{in}}$ | V | V | Queda interna; $R_{\mathrm{in}}I$ |
| $R$ | Ω | Ω | ✅ (3)–(7) |
| $R_{\mathrm{in}}$ | Ω | Ω | ✅ (1) |
| $I$ | A | A | A calcular [2, 6, 10, 14, 18] |

### F4 — Segunda lei de Kirchhoff (lei das malhas)

Original, `Formulário.pdf`, p. 1:

$$\sum_i V_i=0$$

Justificação: a fonte com f.e.m. (✅ (2)) e as duas resistências (✅ (1), (3)–(7)) constituem uma malha fechada. Hipóteses (X), (Y), (Z). Sebenta p. 3, diap. 10.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de potencial em cada elemento da malha | V |
| $i$ | Índice dos elementos | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_{\rm fonte}$ | V | V | $+\mathcal E=+10\,\mathrm V$, ✅ (2), atravessando de − para + |
| $V_{i,\mathrm{in}}$ | V | V | $-R_{\mathrm{in}} I$, queda na resistência interna |
| $V_{i,R}$ | V | V | $-RI$, queda na carga |
| $i$ | — | — | Índice dos três elementos |

Percorrendo a malha no sentido da corrente convencional escolhido:

$$\mathcal E-R_{\mathrm{in}}I-RI=0$$

$$\mathcal E=(R_{\mathrm{in}}+R)I=R_t I$$

Como $R_t>0$, isolamos $I$:

$$I=\frac{\mathcal E}{R_t}$$

Esta expressão foi **deduzida** de F2, F3 e F4; não é uma nova fórmula física. Note que $V_R=\mathcal E-R_{\mathrm{in}}I$ também decorre da mesma malha, em concordância com a sebenta, p. 3, diap. 9.

### F5 — Potência elétrica

Original, `Formulário.pdf`, p. 1:

$$P=VI$$

Justificação: pede-se energia por unidade de tempo transferida à carga. Aplicando a lei de Ohm à resistência externa (✅ (3)–(7)), obtém-se a potência dissipada pelo efeito de Joule. Hipóteses (Y), (Z), (W). Sebenta p. 2, diap. 8.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $P$ | Potência elétrica | W |
| $V$ | Tensão no componente | V |
| $I$ | Corrente no componente | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P_R$ | W | W, depois mW | A calcular [4, 8, 12, 16, 20] |
| $V_R$ | V | V | A calcular [3, 7, 11, 15, 19] |
| $I$ | A | A | A calcular [2, 6, 10, 14, 18] |

Dedução por substituição de F3 em F5:

$$P_R=(RI)I=RI^2$$

O produto $RI^2$ refere-se à resistência externa. Não se deve utilizar $R_tI^2$ para responder à alínea a), pois isso incluiria a energia dissipada dentro da fonte.

## 5. Organização dos dados por objeto e unidades

### Fonte ideal do modelo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| F.e.m. | $\mathcal E$ | ✅ (2) 10 V | Já em SI | 10 V |
| Corrente fornecida | $I$ | Depende da carga | F4, F3 | A calcular [2, 6, 10, 14, 18] |

### Resistência interna

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_{\mathrm{in}}$ | ✅ (1) 75 Ω | Já em SI | 75 Ω |
| Queda de tensão | $V_{\mathrm{in}}$ | Depende da corrente | F3 | A determinar se necessária na verificação |

### Carga externa (um valor de cada vez)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência, ensaio 1 | $R$ | ✅ (3) 25 Ω | Já em SI | 25 Ω |
| Resistência, ensaio 2 | $R$ | ✅ (4) 50 Ω | Já em SI | 50 Ω |
| Resistência, ensaio 3 | $R$ | ✅ (5) 75 Ω | Já em SI | 75 Ω |
| Resistência, ensaio 4 | $R$ | ✅ (6) 100 Ω | Já em SI | 100 Ω |
| Resistência, ensaio 5 | $R$ | ✅ (7) 125 Ω | Já em SI | 125 Ω |
| Tensão | $V_R$ | Não fornecida | F3 | A calcular |
| Potência | $P_R$ | Não fornecida | F5 | A calcular |

### Conjunto da malha

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência total | $R_t$ | ✅ (1) e (3)–(7) | F2 | A calcular |
| Corrente única | $I$ | ✅ (2), resistência total | F3, F4 | A calcular |

Todos os dados estão em SI. Para apresentar as potências como no professor, convertem-se os resultados de W para mW **depois** do cálculo: $1\,\mathrm W=1000\,\mathrm{mW}$.

## 6. Resolução — fórmula → valores e origem → substituição → cálculo → resultado

# Alínea a) Potência transferida à resistência externa

Em cada caso calculamos primeiro a resistência total, depois a corrente comum, a tensão na carga e finalmente a potência na carga. As referências [n] são obtidas nesta ordem. Mantemos frações exatas nos cálculos para evitar arredondamentos intermédios.

## Ensaio 1 — $R=25\,\Omega$ (✅ (3))

### 🟧 [1] Resistência total da malha

**Objetivo:** reunir as resistências que são percorridas pela mesma corrente.

**Fórmula original (F2, formulário p. 1):**

$$R_{eq}=\sum_iR_i\quad\Longrightarrow\quad R_t=R_{\mathrm{in}}+R$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $R_t$ | Ω | A calcular [1] |
| $R_{\mathrm{in}}$ | Ω | 75, ✅ (1) |
| $R$ | Ω | 25, ✅ (3) |
| $i$ | — | Índice dos dois resistores |

**Substituição e cálculo:**

$$R_t=75\,\Omega+25\,\Omega=100\,\Omega$$

**Resultado [1]:** $\boxed{R_t=100\,\Omega}$. Esta é a resistência total que limita a corrente.

### 🟧 [2] Corrente da malha

**Objetivo:** determinar a corrente comum à fonte e aos dois resistores.

**Fórmulas originais (F3 e F4, formulário p. 1):**

$$V=RI,\qquad\sum_i V_i=0$$

Dedução (secção 4): $\mathcal E-R_t I=0\Rightarrow I=\mathcal E/R_t$.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $I$ | A | A calcular [2] |
| $\mathcal E$ | V | 10, ✅ (2) |
| $R_t$ | Ω | 100, [1] |
| $V_i$ | V | Variações $+\mathcal E$, $-R_{\mathrm{in}}I$, $-RI$; a determinar pela malha |
| $R_{\mathrm{in}}$, $R$ | Ω | 75 e 25, ✅ (1), (3); incluídas em $R_t$ |
| $i$ | — | Índice dos elementos da malha |

**Substituição e cálculo:**

$$I=\frac{10\,\mathrm V}{100\,\Omega}=\frac{1}{10}\,\mathrm A$$

**Resultado [2]:** $\boxed{I\approx 0{,}1\,\mathrm A}$. O sinal positivo confirma o sentido de referência da seta. A fração exata é usada na etapa seguinte.

### 🟧 [3] Tensão na resistência externa

**Objetivo:** calcular a tensão efetivamente entregue à carga, não confundi-la com os 10 V da f.e.m.

**Fórmula original (F3, formulário p. 1):**

$$V=RI$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $V_R$ | V | A calcular [3] |
| $R$ | Ω | 25, ✅ (3) |
| $I$ | A | $\frac{1}{10}$, [2] |

**Substituição e cálculo:**

$$V_R=(25\,\Omega)\left(\frac{1}{10}\,\mathrm A\right)=\frac{5}{2}\,\mathrm V$$

**Resultado [3]:** $\boxed{V_R\approx 2{,}5\,\mathrm V}$. É a diferença de potencial $V_A-V_B$ no esquema e será usada para calcular a potência.

### 🟧 [4] Potência transferida à carga

**Objetivo:** responder à alínea a) para o valor de resistência deste ensaio.

**Fórmula original (F5, formulário p. 1):**

$$P=VI$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P_R$ | W | W, depois mW | A calcular [4] |
| $V_R$ | V | V | $\frac{5}{2}$, [3] |
| $I$ | A | A | $\frac{1}{10}$, [2] |

**Substituição e cálculo:**

$$P_R=\left(\frac{5}{2}\,\mathrm V\right)\left(\frac{1}{10}\,\mathrm A\right)=\frac{1}{4}\,\mathrm W$$

$$P_R\approx 0{,}25\,\mathrm W\times\frac{1000\,\mathrm{mW}}{1\,\mathrm W}\approx 250\,\mathrm{mW}$$

**Resultado [4]:** $\boxed{P_R\approx 250\,\mathrm{mW}}$. Potência positiva significa energia absorvida pela carga e dissipada sob a forma de calor.

## Ensaio 2 — $R=50\,\Omega$ (✅ (4))

### 🟧 [5] Resistência total da malha

**Objetivo:** reunir as resistências que são percorridas pela mesma corrente.

**Fórmula original (F2, formulário p. 1):**

$$R_{eq}=\sum_iR_i\quad\Longrightarrow\quad R_t=R_{\mathrm{in}}+R$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $R_t$ | Ω | A calcular [5] |
| $R_{\mathrm{in}}$ | Ω | 75, ✅ (1) |
| $R$ | Ω | 50, ✅ (4) |
| $i$ | — | Índice dos dois resistores |

**Substituição e cálculo:**

$$R_t=75\,\Omega+50\,\Omega=125\,\Omega$$

**Resultado [5]:** $\boxed{R_t=125\,\Omega}$. Esta é a resistência total que limita a corrente.

### 🟧 [6] Corrente da malha

**Objetivo:** determinar a corrente comum à fonte e aos dois resistores.

**Fórmulas originais (F3 e F4, formulário p. 1):**

$$V=RI,\qquad\sum_i V_i=0$$

Dedução (secção 4): $\mathcal E-R_t I=0\Rightarrow I=\mathcal E/R_t$.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $I$ | A | A calcular [6] |
| $\mathcal E$ | V | 10, ✅ (2) |
| $R_t$ | Ω | 125, [5] |
| $V_i$ | V | Variações $+\mathcal E$, $-R_{\mathrm{in}}I$, $-RI$; a determinar pela malha |
| $R_{\mathrm{in}}$, $R$ | Ω | 75 e 50, ✅ (1), (4); incluídas em $R_t$ |
| $i$ | — | Índice dos elementos da malha |

**Substituição e cálculo:**

$$I=\frac{10\,\mathrm V}{125\,\Omega}=\frac{2}{25}\,\mathrm A$$

**Resultado [6]:** $\boxed{I\approx 0{,}08\,\mathrm A}$. O sinal positivo confirma o sentido de referência da seta. A fração exata é usada na etapa seguinte.

### 🟧 [7] Tensão na resistência externa

**Objetivo:** calcular a tensão efetivamente entregue à carga, não confundi-la com os 10 V da f.e.m.

**Fórmula original (F3, formulário p. 1):**

$$V=RI$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $V_R$ | V | A calcular [7] |
| $R$ | Ω | 50, ✅ (4) |
| $I$ | A | $\frac{2}{25}$, [6] |

**Substituição e cálculo:**

$$V_R=(50\,\Omega)\left(\frac{2}{25}\,\mathrm A\right)=4\,\mathrm V$$

**Resultado [7]:** $\boxed{V_R\approx 4\,\mathrm V}$. É a diferença de potencial $V_A-V_B$ no esquema e será usada para calcular a potência.

### 🟧 [8] Potência transferida à carga

**Objetivo:** responder à alínea a) para o valor de resistência deste ensaio.

**Fórmula original (F5, formulário p. 1):**

$$P=VI$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P_R$ | W | W, depois mW | A calcular [8] |
| $V_R$ | V | V | $4$, [7] |
| $I$ | A | A | $\frac{2}{25}$, [6] |

**Substituição e cálculo:**

$$P_R=\left(4\,\mathrm V\right)\left(\frac{2}{25}\,\mathrm A\right)=\frac{8}{25}\,\mathrm W$$

$$P_R\approx 0{,}32\,\mathrm W\times\frac{1000\,\mathrm{mW}}{1\,\mathrm W}\approx 320\,\mathrm{mW}$$

**Resultado [8]:** $\boxed{P_R\approx 320\,\mathrm{mW}}$. Potência positiva significa energia absorvida pela carga e dissipada sob a forma de calor.

## Ensaio 3 — $R=75\,\Omega$ (✅ (5))

### 🟧 [9] Resistência total da malha

**Objetivo:** reunir as resistências que são percorridas pela mesma corrente.

**Fórmula original (F2, formulário p. 1):**

$$R_{eq}=\sum_iR_i\quad\Longrightarrow\quad R_t=R_{\mathrm{in}}+R$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $R_t$ | Ω | A calcular [9] |
| $R_{\mathrm{in}}$ | Ω | 75, ✅ (1) |
| $R$ | Ω | 75, ✅ (5) |
| $i$ | — | Índice dos dois resistores |

**Substituição e cálculo:**

$$R_t=75\,\Omega+75\,\Omega=150\,\Omega$$

**Resultado [9]:** $\boxed{R_t=150\,\Omega}$. Esta é a resistência total que limita a corrente.

### 🟧 [10] Corrente da malha

**Objetivo:** determinar a corrente comum à fonte e aos dois resistores.

**Fórmulas originais (F3 e F4, formulário p. 1):**

$$V=RI,\qquad\sum_i V_i=0$$

Dedução (secção 4): $\mathcal E-R_t I=0\Rightarrow I=\mathcal E/R_t$.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $I$ | A | A calcular [10] |
| $\mathcal E$ | V | 10, ✅ (2) |
| $R_t$ | Ω | 150, [9] |
| $V_i$ | V | Variações $+\mathcal E$, $-R_{\mathrm{in}}I$, $-RI$; a determinar pela malha |
| $R_{\mathrm{in}}$, $R$ | Ω | 75 e 75, ✅ (1), (5); incluídas em $R_t$ |
| $i$ | — | Índice dos elementos da malha |

**Substituição e cálculo:**

$$I=\frac{10\,\mathrm V}{150\,\Omega}=\frac{1}{15}\,\mathrm A$$

**Resultado [10]:** $\boxed{I\approx 0{,}066666667\,\mathrm A}$. O sinal positivo confirma o sentido de referência da seta. A fração exata é usada na etapa seguinte.

### 🟧 [11] Tensão na resistência externa

**Objetivo:** calcular a tensão efetivamente entregue à carga, não confundi-la com os 10 V da f.e.m.

**Fórmula original (F3, formulário p. 1):**

$$V=RI$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $V_R$ | V | A calcular [11] |
| $R$ | Ω | 75, ✅ (5) |
| $I$ | A | $\frac{1}{15}$, [10] |

**Substituição e cálculo:**

$$V_R=(75\,\Omega)\left(\frac{1}{15}\,\mathrm A\right)=5\,\mathrm V$$

**Resultado [11]:** $\boxed{V_R\approx 5\,\mathrm V}$. É a diferença de potencial $V_A-V_B$ no esquema e será usada para calcular a potência.

### 🟧 [12] Potência transferida à carga

**Objetivo:** responder à alínea a) para o valor de resistência deste ensaio.

**Fórmula original (F5, formulário p. 1):**

$$P=VI$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P_R$ | W | W, depois mW | A calcular [12] |
| $V_R$ | V | V | $5$, [11] |
| $I$ | A | A | $\frac{1}{15}$, [10] |

**Substituição e cálculo:**

$$P_R=\left(5\,\mathrm V\right)\left(\frac{1}{15}\,\mathrm A\right)=\frac{1}{3}\,\mathrm W$$

$$P_R\approx 0{,}333333333\,\mathrm W\times\frac{1000\,\mathrm{mW}}{1\,\mathrm W}\approx 333{,}33333\,\mathrm{mW}$$

**Resultado [12]:** $\boxed{P_R\approx 333{,}33\,\mathrm{mW}}$. Potência positiva significa energia absorvida pela carga e dissipada sob a forma de calor.

## Ensaio 4 — $R=100\,\Omega$ (✅ (6))

### 🟧 [13] Resistência total da malha

**Objetivo:** reunir as resistências que são percorridas pela mesma corrente.

**Fórmula original (F2, formulário p. 1):**

$$R_{eq}=\sum_iR_i\quad\Longrightarrow\quad R_t=R_{\mathrm{in}}+R$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $R_t$ | Ω | A calcular [13] |
| $R_{\mathrm{in}}$ | Ω | 75, ✅ (1) |
| $R$ | Ω | 100, ✅ (6) |
| $i$ | — | Índice dos dois resistores |

**Substituição e cálculo:**

$$R_t=75\,\Omega+100\,\Omega=175\,\Omega$$

**Resultado [13]:** $\boxed{R_t=175\,\Omega}$. Esta é a resistência total que limita a corrente.

### 🟧 [14] Corrente da malha

**Objetivo:** determinar a corrente comum à fonte e aos dois resistores.

**Fórmulas originais (F3 e F4, formulário p. 1):**

$$V=RI,\qquad\sum_i V_i=0$$

Dedução (secção 4): $\mathcal E-R_t I=0\Rightarrow I=\mathcal E/R_t$.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $I$ | A | A calcular [14] |
| $\mathcal E$ | V | 10, ✅ (2) |
| $R_t$ | Ω | 175, [13] |
| $V_i$ | V | Variações $+\mathcal E$, $-R_{\mathrm{in}}I$, $-RI$; a determinar pela malha |
| $R_{\mathrm{in}}$, $R$ | Ω | 75 e 100, ✅ (1), (6); incluídas em $R_t$ |
| $i$ | — | Índice dos elementos da malha |

**Substituição e cálculo:**

$$I=\frac{10\,\mathrm V}{175\,\Omega}=\frac{2}{35}\,\mathrm A$$

**Resultado [14]:** $\boxed{I\approx 0{,}057142857\,\mathrm A}$. O sinal positivo confirma o sentido de referência da seta. A fração exata é usada na etapa seguinte.

### 🟧 [15] Tensão na resistência externa

**Objetivo:** calcular a tensão efetivamente entregue à carga, não confundi-la com os 10 V da f.e.m.

**Fórmula original (F3, formulário p. 1):**

$$V=RI$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $V_R$ | V | A calcular [15] |
| $R$ | Ω | 100, ✅ (6) |
| $I$ | A | $\frac{2}{35}$, [14] |

**Substituição e cálculo:**

$$V_R=(100\,\Omega)\left(\frac{2}{35}\,\mathrm A\right)=\frac{40}{7}\,\mathrm V$$

**Resultado [15]:** $\boxed{V_R\approx 5{,}714285714\,\mathrm V}$. É a diferença de potencial $V_A-V_B$ no esquema e será usada para calcular a potência.

### 🟧 [16] Potência transferida à carga

**Objetivo:** responder à alínea a) para o valor de resistência deste ensaio.

**Fórmula original (F5, formulário p. 1):**

$$P=VI$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P_R$ | W | W, depois mW | A calcular [16] |
| $V_R$ | V | V | $\frac{40}{7}$, [15] |
| $I$ | A | A | $\frac{2}{35}$, [14] |

**Substituição e cálculo:**

$$P_R=\left(\frac{40}{7}\,\mathrm V\right)\left(\frac{2}{35}\,\mathrm A\right)=\frac{16}{49}\,\mathrm W$$

$$P_R\approx 0{,}326530612\,\mathrm W\times\frac{1000\,\mathrm{mW}}{1\,\mathrm W}\approx 326{,}53061\,\mathrm{mW}$$

**Resultado [16]:** $\boxed{P_R\approx 326{,}53\,\mathrm{mW}}$. Potência positiva significa energia absorvida pela carga e dissipada sob a forma de calor.

## Ensaio 5 — $R=125\,\Omega$ (✅ (7))

### 🟧 [17] Resistência total da malha

**Objetivo:** reunir as resistências que são percorridas pela mesma corrente.

**Fórmula original (F2, formulário p. 1):**

$$R_{eq}=\sum_iR_i\quad\Longrightarrow\quad R_t=R_{\mathrm{in}}+R$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $R_t$ | Ω | A calcular [17] |
| $R_{\mathrm{in}}$ | Ω | 75, ✅ (1) |
| $R$ | Ω | 125, ✅ (7) |
| $i$ | — | Índice dos dois resistores |

**Substituição e cálculo:**

$$R_t=75\,\Omega+125\,\Omega=200\,\Omega$$

**Resultado [17]:** $\boxed{R_t=200\,\Omega}$. Esta é a resistência total que limita a corrente.

### 🟧 [18] Corrente da malha

**Objetivo:** determinar a corrente comum à fonte e aos dois resistores.

**Fórmulas originais (F3 e F4, formulário p. 1):**

$$V=RI,\qquad\sum_i V_i=0$$

Dedução (secção 4): $\mathcal E-R_t I=0\Rightarrow I=\mathcal E/R_t$.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $I$ | A | A calcular [18] |
| $\mathcal E$ | V | 10, ✅ (2) |
| $R_t$ | Ω | 200, [17] |
| $V_i$ | V | Variações $+\mathcal E$, $-R_{\mathrm{in}}I$, $-RI$; a determinar pela malha |
| $R_{\mathrm{in}}$, $R$ | Ω | 75 e 125, ✅ (1), (7); incluídas em $R_t$ |
| $i$ | — | Índice dos elementos da malha |

**Substituição e cálculo:**

$$I=\frac{10\,\mathrm V}{200\,\Omega}=\frac{1}{20}\,\mathrm A$$

**Resultado [18]:** $\boxed{I\approx 0{,}05\,\mathrm A}$. O sinal positivo confirma o sentido de referência da seta. A fração exata é usada na etapa seguinte.

### 🟧 [19] Tensão na resistência externa

**Objetivo:** calcular a tensão efetivamente entregue à carga, não confundi-la com os 10 V da f.e.m.

**Fórmula original (F3, formulário p. 1):**

$$V=RI$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $V_R$ | V | A calcular [19] |
| $R$ | Ω | 125, ✅ (7) |
| $I$ | A | $\frac{1}{20}$, [18] |

**Substituição e cálculo:**

$$V_R=(125\,\Omega)\left(\frac{1}{20}\,\mathrm A\right)=\frac{25}{4}\,\mathrm V$$

**Resultado [19]:** $\boxed{V_R\approx 6{,}25\,\mathrm V}$. É a diferença de potencial $V_A-V_B$ no esquema e será usada para calcular a potência.

### 🟧 [20] Potência transferida à carga

**Objetivo:** responder à alínea a) para o valor de resistência deste ensaio.

**Fórmula original (F5, formulário p. 1):**

$$P=VI$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P_R$ | W | W, depois mW | A calcular [20] |
| $V_R$ | V | V | $\frac{25}{4}$, [19] |
| $I$ | A | A | $\frac{1}{20}$, [18] |

**Substituição e cálculo:**

$$P_R=\left(\frac{25}{4}\,\mathrm V\right)\left(\frac{1}{20}\,\mathrm A\right)=\frac{5}{16}\,\mathrm W$$

$$P_R\approx 0{,}3125\,\mathrm W\times\frac{1000\,\mathrm{mW}}{1\,\mathrm W}\approx 312{,}5\,\mathrm{mW}$$

**Resultado [20]:** $\boxed{P_R\approx 312{,}5\,\mathrm{mW}}$. Potência positiva significa energia absorvida pela carga e dissipada sob a forma de calor.

## Resposta final da alínea a)

| R (Ω) | Resistência total (Ω) | Corrente (A) | Tensão na carga (V) | Potência calculada (mW) | Professor (mW) |
|---:|---:|---:|---:|---:|---:|
| 25 | 100 [1] | 0,100 [2] | 2,50 [3] | **250,00 [4]** | 250 |
| 50 | 125 [5] | 0,080 [6] | 4,00 [7] | **320,00 [8]** | 320 |
| 75 | 150 [9] | 0,066666… [10] | 5,00 [11] | **333,33 [12]** | 334 |
| 100 | 175 [13] | 0,057142… [14] | 5,714285… [15] | **326,53 [16]** | 326 |
| 125 | 200 [17] | 0,050 [18] | 6,25 [19] | **312,50 [20]** | 312 |

**Conclusão da alínea a):** a potência cresce inicialmente, atinge o maior valor dos cinco ensaios para $R=75\,\Omega$ e depois diminui. A corrente, pelo contrário, diminui à medida que R aumenta. A tensão na carga aumenta, mas a potência é o produto da tensão pela corrente.

**Comparação com o professor:** os dois primeiros valores coincidem exatamente. Os restantes apresentam diferenças inferiores a 1 mW, compatíveis com aproximações numéricas, mas não todas com o arredondamento usual ao mW mais próximo: 333,33 mW não arredonda a 334 mW, e 326,53 mW arredonda a 327 mW. O valor 312,50 mW está num ponto de empate para arredondamento ao inteiro. A precisão foi mantida até ao fim; não se alteram as contas para obter os números impressos. A conclusão física é a mesma.

# Alínea b) Demonstrar a condição de máxima potência

## 🟧 [21] Deduzir a função potência em função da resistência externa

**Objetivo:** deixar de estudar apenas cinco casos e obter uma expressão válida para qualquer carga óhmica não negativa.

**Fórmulas originais (formulário, p. 1):**

$$R_{eq}=\sum_iR_i,\qquad V=RI,\qquad\sum_iV_i=0,\qquad P=VI$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $P_R(R)$ | W | Função a deduzir [21] |
| $R$ | Ω | Variável independente, $R\geq0$ (Y) |
| $R_{\mathrm{in}}$ | Ω | Constante positiva; 75 no caso particular, ✅ (1) |
| $\mathcal E$ | V | Constante; 10 no caso particular, ✅ (2) |
| $R_t$ | Ω | $R_{\mathrm{in}}+R$ (F2) |
| $I$ | A | $\mathcal E/(R_{\mathrm{in}}+R)$, deduzida de F4 e F3 |
| $V_R$ | V | $RI$ (F3) |
| $V_i$ | V | Variações algébricas na malha, F4 |
| $R_i$ | Ω | Resistências interna e externa, F2 |
| $i$ | — | Índice dos elementos nas somas |

**Substituição e cálculo algébrico (sem substituir ainda a carga por um número):**

$$P_R=V_R I=(RI)I=RI^2$$

$$P_R=R\left(\frac{\mathcal E}{R_{\mathrm{in}}+R}\right)^2$$

**Resultado [21] — relação deduzida das fórmulas do formulário:**

$$\boxed{P_R(R)=\frac{\mathcal E^2 R}{(R_{\mathrm{in}}+R)^2}}$$

Esta expressão mostra simultaneamente o efeito da resistência externa no numerador e na corrente (através do denominador). É a função que vamos maximizar.

## 🟧 [22] Determinar a resistência que maximiza a potência

**Objetivo:** provar que o máximo não é apenas uma coincidência entre os cinco valores da alínea a).

**Fórmulas físicas de origem, formulário p. 1 (F3, F4, F5):**

$$V=RI,\qquad\sum_iV_i=0,\qquad P=VI$$

A partir delas já deduzimos em [21] a função a estudar:

$$P_R(R)=\mathcal E^2\frac{R}{(R_{\mathrm{in}}+R)^2}$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $P_R$ | W | Função [21] |
| $R$ | Ω | Variável, $R\geq0$ (Y) |
| $R_{\mathrm{in}}$ | Ω | Constante positiva (X); 75 Ω no caso concreto ✅ (1) |
| $\mathcal E$ | V | Constante não nula (X); 10 V ✅ (2) |
| $dP_R/dR$ | W/Ω | Derivada matemática, a determinar |
| $R_*$ | Ω | Valor que maximiza a função; a calcular [22] |
| $V,I,V_i,i$ | V, A, V, — | Grandezas de F3–F5 já incorporadas em [21], sem nova substituição |

### Método principal — derivada

A derivada é uma ferramenta matemática, não uma fórmula física adicional. Indica se a potência cresce ou diminui quando R varia. Como $\mathcal E$ e $R_{\mathrm{in}}$ são constantes, derivamos apenas em relação a R.

Regra matemática do quociente:

$$\left(\frac{u}{w}\right)'=\frac{u'w-uw'}{w^2}$$

Neste caso:

$$u=R,\quad u'=1,\quad w=(R_{\mathrm{in}}+R)^2,\quad w'=2(R_{\mathrm{in}}+R)$$

Substituindo:

$$\frac{dP_R}{dR}=\mathcal E^2\frac{(R_{\mathrm{in}}+R)^2-2R(R_{\mathrm{in}}+R)}{(R_{\mathrm{in}}+R)^4}$$

Colocando o fator comum em evidência e simplificando (o denominador nunca é nulo no domínio físico):

$$\frac{dP_R}{dR}=\frac{\mathcal E^2(R_{\mathrm{in}}+R)(R_{\mathrm{in}}-R)}{(R_{\mathrm{in}}+R)^4}$$

$$\frac{dP_R}{dR}=\frac{\mathcal E^2(R_{\mathrm{in}}-R)}{(R_{\mathrm{in}}+R)^3}$$

Para um extremo interior, a derivada tem de ser nula:

$$\frac{\mathcal E^2(R_{\mathrm{in}}-R)}{(R_{\mathrm{in}}+R)^3}=0$$

Como $\mathcal E\ne0$ e $R_{\mathrm{in}}+R>0$, só o fator $R_{\mathrm{in}}-R$ pode ser nulo:

$$R_{\mathrm{in}}-R=0\quad\Longrightarrow\quad R=R_{\mathrm{in}}$$

### Confirmar que é realmente um máximo

Anular a derivada não basta para provar um máximo. É preciso verificar a mudança do seu sinal.

| Intervalo | Sinal de $R_{\mathrm{in}}-R$ | Sinal da derivada | Comportamento de $P_R$ |
|---|---|---|---|
| $0\leq R<R_{\mathrm{in}}$ | Positivo | Positivo | Crescente |
| $R=R_{\mathrm{in}}$ | Nulo | Nulo | Máximo |
| $R>R_{\mathrm{in}}$ | Negativo | Negativo | Decrescente |

O denominador e $\mathcal E^2$ são sempre positivos. A potência cresce até $R_{\mathrm{in}}$ e diminui depois, portanto o máximo é global no domínio $R\geq0$.

**Resultado [22]:**

$$\boxed{R_*=R_{\mathrm{in}}}$$

Para os dados do exercício, $R_*=75\,\Omega$ (✅ (1)). Esta é a **resposta pedida na alínea b)**. A seguir calculamos a potência máxima como complemento e verificação.

## 🟧 [23] Calcular a potência máxima (complemento)

**Fórmula original (F5, formulário p. 1):**

$$P=VI$$

Usamos a expressão deduzida em [21], com a condição [22].

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P_{R,\max}$ | W | W, depois mW | A calcular [23] |
| $\mathcal E$ | V | V | 10, ✅ (2) |
| $R_{\mathrm{in}}$ | Ω | Ω | 75, ✅ (1) |
| $R_*$ | Ω | Ω | $R_{\mathrm{in}}$, [22] |
| $V_R$ | V | V | Incorporada em [21]; 5 V, [11] |
| $I$ | A | A | Incorporada em [21]; $1/15$ A, [10] |

**Substituição e cálculo algébrico:**

$$P_{R,\max}=\frac{\mathcal E^2 R_{\mathrm{in}}}{(R_{\mathrm{in}}+R_{\mathrm{in}})^2}=\frac{\mathcal E^2}{4R_{\mathrm{in}}}$$

$$P_{R,\max}=\frac{(10\,\mathrm V)^2}{4\times75\,\Omega}=\frac{1}{3}\,\mathrm W$$

**Resultado [23]:**

$$\boxed{P_{R,\max}=333{,}33\ldots\,\mathrm{mW}}$$

Coincide com o valor obtido no ensaio de 75 Ω [12].

## Resposta final da alínea b)

A potência transferida à resistência externa é máxima quando a resistência externa é igual à resistência interna da fonte: $\boxed{R=R_{\mathrm{in}}}$. Para este exercício, $R=75\,\Omega$ e $P_{R,\max}\approx333{,}33\,\mathrm{mW}$.

A condição coincide com a que o professor pede para demonstrar; a sua resposta impressa não fornece uma demonstração adicional a comparar.

### Gráfico complementar

![Potência em função da resistência externa](Grafico_Exercicio_06_Circuitos.png)

Os pontos assinalados correspondem aos cinco ensaios da alínea a). A curva foi gerada diretamente a partir de [21]; não representa medições experimentais. A linha vertical mostra o máximo demonstrado em [22].

## 7. Verificação e interpretação física

### 7.1. Verificação independente do máximo — sem derivadas

Partimos da função [21] (deduzida de F2–F5). A desigualdade matemática $(R-R_{\mathrm{in}})^2\geq0$ implica:

$$R^2-2RR_{\mathrm{in}}+R_{\mathrm{in}}^2\geq0$$

Somando $4RR_{\mathrm{in}}$ aos dois membros:

$$(R+R_{\mathrm{in}})^2\geq4RR_{\mathrm{in}}$$

Para $R>0$ e $R_{\mathrm{in}}>0$, segue-se:

$$P_R(R)=\frac{\mathcal E^2 R}{(R+R_{\mathrm{in}})^2}\leq\frac{\mathcal E^2}{4R_{\mathrm{in}}}$$

A igualdade só ocorre quando $R-R_{\mathrm{in}}=0$. Para $R=0$, [21] dá $P_R=0$, também inferior ao máximo. Confirmamos [22] e [23] independentemente da derivação.

### 7.2. Verificação de unidades

| Grandeza | Análise dimensional | Resultado |
|---|---|---|
| Corrente | V/Ω | A |
| Tensão | Ω·A | V |
| Potência | V·A = J/s | W |
| Função [21] | V²·Ω/Ω² = V²/Ω | W |
| Derivada | W/Ω | W/Ω |

### 7.3. Verificação energética no ponto de potência máxima

Usando F3, F4 e F5 (p. 1 do formulário), verificamos com os resultados já conhecidos [10], [11], [12] e ✅ (1), (2):

- Tensão interna: $R_{\mathrm{in}}I=75\,\Omega\times(1/15)\,\mathrm A=5\,\mathrm V$; a tensão na carga é 5 V [11]. A soma das duas quedas é 10 V, igual à f.e.m.
- Potência da fonte ideal: $\mathcal E I=10\,\mathrm V\times(1/15)\,\mathrm A=2/3\,\mathrm W$.
- Potência interna dissipada: $V_{\mathrm{in}} I=5\,\mathrm V\times(1/15)\,\mathrm A=1/3\,\mathrm W$.
- Potência da carga: $1/3\,\mathrm W$ [12]. A soma das potências dissipadas é $2/3\,\mathrm W$, igual à fornecida.

O máximo de potência na carga não corresponde ao máximo de rendimento energético. Neste ponto, metade da potência produzida pela fonte ideal é dissipada na resistência interna. Não se deve confundir a máxima transferência de potência com a mínima dissipação interna.

### 7.4. Coerência física dos limites

- Quando R tende para zero, a carga fica praticamente em curto-circuito: há corrente, mas a tensão na carga tende para zero; a potência na carga tende para zero.
- Quando R tende para infinito, a corrente tende para zero, embora a tensão terminal se aproxime da f.e.m.; a potência na carga também tende para zero.
- Entre os dois extremos existe um máximo, confirmado pelos dois métodos matemáticos.

## 8. Resumo para o exame

| Questão | O que identificar |
|---|---|
| Matéria? | «resistência interna» → fonte real; «energia elétrica por unidade de tempo» → potência elétrica. |
| Fórmulas? | Formulário p. 1: $R_{eq}=\sum_iR_i$, $V=RI$, $\sum_iV_i=0$, $P=VI$ e $P=\Delta E/\Delta t$. |
| Hipóteses? | Fonte real de f.e.m. e resistência interna constantes; carga óhmica; fios ideais; circuito resistivo em corrente contínua; cinco ensaios separados. |
| Resposta a)? | 250,00; 320,00; 333,33; 326,53; 312,50 mW, respetivamente. Maior potência quando R = 75 Ω. |
| Resposta b)? | $R=R_{\mathrm{in}}$, provado pela mudança de sinal da derivada e confirmado por uma desigualdade algébrica. |

**O que memorizar:** a resistência interna está em série com a carga no modelo da fonte real; a corrente é a mesma nos dois resistores; a tensão nos terminais da fonte não é a sua f.e.m. quando circula corrente; para obter a potência na carga, usar a tensão nessa carga e a corrente que a percorre. A condição de máxima potência não tem de ser decorada como fórmula isolada: deduz-se da lei de Ohm, da lei das malhas e da expressão da potência.

**Fontes consultadas:** `Formulário.pdf`, p. 1; `Aula 4_5.pdf`, pp. 2–3, diapositivos 5, 6, 8, 9, 10 e 11. Os resultados impressos do professor foram usados apenas para comparação, após os cálculos.
