![alt text](image-49.png)
![alt text](image-48.png)

**Física Aplicada — Temática 3: campo magnético, força de Lorentz e movimento de partículas carregadas.**

## 1. Leitura do esboço visual

O esquema representa o plano $yz$, com $+y$ para a direita, $+z$ para cima e $+x$ a sair da folha ($\odot$). Esta escolha forma um referencial cartesiano destro, pois $\vec e_y\times\vec e_z=\vec e_x$. O campo magnético é perpendicular ao desenho; o campo elétrico e a velocidade inicial pertencem ao plano desenhado. Os vetores não estão à escala. As forças e o raio são incógnitas, pelo que os seus sentidos e valores serão demonstrados nos cálculos. Não se desenhou uma circunferência completa porque o enunciado não garante que a trajetória seja circular.

## 2. Fundamentação exclusivamente a partir do enunciado

### 2.1. Dados diretos e seleção da matéria

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma partícula com carga 1,85 x 10⁻¹² C» | ✅ (1) $q=+1,85\times10^{-12}\,\mathrm C$; carga positiva | A partícula é eletricamente carregada; tanto a força elétrica como a magnética dependem de $q$. |
| «desloca-se com velocidade» $\vec v=3,0\times10^6\vec e_y$ «m/s» | ✅ (2) $\vec v_0=3,0\times10^6\vec e_y\,\mathrm{m/s}$ | A carga encontra-se em movimento; permite usar o produto vetorial da força magnética. |
| «existe um campo magnético» $\vec B=5,5\times10^{-2}\vec e_x$ «T» | ✅ (3) $\vec B=5,5\times10^{-2}\vec e_x\,\mathrm T$ | A combinação de $q$, $\vec v$ e $\vec B$ permite calcular $\vec F_m$. A direção de $\vec B$ é perpendicular a $\vec v_0$. |
| «e um campo elétrico» $\vec E=6,0\times10^3\vec e_z$ «V/m» | ✅ (4) $\vec E=6,0\times10^3\vec e_z\,\mathrm{V/m}$ | Existe também força elétrica; a força eletromagnética deve incluir as duas contribuições. |
| «A força eletromagnética que atua sobre a partícula» | 🟧 [3] $\vec F_{em}=?$ | Escolher a força de Lorentz. Calcularemos primeiro as suas parcelas [1] e [2]. |
| «Supondo que a partícula possui uma massa de 1,8 x 10⁻¹⁹ kg» | ✅ (5) $m=1,8\times10^{-19}\,\mathrm{kg}$ | A massa liga a força à aceleração pela segunda lei de Newton. |
| «qual o raio da sua possível trajetória?» | 🟧 [4] $R=?$ | A expressão da força centrípeta permite obter o raio de curvatura inicial, se a força resultante for perpendicular à velocidade nesse instante. Não prova que o raio permaneça constante. |
| «A velocidade com que deveria ser lançada a partícula para não sofrer desvio na sua trajetória» | 🟧 [5] $\vec v_*= ?$ | Procurar uma velocidade que anule a força de Lorentz; verificar se é única. |

### 2.2. Conceitos novos e fontes das sebentas

- **Campo magnético:** grandeza vetorial, em tesla. A força magnética depende da velocidade da carga e é perpendicular ao plano definido pela velocidade e pelo campo. `aula_6_7.pdf`, p. 2, diapositivos 6 e 7 (incluindo regra da mão direita e determinante).
- **Força elétrica:** atua sobre uma carga num campo elétrico, mesmo se a carga estiver em repouso. `2_3_aulas_cargas_campos_potencial.pdf`, p. 9, diapositivo 17, apresenta $\vec F_e=q\vec E$ e a segunda lei de Newton.
- **Força de Lorentz:** soma vetorial das forças elétrica e magnética. `aula_6_7.pdf`, p. 3, diapositivo 11.
- **Movimento sem desvio por compensação:** o exemplo do seletor de velocidades mostra a oposição entre forças elétrica e magnética. `aula_6_7.pdf`, p. 3, diapositivo 12.
- **Curvatura:** o campo magnético pode mudar a direção da velocidade sem mudar o seu módulo. `aula_6_7.pdf`, p. 2, diapositivo 8. Esta afirmação refere-se à contribuição magnética, não à força eletromagnética completa.

