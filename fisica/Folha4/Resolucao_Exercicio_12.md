![alt text](image-13.png)
![alt text](image-12.png)
## 1. Leitura do esquema

O núcleo é a região central; a bainha envolve-o. A luz entra pela face perpendicular ao eixo da fibra e refrata-se. No limite de aceitação, o ângulo de incidência na interface núcleo–bainha é o ângulo crítico. O raio transmitido nessa interface seria tangente à superfície; para incidências superiores ao ângulo crítico ocorre reflexão interna total. O desenho representa um raio meridional ilustrativo e não está à escala angular.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «O seno do ângulo de incidência máxima (também conhecido como o seno do ângulo de aceitação) é conhecido como abertura numérica da fibra.» | ✅ (1) Definição: $A.N.=\sin\phi$, sendo $\phi$ o ângulo máximo com o eixo (normal à face de entrada). | Justifica usar a abertura numérica e a função seno inversa. |
| «Sendo os índices de refração do núcleo e da bainha respetivamente nₙ e nᵦ» | Núcleo: $n_n$; bainha: $n_b$. Na alínea a) são simbólicos. | Justifica aplicar Snell às interfaces e o ângulo crítico na interface núcleo–bainha. |
| «mostre que a abertura numérica pode ser expressa como ((nₙ)² − (nᵦ)²)¹/²» | 🟧 [1] Demonstrar a expressão, não apenas copiá-la. | Relacionar a refração à entrada com o limite da reflexão interna total. |
| «nₙ=1,486» | ✅ (2) $n_n=1,486$ (adimensional). | Permite calcular o índice da bainha e a abertura numérica. |
| «(nₙ − nᵦ)/nₙ=0,010» | ✅ (3) Diferença relativa de índices: $\delta=0,010$ (adimensional). | Relação algébrica que permite isolar $n_b$. |
| «Qual o ângulo de aceitação» | 🟧 [4] $\phi$ a calcular. | Inverter a função seno após obter a abertura numérica. |

### Conceitos essenciais

- Índice de refração: grandeza adimensional que caracteriza a propagação da luz num meio.
- Normal: reta perpendicular à interface. Os ângulos de Snell são medidos em relação à normal.
- Ângulo de aceitação $\phi$: semiângulo máximo do cone de entrada, medido em relação ao eixo da fibra. Não é o ângulo total do cone.
- Ângulo crítico $\theta_c$: ângulo de incidência no núcleo para o qual o raio transmitido na bainha faz 90° com a normal.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Meio exterior é o ar, $n_0=1$. | A definição dada é $A.N.=\sin\phi$ e o formulário usa essa convenção; o enunciado não identifica explicitamente o exterior. | Para eliminar $n_0$ da Lei de Snell na entrada. |
| (Y) | Núcleo e bainha homogéneos, interfaces planas localmente, fibra reta com face de entrada perpendicular ao eixo. | Modelo geométrico da fibra representado na sebenta, diapositivo 37. | Para relacionar os ângulos internos por complementaridade. |
| (Z) | Raio meridional (contido num plano que inclui o eixo), com $n_n>n_b>0$. | Modelo de reflexão interna total da sebenta; a diferença relativa positiva confirma a ordem na alínea b). | Para aplicar o ângulo crítico e a geometria do esquema. |
| (W) | Considera-se o limite de aceitação, $\theta_i=\theta_c$. | O enunciado pede a incidência máxima à entrada. | Para determinar a fronteira entre guiamento e perda por refração. |

A igualdade crítica é a situação limite; para reflexão interna total acima desse limite exige-se $\theta_i>\theta_c$. O modelo não descreve modos eletromagnéticos completos, curvaturas ou perdas reais. Não se conhecem as dimensões da fibra, mas não são necessárias.

## 4. Fórmulas originais do formulário e unidades SI

### F1 — Lei de Snell (Formulário.pdf, p. 2)

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

Justificação: excertos ✅ (1), (2), (3) e identificação dos dois meios na alínea a). Há passagem da luz pela interface de entrada. Hipóteses (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1$ | Índice do meio incidente | 1 (adimensional) |
| $n_2$ | Índice do meio de destino | 1 |
| $\theta_{incidente}$ | Ângulo de incidência com a normal | rad |
| $\theta_{refratado}$ | Ângulo de refração com a normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_1=n_0$ | 1 | 1 | 1, hipótese (X) e formulário p. 2 |
| $n_2=n_n$ | 1 | 1 | Simbólico em a); 1,486 ✅ (2) em b) |
| $\theta_{incidente}=\phi$ | rad | ° | a calcular [4] |
| $\theta_{refratado}=r$ | rad | ° | Simbólico; eliminado em [1] |

