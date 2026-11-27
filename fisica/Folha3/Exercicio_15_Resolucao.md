![alt text](image-3.png)
![alt text](image-2.png)

O desenho representa a posição de entrada **A**, o centro geométrico **O** e o alvo **P**. A trajetória é um quarto de circunferência, no plano $xy$. A distância $d$ é a corda $AP$ (segmento reto entre os pontos), não o raio nem o comprimento do arco. A zona roxa indica a região onde passa a existir também campo elétrico. A seta tracejada no alvo antecipa apenas a tangente geométrica a demonstrar no passo [4]. Os sentidos desconhecidos das forças e do campo magnético serão determinados na resolução.

Convenção da figura: $+x$ para a direita, $+y$ para cima e $+z$ para fora da folha ($\odot$). O símbolo $\otimes$ indica um vetor que entra na folha. Os vetores unitários $\vec e_x,\vec e_y,\vec e_z$ indicam os sentidos positivos desses eixos.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «uma partícula de massa 2,0×10⁻¹² kg» | ✅ (1) $m=2,0\times10^{-12}\,\mathrm{kg}$ | A massa intervém na força centrípeta e na segunda lei de Newton. |
| «com carga positiva de 4,4×10⁻⁶ C» | ✅ (2) $q=+4,4\times10^{-6}\,\mathrm C$ | Permite usar a força magnética e elétrica. O sinal positivo mantém o sentido do produto vetorial e do campo elétrico, respetivamente. |
| «depois de descrever ¼ de círculo» | ✅ (3) Ângulo ao centro $90^\circ=\pi/2\,\mathrm{rad}$; trajetória circular | Justifica a força centrípeta e a relação geométrica de Pitágoras entre os raios e a corda. |
| «a uma distância, d = 3 mm, do ponto de entrada» | ✅ (4) $d=3\,\mathrm{mm}$ | Esta distância é a hipotenusa do triângulo retângulo formado pelos dois raios, como mostra a figura. O raio ainda está por calcular. |
| «tal como representado na figura» | ✅ (5) $\vec v_A$ segundo $+x$; arco no plano $xy$, curvando para baixo e para a direita; $+z$ sai da folha | Permite deduzir os sentidos da velocidade no alvo e da força centrípeta. A direção do campo é obtida pelo produto vetorial, não por mera leitura da figura. |
| «Despreze o efeito da gravidade.» | ✅ (6) Peso desprezado, $\vec F_g\approx\vec 0\,\mathrm N$ | Não incluir a força gravítica no somatório das forças. |
| «assumindo que a velocidade da partícula é 2,0×10⁶ m/s» | ✅ (7) $v_A=2,0\times10^6\,\mathrm{m/s}$ | Permite calcular as forças centrípeta e magnética e deduzir o campo necessário. |
| «existe também um campo elétrico constante, $\vec E=-3\times10^8\vec e_y$ V/m» | ✅ (8) $\vec E=-3\times10^8\vec e_y\,\mathrm{V/m}$, dirigido para baixo | A palavra «também» indica coexistência dos campos; usar a força de Lorentz. |
| «no momento em que entra nesta zona do espaço» | ✅ (9) Instante de entrada na segunda região | Usar a velocidade tangente no alvo, antes de o campo elétrico ter tempo de alterar o seu valor. |
| «Determine a intensidade do campo magnético, a sua direção e o seu sentido» | 🟧 [3] $\vec B=$ a calcular | Alínea a): igualar os módulos das forças magnética e centrípeta no modelo indicado. |
| «Qual a força aplicada à partícula» | 🟧 [7] $\vec F_{em}=$ a calcular | Alínea b): somar vetorialmente as forças elétrica e magnética. |
| «Determine a aceleração [...] nesse mesmo momento.» | 🟧 [8] $\vec a=$ a calcular | Alínea c): usar a segunda lei de Newton com a força obtida em b). |

**Conceitos a distinguir:** campo magnético é uma grandeza vetorial que descreve a influência magnética num ponto; força magnética é a força sobre a carga em movimento nesse campo; força centrípeta é o nome da resultante radial dirigida para o centro de uma trajetória circular, não uma força adicional.

