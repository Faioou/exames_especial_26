![alt text](image-41.png)
![alt text](image-40.png)

*Figura 1 — Esquema original em vista no plano $xy$. O referencial é destro, com $+z$ a sair da folha. O símbolo $\otimes$ significa entrada na folha ($-z$). As setas mostram componentes dos vetores fornecidos, não as forças ainda desconhecidas. Não estão à escala. O campo elétrico desenhado é o das alíneas a) e b); em c) pretende-se outro campo.*

## 1. Fundamentação literal do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um corpo de massa 400 g» | ✅ (1) $m=400\,\mathrm{g}$ | A massa permite obter a aceleração pela segunda lei de Newton e a força gravítica. |
| «carregado com uma carga negativa de −4 C» | ✅ (2) $q=-4\,\mathrm C$ | A carga é negativa: inverte o sentido da força elétrica relativamente ao campo e o do produto vetorial magnético. |
| «um campo elétrico definido pelo vetor $\vec E=3\vec e_x-2\vec e_y\,(NC^{-1})$» | ✅ (3) $E_x=3$, $E_y=-2$, $E_z=0$ em N/C | Permite calcular a força elétrica $q\vec E$. |
| «um campo magnético $\vec B=-4\vec e_z\,(T)$» | ✅ (4) $B_x=B_y=0$, $B_z=-4\,\mathrm T$ | Juntamente com a velocidade, determina a força magnética. |
| «entra com uma velocidade $\vec v=4\vec e_y-2\vec e_z\,(ms^{-1})$» | ✅ (5) $v_x=0$, $v_y=4$, $v_z=-2$ em m/s | Justifica o produto vetorial da velocidade pelo campo magnético. A componente paralela ao campo não contribui para a força magnética. |
| «Determine a força eletromagnética a que o corpo é sujeito logo que entra no espaço referido» | a) 🟧 [4] $\vec F_{em}=?$ | Usar a força de Lorentz: soma das forças elétrica e magnética no instante de entrada. |
| «existe um campo gravítico com uma aceleração da gravidade definida por $\vec g=-10\vec e_z\,(ms^{-2})$» | ✅ (6) $g_x=g_y=0$, $g_z=-10\,\mathrm{m/s^2}$ | A força gravítica passa a integrar a resultante; usar Newton. |
| «Qual a aceleração a que o corpo fica sujeito nesta situação?» | b) 🟧 [7] $\vec a=?$ | Dividir a força total pela massa. |
| «sob a ação do campo magnético referido no enunciado e também sob o efeito do campo gravítico» | Mantêm-se ✅ (4) e ✅ (6) | As forças magnética e gravítica terão de ser compensadas pelo novo campo elétrico. |
| «Determine o vetor campo elétrico para que o corpo se movimente com velocidade constante» | c) 🟧 [9] $\vec E_c=?$; condição $\vec a=\vec0$ | A segunda lei de Newton impõe força total nula, permitindo isolar o campo elétrico. |

**Matéria:** Temática 3 — campos magnéticos, força magnética, força eletromagnética (força de Lorentz), com aplicação da segunda lei de Newton.

**Conceitos:** um versor $\vec e_x$, $\vec e_y$ ou $\vec e_z$ identifica uma direção e um sentido positivo. O módulo de um vetor é não negativo, mas as suas componentes podem ser negativas. O produto vetorial não é uma multiplicação comum: produz um vetor perpendicular aos dois vetores envolvidos (quando não são paralelos). A força eletromagnética não inclui a gravidade; a força total pode incluí-la. Velocidade constante significa que o vetor velocidade, e não apenas o seu módulo, se mantém constante.

**Fontes consultadas — páginas físicas dos PDF:**

- `Formulário.pdf`, p. 1: força elétrica, força magnética, força de Lorentz, segunda lei de Newton. Não é necessário usar a constante $g=9,81$ da p. 2, pois o enunciado fornece expressamente $\vec g=-10\vec e_z\,\mathrm{m/s^2}$.
- `aula_6_7.pdf`, p. 2, diapositivos 6 e 7: força magnética, regra da mão direita e cálculo por determinante; diapositivo 8: a força magnética não altera o módulo da velocidade por si só. P. 3, diapositivos 11 e 12: força de Lorentz e compensação das forças elétrica e magnética. Neste exercício, a compensação da alínea c) inclui também a gravidade, por aplicação de Newton.
- `2_3_aulas_cargas_campos_potencial.pdf`, p. 9, diapositivo 17: relação entre força elétrica, carga, campo e aceleração.
- `1_aula inicial.pdf`, p. 10, diapositivo 19: prefixos do SI.

