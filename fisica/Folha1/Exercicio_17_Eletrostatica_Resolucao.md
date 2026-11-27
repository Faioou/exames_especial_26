# Exercício 17 — Eletrostática | Campo elétrico, força e trabalho

![Esboço visual](Esquema_Exercicio_17_Eletrostatica.png)

**Temática 1 — Cargas, campos e potencial eletrostático (aulas 2 e 3).**

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «encontra-se no ar ($\varepsilon_{ar}\simeq\varepsilon_{vácuo}$)» | ✅ (1) Meio aproximadamente equivalente ao vácuo. | Podemos utilizar a constante de Coulomb do formulário. |
| «$q_1=2$ nC» | ✅ (2) $q_1=+2\,\mathrm{nC}$, vértice inferior esquerdo. | Campo de uma carga pontual positiva: afasta-se da carga. |
| «$q_2=-2$ nC» | ✅ (3) $q_2=-2\,\mathrm{nC}$, vértice inferior direito. | Campo de uma carga pontual negativa: aponta para a carga. |
| «$q_3=4$ nC» | ✅ (4) $q_3=+4\,\mathrm{nC}$, vértice superior. | Campo de uma carga pontual positiva. |
| «o triângulo é equilátero»; «4 cm» (figura) | ✅ (5) Lado $L=4\,\mathrm{cm}$; três lados iguais. | Geometria: calcular a altura, as distâncias ao ponto médio e ao centro. As distâncias entram ao quadrado no campo e em primeira potência no potencial. |
| «no ponto médio da base do triângulo, o campo elétrico criado por cada carga e o campo elétrico resultante» | ✅ (6) Ponto de observação $M$, a meio da base. | Calcular os campos de cada fonte e somá-los vetorialmente; não somar simplesmente os módulos. |
| «$q_4=-\frac23\times10^{-3}$ C colocada no ponto médio» | ✅ (7) Carga de prova negativa $q_4=-\frac23\times10^{-3}\,\mathrm C$. | A força obedece a $\vec F=q_4\vec E$; sendo negativa, o seu sentido é oposto ao campo. |
| «intensidade, direção e sentido da força elétrica» | Pretende-se o módulo e a orientação da força. | Determinar as componentes, o módulo e o ângulo com o semieixo positivo de $x$. |
| «trabalho realizado pela força elétrica [...] desde o ponto médio da base até ao centro do triângulo» | ✅ (8) Posição inicial $M$, posição final $G$, centro do triângulo equilátero. | A força é conservativa; calcular os potenciais nos extremos e utilizar a expressão do trabalho do formulário. |

**Conceito novo — potencial elétrico:** é uma grandeza escalar, medida em volts (J/C). Ao contrário do campo, não tem direção nem sentido. O sinal das cargas entra diretamente no potencial.

## 2. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | As três cargas são pontuais e mantêm-se fixas. | São apresentadas nos vértices; não se indica que mudem de posição. | Aplicação das expressões de Coulomb e do potencial para a mesma distribuição durante todo o deslocamento. |
| (Y) | O ar é aproximado pelo vácuo. | Explicitamente indicado em ✅ (1). | Utilizar $k=8{,}99\times10^9\,\mathrm{N\,m^2/C^2}$. |
| (Z) | Referencial cartesiano: $+x$ para a direita e $+y$ para cima, origem em $M$. | Escolha didática compatível com a figura. | Expressar vetores e medir o ângulo. |
| (U) | O centro é o centro geométrico do triângulo equilátero, interseção das medianas. | Neste triângulo, baricentro, incentro, ortocentro e circuncentro coincidem. | Determinar corretamente a posição final. |
| (T) | A carga $q_4$ não altera a distribuição das cargas fixas; considera-se apenas a força elétrica das três fontes. | O exercício pede a força e o trabalho dessa distribuição. | Excluir o campo próprio de $q_4$ e quaisquer outras forças. |

**Limitação:** não se sabe como a carga é efetivamente transportada até ao centro. Pode ser necessária uma força externa para impor o percurso; o trabalho da força elétrica, contudo, depende apenas das posições inicial e final. Não se assume que a carga percorra espontaneamente a mediana.