**Fontes da matéria:** `aula_6_7.pdf`, página 2 do PDF, diapositivos 6–8 (força magnética, produto vetorial, regra da mão direita e conservação do módulo da velocidade); página 3, diapositivo 11 (força de Lorentz). A força elétrica é abordada em `2_3_aulas_cargas_campos_potencial.pdf`, páginas 7 e 9, diapositivos 14 e 17. A equação centrípeta e a segunda lei de Newton estão no `Formulário.pdf`, página 1. Usam-se apenas as expressões físicas desse formulário; as restantes relações serão deduzidas ou identificadas como matemática/conversões.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Campo magnético uniforme e perpendicular ao plano $xy$ durante o quarto de círculo, mantendo-se no instante de entrada na segunda zona. | Trajetória circular e pedido de um único campo; a expressão «existe também» indica que o campo magnético continua. | Determinar um único $\vec B$ e reutilizá-lo na alínea b). |
| (Y) | Na primeira região, só atua a força magnética; na segunda, só as forças elétrica e magnética. | O campo elétrico só é introduzido na segunda zona, e a gravidade é desprezada expressamente em ✅ (6). | Igualar força magnética e centrípeta; depois aplicar a força de Lorentz e Newton. |
| (Z) | O alvo é um ponto de passagem, sem choque nem impulso; os campos têm valores finitos à entrada da segunda região. | O enunciado diz que a partícula entra nessa zona depois de atingir o alvo. | Usar a velocidade de chegada como velocidade inicial da segunda região. |

O campo uniforme, normal ao plano, é o modelo habitual pretendido. Sem a hipótese de um único campo uniforme (ou a imposição de perpendicularidade), poderiam existir campos espacialmente variáveis com componentes paralelas à velocidade que não contribuiriam para a força magnética. Não é possível determinar a trajetória posterior apenas com a aceleração instantânea. A massa e a carga são dados da partícula: não se trata necessariamente de um protão. Não precisamos da carga elementar, da permeabilidade do vácuo nem de uma corrente elétrica.

## 4. Fórmulas do formulário, unidades SI e tabelas de aplicação

### 4.1. Força centrípeta — Formulário.pdf, p. 1

Expressão original:

$$F_c=m\frac{v^2}{R}$$

**Justificação:** ✅ (1), ✅ (3), ✅ (7). Existe movimento circular com raio $R$, a determinar pela geometria. A força centrípeta é o módulo da resultante radial. No modelo (X), (Y), essa resultante é a força magnética.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_c$ | Intensidade da força centrípeta | N |
| $m$ | Massa | kg |
| $v$ | Módulo da velocidade | m/s |
| $R$ | Raio da trajetória | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $F_c$ | N | N | A calcular algebricamente; igual a $F_m$ em a) |
| $m$ | kg | kg | $2,0\times10^{-12}$ ✅ (1) |
| $v$ | m/s | m/s | $2,0\times10^6$ ✅ (7) |
| $R$ | m | m | A calcular 🟧 [2] |

### 4.2. Força magnética — Formulário.pdf, p. 1

Expressão original:

$$\vec F_m=q\vec v\times\vec B$$

**Justificação:** ✅ (2), ✅ (5), ✅ (7), pedido de campo em a) e de força em b); hipóteses (X), (Y). A partícula carregada move-se num campo magnético. O símbolo $\times$ significa produto vetorial. Por definição matemática do módulo desse produto, conforme `aula_6_7.pdf`, p. 2, diapositivo 7:

$$F_m=|q|vB\sin\theta$$

$\theta$ é o ângulo entre a velocidade e o campo magnético, e não o ângulo percorrido pela partícula. São ambos $90^\circ$ neste problema, mas por razões distintas: a primeira grandeza decorre da perpendicularidade ao plano; a segunda do quarto de círculo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$ | Força magnética | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |
| $\theta$ | Ângulo entre $\vec v$ e $\vec B$ | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_m$ | N | N | A calcular 🟧 [5] no alvo |
| $q$ | C | C | $+4,4\times10^{-6}$ ✅ (2) |
| $\vec v$ | m/s | m/s | Módulo $2,0\times10^6$ ✅ (7); direção no alvo a determinar [4] |
| $\vec B$ | T | T | A calcular 🟧 [3] |
| $\theta$ | rad | graus | $90^\circ=\pi/2\,\mathrm{rad}$, por (X) e ✅ (5) |

### 4.3. Força elétrica — Formulário.pdf, p. 1

Expressão original:

$$\vec F=q\vec E$$

Aqui designamos esta força por $\vec F_e$ para a distinguir da força resultante.

**Justificação:** ✅ (2), ✅ (8) e ✅ (9). Hipóteses (Y), (Z). Na segunda região existe um campo elétrico que exerce uma força sobre a carga positiva. Consulte também `2_3_aulas_cargas_campos_potencial.pdf`, p. 9, diapositivo 17.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C = V/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_e$ | N | N | A calcular 🟧 [6] |
| $q$ | C | C | $+4,4\times10^{-6}$ ✅ (2) |
| $\vec E$ | N/C | V/m (equivalente) | $-3\times10^8\vec e_y$ ✅ (8) |

### 4.4. Força eletromagnética (Lorentz) — Formulário.pdf, p. 1

Expressão original:

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