### F2 — Ângulo crítico (Formulário.pdf, p. 2)

$$\theta_{critico}=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

Justificação: o ângulo de incidência máxima à entrada ✅ (1) corresponde ao limite de guiamento no núcleo. Hipóteses (Y), (Z), (W). A luz incide do núcleo para a bainha, não ao contrário.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\theta_{critico}=\theta_c$ | Ângulo crítico na interface | rad |
| $n_{transmitido}$ | Índice do meio de destino | 1 |
| $n_{incidente}$ | Índice do meio de origem | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\theta_c$ | rad | ° | Simbólico; eliminado em [1] |
| $n_{transmitido}=n_b$ | 1 | 1 | Simbólico em a); a calcular [2] em b) |
| $n_{incidente}=n_n$ | 1 | 1 | Simbólico em a); 1,486 ✅ (2) em b) |

### F3 — Abertura numérica (Formulário.pdf, p. 2)

$$A.N.=\sin\phi=\sqrt{n_{nucleo}^2-n_{bainha}^2}$$

Justificação: é precisamente a grandeza definida em ✅ (1), pedida na alínea a) e necessária para a alínea b), com ✅ (2) e ✅ (3). Hipóteses (X), (Y), (Z), (W). A expressão será demonstrada em [1].

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $A.N.$ | Abertura numérica | 1 |
| $\phi$ | Semiângulo de aceitação | rad |
| $n_n$ | Índice do núcleo | 1 |
| $n_b$ | Índice da bainha | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $A.N.$ | 1 | 1 | a demonstrar [1]; a calcular [3] |
| $\phi$ | rad | ° | a calcular [4] |
| $n_n$ | 1 | 1 | 1,486 ✅ (2) |
| $n_b$ | 1 | 1 | a calcular [2] |

Usaremos graus na calculadora (modo DEG), embora a unidade SI de ângulo seja o radiano. A conversão é $180^\circ=\pi\,\mathrm{rad}$. Os índices e a abertura numérica não têm unidades.

### Fundamentação nas sebentas

| Sebenta | Página PDF / diapositivo | Informação confirmada |
|---|---|---|
| Aulas_8_9.pdf | 8 / 29–30 | Reflexão, refração e Lei de Snell. |
| Aulas_8_9.pdf | 9 / 34–35 | Ângulo crítico, raio transmitido a 90° e condição $n_1>n_2$. |
| Aulas_8_9.pdf | 10 / 37 | Propagação por reflexão interna total na interface núcleo–bainha; desenho do cone e fórmula da abertura numérica. |

## 5. Unidades, incógnitas e tabelas por objeto

| Referência | Grandeza | Unidade escolhida | Estado inicial |
|---|---|---|---|
| 🟧 [1] | Expressão da abertura numérica | 1 | a demonstrar |
| 🟧 [2] | Índice da bainha | 1 | a calcular |
| 🟧 [3] | Abertura numérica | 1 | a calcular |
| 🟧 [4] | Ângulo de aceitação | ° | a calcular |

### Meio exterior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_0$ | (X), formulário p. 2 | Nenhuma | 1 |

### Núcleo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_n$ | ✅ (2) | Nenhuma | 1,486 |
| Ângulo interno com o eixo | $r$ | Geometria (Y) | Eliminação simbólica em [1] | a eliminar |

### Bainha

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_b$ | ✅ (2), ✅ (3) | Isolamento algébrico [2] | a calcular |

### Conjunto fibra e interface

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Diferença relativa | $\delta$ | ✅ (3) | Nenhuma | 0,010 |
| Ângulo crítico | $\theta_c$ | (Z), (W) | Eliminação simbólica [1] | a eliminar |
| Abertura numérica | $A.N.$ | ✅ (1) | Demonstração [1], cálculo [3] | a calcular |
| Ângulo de aceitação | $\phi$ | ✅ (1) | Seno inverso [4] | a calcular |

## 6. Resolução — alínea a)

### 🟧 [1] Demonstrar a expressão da abertura numérica

**Objetivo:** obter a fórmula pedida a partir das leis físicas do formulário.

