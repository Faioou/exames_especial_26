![alt text](image-1.png)
![alt text](image.png)

O fio está à esquerda do protão. A corrente e a velocidade apontam para cima. O símbolo ⊗ significa entrar no plano da folha; ⊙ significa sair. Os sentidos das incógnitas ainda não foram assumidos.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um fio reto e longo» | Geometria retilínea | Campo magnético de fio longo |
| «transporta uma corrente de 5,0 A» | ✅ (1) $I=5,0\ \mathrm{A}$ | Corrente é a fonte do campo magnético |
| «um protão» | Partícula com carga positiva | Identifica $q_p=+e$, constante do formulário |
| «a 4,0 mm do fio» | ✅ (2) $R=4,0\ \mathrm{mm}$ | Distância perpendicular na fórmula do fio longo |
| «a uma velocidade de 1,5×10³ m/s» | ✅ (3) $v=1,5\times10^3\ \mathrm{m/s}$ | Carga em movimento: força magnética |
| «paralelo ao fio e na mesma direção da corrente» | ✅ (4) $\vec v$ e corrente segundo $+y$, pela figura | Determina geometricamente os sentidos e o ângulo entre velocidade e campo |
| «campo magnético criado pelo fio no protão» | 🟧 [2] $\vec B=?$ | Campo de um fio longo, não de uma carga pontual |
| «força magnética que o campo magnético do fio exerce no protão» | 🟧 [4] $\vec F_m=?$ | Força magnética sobre uma carga móvel, não força sobre um fio |
| «campo elétrico necessário para que o protão viaje sempre paralelo ao fio» | 🟧 [6] $\vec E=?$ | Cancelamento da força transversal, pela força de Lorentz e segunda lei de Newton |

### Constantes — não são dados numéricos diretos do enunciado

Fonte: `Formulário.pdf`, p. 2.

| Referência | Símbolo | Valor e unidade | Significado |
|---|---|---|---|
| (C1) | $\mu_0$ | $4\pi\times10^{-7}\ \mathrm{N/A^2}$ | Permeabilidade magnética do vácuo |
| (C2) | $e=q_{\mathrm{elementar}}$ | $1,60217653\times10^{-19}\ \mathrm C$ | Módulo da carga elementar; o protão tem $q_p=+e$ |
| (C3) | $m_p$ | $1,673\times10^{-27}\ \mathrm{kg}$ | Massa do protão (cancela-se/não é necessária numericamente) |

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fio suficientemente longo e fino relativamente a $R$, protão exterior | «fio reto e longo» e geometria desenhada | Aproximação do fio infinito |
| (Y) | Meio não magnético, aproximadamente vácuo/ar | Meio não especificado | Utilizar $\mu_0$ |
| (Z) | Desprezam-se outras forças e campos magnéticos externos | Exercício trata interação eletromagnética do fio e do campo compensador | Identificar a resultante com as forças elétrica e magnética |
| (W) | Corrente constante; campo elétrico total compensador transversal, sem componente longitudinal | Pretende-se conservar o movimento paralelo; é a solução habitual de compensação | Campo constante ao longo da trajetória ideal, velocidade constante |

A frase «viaje sempre paralelo» por si só impõe aceleração transversal nula, não necessariamente aceleração longitudinal nula. Sem (W), podem existir outras soluções com velocidade variável e campo ajustado ao longo do tempo/percurso. A resposta do professor corresponde à compensação total, sem componente longitudinal. A geometria e o material do fio não são especificados além de ser reto e longo; não se inventam dimensões nem composição.

**Conceitos confirmados na sebenta:** `aula_6_7.pdf`, p. 2 (diap. 6–8: força magnética, produto vetorial e alteração da trajetória); p. 3 (diap. 11–12: força de Lorentz e compensação de forças); p. 4 (diap. 15–17: Biot-Savart, regra da mão direita e fio retilíneo longo). A carga elementar é também apresentada em `2_3_aulas_cargas_campos_potencial.pdf`, p. 3, diap. 5–6. A conversão do prefixo mili consta de `1_aula inicial.pdf`, p. 10, diap. 19.