## 2. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Base cartesiana destra: $\vec e_x\times\vec e_y=\vec e_z$ | Convenção habitual para os versores do enunciado | Determinar os sinais do produto vetorial. |
| (Y) | Em a) consideram-se apenas forças elétrica e magnética; em b) e c) acrescenta-se a gravidade, sem outras forças | O enunciado introduz o campo gravítico apenas em b) e pede os campos considerados em cada alínea | Aplicar a segunda lei de Newton à resultante indicada. |
| (Z) | Em b) e c), considera-se a velocidade instantânea de entrada indicada em a) | Não é indicada outra velocidade ou um intervalo de tempo decorrido | Reutilizar a força magnética. Se b) ou c) se referirem a um instante posterior com velocidade diferente, seria necessário conhecer essa velocidade. |
| (W) | Em c), o campo elétrico procurado substitui o inicial; os campos magnético e gravítico mantêm os valores dados ao longo da trajetória | Pede-se o vetor campo elétrico para manter velocidade constante sob os outros dois campos | A compensação total mantém a velocidade inicial enquanto estes campos forem constantes. Se variarem no espaço ou no tempo, a compensação tem de ser satisfeita localmente. |

A gravidade tem sentido explicitamente negativo de $z$; aqui não há ambiguidade de sinal. Não se supõe movimento uniforme nas alíneas a) ou b). O instante inicial é indicado em a) e adotado em b) e c) pela hipótese (Z).

## 3. Fórmulas originais do formulário, símbolos e unidades

### 3.1. Força magnética

**Expressão original — Formulário.pdf, p. 1:**

$$
\vec F_m=q\vec v\times\vec B
$$

**Justificação:** ✅ (2), (4), (5) — carga em movimento num campo magnético. Hipótese (X). Sebenta `aula_6_7.pdf`, p. 2, diapositivos 6–7.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$ | Força magnética | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_m$ | N | N | 🟧 [2] A calcular |
| $q$ | C | C | −4, ✅ (2) |
| $\vec v$ | m/s | m/s | $(0,4,-2)$, ✅ (5) |
| $\vec B$ | T | T | $(0,0,-4)$, ✅ (4) |

### 3.2. Força elétrica

**Expressão original — Formulário.pdf, p. 1:**

$$
\vec F=q\vec E
$$

Nesta resolução escrevemos $\vec F_e$ para identificar a força elétrica e distingui-la de $\vec F_m$.

**Justificação:** ✅ (2), (3) e pedido c). O corpo carregado está sujeito a campo elétrico; uma carga negativa sofre uma força de sentido contrário ao campo. Hipóteses (Y), (W). Sebenta `2_3_aulas_cargas_campos_potencial.pdf`, p. 9, diapositivo 17.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C (equivalente a V/m) |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_e$ | N | N | 🟧 [3] A calcular em a); [8] a calcular em c) |
| $q$ | C | C | −4, ✅ (2) |
| $\vec E$ | N/C | N/C | $(3,-2,0)$, ✅ (3); em c) $\vec E_c$ a calcular [9] |

### 3.3. Força eletromagnética (Lorentz)

**Expressão original — Formulário.pdf, p. 1:**

$$
\vec F_{em}=q\vec E+q\vec v\times\vec B
$$

**Justificação:** ✅ (2)–(5) e pedido a). Existem simultaneamente dois campos; a força de Lorentz reúne as duas contribuições. Hipóteses (X), (Y). Sebenta `aula_6_7.pdf`, p. 3, diapositivo 11.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{em}$ | Força eletromagnética | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_{em}$ | N | N | 🟧 [4] A calcular |
| $q$ | C | C | −4, ✅ (2) |
| $\vec E$ | N/C | N/C | $(3,-2,0)$, ✅ (3) |
| $\vec v$ | m/s | m/s | $(0,4,-2)$, ✅ (5) |
| $\vec B$ | T | T | $(0,0,-4)$, ✅ (4) |

