![alt text](image-30.png)

![alt text](image-31.png)
*Figura 1 — Esquema original, sem escala. O referencial cartesiano é escolhido de modo que $+x$ aponte para a direita, $+y$ para cima e $+z$ para fora da folha. A seta vermelha representa a orientação inicial da força, a demonstrar em [5]. Os pontos azuis representam o campo magnético que sai da folha, conforme a figura do enunciado.*

**Matéria:** Temática 3 — Campo magnético e força magnética sobre uma partícula carregada; dinâmica do movimento circular.

**Objetivo:** perceber como um espectrómetro de massa determina a massa de um ião através da curvatura da sua trajetória num campo magnético conhecido.

## 1. Fundamentação exclusivamente a partir do enunciado

### 1.1. Leitura literal

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «um espectrómetro de massa, um dispositivo que é utilizado para determinar a massa de um ião» | A massa $m$ é desconhecida. | Identifica o objetivo; por si só não justifica uma fórmula. |
| «um ião monopositivo (carga igual a 1,6022×10⁻¹⁹ C)» | ✅ (1) $q=+1,6022\times10^{-19}\,\mathrm C$. O sinal é positivo. | A força magnética numa partícula depende da sua carga; o sinal determina o sentido do produto vetorial. |
| «vai ser acelerado devido a um campo elétrico até atingir uma velocidade igual a 30,761722 km s⁻¹» | ✅ (2) $v=30,761722\,\mathrm{km/s}$. Trata-se da velocidade de entrada no campo magnético. | Temos a velocidade necessária à força magnética e à força centrípeta; não é necessário calcular o campo elétrico acelerador. |
| «antes de entrar numa região do espaço onde existe um campo magnético uniforme» | O campo não varia com a posição na região representada. | A força magnética, com velocidade perpendicular ao campo, pode manter uma trajetória circular de raio constante. |
| «de intensidade igual a 80,000 mT» | ✅ (3) $B=80,000\,\mathrm{mT}$ (vírgula decimal, e não separador de milhares). | Conhecemos o módulo do campo que intervém na força magnética. |
| «cujo sentido e direção são indicados na figura» | ✅ (4) Pontos: campo a sair da folha; seta de entrada: velocidade para cima. A trajetória está no plano da folha. | Permite determinar o ângulo entre $\vec v$ e $\vec B$ e a orientação inicial da força pelo produto vetorial. |
| «a) Determine a intensidade, direção e sentido da força que vai atuar no ião quando sujeito ao campo magnético B.» | 🟧 [4] $F_m=?$; 🟧 [5] $\vec F_m$ e orientação = ? | Usar a força magnética sobre uma partícula, não a força sobre um fio condutor. |
| «Sabendo que a distância x é igual a 1,6254 m» | ✅ (5) $x=1,6254\,\mathrm m$. A figura mostra a distância horizontal da entrada à saída, passando pelo centro do semicírculo. | Permite determinar o raio [6] por geometria. Não é a distância percorrida ao longo do arco. |
| «qual a massa do ião? Represente o resultado em unidades de massa atómica» | 🟧 [7] $m$ em kg = ?; 🟧 [8] $m$ em u.m.a. = ? | A força magnética desempenha o papel de força centrípeta; a massa pode ser isolada e depois convertida. |
| «Nota: 1 u.m.a. =1,6605×10⁻²⁷ kg» | ✅ (6) $1\,\mathrm{u.m.a.}=1,6605\times10^{-27}\,\mathrm{kg}$. | Fator de conversão fornecido expressamente pelo enunciado. |

### 1.2. Conceitos a compreender antes de calcular

- **Ião monopositivo:** átomo ou conjunto de átomos com uma unidade de carga positiva. Aqui o seu valor é dado; não devemos substituir a massa desconhecida pela massa do protão.
- **Espectrómetro de massa:** neste modelo, a partícula é acelerada eletricamente antes de entrar na região magnética. Depois, a curvatura da trajetória permite inferir a massa, conhecendo a carga, a velocidade e o campo.
- **Campo magnético uniforme:** tem o mesmo módulo, direção e sentido na região em estudo. Os pontos na figura representam um vetor a sair do papel (como a ponta de uma seta vista de frente).
- **Força magnética:** é perpendicular à velocidade e ao campo quando o produto vetorial não é nulo. Pode mudar a direção da velocidade sem alterar o seu módulo.
- **Força centrípeta:** é o nome dado à componente resultante das forças que aponta para o centro da trajetória circular. Não é uma força adicional a somar à força magnética.
- **Direção e sentido:** a direção identifica a reta ou o eixo; o sentido identifica para qual dos dois lados da reta o vetor aponta. O módulo é sempre não negativo.
- **Unidade de massa atómica (u.m.a.):** unidade conveniente para massas de átomos e iões. A equivalência a utilizar é a do enunciado, não um valor externo.

