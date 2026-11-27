![alt text](image-12.png)
![alt text](image-13.png)

**Leitura do esquema:** o plano da folha representa $xy$; $+x$ aponta para a direita, $+y$ para cima e $+z$ para fora da folha (símbolo ⊙). O campo elétrico e o magnético são grandezas diferentes, pelo que os comprimentos das setas não são comparáveis. As incógnitas a laranja ainda não têm sentidos atribuídos.

- **a)** determinar as forças elétrica [1], magnética [2] e eletromagnética resultante [3].
- **b)** determinar a velocidade de lançamento sem desvio [4].
- **c)** determinar a aceleração [5] e caracterizar o movimento [6].

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma partícula com carga (+) 3,0×10⁻¹¹ C» | ✅ (1) $q=+3,0\times10^{-11}\,\mathrm C$ | A força elétrica depende da carga; na força magnética o sinal positivo conserva o sentido do produto vetorial. |
| «desloca-se com velocidade» $\vec v=2,0\times10^6\vec e_y$ «m/s» | ✅ (2) $\vec v_0=2,0\times10^6\vec e_y\,\mathrm{m/s}$ | A partícula carregada está em movimento; a velocidade entra no produto vetorial da força magnética. |
| «existe um campo magnético» $\vec B=2,0\times10^{-2}\vec e_x$ «T» | ✅ (3) $\vec B=2,0\times10^{-2}\vec e_x\,\mathrm T$ | O campo magnético atua sobre a carga em movimento; a velocidade inicial é perpendicular ao campo. |
| «e um campo elétrico» $\vec E=4,0\times10^3\vec e_z$ «V/m» | ✅ (4) $\vec E=4,0\times10^3\vec e_z\,\mathrm{V/m}$ | A força elétrica existe mesmo que a carga esteja em repouso; para carga positiva tem o sentido do campo. |
| «A força eletromagnética que atua sobre a partícula.» | 🟧 [3] $\vec F_{em}=?$; parcelas [1] e [2] a calcular | A força de Lorentz reúne a contribuição elétrica e a magnética. |
| «A velocidade com que deveria ser lançada a partícula para não sofrer desvio na sua trajetória.» | 🟧 [4] $\vec v_b=?$ | Procurar uma velocidade que compense as duas forças; não se deve reutilizar automaticamente o módulo da velocidade inicial. |
| «Caracterize o movimento da partícula para o caso da alínea anterior.» | 🟧 [5] $\vec a=?$; 🟧 [6] tipo de movimento = ? | Relacionar a força resultante com a aceleração pela segunda lei de Newton. |

### 2.1. Conceitos fundamentais confirmados nas sebentas

| Conceito | Referência exata | Aplicação |
|---|---|---|
| Força elétrica sobre uma carga | `2_3_aulas_cargas_campos_potencial.pdf`, p. 7, diapositivo 14, e p. 9, diapositivo 17 | O campo elétrico relaciona-se com a força por unidade de carga. A força sobre uma carga positiva acompanha o campo. |
| Força magnética e produto vetorial | `aula_6_7.pdf`, p. 2, diapositivos 6–7 | A força magnética é perpendicular à velocidade e ao campo. O diapositivo 7 permite usar o determinante ou a mão direita. |
| Efeito da força magnética | `aula_6_7.pdf`, p. 2, diapositivo 8 | A força magnética, isoladamente, altera a direção da velocidade, mas não o seu módulo. |
| Força de Lorentz | `aula_6_7.pdf`, p. 3, diapositivo 11 | Soma vetorial das forças elétrica e magnética. |
| Seletor de velocidades | `aula_6_7.pdf`, p. 3, diapositivo 12 | O desenho mostra forças opostas; a compensação dá $\vec F_m=-\vec F_e$. Neste caso é possível atravessar a região sem desvio. |