**Justificação:** ✅ (2), ✅ (7), ✅ (8), ✅ (9), hipóteses (X), (Y), (Z). Há dois campos na segunda zona. A força resultante é a soma **vetorial**, não a soma dos módulos. Ver `aula_6_7.pdf`, p. 3, diapositivo 11.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{em}$ | Força eletromagnética resultante | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_{em}$ | N | N | A calcular 🟧 [7] |
| $q$ | C | C | $+4,4\times10^{-6}$ ✅ (2) |
| $\vec E$ | N/C | V/m | $-3\times10^8\vec e_y$ ✅ (8) |
| $\vec v$ | m/s | m/s | A determinar no alvo 🟧 [4] |
| $\vec B$ | T | T | A calcular 🟧 [3] |

### 4.5. Segunda lei de Newton — Formulário.pdf, p. 1

Expressão original:

$$\sum_i\vec F_i=m\vec a$$

**Justificação:** ✅ (1), ✅ (6), ✅ (9) e pedido da aceleração em c). Hipóteses (X), (Y), (Z). A aceleração tem a direção e o sentido da força resultante, dado que a massa é positiva.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força aplicada | N |
| $\sum_i\vec F_i$ | Força resultante | N |
| $m$ | Massa da partícula | kg |
| $\vec a$ | Aceleração | m/s² |
| $i$ | Índice de cada força | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_i$ | N | N | A calcular [5] e [6] |
| $\sum_i\vec F_i$ | N | N | A calcular [7] |
| $m$ | kg | kg | $2,0\times10^{-12}$ ✅ (1) |
| $\vec a$ | m/s² | m/s² | A calcular 🟧 [8] |
| $i$ | — | — | Forças magnética e elétrica (Y) |

## 5. Unidades, incógnitas e tabelas por objeto/região

A sequência de cálculo é **[1] → [2] → [3] (a) → [4] → [5] → [6] → [7] (b) → [8] (c)**. Todos os resultados derivados permanecem «a calcular» até à respetiva conta.

### 5.1. Partícula

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Massa | $m$ | ✅ (1) | Já em SI | $2,0\times10^{-12}\,\mathrm{kg}$ |
| Carga | $q$ | ✅ (2) | Já em SI; conservar sinal | $+4,4\times10^{-6}\,\mathrm C$ |
| Velocidade inicial | $\vec v_A$ | ✅ (5), (7) | Leitura da figura | $+2,0\times10^6\vec e_x\,\mathrm{m/s}$ |
| Velocidade no alvo | $\vec v_P$ | 🟧 [4] | Tangente e conservação do módulo | A calcular |

### 5.2. Trajetória entre A e P

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Corda | $d$ | ✅ (4), 3 mm | Converter para m | A calcular [1] |
| Ângulo ao centro | $\angle AOP$ | ✅ (3) | $90^\circ=\pi/2$ rad | $\pi/2\,\mathrm{rad}$ |
| Raio | $R$ | 🟧 [2] | Pitágoras | A calcular |

### 5.3. Primeira região (campo magnético)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Campo magnético | $\vec B$ | 🟧 [3] | Igualar módulos de $\vec F_m$ e resultante centrípeta; determinar sentido | A calcular |
| Campo elétrico | $\vec E_A$ | Hipótese (Y) | Ausente no modelo | $\vec 0\,\mathrm{N/C}$ |
| Ângulo entre velocidade e campo | $\theta$ | (X), ✅ (5) | Perpendicularidade | $90^\circ$ |

### 5.4. Segunda região (entrada no alvo)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Campo magnético | $\vec B$ | [3], hipótese (X) | Reutilizar | A calcular em a) |
| Campo elétrico | $\vec E$ | ✅ (8) | V/m equivale a N/C | $-3\times10^8\vec e_y\,\mathrm{N/C}$ |
| Força magnética | $\vec F_m$ | 🟧 [5] | Produto vetorial | A calcular |
| Força elétrica | $\vec F_e$ | 🟧 [6] | Multiplicar carga e campo | A calcular |
| Força resultante | $\vec F_{em}$ | 🟧 [7] | Soma vetorial | A calcular |
| Aceleração | $\vec a$ | 🟧 [8] | Dividir a resultante pela massa | A calcular |

---

## 6. Resolução passo a passo

# Alínea a) Campo magnético necessário para atingir o alvo

### 🟧 [1] Converter a distância para metros

**Objetivo:** obter a distância $d$ em SI, antes de determinar o raio.

**Relação de conversão (não é uma fórmula física):**

$$1\,\mathrm{mm}=10^{-3}\,\mathrm m$$

Fonte: `1_aula inicial.pdf`, p. 10, diapositivo 19, tabela de prefixos.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $d$ original | mm | 3 ✅ (4) |
| $d$ convertido | m | A calcular [1] |

**Substituição e cálculo:**

