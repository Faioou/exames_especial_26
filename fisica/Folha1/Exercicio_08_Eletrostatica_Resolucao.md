# Exercício 8 — Eletrostática: campo elétrico e potencial de duas cargas pontuais

![Esboço visual](Esquema_Exercicio_08_Eletrostatica.png)

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «duas cargas elétricas pontuais, q1 = 2,0 µC» | ✅ (1) $q_1=+2,0\,\mu\mathrm C$ | Campo radial de carga pontual; potencial positivo. |
| «q2 = - 3,0 µC» | ✅ (2) $q_2=-3,0\,\mu\mathrm C$ | Campo radial dirigido para a carga; potencial negativo. |
| «no vácuo» | ✅ (3) meio: vácuo | Utiliza-se a constante de Coulomb do formulário, p. 2. |
| «a 50 cm uma da outra» | ✅ (4) $D=50\,\mathrm{cm}$ | Distância entre fontes, hipotenusa do triângulo. |
| «ponto A, situado a 30 cm da carga q1» | ✅ (5) $r_{1A}=30\,\mathrm{cm}$ | Permite calcular o campo individual de $q_1$ em A. |
| Figura: «90°» no vértice A | ✅ (6) ângulo entre os segmentos A–$q_1$ e A–$q_2$: $90^\circ$ | Pitágoras permite obter $r_{2A}$; os dois campos individuais também são perpendiculares. |
| «Caracterize o vetor do campo elétrico» | Incógnitas: componentes, módulo, direção e sentido em A | Campo de cada carga e soma vetorial. |
| «ponto no eixo das duas cargas em que o potencial é nulo, à esquerda de q1» | ✅ (7) $V_P=0\,\mathrm V$, $x_P<0$ no referencial escolhido | Potenciais escalares com sinais; equação de localização. |
| «ponto B, situado a 25 cm da carga q2»; figura à direita de $q_2$ | ✅ (8) $r_{2B}=25\,\mathrm{cm}$ | Determina também a distância a $q_1$; os campos são colineares. |

### Conceitos novos ou essenciais

- **Campo elétrico**: grandeza vetorial que descreve a força elétrica por unidade de carga de prova positiva. O campo de uma carga positiva aponta para fora da carga; o de uma carga negativa aponta para ela. A seta é desenhada no ponto de observação, e não na carga fonte.
- **Potencial elétrico**: grandeza escalar, medida em volt, relacionada com a energia potencial por unidade de carga. O sinal da carga fonte é mantido. Não se faz uma soma de setas para obter o potencial.
- **Versor**: vetor sem unidade e de módulo 1, usado apenas para indicar uma direção e um sentido.
- **Sobreposição**: cada carga cria o seu próprio campo; o campo total é a soma vetorial dos campos individuais. Os potenciais, por sua vez, somam-se algebricamente.

**Sebenta consultada:** `2_3_aulas_cargas_campos_potencial.pdf`, p. 7 (diapositivo 14: definição de campo), p. 8 (diapositivos 15–16: campo de cargas pontuais, sentidos e sobreposição), p. 14 (diapositivo 28: potencial como escalar) e p. 15 (diapositivo 29: potencial de uma carga pontual).

## 2. Hipóteses e limitações

| Referência | Hipótese ou escolha | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Cargas fontes fixas, pontuais, sem outros campos | O enunciado fornece duas cargas pontuais em posições definidas | Aplicar campo e potencial individuais e sobreposição |
| (Y) | Origem em $q_1$, eixo $+x$ para a direita e $+y$ para cima | Compatível com a figura; o referencial absoluto não é imposto | Expressar componentes e a coordenada de P |
| (Z) | Potencial de referência nulo no infinito | Convenção implícita na fórmula $V=kq/r$ do formulário | Dar significado à condição $V_P=0$ |

