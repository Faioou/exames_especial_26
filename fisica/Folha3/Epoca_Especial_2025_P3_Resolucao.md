![alt text](image-37.png)
![alt text](image-36.png)

O corpo tem carga positiva. A velocidade aponta segundo $+y$, o campo magnético segundo $+x$ e o campo elétrico tem componentes positivas em $y$ e $z$. O desenho representa o instante dado, não uma trajetória futura; os comprimentos das setas são ilustrativos. Em c), a gravidade atua segundo o eixo $y$; o sentido é discutido abaixo.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um corpo com uma carga de 6,0 nC» | ✅ (1) $q=+6,0\,\mathrm{nC}$ | A carga determina as forças elétrica e magnética; converter para C. |
| «uma massa de 0,450 mg» | ✅ (2) $m=0,450\,\mathrm{mg}$ | A massa permite calcular a aceleração pela segunda lei de Newton. |
| «um campo elétrico e a um campo magnético» | Dois campos atuam simultaneamente | Usar a força de Lorentz, que soma vetorialmente as duas contribuições. |
| «$\vec E=(3\vec e_y+5\vec e_z)\ (Vm^{-1})$» | ✅ (3) $E_x=0$, $E_y=3$, $E_z=5\,\mathrm{V/m}$ | Permite obter $\vec F_e=q\vec E$. |
| «$\vec B=(6\times10^{-3}\vec e_x)\ (mT)$» | ✅ (4) $B_x=6\times10^{-3}\,\mathrm{mT}$, $B_y=B_z=0$ | Permite usar $q\vec v\times\vec B$. Atenção: o valor está em **mT**, não em T. |
| «se desloca a uma velocidade de $55\vec e_y$ mm/s» | ✅ (5) $v_y=55\,\mathrm{mm/s}$, $v_x=v_z=0$ | Permite determinar o produto vetorial da velocidade com o campo magnético. |
| «determine a força electromagnética a que está sujeito. Considere a gravidade desprezável.» | a) 🟧 [6] $\vec F_{em}=?$ | Somar as forças elétrica e magnética. |
| «só sob a ação do campo elétrico, ou se o campo magnético for nulo. Considere a gravidade desprezável.» | b) ✅ (6) $\vec B=\vec0$, gravidade desprezada; 🟧 [7] $\vec a_E=?$ | A força elétrica é a resultante no modelo; aplicar Newton. |
| «efeito da gravidade segundo $\vec e_y$» | c) ✅ (7) gravidade segundo $y$ | Acrescentar a força gravítica ao somatório de forças. O valor de $g$ vem do formulário, não do enunciado. |
| «sobre o efeito dos três campos, magnético, elétrico e gravítico» | c) 🟧 [10] $\vec a_{total}=?$ | Aplicar Newton à soma vetorial das três forças. |

**Conceitos:** um campo elétrico exerce força sobre uma carga, mesmo em repouso. Um campo magnético exerce força sobre uma carga em movimento quando a velocidade tem componente perpendicular ao campo. A força magnética é perpendicular a ambos os vetores. A aceleração mede a variação da velocidade por unidade de tempo, e tem a direção da força resultante (para massa positiva).

**Fontes do professor:** `Formulário.pdf`, p. 1 (forças elétrica, magnética, eletromagnética e segunda lei de Newton); p. 2 (constante $g$). `aula_6_7.pdf`, p. 2, diapositivos 6–8 (produto vetorial, regra da mão direita e efeito da força magnética); p. 3, diapositivo 11 (força de Lorentz). `2_3_aulas_cargas_campos_potencial.pdf`, p. 9, diapositivo 17 (força e aceleração num campo elétrico). `1_aula inicial.pdf`, p. 10, diapositivo 19 (prefixos mili, micro e nano). Páginas são as páginas do PDF, não a numeração dos diapositivos.

**Constante do formulário:** (C1) $g=9,81\,\mathrm{m/s^2}$, p. 2.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese / condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Referencial cartesiano destro | Convenção habitual do produto vetorial e da regra da mão direita da sebenta | Fixar $\vec e_y\times\vec e_x=-\vec e_z$. |
| (Y) | Avaliação no instante em que a velocidade é a indicada em a), também em c) | A força magnética depende da velocidade; nenhuma evolução temporal é fornecida | Calcular a força e a aceleração instantâneas. |
| (Z) | Apenas as forças explicitamente relevantes atuam; massa constante | O exercício pede a ação de campos e indica quando desprezar a gravidade | Usar a segunda lei de Newton sem forças adicionais. |
| (W) | Interpretação literal de «segundo $\vec e_y$»: $\vec g=+g\vec e_y$ | O versor está escrito sem sinal negativo e o eixo pode ser orientado para baixo | Obter a resposta principal de c). |
| (W′) | Se «segundo» indicar apenas a direção, e $+y$ for escolhido para cima, $\vec g=-g\vec e_y$ | O enunciado não tem figura nem declara qual é o sentido vertical positivo | Apresentar também a resposta alternativa de c), sem impor um sinal não indicado. |