## 4. Fórmulas do formulário, símbolos SI e unidades de aplicação

As cinco expressões originais abaixo constam de `Formulário.pdf`, p. 1. As relações adicionais são obtidas destas expressões por álgebra ou definição matemática do produto vetorial.

### 4.1. Campo magnético de um fio longo

$$ B=\frac{\mu_0}{4\pi}\frac{2I}{R} $$

Justificação: «fio reto e longo», ✅ (1) e ✅ (2); hipóteses (X), (Y). A regra da mão direita, apresentada na sebenta p. 4, diap. 16, fornece a orientação que esta expressão escalar não contém.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $B$ | Intensidade do campo magnético | T |
| $\mu_0$ | Permeabilidade magnética | N/A² |
| $I$ | Corrente elétrica | A |
| $R$ | Distância perpendicular ao eixo do fio | m |
| $\pi$ | Constante matemática | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $B$ | T | T | 🟧 [2] a calcular |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$ (C1) |
| $I$ | A | A | $5,0$ ✅ (1) |
| $R$ | m | m | $4,0$ mm ✅ (2), conversão [1] a calcular |
| $\pi$ | — | — | Constante matemática |

### 4.2. Força magnética numa partícula carregada

$$\vec F_m=q\vec v\times\vec B$$

Justificação: protão em movimento, ✅ (3), ✅ (4) e campo do fio pedido em a); (X), (Y) afetam o valor de $B$. A intensidade é deduzida pela definição do produto vetorial:

$$F_m=|q|vB\sin\theta$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m,F_m$ | Força magnética, vetor e módulo | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec v,v$ | Velocidade, vetor e módulo | m/s |
| $\vec B,B$ | Campo magnético, vetor e módulo | T |
| $\theta$ | Ângulo entre $\vec v$ e $\vec B$ | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_m,F_m$ | N | N | 🟧 [4] a calcular |
| $q$ | C | C | $+1,60217653\times10^{-19}$ (C2) |
| $\vec v,v$ | m/s | m/s | $1,5\times10^3$ segundo $+y$ ✅ (3), (4) |
| $\vec B,B$ | T | T | 🟧 [2] a calcular |
| $\theta$ | rad | ° | 🟧 [3] a determinar; conversão geométrica |

### 4.3. Força eletromagnética (Lorentz)

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