O ângulo reto em A, o vácuo e a posição de B à direita de $q_2$ são dados do problema, não hipóteses. Não é necessário conhecer uma carga de prova para calcular o campo. As setas no desenho inferior são qualitativas, não representam uma escala de distâncias ou módulos.

## 3. Fórmulas do formulário e unidades

### F1 — Campo elétrico de uma carga pontual

**Expressão original:** Formulário.pdf, p. 1, primeira linha (a letra $q$ designa a carga fonte):

$$|\vec E|=k\frac{q}{r^2}$$

Para um módulo, a carga no numerador tem de ser tomada em valor absoluto: $E=k|q|/r^2$. O sinal determina o sentido. Isto evita atribuir um módulo negativo à carga $q_2$. Justificação: ✅ (1), (2), (3), (4), (5), (6), (8); hipótese (X). A sebenta, p. 8, explica a soma vetorial; a expressão original calcula um campo individual, não o campo total automaticamente.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E$ | Campo elétrico individual | N/C ou V/m |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga fonte | C |
| $r$ | Distância positiva entre fonte e ponto | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$ — Formulário, p. 2 |
| $q_1,q_2$ | C | C | ✅ (1), (2); conversão a calcular [1] |
| $r_{1A},r_{2A},r_{1B},r_{2B}$ | m | m | ✅ (4), (5), (6), (8); [1], [2] a calcular |
| $E_{1A},E_{2A},E_{1B},E_{2B}$ | N/C | N/C | a calcular [4], [5], [9], [10] |

### F2 — Potencial elétrico de uma carga pontual

**Expressão original:** Formulário.pdf, p. 1, segunda linha; sebenta p. 15, diapositivo 29.

$$V=k\frac{q}{r}$$

Justificação: ✅ (1), (2), (3), (4), (7); (X), (Y), (Z). Ao contrário da expressão do módulo do campo, aqui $q$ conserva o sinal. A soma dos potenciais segue da linearidade da diferença de potencial (integral do campo, diapositivo 29) e da sobreposição dos campos (diapositivos 15–16), com a mesma referência no infinito.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Potencial criado por uma carga | V |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga fonte, com sinal | C |
| $r$ | Distância à carga | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_P$ | V | V | $0$, ✅ (7) |
| $V_{1P},V_{2P}$ | V | V | expressões dependentes de $x_P$, a calcular [8] |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$ (p. 2); será cancelado |
| $q_1,q_2$ | C | C | ✅ (1), (2), conversão [1] |
| $r_{1P},r_{2P},x_P$ | m | m | a calcular [8], com $x_P<0$ |

### Relações matemáticas e deduções (não são novas fórmulas físicas)

Pitágoras, componentes cartesianas, soma vetorial, módulo e tangente. A partir de F1 e dos sentidos dados na sebenta, escreve-se $\vec E_i=E_i\hat u_i$, em que $\hat u_i$ aponta no sentido do campo individual. Depois, $\vec E=\sum_i\vec E_i$ (sobreposição, p. 8). Para o potencial, $V_P=V_{1P}+V_{2P}$ conforme a dedução acima. Não se usa a expressão de campo uniforme, pois as fontes são pontuais.

## 4. Tabelas por objeto e ponto

As operações são registadas, sem antecipar resultados a calcular. Os valores finais serão preenchidos pela sequência da secção 5.

### Carga $q_1$

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_1$ | +2,0 µC ✅ (1) | multiplicar por $10^{-6}$ | a calcular [1] |
| Coordenada | $x_1$ | origem escolhida (Y) | nenhuma | 0 m |
| Distância a A | $r_{1A}$ | 30 cm ✅ (5) | multiplicar por $10^{-2}$ | a calcular [1] |
| Distância a B | $r_{1B}$ | ✅ (4), (8) | $D+r_{2B}$ | a calcular [9] |