$$d=3\,\mathrm{mm}\times\frac{10^{-3}\,\mathrm m}{1\,\mathrm{mm}}=3\times10^{-3}\,\mathrm m$$

**Resultado [1]:** $\boxed{d=0,003\,\mathrm m}$.

**Próximo passo:** obter o raio, porque é o raio, e não a corda, que entra na fórmula da força centrípeta.

### 🟧 [2] Calcular o raio da trajetória circular

**Objetivo:** determinar a distância entre o centro da circunferência e a partícula.

**Relação geométrica (teorema de Pitágoras):**

$$AP^2=OA^2+OP^2$$

O triângulo $AOP$ é retângulo em O, pois os raios delimitam um quarto de círculo (✅ (3)). Como $OA=OP=R$ e $AP=d$:

$$d^2=R^2+R^2=2R^2$$

$$R^2=\frac{d^2}{2}\quad\Longrightarrow\quad R=\frac{d}{\sqrt2}$$

Escolhemos a raiz positiva porque o raio é uma distância.

| Símbolo | Significado | Unidade | Valor e origem |
|---|---|---|---|
| $AP=d$ | Corda | m | $3\times10^{-3}$ [1] |
| $OA=OP=R$ | Dois raios iguais | m | A calcular [2] |
| $2$ | Número de raios ao quadrado somados | — | Geometria |

**Substituição e cálculo:**

$$R=\frac{3\times10^{-3}\,\mathrm m}{\sqrt2}$$

$$R=2,12132034356\times10^{-3}\,\mathrm m$$

**Resultado [2]:**

$$\boxed{R\approx2,12132\,\mathrm{mm}=2,12132\times10^{-3}\,\mathrm m}$$

Conservamos a expressão $3\times10^{-3}/\sqrt2$ nos cálculos seguintes. Repare que $R<d$: a hipotenusa é maior do que cada cateto. Não se deve usar $R=3\,\mathrm{mm}$ nem $d=\pi R/2$, porque $d$ não é o comprimento do arco.

**Próximo passo:** deduzir o campo magnético necessário para produzir a curvatura.

### 🟧 [3] Determinar a intensidade, direção e sentido do campo magnético

**Objetivo:** encontrar um campo magnético que faça a partícula descrever a trajetória circular pretendida.

#### 3.1. Fórmulas originais — Formulário.pdf, p. 1

$$F_c=m\frac{v^2}{R}$$

$$\vec F_m=q\vec v\times\vec B$$

As fórmulas são justificadas por ✅ (1), (2), (3), (5), (7) e pelas hipóteses (X), (Y). A definição matemática do produto vetorial fornece:

$$F_m=|q|vB\sin\theta$$

Como o campo é perpendicular ao plano da trajetória (X), $\theta=90^\circ$ e $\sin90^\circ=1$.

Na primeira região, a única força considerada é a magnética. Esta é perpendicular à velocidade (`aula_6_7.pdf`, p. 2, diapositivos 6–8) e, no movimento circular, aponta para o centro. Por isso, **a força magnética desempenha o papel de força centrípeta**, não se soma a uma outra força chamada centrípeta.

$$F_m=F_c$$

$$|q|vB\sin\theta=m\frac{v^2}{R}$$

$$|q|vB=m\frac{v^2}{R}$$

Dividindo ambos os membros por $|q|v$ (não nulo):

$$B=\frac{mv^2}{R|q|v}=\frac{mv}{R|q|}$$

Esta última relação foi **deduzida** das duas fórmulas originais; não é uma fórmula física adicional.

#### 3.2. Valores e respetivas origens

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $B$ | T | A calcular [3] |
| $m$ | kg | $2,0\times10^{-12}$ ✅ (1) |
| $q=|q|$ | C | $+4,4\times10^{-6}$ ✅ (2) |
| $v$ | m/s | $2,0\times10^6$ ✅ (7); um fator $v$ cancela-se |
| $R$ | m | $3\times10^{-3}/\sqrt2$ [2] |
| $\theta$ | graus | $90^\circ$, hipótese (X) |
| $F_c,F_m$ | N | Iguais em módulo no modelo (Y); eliminados algebricamente |

#### 3.3. Substituição e cálculos

$$B=\frac{(2,0\times10^{-12}\,\mathrm{kg})(2,0\times10^6\,\mathrm{m/s})}{(4,4\times10^{-6}\,\mathrm C)(3\times10^{-3}/\sqrt2\,\mathrm m)}$$

Numerador:

$$2,0\times2,0\times10^{-12+6}=4,0\times10^{-6}$$

Denominador:

$$4,4\times\frac{3}{\sqrt2}\times10^{-6-3}=9,33380951166\times10^{-9}$$

Quociente:

$$B=\frac{4,0}{9,33380951166}\times10^{-6-(-9)}\,\mathrm T$$

$$B=428,549564355\,\mathrm T$$

#### 3.4. Determinar a direção e o sentido de $\vec B$

Na entrada A, a velocidade aponta para a direita ($+x$), mas o centro O está abaixo da partícula ($-y$). Para curvar a trajetória na direção desejada, a força magnética deve apontar **para baixo no ponto A**. Isso é uma exigência da geometria, não uma hipótese sobre o sinal.

A força magnética é dada por $q\vec v\times\vec B$. Como $q>0$, o sentido da força é o próprio sentido do produto vetorial.

Na base destra da figura, as relações matemáticas do produto vetorial são:

$$\vec e_x\times\vec e_y=\vec e_z,\qquad \vec e_y\times\vec e_z=\vec e_x,\qquad \vec e_z\times\vec e_x=\vec e_y$$

Trocar a ordem dos vetores inverte o sinal. Assim:

$$\vec e_x\times\vec e_z=-\vec e_y$$

Testamos o sentido $+z$:

$$\vec F_{m,A}=q(v\vec e_x)\times(B\vec e_z)=-qvB\vec e_y$$

O resultado aponta para baixo, precisamente para O. Se escolhêssemos $-z$, a força apontaria para cima e a trajetória curvaria no sentido errado.

**Regra da mão direita (sebenta, p. 2, diapositivo 7):** indicador para $+x$ (velocidade); médio para fora da folha ($+z$); polegar para baixo ($-y$). Para uma carga positiva não se inverte o resultado.

**Resultado final [3] — alínea a):**

$$\boxed{\vec B=+428,55\,\vec e_z\,\mathrm T}$$

- Intensidade: $428,55\,\mathrm T$ (valor conservado: $428,549564355\ldots$ T).
- Direção: eixo $zz$, perpendicular ao plano $xy$.
- Sentido: positivo, para fora da folha ($\odot$).
- Comparação: coincide com a resposta do professor, $428,55\,\vec e_z\,\mathrm T$.

**Próximo passo:** descobrir a velocidade no alvo. Apesar de o seu módulo se conservar, a direção muda ao longo do arco.

---

# Alínea b) Força aplicada à partícula na entrada da segunda zona

### 🟧 [4] Determinar a velocidade no alvo P

**Objetivo:** obter o vetor velocidade correto no instante de entrada na zona elétrica. Não podemos reutilizar diretamente $\vec v_A$ porque a partícula mudou de direção.

**Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

A força magnética é perpendicular à velocidade. A sebenta `aula_6_7.pdf`, p. 2, diapositivo 8, explica que ela altera a direção da velocidade, mas não o seu módulo. Esta propriedade, expressamente indicada na sebenta, permite concluir que, na primeira região, o módulo da velocidade se mantém constante, sem recorrer a uma fórmula física adicional.

$$v_P=v_A$$

A direção é obtida **geometricamente**: a velocidade é tangente à trajetória. No alvo P, o raio $OP$ aponta para a direita; a tangente é vertical. O movimento percorre o arco de A para P, no sentido horário: a velocidade no alvo aponta para baixo, $-y$. A hipótese (Z) permite usar esta velocidade no instante imediatamente após a entrada na região elétrica.

| Símbolo | Significado | Unidade | Valor e origem |
|---|---|---|---|
| $\vec v_A$ | Velocidade na entrada | m/s | $+2,0\times10^6\vec e_x$ ✅ (5), (7) |
| $v_P$ | Módulo no alvo | m/s | A determinar [4] |
| $\vec v_P$ | Velocidade no alvo | m/s | A determinar [4] |
| $\vec F_m$ | Força magnética | N | Perpendicular a $\vec v$, por produto vetorial |
| $q$ | Carga | C | $+4,4\times10^{-6}$ ✅ (2) |
| $\vec B$ | Campo magnético | T | $+428,549564355\ldots\vec e_z$ [3] |

**Substituição e resultado [4]:**

$$v_P=v_A=2,0\times10^6\,\mathrm{m/s}$$

$$\boxed{\vec v_P=-2,0\times10^6\vec e_y\,\mathrm{m/s}}$$

O sinal negativo indica movimento para baixo, e não velocidade de módulo negativo.

**Próximo passo:** utilizar esta velocidade e o campo [3] para calcular a força magnética no alvo.

### 🟧 [5] Calcular a força magnética no alvo

**Objetivo:** obter a primeira parcela da força de Lorentz.

**Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_m$ | N | A calcular [5] |
| $q$ | C | $+4,4\times10^{-6}$ ✅ (2) |
| $\vec v=\vec v_P$ | m/s | $-2,0\times10^6\vec e_y$ [4] |
| $\vec B$ | T | $+428,549564355\ldots\vec e_z$ [3], (X) |