As páginas indicadas são as páginas do PDF, contadas desde a primeira; o número do diapositivo está impresso na sebenta. Todas as leis físicas usadas nos cálculos estão no **Formulário.pdf, p. 1**. As regras do determinante e as conversões de unidades são relações matemáticas, não novas leis físicas.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Referencial cartesiano ortonormado destro: $\vec e_x,\vec e_y,\vec e_z$ | Convenção usual do produto vetorial; o enunciado usa versores cartesianos | Determinar corretamente os sinais das componentes. |
| (Y) | Os campos indicados são uniformes e constantes na região percorrida | São apresentados como vetores fixos, sem dependência de posição ou tempo | Garantir a compensação durante todo o percurso e não apenas num instante. |
| (Z) | Não existem outras forças relevantes para b) e c) | O enunciado descreve exclusivamente os campos elétrico e magnético | Identificar a força total com a força de Lorentz. A gravidade não foi expressamente excluída; é desprezada neste modelo. |
| (W) | Na alínea b), procura-se inicialmente uma velocidade com força resultante nula, como no seletor de velocidades da sebenta | A expressão «não sofrer desvio na sua trajetória» sugere atravessar a região sem deflexão | Construir a solução de compensação total. |
| (V) | Se se pretender uma única velocidade, mantém-se a direção inicial $+y$ (equivalentemente, escolhe-se a solução perpendicular a $\vec B$, de módulo mínimo) | A velocidade inicial é segundo $+y$, mas o enunciado não exige expressamente manter essa direção | Selecionar um vetor único entre as velocidades que anulam a força. |

A alínea a) não exige as hipóteses (Y), (Z), (W) ou (V) para calcular a força **eletromagnética no estado indicado**. A massa da partícula não é fornecida; na alínea c) bastará admitir massa positiva e finita. Se outras forças atuarem, a caracterização do movimento terá de ser revista.

## 4. Fórmulas do formulário, símbolos, unidades SI e valores

### 4.1. Força elétrica — fórmula F1

**Original — Formulário.pdf, p. 1:**

$$\vec F=q\vec E$$

Neste exercício escrevemos $\vec F_e$ em vez de $\vec F$ para distinguir a parcela elétrica da magnética. Escolha justificada por ✅ (1) e ✅ (4); convenção (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec E$ | Campo elétrico | N/C ou V/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_e$ | N | N | 🟧 [1] A calcular |
| $q$ | C | C | $+3,0\times10^{-11}$, ✅ (1) |
| $\vec E$ | N/C | V/m | $4,0\times10^3\vec e_z$, ✅ (4) |

A unidade V/m já pertence ao SI. É equivalente a N/C; a identidade decorre de V = J/C e J = N·m. Não é preciso alterar o valor numérico.

### 4.2. Força magnética — fórmula F2

**Original — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

Escolha: ✅ (1), ✅ (2), ✅ (3), porque uma carga em movimento se encontra num campo magnético. Convenção (X). Ver diapositivos 6–7 da sebenta `aula_6_7.pdf`, p. 2.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$ | Força magnética | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec v$ | Velocidade da partícula | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_m$ | N | N | 🟧 [2] A calcular |
| $q$ | C | C | $+3,0\times10^{-11}$, ✅ (1) |
| $\vec v$ | m/s | m/s | $2,0\times10^6\vec e_y$, ✅ (2), na alínea a) |
| $\vec B$ | T | T | $2,0\times10^{-2}\vec e_x$, ✅ (3) |

### 4.3. Força eletromagnética (Lorentz) — fórmula F3

**Original — Formulário.pdf, p. 1:**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

Escolha: ✅ (1)–(4) e o pedido da alínea a) de força eletromagnética. Na alínea b) aplica-se a condição (W); para a compensação persistir, (Y) e (Z). Referência: `aula_6_7.pdf`, p. 3, diapositivos 11–12.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{em}$ | Força eletromagnética resultante | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_{em}$ | N | N | a) 🟧 [3] A calcular; b) zero, condição (W) |
| $q$ | C | C | $+3,0\times10^{-11}$, ✅ (1) |
| $\vec E$ | N/C | V/m | $4,0\times10^3\vec e_z$, ✅ (4) |
| $\vec v$ | m/s | m/s | a) ✅ (2); b) 🟧 [4] A calcular |
| $\vec B$ | T | T | $2,0\times10^{-2}\vec e_x$, ✅ (3) |