Justificação: «campo elétrico necessário para que o protão viaje sempre paralelo ao fio», ✅ (3), (4); hipóteses (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{em}$ | Força eletromagnética resultante | N |
| $q$ | Carga | C |
| $\vec E$ | Campo elétrico total | N/C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_{em}$ | N | N | $\vec0$, condição de compensação total (Z), (W), demonstrada em [5] |
| $q$ | C | C | $+1,60217653\times10^{-19}$ (C2) |
| $\vec E$ | N/C | N/C | 🟧 [6] a calcular |
| $\vec v$ | m/s | m/s | $1,5\times10^3$ segundo $+y$ ✅ (3), (4) |
| $\vec B$ | T | T | 🟧 [2] a calcular |

### 4.4. Força elétrica

$$\vec F_e=q\vec E$$

Justificação: protão e campo elétrico compensador pedido em c); (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_e$ | N | N | 🟧 [5] a calcular |
| $q$ | C | C | $+1,60217653\times10^{-19}$ (C2) |
| $\vec E$ | N/C | N/C | 🟧 [6] a calcular |

### 4.5. Segunda lei de Newton

$$\sum_i\vec F_i=m\vec a$$

Justificação: «viaje sempre paralelo ao fio» implica aceleração transversal nula; com (Z), (W) a aceleração total será nula.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força aplicada | N |
| $\sum_i\vec F_i$ | Força resultante | N |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração | m/s² |
| $i$ | Índice das forças | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_i$ | N | N | Elétrica [5] e magnética [4], a calcular |
| $\sum_i\vec F_i$ | N | N | $\vec0$ sob compensação total |
| $m$ | kg | kg | $1,673\times10^{-27}$ (C3), multiplica zero |
| $\vec a$ | m/s² | m/s² | $\vec0$ no modelo (W) |
| $i$ | — | — | Elétrica e magnética (Z) |

## 5. Tabelas por objeto e conversões previstas

### Fio

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final disponível |
|---|---|---|---|---|
| Corrente | $I$ | ✅ (1) | Nenhuma | 5,0 A |
| Sentido | — | ✅ (4) | Leitura da figura | $+y$ |
| Campo produzido no protão | $B$ | [2] | Fórmula 4.1 | A calcular |

### Protão

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final disponível |
|---|---|---|---|---|
| Carga | $q$ | (C2) | $q=+e$ | $+1,60217653\times10^{-19}$ C |
| Velocidade | $v$ | ✅ (3) | Nenhuma | $1,5\times10^3$ m/s |
| Sentido | — | ✅ (4) | Leitura da figura | $+y$ |
| Força magnética | $F_m$ | [4] | Fórmula 4.2 | A calcular |
| Força elétrica | $F_e$ | [5] | Compensação | A calcular |

### Região envolvente

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final disponível |
|---|---|---|---|---|
| Distância fio–protão | $R$ | ✅ (2) 4,0 mm | Multiplicar por $10^{-3}$ m/mm | [1] a calcular |
| Permeabilidade | $\mu_0$ | (C1), (Y) | Nenhuma | $4\pi\times10^{-7}$ N/A² |
| Ângulo entre velocidade e campo | $\theta$ | [3] | Geometria | A calcular |
| Campo elétrico compensador | $E$ | [6] | Fórmula 4.4 | A calcular |

## 6. Resolução passo a passo

### Alínea a) Campo magnético criado pelo fio no protão

#### 🟧 [1] Converter a distância para metros

**Objetivo:** aplicar o SI na fórmula do fio longo.

**Conversão (não é fórmula física):** $1\ \mathrm{mm}=10^{-3}\ \mathrm m$ (aula inicial, p. 10, diap. 19).

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $R$ original | 4,0 ✅ (2) | mm |
| Fator | $10^{-3}$, prefixo mili | m/mm |
| $R$ em SI | A calcular | m |

$$R=4,0\ \mathrm{mm}\times\frac{10^{-3}\ \mathrm m}{1\ \mathrm{mm}}$$

$$\boxed{R=4,0\times10^{-3}\ \mathrm m=0,0040\ \mathrm m}\quad[1]$$

Usar [1] no cálculo do campo.

#### 🟧 [2] Determinar intensidade, direção e sentido de $\vec B$

**Fórmula original (Formulário, p. 1):**

$$B=\frac{\mu_0}{4\pi}\frac{2I}{R}$$

| Símbolo | Valor | Unidade e origem |
|---|---|---|
| $B$ | A calcular | T |
| $\mu_0$ | $4\pi\times10^{-7}$ | N/A² (C1), (Y) |
| $I$ | 5,0 | A ✅ (1) |
| $R$ | $4,0\times10^{-3}$ | m [1] |
| $\pi$ | Constante matemática | Adimensional; cancela-se |

Substituição (X), (Y):

$$B=\frac{4\pi\times10^{-7}\ \mathrm{N/A^2}}{4\pi}\frac{2\times5,0\ \mathrm A}{4,0\times10^{-3}\ \mathrm m}$$

$$B=\frac{10^{-7}\times10}{4,0\times10^{-3}}\frac{\mathrm N}{\mathrm{A\,m}}=\frac{10^{-6}}{4,0\times10^{-3}}\ \mathrm T$$

$$B=0,25\times10^{-3}\ \mathrm T=2,5\times10^{-4}\ \mathrm T$$

Como $1\ \mathrm{mT}=10^{-3}\ \mathrm T$, $B=0,25\ \mathrm{mT}$.

**Direção e sentido:** as linhas de campo são circunferências centradas no eixo do fio, em planos perpendiculares a este (sebenta, p. 4, diap. 16–17). Pela regra da mão direita de preensão: polegar no sentido da corrente (para cima), dedos a contornar o fio. No lado direito, onde está o protão, os dedos apontam para dentro do papel (⊗). O campo é tangente à circunferência nesse ponto e perpendicular ao plano $xy$. Não aponta para o fio.

**Resposta a) [2]:** $\boxed{B=0,25\ \mathrm{mT}}$, direção $zz$, sentido para dentro da folha (⊗). Coincide com o módulo do professor; a orientação foi completada. Na convenção cartesiana destra usual, com $+x$ para a direita e $+y$ para cima, $+z$ sai da folha, pelo que $\vec B=-2,5\times10^{-4}\hat{\mathbf z}\ \mathrm T$. O enunciado desenha $zz$ com uma cruz mas sem sinal explícito; o sentido físico inequívoco é para dentro da folha.