### 1.3. Confirmação na matéria do professor

| Fonte | Página PDF / diapositivo | Conceito confirmado |
|---|---|---|
| `aula_6_7.pdf` | p. 2, diapositivo 6 | Força magnética sobre uma carga e unidade tesla. |
| `aula_6_7.pdf` | p. 2, diapositivo 7 | Módulo do produto vetorial, regra da mão direita e método do determinante. |
| `aula_6_7.pdf` | p. 2, diapositivo 8 | A força magnética altera a direção da velocidade, mas não o seu módulo nem a energia cinética. |
| `aula_6_7.pdf` | p. 3, diapositivos 11–12 | Distinção entre forças elétrica e magnética; força de Lorentz. |
| `2_3_aulas_cargas_campos_potencial.pdf` | p. 3, diapositivo 5 | Carga elementar e quantificação da carga elétrica. |
| `1_aula inicial.pdf` | p. 5, diapositivo 9; p. 10, diapositivo 19 | Grandezas vetoriais e prefixos do Sistema Internacional (kilo, mili). |

As fórmulas físicas usadas abaixo são as do **Formulário.pdf**, p. 1. As sebentas confirmam os conceitos; as palavras do enunciado justificam a escolha concreta de cada fórmula.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese ou convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Na região magnética, a força elétrica residual e as restantes forças (gravidade, colisões, etc.) são desprezáveis. | O enunciado distingue a zona de aceleração elétrica da zona magnética; a figura mostra o movimento circular nesta última. | Identificar a força magnética com a resultante radial para calcular a massa. |
| (Y) | A trajetória pode ser tratada como uma semicircunferência ideal. | A figura mostra entrada e chegada na mesma linha, com tangente inicial vertical e arco de meia volta; o campo uniforme é um dado. | Interpretar $x$ como diâmetro. |
| (Z) | Referencial cartesiano destro: $+x$ direita, $+y$ cima e $+z$ para fora da folha. | O enunciado não fixa os nomes dos eixos; a convenção reproduz fielmente a figura. | Escrever os vetores e os sinais das suas componentes. |
| (W) | Mecânica clássica, não relativista. | A velocidade indicada é muito inferior à velocidade da luz ($c=3,0\times10^8\,\mathrm{m/s}$ no formulário, p. 2). | Aplicar a expressão clássica da força centrípeta. |

O campo uniforme e o sinal positivo da carga são **dados**, não hipóteses. O campo perpendicular à velocidade de entrada decorre da figura. Não conhecemos a tensão aceleradora nem a geometria detalhada dos elétrodos; nenhum destes dados é necessário porque a velocidade já foi fornecida. A direção e o sentido da força variam ao longo da trajetória: a alínea a) será respondida no instante de entrada e também interpretada ao longo do arco.

## 3. Fórmulas originais, símbolos e unidades SI

### 3.1. Fórmula F1 — Força magnética sobre uma partícula carregada

**Formulário.pdf, p. 1:**

$$
\boxed{\vec F_m=q\,\vec v\times\vec B}
$$

Justificação: ✅ (1) carga do ião, ✅ (2) velocidade, ✅ (3) campo magnético e ✅ (4) orientação dos vetores. A fórmula é válida independentemente de (X); (Z) permite expressar as componentes e a hipótese (X) só será necessária para interpretar esta força como a resultante.

O símbolo $\times$ designa o produto vetorial. Pela definição matemática do seu módulo (confirmada na sebenta `aula_6_7.pdf`, p. 2, diap. 7):

$$
F_m=\lvert q\rvert vB\sin\theta
$$