As páginas indicadas são as páginas físicas dos PDF; os números de diapositivo são os impressos nas sebentas. As fórmulas físicas utilizadas abaixo constam de `Formulário.pdf`, p. 1. As relações adicionais são deduzidas delas ou são definições matemáticas e conversões de unidades.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Referencial cartesiano destro, com versores $\vec e_x,\vec e_y,\vec e_z$ | Notação vetorial utilizada no enunciado | Determinar sinais dos produtos vetoriais. |
| (Y) | Considerar apenas as forças elétrica e magnética | São os únicos campos referidos; não se informa sobre outras forças | Identificar a força total com a força eletromagnética nas alíneas b) e c). Na a), a própria força pedida é eletromagnética. |
| (Z) | Modelo clássico, não relativista | É o modelo do formulário; a velocidade é cerca de 1% de $c$ (constante da p. 2) | Aplicar as expressões de Newton e força centrípeta. |
| (W) | Interpretar b) como raio de curvatura no instante em que vale $\vec v_0$ | Não é indicado outro instante nem se afirma que a trajetória é circular | Utilizar o raio do círculo que aproxima localmente a trajetória. |
| (U) | Na alínea c), os campos mantêm os valores e orientações indicados ao longo do percurso | O exercício fornece vetores sem dependência espacial ou temporal | A compensação inicial pode manter-se durante o movimento. |
| (V) | Para obter uma única velocidade na alínea c), manter a direção inicial $+y$, sem componente paralela a $\vec B$ | O enunciado fornece a direção inicial, mas não exige expressamente que seja conservada na nova situação | Apresentar a solução particular usual de exame e distinguir a família de soluções. |

**Limitação essencial:** o campo elétrico não é nulo. Portanto, não é legítimo assumir que a partícula realiza movimento circular uniforme em todo o percurso apenas porque se encontra num campo magnético. O raio global de uma circunferência não é garantido. O valor da alínea b) será o raio de curvatura inicial; a hipótese de campo elétrico desprezável será avaliada separadamente, não adotada silenciosamente.

## 4. Fórmulas do formulário e unidades

### 4.1. F1 — Força magnética

**Expressão original — Formulário.pdf, p. 1:**

$$
\boxed{\vec F_m=q\vec v\times\vec B}
$$

Justificação: ✅ (1), (2), (3) — carga em movimento num campo magnético; hipótese (X). A definição matemática do módulo do produto vetorial fornece $F_m=|q|vB\sin\theta$ (confirmada na sebenta, p. 2, diapositivo 7). O ângulo $\theta$ é entre os vetores velocidade e campo, não entre a força e a velocidade.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$ | Força magnética | N |
| $q$ | Carga com sinal | C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |
| $\theta$ | Ângulo entre os vetores (expressão do módulo) | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_m$ | N | N | 🟧 [1] A calcular |
| $q$ | C | C | $+1,85\times10^{-12}$ ✅ (1) |
| $\vec v$ | m/s | m/s | $3,0\times10^6\vec e_y$ ✅ (2) |
| $\vec B$ | T | T | $5,5\times10^{-2}\vec e_x$ ✅ (3) |
| $\theta$ | rad | graus | $90^\circ$ pela perpendicularidade dos eixos (X) |

### 4.2. F2 — Força elétrica

**Expressão original — Formulário.pdf, p. 1:**

$$
\boxed{\vec F_e=q\vec E}
$$

Justificação: ✅ (1), (4), carga sujeita a campo elétrico. O sinal positivo de $q$ permite concluir que a força elétrica terá o mesmo sentido do campo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C ou V/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_e$ | N | N | 🟧 [2] A calcular |
| $q$ | C | C | $+1,85\times10^{-12}$ ✅ (1) |
| $\vec E$ | V/m | N/C | $6,0\times10^3\vec e_z$ ✅ (4) |

### 4.3. F3 — Força de Lorentz

**Expressão original — Formulário.pdf, p. 1:**

$$
\boxed{\vec F_{em}=q\vec E+q\vec v\times\vec B}
$$