Reconhecendo as parcelas das fórmulas F1 e F2, deduz-se $\vec F_{em}=\vec F_e+\vec F_m$.

### 4.4. Segunda lei de Newton — fórmula F4

**Original — Formulário.pdf, p. 1:**

$$\sum_i\vec F_i=m\vec a$$

Justificação: a alínea c) pede a caracterização do movimento correspondente à velocidade [4]; ✅ (1), (3) e (4) permitem determinar as forças pela F3. Hipóteses (Y), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força que atua na partícula | N |
| $\sum_i\vec F_i$ | Soma vetorial de todas as forças | N |
| $i$ | Índice das forças | Adimensional |
| $m$ | Massa da partícula | kg |
| $\vec a$ | Aceleração | m/s² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_i$ | N | N | Forças elétrica e magnética em b), a compensar |
| $\sum_i\vec F_i$ | N | N | Zero se a condição (W) for satisfeita, hipótese (Z) |
| $i$ | — | — | Índice de cada força |
| $m$ | kg | kg | Desconhecida; positiva e finita |
| $\vec a$ | m/s² | m/s² | 🟧 [5] A calcular |

## 5. Tabelas por objeto e região

### 5.1. Partícula

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Carga | $q$ | ✅ (1) | Já em SI | $+3,0\times10^{-11}\,\mathrm C$ |
| Velocidade inicial | $\vec v_0$ | ✅ (2) | Já em SI | $2,0\times10^6\vec e_y\,\mathrm{m/s}$ |
| Massa | $m$ | Não indicada | Nenhuma | Desconhecida |
| Força elétrica | $\vec F_e$ | 🟧 [1] | F1 | A calcular |
| Força magnética inicial | $\vec F_m$ | 🟧 [2] | F2 | A calcular |
| Força eletromagnética inicial | $\vec F_{em}$ | 🟧 [3] | F3 | A calcular |
| Velocidade sem desvio | $\vec v_b$ | 🟧 [4] | F3 com compensação | A calcular |
| Aceleração em b) | $\vec a$ | 🟧 [5] | F4 | A calcular |
| Tipo de movimento em b) | — | 🟧 [6] | Interpretar [4] e [5] | A caracterizar |

### 5.2. Região dos campos

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campo magnético | $\vec B$ | ✅ (3) | Já em SI | $2,0\times10^{-2}\vec e_x\,\mathrm T$ |
| Campo elétrico | $\vec E$ | ✅ (4) | V/m = N/C, mesmo valor | $4,0\times10^3\vec e_z\,\mathrm{N/C}$ |
| Orientação dos campos | — | ✅ (3) e (4) | Leitura dos versores | Perpendiculares entre si |

Não são necessárias conversões numéricas. A massa e a extensão espacial da região não são fornecidas; não as inventamos.

## 6. Resolução — fórmula → valores → substituição → cálculos → resultado

# Alínea a) Força eletromagnética sobre a partícula

### 🟧 [1] Calcular a força elétrica

**Objetivo:** calcular a primeira parcela da força de Lorentz.

**Fórmula original (F1), Formulário.pdf, p. 1:**

$$\vec F_e=q\vec E$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_e$ | A calcular | N | 🟧 [1] |
| $q$ | $+3,0\times10^{-11}$ | C | ✅ (1) |
| $\vec E$ | $4,0\times10^3\vec e_z$ | N/C | ✅ (4) |

**Substituição:**

$$\vec F_e=(+3,0\times10^{-11}\,\mathrm C)(4,0\times10^3\vec e_z\,\mathrm{N/C})$$

**Cálculos:**

$$\vec F_e=(3,0\times4,0)\times10^{-11+3}\vec e_z\,\mathrm N$$

$$\vec F_e=12,0\times10^{-8}\vec e_z\,\mathrm N$$

**Resultado [1]:**

$$\boxed{\vec F_e=+1,2\times10^{-7}\vec e_z\,\mathrm N}$$