### 3.4. Segunda lei de Newton

**Expressão original — Formulário.pdf, p. 1:**

$$
\sum_i\vec F_i=m\vec a
$$

**Justificação:** ✅ (1), (6) e pedidos b), c). Em b) procura-se a aceleração sob os três campos. Em c) a velocidade constante exige aceleração nula, logo força total nula. Hipóteses (Y), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força que atua | N |
| $\sum_i\vec F_i$ | Soma vetorial das forças | N |
| $i$ | Índice das forças | Adimensional |
| $m$ | Massa do corpo | kg |
| $\vec a$ | Aceleração | m/s² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_i$ | N | N | Elétrica [3] (ou [8] em c), magnética [2], gravítica [5], a calcular |
| $\sum_i\vec F_i$ | N | N | 🟧 [6] A calcular em b); zero em c), condição de velocidade constante |
| $i$ | — | — | Índice das forças, sem valor numérico a substituir |
| $m$ | kg | kg | 400 g, ✅ (1); converter [1] |
| $\vec a$ | m/s² | m/s² | 🟧 [7] A calcular em b); zero em c) |

**Dedução da relação gravítica (não é uma fórmula física adicional importada):** a aceleração que o campo gravítico, isoladamente, imprime ao corpo é $\vec g$. Aplicando Newton a essa contribuição, obtemos $\vec F_g=m\vec g$. Ao somar as forças, a contribuição gravítica mantém-se $m\vec g$. O valor de $\vec g$ vem de ✅ (6), não das constantes do formulário.

## 4. Tabelas por objeto e região — dados e incógnitas

### 4.1. Corpo carregado

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Massa | $m$ | 400 g, ✅ (1) | Converter g em kg | [1] A calcular |
| Carga | $q$ | −4 C, ✅ (2) | Já em SI | −4 C |
| Velocidade inicial | $\vec v$ | ✅ (5) | Já em SI | $(0,4,-2)$ m/s |
| Força magnética | $\vec F_m$ | ✅ (2), (4), (5) | Produto vetorial | [2] A calcular |
| Força elétrica | $\vec F_e$ | ✅ (2), (3) | Multiplicação escalar por vetor | [3] A calcular |
| Força eletromagnética | $\vec F_{em}$ | [2], [3] | Soma vetorial | [4] A calcular |
| Força gravítica | $\vec F_g$ | [1], ✅ (6) | Newton | [5] A calcular |
| Força total | $\vec F_{total}$ | [4], [5] | Soma vetorial | [6] A calcular |
| Aceleração | $\vec a$ | [6], [1] | Newton | [7] A calcular |

### 4.2. Região dos campos

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campo elétrico original | $\vec E$ | ✅ (3) | Já em SI | $(3,-2,0)$ N/C |
| Campo magnético | $\vec B$ | ✅ (4) | Já em SI | $(0,0,-4)$ T |
| Aceleração gravítica | $\vec g$ | ✅ (6) | Já em SI; apenas b), c) | $(0,0,-10)$ m/s² |
| Força elétrica compensadora | $\vec F_{e,c}$ | [2], [5], condição $\vec a=\vec0$ | Compensação vetorial | [8] A calcular |
| Novo campo elétrico | $\vec E_c$ | [8], ✅ (2) | Isolar campo em $\vec F_e=q\vec E$ | [9] A calcular |

## 5. Resolução sequencial

Em todos os passos: fórmula → valores e origem → substituição → cálculos → resultado → ligação ao próximo passo. Usaremos a notação $(u_x,u_y,u_z)$ como abreviatura de $u_x\vec e_x+u_y\vec e_y+u_z\vec e_z$.

### 🟧 [1] Preparação — converter a massa em kg

**Relação de conversão:** $1\,\mathrm g=10^{-3}\,\mathrm{kg}$ (prefixos SI, `1_aula inicial.pdf`, p. 10, diapositivo 19; não é uma fórmula física).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $m$ original | kg | g | 400 g, ✅ (1) |
| $m$ convertido | kg | kg | [1] A calcular |
| Fator de conversão | kg/g | kg/g | $10^{-3}$, prefixo mili |