### Carga $q_2$

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_2$ | −3,0 µC ✅ (2) | multiplicar por $10^{-6}$ | a calcular [1] |
| Coordenada | $x_2=D$ | 50 cm ✅ (4), (Y) | multiplicar por $10^{-2}$ | a calcular [1] |
| Distância a A | $r_{2A}$ | ✅ (4), (5), (6) | Pitágoras | a calcular [2] |
| Distância a B | $r_{2B}$ | 25 cm ✅ (8) | multiplicar por $10^{-2}$ | a calcular [1] |

### Região A

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ângulo do triângulo | $\angle A$ | 90° ✅ (6) | nenhuma | 90° |
| Coordenadas e versores | $x_A,y_A,\hat u_{1A},\hat u_{2A}$ | (Y), ✅ (4–6) | projeções geométricas | a calcular [3] |
| Campos individuais | $E_{1A},E_{2A}$ | ✅ (1–6) | F1 | a calcular [4–5] |
| Resultante | $\vec E_A,E_A,\theta$ | campos individuais | soma e trigonometria | a calcular [6–7] |

### Região P (à esquerda)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potencial total | $V_P$ | ✅ (7) | condição imposta | 0 V |
| Coordenada | $x_P$ | ✅ (7), (Y) | resolver equação F2 | a calcular [8] |

### Região B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campos individuais | $E_{1B},E_{2B}$ | ✅ (1–4), (8) | F1 | a calcular [9–10] |
| Campo resultante | $\vec E_B,E_B$ | campos opostos | soma vetorial | a calcular [11] |

## 5. Resolução sequencial

### 🟧 [1] — Converter os dados para SI (comum às três alíneas)

**Relações de conversão:** $1\,\mu\mathrm C=10^{-6}\,\mathrm C$; $1\,\mathrm{cm}=10^{-2}\,\mathrm m$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q_1$ | C | C | +2,0 µC, ✅ (1); a converter |
| $q_2$ | C | C | −3,0 µC, ✅ (2); a converter |
| $D$ | m | m | 50 cm, ✅ (4); a converter |
| $r_{1A}$ | m | m | 30 cm, ✅ (5); a converter |
| $r_{2B}$ | m | m | 25 cm, ✅ (8); a converter |

$$q_1=+2,0\times10^{-6}\,\mathrm C,\qquad q_2=-3,0\times10^{-6}\,\mathrm C$$

$$D=50\times10^{-2}=0,50\,\mathrm m$$

$$r_{1A}=30\times10^{-2}=0,30\,\mathrm m,\qquad r_{2B}=25\times10^{-2}=0,25\,\mathrm m$$

**Resultado [1]:** todos os valores estão agora em SI. Estes valores entram nas fórmulas seguintes.

## Alínea a) — Caracterizar o vetor campo elétrico em A

### 🟧 [2] — Distância da carga $q_2$ ao ponto A

**Relação geométrica (Pitágoras):** $D^2=r_{1A}^2+r_{2A}^2$. O ângulo reto está em A (✅ (6)), logo $D$ é a hipotenusa; não se deve subtrair 30 cm a 50 cm diretamente.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $D$ | m | m | 0,50 [1] |
| $r_{1A}$ | m | m | 0,30 [1] |
| $r_{2A}$ | m | m | a calcular |

$$r_{2A}=\sqrt{D^2-r_{1A}^2}=\sqrt{(0,50\,\mathrm m)^2-(0,30\,\mathrm m)^2}$$

$$=\sqrt{0,16\,\mathrm{m^2}}=0,40\,\mathrm m$$

**Resultado [2]:** $r_{2A}=0,40\,\mathrm m$. O triângulo é 30–40–50 cm.

### 🟧 [3] — Determinar as direções e os versores dos campos em A

