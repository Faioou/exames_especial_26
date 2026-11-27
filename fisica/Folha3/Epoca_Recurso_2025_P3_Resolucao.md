![alt text](image-47.png)
![alt text](image-46.png)

O desenho representa o corpo carregado positivamente, a sua velocidade inicial e os campos conhecidos. O campo magnético possui duas componentes: uma no plano $xy$, segundo $-y$, e outra perpendicular à folha, segundo $+z$. O símbolo $\odot$ representa um vetor que sai da folha. Os vetores não estão à escala; os sentidos das forças serão deduzidos, não presumidos. Não há informação sobre dimensões, materiais ou fronteiras da região.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um corpo com uma carga de 3,5 nC» | ✅ (1) $q=+3,5\,\mathrm{nC}$, carga positiva | A carga participa tanto na força elétrica como na magnética; não se inverte o sentido do produto vetorial. |
| «a partir de determinado instante fica sujeito a um campo elétrico e a um campo magnético» | Atuação simultânea de dois campos | Justifica a força eletromagnética de Lorentz. |
| «$\vec E=(-5\times10^{-3}\vec e_x)(Vm^{-1})$» | ✅ (2) $E_x=-5\times10^{-3}\,\mathrm{V/m}$; $E_y=E_z=0$ | Permite calcular a força elétrica; o sinal indica o sentido negativo de $x$. |
| «$\vec B=(-4\vec e_y+6\vec e_z)(mT)$» | ✅ (3) $B_x=0$, $B_y=-4\,\mathrm{mT}$, $B_z=+6\,\mathrm{mT}$ | Permite calcular a força magnética por produto vetorial, após converter ambas as componentes para T. |
| «massa de 0,375 mg» | ✅ (4) $m=0,375\,\mathrm{mg}$ | Necessária para obter a aceleração pela segunda lei de Newton. |
| «desloca-se a uma velocidade de $55\vec e_x$ mm/s» | ✅ (5) $v_x=55\,\mathrm{mm/s}$, $v_y=v_z=0$ | É o vetor velocidade a utilizar na força magnética. |
| a) «determine a força eletromagnética a que está sujeito. Considere a gravidade desprezável.» | ✅ (6) gravidade desprezada na alínea a); 🟧 [7] $\vec F_{em}=?$ | Somam-se vetorialmente as forças elétrica e magnética, sem acrescentar peso. |
| b) «sob a ação do campo elétrico e se o campo magnético for nulo. Considere a gravidade desprezável.» | ✅ (7) $\vec B=\vec 0\,\mathrm T$; gravidade desprezada; 🟧 [8] $\vec a_b=?$ | A força elétrica é a única força considerada; aplica-se Newton. |
| c) «Considere agora o efeito da gravidade» e «três campos, magnético, elétrico e gravítico» | ✅ (8) gravidade incluída, mas sem orientação indicada; 🟧 [11] $\vec a_c=?$ | Soma da força de Lorentz e da força gravítica; a direção de $\vec g$ é necessária para uma resposta cartesiana única. |

**Conceitos:** um campo elétrico exerce força sobre uma carga mesmo que esta esteja em repouso. Um campo magnético exerce força sobre uma carga em movimento se a velocidade tiver componente perpendicular ao campo. A força resultante determina a aceleração, não a velocidade instantânea.

**Constante disponível no formulário:** (C1) $g=9,81\,\mathrm{m/s^2}$, *Formulário.pdf*, p. 2, secção «Constantes Físicas». Este valor é um módulo, não um vetor. Só será utilizado na alínea c), sob a hipótese de gravidade terrestre usual.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Base cartesiana ortonormada destra: $\vec e_x\times\vec e_y=\vec e_z$ | Convenção habitual de produto vetorial nas sebentas | Determinar sinais e direções. |
| (Y) | Apenas atuam as forças explicitamente indicadas em cada alínea | Não são mencionados contactos, atrito ou outras interações | Aplicar a segunda lei de Newton às forças consideradas. |
| (Z) | A alínea c) refere-se ao mesmo estado instantâneo da alínea a), com os campos e a velocidade dados | Não foi fornecida outra velocidade nem o tempo de evolução | Reutilizar a força magnética calculada na alínea a). Se a velocidade mudar, será necessário recalculá-la. |
| (W) | Gravidade terrestre com módulo $9,81\,\mathrm{m/s^2}$ | Constante disponível no formulário, p. 2 | Dar um exemplo numérico na alínea c). A direção não decorre desta hipótese. |
| (K) | Apenas no exemplo da alínea c): escolhe-se $+y$ como vertical ascendente, logo $\vec g=-9,81\vec e_y\,\mathrm{m/s^2}$ | É uma convenção possível, não um dado do enunciado | Obter um exemplo cartesiano condicionado. Não identifica necessariamente a orientação pretendida pelo professor. |