**Factos, não hipóteses:** a gravidade é desprezada em a) e b); em b) o campo magnético é nulo ou a sua ação é excluída. Em c), voltamos a usar os campos de a). Não se conclui que a velocidade é constante nem que o movimento é retilíneo. Sem informação temporal adicional, a resposta c) é instantânea.

## 4. Fórmulas do formulário, símbolos SI e aplicação

### 4.1. Força magnética

**Expressão original — `Formulário.pdf`, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

Justificação: ✅ (1), (4), (5) identificam uma carga em movimento num campo magnético. Aplicam-se (X), (Y). O produto vetorial fornece um vetor perpendicular aos dois fatores; a ordem é importante. A sebenta `aula_6_7.pdf`, p. 2, diapositivos 6 e 7, apresenta também o cálculo por determinante e a regra da mão direita.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$ | Força magnética | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_m$ | N | N | 🟧 [5] a calcular |
| $q$ | C | C | ✅ (1), conversão 🟧 [1] a calcular |
| $\vec v$ | m/s | m/s | ✅ (5), conversão 🟧 [4] a calcular |
| $\vec B$ | T | T | ✅ (4), conversão 🟧 [3] a calcular |

### 4.2. Força elétrica

**Expressão original — `Formulário.pdf`, p. 1:**

$$\vec F=q\vec E$$

Neste contexto designamos $\vec F$ por $\vec F_e$ para distinguir as duas forças. Justificação: ✅ (1), (3); a alínea b) exclui a força magnética e a gravidade. A carga positiva implica força no mesmo sentido do campo. Consultar `2_3_aulas_cargas_campos_potencial.pdf`, p. 9, diapositivo 17.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C ou V/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_e$ | N | N | Parcela a calcular dentro de [6]; será reutilizada em [7] |
| $q$ | C | C | ✅ (1), 🟧 [1] a calcular |
| $\vec E$ | V/m | N/C | $(3\vec e_y+5\vec e_z)$, ✅ (3), numericamente igual |

### 4.3. Força eletromagnética (força de Lorentz)

**Expressão original — `Formulário.pdf`, p. 1:**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

Justificação: ✅ (1), (3), (4), (5) fornecem os dados das duas interações. Aplicam-se (X), (Y), (Z). Na sebenta `aula_6_7.pdf`, p. 3, diapositivo 11, encontra-se a mesma relação. Gravidade não faz parte da força eletromagnética.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{em}$ | Força eletromagnética | N |
| $q$ | Carga | C |
| $\vec E$ | Campo elétrico | N/C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_{em}$ | N | N | 🟧 [6] a calcular |
| $q$ | C | C | [1] a calcular |
| $\vec E$ | N/C | N/C | $3\vec e_y+5\vec e_z$, ✅ (3) |
| $\vec v$ | m/s | m/s | [4] a calcular |
| $\vec B$ | T | T | [3] a calcular |

### 4.4. Segunda lei de Newton

**Expressão original — `Formulário.pdf`, p. 1:**

$$\sum_i\vec F_i=m\vec a$$

Justificação: ✅ (2), (6), (7); as alíneas b) e c) pedem acelerações. Aplica-se (Z), e em c) também (Y) e (W) ou (W′). Para uma massa não nula, deduzimos $\vec a=(\sum_i\vec F_i)/m$. Quando só atua a gravidade, a aceleração é $\vec g$ por definição; logo, da mesma segunda lei, deduzimos $\vec F_g=m\vec g$. Não é uma fórmula externa acrescentada ao formulário.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força aplicada | N |
| $\sum_i\vec F_i$ | Força resultante | N |
| $i$ | Índice de cada força | Adimensional |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração | m/s² |
| $\vec g$ | Aceleração gravítica (na dedução) | m/s² |
| $\vec F_g$ | Força gravítica (na dedução) | N |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_i$ | N | N | Em b), $\vec F_e$; em c), $\vec F_e$, $\vec F_m$, $\vec F_g$ |
| $\sum_i\vec F_i$ | N | N | Em b), parcela elétrica de [6]; em c), 🟧 [9] a calcular |
| $i$ | — | — | Índice das forças |
| $m$ | kg | kg | ✅ (2), 🟧 [2] a calcular |
| $\vec a$ | m/s² | m/s² | 🟧 [7] ou [10] a calcular |
| $\vec g$ | m/s² | m/s² | $\pm9,81\vec e_y$, (C1), (W)/(W′) |
| $\vec F_g$ | N | N | 🟧 [8] a calcular |