**Relações geométricas:** escrevendo $A=(x_A,y_A)$ no referencial (Y), temos $r_{1A}^2=x_A^2+y_A^2$ e $r_{2A}^2=(D-x_A)^2+y_A^2$. Subtraindo, obtém-se $x_A=(D^2+r_{1A}^2-r_{2A}^2)/(2D)$. O versor de um vetor não nulo é o próprio vetor dividido pelo seu módulo.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $D$ | m | m | 0,50 [1] |
| $r_{1A}$ | m | m | 0,30 [1] |
| $r_{2A}$ | m | m | 0,40 [2] |
| $x_A,y_A$ | m | m | a calcular |
| $\hat u_{1A},\hat u_{2A},\vec e_x,\vec e_y$ | 1 | 1 | versores dos campos a calcular; eixos (Y) |

$$x_A=\frac{0,50^2+0,30^2-0,40^2}{2\times0,50}\,\mathrm m=0,18\,\mathrm m$$

$$y_A=+\sqrt{0,30^2-0,18^2}\,\mathrm m=0,24\,\mathrm m$$

Escolhemos a raiz positiva porque A está acima do eixo, como mostra a figura. De acordo com a sebenta (p. 8, diapositivo 16):

- $q_1$ positiva: o campo em A afasta-se de $q_1$, apontando para cima e direita.
- $q_2$ negativa: o campo em A aponta **para** $q_2$, isto é, para baixo e direita. Não confundir este versor com o versor geométrico que sai de $q_2$ para A.

$$\hat u_{1A}=\frac{0,18\vec e_x+0,24\vec e_y}{0,30}=0,60\vec e_x+0,80\vec e_y$$

$$\hat u_{2A}=\frac{(0,50-0,18)\vec e_x-0,24\vec e_y}{0,40}=0,80\vec e_x-0,60\vec e_y$$

**Resultado [3]:** $A=(0,18;0,24)\,\mathrm m$ e os dois versores acima. O produto escalar entre eles é $0,60\times0,80-0,80\times0,60=0$, confirmando a perpendicularidade. Vamos agora calcular os módulos.

### 🟧 [4] — Módulo do campo criado por $q_1$ em A

**Fórmula original F1:** $|\vec E|=kq/r^2$ (Formulário, p. 1); para o módulo usa-se $|q|$. ✅ (1), (3), (5); (X).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{1A}$ | N/C | N/C | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $q_1$ | C | C | $+2,0\times10^{-6}$ [1] |
| $r_{1A}$ | m | m | 0,30 [1] |

$$E_{1A}=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(2,0\times10^{-6}\,\mathrm C)}{(0,30\,\mathrm m)^2}$$

$$E_{1A}=\frac{17980}{0,09}\,\mathrm{N/C}=199777,7778\,\mathrm{N/C}$$

**Resultado [4]:** $E_{1A}\approx1,99778\times10^5\,\mathrm{N/C}$, no sentido de $\hat u_{1A}$ [3].

### 🟧 [5] — Módulo do campo criado por $q_2$ em A

**Fórmula original F1:** $|\vec E|=kq/r^2$ (p. 1); para o módulo usa-se $|q|$. ✅ (2), (3), (4–6); (X).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{2A}$ | N/C | N/C | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $q_2$ | C | C | $-3,0\times10^{-6}$ [1] |
| $r_{2A}$ | m | m | 0,40 [2] |

$$E_{2A}=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(3,0\times10^{-6}\,\mathrm C)}{(0,40\,\mathrm m)^2}=\frac{26970}{0,16}\,\mathrm{N/C}$$

**Resultado [5]:** $E_{2A}=168562,5\,\mathrm{N/C}$, no sentido de $\hat u_{2A}$ [3].

### 🟧 [6] — Soma vetorial e componentes do campo resultante

**Fórmula de partida:** F1, Formulário p. 1. Pela sobreposição (sebenta p. 8, diapositivos 15–16), $\vec E_A=E_{1A}\hat u_{1A}+E_{2A}\hat u_{2A}$. ✅ (1–6), (X), (Y).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{1A}$ | N/C | N/C | 199777,7778 [4] |
| $E_{2A}$ | N/C | N/C | 168562,5 [5] |
| $\hat u_{1A}$ | 1 | 1 | $(0,60;0,80)$ [3] |
| $\hat u_{2A}$ | 1 | 1 | $(0,80;-0,60)$ [3] |
| $E_{Ax}, E_{Ay},\vec E_A$ | N/C | N/C | a calcular |