**Substituição e cálculo:**

$$
m=400\,\mathrm g\times\frac{10^{-3}\,\mathrm{kg}}{1\,\mathrm g}=400\times10^{-3}\,\mathrm{kg}=0,400\,\mathrm{kg}
$$

**Resultado [1]:** $\boxed{m=0,400\,\mathrm{kg}}$.

A massa não é necessária para a força de Lorentz da alínea a), mas será necessária em b) e c).

---

# Alínea a) — Força eletromagnética ao entrar na região

### 🟧 [2] Força magnética

**Objetivo:** obter a contribuição magnética antes de a somar à elétrica.

**Fórmula original (Formulário.pdf, p. 1):**

$$
\vec F_m=q\vec v\times\vec B
$$

**Valores e origem:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_m$ | N | [2] A calcular |
| $q$ | C | −4, ✅ (2) |
| $\vec v$ | m/s | $(0,4,-2)$, ✅ (5) |
| $\vec B$ | T | $(0,0,-4)$, ✅ (4) |
| $\vec e_x,\vec e_y,\vec e_z$ | — | Versores, hipótese (X) |

**Substituição:**

$$
\vec F_m=(-4\,\mathrm C)\left[(4\vec e_y-2\vec e_z)\,\mathrm{m/s}\times(-4\vec e_z)\,\mathrm T\right]
$$

**Cálculo por determinante** (definição matemática do produto vetorial, sebenta `aula_6_7.pdf`, p. 2, diapositivo 7):

$$
\vec v\times\vec B=
\begin{vmatrix}
\vec e_x & \vec e_y & \vec e_z\\
0 & 4 & -2\\
0 & 0 & -4
\end{vmatrix}\,\frac{\mathrm{m\,T}}{\mathrm s}
$$

Desenvolvendo pela primeira linha, com sinais $+,-,+$:

$$
\begin{aligned}
\vec v\times\vec B={}&[4(-4)-(-2)(0)]\vec e_x\\
&-[0(-4)-(-2)(0)]\vec e_y\\
&+[0(0)-4(0)]\vec e_z\\
={}&-16\vec e_x\,\frac{\mathrm{m\,T}}{\mathrm s}
\end{aligned}
$$

Agora aplicamos o sinal da carga, sem o esquecer:

$$
\vec F_m=(-4)(-16)\vec e_x\,\mathrm{C\,m\,T/s}=64\vec e_x\,\mathrm N
$$

**Resultado [2]:**

$$
\boxed{\vec F_m=64\vec e_x\,\mathrm N}
$$

A força tem intensidade 64 N, direção $x$ e sentido positivo. Confirmação pela regra da mão direita: $\vec e_y\times(-\vec e_z)=-\vec e_x$, mas a carga negativa inverte esse resultado. A componente $v_z=-2$ é paralela a $\vec B$ e produz produto vetorial nulo. Não se deve multiplicar diretamente o módulo da velocidade pelo módulo de $B$ sem atender ao ângulo.

Vamos agora calcular a força elétrica para obter a resultante eletromagnética.

### 🟧 [3] Força elétrica

**Fórmula original (Formulário.pdf, p. 1):** $\vec F=q\vec E$ (aqui $\vec F_e$).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_e$ | N | [3] A calcular |
| $q$ | C | −4, ✅ (2) |
| $\vec E$ | N/C | $(3,-2,0)$, ✅ (3) |

**Substituição e cálculo:**

$$
\begin{aligned}
\vec F_e&=(-4\,\mathrm C)(3\vec e_x-2\vec e_y)\,\mathrm{N/C}\\
&=[(-4)(3)\vec e_x+(-4)(-2)\vec e_y]\,\mathrm N\\
&=(-12\vec e_x+8\vec e_y)\,\mathrm N
\end{aligned}
$$

**Resultado [3]:** $\boxed{\vec F_e=(-12\vec e_x+8\vec e_y)\,\mathrm N}$.

Por a carga ser negativa, a força elétrica aponta em sentido contrário ao campo original. Já temos as duas forças para aplicar Lorentz.

### 🟧 [4] Força eletromagnética — resposta a)