### Consulta às sebentas (páginas do PDF)

- `2_3_aulas_cargas_campos_potencial.pdf`, p. 5, diapositivos 9–10: atração/repulsão e constante de Coulomb.
- p. 7, diapositivos 13–14: sobreposição de forças e definição de campo elétrico.
- p. 8, diapositivos 15–16: campo de cargas pontuais e soma vetorial dos campos.
- p. 14, diapositivos 27–28: natureza conservativa da força elétrica, energia potencial e potencial escalar.
- p. 15, diapositivo 29: potencial de uma carga pontual e diferença de potencial.

## 3. Fórmulas do formulário, respetivos símbolos e SI

Todas as fórmulas físicas de partida estão na **página 1 do `Formulário.pdf`**; a constante $k$ está na página 2. As relações geométricas e trigonométricas são matemática auxiliar, não novas fórmulas físicas.

### F1 — Campo elétrico de uma carga pontual

Expressão original do formulário:

$$|\vec E|=k\frac{q}{r^2}$$

Como a expressão dá o módulo, o numerador é entendido como $|q|$; o sinal determina o sentido do vetor, conforme a sebenta (p. 8). Justificação: ✅ (2)–(6), hipóteses (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E$ | Campo elétrico | N/C ou V/m |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga que produz o campo | C |
| $r$ | Distância da carga ao ponto de observação | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec E_1,\vec E_2,\vec E_3$ | N/C | N/C | a calcular [7], [8] |
| $k$ | N·m²/C² | N·m²/C² | $8{,}99\times10^9$, formulário p. 2, (Y) |
| $q_1,q_2,q_3$ | C | C | a converter [2], [3], [4], ✅ (2)–(4) |
| $r_1,r_2,r_3$ | m | m | a calcular [5], [6], ✅ (5), (6) |

### F2 — Força elétrica

$$\vec F=q\vec E$$

Justificação: ✅ (7) e pedido de força; (X), (T). O campo devido às três cargas é a soma vetorial (sebenta p. 8). Aplicando F2 a cada interação e somando, obtém-se $\vec F_{total}=q_4(\vec E_1+\vec E_2+\vec E_3)$.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga que sofre a força | C |
| $\vec E$ | Campo no local da carga | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F$ | N | N | a calcular [10] |
| $q_4$ | C | C | $-\frac23\times10^{-3}$, ✅ (7), já SI |
| $\vec E$ | N/C | N/C | a calcular [9] |

### F3 — Potencial elétrico de uma carga pontual

$$V=k\frac{q}{r}$$

Justificação: ✅ (2)–(5), (8); (X), (Y), (U), (T). Usar o sinal de $q$. A soma dos potenciais decorre da linearidade da energia/interação e da soma dos campos: o trabalho total é a soma dos trabalhos individuais; pela F4 e pela referência comum $V(\infty)=0$, o potencial total é a soma algébrica dos potenciais individuais. Ver sebenta pp. 14–15.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $V$ | Potencial elétrico | V |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga fonte com sinal | C |
| $r$ | Distância da fonte ao ponto | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_M,V_G$ | V | V | a calcular [13], [14] |
| $k$ | N·m²/C² | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $q_1,q_2,q_3$ | C | C | a converter [2]–[4] |
| $r_{iM}$ | m | m | a calcular [5], [6] |
| $r_{iG}$ | m | m | a calcular [12] |

### F4 — Trabalho da força elétrica

$$W_{A\to B}=q(V_A-V_B)$$

Justificação: ✅ (7), (8); (X), (T), (U). Aqui $A=M$ e $B=G$. O sinal da diferença é **inicial menos final**, porque se pede o trabalho da força elétrica, não a variação da energia potencial.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $W_{A\to B}$ | Trabalho da força elétrica | J |
| $q$ | Carga deslocada | C |
| $V_A,V_B$ | Potenciais inicial e final | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $W_{M\to G}$ | J | J | a calcular [15] |
| $q_4$ | C | C | $-\frac23\times10^{-3}$, ✅ (7) |
| $V_M,V_G$ | V | V | a calcular [13], [14] |

## 4. Tabelas por objeto — dados de partida

As conversões encontram-se demonstradas na resolução. Até serem executadas, os valores derivados são indicados como «a calcular».

### Triângulo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Lado | $L$ | 4 cm ✅ (5) | cm → m | a calcular [1] |
| Meia base | $r_{1M}=r_{2M}$ | ponto médio ✅ (6) | dividir o lado por 2 | a calcular [5] |
| Altura | $h=r_{3M}$ | equilátero ✅ (5) | Pitágoras | a calcular [6] |
| Distância ao centro | $r_G$ | centro ✅ (8), (U) | geometria | a calcular [12] |

### Carga 1 (esquerda)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_1$ | +2 nC ✅ (2) | nC → C | a calcular [2] |
| Campo em M | $\vec E_1$ | (Z), ✅ (6) | F1 | a calcular [7] |

### Carga 2 (direita)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_2$ | −2 nC ✅ (3) | nC → C | a calcular [3] |
| Campo em M | $\vec E_2$ | (Z), ✅ (6) | F1 | a calcular [7] |

### Carga 3 (vértice superior)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_3$ | +4 nC ✅ (4) | nC → C | a calcular [4] |
| Campo em M | $\vec E_3$ | (Z), ✅ (6) | F1 | a calcular [8] |

### Carga de prova

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_4$ | $-\frac23\times10^{-3}$ C ✅ (7) | já SI | $-\frac23\times10^{-3}$ C |
| Força | $\vec F$ | em M, (T) | F2 | a calcular [10] |
| Ângulo | $\theta$ | (Z) | trigonometria | a calcular [11] |
| Trabalho | $W$ | M → G ✅ (8) | F4 | a calcular [15] |

## 5. Resolução sequencial

### Alínea a) — Representação dos campos elétricos em M

#### 🟧 [1] Converter o lado do triângulo

**Relação de unidades:** $1\,\mathrm{cm}=10^{-2}\,\mathrm m$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $L$ original | cm | 4, ✅ (5) |
| $L$ em SI | m | a calcular |

$$L=4\times10^{-2}\,\mathrm m=\boxed{0{,}04\,\mathrm m}$$

Usar [1] nas distâncias.

#### 🟧 [2], [3], [4] Converter individualmente as cargas

**Relação de unidades:** $1\,\mathrm{nC}=10^{-9}\,\mathrm C$. O prefixo não altera o sinal.

| Símbolo | Unidade SI | Valor original | Valor em SI |
|---|---|---|---|
| $q_1$ | C | +2 nC ✅ (2) | a calcular [2] |
| $q_2$ | C | −2 nC ✅ (3) | a calcular [3] |
| $q_3$ | C | +4 nC ✅ (4) | a calcular [4] |

$$[2]\quad q_1=+2\times10^{-9}\,\mathrm C$$

$$[3]\quad q_2=-2\times10^{-9}\,\mathrm C$$

$$[4]\quad q_3=+4\times10^{-9}\,\mathrm C$$

As três cargas vão ser usadas em F1 e F3.

#### 🟧 [5] Distâncias das cargas da base a M

**Relação geométrica:** $r_{1M}=r_{2M}=L/2$ (ponto médio ✅ (6)).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $L$ | m | 0,04 [1] |
| $r_{1M},r_{2M}$ | m | a calcular |

$$r_{1M}=r_{2M}=\frac{0{,}04\,\mathrm m}{2}=\boxed{0{,}020\,\mathrm m}$$

A igualdade das distâncias e dos módulos de $q_1,q_2$ implica campos de módulos iguais.

#### 🟧 [6] Altura do triângulo

**Relação geométrica:** $L^2=h^2+(L/2)^2$; pelo teorema de Pitágoras.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $L$ | m | 0,04 [1] |
| $L/2$ | m | 0,020 [5] |
| $h=r_{3M}$ | m | a calcular |

$$h=\sqrt{(0{,}04\,\mathrm m)^2-(0{,}020\,\mathrm m)^2}=\sqrt{0{,}0012\,\mathrm{m^2}}=\boxed{0{,}03464101615\,\mathrm m}$$

Logo $h=\sqrt3 L/2$. Usar a forma exata nos cálculos seguintes.

#### 🟧 [7] Campos das cargas 1 e 2

**Fórmula original (F1, formulário p. 1):** $|\vec E|=kq/r^2$ (módulo: $q\mapsto|q|$). ✅ (2), (3), (6); (X), (Y), (Z).

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $\lvert q_1 \rvert,\lvert q_2 \rvert$ | C | $2\times10^{-9}$, [2], [3] |
| $r_{1M},r_{2M}$ | m | 0,020 [5] |
| $\lvert \vec E_1 \rvert,\lvert \vec E_2 \rvert$ | N/C | a calcular |

$$|\vec E_1|=|\vec E_2|=\frac{(8{,}99\times10^9\,\mathrm{N\,m^2/C^2})(2\times10^{-9}\,\mathrm C)}{(0{,}020\,\mathrm m)^2}=\frac{17{,}98}{0{,}0004}\,\mathrm{N/C}=44950\,\mathrm{N/C}$$

Sentidos: $q_1>0$ e M está à sua direita, logo o campo afasta-se de $q_1$ para a direita. $q_2<0$ e M está à sua esquerda, logo o campo aponta para $q_2$, também para a direita. O sinal negativo da carga fonte não significa automaticamente campo no sentido negativo de $x$.

$$\boxed{\vec E_1=\vec E_2=44950\,\vec e_x\,\mathrm{N/C}}$$

#### 🟧 [8] Campo da carga 3

**Fórmula original (F1, p. 1):** $|\vec E|=kq/r^2$; usar o módulo. ✅ (4)–(6); (X), (Y), (Z).

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $q_3$ | C | $4\times10^{-9}$ [4] |
| $r_{3M}$ | m | $\sqrt{0{,}0012}$ [6] |
| $\lvert \vec E_3 \rvert$ | N/C | a calcular |

$$|\vec E_3|=\frac{(8{,}99\times10^9)(4\times10^{-9})}{0{,}0012}\,\mathrm{N/C}=29966{,}6667\,\mathrm{N/C}$$

Como $q_3>0$ e M está abaixo dela, o campo aponta para baixo, sentido $-y$.

$$\boxed{\vec E_3=-29966{,}6667\,\vec e_y\,\mathrm{N/C}}$$

#### 🟧 [9] Campo resultante — soma vetorial

**Fórmula de partida:** $\vec F=q\vec E$ (F2, p. 1); somando as forças de uma carga de prova e dividindo pela mesma carga não nula resulta $\vec E_{total}=\vec E_1+\vec E_2+\vec E_3$. Sobreposição: sebenta p. 8, diapositivos 15–16.

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $\vec E_1,\vec E_2$ | N/C | $44950\vec e_x$ cada [7] |
| $\vec E_3$ | N/C | $-29966{,}6667\vec e_y$ [8] |
| $\vec E_{total}$ | N/C | a calcular |

$$\begin{aligned}\vec E_{total}&=44950\vec e_x+44950\vec e_x-29966{,}6667\vec e_y\\&=89900\vec e_x-29966{,}6667\vec e_y\end{aligned}$$

**Resposta a):**