## 5. Tabelas por objeto e região — preparação das unidades

### 5.1. Corpo carregado

| Grandeza | Símbolo | Dado e referência | Operação/conversão prevista | Valor final |
|---|---|---|---|---|
| Carga | $q$ | +6,0 nC ✅ (1) | nC → C: multiplicar por $10^{-9}$ | [1] a calcular |
| Massa | $m$ | 0,450 mg ✅ (2) | mg → g → kg: multiplicar por $10^{-3}$ duas vezes | [2] a calcular |
| Velocidade | $\vec v$ | $55\vec e_y$ mm/s ✅ (5) | mm/s → m/s: multiplicar por $10^{-3}$ | [4] a calcular |
| Força magnética | $\vec F_m$ | [5] | Produto vetorial | A calcular |
| Força eletromagnética | $\vec F_{em}$ | a) [6] | Soma de forças | A calcular |

### 5.2. Região de campo magnético

| Grandeza | Símbolo | Dado e referência | Operação/conversão prevista | Valor final |
|---|---|---|---|---|
| Campo magnético | $\vec B$ | $6\times10^{-3}\vec e_x$ mT ✅ (4) | mT → T: multiplicar por $10^{-3}$ | [3] a calcular |
| Ângulo entre velocidade e campo | $\theta$ | ✅ (4), (5) | Eixos $x$ e $y$ ortogonais | $90^\circ$ (geometria) |

### 5.3. Região de campo elétrico

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campo elétrico | $\vec E$ | $(3\vec e_y+5\vec e_z)$ V/m ✅ (3) | $1\,\mathrm{V/m}=1\,\mathrm{N/C}$ | $(3\vec e_y+5\vec e_z)$ N/C |
| Aceleração exclusivamente elétrica | $\vec a_E$ | b) [7] | Newton | A calcular |

### 5.4. Região de campo gravítico (só c)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Aceleração gravítica | $\vec g$ | (C1), ✅ (7), (W)/(W′) | Atribuir sinal conforme referencial | $\pm9,81\vec e_y$ m/s² |
| Força gravítica | $\vec F_g$ | [8] | Newton | A calcular |
| Força resultante | $\vec F_{total}$ | [9] | Somar forças | A calcular |
| Aceleração total | $\vec a_{total}$ | c) [10] | Newton | A calcular |

**Sequência:** [1] carga → [2] massa → [3] campo magnético → [4] velocidade → [5] força magnética → [6] força eletromagnética (a) → [7] aceleração elétrica (b) → [8] força gravítica → [9] força total → [10] aceleração total (c).

## 6. Resolução passo a passo

### Alínea a) — Força eletromagnética

#### 🟧 [1] Converter a carga para coulomb

**Relação de conversão:** $1\,\mathrm{nC}=10^{-9}\,\mathrm C$ (prefixo nano, aula inicial p. 10, diapositivo 19).

| Símbolo | Unidade | Valor | Origem |
|---|---|---|---|
| $q$ original | nC | +6,0 | ✅ (1) |
| $q$ convertido | C | A calcular | [1] |

$$q=+6,0\,\mathrm{nC}\times\frac{10^{-9}\,\mathrm C}{1\,\mathrm{nC}}=\boxed{+6,0\times10^{-9}\,\mathrm C}$$

**Resultado [1]:** carga positiva em SI; será usada nas forças elétrica e magnética.

#### 🟧 [2] Converter a massa para quilograma

**Relações de conversão:** $1\,\mathrm{mg}=10^{-3}\,\mathrm g$ e $1\,\mathrm g=10^{-3}\,\mathrm{kg}$.

| Símbolo | Unidade | Valor | Origem |
|---|---|---|---|
| $m$ original | mg | 0,450 | ✅ (2) |
| $m$ convertido | kg | A calcular | [2] |