Não se trata de uma nova lei física: é a forma escalar da fórmula original.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$, $F_m$ | Força magnética e seu módulo | N |
| $q$, $\lvert q\rvert$ | Carga algébrica e módulo da carga | C |
| $\vec v$, $v$ | Velocidade e seu módulo | m/s |
| $\vec B$, $B$ | Campo magnético e seu módulo | T |
| $\theta$ | Ângulo entre $\vec v$ e $\vec B$ | rad |

**Tabela de aplicação (antes das contas):**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_m$ | N | N | 🟧 [4] módulo e [5] orientação — a calcular |
| $q$ | C | C | $+1,6022\times10^{-19}$ ✅ (1) |
| $\vec v$, $v$ | m/s | m/s | 30,761722 km/s ✅ (2), conversão [1] a calcular; para cima ✅ (4) |
| $\vec B$, $B$ | T | T | 80,000 mT ✅ (3), conversão [2] a calcular; para fora da folha ✅ (4) |
| $\theta$ | rad | graus | 🟧 [3] a determinar pela figura |

### 3.2. Fórmula F2 — Força centrípeta

**Formulário.pdf, p. 1:**

$$
\boxed{F_c=m\frac{v^2}{R}}
$$

No formulário o raio é designado por $R$; na figura do exercício aparece $r$. Usaremos $r=R$, sem alteração do significado físico.

Justificação: a figura representa um arco circular, com velocidade de entrada ✅ (2), e a distância ✅ (5) permite obter o raio. Com (X), (Y) e (W), a resultante radial é a força magnética.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_c$ | Módulo da resultante centrípeta | N |
| $m$ | Massa do ião | kg |
| $v$ | Módulo da velocidade | m/s |
| $R=r$ | Raio da trajetória circular | m |

**Tabela de aplicação:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $F_c$ | N | N | Igual a $F_m$ pela hipótese (X); [4] a calcular |
| $m$ | kg | kg | 🟧 [7] a calcular |
| $v$ | m/s | m/s | ✅ (2); [1] a calcular |
| $R=r$ | m | m | ✅ (5); [6] a calcular |

### 3.3. Relação geométrica e conversões (não são leis físicas adicionais)

A distância $x$ desenhada de uma extremidade à outra da semicircunferência é o diâmetro:

$$x=2r$$

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $x$ | Diâmetro da trajetória | m |
| $r$ | Raio da trajetória | m |
| $2$ | Número de raios que formam o diâmetro | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $x$ | m | m | $1,6254$ ✅ (5) |
| $r$ | m | m | 🟧 [6] a calcular |
| $2$ | — | — | Geometria, hipótese (Y) |

Para a conversão final será usada a equivalência ✅ (6). Não é preciso recorrer a qualquer fórmula de energia, tensão aceleradora ou frequência: nenhuma é necessária para os objetivos pedidos.

## 4. Organização dos dados por objeto e região

### 4.1. Ião monopositivo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Carga | $q$ | ✅ (1) | Nenhuma | $+1,6022\times10^{-19}\,\mathrm C$ |
| Velocidade de entrada | $v$ | 30,761722 km/s ✅ (2) | Converter km em m | [1] a calcular |
| Força magnética | $F_m$ | Pedido a) | F1 | [4] a calcular |
| Orientação inicial | $\vec F_m$ | Pedido a), ✅ (4) | Produto vetorial | [5] a calcular |
| Massa | $m$ | Pedido b) | F2 | [7] a calcular em kg |
| Massa em u.m.a. | $m_{\mathrm{u.m.a.}}$ | Pedido b), ✅ (6) | Conversão | [8] a calcular |

### 4.2. Região de aceleração elétrica

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Campo elétrico acelerador | $\vec E$ | Existência indicada no texto | Não necessário calcular | Módulo desconhecido |
| Velocidade à saída | $v$ | ✅ (2) | É a velocidade de entrada na região magnética | [1] a calcular |

### 4.3. Região magnética e trajetória

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Campo magnético | $B$ | 80,000 mT ✅ (3) | Converter mT para T | [2] a calcular |
| Orientação do campo | $\vec B$ | Pontos ✅ (4) | Leitura da figura, (Z) | $+z$ |
| Ângulo velocidade–campo | $\theta$ | ✅ (4) | Geometria vetorial | [3] a determinar |
| Distância horizontal | $x$ | ✅ (5) | Nenhuma | $1,6254\,\mathrm m$ |
| Raio | $r$ | Figura e ✅ (5) | $x/2$ | [6] a calcular |
| Força centrípeta | $F_c$ | Hipótese (X) | Igual a $F_m$ | [4] a calcular |