A força elétrica aponta para $+z$ (fora da folha), porque a carga é positiva. Próximo passo: calcular a força magnética, cujo sentido não é necessariamente o do campo magnético.

### 🟧 [2] Calcular a força magnética

**Objetivo:** determinar a segunda parcela da força de Lorentz.

**Fórmula original (F2), Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_m$ | A calcular | N | 🟧 [2] |
| $q$ | $+3,0\times10^{-11}$ | C | ✅ (1) |
| $\vec v$ | $2,0\times10^6\vec e_y$ | m/s | ✅ (2) |
| $\vec B$ | $2,0\times10^{-2}\vec e_x$ | T | ✅ (3) |

**Substituição:**

$$\vec F_m=(+3,0\times10^{-11}\,\mathrm C)(2,0\times10^6\vec e_y\,\mathrm{m/s})\times(2,0\times10^{-2}\vec e_x\,\mathrm T)$$

**Cálculos — primeiro o produto vetorial (X):**

Um produto vetorial de dois versores perpendiculares dá um versor perpendicular a ambos, com sentido definido pela ordem dos fatores. A regra apresentada na sebenta `aula_6_7.pdf`, p. 2, diapositivo 7, permite usar um determinante.

$$\vec e_x\times\vec e_y=\vec e_z$$

Trocando a ordem dos fatores, o resultado troca de sinal:

$$\vec e_y\times\vec e_x=-\vec e_z$$

Para confirmar diretamente com os componentes numéricos (unidades de $\vec v\times\vec B$: N/C):

$$\begin{aligned}
\vec v\times\vec B
&=\begin{vmatrix}
\vec e_x&\vec e_y&\vec e_z\\
0&2,0\times10^6&0\\
2,0\times10^{-2}&0&0
\end{vmatrix}\\
&=\vec e_x[(2,0\times10^6)0-0\cdot0]\\
&\quad-\vec e_y[0\cdot0-0(2,0\times10^{-2})]\\
&\quad+\vec e_z[0\cdot0-(2,0\times10^6)(2,0\times10^{-2})]\\
&=-4,0\times10^4\vec e_z\,\mathrm{N/C}.
\end{aligned}$$

Multiplicamos pela carga:

$$\vec F_m=(+3,0\times10^{-11})(-4,0\times10^4)\vec e_z\,\mathrm N$$

$$\vec F_m=-12,0\times10^{-7}\vec e_z\,\mathrm N$$

**Resultado [2]:**

$$\boxed{\vec F_m=-1,2\times10^{-6}\vec e_z\,\mathrm N}$$

O módulo é positivo ($1,2\times10^{-6}$ N); o sinal negativo pertence à componente $z$ e indica que a força entra na folha (⊗). A força magnética é dez vezes mais intensa que a elétrica. Próximo passo: somar as forças, conservando os sinais.

### 🟧 [3] Calcular a força eletromagnética resultante

**Objetivo:** responder à alínea a).

**Fórmula original (F3), Formulário.pdf, p. 1:**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

Das fórmulas F1 e F2 resulta:

$$\vec F_{em}=\vec F_e+\vec F_m$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_{em}$ | A calcular | N | 🟧 [3] |
| $q$ | $+3,0\times10^{-11}$ | C | ✅ (1), já incluído nas parcelas |
| $\vec E$ | $4,0\times10^3\vec e_z$ | N/C | ✅ (4), já incluído em [1] |
| $\vec v$ | $2,0\times10^6\vec e_y$ | m/s | ✅ (2), já incluído em [2] |
| $\vec B$ | $2,0\times10^{-2}\vec e_x$ | T | ✅ (3), já incluído em [2] |
| $\vec F_e$ | $+1,2\times10^{-7}\vec e_z$ | N | 🟧 [1] |
| $\vec F_m$ | $-1,2\times10^{-6}\vec e_z$ | N | 🟧 [2] |

**Substituição:**

$$\vec F_{em}=(+1,2\times10^{-7}\vec e_z-1,2\times10^{-6}\vec e_z)\,\mathrm N$$

**Cálculos:** colocamos as parcelas na mesma potência de dez:

$$\vec F_{em}=(+0,12-1,2)\times10^{-6}\vec e_z\,\mathrm N$$

$$\vec F_{em}=-1,08\times10^{-6}\vec e_z\,\mathrm N$$

**Resposta final da alínea a) — [3]:**

$$\boxed{\vec F_{em}\simeq-1,1\times10^{-6}\vec e_z\,\mathrm N}$$

- Intensidade: $1,1\times10^{-6}\,\mathrm N$ (dois algarismos significativos).
- Direção: eixo $zz$.
- Sentido: negativo, para dentro da folha.
- **Professor:** coincide após arredondamento.

A força inicial não se anula; em b) vamos procurar outra velocidade que permita compensar a força elétrica.

---

# Alínea b) Velocidade de lançamento sem desvio

### 🟧 [4] Determinar a velocidade de compensação

**Objetivo:** descobrir a velocidade que anula a força eletromagnética. O diapositivo 12 da sebenta `aula_6_7.pdf`, p. 3, ilustra precisamente a compensação das forças elétrica e magnética num seletor de velocidades.

**Fórmula original (F3), Formulário.pdf, p. 1:**

$$\vec F_{em}=q\vec E+q\vec v_b\times\vec B$$

Pela condição (W), impomos $\vec F_{em}=\vec 0$. Assim, usando a expressão original e fatorizando $q$:

$$q(\vec E+\vec v_b\times\vec B)=\vec 0$$

Como a carga ✅ (1) é diferente de zero, podemos dividir por ela:

$$\boxed{\vec v_b\times\vec B=-\vec E}$$

Esta igualdade é **deduzida do formulário**, não é uma nova fórmula independente.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_{em}$ | $\vec 0$ | N | Condição de compensação (W) |
| $q$ | $+3,0\times10^{-11}$ | C | ✅ (1); cancela-se |
| $\vec E$ | $4,0\times10^3\vec e_z$ | N/C | ✅ (4) |
| $\vec B$ | $2,0\times10^{-2}\vec e_x$ | T | ✅ (3) |
| $\vec v_b$ | A calcular | m/s | 🟧 [4] |
| $v_x,v_y,v_z$ | A determinar | m/s | Componentes de [4] |

**Substituição:** não assumimos de início que a velocidade procurada aponta para $+x$ ou $+y$. Escrevemos a sua decomposição em componentes (relação matemática):

$$\vec v_b=v_x\vec e_x+v_y\vec e_y+v_z\vec e_z$$

$$\left(v_x\vec e_x+v_y\vec e_y+v_z\vec e_z\right)\times(2,0\times10^{-2}\vec e_x\,\mathrm T)=-4,0\times10^3\vec e_z\,\mathrm{N/C}$$

**Cálculos — desenvolvimento do determinante:**

$$\begin{aligned}
\vec v_b\times\vec B
&=\begin{vmatrix}
\vec e_x&\vec e_y&\vec e_z\\
v_x&v_y&v_z\\
B_x&0&0
\end{vmatrix}\\
&=\vec e_x(v_y\cdot0-v_z\cdot0)\\
&\quad-\vec e_y(v_x\cdot0-v_zB_x)\\
&\quad+\vec e_z(v_x\cdot0-v_yB_x)\\
&=B_xv_z\vec e_y-B_xv_y\vec e_z.
\end{aligned}$$

Igualamos as componentes ao vetor $-\vec E$:

| Componente | Equação | Consequência |
|---|---|---|
| $x$ | $0=0$ | $v_x$ não é determinado pela compensação |
| $y$ | $B_xv_z=0$ | Como $B_x\ne0$, $v_z=0\,\mathrm{m/s}$ |
| $z$ | $-B_xv_y=-E_z$ | Isolar $v_y=E_z/B_x$ |

**Substituição para $v_y$ (da igualdade vetorial acima):**

$$v_y=\frac{4,0\times10^3\,\mathrm{N/C}}{2,0\times10^{-2}\,\mathrm T}$$

$$v_y=\frac{4,0}{2,0}\times10^{3-(-2)}\,\mathrm{m/s}$$