Justificação: ✅ (1)–(4), coexistência dos dois campos e carga em movimento. Por identificação de F1 e F2, deduzimos $\vec F_{em}=\vec F_e+\vec F_m$. A soma é vetorial, não necessariamente soma das intensidades. Para c), a condição de compensação utiliza ainda (Y), (U) e, para a solução particular, (V).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{em}$ | Força eletromagnética | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | V/m |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_{em}$ | N | N | 🟧 [3] A calcular em a); nula por escolha em c) |
| $q$ | C | C | $+1,85\times10^{-12}$ ✅ (1) |
| $\vec E$ | V/m | N/C | $6,0\times10^3\vec e_z$ ✅ (4) |
| $\vec v$ | m/s | m/s | ✅ (2) em a); 🟧 [5] a calcular em c) |
| $\vec B$ | T | T | $5,5\times10^{-2}\vec e_x$ ✅ (3) |

### 4.4. F4 — Segunda lei de Newton

**Expressão original — Formulário.pdf, p. 1:**

$$
\boxed{\sum_i\vec F_i=m\vec a}
$$

Justificação: ✅ (5), massa fornecida, e força eletromagnética a determinar em a); hipóteses (Y), (Z). Permite relacionar a força total com a aceleração. Se $\vec a=\vec0$, a velocidade vetorial é constante.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força aplicada | N |
| $\sum_i\vec F_i$ | Força resultante | N |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração | m/s² |
| $i$ | Índice das forças | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_i$ | N | N | [1], [2] a calcular |
| $\sum_i\vec F_i$ | N | N | [3] a calcular em b); zero na compensação em c) |
| $m$ | kg | kg | $1,8\times10^{-19}$ ✅ (5) |
| $\vec a$ | m/s² | m/s² | Não é pedida numericamente; zero na compensação em c) |
| $i$ | — | — | Índice das forças elétrica e magnética |

### 4.5. F5 — Força centrípeta

**Expressão original — Formulário.pdf, p. 1:**

$$
\boxed{F_c=m\frac{v^2}{R}}
$$

Justificação: a alínea b) pede um raio; ✅ (2), (5) e [3] fornecem velocidade, massa e força. Só se pode identificar $F_c$ com o módulo da força resultante se esta for normal à trajetória. Aplicam-se (Y), (Z), (W). A definição matemática de círculo de curvatura local permite aplicar a mesma expressão à componente normal instantânea de uma trajetória não circular: essa componente produz a mesma curvatura que a de um círculo tangente nesse ponto. Não se trata de acrescentar uma nova lei física ao formulário.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_c$ | Módulo da componente normal da força resultante | N |
| $m$ | Massa | kg |
| $v$ | Módulo da velocidade instantânea | m/s |
| $R$ | Raio de curvatura | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_c$ | N | N | A identificar com [3] após verificar a perpendicularidade |
| $m$ | kg | kg | $1,8\times10^{-19}$ ✅ (5) |
| $v$ | m/s | m/s | $3,0\times10^6$ ✅ (2) |
| $R$ | m | m | 🟧 [4] A calcular |

## 5. Tabelas por objeto e região — dados, conversões e incógnitas

### 5.1. Partícula

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Carga | $q$ | ✅ (1) | Já em SI | $+1,85\times10^{-12}\,\mathrm C$ |
| Massa | $m$ | ✅ (5) | Já em SI | $1,8\times10^{-19}\,\mathrm{kg}$ |
| Velocidade inicial | $\vec v_0$ | ✅ (2) | Já em SI | $3,0\times10^6\vec e_y\,\mathrm{m/s}$ |
| Força magnética | $\vec F_m$ | [1] | F1 | A calcular |
| Força elétrica | $\vec F_e$ | [2] | F2 | A calcular |
| Força eletromagnética | $\vec F_{em}$ | [3] | F3 | A calcular |

### 5.2. Região eletromagnética

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Campo magnético | $\vec B$ | ✅ (3) | Já em tesla | $5,5\times10^{-2}\vec e_x\,\mathrm T$ |
| Campo elétrico | $\vec E$ | ✅ (4) | $1\,\mathrm{V/m}=1\,\mathrm{N/C}$ (equivalência SI) | $6,0\times10^3\vec e_z\,\mathrm{N/C}$ |
| Ângulo inicial entre $\vec v_0$ e $\vec B$ | $\theta$ | ✅ (2), (3) | Eixos ortogonais | $90^\circ=\pi/2\,\mathrm{rad}$ |