**Ordem de cálculo:** [1] velocidade SI → [2] campo SI → [3] ângulo → [4] módulo da força → [5] vetor força e resposta a) → [6] raio → [7] massa em kg → [8] massa em u.m.a. e resposta b).

---

## 5. Resolução da alínea a) — Intensidade, direção e sentido da força magnética

### 🟧 [1] Converter a velocidade para o SI

**Objetivo:** utilizar metros por segundo, como exige a aplicação coerente da fórmula F1.

**Relação de conversão:** $1\,\mathrm{km}=10^3\,\mathrm m$ (Aula inicial, p. 10, diap. 19).

| Símbolo | Unidade SI | Valor utilizado | Origem |
|---|---|---|---|
| $v$ original | m/s | 30,761722 km/s | ✅ (2) |
| Fator km/m | — | $10^3\,\mathrm{m/km}$ | Prefixo kilo |
| $v$ em SI | m/s | A calcular | [1] |

**Substituição e cálculo:**

$$
v=30,761722\,\frac{\mathrm{km}}{\mathrm s}\times10^3\,\frac{\mathrm m}{\mathrm{km}}=30761,722\,\mathrm{m/s}
$$

**Resultado [1]:**

$$\boxed{v=3,0761722\times10^4\,\mathrm{m/s}}$$

Mantemos todos os algarismos fornecidos. Segue-se a conversão do campo.

### 🟧 [2] Converter a intensidade do campo magnético

**Relação de conversão:** $1\,\mathrm{mT}=10^{-3}\,\mathrm T$ (prefixo mili, Aula inicial, p. 10, diap. 19).

| Símbolo | Unidade SI | Valor utilizado | Origem |
|---|---|---|---|
| $B$ original | T | 80,000 mT | ✅ (3) |
| Fator mT/T | — | $10^{-3}\,\mathrm{T/mT}$ | Prefixo mili |
| $B$ em SI | T | A calcular | [2] |

**Substituição e cálculo:**

$$
B=80,000\,\mathrm{mT}\times10^{-3}\,\frac{\mathrm T}{\mathrm{mT}}=0,080000\,\mathrm T
$$

**Resultado [2]:**

$$\boxed{B=8,0000\times10^{-2}\,\mathrm T}$$

O campo aponta para fora da folha, conforme ✅ (4). Falta determinar o ângulo com a velocidade.

### 🟧 [3] Determinar o ângulo entre a velocidade e o campo magnético

**Fórmula original a que este passo se destina (F1, formulário p. 1):**

$$\vec F_m=q\vec v\times\vec B$$

O módulo do produto vetorial depende de $\sin\theta$.

| Símbolo | Unidade SI | Valor ou orientação | Origem |
|---|---|---|---|
| $\vec v$ | m/s | $3,0761722\times10^4\,\hat e_y$ | [1], ✅ (4), (Z) |
| $\vec B$ | T | $8,0000\times10^{-2}\,\hat e_z$ | [2], ✅ (4), (Z) |
| $\theta$ | rad | A determinar | [3] |

**Geometria:** a velocidade inicial aponta para cima, no plano $xy$. O campo aponta para fora desse plano, na direção $z$. Logo são perpendiculares, independentemente dos seus módulos.

$$\vec v\perp\vec B\quad\Rightarrow\quad\theta=90^\circ$$

**Resultado [3]:**

$$\boxed{\theta=90^\circ=\frac{\pi}{2}\,\mathrm{rad};\qquad\sin\theta=1}$$

Agora dispomos de todos os valores para calcular o módulo da força magnética.

### 🟧 [4] Calcular a intensidade da força magnética

**Fórmula original (F1, Formulário.pdf, p. 1):**

$$\vec F_m=q\vec v\times\vec B$$

**Dedução da forma escalar pela definição do produto vetorial:**

$$F_m=\lvert q\rvert vB\sin\theta$$