**Fórmula original (Formulário.pdf, p. 1):**

$$
\vec F_{em}=q\vec E+q\vec v\times\vec B
$$

Pelas definições dos passos [2] e [3], esta expressão pode ser escrita como $\vec F_{em}=\vec F_e+\vec F_m$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_{em}$ | N | [4] A calcular |
| $q$ | C | −4, ✅ (2), incorporado em [2] e [3] |
| $\vec E$ | N/C | $(3,-2,0)$, ✅ (3), incorporado em [3] |
| $\vec v$ | m/s | $(0,4,-2)$, ✅ (5), incorporado em [2] |
| $\vec B$ | T | $(0,0,-4)$, ✅ (4), incorporado em [2] |
| $\vec F_e$ | N | $(-12,8,0)$, [3] |
| $\vec F_m$ | N | $(64,0,0)$, [2] |

**Substituição e cálculo:**

$$
\begin{aligned}
\vec F_{em}&=(-12\vec e_x+8\vec e_y)\,\mathrm N+64\vec e_x\,\mathrm N\\
&=[(-12+64)\vec e_x+(8+0)\vec e_y+(0+0)\vec e_z]\,\mathrm N\\
&=(52\vec e_x+8\vec e_y)\,\mathrm N
\end{aligned}
$$

> **Resposta final a) — 🟧 [4]**
>
> $$\boxed{\vec F_{em}=(52\vec e_x+8\vec e_y)\,\mathrm N}$$
>
> A força resultante está no plano $xy$, com componentes positivas em $x$ e $y$. Não inclui a gravidade. Não foi fornecida solução oficial do professor para comparação.

Esta força será reutilizada em b), juntamente com a força gravítica.

---

# Alínea b) — Aceleração sob os três campos

### 🟧 [5] Força gravítica

**Fórmula original (Formulário.pdf, p. 1):**

$$
\sum_i\vec F_i=m\vec a
$$

Para a contribuição gravítica isolada, $\vec a=\vec g$, logo $\vec F_g=m\vec g$. Trata-se da dedução indicada na secção 3.4.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_g=\sum_i\vec F_i$ (gravidade isolada) | N | [5] A calcular |
| $i$ | — | Índice; neste cálculo apenas a gravidade |
| $m$ | kg | 0,400, [1] |
| $\vec a=\vec g$ (gravidade isolada) | m/s² | $(0,0,-10)$, ✅ (6) |

**Substituição e cálculo:**

$$
\vec F_g=(0,400\,\mathrm{kg})(-10\vec e_z\,\mathrm{m/s^2})=-4\vec e_z\,\mathrm N
$$

**Resultado [5]:** $\boxed{\vec F_g=-4\vec e_z\,\mathrm N}$.

A força gravítica tem o sentido da aceleração da gravidade, independentemente do sinal da carga elétrica. Falta adicioná-la à força eletromagnética.

### 🟧 [6] Força total sob os três campos

**Fórmulas originais (Formulário.pdf, p. 1):**

$$
\sum_i\vec F_i=m\vec a,\qquad \vec F_{em}=q\vec E+q\vec v\times\vec B
$$

Pelas hipóteses (Y), (Z), a soma das forças é $\vec F_{total}=\vec F_{em}+\vec F_g$. A força de Lorentz não inclui a gravidade.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\sum_i\vec F_i=\vec F_{total}$ | N | [6] A calcular |
| $i$ | — | Índice das forças elétrica, magnética e gravítica |
| $m$ | kg | 0,400, [1]; só necessário para a aceleração |
| $\vec a$ | m/s² | [7] A calcular |
| $\vec F_{em}$ | N | $(52,8,0)$, [4] |
| $q$ | C | −4, ✅ (2), incorporado em [4] |
| $\vec E$ | N/C | $(3,-2,0)$, ✅ (3), incorporado em [4] |
| $\vec v$ | m/s | $(0,4,-2)$, ✅ (5), incorporado em [4] |
| $\vec B$ | T | $(0,0,-4)$, ✅ (4), incorporado em [4] |
| $\vec F_g$ | N | $(0,0,-4)$, [5] |

**Substituição e cálculo:**