$$\boxed{\vec E_{total}=(89900\vec e_x-29966{,}6667\vec e_y)\,\mathrm{N/C}}$$

No esquema inicial, $\vec E_1$ e $\vec E_2$ apontam para a direita, $\vec E_3$ aponta para baixo e a resultante aponta obliquamente para a direita e para baixo (4.º quadrante). A relação entre as componentes é exatamente $|E_x|/|E_y|=3$; por isso, a resultante é mais horizontal do que vertical. A resposta impressa não apresenta valores para esta alínea.

### Alínea b) — Força sobre a carga negativa

#### 🟧 [10] Vetor e intensidade da força

**Fórmula original (F2, p. 1):** $\vec F=q\vec E$. ✅ (7); (T), (Z). O módulo resulta de Pitágoras aplicado às componentes ortogonais.

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $q_4$ | C | $-\frac23\times10^{-3}$ ✅ (7) |
| $\vec E$ | N/C | $(89900\vec e_x-29966{,}6667\vec e_y)$ [9] |
| $F_x,F_y$ | N | a calcular |
| $\lvert \vec F \rvert$ | N | a calcular |

$$\begin{aligned}\vec F&=\left(-\frac23\times10^{-3}\,\mathrm C\right)\left(89900\vec e_x-29966{,}6667\vec e_y\right)\,\mathrm{N/C}\\&=(-59{,}9333333\vec e_x+19{,}9777778\vec e_y)\,\mathrm N\end{aligned}$$