**Limitação essencial:** a alínea c) não fornece a direção nem o sentido da gravidade no referencial dos campos. A resposta geral em função de $\vec g$ é determinada; um único vetor numérico não o é. Se a alínea c) se referir a um instante posterior, a velocidade nesse instante também é necessária. Não se presume que o movimento seja uniforme, nem que a força magnética seja centrípeta relativamente a toda a força resultante.

**Sebentas consultadas (páginas do PDF, não números de diapositivos):**

- `aula_6_7.pdf`, p. 2, diapositivos 6 e 7: força magnética, módulo, regra da mão direita e determinante; diapositivo 8: a força magnética é perpendicular à velocidade, não modifica diretamente o módulo desta, mas pode modificar a trajetória.
- `aula_6_7.pdf`, p. 3, diapositivo 11: força eletromagnética ou força de Lorentz.
- `2_3_aulas_cargas_campos_potencial.pdf`, p. 7, diapositivo 14: relação entre força elétrica, carga e campo; p. 9, diapositivo 17: relação $q\vec E=m\vec a$ para uma partícula sob ação do campo elétrico.
- `1_aula inicial.pdf`, p. 10, diapositivo 19: prefixos mili e nano.

## 4. Fórmulas do formulário, unidades e incógnitas

Usam-se apenas as leis físicas que constam do `Formulário.pdf`. O determinante, a soma de componentes e as conversões são operações matemáticas. A expressão do peso será deduzida da segunda lei de Newton.

### 4.1. Força magnética — Formulário.pdf, p. 1

$$\vec F_m=q\vec v\times\vec B$$

Justificação: ✅ (1), (3), (5), (6): existe uma carga em movimento num campo magnético. Hipóteses (X), (Y); na alínea c) também (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$ | Força magnética | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_m$ | N | N | 🟧 [5] a calcular |
| $q$ | C | C | ✅ (1), converter [1] |
| $\vec v$ | m/s | m/s | ✅ (5), converter [3] |
| $\vec B$ | T | T | ✅ (3), converter [4] |

O produto vetorial é perpendicular aos dois vetores de entrada. A carga positiva preserva o seu sentido. A sebenta das aulas 6 e 7 (p. 2, diapositivo 7) apresenta o determinante como método de cálculo.

### 4.2. Força elétrica — Formulário.pdf, p. 1

$$\vec F=q\vec E$$

Neste problema designamos esta força por $\vec F_e$ para a distinguir das restantes. Justificação: ✅ (1), (2), (6), (7), (8). Hipótese (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C (equivalente a V/m) |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_e$ | N | N | 🟧 [6] a calcular |
| $q$ | C | C | ✅ (1), [1] a calcular |
| $\vec E$ | N/C | N/C | $-5\times10^{-3}\vec e_x$ ✅ (2), sem alteração numérica |

Uma carga positiva sofre força elétrica no sentido de $\vec E$. A equivalência $1\,\mathrm{V/m}=1\,\mathrm{N/C}$ é uma identidade de unidades SI.

### 4.3. Força eletromagnética de Lorentz — Formulário.pdf, p. 1

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

Identificando as duas parcelas pelas fórmulas anteriores, deduzimos $\vec F_{em}=\vec F_e+\vec F_m$. Justificação: ✅ (1), (2), (3), (5), (6), (8). Hipóteses (X), (Y), (Z) para c). Confirmada em `aula_6_7.pdf`, p. 3, diapositivo 11.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{em}$ | Força eletromagnética | N |
| $q$ | Carga | C |
| $\vec E$ | Campo elétrico | N/C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |
| $\vec F_e,\vec F_m$ | Parcelas elétrica e magnética | N |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_{em}$ | N | N | 🟧 [7] a calcular |
| $q$ | C | C | [1] a calcular |
| $\vec E$ | N/C | N/C | $-5\times10^{-3}\vec e_x$ ✅ (2) |
| $\vec v$ | m/s | m/s | [3] a calcular |
| $\vec B$ | T | T | [4] a calcular |
| $\vec F_e$ | N | N | [6] a calcular |
| $\vec F_m$ | N | N | [5] a calcular |

### 4.4. Segunda lei de Newton — Formulário.pdf, p. 1

$$\sum_i\vec F_i=m\vec a$$

Justificação: ✅ (4), (7), (8) pedem acelerações conhecendo massa e forças. Hipóteses (Y), (Z). Isolando $\vec a$, resulta $\vec a=\sum_i\vec F_i/m$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Força individual | N |
| $\vec F_R=\sum_i\vec F_i$ | Força resultante | N |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração | m/s² |
| $i$ | Índice das forças | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_i$ | N | N | [5], [6], [9], a calcular, conforme a alínea |
| $\vec F_R$ | N | N | Na b), [6]; na c), [10]; a calcular |
| $m$ | kg | kg | ✅ (4), [2] a calcular |
| $\vec a_b,\vec a_c$ | m/s² | m/s² | 🟧 [8], [11] a calcular |
| $i$ | — | — | Na b), apenas elétrica; na c), elétrica, magnética e gravítica |