### 5.3. Trajetória e condições de movimento

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Raio inicial | $R$ | [4] | F5, isolando $R$ | A calcular |
| Velocidade sem desvio | $\vec v_*$ | [5] | F3 com força nula | A calcular |

Não há conversões de prefixos neste exercício: o campo é dado em T, a massa em kg, a carga em C e a velocidade em m/s. A equivalência V/m = N/C resulta de V = J/C e J = N·m. Os valores mantêm-se durante os cálculos; o arredondamento será feito apenas nas respostas.

**Ordem de cálculo:** 🟧 [1] força magnética → [2] força elétrica → [3] força eletromagnética (a) → [4] raio (b) → [5] velocidade (c).

## 6. Resolução passo a passo

### Alínea a) — Força eletromagnética

#### 🟧 [1] Calcular a força magnética

**Objetivo:** obter o vetor força magnética, incluindo o sinal e a direção.

**1. Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

Justificação: ✅ (1)–(3), hipótese (X).

**2. Valores e origem:**

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\vec F_m$ | N | [1] A calcular |
| $q$ | C | $+1,85\times10^{-12}$ ✅ (1) |
| $\vec v$ | m/s | $3,0\times10^6\vec e_y$ ✅ (2) |
| $\vec B$ | T | $5,5\times10^{-2}\vec e_x$ ✅ (3) |

**3. Substituição:**

$$
\vec F_m=(1,85\times10^{-12}\,\mathrm C)\left[(3,0\times10^6\,\mathrm{m/s})\vec e_y\times(5,5\times10^{-2}\,\mathrm T)\vec e_x\right]
$$

**4. Cálculos:**

O produto vetorial é anticomutativo. No referencial destro, $\vec e_x\times\vec e_y=\vec e_z$, pelo que $\vec e_y\times\vec e_x=-\vec e_z$. Também podemos confirmar pelo determinante (sebenta aulas 6 e 7, p. 2, diap. 7):

$$
\vec v\times\vec B=\begin{vmatrix}
\vec e_x&\vec e_y&\vec e_z\\
0&3,0\times10^6&0\\
5,5\times10^{-2}&0&0
\end{vmatrix}
$$

$$
=0\vec e_x-0\vec e_y+\left(0\cdot0-(3,0\times10^6)(5,5\times10^{-2})\right)\vec e_z
$$

$$\vec v\times\vec B=-16,5\times10^4\vec e_z\,\mathrm{N/C}=-1,65\times10^5\vec e_z\,\mathrm{N/C}$$

O sinal é negativo porque a ordem do produto é $\vec v\times\vec B$, e não a ordem inversa. Como $q>0$, a carga não inverte o resultado. Pela regra da mão direita, no desenho a velocidade aponta para a direita e o campo sai da folha: o resultado aponta para baixo ($-z$).

$$
\vec F_m=-(1,85\times10^{-12})(1,65\times10^5)\vec e_z\,\mathrm N
=-3,0525\times10^{-7}\vec e_z\,\mathrm N
$$

**5. Resultado [1]:**

$$\boxed{\vec F_m=-3,0525\times10^{-7}\vec e_z\,\mathrm N}$$

Intensidade $3,0525\times10^{-7}\,\mathrm N$, direção do eixo $z$, sentido negativo. Verificação pelo módulo: $|q|vB\sin90^\circ$ dá o mesmo valor positivo.

**6. Próximo passo:** calcular a contribuição do campo elétrico antes de somar as forças.

#### 🟧 [2] Calcular a força elétrica

**1. Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_e=q\vec E$$

Justificação: ✅ (1), (4).

**2. Valores e origem:**

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\vec F_e$ | N | [2] A calcular |
| $q$ | C | $+1,85\times10^{-12}$ ✅ (1) |
| $\vec E$ | V/m ou N/C | $6,0\times10^3\vec e_z$ ✅ (4) |

**3. Substituição:**

$$\vec F_e=(1,85\times10^{-12}\,\mathrm C)(6,0\times10^3\vec e_z\,\mathrm{N/C})$$

**4. Cálculos:**