**Substituição vetorial:**

$$\vec F_m=(4,4\times10^{-6}\,\mathrm C)\left[(-2,0\times10^6\vec e_y\,\mathrm{m/s})\times(428,549564355\ldots\vec e_z\,\mathrm T)\right]$$

**Cálculo do sentido:**

$$(-\vec e_y)\times\vec e_z=-\vec e_x$$

**Cálculo da intensidade:**

$$F_m=4,4\times2,0\times428,549564355\ldots\times10^{-6+6}\,\mathrm N$$

$$F_m=8,8\times428,549564355\ldots=3771,23616633\ldots\,\mathrm N$$

**Resultado [5]:**

$$\boxed{\vec F_m=-3771,23616633\ldots\vec e_x\,\mathrm N}$$

A força aponta para a esquerda, na direção do centro O. Esta é a confirmação geométrica independente do produto vetorial. Usando a regra da mão direita: indicador para baixo, médio para fora da folha, polegar para a esquerda.

**Próximo passo:** calcular a segunda parcela da força de Lorentz, a força elétrica.

### 🟧 [6] Calcular a força elétrica no alvo

**Objetivo:** obter a força exercida pelo novo campo elétrico.

**Fórmula original — Formulário.pdf, p. 1:**

$$\vec F=q\vec E\quad\Longrightarrow\quad\vec F_e=q\vec E$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_e$ | N | A calcular [6] |
| $q$ | C | $+4,4\times10^{-6}$ ✅ (2) |
| $\vec E$ | N/C = V/m | $-3\times10^8\vec e_y$ ✅ (8) |

**Substituição e cálculos:**

$$\vec F_e=(+4,4\times10^{-6}\,\mathrm C)(-3\times10^8\vec e_y\,\mathrm{N/C})$$

$$\vec F_e=-4,4\times3\times10^{-6+8}\vec e_y\,\mathrm N$$

$$\vec F_e=-13,2\times10^2\vec e_y\,\mathrm N$$

**Resultado [6]:**

$$\boxed{\vec F_e=-1320\vec e_y\,\mathrm N}$$

Como a carga é positiva, a força elétrica tem a mesma direção e o mesmo sentido do campo: para baixo. Neste instante está também no sentido da velocidade; depois da entrada, pode aumentar o módulo da velocidade. O campo magnético, sozinho, não o faria.

**Próximo passo:** somar as forças como vetores perpendiculares, e não os seus módulos.

### 🟧 [7] Determinar a força eletromagnética resultante

**Objetivo:** determinar a força total instantânea na segunda região.

**Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

Substituindo as próprias definições de força elétrica e magnética do formulário:

$$\vec F_{em}=\vec F_e+\vec F_m$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_{em}$ | N | A calcular [7] |
| $q$ | C | $+4,4\times10^{-6}$ ✅ (2); já incorporado nas parcelas |
| $\vec E$ | N/C | $-3\times10^8\vec e_y$ ✅ (8); incorporado em [6] |
| $\vec v$ | m/s | $-2,0\times10^6\vec e_y$ [4]; incorporado em [5] |
| $\vec B$ | T | $+428,549564355\ldots\vec e_z$ [3]; incorporado em [5] |
| $\vec F_m$ | N | $-3771,23616633\ldots\vec e_x$ [5] |
| $\vec F_e$ | N | $-1320\vec e_y$ [6] |

**Substituição:**

$$\vec F_{em}=-1320\vec e_y\,\mathrm N-3771,23616633\ldots\vec e_x\,\mathrm N$$

**Cálculo por componentes:**

| Componente | Força magnética (N) | Força elétrica (N) | Resultante (N) |
|---|---:|---:|---:|
| $x$ | −3771,23616633… | 0 | −3771,23616633… |
| $y$ | 0 | −1320 | −1320 |
| $z$ | 0 | 0 | 0 |

Se quisermos também a intensidade, aplicamos Pitágoras às componentes ortogonais (relação matemática):

$$|\vec F_{em}|=\sqrt{F_x^2+F_y^2+F_z^2}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $|\vec F_{em}|$ | N | A calcular [7] |
| $F_x$ | N | $-3771,23616633\ldots$, soma anterior |
| $F_y$ | N | $-1320$, soma anterior |
| $F_z$ | N | $0$, soma anterior |

$$|\vec F_{em}|=\sqrt{(-3771,23616633\ldots\,\mathrm N)^2+(-1320\,\mathrm N)^2+0^2}=3995,57533057\ldots\,\mathrm N$$

**Resultado final [7] — alínea b):**

$$\boxed{\vec F_{em}=(-3771,24\vec e_x-1320\vec e_y)\,\mathrm N}$$

$$\boxed{|\vec F_{em}|\approx3995,58\,\mathrm N}$$