| Símbolo | Unidade SI | Valor utilizado | Origem |
|---|---|---|---|
| $F_m$ | N | A calcular | [4] |
| $\lvert q\rvert$ | C | $1,6022\times10^{-19}$ | ✅ (1), carga positiva |
| $v$ | m/s | $3,0761722\times10^4$ | [1] |
| $B$ | T | $8,0000\times10^{-2}$ | [2] |
| $\theta$ | rad | $\pi/2$ (90°) | [3] |
| $\sin\theta$ | — | $1$ | [3] |

**Substituição com unidades:**

$$
F_m=(1,6022\times10^{-19}\,\mathrm C)(3,0761722\times10^4\,\mathrm{m/s})(8,0000\times10^{-2}\,\mathrm T)\sin90^\circ
$$

**Cálculos:**

$$
F_m=(1,6022\times3,0761722\times8,0000)\times10^{-19+4-2}\,\mathrm N
$$

$$
F_m=39,42914479072\times10^{-17}\,\mathrm N
$$

$$
F_m=3,942914479072\times10^{-16}\,\mathrm N
$$

**Resultado [4]:**

$$\boxed{F_m\approx3,9429\times10^{-16}\,\mathrm N}$$

Guardamos o valor sem arredondamento para a alínea b). O módulo, sozinho, não informa para onde aponta a força; isso será determinado no próximo passo.

### 🟧 [5] Determinar a direção e o sentido da força magnética

**Fórmula original (F1, Formulário.pdf, p. 1):**

$$\vec F_m=q\vec v\times\vec B$$

| Símbolo | Unidade SI | Valor utilizado | Origem |
|---|---|---|---|
| $\vec F_m$ | N | A calcular | [5] |
| $q$ | C | $+1,6022\times10^{-19}$ | ✅ (1) |
| $\vec v$ | m/s | $3,0761722\times10^4\,\hat e_y$ | [1], ✅ (4), (Z) |
| $\vec B$ | T | $8,0000\times10^{-2}\,\hat e_z$ | [2], ✅ (4), (Z) |
| $\hat e_x,\hat e_y,\hat e_z$ | — | Versores cartesianos | Convenção (Z) |
| $F_m$ | N | $3,942914479072\times10^{-16}$ | [4] |

#### Método 1 — Regra da mão direita

Na sebenta `aula_6_7.pdf`, p. 2, diapositivo 7, o professor apresenta a regra da mão direita e o determinante para o produto vetorial.

1. Indicador: aponta no sentido da velocidade, para cima ($+y$).
2. Médio: aponta no sentido do campo magnético, para fora da folha ($+z$).
3. Polegar: aponta para a direita ($+x$), resultado do produto vetorial.
4. A carga é positiva ✅ (1): não se inverte o sentido.

#### Método 2 — Confirmação matemática com o determinante

$$
\vec v\times\vec B=
\begin{vmatrix}
\hat e_x&\hat e_y&\hat e_z\\
0&3,0761722\times10^4&0\\
0&0&8,0000\times10^{-2}
\end{vmatrix}
$$

Desenvolvendo pela primeira linha:

$$
\vec v\times\vec B=\big[(3,0761722\times10^4)(8,0000\times10^{-2})-0\times0\big]\hat e_x
-\big[0\times(8,0000\times10^{-2})-0\times0\big]\hat e_y
+\big[0\times0-(3,0761722\times10^4)\times0\big]\hat e_z
$$

$$
\vec v\times\vec B=2460,93776\,\hat e_x\,\mathrm{T\,m/s}
$$

Multiplicando pela carga positiva:

$$
\vec F_m=(+1,6022\times10^{-19}\,\mathrm C)(2460,93776\,\hat e_x\,\mathrm{T\,m/s})
$$

$$\vec F_m=+3,942914479072\times10^{-16}\,\hat e_x\,\mathrm N$$

**Resultado [5]:** direção horizontal segundo o eixo $x$; sentido positivo, para a direita, no instante de entrada.

> **Resposta final — alínea a)**
>
> $$\boxed{\vec F_m\approx+3,9429\times10^{-16}\,\hat e_x\,\mathrm N\quad\text{(à entrada)}}$$
>
> Intensidade: $3,9429\times10^{-16}\,\mathrm N$. Direção inicial: eixo $x$. Sentido inicial: para a direita, em direção ao centro da trajetória.