$$\vec F_e=+11,1\times10^{-9}\vec e_z\,\mathrm N=+1,11\times10^{-8}\vec e_z\,\mathrm N$$

**5. Resultado [2]:**

$$\boxed{\vec F_e=+1,11\times10^{-8}\vec e_z\,\mathrm N}$$

Direção do eixo $z$, sentido positivo (para cima no esquema). O sentido é o mesmo de $\vec E$, porque a carga é positiva.

**6. Próximo passo:** somar as forças como vetores; têm sentidos opostos.

#### 🟧 [3] Calcular a força eletromagnética

**1. Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

Dedução usando [1] e [2]:

$$\vec F_{em}=\vec F_e+\vec F_m$$

**2. Valores e origem (incluindo os símbolos da fórmula original):**

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\vec F_{em}$ | N | [3] A calcular |
| $q$ | C | $+1,85\times10^{-12}$ ✅ (1), incorporado em [1] e [2] |
| $\vec E$ | N/C | $6,0\times10^3\vec e_z$ ✅ (4), incorporado em [2] |
| $\vec v$ | m/s | $3,0\times10^6\vec e_y$ ✅ (2), incorporado em [1] |
| $\vec B$ | T | $5,5\times10^{-2}\vec e_x$ ✅ (3), incorporado em [1] |
| $\vec F_e$ | N | $+1,11\times10^{-8}\vec e_z$ [2] |
| $\vec F_m$ | N | $-3,0525\times10^{-7}\vec e_z$ [1] |

**3. Substituição:**

$$\vec F_{em}=(+1,11\times10^{-8}\vec e_z\,\mathrm N)+(-3,0525\times10^{-7}\vec e_z\,\mathrm N)$$

**4. Cálculos:**

$$\vec F_{em}=(0,111-3,0525)\times10^{-7}\vec e_z\,\mathrm N$$

$$\vec F_{em}=-2,9415\times10^{-7}\vec e_z\,\mathrm N$$

**5. Resultado [3] — resposta final da alínea a):**

$$\boxed{\vec F_{em}\simeq-2,9\times10^{-7}\vec e_z\,\mathrm N}$$

A intensidade é $2,9\times10^{-7}\,\mathrm N$, a direção é o eixo $z$ e o sentido é negativo. Guardamos o valor intermédio $-2,9415\times10^{-7}\vec e_z$ para b). Não existe solução oficial na imagem fornecida para comparar.

**6. Próximo passo:** a força resultante inicial é perpendicular à velocidade inicial, permitindo calcular a curvatura nesse ponto.

### Alínea b) — Raio da possível trajetória

#### 🟧 [4] Determinar o raio de curvatura inicial

**Objetivo:** obter o raio do círculo que representa a curvatura da trajetória no instante em que a velocidade é a indicada pelo enunciado.

**1. Fórmulas originais — Formulário.pdf, p. 1:**

$$\sum_i\vec F_i=m\vec a$$

$$F_c=m\frac{v^2}{R}$$

Justificação: ✅ (2), (5), [3], hipóteses (Y), (Z), (W). Como $\vec v_0$ está segundo $+y$ e $\vec F_{em}$ segundo $-z$, são perpendiculares. Assim, neste instante, toda a força resultante é normal à trajetória; $F_c=|\vec F_{em}|$. Não se adiciona uma força centrípeta às outras forças: a designação corresponde à componente normal da força resultante.

Isolando $R$:

$$F_cR=mv^2\quad\Longrightarrow\quad R=\frac{mv^2}{F_c}$$

**2. Valores e origem:**

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $R$ | m | [4] A calcular |
| $m$ | kg | $1,8\times10^{-19}$ ✅ (5) |
| $v$ | m/s | $3,0\times10^6$ ✅ (2) |
| $F_c$ | N | $2,9415\times10^{-7}$, módulo de [3] |
| $\sum_i\vec F_i$ | N | $-2,9415\times10^{-7}\vec e_z$ [3], hipótese (Y) |
| $\vec F_i$ | N | [1], [2] |
| $\vec a$ | m/s² | Normal à trajetória neste instante, módulo não pedido |
| $i$ | — | Índice das forças consideradas |

**3. Substituição:**