$$m=0,450\,\mathrm{mg}\times\frac{10^{-3}\,\mathrm g}{1\,\mathrm{mg}}\times\frac{10^{-3}\,\mathrm{kg}}{1\,\mathrm g}$$

$$m=0,450\times10^{-6}\,\mathrm{kg}=\boxed{4,50\times10^{-7}\,\mathrm{kg}}$$

**Resultado [2]:** massa em SI, necessária em b) e c). Miligrama não é $10^{-3}$ kg.

#### 🟧 [3] Converter o campo magnético para tesla

**Relação de conversão:** $1\,\mathrm{mT}=10^{-3}\,\mathrm T$.

| Símbolo | Unidade | Valor | Origem |
|---|---|---|---|
| $\vec B$ original | mT | $6\times10^{-3}\vec e_x$ | ✅ (4) |
| $\vec B$ convertido | T | A calcular | [3] |

$$\vec B=(6\times10^{-3}\vec e_x\,\mathrm{mT})\times\frac{10^{-3}\,\mathrm T}{1\,\mathrm{mT}}$$

$$\boxed{\vec B=6\times10^{-6}\vec e_x\,\mathrm T}$$

**Resultado [3]:** campo de 6 microtesla, no sentido positivo de $x$. O expoente $-3$ do enunciado e o prefixo mili acumulam-se: $-3-3=-6$. Não confundir com $6\times10^{-3}\,\mathrm T$.

#### 🟧 [4] Converter a velocidade para m/s

**Relação de conversão:** $1\,\mathrm{mm}=10^{-3}\,\mathrm m$.

| Símbolo | Unidade | Valor | Origem |
|---|---|---|---|
| $\vec v$ original | mm/s | $55\vec e_y$ | ✅ (5) |
| $\vec v$ convertido | m/s | A calcular | [4] |

$$\vec v=55\vec e_y\,\mathrm{mm/s}\times\frac{10^{-3}\,\mathrm m}{1\,\mathrm{mm}}=\boxed{0,055\vec e_y\,\mathrm{m/s}}$$

**Resultado [4]:** velocidade inicial segundo $+y$. Já temos os dados da força magnética em SI.

#### 🟧 [5] Calcular a força magnética

**1. Fórmula original — formulário p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

Justificação: ✅ (1), (4), (5); (X), (Y). O produto vetorial é uma operação matemática, não uma nova lei física.

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $\vec F_m$ | N | A calcular | [5] |
| $q$ | C | $+6,0\times10^{-9}$ | [1] |
| $\vec v$ | m/s | $(0;0,055;0)$ | [4] |
| $\vec B$ | T | $(6\times10^{-6};0;0)$ | [3] |

**3. Substituição e cálculo:**

$$\vec F_m=(6,0\times10^{-9}\,\mathrm C)\left[(0,055\vec e_y\,\mathrm{m/s})\times(6\times10^{-6}\vec e_x\,\mathrm T)\right]$$

Na base destra (X), $\vec e_x\times\vec e_y=\vec e_z$ e, ao inverter a ordem, $\vec e_y\times\vec e_x=-\vec e_z$.

Confirmamos pelo determinante (aulas 6–7, p. 2, diapositivo 7):

$$\vec v\times\vec B=\begin{vmatrix}\vec e_x&\vec e_y&\vec e_z\\0&0,055&0\\6\times10^{-6}&0&0\end{vmatrix}$$

$$=\vec e_x(0,055\cdot0-0\cdot0)-\vec e_y(0\cdot0-0\cdot6\times10^{-6})+\vec e_z(0\cdot0-0,055\cdot6\times10^{-6})$$

$$\vec v\times\vec B=-3,3\times10^{-7}\vec e_z\,\mathrm{T\,m/s}$$

Multiplicando pela carga:

$$\vec F_m=-6,0\times10^{-9}\times3,3\times10^{-7}\vec e_z\,\mathrm N$$

$$=-19,8\times10^{-16}\vec e_z\,\mathrm N$$

**4. Resultado [5]:**

$$\boxed{\vec F_m=-1,98\times10^{-15}\vec e_z\,\mathrm N}$$

A força tem direção $zz$ e sentido negativo; a intensidade é positiva, $1,98\times10^{-15}\,\mathrm N$. Pela regra da mão direita, indicador no sentido de $\vec v$ (+y), médio no sentido de $\vec B$ (+x) e polegar no sentido de $\vec v\times\vec B$ (−z). Como $q>0$, não se inverte o sentido. A seguir calculamos a soma das forças.

#### 🟧 [6] Calcular a força eletromagnética (resposta a)