$$\vec E_A=199777,7778(0,60\vec e_x+0,80\vec e_y)+168562,5(0,80\vec e_x-0,60\vec e_y)\quad(\mathrm{N/C})$$

$$E_{Ax}=119866,6667+134850=254716,6667\,\mathrm{N/C}$$

$$E_{Ay}=159822,2222-101137,5=58684,7222\,\mathrm{N/C}$$

**Resultado [6]:** $\vec E_A=(254716,6667\vec e_x+58684,7222\vec e_y)\,\mathrm{N/C}$. Ambas as componentes são positivas; aponta para a direita e ligeiramente para cima.

### 🟧 [7] — Módulo, direção e sentido

**Relações matemáticas** (Pitágoras e tangente): $E_A=\sqrt{E_{Ax}^2+E_{Ay}^2}$ e $\theta=\arctan(E_{Ay}/E_{Ax})$ no primeiro quadrante. Não são fórmulas físicas adicionais. O ângulo é medido a partir do semieixo positivo de x.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{Ax}$ | N/C | N/C | 254716,6667 [6] |
| $E_{Ay}$ | N/C | N/C | 58684,7222 [6] |
| $E_A$ | N/C | N/C | a calcular |
| $\theta$ | rad (adimensional) | graus | a calcular |

$$E_A=\sqrt{(254716,6667)^2+(58684,7222)^2}\,\mathrm{N/C}=261389,5118\,\mathrm{N/C}$$

$$\theta=\arctan\left(\frac{58684,7222}{254716,6667}\right)=12,9741^\circ$$

**Resposta à alínea a) [7]:**

$$\boxed{\vec E_A\simeq(2,5472\times10^5\vec e_x+5,8685\times10^4\vec e_y)\,\mathrm{N/C}}$$

$$\boxed{E_A\simeq2,61\times10^5\,\mathrm{N/C},\qquad\theta\simeq13,0^\circ}$$

Direção: reta que faz aproximadamente 13° com o eixo x; sentido: para a direita e para cima (primeiro quadrante). Professor: $2,60\times10^5$ N/C e 13,3°. A diferença de módulo é pequena (cerca de 0,53%); a diferença angular de aproximadamente 0,33° não decorre apenas de mudar $k$, que se cancela na razão. Não há informação suficiente para atribuir uma causa específica. Mantêm-se os valores calculados sem forçar a coincidência.

## Alínea b) — Potencial nulo à esquerda de $q_1$

### 🟧 [8] — Determinar a coordenada do ponto P

**Fórmula original F2:** $V=kq/r$ (Formulário p. 1). Com a sobreposição escalar deduzida na secção 3, $V_P=kq_1/r_{1P}+kq_2/r_{2P}$. ✅ (1–4), (7); (X), (Y), (Z).

Definimos $s=-x_P>0$, a distância de P à origem. Assim, $r_{1P}=s$ e $r_{2P}=s+D$. Não se usa $x_P$ negativo diretamente como uma distância. A distância é sempre positiva.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_P$ | V | V | 0 ✅ (7) |
| $V_{1P},V_{2P}$ | V | V | expressões dependentes de $s$, a determinar |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, p. 2; cancela |
| $q_1,q_2$ | C | C | $+2,0\times10^{-6}$, $-3,0\times10^{-6}$ [1] |
| $D$ | m | m | 0,50 [1] |
| $s,r_{1P},r_{2P},x_P$ | m | m | a calcular |

Substituindo, com as distâncias expressas em metros:

$$0=k\left(\frac{2,0\times10^{-6}\,\mathrm C}{s}-\frac{3,0\times10^{-6}\,\mathrm C}{s+0,50\,\mathrm m}\right)$$

Dividimos por $k\,10^{-6}\,\mathrm C$, diferente de zero:

$$\frac{2,0}{s}=\frac{3,0}{s+0,50\,\mathrm m}$$

Multiplicando pelos denominadores positivos:

$$2,0(s+0,50\,\mathrm m)=3,0s$$

$$2,0s+1,00\,\mathrm m=3,0s\quad\Longrightarrow\quad s=1,00\,\mathrm m$$

Logo $r_{1P}=1,00$ m e $r_{2P}=1,50$ m; $x_P=-s$.

**Resposta à alínea b) [8]:**

$$\boxed{x_P=-1,00\,\mathrm m=-100\,\mathrm{cm}}$$

O ponto fica 100 cm à esquerda de $q_1$. Coincide com o professor. Nota: potencial nulo não implica campo nulo. A condição $x_P<0$ restringe a solução a esta região; não se pede aqui outro eventual zero entre as cargas.

## Alínea c) — Módulo do campo no ponto B

### 🟧 [9] — Distância a $q_1$ e campo individual em B

**Relação geométrica:** $r_{1B}=D+r_{2B}$, pois B está à direita de $q_2$. **Fórmula original F1:** $|\vec E|=kq/r^2$ (p. 1), usando $|q|$ no módulo. ✅ (1), (3), (4), (8); (X), (Y).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $D$ | m | m | 0,50 [1] |
| $r_{2B}$ | m | m | 0,25 [1] |
| $r_{1B}$ | m | m | a calcular |
| $q_1$ | C | C | $+2,0\times10^{-6}$ [1] |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, p. 2 |
| $E_{1B}$ | N/C | N/C | a calcular |

$$r_{1B}=0,50\,\mathrm m+0,25\,\mathrm m=0,75\,\mathrm m$$

$$E_{1B}=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(2,0\times10^{-6}\,\mathrm C)}{(0,75\,\mathrm m)^2}=31964,4444\,\mathrm{N/C}$$

**Resultado [9]:** $\vec E_{1B}=+31964,4444\vec e_x\,\mathrm{N/C}$. O campo afasta-se da carga positiva, para a direita.

### 🟧 [10] — Campo individual de $q_2$ em B

**Fórmula original F1:** $|\vec E|=kq/r^2$ (p. 1), usando $|q|$ para o módulo. ✅ (2), (3), (8); (X), (Y).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q_2$ | C | C | $-3,0\times10^{-6}$ [1] |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, p. 2 |
| $r_{2B}$ | m | m | 0,25 [1] |
| $E_{2B}$ | N/C | N/C | a calcular |

$$E_{2B}=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(3,0\times10^{-6}\,\mathrm C)}{(0,25\,\mathrm m)^2}=431520\,\mathrm{N/C}$$

**Resultado [10]:** $\vec E_{2B}=-431520\vec e_x\,\mathrm{N/C}$. A carga negativa está à esquerda de B; o campo aponta para ela.

### 🟧 [11] — Somar os campos e determinar o módulo em B

**Fórmula de partida F1** (Formulário p. 1) e sobreposição (sebenta p. 8): $\vec E_B=\vec E_{1B}+\vec E_{2B}$. Os campos são colineares e opostos (figura e sinais das cargas). ✅ (1), (2), (8), (X), (Y).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec E_{1B}$ | N/C | N/C | $+31964,4444\vec e_x$ [9] |
| $\vec E_{2B}$ | N/C | N/C | $-431520\vec e_x$ [10] |
| $\vec E_B,E_B$ | N/C | N/C | a calcular |

$$\vec E_B=(31964,4444-431520)\vec e_x\,\mathrm{N/C}$$

$$\vec E_B=-399555,5556\vec e_x\,\mathrm{N/C}$$