$$R=\frac{(1,8\times10^{-19}\,\mathrm{kg})(3,0\times10^6\,\mathrm{m/s})^2}{2,9415\times10^{-7}\,\mathrm N}$$

**4. Cálculos:**

$$ (3,0\times10^6)^2=9,0\times10^{12}$$

$$ R=\frac{1,62\times10^{-6}\,\mathrm{kg\,m^2/s^2}}{2,9415\times10^{-7}\,\mathrm N}=5,5073941866\,\mathrm m$$

**5. Resultado [4] — resposta final da alínea b):**

$$\boxed{R_{\text{inicial}}\simeq5,5\,\mathrm m}$$

O centro do círculo de curvatura inicial encontra-se no sentido $-z$ a partir da partícula. Não existe solução oficial fornecida para comparação.

**6. Próximo passo:** procurar uma velocidade para a qual as forças deixem de curvar a trajetória.

#### Por que não podemos afirmar que o raio é constante?

Na sebenta `aula_6_7.pdf`, p. 2, diap. 8, explica-se que a força magnética não altera a intensidade da velocidade. Porém, neste exercício há também uma força elétrica. Inicialmente, ela é perpendicular à velocidade, mas, à medida que a partícula se desvia para $-z$, passa a existir uma componente da velocidade ao longo do eixo $z$. A força elétrica pode então realizar trabalho (expressão $W=\vec F\cdot\vec d$, Formulário.pdf, p. 1, para uma força constante). A velocidade pode mudar de módulo e a força resultante de direção relativamente à velocidade. Logo, não há fundamento para impor um movimento circular uniforme global.

Se o exercício pretendesse o raio do movimento exclusivamente magnético, seria necessário desprezar $\vec E$ como hipótese adicional. Nesse caso F5 daria $R=mv^2/F_m$, usando [1] em vez de [3], isto é, cerca de $5,31\,\mathrm m$. Este valor é apenas uma comparação condicionada, não a resposta principal com os dois campos. A diferença de cerca de 3,6% relativamente ao raio local mostra o efeito de conservar o campo elétrico no cálculo.

### Alínea c) — Velocidade para não sofrer desvio

#### 🟧 [5] Determinar a velocidade de compensação

**Objetivo:** obter uma velocidade de lançamento para a qual a partícula não se desvie, nas condições de campos constantes (U). Adotamos a compensação total, que é suficiente para movimento retilíneo uniforme. A sebenta `aula_6_7.pdf`, p. 3, diap. 12, apresenta este princípio no contexto de um seletor de velocidades.

**1. Fórmulas originais — Formulário.pdf, p. 1:**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

$$\sum_i\vec F_i=m\vec a$$

Pela hipótese (Y), a força total é eletromagnética. Procuramos $\vec a=\vec 0$ e, por Newton, $\vec F_{em}=\vec0$. Então:

$$q\vec E+q\vec v_*\times\vec B=\vec0$$

Como a carga ✅ (1) é diferente de zero, podemos dividir ambos os membros por $q$:

$$\boxed{\vec E+\vec v_*\times\vec B=\vec0}$$

Esta relação foi deduzida da força de Lorentz, não é uma nova fórmula física. Não é necessário conhecer a massa para a compensação.

**2. Valores e origem:**

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\vec v_*$ | m/s | [5] A calcular |
| $v_x,v_y,v_z$ | m/s | Componentes a determinar de [5] |
| $q$ | C | $+1,85\times10^{-12}$ ✅ (1), cancela-se |
| $\vec E$ | N/C | $6,0\times10^3\vec e_z$ ✅ (4) |
| $\vec B$ | T | $5,5\times10^{-2}\vec e_x$ ✅ (3) |
| $\vec F_{em}$ | N | $\vec0$, condição escolhida |
| $\sum_i\vec F_i$ | N | $\vec0$, hipótese (Y) |
| $\vec F_i$ | N | Forças elétrica e magnética em compensação |
| $m$ | kg | $1,8\times10^{-19}$ ✅ (5), sem influência porque $\vec a=0$ |
| $\vec a$ | m/s² | $\vec0$, condição de velocidade constante |
| $i$ | — | Índice das forças |

**3. Substituição geral:**

Escrevemos uma velocidade arbitrária em componentes (decomposição matemática):