**Fórmulas originais (p. 2):**

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$
$$\theta_c=\sin^{-1}(n_{transmitido}/n_{incidente})$$

**Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1=n_0$ | 1 | 1 | 1 (X), formulário |
| $n_2=n_n$ | 1 | 1 | Simbólico, enunciado a) |
| $n_b$ | 1 | 1 | Simbólico, enunciado a) |
| $\theta_{incidente}=\phi$ na entrada | rad | ° | Simbólico, ✅ (1) |
| $\theta_{refratado}=r$ na entrada | rad | ° | Simbólico, a eliminar |
| $\theta_c$ | rad | ° | Simbólico, a eliminar (W) |
| $\theta_t$ na bainha | rad | ° | 90°, condição crítica (W) |
| $A.N.$ | 1 | 1 | a demonstrar [1] |

**Substituição e cálculos:**

Na face de entrada, a normal é paralela ao eixo. A Lei de Snell fica:

$$n_0\sin\phi=n_n\sin r$$

Como $n_0=1$ (X):

$$\sin\phi=n_n\sin r\qquad (1)$$

Na interface lateral núcleo–bainha, a normal é perpendicular ao eixo. Assim, no raio limite, por geometria (Y), (Z), (W):

$$r+\theta_c=90^\circ$$
$$\sin r=\sin(90^\circ-\theta_c)=\cos\theta_c$$

Substituindo em (1):

$$\sin\phi=n_n\cos\theta_c\qquad (2)$$

Da expressão original do ângulo crítico, ou equivalentemente de Snell com $\theta_t=90^\circ$:

$$\theta_c=\sin^{-1}\left(\frac{n_b}{n_n}\right)$$
$$\sin\theta_c=\frac{n_b}{n_n}$$

Usamos agora a identidade trigonométrica (matemática, não uma nova lei física):

$$\sin^2\theta_c+\cos^2\theta_c=1$$
$$\cos^2\theta_c=1-\left(\frac{n_b}{n_n}\right)^2$$

Como o ângulo crítico é agudo, escolhemos a raiz positiva:

$$\cos\theta_c=\sqrt{1-\frac{n_b^2}{n_n^2}}$$

Substituímos em (2):

$$\sin\phi=n_n\sqrt{1-\frac{n_b^2}{n_n^2}}$$
$$\sin\phi=n_n\sqrt{\frac{n_n^2-n_b^2}{n_n^2}}$$
$$\sin\phi=\frac{n_n}{n_n}\sqrt{n_n^2-n_b^2}$$

O índice $n_n$ cancela porque é positivo e não nulo.

Pela definição ✅ (1), $A.N.=\sin\phi$.

**Resultado [1] — resposta da alínea a):**

$$\boxed{A.N.=\sin\phi=\sqrt{n_n^2-n_b^2}}$$

A expressão coincide com a que o enunciado pede demonstrar e com a fórmula da página 2 do formulário. É adimensional. Se o exterior não for ar, a mesma dedução fornece $n_0\sin\phi=\sqrt{n_n^2-n_b^2}$; logo a igualdade direta com o seno depende de (X).

**Próximo passo:** determinar $n_b$ para utilizar [1] numericamente.

## 7. Resolução — alínea b)

### 🟧 [2] Calcular o índice de refração da bainha

**Objetivo:** obter o índice em falta.

**Relação original do enunciado (não é uma fórmula física exterior):**

$$\delta=\frac{n_n-n_b}{n_n}$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\delta$ | 1 | 1 | 0,010 ✅ (3) |
| $n_n$ | 1 | 1 | 1,486 ✅ (2) |
| $n_b$ | 1 | 1 | a calcular [2] |

**Substituição e cálculos:**

$$\delta n_n=n_n-n_b$$
$$n_b=n_n-\delta n_n=n_n(1-\delta)$$
$$n_b=1,486(1-0,010)=1,486\times0,990$$

**Resultado [2]:**

$$\boxed{n_b=1,47114}$$

A diferença relativa de 0,010 significa que o índice da bainha é 1% inferior ao do núcleo, não que a diferença absoluta seja 0,010. Confirma-se $n_n>n_b$ (Z).

**Próximo passo:** utilizar os dois índices na expressão demonstrada.

### 🟧 [3] Calcular a abertura numérica

**Fórmula original (Formulário.pdf, p. 2), demonstrada em [1]:**