O módulo é positivo, independentemente do sinal da componente x.

**Resposta à alínea c) [11]:**

$$\boxed{|\vec E_B|\simeq4,00\times10^5\,\mathrm{N/C}}$$

Direção: horizontal, eixo x. Sentido: negativo de x (para a esquerda). Coincide com o professor, que indica $400\times10^3\,\mathrm{N/C}$.

## 6. Verificação e interpretação física

**Unidades:** $[kq/r^2]=(\mathrm{N\,m^2/C^2})\mathrm C/\mathrm{m^2}=\mathrm{N/C}$. Para potencial, $[kq/r]=\mathrm{N\,m/C}=\mathrm{J/C}=\mathrm V$. As duas grandezas são diferentes e não podem ser confundidas.

**Alínea a), verificação independente:** os campos em A são perpendiculares, pelo que se pode usar Pitágoras diretamente com os dois módulos:

$$E_A=\sqrt{(199777,7778)^2+(168562,5)^2}\,\mathrm{N/C}=261389,5118\,\mathrm{N/C}$$

Para conferir o ângulo por outra via, $\alpha=\arctan(0,24/0,18)=53,1301^\circ$ é o ângulo do campo de $q_1$ com x. O campo de $q_2$ está 90° abaixo dele. Assim, a resultante faz $\alpha-\arctan(E_{2A}/E_{1A})=12,9741^\circ$ com +x. Os valores e o sentido são consistentes com [6–7].

**Alínea b), substituição na expressão original:**

$$V_{1P}=\frac{8,99\times10^9\times2,0\times10^{-6}}{1,00}\,\mathrm V=17980\,\mathrm V$$

$$V_{2P}=\frac{8,99\times10^9\times(-3,0\times10^{-6})}{1,50}\,\mathrm V=-17980\,\mathrm V$$

A soma é exatamente zero no modelo adotado. Embora os potenciais se anulem, as intensidades de campo não se anulam necessariamente, pois dependem do inverso do quadrado da distância.

**Alínea c):** $E_{2B}/E_{1B}=(3/2)(0,75/0,25)^2=13,5$. A carga negativa é mais intensa e está mais próxima, portanto é coerente que a resultante aponte para a esquerda. O módulo é menor do que o campo de $q_2$ isoladamente, porque os campos se opõem.

Os resultados são apresentados com algarismos adicionais para comparação com a solução do professor; a precisão experimental dos dados é de cerca de dois algarismos significativos. O modelo não contempla dimensões reais das cargas nem outros campos.

## 7. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | Eletrostática: cargas pontuais no vácuo, campos vetoriais e potencial escalar. |
| Fórmulas? | F1, campo de carga pontual, e F2, potencial de carga pontual, ambas na p. 1 do formulário. Sobreposição, p. 8 da sebenta. |
| Hipóteses? | (X) fontes fixas; (Y) referencial escolhido; (Z) potencial nulo no infinito. |
| a) | $\vec E_A\simeq(2,5472\times10^5\vec e_x+5,8685\times10^4\vec e_y)$ N/C, módulo $2,61\times10^5$ N/C, 13,0° acima de +x. |
| b) | $x_P=-100$ cm, relativamente a $q_1$. |
| c) | $E_B\simeq4,00\times10^5$ N/C, sentido −x. |
| O que memorizar? | Primeiro a geometria; depois os módulos e sentidos; por fim a soma vetorial. Potencial soma-se com o sinal das cargas e distâncias positivas. Não confundir $1/r$ com $1/r^2$. |

**Fontes:** `Formulário.pdf`, pp. 1–2; `2_3_aulas_cargas_campos_potencial.pdf`, pp. 7–8, 14–15 (diapositivos 14–16 e 28–29). Todas as fórmulas físicas de cálculo partem do formulário; as restantes relações são deduções de sobreposição fundamentadas na sebenta ou operações matemáticas.