$$|\vec F|=\sqrt{(-59{,}9333333\,\mathrm N)^2+(19{,}9777778\,\mathrm N)^2}=\boxed{63{,}17528\,\mathrm N}$$

O sinal negativo de $q_4$ inverte **todas** as componentes do campo. A força aponta para cima e para a esquerda (2.º quadrante).

#### 🟧 [11] Ângulo da força

**Relação trigonométrica:** $\tan\alpha=|F_y|/|F_x|$, em que $\alpha$ é o ângulo agudo com o semieixo negativo de $x$. Como a força está no 2.º quadrante, $\theta=180^\circ-\alpha$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_x$ | N | N | −59,9333333 [10] |
| $F_y$ | N | N | +19,9777778 [10] |
| $\alpha,\theta$ | rad | graus | a calcular |

$$\alpha=\arctan\left(\frac{19{,}9777778}{59{,}9333333}\right)=\arctan(1/3)=18{,}4349488^\circ$$

$$\theta=180^\circ-18{,}4349488^\circ=\boxed{161{,}5650512^\circ}$$

**Resposta b):** $\boxed{|\vec F|\simeq63{,}18\,\mathrm N;\quad\theta\simeq161{,}6^\circ}$, medido no sentido anti-horário desde $+x$; direção oblíqua, sentido para a esquerda e para cima.