**Comparação com o professor:** o módulo coincide com a resposta fornecida ($3,9429\times10^{-16}\,\mathrm N$). O enunciado pede também direção e sentido, que a resposta impressa não explicita. Ambos foram demonstrados acima.

**Atenção:** a força não aponta sempre para a direita. Durante a meia volta, aponta a cada instante para o centro: no ponto mais alto aponta para baixo e à chegada aponta para a esquerda. A intensidade permanece constante porque o módulo da velocidade e o campo permanecem constantes e perpendiculares. Esta interpretação é coerente com a sebenta, p. 2, diapositivo 8.

---

## 6. Resolução da alínea b) — Massa do ião em unidades de massa atómica

### 🟧 [6] Determinar o raio da trajetória circular

**Objetivo:** obter o raio que entra na fórmula F2. Não podemos introduzir diretamente $x$ como se fosse o raio.

**Relação geométrica:**

$$x=2r\quad\Rightarrow\quad r=\frac{x}{2}$$

| Símbolo | Unidade SI | Valor utilizado | Origem |
|---|---|---|---|
| $r$ | m | A calcular | [6] |
| $x$ | m | $1,6254$ | ✅ (5) |
| $2$ | — | Dois raios por diâmetro | Figura, (Y) |

**Substituição e cálculo:**

$$r=\frac{1,6254\,\mathrm m}{2}=0,8127\,\mathrm m$$

**Resultado [6]:**

$$\boxed{r=0,8127\,\mathrm m}$$

O arco percorrido pelo ião é uma semicircunferência, mas $x$ é o segmento reto entre as extremidades, não o arco. Já podemos calcular a massa.

### 🟧 [7] Calcular a massa do ião em quilogramas

#### 1.º — Fórmulas originais (Formulário.pdf, p. 1)

F1: $\vec F_m=q\vec v\times\vec B$.

F2:

$$\boxed{F_c=m\frac{v^2}{R}}$$

Usamos $R=r$. Como a força magnética é perpendicular à velocidade, muda a sua direção; na trajetória circular ideal aponta para o centro. A sebenta `aula_6_7.pdf`, p. 2, diapositivos 6–8, confirma a perpendicularidade e a conservação do módulo da velocidade.

Pela hipótese (X), é a única força relevante na região magnética. Por isso, a resultante centrípeta é a própria força magnética:

$$F_c=F_m$$

Não devemos escrever $F_c+F_m$ como se fossem duas forças diferentes.

Substituímos F2:

$$F_m=m\frac{v^2}{r}$$

Multiplicamos ambos os membros por $r$:

$$F_mr=mv^2$$

Dividimos por $v^2$ (a velocidade não é nula):

$$\boxed{m=\frac{F_mr}{v^2}}$$

Esta expressão é deduzida das fórmulas originais, não introduzida como uma nova lei física.

#### 2.º — Valores e origens

| Símbolo | Unidade SI | Valor utilizado | Origem |
|---|---|---|---|
| $m$ | kg | A calcular | [7] |
| $F_c$ | N | $F_m$ | Hipótese (X), igualdade demonstrada |
| $F_m$ | N | $3,942914479072\times10^{-16}$ | [4], sem arredondar |
| $R=r$ | m | $0,8127$ | [6] |
| $v$ | m/s | $3,0761722\times10^4$ | [1] |

#### 3.º — Substituição com unidades

$$
m=\frac{(3,942914479072\times10^{-16}\,\mathrm N)(0,8127\,\mathrm m)}{(3,0761722\times10^4\,\mathrm{m/s})^2}
$$

#### 4.º — Cálculos

O denominador contém uma potência de todo o valor da velocidade:

$$v^2=(3,0761722)^2\times10^8\,\mathrm{m^2/s^2}$$

$$v^2=9,46283540405284\times10^8\,\mathrm{m^2/s^2}$$

Numerador:

$$F_mr=(3,942914479072\times0,8127)\times10^{-16}\,\mathrm{N\,m}$$

$$F_mr=3,2044065971418144\times10^{-16}\,\mathrm{N\,m}$$

Dividindo:

$$m=\frac{3,2044065971418144}{9,46283540405284}\times10^{-16-8}\,\mathrm{kg}$$