### 4.5. Força gravítica — dedução da segunda lei de Newton

Fórmula original (p. 1): $\sum_i\vec F_i=m\vec a$.

Se atuasse apenas a gravidade, a aceleração seria, por definição, $\vec g$. Substituindo na lei original, obtém-se $\vec F_g=m\vec g$. Não se introduz uma fórmula física externa ao formulário. Justificação: ✅ (4), (8); hipóteses (Y), (W) e (K) apenas no exemplo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_g$ | Força gravítica (peso) | N |
| $m$ | Massa | kg |
| $\vec g$ | Aceleração gravítica | m/s² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_g$ | N | N | 🟧 [9] a calcular |
| $m$ | kg | kg | [2] a calcular |
| $\vec g$ | m/s² | m/s² | Orientação não fornecida; módulo $9,81$ por (C1), (W) |

## 5. Tabelas por objeto e região

### 5.1. Corpo carregado

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q$ | $3,5\,\mathrm{nC}$ ✅ (1) | Multiplicar por $10^{-9}$ | [1] a calcular |
| Massa | $m$ | $0,375\,\mathrm{mg}$ ✅ (4) | Multiplicar por $10^{-6}$ | [2] a calcular |
| Velocidade | $\vec v$ | $55\vec e_x\,\mathrm{mm/s}$ ✅ (5) | Multiplicar por $10^{-3}$ | [3] a calcular |
| Força magnética | $\vec F_m$ | ✅ (1), (3), (5) | Produto vetorial e carga | [5] a calcular |
| Força elétrica | $\vec F_e$ | ✅ (1), (2) | Produto carga-campo | [6] a calcular |
| Força eletromagnética | $\vec F_{em}$ | ✅ (6) | Soma vetorial | [7] a calcular |
| Aceleração na b) | $\vec a_b$ | ✅ (7) | Força elétrica / massa | [8] a calcular |
| Peso | $\vec F_g$ | ✅ (8) | Massa × aceleração gravítica | [9] a calcular |
| Força total na c) | $\vec F_R$ | ✅ (8) | Soma das três forças | [10] a calcular |
| Aceleração na c) | $\vec a_c$ | ✅ (8) | Força total / massa | [11] a calcular |

### 5.2. Região elétrica

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campo elétrico | $\vec E$ | ✅ (2) | V/m = N/C | $-5\times10^{-3}\vec e_x\,\mathrm{N/C}$ |

### 5.3. Região magnética

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campo magnético | $\vec B$ | $(-4\vec e_y+6\vec e_z)\,\mathrm{mT}$ ✅ (3) | Multiplicar cada componente por $10^{-3}$ | [4] a calcular |
| Campo na b) | $\vec B_b$ | ✅ (7) | Nenhuma | $\vec 0\,\mathrm T$ |