### Alínea b) Força magnética exercida sobre o protão

#### 🟧 [3] Determinar o ângulo entre velocidade e campo

**Relação geométrica:** $\vec v\perp\vec B\Rightarrow\theta=90^\circ=\pi/2\ \mathrm{rad}$. É o ângulo entre os vetores da fórmula $\vec F_m=q\vec v\times\vec B$ (Formulário, p. 1).

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $\vec v$ | $1,5\times10^3$ para cima ✅ (3), (4) | m/s |
| $\vec B$ | $2,5\times10^{-4}$ para dentro [2] | T |
| $\theta$ | A determinar | rad (ou °) |

A velocidade está no plano da folha e o campo é perpendicular a este. Portanto:

$$\boxed{\theta=90^\circ=\frac{\pi}{2}\ \mathrm{rad},\quad\sin\theta=1}\quad[3]$$

A velocidade é paralela à corrente, mas não ao campo magnético! Usar [3] no módulo da força.

#### 🟧 [4] Calcular intensidade, direção e sentido da força magnética

**Fórmula original (Formulário, p. 1):**

$$\vec F_m=q\vec v\times\vec B$$

Pela definição matemática de produto vetorial (sebenta, p. 2, diap. 7):

$$F_m=|q|vB\sin\theta$$

| Símbolo | Valor | Unidade e origem |
|---|---|---|
| $F_m$ | A calcular | N |
| $q$ | $+1,60217653\times10^{-19}$ | C (C2) |
| $v$ | $1,5\times10^3$ | m/s ✅ (3) |
| $B$ | $2,5\times10^{-4}$ | T [2] |
| $\theta$ | 90° | [3], seno = 1 |

$$F_m=(1,60217653\times10^{-19}\ \mathrm C)(1,5\times10^3\ \mathrm{m/s})(2,5\times10^{-4}\ \mathrm T)\sin90^\circ$$

$$F_m=(1,60217653\times1,5\times2,5)\times10^{-19+3-4}\ \mathrm N$$

$$F_m=6,0081619875\times10^{-20}\ \mathrm N\approx6,0\times10^{-20}\ \mathrm N$$

**Direção e sentido:** regra da mão direita do produto vetorial: indicador segundo $\vec v$ (para cima), dedo médio segundo $\vec B$ (para dentro da folha), polegar indica $\vec v\times\vec B$ (para a esquerda). Como $q>0$, mantém-se esse sentido. Se fosse um eletrão, inverter-se-ia.

Confirmação algébrica, usando uma base cartesiana destra ($\hat x$ direita, $\hat y$ cima, $\hat z$ fora do papel): $\hat y\times(-\hat z)=-\hat x$. Logo, a força é dirigida para o fio, e não para dentro da folha.