$$
\begin{aligned}
\vec F_{total}&=(52\vec e_x+8\vec e_y)\,\mathrm N-4\vec e_z\,\mathrm N\\
&=(52\vec e_x+8\vec e_y-4\vec e_z)\,\mathrm N
\end{aligned}
$$

**Resultado [6]:** $\boxed{\vec F_{total}=(52\vec e_x+8\vec e_y-4\vec e_z)\,\mathrm N}$.

A resultante tem agora três componentes. Vamos dividir pela massa.

### 🟧 [7] Aceleração — resposta b)

**Fórmula original (Formulário.pdf, p. 1):**

$$
\sum_i\vec F_i=m\vec a
$$

Como $m\ne0$, isolamos $\vec a=\vec F_{total}/m$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec a$ | m/s² | [7] A calcular |
| $\sum_i\vec F_i=\vec F_{total}$ | N | $(52,8,-4)$, [6] |
| $i$ | — | Índice das três forças |
| $m$ | kg | 0,400, [1] |

**Substituição e cálculo:**

$$
\begin{aligned}
\vec a&=\frac{(52\vec e_x+8\vec e_y-4\vec e_z)\,\mathrm N}{0,400\,\mathrm{kg}}\\
&=\left(\frac{52}{0,400}\vec e_x+\frac{8}{0,400}\vec e_y-\frac{4}{0,400}\vec e_z\right)\,\mathrm{m/s^2}\\
&=(130\vec e_x+20\vec e_y-10\vec e_z)\,\mathrm{m/s^2}
\end{aligned}
$$

> **Resposta final b) — 🟧 [7]**
>
> $$\boxed{\vec a=(130\vec e_x+20\vec e_y-10\vec e_z)\,\mathrm{m/s^2}}$$
>
> A aceleração tem o sentido da força total. A componente $z$ é exclusivamente gravítica neste cenário. Trata-se da aceleração instantânea para a velocidade fornecida. Não foi disponibilizada solução oficial para comparação.

Em c), queremos substituir o campo elétrico por outro que anule esta tendência de aceleração, mantendo a velocidade inicial.

---

# Alínea c) — Campo elétrico para velocidade constante

### 🟧 [8] Força elétrica compensadora

**Objetivo:** encontrar a força elétrica capaz de compensar simultaneamente a força magnética e a força gravítica. Não se deve anular apenas a força magnética, pois a gravidade também atua.

**Fórmulas originais (Formulário.pdf, p. 1):**

$$
\sum_i\vec F_i=m\vec a,\qquad \vec F_{em}=q\vec E+q\vec v\times\vec B
$$

**Condição física:** «velocidade constante» significa $\vec a=\vec0$ durante o movimento. Aplicando Newton:

$$
\vec F_{e,c}+\vec F_m+\vec F_g=m\vec0=\vec0
$$

Isolando a nova força elétrica (álgebra vetorial):

$$
\vec F_{e,c}=-\vec F_m-\vec F_g
$$

É a extensão da compensação exemplificada na sebenta `aula_6_7.pdf`, p. 3, diapositivo 12, agora incluindo gravidade pela segunda lei de Newton. Hipóteses (X), (Y), (Z), (W).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_{e,c}$ | N | [8] A calcular |
| $\vec F_m$ | N | $(64,0,0)$, [2], (Z) |
| $\vec F_g$ | N | $(0,0,-4)$, [5] |
| $\sum_i\vec F_i$ | N | $\vec0$, condição de velocidade constante |
| $i$ | — | Índice das três forças |
| $m$ | kg | 0,400, [1], multiplica aceleração nula |
| $\vec a$ | m/s² | $\vec0$, condição do enunciado |
| $\vec F_{em}$ | N | Não se reutiliza [4]: muda com o novo campo elétrico |
| $q$ | C | −4, ✅ (2), incorporado em [2]; usado em [9] |
| $\vec E_c$ | N/C | [9] A calcular |
| $\vec v$ | m/s | $(0,4,-2)$, ✅ (5), incorporado em [2] |
| $\vec B$ | T | $(0,0,-4)$, ✅ (4), incorporado em [2] |

**Substituição e cálculo:**