**Comparação:** o professor indica 63,24 N e 161,6°. Usando $k\simeq9{,}0\times10^9$ em vez de $8{,}99\times10^9$ do formulário, obtém-se $\sqrt{60^2+20^2}=63{,}24555\,\mathrm N$ (aproximadamente 63,25 N, ou 63,24 N por truncamento). O ângulo não muda. A diferença é compatível com a aproximação da constante de Coulomb e o arredondamento/truncamento.

### Alínea c) — Trabalho da força elétrica de M até G

O campo não é uniforme, pelo que não se deve multiplicar a força inicial pela distância percorrida como se fosse constante. Usamos os potenciais dos extremos.

#### 🟧 [12] Distância das três cargas ao centro G

O centro de um triângulo equilátero é equidistante dos vértices. Não é o ponto médio da altura! Para o demonstrar, seja $y_G=MG$. Pela simetria, G está na mediana vertical. A distância de G ao vértice superior é $h-y_G$ e a distância ao vértice esquerdo é $\sqrt{(L/2)^2+y_G^2}$.

**Relação geométrica:** $(h-y_G)^2=(L/2)^2+y_G^2$ (equidistância e Pitágoras).

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $h$ | m | $\sqrt{0{,}0012}$ [6] |
| $L/2$ | m | 0,020 [5] |
| $y_G$ | m | a calcular |
| $r_G=r_{1G}=r_{2G}=r_{3G}$ | m | a calcular |

$$\begin{aligned}h^2-2hy_G+y_G^2&=(L/2)^2+y_G^2\\2hy_G&=h^2-(L/2)^2\\y_G&=\frac{0{,}0012-0{,}0004}{2\sqrt{0{,}0012}}\,\mathrm m=0{,}01154700538\,\mathrm m=\frac h3\end{aligned}$$

$$r_G=h-y_G=\frac{2h}{3}=\boxed{0{,}02309401077\,\mathrm m}$$

Conferência geométrica: $MG=1{,}1547\,\mathrm{cm}$ e $q_3G=2{,}3094\,\mathrm{cm}$. As outras duas distâncias a G têm o mesmo módulo. Agora é possível calcular os potenciais.

#### 🟧 [13] Potencial elétrico no ponto médio M