**1. Fórmulas originais — formulário p. 1:**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B,\qquad \vec F=q\vec E$$

Dedução por identificação de parcelas: $\vec F_{em}=\vec F_e+\vec F_m$. Justificação: ✅ (1), (3), (4), (5); (X), (Y), (Z). A gravidade é desprezável nesta alínea.

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $\vec F_{em}$ | N | A calcular | [6] |
| $\vec F_e$ | N | A calcular nesta etapa | Parcela elétrica |
| $q$ | C | $+6,0\times10^{-9}$ | [1] |
| $\vec E$ | N/C | $3\vec e_y+5\vec e_z$ | ✅ (3) |
| $\vec v$ | m/s | $0,055\vec e_y$ | [4] |
| $\vec B$ | T | $6\times10^{-6}\vec e_x$ | [3] |
| $\vec F_m$ | N | $-1,98\times10^{-15}\vec e_z$ | [5] |

**3. Substituição e cálculo da parcela elétrica:**

$$\vec F_e=(6,0\times10^{-9}\,\mathrm C)(3\vec e_y+5\vec e_z)\,\mathrm{N/C}$$

$$\vec F_e=(18\times10^{-9}\vec e_y+30\times10^{-9}\vec e_z)\,\mathrm N$$

$$\boxed{\vec F_e=(1,8\times10^{-8}\vec e_y+3,0\times10^{-8}\vec e_z)\,\mathrm N}$$

Esta parcela foi calculada dentro de [6] e será reutilizada em b). Como a carga é positiva, ambas as componentes têm o mesmo sentido do campo elétrico.

**4. Substituição e cálculo da força resultante:**

$$\vec F_{em}=(1,8\times10^{-8}\vec e_y+3,0\times10^{-8}\vec e_z)\,\mathrm N+(-1,98\times10^{-15}\vec e_z)\,\mathrm N$$

Somamos componentes do mesmo eixo, e não os módulos dos vetores:

$$F_{em,x}=0,\qquad F_{em,y}=1,8\times10^{-8}\,\mathrm N$$

$$F_{em,z}=3,0\times10^{-8}-1,98\times10^{-15}$$

$$=(3,0-0,000000198)\times10^{-8}=2,999999802\times10^{-8}\,\mathrm N$$

**5. Resultado [6] — resposta final a):**

$$\boxed{\vec F_{em}=(1,8\times10^{-8}\vec e_y+2,999999802\times10^{-8}\vec e_z)\,\mathrm N}$$

Com arredondamento coerente com os dados:

$$\boxed{\vec F_{em}\simeq(1,8\times10^{-8}\vec e_y+3,0\times10^{-8}\vec e_z)\,\mathrm N}$$

O vetor está no plano $yz$, com componentes positivas nos dois eixos. A contribuição magnética é muito pequena, mas não é exatamente nula. Guardamos o valor sem arredondamento para c). Não foi fornecida resposta oficial do professor.

### Alínea b) — Aceleração sob a ação exclusiva do campo elétrico

#### 🟧 [7] Calcular a aceleração elétrica

**1. Fórmula original — formulário p. 1:**

$$\sum_i\vec F_i=m\vec a,\qquad \vec F=q\vec E$$

✅ (6) exclui a ação magnética, e a gravidade é desprezada. Pelo modelo (Z), $\sum_i\vec F_i=\vec F_e$. Assim, isolando a incógnita:

$$\vec a_E=\frac{\vec F_e}{m}=\frac{q\vec E}{m}$$

Esta expressão é deduzida das duas fórmulas do formulário. Também é apresentada na sebenta de aulas 2–3, p. 9, diapositivo 17.

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $\vec a_E$ | m/s² | A calcular | [7] |
| $\sum_i\vec F_i$ | N | Igual a $\vec F_e$ | ✅ (6), (Z) |
| $\vec F_e$ | N | $1,8\times10^{-8}\vec e_y+3,0\times10^{-8}\vec e_z$ | Parcela elétrica de [6] |
| $q$ | C | $6,0\times10^{-9}$ | [1] |
| $\vec E$ | N/C | $3\vec e_y+5\vec e_z$ | ✅ (3) |
| $m$ | kg | $4,50\times10^{-7}$ | [2] |
| $i$ | — | Índice das forças | Só a elétrica |

**3. Substituição:**

$$\vec a_E=\frac{(1,8\times10^{-8}\vec e_y+3,0\times10^{-8}\vec e_z)\,\mathrm N}{4,50\times10^{-7}\,\mathrm{kg}}$$