$$
\begin{aligned}
\vec F_{e,c}&=-64\vec e_x\,\mathrm N-(-4\vec e_z\,\mathrm N)\\
&=(-64\vec e_x+4\vec e_z)\,\mathrm N
\end{aligned}
$$

**Resultado [8]:** $\boxed{\vec F_{e,c}=(-64\vec e_x+4\vec e_z)\,\mathrm N}$.

A nova força elétrica deve apontar em $-x$ para contrariar a força magnética e em $+z$ para contrariar a gravidade. Não tem componente $y$, pois nenhuma das outras duas forças tem componente $y$.

### 🟧 [9] Campo elétrico necessário — resposta c)

**Fórmula original (Formulário.pdf, p. 1):**

$$
\vec F=q\vec E
$$

Aplicando ao novo campo elétrico, $\vec F_{e,c}=q\vec E_c$. Como $q\ne0$:

$$
\vec E_c=\frac{\vec F_{e,c}}{q}
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec E_c$ | N/C | [9] A calcular |
| $\vec F_{e,c}$ | N | $(-64,0,4)$, [8] |
| $q$ | C | −4, ✅ (2) |

**Substituição e cálculo:**

$$
\begin{aligned}
\vec E_c&=\frac{(-64\vec e_x+4\vec e_z)\,\mathrm N}{-4\,\mathrm C}\\
&=\left(\frac{-64}{-4}\vec e_x+\frac{4}{-4}\vec e_z\right)\,\mathrm{N/C}\\
&=(16\vec e_x-\vec e_z)\,\mathrm{N/C}
\end{aligned}
$$

> **Resposta final c) — 🟧 [9]**
>
> $$\boxed{\vec E_c=(16\vec e_x-\vec e_z)\,\mathrm{N/C}}$$
>
> O campo elétrico aponta no plano $xz$, com componente positiva em $x$ e negativa em $z$. A carga negativa inverte o sentido da força relativamente ao campo. O resultado é o campo elétrico total que deve substituir o anterior, não apenas uma correção a adicionar. Não foi fornecida solução oficial.

## 6. Verificação e interpretação

### 6.1. Unidades e sinais

| Grandeza | Verificação dimensional | Resultado |
|---|---|---|
| Força magnética | $\mathrm{C\,(m/s)\,T=N}$, unidade indicada em `aula_6_7.pdf`, p. 2, diapositivo 6 | N |
| Força elétrica | $\mathrm{C\,(N/C)=N}$ | N |
| Força gravítica | $\mathrm{kg\,(m/s^2)=N}$ | N |
| Aceleração | $\mathrm{N/kg=m/s^2}$ | m/s² |
| Campo elétrico | $\mathrm{N/C}$ | N/C |

- $\vec F_m$ aponta em $+x$ e é perpendicular a $\vec v$ e $\vec B$, como exige o produto vetorial.
- Em a), $\vec F_e$ aponta no sentido oposto a $\vec E$, por $q<0$.
- Em b), a aceleração gravítica indicada é exatamente $-10\vec e_z$, não $-9,81\vec e_z$.
- Em c), a força elétrica nova e o campo novo são antiparalelos, por $q<0$.

### 6.2. Verificação independente da alínea c)

**Fórmulas originais (Formulário.pdf, p. 1):**

$$
\vec F_{em}=q\vec E+q\vec v\times\vec B,\qquad \sum_i\vec F_i=m\vec a
$$

A dedução direta para a velocidade constante é:

$$
q\vec E_c+q\vec v\times\vec B+m\vec g=\vec0
$$

Dividindo por $q\ne0$:

$$
\vec E_c=-\vec v\times\vec B-\frac{m\vec g}{q}
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec E_c$ | N/C | [9], a confirmar |
| $\vec F_{em}$ | N | Depende de $\vec E_c$; não é [4] |
| $\sum_i\vec F_i$ | N | $\vec0$, condição c) |
| $i$ | — | Índice das três forças |
| $\vec a$ | m/s² | $\vec0$, condição c) |
| $\vec v$ | m/s | $(0,4,-2)$, ✅ (5) |
| $\vec B$ | T | $(0,0,-4)$, ✅ (4) |
| $\vec v\times\vec B$ | T·m/s = N/C | $-16\vec e_x$, cálculo [2] |
| $m$ | kg | 0,400, [1] |
| $\vec g$ | m/s² | $(0,0,-10)$, ✅ (6) |
| $q$ | C | −4, ✅ (2) |