$$A.N.=\sin\phi=\sqrt{n_n^2-n_b^2}$$

Hipóteses (X), (Y), (Z), (W).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_n$ | 1 | 1 | 1,486 ✅ (2) |
| $n_b$ | 1 | 1 | 1,47114 [2] |
| $A.N.$ | 1 | 1 | a calcular [3] |
| $\phi$ | rad | ° | a calcular [4] |

**Substituição e cálculos:**

$$A.N.=\sqrt{(1,486)^2-(1,47114)^2}$$
$$A.N.=\sqrt{2,208196-2,1642528996}$$
$$A.N.=\sqrt{0,0439431004}$$

**Resultado [3]:**

$$\boxed{A.N.\approx0,2096260967}$$

O resultado é adimensional e encontra-se entre zero e um, pelo que admite um ângulo de aceitação real no ar.

**Próximo passo:** obter o ângulo através da função seno inversa.

### 🟧 [4] Calcular o ângulo de aceitação

**Fórmula original (Formulário.pdf, p. 2):**

$$A.N.=\sin\phi=\sqrt{n_n^2-n_b^2}$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A.N.$ | 1 | 1 | 0,20962609665783594 [3] |
| $n_n$ | 1 | 1 | 1,486 ✅ (2), incorporado em [3] |
| $n_b$ | 1 | 1 | 1,47114 [2], incorporado em [3] |
| $\phi$ | rad | ° | a calcular [4] |

**Substituição e cálculos:**

$$\sin\phi=A.N.$$ 
$$\phi=\sin^{-1}(A.N.)$$
$$\phi=\sin^{-1}(0,20962609665783594)$$

No intervalo físico de 0° a 90°, a função seno inversa fornece o ângulo procurado. Calculadora em DEG:

$$\phi\approx12,10044146^\circ$$

**Resultado [4] — resposta da alínea b):**

$$\boxed{\phi\approx12,1^\circ}$$

O professor apresenta 12,1°: coincide. Trata-se do semiângulo do cone de entrada, não do ângulo total nem do ângulo crítico na interface lateral. O ângulo em radianos é aproximadamente 0,21119 rad, por conversão geométrica.

## 8. Verificação e interpretação

| Verificação | Conclusão |
|---|---|
| Unidades | Índices e abertura numérica adimensionais; ângulo em graus (SI: rad). |
| Ordem dos índices | $1,486>1,47114>0$, condição necessária ao guiamento. |
| Radicando | Positivo: 0,0439431004. |
| Intervalo do seno | $0<0,2096260967<1$. |
| Geometria | A normal à entrada é axial; a normal à parede lateral é perpendicular ao eixo. |
| Sentido físico | Aumentar a incidência à entrada aumenta o ângulo interno com o eixo e diminui a incidência relativamente à normal lateral. |
| Limite | Incidências de entrada inferiores ao semiângulo de aceitação satisfazem a condição de reflexão interna total neste modelo; a igualdade é o caso crítico. |
| Limitações | A hipótese de ar e o modelo meridional são explícitos. Não se calculam perdas, modos ou dispersão. |

## 9. Resumo para o exame

**Matéria?** «ângulo de aceitação», «abertura numérica», «índices de refração do núcleo e da bainha» indicam ótica geométrica e reflexão interna total.

**Fórmulas?** Lei de Snell, ângulo crítico e abertura numérica, todas na p. 2 do formulário. A complementaridade e a identidade seno² + cosseno² = 1 são relações matemáticas.

**Hipóteses?** (X) ar; (Y) fibra reta e interfaces do modelo; (Z) raio meridional e núcleo com índice maior; (W) condição limite.

**Respostas por alínea?**

| Alínea | Resultado | Professor |
|---|---|---|
| a) | $A.N.=\sqrt{n_n^2-n_b^2}$ | Expressão pedida demonstrada |
| b) | $\phi\approx12,1^\circ$ | 12,1° |

**O que memorizar?** Medir os ângulos sempre em relação à normal apropriada; distinguir ângulo crítico, semiângulo de aceitação e ângulo total do cone; interpretar corretamente diferenças relativas; conservar precisão até ao fim e usar DEG quando se trabalha em graus.

## 10. Visualização no VS Code

Extrair o ZIP, manter o PNG na mesma pasta deste Markdown e abrir a pré-visualização com `Ctrl + Shift + V`. As equações usam delimitadores LaTeX `$...$` e `$$...$$`.