**Fórmula original (F3, p. 1):** $V=kq/r$. Aplicação individual e soma escalar (ver secção 3). ✅ (2)–(6), (8); (X), (Y), (T).

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $q_1,q_2,q_3$ | C | $+2,-2,+4$ × $10^{-9}$ [2]–[4] |
| $r_{1M},r_{2M}$ | m | 0,020 [5] |
| $r_{3M}$ | m | $\sqrt{0{,}0012}$ [6] |
| $V_{1M},V_{2M},V_{3M},V_M$ | V | a calcular |

$$V_{1M}=\frac{(8{,}99\times10^9)(2\times10^{-9})}{0{,}020}\,\mathrm V=899\,\mathrm V$$

$$V_{2M}=\frac{(8{,}99\times10^9)(-2\times10^{-9})}{0{,}020}\,\mathrm V=-899\,\mathrm V$$

$$V_{3M}=\frac{(8{,}99\times10^9)(4\times10^{-9})}{\sqrt{0{,}0012}}\,\mathrm V=1038{,}075784\,\mathrm V$$

$$V_M=899-899+1038{,}075784=\boxed{1038{,}075784\,\mathrm V}$$

Os potenciais das cargas 1 e 2 anulam-se. **Não confundir com o campo:** em M, esses dois campos somam-se em vez de se anularem.

#### 🟧 [14] Potencial elétrico no centro G

**Fórmula original (F3, p. 1):** $V=kq/r$. Aplicação individual e soma escalar; (X), (Y), (U), (T).

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $q_1,q_2,q_3$ | C | $+2,-2,+4$ × $10^{-9}$ [2]–[4] |
| $r_{1G},r_{2G},r_{3G}$ | m | $2\sqrt{0{,}0012}/3$ [12] |
| $V_{1G},V_{2G},V_{3G},V_G$ | V | a calcular |

$$\begin{aligned}V_{1G}&=\frac{17{,}98}{2\sqrt{0{,}0012}/3}\,\mathrm V=778{,}556838\,\mathrm V\\V_{2G}&=\frac{-17{,}98}{2\sqrt{0{,}0012}/3}\,\mathrm V=-778{,}556838\,\mathrm V\\V_{3G}&=\frac{35{,}96}{2\sqrt{0{,}0012}/3}\,\mathrm V=1557{,}113676\,\mathrm V\end{aligned}$$

$$V_G=778{,}556838-778{,}556838+1557{,}113676=\boxed{1557{,}113676\,\mathrm V}$$

A aproximação à carga positiva superior aumenta o potencial.

#### 🟧 [15] Trabalho da força elétrica

**Fórmula original (F4, p. 1):** $W_{A\to B}=q(V_A-V_B)$. ✅ (7), (8); (X), (T), (U).

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $q_4$ | C | $-\frac23\times10^{-3}$ ✅ (7) |
| $V_M$ | V | 1038,075784 [13] |
| $V_G$ | V | 1557,113676 [14] |
| $W_{M\to G}$ | J | a calcular |

$$\begin{aligned}W_{M\to G}&=\left(-\frac23\times10^{-3}\,\mathrm C\right)(1038{,}075784-1557{,}113676)\,\mathrm V\\&=\left(-\frac23\times10^{-3}\right)(-519{,}037892)\,\mathrm J\\&=\boxed{+0{,}3460252613\,\mathrm J}\end{aligned}$$

**Resposta c):** $\boxed{W_{M\to G}\simeq+0{,}346\,\mathrm J\simeq+0{,}35\,\mathrm J}$. O trabalho é positivo, coerente com a componente vertical da força sobre a carga negativa apontar para cima ao longo da mediana entre M e G.

### Comparação com a solução impressa da alínea c)

O professor indica **0,69 J**, aproximadamente o dobro do resultado. A diferença não é explicável por arredondamento. Para diagnosticar uma possível origem, consideremos, apenas como hipótese alternativa, o ponto H a meio da altura ($MH=h/2$). Este ponto **não é o centro geométrico**.

**Fórmulas originais:** F3, $V=kq/r$; F4, $W=q(V_A-V_B)$, formulário p. 1.

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $q_1,q_2,q_3$ | C | [2]–[4] |
| $r_{3H}$ | m | $h/2$ (hipótese alternativa) |
| $r_{1H},r_{2H}$ | m | iguais por simetria; $\sqrt{(L/2)^2+(h/2)^2}$ |
| $V_H$ | V | a calcular; potenciais de $q_1$ e $q_2$ cancelam |
| $q_4$ | C | ✅ (7) |
| $V_M$ | V | [13] |
| $W_{M\to H}$ | J | a calcular (diagnóstico, não resposta) |