### 5.4. Região gravítica

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Gravidade na a) e b) | $\vec g$ | ✅ (6), (7) | Desprezada no modelo | $\vec 0\,\mathrm{m/s^2}$ no cálculo |
| Gravidade na c) | $\vec g$ | ✅ (8), (C1), (W) | Orientação não fornecida | Vetor indeterminado; módulo $9,81\,\mathrm{m/s^2}$ sob (W) |

## 6. Resolução — fórmula primeiro em cada conta

### Alínea a) — Força eletromagnética

#### 🟧 [1] Converter a carga para coulomb

**Relação de conversão:** $1\,\mathrm{nC}=10^{-9}\,\mathrm C$ (prefixo nano; aula inicial, p. 10, diapositivo 19).

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q_{\mathrm{nC}}$ | nC | $+3,5$ ✅ (1) |
| $q$ | C | [1] a calcular |

$$q=+3,5\,\mathrm{nC}\times\frac{10^{-9}\,\mathrm C}{1\,\mathrm{nC}}$$

**Resultado [1]:** $\boxed{q=+3,5\times10^{-9}\,\mathrm C}$. A carga é positiva. Utilizaremos este valor nas duas forças.

#### 🟧 [2] Converter a massa para quilograma

**Relação de conversão:** $1\,\mathrm{mg}=10^{-3}\,\mathrm g=10^{-6}\,\mathrm{kg}$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $m_{\mathrm{mg}}$ | mg | $0,375$ ✅ (4) |
| $m$ | kg | [2] a calcular |

$$m=0,375\,\mathrm{mg}\times\frac{10^{-6}\,\mathrm{kg}}{1\,\mathrm{mg}}=0,375\times10^{-6}\,\mathrm{kg}$$

**Resultado [2]:** $\boxed{m=3,75\times10^{-7}\,\mathrm{kg}}$. Necessária nas alíneas b) e c), não na força de Lorentz.

#### 🟧 [3] Converter a velocidade para m/s

**Relação de conversão:** $1\,\mathrm{mm}=10^{-3}\,\mathrm m$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $\vec v_{\mathrm{mm/s}}$ | mm/s | $55\vec e_x$ ✅ (5) |
| $\vec v$ | m/s | [3] a calcular |

$$\vec v=55\vec e_x\,\mathrm{mm/s}\times\frac{10^{-3}\,\mathrm m}{1\,\mathrm{mm}}$$

**Resultado [3]:** $\boxed{\vec v=5,5\times10^{-2}\vec e_x\,\mathrm{m/s}}$. O sentido não muda na conversão.

#### 🟧 [4] Converter o campo magnético para tesla

**Relação de conversão:** $1\,\mathrm{mT}=10^{-3}\,\mathrm T$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $\vec B_{\mathrm{mT}}$ | mT | $-4\vec e_y+6\vec e_z$ ✅ (3) |
| $\vec B$ | T | [4] a calcular |

$$\vec B=(-4\vec e_y+6\vec e_z)\,\mathrm{mT}\times\frac{10^{-3}\,\mathrm T}{1\,\mathrm{mT}}$$

**Resultado [4]:**

$$\boxed{\vec B=(-4\times10^{-3}\vec e_y+6\times10^{-3}\vec e_z)\,\mathrm T}$$

Ambas as componentes são convertidas. O campo elétrico já está em unidades SI.

#### 🟧 [5] Determinar a força magnética

**Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_m$ | N | [5] a calcular |
| $q$ | C | $+3,5\times10^{-9}$ [1] |
| $\vec v$ | m/s | $(0,055;0;0)$ [3] |
| $\vec B$ | T | $(0;-0,004;+0,006)$ [4] |

**Substituição:**

$$\vec F_m=(3,5\times10^{-9}\,\mathrm C)\left[(0,055\vec e_x\,\mathrm{m/s})\times((-0,004\vec e_y+0,006\vec e_z)\,\mathrm T)\right]$$

**Cálculo por determinante** (operação matemática descrita em `aula_6_7.pdf`, p. 2, diapositivo 7; hipótese (X)):

$$\vec v\times\vec B=\begin{vmatrix}\vec e_x&\vec e_y&\vec e_z\\0,055&0&0\\0&-0,004&0,006\end{vmatrix}\,\mathrm{T\,m/s}$$

A expansão pelos elementos da primeira linha tem sinais $+,-,+$:

$$\begin{aligned}\vec v\times\vec B={}&[\vec e_x(0\times0,006-0\times(-0,004))\\&-\vec e_y(0,055\times0,006-0\times0)\\&+\vec e_z(0,055\times(-0,004)-0\times0)]\,\mathrm{T\,m/s}\end{aligned}$$

$$\vec v\times\vec B=(-3,30\times10^{-4}\vec e_y-2,20\times10^{-4}\vec e_z)\,\mathrm{T\,m/s}$$

Multiplicando pela carga positiva:

$$\begin{aligned}F_{mx}&=0\,\mathrm N\\F_{my}&=(3,5\times10^{-9})(-3,30\times10^{-4})=-1,155\times10^{-12}\,\mathrm N\\F_{mz}&=(3,5\times10^{-9})(-2,20\times10^{-4})=-7,70\times10^{-13}\,\mathrm N\end{aligned}$$

**Resultado [5]:**

$$\boxed{\vec F_m=(-1,155\times10^{-12}\vec e_y-7,70\times10^{-13}\vec e_z)\,\mathrm N}$$

**Sentido físico:** a força magnética está no plano $yz$, com componentes negativas nos dois eixos. O produto vetorial tem ordem: $\vec e_x\times\vec e_y=\vec e_z$ e $\vec e_x\times\vec e_z=-\vec e_y$. Assim, a componente negativa $B_y$ produz força em $-z$ e a positiva $B_z$ produz força em $-y$. Como $q>0$, não se invertem os sentidos. Falta adicionar a força elétrica.

#### 🟧 [6] Determinar a força elétrica

**Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_e=q\vec E$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_e$ | N | [6] a calcular |
| $q$ | C | $+3,5\times10^{-9}$ [1] |
| $\vec E$ | N/C | $-5\times10^{-3}\vec e_x$ ✅ (2) |

**Substituição e cálculo:**

$$\vec F_e=(3,5\times10^{-9}\,\mathrm C)(-5\times10^{-3}\vec e_x\,\mathrm{N/C})$$

$$\vec F_e=-17,5\times10^{-12}\vec e_x\,\mathrm N=-1,75\times10^{-11}\vec e_x\,\mathrm N$$

**Resultado [6]:** $\boxed{\vec F_e=-1,75\times10^{-11}\vec e_x\,\mathrm N}$. A força elétrica aponta para $-x$. Já podemos calcular a força de Lorentz.

#### 🟧 [7] Determinar a força eletromagnética — resposta da alínea a)

**Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B=\vec F_e+\vec F_m$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_{em}$ | N | [7] a calcular |
| $q$ | C | $3,5\times10^{-9}$ [1] |
| $\vec E$ | N/C | $-5\times10^{-3}\vec e_x$ ✅ (2) |
| $\vec v$ | m/s | $0,055\vec e_x$ [3] |
| $\vec B$ | T | $-0,004\vec e_y+0,006\vec e_z$ [4] |
| $\vec F_e$ | N | $-1,75\times10^{-11}\vec e_x$ [6] |
| $\vec F_m$ | N | $-1,155\times10^{-12}\vec e_y-7,70\times10^{-13}\vec e_z$ [5] |

**Substituição e cálculo:**

$$\vec F_{em}=(-1,75\times10^{-11}\vec e_x)\,\mathrm N+(-1,155\times10^{-12}\vec e_y-7,70\times10^{-13}\vec e_z)\,\mathrm N$$

Somam-se componentes do mesmo eixo, não os módulos das forças. A gravidade é desprezada por ✅ (6).

**Resposta a) [7] — vetor força eletromagnética:**

$$\boxed{\vec F_{em}=(-1,75\times10^{-11}\vec e_x-1,155\times10^{-12}\vec e_y-7,70\times10^{-13}\vec e_z)\,\mathrm N}$$

As três componentes são negativas. Conservam-se dígitos intermédios para evitar propagação de arredondamentos. A resposta vetorial é a pedida; não basta indicar o módulo. Não foi fornecida solução oficial para comparação.

---

### Alínea b) — Aceleração sob ação exclusiva do campo elétrico

#### 🟧 [8] Calcular a aceleração elétrica

**Fórmulas originais — Formulário.pdf, p. 1:**

$$\sum_i\vec F_i=m\vec a,\qquad \vec F_e=q\vec E$$