$$v_y=+2,0\times10^5\,\mathrm{m/s}$$

**Resultado geral [4], sob (W):**

$$\boxed{\vec v_b=v_x\vec e_x+2,0\times10^5\vec e_y\,\mathrm{m/s}}$$

Aqui $v_x$ é uma componente arbitrária, expressa em m/s, dentro do regime clássico do exercício. O campo magnético está orientado segundo $+x$, portanto uma componente de velocidade paralela ao campo não produz força magnética adicional ($\vec e_x\times\vec e_x=\vec 0$).

Se mantivermos a direção inicial, segundo $+y$ — hipótese (V) — então $v_x=0$. Esta escolha também produz a menor intensidade possível para uma velocidade que anule a força, pois qualquer componente adicional em $x$ aumentaria o módulo.

**Resposta final da alínea b) — [4], mantendo a direção inicial:**

$$\boxed{\vec v_b=+2,0\times10^5\vec e_y\,\mathrm{m/s}}$$

Direção $yy$, sentido positivo. A velocidade passa a ter um décimo do módulo inicial. Na ausência da hipótese (V), a família de soluções indicada acima é a resposta geral de compensação.

### Comparação e verificação da resposta do professor

A solução impressa indica $\vec v=2,0\times10^5\vec e_x\,\mathrm{m/s}$. O coeficiente numérico coincide com o nosso $v_y$, mas o versor não.

Testemos a resposta impressa pela **fórmula original F3 (p. 1)**, com os dados ✅ (1), (3), (4) e a velocidade impressa:

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_{em}$ | A verificar | N | Teste da resposta impressa |
| $q$ | $+3,0\times10^{-11}$ | C | ✅ (1) |
| $\vec E$ | $4,0\times10^3\vec e_z$ | N/C | ✅ (4) |
| $\vec v$ | $2,0\times10^5\vec e_x$ | m/s | Resposta impressa da alínea b) |
| $\vec B$ | $2,0\times10^{-2}\vec e_x$ | T | ✅ (3) |

$$\begin{aligned}
\vec F_{em}&=q\vec E+q\vec v\times\vec B\\
&=(3,0\times10^{-11})(4,0\times10^3)\vec e_z\,\mathrm N\\
&\quad+(3,0\times10^{-11})(2,0\times10^5)(2,0\times10^{-2})(\vec e_x\times\vec e_x)\,\mathrm N\\
&=1,2\times10^{-7}\vec e_z\,\mathrm N+\vec 0\\
&=1,2\times10^{-7}\vec e_z\,\mathrm N\ne\vec 0.
\end{aligned}$$

A força é perpendicular à velocidade impressa ($+x$); logo, essa velocidade provoca desvio e não resolve a alínea. **Há uma provável gralha no versor da resposta do professor: deveria ser $\vec e_y$ se se conservar a direção inicial.** Não alteramos o enunciado nem forçamos a coincidência.

**Nota de rigor:** «sem desvio» por si só exige ausência de aceleração transversal, não necessariamente aceleração total nula. Neste problema, a solução habitual de compensação da sebenta é suficiente. Se interpretarmos a condição como trajetória retilínea durante um intervalo em campos constantes, ela também é necessária: numa trajetória retilínea a velocidade tem uma direção fixa. A força magnética é transversal e proporcional ao módulo (com sinal) da velocidade nessa direção; a parcela transversal elétrica é fixa. Se a direção não for paralela a $\vec B$, a compensação transversal fixa o módulo da velocidade, tornando a aceleração nula. Se for paralela a $\vec B$, a força magnética é nula e o campo elétrico, perpendicular a $\vec B$, desvia a partícula. Assim, no modelo (Y) e (Z), a família [4] é a solução persistente; exigir ausência de desvio apenas no instante de lançamento seria uma condição mais fraca.

Próximo passo: determinar o movimento para a velocidade que efetivamente satisfaz a compensação.

---

# Alínea c) Caracterizar o movimento para a velocidade da alínea b)

### 🟧 [5] Determinar a aceleração