**Resposta b) [4]:** $\boxed{\vec F_m\approx-6,0\times10^{-20}\hat{\mathbf x}\ \mathrm N}$. Intensidade positiva $6,0\times10^{-20}$ N, direção $xx$, sentido negativo, para o fio. Coincide com o professor. Conservar o valor não arredondado para c).

### Alínea c) Campo elétrico necessário

#### 🟧 [5] Determinar a força elétrica que impede o desvio

**Fórmulas originais (Formulário, p. 1):**

$$\sum_i\vec F_i=m\vec a$$

$$\vec F_{em}=q\vec E+q\vec v\times\vec B,\qquad \vec F_e=q\vec E$$

A direção inicial da velocidade é paralela ao fio. Para não se desviar é necessário $a_x=a_z=0$. Na solução de compensação total (Z), (W), também $a_y=0$, e a força resultante é nula.

| Símbolo | Valor | Unidade e origem |
|---|---|---|
| $\sum_i\vec F_i$, $\vec F_{em}$ | $\vec0$ | N, condição de compensação (Z), (W) |
| $m$ | $1,673\times10^{-27}$ | kg (C3), multiplica zero |
| $\vec a$ | $\vec0$ | m/s², condição (W) |
| $i$ | Elétrica e magnética | Índice, (Z) |
| $\vec F_m$ | $-6,0081619875\times10^{-20}\hat x$ | N [4] |
| $\vec F_e$ | A calcular | N |
| $q$ | $+1,60217653\times10^{-19}$ | C (C2) |
| $\vec E$ | A calcular em [6] | N/C |
| $\vec v$ | $1,5\times10^3\hat y$ | m/s ✅ (3), (4) |
| $\vec B$ | $2,5\times10^{-4}$ para dentro | T [2] |

Pela segunda lei de Newton, $\sum_i\vec F_i=m\vec0=\vec0$. Pelas duas parcelas da força de Lorentz:

$$\vec F_e+\vec F_m=\vec0\quad\Rightarrow\quad\vec F_e=-\vec F_m$$

Substituição e cálculo:

$$\vec F_e=-(-6,0081619875\times10^{-20}\hat x\ \mathrm N)$$

$$\boxed{\vec F_e=+6,0081619875\times10^{-20}\hat x\ \mathrm N}\quad[5]$$

A força elétrica aponta para a direita, afastando o protão do fio. A força magnética não desaparece: a soma das forças é que se anula. Utilizar [5] para obter o campo elétrico.

#### 🟧 [6] Calcular intensidade, direção e sentido de $\vec E$

**Fórmula original (Formulário, p. 1):**

$$\vec F_e=q\vec E$$

Isolando $\vec E$ (possível porque $q\ne0$):

$$\vec E=\frac{\vec F_e}{q}$$

| Símbolo | Valor | Unidade e origem |
|---|---|---|
| $\vec E$ | A calcular | N/C |
| $\vec F_e$ | $+6,0081619875\times10^{-20}\hat x$ | N [5] |
| $q$ | $+1,60217653\times10^{-19}$ | C (C2) |

$$\vec E=\frac{+6,0081619875\times10^{-20}\hat x\ \mathrm N}{+1,60217653\times10^{-19}\ \mathrm C}$$

$$\vec E=+3,75\times10^{-1}\hat x\ \mathrm{N/C}$$

**Resposta c) [6]:** $\boxed{\vec E=+0,375\hat{\mathbf x}\ \mathrm{N/C}}$. Intensidade 0,375 N/C, direção $xx$, sentido positivo, para a direita (afastando-se do fio). Como o protão tem carga positiva, a força elétrica tem o mesmo sentido do campo elétrico. Coincide com o professor. A dois algarismos significativos, $E\approx0,38$ N/C; mantemos 0,375 para comparação.