Por ✅ (7), $\vec B=\vec 0$ e a gravidade é desprezada. Logo, $\vec F_R=\vec F_e$. Pela segunda lei de Newton, $m\vec a_b=\vec F_e$, de onde:

$$\vec a_b=\frac{\vec F_e}{m}=\frac{q\vec E}{m}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_i$ | N | Apenas $\vec F_e$ por ✅ (7), (Y) |
| $\vec F_R=\vec F_e$ | N | $-1,75\times10^{-11}\vec e_x$ [6] |
| $i$ | — | Uma força |
| $m$ | kg | $3,75\times10^{-7}$ [2] |
| $q$ | C | $3,5\times10^{-9}$ [1] |
| $\vec E$ | N/C | $-5\times10^{-3}\vec e_x$ ✅ (2) |
| $\vec a_b$ | m/s² | [8] a calcular |

**Substituição e cálculo:**

$$\vec a_b=\frac{-1,75\times10^{-11}\vec e_x\,\mathrm N}{3,75\times10^{-7}\,\mathrm{kg}}$$

$$\vec a_b=-\frac{1,75}{3,75}\times10^{-11-(-7)}\vec e_x\,\mathrm{m/s^2}=-0,466666\ldots\times10^{-4}\vec e_x\,\mathrm{m/s^2}$$

**Resposta b) [8]:**

$$\boxed{\vec a_b=-4,666666\ldots\times10^{-5}\vec e_x\,\mathrm{m/s^2}}$$

Com arredondamento a dois algarismos significativos: $-4,7\times10^{-5}\vec e_x\,\mathrm{m/s^2}$. A aceleração aponta no sentido contrário à velocidade inicial; neste instante o corpo está a abrandar. Não foi fornecida solução oficial para comparação.

---

### Alínea c) — Aceleração sob ação dos três campos

#### 🟧 [9] Calcular a força gravítica

**Fórmula original — Formulário.pdf, p. 1:** $\sum_i\vec F_i=m\vec a$.

Aplicando-a à gravidade isolada, deduz-se $\vec F_g=m\vec g$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_g$ | N | [9] a calcular |
| $m$ | kg | $3,75\times10^{-7}$ [2] |
| $\vec g$ | m/s² | Direção não indicada ✅ (8); módulo $9,81$ sob (C1), (W) |

**Substituição:**

$$\vec F_g=(3,75\times10^{-7}\,\mathrm{kg})\vec g$$

**Resultado [9]:** sob (W), o módulo do peso é

$$|\vec F_g|=(3,75\times10^{-7}\,\mathrm{kg})(9,81\,\mathrm{m/s^2})=3,67875\times10^{-6}\,\mathrm N$$

Se, adicionalmente, se adotar (K), $\vec g=-9,81\vec e_y\,\mathrm{m/s^2}$, então $\vec F_g=-3,67875\times10^{-6}\vec e_y\,\mathrm N$. Sem (K), apenas o módulo e a expressão geral estão determinados.

#### 🟧 [10] Calcular a força resultante dos três campos

**Fórmulas originais — Formulário.pdf, p. 1:**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B,\qquad \sum_i\vec F_i=m\vec a$$

Por ✅ (8) e hipóteses (Y), (Z), o peso soma-se à força eletromagnética:

$$\vec F_R=\vec F_e+\vec F_m+\vec F_g=\vec F_{em}+\vec F_g$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_R$ | N | [10] a calcular |
| $\vec F_e$ | N | $-1,75\times10^{-11}\vec e_x$ [6] |
| $\vec F_m$ | N | $-1,155\times10^{-12}\vec e_y-7,70\times10^{-13}\vec e_z$ [5] |
| $\vec F_{em}$ | N | [7], soma das duas parcelas anteriores |
| $\vec F_g$ | N | $(3,75\times10^{-7}\,\mathrm{kg})\vec g$ [9] |
| $q,\vec E,\vec v,\vec B$ | C, N/C, m/s, T | Valores [1], ✅ (2), [3], [4], incorporados em [7] |
| $i$ | — | Elétrica, magnética, gravítica |
| $m$ | kg | $3,75\times10^{-7}$ [2] |
| $\vec a$ | m/s² | [11] a calcular |

**Substituição e resultado geral [10]:**