**Objetivo:** saber se a velocidade muda no tempo, utilizando a solução correta de b).

**Fórmulas originais (F3 e F4), Formulário.pdf, p. 1:**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

$$\sum_i\vec F_i=m\vec a$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_{em}$ | A confirmar | N | F3 com [4] |
| $q$ | $+3,0\times10^{-11}$ | C | ✅ (1) |
| $\vec E$ | $4,0\times10^3\vec e_z$ | N/C | ✅ (4) |
| $\vec v$ | $2,0\times10^5\vec e_y$ | m/s | 🟧 [4], hipótese (V) |
| $\vec B$ | $2,0\times10^{-2}\vec e_x$ | T | ✅ (3) |
| $\vec F_i$ | Forças elétrica e magnética | N | F1 e F2, hipótese (Z) |
| $\sum_i\vec F_i$ | A confirmar | N | F3, hipótese (Z) |
| $i$ | Índice das forças | — | F4 |
| $m$ | Desconhecida, positiva | kg | Não indicada |
| $\vec a$ | A calcular | m/s² | 🟧 [5] |

**Substituição e verificação da compensação:**

$$\begin{aligned}
\vec F_{em}&=(3,0\times10^{-11}\,\mathrm C)\big[4,0\times10^3\vec e_z\,\mathrm{N/C}\\
&\quad+(2,0\times10^5\vec e_y\,\mathrm{m/s})\times(2,0\times10^{-2}\vec e_x\,\mathrm T)\big]\\
&=(3,0\times10^{-11})(4,0\times10^3-4,0\times10^3)\vec e_z\,\mathrm N\\
&=\vec 0\,\mathrm N.
\end{aligned}$$

A força elétrica é $+1,2\times10^{-7}\vec e_z$ N e a força magnética para a **nova** velocidade é $-1,2\times10^{-7}\vec e_z$ N. São opostas e têm o mesmo módulo. Não devemos usar a força magnética inicial [2] nesta alínea, porque a velocidade mudou.

**Aplicação de Newton (F4):**

$$\sum_i\vec F_i=\vec 0=m\vec a$$

$$\vec a=\frac{\vec 0\,\mathrm N}{m}$$

**Resultado [5]:**

$$\boxed{\vec a=\vec 0\,\mathrm{m/s^2}}$$

Embora não conheçamos a massa, a conclusão é possível porque $m>0$. A mesma verificação vale para qualquer velocidade da família [4].

### 🟧 [6] Caracterizar o movimento

**Objetivo:** interpretar a aceleração nula e a velocidade de lançamento.

**Fórmula original (F4), Formulário.pdf, p. 1:**

$$\sum_i\vec F_i=m\vec a$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_i$ | Duas forças iguais e opostas | N | Verificação de [5] |
| $\sum_i\vec F_i$ | $\vec 0$ | N | 🟧 [5], (Z) |
| $i$ | Índice das forças | — | F4 |
| $m$ | Desconhecida, positiva | kg | Enunciado não fornece |
| $\vec a$ | $\vec 0$ | m/s² | 🟧 [5] |
| $\vec v_b$ | $2,0\times10^5\vec e_y$ | m/s | 🟧 [4], (V) |

**Interpretação de [5]:** a aceleração mede a alteração da velocidade. Com aceleração nula, a velocidade mantém o seu módulo, a direção e o sentido. Consequentemente a trajetória é uma reta e a rapidez permanece constante.

**Resposta final da alínea c) — [6]:**

> **Movimento retilíneo uniforme (MRU)**, com velocidade constante $\vec v_b=2,0\times10^5\vec e_y\,\mathrm{m/s}$ na solução de direção inicial, e aceleração nula. Se for escolhida outra velocidade da família [4], o movimento continua a ser retilíneo uniforme na direção desse vetor.

A resposta impressa do professor não apresenta uma solução explícita para c), pelo que não há resultado impresso a comparar. Esta conclusão decorre de Newton e da compensação de Lorentz. Os campos continuam a existir e as forças individuais não são nulas; anula-se a sua soma.

## 7. Verificação e interpretação física