$$m\approx0,3386307021\times10^{-24}\,\mathrm{kg}$$

#### 5.º — Resultado [7]

$$\boxed{m\approx3,3863070214\times10^{-25}\,\mathrm{kg}}$$

Este é o resultado em unidades SI, mas ainda não é a unidade solicitada. Convertemos a seguir para u.m.a.

### 🟧 [8] Converter a massa para unidades de massa atómica

**Relação de conversão dada pelo enunciado ✅ (6):**

$$1\,\mathrm{u.m.a.}=1,6605\times10^{-27}\,\mathrm{kg}$$

Se uma u.m.a. corresponde a essa massa em kg, o número de u.m.a. obtém-se dividindo a massa do ião por esse valor.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $m$ | kg | kg | $3,3863070214\times10^{-25}$ [7] (precisão conservada) |
| Fator de conversão | kg/u.m.a. | kg/u.m.a. | $1,6605\times10^{-27}$ ✅ (6) |
| $m_{\mathrm{u.m.a.}}$ | kg (unidade SI da grandeza) | u.m.a. | A calcular [8] |

**Substituição e cálculos:**

$$m_{\mathrm{u.m.a.}}=\frac{3,3863070214\times10^{-25}\,\mathrm{kg}}{1,6605\times10^{-27}\,\mathrm{kg/u.m.a.}}$$

$$m_{\mathrm{u.m.a.}}=\frac{3,3863070214}{1,6605}\times10^{-25-(-27)}\,\mathrm{u.m.a.}$$

$$m_{\mathrm{u.m.a.}}\approx203,9329733\,\mathrm{u.m.a.}$$

> **Resposta final — alínea b), resultado [8]**
>
> $$\boxed{m\approx203,93\,\mathrm{u.m.a.}}$$
>
> Em unidades SI, $m\approx3,3863\times10^{-25}\,\mathrm{kg}$.

**Comparação com o professor:** coincide com a resposta indicada, $203,93\,\mathrm{u.m.a.}$, arredondada a duas casas decimais.

---

## 7. Verificação e interpretação física

### 7.1. Verificação alternativa da massa

Podemos deduzir uma expressão mais curta partindo exclusivamente das fórmulas F1 e F2 (formulário, p. 1):

$$\vec F_m=q\vec v\times\vec B\qquad F_c=m\frac{v^2}{r}$$

No modelo (X), (Y), (W), como [3] é $90^\circ$ e $q>0$:

$$qvB=m\frac{v^2}{r}$$

Multiplicando por $r$ e dividindo por $v^2$:

$$m=\frac{qvBr}{v^2}=\frac{qBr}{v}$$

O fator $v$ cancela-se uma vez, mas não desaparece completamente. A expressão é válida aqui porque a velocidade é perpendicular ao campo e a força magnética é a resultante radial.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $m$ | kg | A confirmar [7] |
| $q$ | C | $+1,6022\times10^{-19}$ ✅ (1) |
| $B$ | T | $8,0000\times10^{-2}$ [2] |
| $r$ | m | $0,8127$ [6] |
| $v$ (incluindo o fator cancelado) | m/s | $3,0761722\times10^4$ [1] |

$$m=\frac{(1,6022\times10^{-19}\,\mathrm C)(8,0000\times10^{-2}\,\mathrm T)(0,8127\,\mathrm m)}{3,0761722\times10^4\,\mathrm{m/s}}$$

$$m=\frac{1,6022\times8,0000\times0,8127}{3,0761722}\times10^{-19-2-4}\,\mathrm{kg}$$

$$\boxed{m\approx3,3863070214\times10^{-25}\,\mathrm{kg}}$$

Confirma [7] sem usar o valor arredondado da força magnética.

### 7.2. Verificação dimensional

| Grandeza | Operação dimensional | Unidade obtida |
|---|---|---|
| Força magnética | $\mathrm C\,(\mathrm{m/s})\,\mathrm T$, com $1\,\mathrm T=1\,\mathrm N/(\mathrm C\,\mathrm{m/s})$ (sebenta, p. 2, diap. 6) | N |
| Massa via força centrípeta | $\mathrm{N\,m}/(\mathrm{m^2/s^2})=\mathrm{N\,s^2/m}$ | kg |
| Conversão de massa | $\mathrm{kg}/(\mathrm{kg/u.m.a.})$ | u.m.a. |