$$\boxed{\vec F_R=(-1,75\times10^{-11}\vec e_x-1,155\times10^{-12}\vec e_y-7,70\times10^{-13}\vec e_z)\,\mathrm N+(3,75\times10^{-7}\,\mathrm{kg})\vec g}$$

Para o exemplo (K), somam-se as duas componentes negativas em $y$:

$$F_{Ry}=-1,155\times10^{-12}\,\mathrm N-3,67875\times10^{-6}\,\mathrm N=-3,678751155\times10^{-6}\,\mathrm N$$

Logo, sob (K):

$$\vec F_R=(-1,75\times10^{-11}\vec e_x-3,678751155\times10^{-6}\vec e_y-7,70\times10^{-13}\vec e_z)\,\mathrm N$$

Agora basta dividir a força resultante pela massa.

#### 🟧 [11] Calcular a aceleração resultante — resposta da alínea c)

**Fórmula original — Formulário.pdf, p. 1:**

$$\sum_i\vec F_i=m\vec a_c$$

Isolando a aceleração e usando [10]:

$$\vec a_c=\frac{\vec F_R}{m}=\frac{\vec F_{em}+m\vec g}{m}=\frac{\vec F_{em}}{m}+\vec g$$

A massa cancela-se apenas na parcela gravítica, não na eletromagnética.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec a_c$ | m/s² | [11] a calcular |
| $\vec F_R=\sum_i\vec F_i$ | N | [10] |
| $\vec F_i$ | N | [5], [6], [9] |
| $i$ | — | Três forças |
| $\vec F_{em}$ | N | $-1,75\times10^{-11}\vec e_x-1,155\times10^{-12}\vec e_y-7,70\times10^{-13}\vec e_z$ [7] |
| $m$ | kg | $3,75\times10^{-7}$ [2] |
| $\vec g$ | m/s² | Orientação em falta; (K) apenas no exemplo |

**Substituição:**

$$\vec a_c=\frac{(-1,75\times10^{-11}\vec e_x-1,155\times10^{-12}\vec e_y-7,70\times10^{-13}\vec e_z)\,\mathrm N}{3,75\times10^{-7}\,\mathrm{kg}}+\vec g$$

**Cálculos componente a componente (parcela eletromagnética):**

$$\begin{aligned}a_{em,x}&=-\frac{1,75}{3,75}\times10^{-4}=-4,666666\ldots\times10^{-5}\,\mathrm{m/s^2}\\a_{em,y}&=-\frac{1,155}{3,75}\times10^{-5}=-3,08\times10^{-6}\,\mathrm{m/s^2}\\a_{em,z}&=-\frac{7,70}{3,75}\times10^{-6}=-2,053333\ldots\times10^{-6}\,\mathrm{m/s^2}\end{aligned}$$

**Resposta c) [11] — solução geral, determinada pelos dados do enunciado:**

$$\boxed{\begin{aligned}\vec a_c={}&(-4,666666\ldots\times10^{-5}\vec e_x\\&-3,08\times10^{-6}\vec e_y\\&-2,053333\ldots\times10^{-6}\vec e_z)\,\mathrm{m/s^2}+\vec g\end{aligned}}$$

**Exemplo condicionado:** se $+y$ for a vertical ascendente (K), então $\vec g=-9,81\vec e_y\,\mathrm{m/s^2}$. Substituindo:

$$\begin{aligned}a_{c,x}&=-4,666666\ldots\times10^{-5}\,\mathrm{m/s^2}\\a_{c,y}&=-3,08\times10^{-6}-9,81=-9,81000308\,\mathrm{m/s^2}\\a_{c,z}&=-2,053333\ldots\times10^{-6}\,\mathrm{m/s^2}\end{aligned}$$

$$\boxed{\vec a_c\approx(-4,67\times10^{-5}\vec e_x-9,81\vec e_y-2,05\times10^{-6}\vec e_z)\,\mathrm{m/s^2}\quad\text{sob (K)}}$$

Se a vertical fosse $+z$, a contribuição $-9,81$ seria adicionada à componente $z$, não à $y$. Sem uma convenção de orientação fornecida, não é possível escolher uma destas respostas numéricas como única. Não se dispõe de solução oficial para comparação.

## 7. Verificação e interpretação física

### Unidades