$$V_H=\frac{(8{,}99\times10^9)(4\times10^{-9})}{\sqrt{0{,}0012}/2}\,\mathrm V=2076{,}151568\,\mathrm V$$

$$W_{M\to H}=\left(-\frac23\times10^{-3}\right)(1038{,}075784-2076{,}151568)\,\mathrm J=0{,}69205052\,\mathrm J$$

Este valor coincide, após arredondamento, com o resultado impresso. Assim, uma possível explicação é ter sido utilizado o meio da altura. Não é possível saber se foi esse o raciocínio do professor sem consultar a sua resolução. Mantendo o significado geométrico habitual de «centro», a resposta correta é 0,346 J.

## 6. Verificação e interpretação física

- **Unidades:** $[kq/r^2]=\mathrm{N/C}$, $[qE]=\mathrm N$, $[kq/r]=\mathrm V$, $[qV]=\mathrm J$.
- **Simetria:** os campos das duas cargas da base têm o mesmo módulo e sentido +x; os seus potenciais anulam-se em todos os pontos da mediana vertical.
- **Sinais:** $q_4<0$ inverte o campo. O potencial final é superior ao inicial; como a carga é negativa, o trabalho elétrico é positivo.
- **Verificação independente da intensidade da força:** pela lei de Coulomb do formulário (p. 1), interpretada em módulo, $|F|=k|q_i q_4|/r^2$. Com $k$ da p. 2, cargas [2]–[4] e ✅ (7), distâncias [5]–[6], os módulos das forças horizontais são $29{,}9667\,\mathrm N$ cada (ambas para a esquerda: atração por $q_1$ e repulsão por $q_2$) e o da força vertical é $19{,}9778\,\mathrm N$ (para cima, atração por $q_3$). Soma: $(-59{,}9333\vec e_x+19{,}9778\vec e_y)\,\mathrm N$, igual a [10].
- **Verificação do trabalho pela energia potencial:** fórmula original $E_p=qV$ (formulário p. 1). Com $q_4$ ✅ (7), $V_M$ [13] e $V_G$ [14], obtém-se $E_{p,M}=-0{,}692050523\,\mathrm J$ e $E_{p,G}=-1{,}038075784\,\mathrm J$. A força elétrica é conservativa (sebenta p. 14, diapositivo 27), portanto $W=-\Delta E_p=-(E_{p,G}-E_{p,M})=+0{,}346025261\,\mathrm J$, confirmando [15].

## 7. Resumo para o exame

| Pergunta | O que recordar |
|---|---|
| Matéria? | «cargas», «campo elétrico resultante», «força elétrica» e «trabalho» → eletrostática, aulas 2 e 3. |
| Fórmulas? | Campo de carga pontual, força $\vec F=q\vec E$, potencial de carga pontual e trabalho $q(V_i-V_f)$ — formulário p. 1; $k$ na p. 2. |
| Hipóteses? | Fontes fixas e pontuais, ar ≈ vácuo, referencial escolhido, centro geométrico, campo próprio da carga de prova excluído. |
| a) | Campos 1 e 2 para a direita; campo 3 para baixo; resultante para baixo e direita. |
| b) | 63,18 N, 161,6° em relação a +x; sentido para cima e esquerda. |
| c) | +0,346 J (centro geométrico). O valor impresso 0,69 J corresponde ao cálculo alternativo para o meio da altura. |
| O que memorizar? | Campo é vetor, potencial é escalar. Campo usa $r^2$, potencial usa $r$. Uma carga negativa sofre força oposta ao campo. No equilátero, o centro está a um terço da altura a partir da base. No trabalho elétrico usar potencial inicial menos final. |

**VS Code:** extrair o ZIP, manter o PNG junto do Markdown e abrir a pré-visualização com `Ctrl + Shift + V`. A imagem é referenciada por caminho relativo. 