### 7.1. Unidades e coerência

| Grandeza | Verificação dimensional | Resultado |
|---|---|---|
| Força elétrica | C × N/C | N |
| Força magnética | C × (m/s) × T, com T = N/(A·m) e A = C/s | N |
| Velocidade compensadora | (N/C)/T | m/s |
| Aceleração | N/kg | m/s² |

### 7.2. Verificação geométrica independente

Pela regra da mão direita do produto vetorial (diapositivo 7 das aulas 6–7), o indicador representa a velocidade $+y$, o médio o campo magnético $+x$ e o polegar indica o produto $-z$. Como $q>0$, a força magnética conserva esse sentido. A força elétrica aponta para $+z$, portanto é possível cancelar as duas forças. A velocidade correta não pode ser exclusivamente paralela ao campo magnético, caso em que a força magnética seria zero.

| Vetor | Alínea a) | Alíneas b) e c), escolha (V) |
|---|---|---|
| $\vec v$ | $+y$, módulo $2,0\times10^6$ m/s | $+y$, módulo $2,0\times10^5$ m/s |
| $\vec B$ | $+x$ | $+x$ |
| $\vec E$ | $+z$ (⊙) | $+z$ (⊙) |
| $\vec F_e$ | $+z$ | $+z$ |
| $\vec F_m$ | $-z$ (⊗) | $-z$ (⊗) |
| $\vec F_{em}$ | $-z$, não nula | Nula |

### 7.3. Limitações

Os resultados de b) e c) pressupõem campos constantes durante o percurso e ausência de outras forças relevantes. A massa e eventuais forças adicionais não estão indicadas. A solução de b) não é única se for permitida uma componente de velocidade paralela ao campo magnético. A solução de módulo mínimo e a que conserva a direção inicial são a mesma neste exercício. Não se conhece o tempo nem a distância percorrida; não é necessário calculá-los.

## 8. Resumo para o exame

| Pergunta | O que identificar |
|---|---|
| Matéria? | Temática 3 — força magnética, força de Lorentz e seletor de velocidades; expressões «campo magnético», «campo elétrico» e «não sofrer desvio». |
| Fórmulas? | $\vec F_e=q\vec E$; $\vec F_m=q\vec v\times\vec B$; $\vec F_{em}=q\vec E+q\vec v\times\vec B$; $\sum_i\vec F_i=m\vec a$. Todas na p. 1 do formulário. |
| Hipóteses? | (X) referencial destro; (Y) campos constantes; (Z) outras forças desprezadas; (W) compensação; (V) direção inicial para resposta única. |
| O que memorizar? | O produto vetorial troca de sinal quando se inverte a ordem; vetores paralelos têm produto vetorial nulo; a força elétrica segue o campo para carga positiva; ausência de força total implica aceleração nula. |

| Alínea | Resposta | Comparação com o professor |
|---|---|---|
| a) [3] | $\vec F_{em}\simeq-1,1\times10^{-6}\vec e_z\,\mathrm N$ | Coincide após arredondamento. |
| b) [4] | $\vec v_b=2,0\times10^5\vec e_y\,\mathrm{m/s}$, na direção inicial; em geral admite componente $v_x$ | O número coincide, mas o versor $\vec e_x$ impresso está incorreto para compensação. |
| c) [6] | MRU, $\vec a=\vec 0\,\mathrm{m/s^2}$ | Sem resposta impressa. |

**Regra de exame:** nunca escolher o sentido da velocidade apenas porque o resultado escalar $E/B$ coincide com o do professor. Primeiro provar a direção usando o produto vetorial; depois verificar a força resultante por substituição na expressão de Lorentz.

## 9. Entrega e visualização no VS Code

O ZIP reúne este ficheiro e `Esquema_Exercicio.png` na mesma pasta. Depois de extrair, abrir o Markdown e usar `Ctrl + Shift + V`. As expressões matemáticas utilizam `$...$` e `$$...$$`. Foi verificado o caminho relativo, a integridade do PNG e do ZIP; a pré-visualização na instalação local do VS Code não foi executada.