$$\vec v_*=v_x\vec e_x+v_y\vec e_y+v_z\vec e_z$$

$$\vec v_*\times\vec B=\begin{vmatrix}
\vec e_x&\vec e_y&\vec e_z\\
v_x&v_y&v_z\\
5,5\times10^{-2}&0&0
\end{vmatrix}\mathrm T$$

$$\vec v_*\times\vec B=(5,5\times10^{-2}\,\mathrm T)(v_z\vec e_y-v_y\vec e_z)$$

A componente $v_x$ desaparece do produto: um vetor paralelo ao campo magnético não contribui para a força magnética.

**4. Cálculos:**

$$\vec E+\vec v_*\times\vec B=(5,5\times10^{-2}\,\mathrm T)v_z\vec e_y+\left(6,0\times10^3\,\mathrm{N/C}-(5,5\times10^{-2}\,\mathrm T)v_y\right)\vec e_z=\vec0$$

Igualamos cada componente a zero:

$$ (5,5\times10^{-2}\,\mathrm T)v_z=0\quad\Longrightarrow\quad v_z=0\,\mathrm{m/s}$$

$$6,0\times10^3\,\mathrm{N/C}-(5,5\times10^{-2}\,\mathrm T)v_y=0$$

$$v_y=\frac{6,0\times10^3\,\mathrm{N/C}}{5,5\times10^{-2}\,\mathrm T}=1,09090909\times10^5\,\mathrm{m/s}$$

Não existe equação que imponha um valor a $v_x$. Se mantivermos a direção inicial, hipótese (V), escolhemos $v_x=0$. Neste caso a velocidade tem a direção $y$ e sentido positivo. A força magnética aponta para $-z$ e compensa a força elétrica, que aponta para $+z$.

**5. Resultado [5] — resposta final da alínea c):**

$$\boxed{\vec v_*\simeq1,1\times10^5\vec e_y\,\mathrm{m/s}\quad\text{(mantendo a direção inicial)}}$$

Sem a condição (V), a solução não é única. A família de velocidades que anula a força de Lorentz é:

$$\boxed{\vec v_*=v_x\vec e_x+(1,09090909\times10^5\,\mathrm{m/s})\vec e_y,\qquad v_x\ \text{livre}}$$

No modelo clássico, escolhem-se valores de $v_x$ compatíveis com esse regime. Em qualquer destas velocidades, se os campos permanecerem constantes e não houver outras forças relevantes, o movimento é retilíneo uniforme. Não existe solução oficial fornecida para comparação.

**6. Próximo passo:** verificar a compensação diretamente na fórmula original.

## 7. Verificação e interpretação física

| Grandeza | Verificação de unidades | Resultado |
|---|---|---|
| Força magnética | $\mathrm C\,(\mathrm{m/s})\,\mathrm T$; $1\,\mathrm T=1\,\mathrm{N\,s/(C\,m)}$ | N |
| Força elétrica | $\mathrm C\,(\mathrm{N/C})$ | N |
| Raio | $\mathrm{kg\,m^2/s^2}/\mathrm N$ | m |
| Velocidade de compensação | $(\mathrm{N/C})/\mathrm T$ | m/s |

### Verificação dos sinais e das intensidades

- Inicialmente, $\vec v_0$ aponta para $+y$, $\vec B$ para $+x$, pelo que $\vec F_m$ aponta para $-z$ (carga positiva).
- $\vec E$ e $\vec F_e$ apontam para $+z$.
- A força magnética inicial é 27,5 vezes mais intensa que a elétrica: a força resultante é negativa no eixo $z$.
- A alínea b) utiliza o módulo positivo da força resultante, não a sua componente com sinal. Assim o raio é positivo.

### Verificação direta da alínea c)

Com a velocidade de compensação não arredondada e a fórmula F3, temos:

$$q\vec v_*\times\vec B=-q(6,0\times10^3\vec e_z\,\mathrm{N/C})=-1,11\times10^{-8}\vec e_z\,\mathrm N$$

A força elétrica [2] é $+1,11\times10^{-8}\vec e_z\,\mathrm N$. A soma é zero. A força magnética e a força elétrica não desaparecem individualmente, apenas se anulam vetorialmente. Usar o valor arredondado da velocidade pode produzir um pequeno resíduo; por isso foi conservada a expressão exata $E/B$ nesta confirmação.