**Substituição:**

$$
\vec E_c=-(-16\vec e_x)\,\mathrm{N/C}-\frac{(0,400\,\mathrm{kg})(-10\vec e_z\,\mathrm{m/s^2})}{-4\,\mathrm C}
=(16\vec e_x-\vec e_z)\,\mathrm{N/C}
$$

Confirma [9]. Esta é uma expressão deduzida do formulário, não uma fórmula adicional a memorizar. Se a velocidade pretendida fosse diferente da inicial, esta relação geral deveria ser aplicada à nova velocidade.

**Verificação por substituição na força total:**

$$
\vec F_{e,c}=(-4\,\mathrm C)(16\vec e_x-\vec e_z)\,\mathrm{N/C}=(-64\vec e_x+4\vec e_z)\,\mathrm N
$$

$$
\begin{aligned}
\vec F_{total,c}&=\vec F_{e,c}+\vec F_m+\vec F_g\\
&=[(-64+64)\vec e_x+(0+0)\vec e_y+(4-4)\vec e_z]\,\mathrm N\\
&=\vec0\,\mathrm N
\end{aligned}
$$

Logo $\vec a=\vec0$ pela segunda lei de Newton, e a velocidade permanece constante no modelo (W). Não significa que cada força seja nula: são as suas componentes que se compensam.

**Distinção adicional:** se se pedisse o campo a acrescentar ao original, seria a diferença vetorial $\vec E_c-\vec E=(13\vec e_x+2\vec e_y-\vec e_z)\,\mathrm{N/C}$. Não é o campo solicitado na alínea c).

## 7. Resumo para o exame

| Matéria? Excerto do enunciado | Fórmula do formulário, p. 1, e motivo |
|---|---|
| «carga negativa», «campo elétrico» | $\vec F=q\vec E$: determina a força e o sinal inverte a orientação do campo. |
| «campo magnético», «velocidade» | $\vec F_m=q\vec v\times\vec B$: produto vetorial, não produto escalar. |
| «força eletromagnética» | $\vec F_{em}=q\vec E+q\vec v\times\vec B$: combina as duas forças. |
| «campo gravítico», «aceleração» | $\sum_i\vec F_i=m\vec a$: soma as três forças; deduz $\vec F_g=m\vec g$. |
| «velocidade constante» | A mesma lei de Newton com $\vec a=\vec0$: força total nula, compensação vetorial. |

**Hipóteses essenciais:** referencial destro; ausência de outras forças relevantes; velocidade instantânea dada; campo elétrico substituído em c), restantes campos mantidos constantes.

| Alínea | Resposta final |
|---|---|
| a) [4] | $\vec F_{em}=(52\vec e_x+8\vec e_y)\,\mathrm N$ |
| b) [7] | $\vec a=(130\vec e_x+20\vec e_y-10\vec e_z)\,\mathrm{m/s^2}$ |
| c) [9] | $\vec E_c=(16\vec e_x-\vec e_z)\,\mathrm{N/C}$ |

**O que memorizar:** a carga deve conservar o sinal; o produto vetorial tem ordem e sinais; a força eletromagnética exclui a gravidade; não confundir velocidade constante com módulo constante; para o equilíbrio dinâmico todas as componentes da força total devem anular-se. Em exame, converter primeiro a massa para kg, identificar os campos ativos, calcular componentes e só depois interpretar os sinais.

Não foram fornecidas soluções oficiais. Os resultados foram verificados por substituição nas expressões originais. Mantêm-se os valores calculados diretamente a partir dos dados do enunciado, sem arredondamentos intermédios.

## 8. Visualização no VS Code

Extraia o ZIP, mantenha o Markdown e a imagem PNG na mesma pasta e abra o Markdown. Pressione **Ctrl + Shift + V** para a pré-visualização. O ficheiro JPEG é uma alternativa para abrir o esquema separadamente. As equações usam delimitadores `$...$` e `$$...$$`; confirme que a renderização de matemática do Markdown está ativa no VS Code.