**4. Cálculos por componente:**

$$a_{E,y}=\frac{1,8}{4,50}\times10^{-8-(-7)}=0,4\times10^{-1}=0,040\,\mathrm{m/s^2}$$

$$a_{E,z}=\frac{3,0}{4,50}\times10^{-1}=0,066666666\ldots\,\mathrm{m/s^2}$$

**5. Resultado [7] — resposta final b):**

$$\boxed{\vec a_E\simeq(0,040\vec e_y+0,067\vec e_z)\,\mathrm{m/s^2}}$$

A aceleração tem a mesma orientação do campo elétrico porque $q$ e $m$ são positivos. O corpo não tem necessariamente velocidade constante. Não foi fornecida resposta oficial do professor. A seguir vamos acrescentar a gravidade e recuperar a força magnética de a).

### Alínea c) — Aceleração sob a ação dos três campos

#### 🟧 [8] Determinar a força gravítica

**1. Fórmula original — formulário p. 1:**

$$\sum_i\vec F_i=m\vec a$$

Para a contribuição gravítica isolada, a aceleração é $\vec g$. Daí se deduz $\vec F_g=m\vec g$. A constante $g=9,81\,\mathrm{m/s^2}$ vem da p. 2 do formulário.

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $\vec F_g$ | N | A calcular | [8] |
| $\sum_i\vec F_i$ | N | $\vec F_g$ na dedução isolada | Definição da contribuição |
| $\vec a$ | m/s² | $\vec g$ na dedução isolada | Definição |
| $m$ | kg | $4,50\times10^{-7}$ | [2] |
| $\vec g$ | m/s² | $+9,81\vec e_y$ | (C1), ✅ (7), (W) |
| $i$ | — | Índice | Só a gravidade na dedução |

**3. Substituição e cálculo:**

$$\vec F_g=(4,50\times10^{-7}\,\mathrm{kg})(9,81\vec e_y\,\mathrm{m/s^2})$$

$$\vec F_g=44,145\times10^{-7}\vec e_y\,\mathrm N$$

**4. Resultado [8], interpretação (W):**

$$\boxed{\vec F_g=+4,4145\times10^{-6}\vec e_y\,\mathrm N}$$

Se o sentido gravítico for $-y$ (W′), muda apenas o sinal desta força. Guardamos a precisão para o próximo passo.

#### 🟧 [9] Somar as três forças

**1. Fórmulas originais — formulário p. 1:**

$$\sum_i\vec F_i=m\vec a,\qquad \vec F_{em}=q\vec E+q\vec v\times\vec B$$

Pela condição de c), (Y), (Z), (W), o somatório inclui as forças elétrica, magnética e gravítica. Como [6] já inclui as duas primeiras, deduzimos $\vec F_{total}=\vec F_{em}+\vec F_g$. Não se soma $\vec F_e$ ou $\vec F_m$ novamente.

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $\vec F_{total}=\sum_i\vec F_i$ | N | A calcular | [9] |
| $\vec F_e$ | N | $1,8\times10^{-8}\vec e_y+3,0\times10^{-8}\vec e_z$ | Parcela de [6] |
| $\vec F_m$ | N | $-1,98\times10^{-15}\vec e_z$ | [5] |
| $\vec F_{em}$ | N | $1,8\times10^{-8}\vec e_y+2,999999802\times10^{-8}\vec e_z$ | [6] |
| $\vec F_g$ | N | $+4,4145\times10^{-6}\vec e_y$ | [8], (W) |
| $q$ | C | $6,0\times10^{-9}$ | [1], já incorporado em [6] |
| $\vec E$ | N/C | $3\vec e_y+5\vec e_z$ | ✅ (3), já incorporado |
| $\vec v$ | m/s | $0,055\vec e_y$ | [4], já incorporado |
| $\vec B$ | T | $6\times10^{-6}\vec e_x$ | [3], já incorporado |
| $m$ | kg | $4,50\times10^{-7}$ | [2], utilizado em [10] |
| $\vec a$ | m/s² | A calcular | [10] |
| $i$ | — | Índice | Três forças |

**3. Substituição:**

$$\vec F_{total}=(1,8\times10^{-8}\vec e_y+2,999999802\times10^{-8}\vec e_z)\,\mathrm N+4,4145\times10^{-6}\vec e_y\,\mathrm N$$

**4. Cálculo por componentes:**

$$F_{total,y}=1,8\times10^{-8}+4,4145\times10^{-6}=(0,018+4,4145)\times10^{-6}=4,4325\times10^{-6}\,\mathrm N$$