### 7.3. Verificação da trajetória, dos sinais e do modelo

- À entrada, $\hat e_y\times\hat e_z=\hat e_x$; uma carga positiva curva para a direita, como no desenho.
- A força é perpendicular à velocidade durante o movimento. A sebenta (p. 2, diap. 8) esclarece que o módulo da velocidade se conserva, embora a sua orientação varie. Por isso, podemos usar a velocidade de entrada no cálculo do raio e da massa.
- O raio obtido é metade da distância horizontal medida. Usar $x$ como raio duplicaria indevidamente a massa.
- O resultado depende da carga do ião: se esta não fosse conhecida, a curvatura não permitiria determinar univocamente a massa. Aqui ✅ (1) elimina essa indeterminação.
- A velocidade de entrada é pequena relativamente a $c$; o modelo clássico é coerente com (W). A eventual influência de outros campos ou forças reais não é quantificada pelo enunciado.
- A massa em u.m.a. é da ordem de centenas, adequada ao objetivo do espectrómetro. Não é necessário identificar o elemento químico, e o enunciado não dá informação suficiente para o fazer de modo inequívoco.

## 8. Resumo para o exame

### Matéria? Que palavras do enunciado a identificam?

| Excerto-chave | Matéria |
|---|---|
| «ião monopositivo», «velocidade», «campo magnético uniforme» | Força magnética sobre uma partícula carregada |
| Arco semicircular da figura, «distância x» | Geometria da trajetória e movimento circular |
| «qual a massa do ião?» | Força centrípeta e isolamento da massa |
| «unidades de massa atómica» | Conversão de unidades |

### Fórmulas? Que devo procurar no formulário?

| Fórmula original (p. 1) | Quando utilizar |
|---|---|
| $\vec F_m=q\vec v\times\vec B$ | Carga que se move num campo magnético |
| $F_c=mv^2/R$ | Trajetória circular |

A relação $r=x/2$ é geometria; $m=qBr/v$ é uma dedução válida neste caso a partir das duas fórmulas. Não precisa de ser memorizada como fórmula independente.

### Hipóteses?

(X) força magnética como resultante; (Y) trajetória semicircular ideal; (Z) referencial destro escolhido; (W) modelo clássico. O campo uniforme, a carga positiva e a distância são dados, não hipóteses.

### Respostas por alínea?

| Alínea | Resultado | Professor |
|---|---|---|
| a) | $F_m=3,9429\times10^{-16}\,\mathrm N$; à entrada: eixo $x$, sentido positivo (direita); ao longo do arco: para o centro | Módulo coincidente; orientação demonstrada adicionalmente |
| b) | $m\approx203,93\,\mathrm{u.m.a.}$ ($3,3863\times10^{-25}\,\mathrm{kg}$) | Coincidente |

### O que memorizar?

1. Converter km/s em m/s e mT em T antes de substituir.
2. O ângulo da força magnética é entre a velocidade e o campo, não entre a velocidade e o raio.
3. Aplicar a regra da mão direita ao produto $\vec v\times\vec B$; inverter o sentido apenas se a carga for negativa.
4. Numa trajetória circular causada apenas pelo campo magnético, a força magnética é a resultante centrípeta; não somar duas vezes a mesma força.
5. Distinguir raio, diâmetro e comprimento do arco. Neste desenho, $x=2r$.
6. Manter os algarismos durante os cálculos e arredondar apenas a resposta final; converter para a unidade pedida.

## 9. Visualização no VS Code

O ficheiro `Esquema_Exercicio_01.png` deve ficar na mesma pasta deste Markdown. Extrair os dois ficheiros do ZIP, abrir o Markdown e pressionar **Ctrl + Shift + V**. As equações usam os delimitadores `$...$` e `$$...$$` da pré-visualização Markdown.

**Fontes consultadas:** `Formulário.pdf`, pp. 1–2; `aula_6_7.pdf`, pp. 2–3; `2_3_aulas_cargas_campos_potencial.pdf`, p. 3; `1_aula inicial.pdf`, pp. 5 e 10. Páginas referem-se à numeração do ficheiro PDF, não ao número do diapositivo.