- Direção: oblíqua no plano $xy$.
- Sentido: para a esquerda e para baixo (terceiro quadrante relativamente à partícula).
- Comparação: coincide com o professor, que apresenta $(-1320\vec e_y-3771,24\vec e_x)\,\mathrm N$. A ordem dos termos de uma soma não altera o vetor.

**Próximo passo:** dividir a força resultante pela massa, utilizando Newton.

---

# Alínea c) Aceleração no mesmo instante

### 🟧 [8] Determinar o vetor aceleração e a sua intensidade

**Objetivo:** encontrar a aceleração instantânea da partícula ao entrar na segunda região.

**Fórmula original — Formulário.pdf, p. 1:**

$$\sum_i\vec F_i=m\vec a$$

A gravidade foi desprezada ✅ (6) e, pela hipótese (Y), só atuam as forças elétrica e magnética. Assim:

$$\sum_i\vec F_i=\vec F_{em}$$

$$\vec F_{em}=m\vec a\quad\Longrightarrow\quad\vec a=\frac{\vec F_{em}}{m}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec a$ | m/s² | A calcular [8] |
| $m$ | kg | $2,0\times10^{-12}$ ✅ (1) |
| $\sum_i\vec F_i$ | N | $\vec F_{em}$ [7] |
| $\vec F_i$ | N | $\vec F_m$ [5], $\vec F_e$ [6] |
| $i$ | — | Índice das duas forças consideradas (Y) |

**Substituição vetorial:**

$$\vec a=\frac{(-3771,23616633\ldots\vec e_x-1320\vec e_y)\,\mathrm N}{2,0\times10^{-12}\,\mathrm{kg}}$$

**Cálculo das componentes:**

$$a_x=\frac{-3771,23616633\ldots}{2,0\times10^{-12}}=-1,88561808316\ldots\times10^{15}\,\mathrm{m/s^2}$$

$$a_y=\frac{-1320}{2,0\times10^{-12}}=-6,6\times10^{14}\,\mathrm{m/s^2}$$

$$a_z=0\,\mathrm{m/s^2}$$

**Módulo da aceleração:** da mesma expressão de Newton, porque $m>0$, deduzimos $|\vec a|=|\vec F_{em}|/m$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $|\vec a|$ | m/s² | A calcular [8] |
| $|\vec F_{em}|$ | N | $3995,57533057\ldots$ [7] |
| $m$ | kg | $2,0\times10^{-12}$ ✅ (1) |

$$|\vec a|=\frac{3995,57533057\ldots\,\mathrm N}{2,0\times10^{-12}\,\mathrm{kg}}$$

$$|\vec a|=1,99778766528\ldots\times10^{15}\,\mathrm{m/s^2}$$

**Resultado final [8] — alínea c):**

$$\boxed{\vec a\approx(-1,88562\times10^{15}\vec e_x-6,6\times10^{14}\vec e_y)\,\mathrm{m/s^2}}$$

$$\boxed{|\vec a|\approx2,00\times10^{15}\,\mathrm{m/s^2}}$$

A direção e o sentido são os mesmos da força resultante: oblíqua para baixo e para a esquerda.

**Comparação com o professor:** a resposta fornecida indica $1,99\times10^{15}\,\mathrm{m/s^2}$. O valor não arredondado obtido é $1,99778766528\ldots\times10^{15}$. O valor do professor é compatível com truncamento a três algarismos significativos, mas não com o arredondamento convencional a três algarismos, que dá $2,00\times10^{15}$. A diferença é aproximadamente 0,39%. Não alteramos os cálculos para forçar a coincidência. A dois algarismos significativos, o resultado é $2,0\times10^{15}\,\mathrm{m/s^2}$.

---

## 7. Verificação e interpretação física

### 7.1. Verificar as unidades

| Grandeza | Operação dimensional | Unidade final |
|---|---|---|
| Raio [2] | m dividido por número adimensional | m |
| Campo magnético [3] | $\mathrm{kg}\,(\mathrm{m/s})/(\mathrm C\,\mathrm m)$ | $\mathrm{kg/(C\,s)}=\mathrm T$ |
| Força magnética [5] | $\mathrm C\,\mathrm{m/s}\,\mathrm T$ | N |
| Força elétrica [6] | $\mathrm C\,\mathrm{N/C}$ | N |
| Força resultante [7] | Soma de vetores em N | N |
| Aceleração [8] | N/kg | m/s² |

A equivalência $1\,\mathrm{V/m}=1\,\mathrm{N/C}$ decorre das unidades de potencial elétrico ($1\,\mathrm V=1\,\mathrm{J/C}$ e $1\,\mathrm J=1\,\mathrm{N\,m}$), sem alterar o valor nem o sinal do campo elétrico.