**Atalho deduzido, não uma fórmula independente:** sob compensação total, $q\vec E+q\vec v\times\vec B=\vec0$. Dividir por $q\ne0$ dá $\vec E=-\vec v\times\vec B$. Em módulo, $E=vB\sin\theta$. Aqui $E=(1,5\times10^3\ \mathrm{m/s})(2,5\times10^{-4}\ \mathrm T)\times1=0,375\ \mathrm{N/C}$. A carga cancela-se, mas a sua natureza é importante para saber os sentidos de cada força. Esta verificação usa [2], [3] e ✅ (3), e as condições (Z), (W).

## 7. Verificação e interpretação

- Campo: $(\mathrm{N/A^2})(\mathrm A)/\mathrm m=\mathrm{N/(A\,m)}=\mathrm T$.
- Força magnética: $\mathrm C\,(\mathrm{m/s})\,\mathrm T=\mathrm N$ porque $1\ \mathrm A=1\ \mathrm{C/s}$.
- Campo elétrico: $\mathrm N/\mathrm C$, como esperado.
- A intensidade de um vetor não é negativa. O sinal negativo de $F_{m,x}$ indica sentido para a esquerda, não intensidade negativa.
- $\vec B$ entra na folha; $\vec v$ aponta para cima; $\vec F_m$ aponta para a esquerda; $\vec F_e$ e $\vec E$ apontam para a direita.
- Compensação: $(-6,0081619875+6,0081619875)\times10^{-20}\hat x\ \mathrm N=\vec0$. Assim $\vec a=\vec0$ e o protão mantém a velocidade inicial, a distância ao fio e o campo magnético que sente, no modelo ideal. Sem o campo elétrico sofreria desvio.
- Não se deve usar $\theta=0$ por a velocidade ser paralela ao fio: o ângulo da força magnética é entre velocidade e campo, não velocidade e corrente.
- Um fio real finito, campos externos, variação da corrente ou outras forças exigiriam reavaliar a compensação. Não foram fornecidos dados para esse modelo mais completo.

## 8. Resumo para o exame

| Matéria / excerto-chave | Fórmula original (p. 1 do formulário) | Hipóteses / ideia |
|---|---|---|
| Campo de «fio reto e longo» | $B=\frac{\mu_0}{4\pi}\frac{2I}{R}$ | (X), (Y); regra da mão direita de preensão |
| «protão» em movimento num campo | $\vec F_m=q\vec v\times\vec B$ | Produto vetorial, ângulo entre $\vec v$ e $\vec B$ |
| «viaje sempre paralelo» | $\sum_i\vec F_i=m\vec a$, $\vec F_{em}=q\vec E+q\vec v\times\vec B$, $\vec F_e=q\vec E$ | (Z), (W); anular forças transversais, compensação total no modelo adotado |

| Alínea | Intensidade | Direção | Sentido |
|---|---|---|---|
| a) [2] | 0,25 mT | $zz$ | Para dentro da folha ⊗ |
| b) [4] | $6,0\times10^{-20}$ N | $xx$ | Negativo, para o fio |
| c) [6] | 0,375 N/C | $xx$ | Positivo, para longe do fio |

**O que memorizar:** a corrente cria um campo magnético circular; a força magnética é perpendicular à velocidade e ao campo; numa carga positiva, a força elétrica aponta no sentido de $\vec E$; para compensação total, as duas forças têm o mesmo módulo e sentidos opostos. Distinguir sempre módulo, direção e sentido.

## 9. Utilização no VS Code

Manter este ficheiro e `Esquema_Exercicio.png` na mesma pasta. Abrir o `.md` e carregar em `Ctrl + Shift + V` para pré-visualização Markdown (ativar a extensão de matemática se necessário). A imagem usa caminho relativo e as equações utilizam delimitadores `$...$` e `$$...$$`. O ZIP contém ambos com os nomes correspondentes. A estrutura e os caminhos foram verificados no ambiente de criação; não foi possível testar diretamente o VS Code instalado no computador do utilizador.