### Adequação do modelo

A velocidade inicial é $3,0\times10^6\,\mathrm{m/s}$, cerca de 1% da velocidade da luz ($c=3,0\times10^8\,\mathrm{m/s}$, Formulário.pdf, p. 2). O modelo clássico é adequado para os valores indicados. A fronteira da região e a duração do movimento não são fornecidas. O exercício permite determinar forças, curvatura inicial e velocidades de compensação; não determina a trajetória completa para uma região de extensão desconhecida.

## 8. Resumo para o exame

### Matéria? Como reconhecer pelos excertos?

| Excerto | Matéria |
|---|---|
| «partícula com carga» e «desloca-se com velocidade» | Força sobre carga em movimento |
| «campo magnético» e «campo elétrico» | Força de Lorentz |
| «massa» e «raio da sua possível trajetória» | Segunda lei de Newton e componente centrípeta |
| «não sofrer desvio» | Compensação de forças (seletor de velocidades) |

### Fórmulas? Onde estão e porquê?

| Fórmula do formulário (p. 1) | Aplicação |
|---|---|
| $\vec F_m=q\vec v\times\vec B$ | Carga em movimento em campo magnético |
| $\vec F_e=q\vec E$ | Carga sujeita a campo elétrico |
| $\vec F_{em}=q\vec E+q\vec v\times\vec B$ | Soma vetorial das duas forças e condição de compensação |
| $\sum_i\vec F_i=m\vec a$ | Relacionar forças e aceleração |
| $F_c=mv^2/R$ | Raio, usando a componente normal da força resultante |

### Hipóteses?

Referencial destro; outras forças desprezadas; modelo clássico; raio local na alínea b); campos constantes e conservação da direção inicial para a solução particular de c). Estas condições não são equivalentes a afirmar que a trajetória inteira em b) é uma circunferência.

### Respostas por alínea

| Alínea | Resposta | Interpretação |
|---|---|---|
| a) [3] | $\vec F_{em}\simeq-2,9\times10^{-7}\vec e_z\,\mathrm N$ | Força segundo $-z$ |
| b) [4] | $R\simeq5,5\,\mathrm m$ | Raio de curvatura inicial, com os dois campos |
| c) [5] | $\vec v_*\simeq1,1\times10^5\vec e_y\,\mathrm{m/s}$ | Mantendo a direção inicial; componente em $x$ livre no caso geral |

### O que memorizar?

1. O produto vetorial não é comutativo: $\vec e_y\times\vec e_x=-\vec e_z$.
2. Carga positiva conserva o sentido do produto vetorial; carga negativa inverte-o.
3. Nunca somar apenas os módulos de forças sem verificar os sentidos.
4. Não confundir força centrípeta com uma força adicional; é a componente normal da força resultante.
5. Na presença de campo elétrico, não pressupor velocidade de módulo constante ou raio constante sem justificação.
6. Para não haver desvio, a compensação total é uma solução segura: deduzir $\vec E+\vec v\times\vec B=\vec0$ da força de Lorentz. Se a velocidade puder ter uma componente paralela a $\vec B$, essa componente não altera a força magnética.

## 9. Referências e visualização no VS Code

- `Formulário.pdf`, p. 1: forças elétrica, magnética e eletromagnética; segunda lei de Newton; força centrípeta; trabalho. P. 2: constante $c$.
- `aula_6_7.pdf`, p. 2, diap. 6–8: produto vetorial, sentido da força e efeito magnético na trajetória. P. 3, diap. 11–12: força de Lorentz e compensação em campos cruzados.
- `2_3_aulas_cargas_campos_potencial.pdf`, p. 9, diap. 17: força elétrica sobre uma carga e aceleração.

Extrair o ZIP mantendo o Markdown e o PNG na mesma pasta. Abrir o Markdown no VS Code e usar `Ctrl + Shift + V`. O JPEG incluído no ZIP é uma alternativa de visualização. A imagem é referenciada por caminho relativo. Não foram fornecidas soluções oficiais; os resultados foram verificados através das expressões do formulário e da coerência dimensional e vetorial.