### 7.2. Verificar os sentidos com o desenho

| Vetor | Na entrada A | No alvo P |
|---|---|---|
| Velocidade | $+x$, direita | $-y$, baixo |
| Campo magnético | $+z$, sai da folha | $+z$, sai da folha |
| Força magnética | $-y$, para O | $-x$, para O |
| Campo elétrico | Ausente (Y) | $-y$, baixo |
| Força elétrica | Ausente (Y) | $-y$, baixo |
| Força resultante | $-y$ | $-x$ e $-y$ |
| Aceleração | $-y$ | $-x$ e $-y$ |

Para confirmar a força magnética independentemente: a fórmula centrípeta do formulário fornece $F_c=mv^2/R=(2,0\times10^{-12})(2,0\times10^6)^2/(3\times10^{-3}/\sqrt2)=3771,23616633\ldots\,\mathrm N$, exatamente o módulo de [5]. A força total em b) é maior do que cada força isolada, mas menor do que a soma dos módulos, pois são perpendiculares. A massa muito pequena explica a enorme aceleração numérica.

O campo magnético de aproximadamente 429 T é muito elevado, mas decorre dos dados fornecidos no modelo ideal; não foi pedido avaliar a sua implementação experimental. O movimento circular é garantido apenas na primeira região. Após a entrada na região elétrica, a força elétrica tem componente tangencial e o movimento deixa de ser necessariamente circular uniforme. A velocidade é contínua na passagem, mas a força e a aceleração podem mudar imediatamente.

Os valores de entrada têm poucos algarismos significativos; apresentamos os valores com precisão comparável à solução do professor para fins pedagógicos, sem atribuir precisão experimental adicional aos dados.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| **Matéria?** | «¼ de círculo» → movimento circular e força centrípeta; «carga positiva» em movimento → força magnética; «também um campo elétrico» → força de Lorentz; «aceleração» → segunda lei de Newton. |
| **Fórmulas?** | $F_c=mv^2/R$, $\vec F_m=q\vec v\times\vec B$, $\vec F_e=q\vec E$, $\vec F_{em}=q\vec E+q\vec v\times\vec B$, $\sum_i\vec F_i=m\vec a$. Todas no formulário, p. 1. |
| **Hipóteses?** | (X) campo magnético uniforme, normal à trajetória e mantido na segunda região; (Y) forças eletromagnéticas apenas; (Z) alvo sem choque. Gravidade desprezada por indicação expressa. |

### Respostas por alínea

| Alínea | Resultado | Direção e sentido |
|---|---|---|
| a) [3] | $B=428,55\,\mathrm T$ | $+z$, para fora da folha |
| b) [7] | $\vec F_{em}=(-3771,24\vec e_x-1320\vec e_y)\,\mathrm N$ | Esquerda e baixo |
| c) [8] | $|\vec a|\approx2,00\times10^{15}\,\mathrm{m/s^2}$ | Esquerda e baixo; mesmas direção e sentido da força resultante |

**O que memorizar?**

1. Ler a geometria antes de escolher os valores: corda, raio e arco são grandezas diferentes.
2. A força centrípeta não é uma força adicional; neste modelo, antes do alvo, é a força magnética que desempenha essa função.
3. A velocidade é tangente à trajetória e a força centrípeta aponta para o centro. A força magnética não modifica o módulo da velocidade.
4. O produto vetorial depende da ordem: $\vec e_x\times\vec e_z=-\vec e_y$ e $\vec e_y\times\vec e_z=\vec e_x$. Usar a regra da mão direita e inverter apenas se a carga for negativa.
5. Quando há campo elétrico e magnético, somar os vetores pela força de Lorentz e só depois aplicar Newton. Conservar a precisão até ao final.

## 9. Consulta no VS Code

Extraia o ZIP e mantenha `Exercicio_15_Resolucao.md` e `Esquema_Exercicio.png` na mesma pasta. Abra o Markdown no VS Code e pressione **Ctrl + Shift + V** para pré-visualizar as tabelas, a figura e as equações LaTeX. O caminho da imagem é relativo. A visualização de matemática deve estar ativada (`markdown.math.enabled`).

**Documentos consultados (paginação física dos PDFs, não número dos diapositivos):**

- `Formulário.pdf`, p. 1: todas as equações físicas utilizadas.
- `aula_6_7.pdf`, pp. 2–3, diapositivos 6–8 e 11: força magnética, regra da mão direita, módulo da velocidade e força de Lorentz.
- `2_3_aulas_cargas_campos_potencial.pdf`, pp. 7 e 9, diapositivos 14 e 17: relação entre força elétrica e campo e sentido da força sobre uma carga positiva.
- `1_aula inicial.pdf`, p. 10, diapositivo 19: prefixo mili.