| Grandeza | Verificação | Resultado |
|---|---|---|
| Força elétrica | $\mathrm C\cdot\mathrm{N/C}$ | N |
| Força magnética | $\mathrm C\cdot\mathrm{m/s}\cdot\mathrm T$; $1\,\mathrm T=1\,\mathrm N/(\mathrm{A\,m})$ e $1\,\mathrm A=1\,\mathrm{C/s}$ | N |
| Peso | $\mathrm{kg\,m/s^2}$ | N |
| Aceleração | $\mathrm{N/kg}$ | m/s² |

### Verificação vetorial independente (matemática)

O produto escalar de $\vec F_m$ com $\vec v$ é zero, pois $F_{mx}=0$ e a velocidade só tem componente $x$. O produto com $\vec B$ também é nulo:

$$(-1,155\times10^{-12})(-4\times10^{-3})+(-7,70\times10^{-13})(6\times10^{-3})=4,62\times10^{-15}-4,62\times10^{-15}=0$$

Assim, a força magnética é perpendicular a ambos os vetores, como exige o produto vetorial. A força elétrica é antiparalela à velocidade inicial; a força total não é perpendicular à velocidade, pelo que não se pode inferir movimento circular uniforme.

Na b), multiplicar a aceleração [8] por [2] restitui exatamente a força [6] antes de arredondar. Na c), a aceleração eletromagnética é muito inferior à gravítica terrestre: a maior componente eletromagnética é da ordem de $10^{-5}\,\mathrm{m/s^2}$, enquanto a gravidade é da ordem de $10^1\,\mathrm{m/s^2}$. Não se eliminam as componentes pequenas, pois o exercício pede o vetor resultante.

### Precisão e limitações

Os dígitos adicionais servem para conservar precisão intermédia; não representam uma precisão experimental garantida. O campo elétrico é dado com apenas um algarismo significativo no coeficiente 5, e as componentes magnéticas com um algarismo significativo nos coeficientes 4 e 6. Em exame, podem conservar-se dois ou três algarismos para facilitar a comparação, ou apresentar o arredondamento exigido pelo professor. A orientação da gravidade e o estado instantâneo na c) são as limitações essenciais identificadas em (Z), (W), (K).

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «campo elétrico e campo magnético», «força eletromagnética», «aceleração», «gravidade»: eletromagnetismo e segunda lei de Newton. |
| Fórmulas? | Formulário p. 1: $\vec F_m=q\vec v\times\vec B$, $\vec F_e=q\vec E$, $\vec F_{em}=q\vec E+q\vec v\times\vec B$, $\sum_i\vec F_i=m\vec a$. Deduzir $\vec F_g=m\vec g$. |
| Hipóteses? | Referencial destro (X), forças indicadas (Y), mesmo instante para c) (Z), gravidade terrestre (W), orientação exemplificativa (K). |
| O que memorizar? | Converter nC, mg, mm/s e mT antes de calcular; distinguir vetor de módulo; respeitar a ordem do produto vetorial e o sinal da carga; somar componentes; só depois dividir pela massa. |

### Respostas por alínea

- **a) [7]:** $\vec F_{em}=(-1,75\times10^{-11}\vec e_x-1,155\times10^{-12}\vec e_y-7,70\times10^{-13}\vec e_z)\,\mathrm N$.
- **b) [8]:** $\vec a_b\approx-4,67\times10^{-5}\vec e_x\,\mathrm{m/s^2}$.
- **c) [11]:** $\vec a_c\approx(-4,67\times10^{-5}\vec e_x-3,08\times10^{-6}\vec e_y-2,05\times10^{-6}\vec e_z)\,\mathrm{m/s^2}+\vec g$. Exemplo condicionado a (K): $\vec a_c\approx(-4,67\times10^{-5}\vec e_x-9,81\vec e_y-2,05\times10^{-6}\vec e_z)\,\mathrm{m/s^2}$.

## 9. Entrega para VS Code

O esquema PNG encontra-se no mesmo diretório que este Markdown. Extrair o ZIP e abrir a pasta no VS Code; selecionar o `.md` e pressionar `Ctrl + Shift + V`. O JPEG é uma alternativa de visualização independente. O caminho relativo e os delimitadores LaTeX foram verificados; não foi possível testar diretamente a aplicação do utilizador.