$$F_{total,z}=2,999999802\times10^{-8}\,\mathrm N$$

**5. Resultado [9]:**

$$\boxed{\vec F_{total}=(4,4325\times10^{-6}\vec e_y+2,999999802\times10^{-8}\vec e_z)\,\mathrm N}$$

A força gravítica é dominante em $y$. Agora dividimos pela massa para obter a aceleração.

#### 🟧 [10] Calcular a aceleração total

**1. Fórmula original — formulário p. 1:**

$$\sum_i\vec F_i=m\vec a$$

Como $m\ne0$, isolamos $\vec a_{total}=\vec F_{total}/m$. Justificação: ✅ (2), (7), (Y), (Z), (W).

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $\vec a_{total}$ | m/s² | A calcular | [10] |
| $\sum_i\vec F_i$ | N | $4,4325\times10^{-6}\vec e_y+2,999999802\times10^{-8}\vec e_z$ | [9] |
| $m$ | kg | $4,50\times10^{-7}$ | [2] |
| $i$ | — | Índice | Três forças |

**3. Substituição:**

$$\vec a_{total}=\frac{(4,4325\times10^{-6}\vec e_y+2,999999802\times10^{-8}\vec e_z)\,\mathrm N}{4,50\times10^{-7}\,\mathrm{kg}}$$

**4. Cálculos:**

$$a_{total,y}=\frac{4,4325}{4,50}\times10^{-6-(-7)}=9,85\,\mathrm{m/s^2}$$

$$a_{total,z}=\frac{2,999999802}{4,50}\times10^{-8-(-7)}=0,066666662266\ldots\,\mathrm{m/s^2}$$

**5. Resultado [10] — resposta final c), interpretação literal:**

$$\boxed{\vec a_{total}\simeq(9,85\vec e_y+0,067\vec e_z)\,\mathrm{m/s^2}}$$

**Alternativa se a gravidade apontar para $-y$ (W′):** repetimos a mesma segunda lei, com $\vec F_g=-4,4145\times10^{-6}\vec e_y\,\mathrm N$ [8] e $\vec F_{em}$ [6] inalterada. A componente $y$ da força total [9] passa a ser:

$$F_{total,y}=1,8\times10^{-8}-4,4145\times10^{-6}=-4,3965\times10^{-6}\,\mathrm N$$

Dividindo pela massa [2], $a_{total,y}=-4,3965\times10^{-6}/(4,50\times10^{-7})=-9,77\,\mathrm{m/s^2}$. A componente $z$ mantém-se.

$$\boxed{\vec a_{total}\simeq(-9,77\vec e_y+0,067\vec e_z)\,\mathrm{m/s^2}\quad\text{se }\vec g=-g\vec e_y}$$

A primeira resposta corresponde à leitura literal do versor escrito; a segunda é condicional. Não existe um referencial vertical desenhado no enunciado nem solução oficial para esclarecer a intenção do professor. Ambas são avaliações instantâneas para a velocidade dada em a).

## 7. Verificação e interpretação

### 7.1. Unidades

| Grandeza | Verificação dimensional | Resultado |
|---|---|---|
| Força elétrica | $\mathrm{C\,N/C}$ | N |
| Força magnética | $\mathrm{C\,(m/s)\,T}$, com $1\,\mathrm T=1\,\mathrm{N/(A\,m)}$ e $1\,\mathrm A=1\,\mathrm{C/s}$ | N |
| Força gravítica | $\mathrm{kg\,m/s^2}$ | N |
| Aceleração | $\mathrm{N/kg}$ | m/s² |

### 7.2. Sentidos, ordens de grandeza e confirmação independente

A força magnética aponta para $-z$ (produto $+y\times+x=-z$). A força elétrica aponta para o quadrante positivo do plano $yz$. O campo magnético não contribui em $y$ nem em $x$ neste instante. A contribuição magnética é cerca de sete ordens de grandeza inferior à componente elétrica em $z$: $1,98\times10^{-15}/(3,0\times10^{-8})=6,6\times10^{-8}$. É correto que os valores arredondados de a) pareçam iguais aos da força elétrica, mas é incorreto eliminar a parcela magnética antes de a calcular.

A partir de Newton e da força de Lorentz (ambas p. 1), dividindo a soma por $m$ e usando a dedução $\vec F_g=m\vec g$, obtemos, como verificação:

$$\vec a_{total}=\frac{q}{m}\vec E+\frac{q}{m}(\vec v\times\vec B)+\vec g$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\vec a_{total}$ | A confirmar, m/s² | [10] |
| $q$ | $6,0\times10^{-9}$ C | [1] |
| $m$ | $4,50\times10^{-7}$ kg | [2] |
| $\vec E$ | $(3\vec e_y+5\vec e_z)$ N/C | ✅ (3) |
| $\vec v$ | $0,055\vec e_y$ m/s | [4] |
| $\vec B$ | $6\times10^{-6}\vec e_x$ T | [3] |
| $\vec g$ | $\pm9,81\vec e_y$ m/s² | (C1), (W)/(W′) |

$$\frac{q}{m}=\frac{6,0\times10^{-9}}{4,50\times10^{-7}}=0,013333333\ldots\,\mathrm{C/kg}$$

$$\vec a_{total}=(0,040\vec e_y+0,066666666\ldots\vec e_z)-4,4\times10^{-9}\vec e_z\pm9,81\vec e_y\quad(\mathrm{m/s^2})$$

Confirma-se $a_y=9,85$ ou $-9,77$ e $a_z=0,066666662266\ldots\,\mathrm{m/s^2}$. O módulo de aceleração gravítica é muito superior ao das contribuições eletromagnéticas. Não se deve concluir que a aceleração futura mantém este valor: a velocidade pode variar e com ela a força magnética.

### 7.3. Precisão dos resultados

Conservaram-se os valores intermédios para mostrar o efeito magnético. Os dígitos adicionais não são precisão experimental. O campo magnético e a carga têm poucos algarismos significativos; os resultados finais foram apresentados arredondados, conservando $9,85$ e $-9,77$ para evidenciar a correção elétrica de $0,040\,\mathrm{m/s^2}$ ao valor de $g$ do formulário.

## 8. Resumo para o exame

| Matéria? (excertos) | Fórmulas? (justificação) | Hipóteses? |
|---|---|---|
| «carga», «velocidade», «campo magnético» | $\vec F_m=q\vec v\times\vec B$ — carga em movimento | Referencial destro e instante dado (X), (Y) |
| «campo elétrico», «campo magnético» | $\vec F_{em}=q\vec E+q\vec v\times\vec B$ — soma vetorial | Gravidade desprezada em a) |
| «só sob a ação do campo elétrico» | $\vec F=q\vec E$ e $\sum_i\vec F_i=m\vec a$ — deduzir $\vec a_E$ | Campo magnético nulo/excluído e gravidade desprezada em b) |
| «três campos», «gravidade segundo $\vec e_y$» | Newton e Lorentz; deduzir $\vec F_g=m\vec g$ | (Y), (Z), (W) ou (W′) |

### Respostas por alínea

| Alínea | Resposta vetorial | Observação |
|---|---|---|
| a) [6] | $(1,8\times10^{-8}\vec e_y+3,0\times10^{-8}\vec e_z)\,\mathrm N$ (aprox.) | Parcela magnética negativa em $z$, preservada na conta detalhada. |
| b) [7] | $(0,040\vec e_y+0,067\vec e_z)\,\mathrm{m/s^2}$ | Só campo elétrico. |
| c) [10] | $(9,85\vec e_y+0,067\vec e_z)\,\mathrm{m/s^2}$ | Se $\vec g=+g\vec e_y$; leitura literal. |
| c) alternativa | $(-9,77\vec e_y+0,067\vec e_z)\,\mathrm{m/s^2}$ | Se $\vec g=-g\vec e_y$. |

**O que memorizar?** Converter primeiro as unidades (nano, mili, mg→kg). Ler sempre o prefixo que acompanha a potência de dez. Manter a ordem $\vec v\times\vec B$ e o sinal da carga. Somar forças por componentes, nunca diretamente os seus módulos. Distinguir força eletromagnética de força total. Aplicar Newton depois de decidir quais as forças que atuam e identificar o sentido de cada uma. Não assumir que o sentido da gravidade é sempre negativo: depende do referencial.

## 9. Visualização no VS Code

Extrair o ZIP para uma pasta, mantendo `Epoca_Especial_2025_P3_Resolucao.md` e `Esquema_Especial_2025_P3.png` lado a lado. Abrir o Markdown e pressionar `Ctrl + Shift + V`. A versão JPEG é alternativa para visualizar a figura. As equações usam delimitadores LaTeX `$...$` e `$$...$$`. A pré-visualização depende das configurações de suporte matemático do VS Code.
