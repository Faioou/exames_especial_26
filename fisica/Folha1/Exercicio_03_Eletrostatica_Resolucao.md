# Exercício 3 — Eletrostática: dois pêndulos elétricos

![Esboço visual](Esquema_Exercicio_03_Eletrostatica.png)

O esquema representa as três forças **em cada partícula**, e não a resultante sobre o sistema inteiro. A abertura dos fios é ilustrativa. Os dois ângulos são medidos relativamente à vertical; $r$ na figura e $x$ na alínea b) representam a mesma distância entre os centros das cargas.

## 1. Fundamentação a partir do enunciado

| Excerto literal do enunciado ou figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «dois pêndulos idênticos» | ✅ (1) Comprimento de cada fio $l$ (m), indicado na figura; suspensão comum | Permite utilizar a geometria simétrica da figura |
| «carregados com cargas iguais q» | ✅ (2) $q_1=q_2=q$ (C), valores simbólicos | Lei de Coulomb; produto $q_1q_2=q^2$ positivo, repulsão |
| «massas iguais m» | ✅ (3) $m_1=m_2=m$ (kg) | Peso de cada partícula e segunda lei de Newton |
| Figura: dois ângulos $\theta$ e separação $r$ | ✅ (4) Geometria simétrica; $r$ (m) e $\theta$ (rad), a determinar | A força elétrica é horizontal; a distância entre cargas é o dobro da projeção horizontal de um fio |
| «para que o sistema se encontre em equilíbrio» | ✅ (5) $\vec a=\vec 0$ (m/s²), no equilíbrio estático | A soma vetorial das forças sobre cada partícula é nula |
| «A distância de separação x, entre as cargas, para ângulos pequenos» | ✅ (6) $x=r$ (m); condição de ângulo pequeno, sem valor numérico | Aproximações matemáticas de seno e tangente, exclusivamente em b) |

Não foram fornecidos valores numéricos de $q$, $m$ ou $l$. Portanto, o resultado é uma relação simbólica, não um ângulo numérico. O pedido «valor do ângulo» significa determinar a equação que o fixa em função dos dados.

### Conceitos necessários e confirmação nas sebentas

- **Carga elétrica:** cargas do mesmo sinal repelem-se. Mesmo se ambas forem negativas, a interação continua a ser repulsiva. Sebenta `2_3_aulas_cargas_campos_potencial.pdf`, p. 5, diapositivos 9–10, e p. 6, diapositivo 11.
- **Pêndulo elétrico:** na p. 6, diapositivo 12, a sebenta apresenta precisamente duas cargas iguais suspensas de um ponto comum, o diagrama de forças e as equações $T\sin\theta=F_e$ e $T\cos\theta=mg$. Estas relações serão deduzidas a partir da segunda lei de Newton do formulário, e não tomadas como fórmulas independentes.
- **Tensão do fio:** força de tração exercida pelo fio, dirigida ao longo deste, no sentido do apoio. Não é uma tensão elétrica.
- **Equilíbrio:** a soma das forças é zero em cada partícula; isso não significa que cada força seja zero.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fios iguais, inextensíveis, de massa desprezável, e partículas pontuais | Modelo de pêndulos idênticos da figura | Tensão ao longo do fio; geometria e lei de Coulomb |
| (Y) | Equilíbrio estático simétrico, com os centros à mesma altura | Figura e pedido de equilíbrio | $\vec a=0$, força elétrica horizontal e metade da separação em cada lado |
| (Z) | Meio equivalente ao vácuo, sem campos externos adicionais e sem outras forças relevantes | O meio não é especificado; utiliza-se a constante do formulário | Lei de Coulomb com $k$ do vácuo e apenas três forças por partícula |
| (W) | Campo gravítico uniforme, vertical e para baixo | Pêndulos suspensos sob ação da gravidade | Peso $mg$; $g$ mantido simbólico |
| (U) | Em b), $\theta\ll1$ rad | Condição expressa «para ângulos pequenos» | $\sin\theta\approx\theta$ e $\tan\theta\approx\theta$ |

Admite-se $m>0$, $l>0$, $g>0$ e $q\ne0$. No modelo simétrico, $0<\theta<\pi/2$. Não é possível verificar numericamente a hipótese (U) sem os dados. Não se presume que ela seja válida na alínea a).

## 3. Fórmulas do formulário, símbolos e unidades

### F1 — Lei de Coulomb

**Expressão original:** `Formulário.pdf`, p. 1, primeira linha:

$$|\vec F|=k\frac{q_1q_2}{r^2}$$

A expressão impressa tem o produto das cargas; para um módulo em geral usa-se o valor absoluto do produto. Aqui $q_1q_2=q^2\ge0$, pelo que não é necessário alterar a expressão.

Justificação: ✅ (2), (4); hipóteses (X), (Y), (Z). As cargas são iguais e a interação entre elas é central e repulsiva.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$, $F_e=|\vec F|$ | Força elétrica entre as partículas; módulo | N |
| $k$ ou $K$ | Constante de Coulomb | N·m²/C² |
| $q_1,q_2$ | Cargas fontes | C |
| $r$ | Distância entre os centros | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $F_e$ | N | N | a calcular [2] |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2; mantém-se simbólico |
| $q_1,q_2$ | C | C | $q,q$, ✅ (2) |
| $r$ | m | m | a calcular [1], ✅ (4) |

### F2 — Segunda lei de Newton

**Expressão original:** `Formulário.pdf`, p. 1:

$$\sum_i\vec F_i=m\vec a$$

Justificação: ✅ (3), (5); hipóteses (X), (Y), (W). Aplicada ao peso isoladamente, como força que produz a aceleração gravítica de queda livre, fornece $\vec P=m\vec g$; aplicada ao conjunto das três forças fornece a equação de equilíbrio. A sebenta, p. 6, diapositivo 12, confirma o peso $mg$ e a decomposição da tensão.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada uma das forças | N |
| $m$ | Massa de uma partícula | kg |
| $\vec a$ | Aceleração da partícula | m/s² |
| $\vec g$ | Aceleração gravítica | m/s² |
| $\vec P$ | Peso (deduzido) | N |
| $\vec T$ | Tensão do fio | N |
| $\vec F_e$ | Força elétrica | N |
| $\theta$ | Ângulo com a vertical | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $m$ | kg | kg | $m$, ✅ (3) |
| $\vec a$ | m/s² | m/s² | $\vec 0$, ✅ (5), (Y) |
| $g$ | m/s² | m/s² | $9,81$ no formulário p. 2; mantém-se $g$ |
| $\vec P$ | N | N | a calcular [3] |
| $\vec T$ | N | N | a calcular [4] |
| $\vec F_e$ | N | N | a calcular [2] |
| $\theta$ | rad | rad | a calcular [5] |

### Constante de Coulomb em função da permissividade

A sebenta, p. 5, diapositivo 10, define a constante utilizada em F1 como $k=1/(4\pi\varepsilon_0)$. Esta é uma identificação da constante da fórmula do formulário, não uma nova lei física. O formulário, p. 2, fornece os valores de $k$ e $\varepsilon_0$.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $k$ | Constante de Coulomb | N·m²/C² |
| $\varepsilon_0$ | Permissividade do vácuo | C²/(N·m²) ou F/m |
| $\pi$ | Constante matemática | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | simbólico; formulário p. 2 |
| $\varepsilon_0$ | C²/(N·m²) | C²/(N·m²) | $8,85\times10^{-12}$, formulário p. 2; simbólico |
| $\pi$ | 1 | 1 | constante matemática |

### Relações matemáticas (não são novas fórmulas físicas)

Do triângulo retângulo da figura, o cateto oposto a $\theta$ é $r/2$ e a hipotenusa é $l$. A trigonometria dá $\sin\theta=(r/2)/l$ e $\tan\theta=\sin\theta/\cos\theta$. Para ângulos pequenos em radianos, $\sin\theta\approx\theta$ e $\tan\theta\approx\theta$. Estas relações são justificadas por ✅ (1), (4), (6), (Y) e (U), sendo a última hipótese necessária apenas para a aproximação.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $r,x$ | Separação total entre cargas | m |
| $l$ | Comprimento de cada fio | m |
| $\theta$ | Ângulo de cada fio com a vertical | rad |
| $\sin\theta,\cos\theta,\tan\theta$ | Razões trigonométricas | 1 |

## 4. Unidades e cadeia de incógnitas

Não são necessárias conversões numéricas. As variáveis devem ser expressas em SI quando houver valores a substituir.

| Referência | Símbolo | Unidade SI e escolhida | Estado inicial |
|---|---|---|---|
| 🟧 [1] | $r$ | m | a calcular |
| 🟧 [2] | $F_e$ | N | a calcular |
| 🟧 [3] | $P$ | N | a calcular |
| 🟧 [4] | $T$ e relação de equilíbrio | N | a calcular |
| 🟧 [5] | $\theta$ | rad | a determinar (equação exata) |
| 🟧 [6] | $\theta_{\mathrm{aprox}}$ | rad | a calcular |
| 🟧 [7] | $x$ | m | a calcular |

## 5. Tabelas por objeto

### Partícula esquerda

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Carga | $q_1$ | ✅ (2) | nenhuma | $q$ C |
| Massa | $m_1$ | ✅ (3) | nenhuma | $m$ kg |
| Aceleração | $\vec a_1$ | ✅ (5), (Y) | equilíbrio | $\vec 0$ m/s² |
| Força elétrica | $\vec F_{e,1}$ | ✅ (2), (4) | Coulomb | a calcular [2]; para a esquerda |
| Peso | $\vec P_1$ | ✅ (3), (W) | segunda lei de Newton | a calcular [3]; para baixo |
| Tensão | $\vec T_1$ | (X), (Y) | equilíbrio | a calcular [4]; para cima e direita |

### Partícula direita

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Carga | $q_2$ | ✅ (2) | nenhuma | $q$ C |
| Massa | $m_2$ | ✅ (3) | nenhuma | $m$ kg |
| Aceleração | $\vec a_2$ | ✅ (5), (Y) | equilíbrio | $\vec 0$ m/s² |
| Força elétrica | $\vec F_{e,2}$ | ✅ (2), (4) | Coulomb | a calcular [2]; para a direita |
| Peso | $\vec P_2$ | ✅ (3), (W) | segunda lei de Newton | a calcular [3]; para baixo |
| Tensão | $\vec T_2$ | (X), (Y) | equilíbrio | a calcular [4]; para cima e esquerda |

### Fios e conjunto

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Comprimento de cada fio | $l$ | ✅ (1) | nenhuma | $l$ m |
| Ângulo de cada fio | $\theta$ | ✅ (4), (Y) | equilíbrio | a calcular [5] |
| Separação | $r$ | ✅ (4) | trigonometria | a calcular [1] |
| Separação para ângulos pequenos | $x$ | ✅ (6) | aproximação | a calcular [7] |

---

## 6. Resolução

### Alínea a) — Ângulo para o equilíbrio

#### 🟧 [1] Determinar a distância entre as cargas

**Objetivo:** substituir a distância da lei de Coulomb por uma expressão que contenha o ângulo pedido.

**Fórmula:** geometria do triângulo retângulo (não é uma fórmula física adicional):

$$\sin\theta=\frac{r/2}{l}$$

| Símbolo | Unidade escolhida (SI) | Valor e origem |
|---|---|---|
| $\theta$ | rad | a calcular [5]; figura ✅ (4) |
| $r$ | m | a calcular [1] |
| $l$ | m | $l$, ✅ (1) |

**Substituição simbólica e cálculos:** por simetria (Y), cada partícula está a $r/2$ da vertical central. Multiplicando ambos os membros por $2l$:

$$2l\sin\theta=r$$

**Resultado [1]:**

$$\boxed{r=2l\sin\theta}$$

O comprimento $l$ é o comprimento de um fio, não a distância entre as cargas. O fator 2 resulta das duas projeções horizontais iguais. Usaremos [1] na lei de Coulomb.

#### 🟧 [2] Determinar o módulo da força elétrica

**Fórmula original F1:** formulário, p. 1:

$$F_e=k\frac{q_1q_2}{r^2}$$

Justificação: ✅ (2), (4); (X), (Y), (Z).

| Símbolo | Unidade escolhida (SI) | Valor e origem |
|---|---|---|
| $F_e$ | N | a calcular [2] |
| $k$ | N·m²/C² | $k$, formulário p. 2 |
| $q_1$ | C | $q$, ✅ (2) |
| $q_2$ | C | $q$, ✅ (2) |
| $r$ | m | $2l\sin\theta$, [1] |

**Substituição:**

$$F_e=k\frac{q\,q}{(2l\sin\theta)^2}$$

**Cálculos:** $(2l\sin\theta)^2=4l^2\sin^2\theta$.

**Resultado [2]:**

$$\boxed{F_e=\frac{kq^2}{4l^2\sin^2\theta}}$$

As cargas têm o mesmo sinal, pelo que a força é repulsiva. Como estão à mesma altura, a direção é horizontal. A força na partícula esquerda aponta para $-x$ e na direita para $+x$. Precisamos agora do peso para estabelecer o equilíbrio.

#### 🟧 [3] Determinar o peso

**Fórmula original F2:** formulário p. 1:

$$\sum_i\vec F_i=m\vec a$$

Para identificar o peso, considera-se a ação gravítica isolada, que produz a aceleração $\vec g$ de queda livre; daí $\vec P=m\vec g$. Isto não significa que o pêndulo em equilíbrio esteja em queda livre. Sebenta, p. 6, diapositivo 12.

| Símbolo | Unidade escolhida (SI) | Valor e origem |
|---|---|---|
| $\vec P$ | N | a calcular [3] |
| $m$ | kg | $m$, ✅ (3) |
| $\vec g$ | m/s² | $-g\vec e_y$, (W), formulário p. 2 |
| $\vec e_y$ | 1 | versor vertical para cima; referencial do esquema |

**Substituição e cálculos:**

$$\vec P=m(-g\vec e_y)=-mg\vec e_y$$

**Resultado [3]:** $\boxed{P=mg}$ (N), vertical para baixo em ambas as partículas.

#### 🟧 [4] Aplicar o equilíbrio e eliminar a tensão

**Fórmula original F2:** formulário, p. 1:

$$\sum_i\vec F_i=m\vec a$$

Justificação: ✅ (3), (5), hipóteses (X), (Y), (W). Escolhemos a partícula esquerda. O eixo $x$ cresce para a direita e o eixo $y$ para cima.

| Símbolo | Unidade escolhida (SI) | Valor e origem |
|---|---|---|
| $m$ | kg | $m$, ✅ (3) |
| $\vec a$ | m/s² | $\vec 0$, ✅ (5) |
| $F_e$ | N | $kq^2/(4l^2\sin^2\theta)$, [2] |
| $P$ | N | $mg$, [3] |
| $T$ | N | a calcular [4] |
| $\theta$ | rad | a calcular [5] |
| $\vec e_x,\vec e_y$ | 1 | versores cartesianos escolhidos |

**Substituição vetorial:**

$$\vec T+\vec F_e+\vec P=m\vec 0$$

A tensão forma o ângulo $\theta$ com a **vertical**. Assim, a componente vertical (cateto adjacente) é $T\cos\theta$ e a horizontal (cateto oposto) é $T\sin\theta$. Na partícula esquerda:

| Força | Componente horizontal | Componente vertical |
|---|---|---|
| Tensão | $+T\sin\theta$ | $+T\cos\theta$ |
| Elétrica | $-F_e$ | $0$ |
| Peso | $0$ | $-mg$ |
| Resultante | $0$ | $0$ |

$$\begin{aligned}T\sin\theta-F_e&=0\\T\cos\theta-mg&=0\end{aligned}$$

**Cálculos:** da segunda equação:

$$T=\frac{mg}{\cos\theta}$$

Substituímos na primeira:

$$\frac{mg}{\cos\theta}\sin\theta=F_e$$

Como $\sin\theta/\cos\theta=\tan\theta$,

$$F_e=mg\tan\theta$$

**Resultado [4]:**

$$\boxed{T=\frac{mg}{\cos\theta},\qquad F_e=mg\tan\theta}$$

Estas expressões foram deduzidas de F2 e coincidem com as relações do diapositivo 12. Na partícula direita os sinais horizontais invertem-se, mas os módulos e as relações são iguais. A tensão deixa de ser necessária para determinar o ângulo.

#### 🟧 [5] Determinar a equação exata do ângulo

**Fórmulas originais:** formulário p. 1, F1 e F2:

$$F_e=k\frac{q_1q_2}{r^2},\qquad \sum_i\vec F_i=m\vec a$$

Destas foram deduzidas [2] e [4]. Ambas descrevem o mesmo módulo $F_e$ no mesmo estado de equilíbrio; é essa a razão física para as igualar.

| Símbolo | Unidade escolhida (SI) | Valor e origem |
|---|---|---|
| $F_e$ | N | [2] e [4]; elimina-se por igualdade |
| $k$ | N·m²/C² | $k$, formulário p. 2 |
| $q$ | C | $q$, ✅ (2) |
| $l$ | m | $l$, ✅ (1) |
| $m$ | kg | $m$, ✅ (3) |
| $g$ | m/s² | $g$, (W), formulário p. 2 |
| $\theta$ | rad | a determinar [5] |

**Substituição:**

$$\frac{kq^2}{4l^2\sin^2\theta}=mg\tan\theta$$

**Cálculos:** multiplicar ambos os membros por $\sin^2\theta$ e dividir por $mg$:

$$\frac{kq^2}{4l^2mg}=\sin^2\theta\tan\theta$$

**Resultado [5] — resposta da alínea a):**

$$\boxed{\sin^2\theta\,\tan\theta=\frac{kq^2}{4l^2mg}}$$

Esta é uma **equação implícita** para o ângulo em radianos. Não se pode obter um valor numérico sem $q$, $m$ e $l$. Para dados positivos e $q\ne0$, há uma única solução entre $0$ e $\pi/2$: tanto $\sin^2\theta$ como $\tan\theta$ crescem nesse intervalo e o produto vai de zero até infinito. Pode ser resolvida numericamente se forem dados valores.

**Comparação com o professor:** coincide exatamente com $\operatorname{sen}^2\theta\tan\theta=Kq^2/(4l^2mg)$. O $K$ da resposta é o $k$ do formulário.

---

### Alínea b) — Distância de separação para ângulos pequenos

#### 🟧 [6] Aproximar o ângulo

**Fórmulas originais que originaram [5]:** formulário p. 1, F1 e F2:

$$F_e=k\frac{q_1q_2}{r^2},\qquad\sum_i\vec F_i=m\vec a$$

A relação [5] é exata. Agora aplica-se a condição ✅ (6), hipótese (U). Em radianos, para $|\theta|\ll 1$:

$$\sin\theta\approx\theta,\qquad\tan\theta\approx\theta$$

São aproximações matemáticas, não fórmulas físicas novas. Por exemplo, $5^\circ\approx0,0873$ rad e $\sin 5^\circ\approx0,0872$, valores próximos. Não se pode substituir um número em graus diretamente nestas aproximações.

| Símbolo | Unidade escolhida (SI) | Valor e origem |
|---|---|---|
| $\theta$ | rad | solução implícita [5] |
| $\theta_{\mathrm{aprox}}$ | rad | a calcular [6] |
| $k$ | N·m²/C² | $k$, formulário p. 2 |
| $q$ | C | $q$, ✅ (2) |
| $l$ | m | $l$, ✅ (1) |
| $m$ | kg | $m$, ✅ (3) |
| $g$ | m/s² | $g$, (W) |

**Substituição em [5]:**

$$\theta^2\theta\approx\frac{kq^2}{4l^2mg}$$

**Cálculos:**

$$\theta^3\approx\frac{kq^2}{4l^2mg}$$

Tomando a raiz cúbica positiva:

**Resultado [6]:**

$$\boxed{\theta_{\mathrm{aprox}}=\left(\frac{kq^2}{4l^2mg}\right)^{1/3}}$$

Para a aproximação ser coerente, este valor tem de ser muito menor que 1 rad. A seguir utilizamos a geometria [1].

#### 🟧 [7] Calcular a separação aproximada $x$

**Fórmula:** relação geométrica [1], $r=2l\sin\theta$, e aproximação matemática $\sin\theta\approx\theta$. Como ✅ (6) identifica a separação pedida por $x$, temos $x=r$. A expressão [6] resulta de F1 e F2 (formulário p. 1). A constante $k=1/(4\pi\varepsilon_0)$ é identificada na sebenta p. 5, diapositivo 10.

| Símbolo | Unidade escolhida (SI) | Valor e origem |
|---|---|---|
| $x$ | m | a calcular [7] |
| $r$ | m | $2l\sin\theta$, [1] |
| $l$ | m | $l$, ✅ (1) |
| $\theta_{\mathrm{aprox}}$ | rad | $(kq^2/(4l^2mg))^{1/3}$, [6] |
| $k$ | N·m²/C² | $1/(4\pi\varepsilon_0)$, sebenta p. 5, diap. 10 |
| $q$ | C | $q$, ✅ (2) |
| $m$ | kg | $m$, ✅ (3) |
| $g$ | m/s² | $g$, (W) |
| $\varepsilon_0$ | C²/(N·m²) | $\varepsilon_0$, formulário p. 2 |
| $\pi$ | 1 | constante matemática |

**Substituição:**

$$x\approx2l\theta_{\mathrm{aprox}}=2l\left(\frac{kq^2}{4l^2mg}\right)^{1/3}$$

**Cálculos:** colocamos o fator $2l$ dentro da raiz cúbica, elevando-o ao cubo:

$$x\approx\left(\frac{(2l)^3kq^2}{4l^2mg}\right)^{1/3}$$

$$x\approx\left(\frac{8l^3kq^2}{4l^2mg}\right)^{1/3}=\left(\frac{2lkq^2}{mg}\right)^{1/3}$$

Substituindo a constante de Coulomb:

$$x\approx\left(\frac{2lq^2}{4\pi\varepsilon_0mg}\right)^{1/3}$$

**Resultado [7] — resposta da alínea b):**

$$\boxed{x\approx\left(\frac{lq^2}{2\pi\varepsilon_0mg}\right)^{1/3}}$$

A unidade é o metro, com os dados em SI. É a separação total entre as duas partículas, não a distância de uma delas à vertical.

**Comparação com o professor:** a expressão coincide com a resposta publicada. Utilizamos $\approx$ para deixar explícito que é uma aproximação, e não a relação geométrica exata.

## 7. Verificação e interpretação

### Verificação dimensional

Na alínea a), $kq^2$ tem unidade N·m² e $4l^2mg$ também tem unidade N·m². O quociente é adimensional, tal como $\sin^2\theta\tan\theta$.

Na alínea b), antes de substituir $k$:

$$\left[\frac{2lkq^2}{mg}\right]=\frac{\mathrm{m}\,(\mathrm{N\,m^2/C^2})\,\mathrm{C^2}}{\mathrm{N}}=\mathrm{m^3}$$

A raiz cúbica dá m, como esperado.

### Verificação algébrica alternativa

Usando [4] e a lei de Coulomb F1 (p. 1), $kq^2/x^2=mg\tan\theta$. Pela geometria [1], para ângulos pequenos, $\tan\theta\approx\sin\theta=x/(2l)$. Logo:

$$\frac{kq^2}{x^2}\approx\frac{mgx}{2l}\quad\Longrightarrow\quad x^3\approx\frac{2lkq^2}{mg}$$

Recupera-se [7] sem calcular previamente o ângulo aproximado. Este é um método curto para o exame, baseado nas mesmas fórmulas e hipóteses.

### Coerência física e domínio de validade

- Na esquerda, a tensão horizontal compensa a força elétrica para a esquerda; na direita sucede o inverso. Em ambas, a tensão vertical compensa o peso. A resultante de cada partícula é zero.
- Aumentando $|q|$, aumenta a repulsão e a abertura; aumentando $m$ ou $g$, diminui a abertura. A expressão [7] é coerente com estas tendências.
- A condição de ângulo pequeno é $kq^2/(4l^2mg)\ll1$. Sem valores não podemos verificar esta condição. Se não for válida, usa-se [5] e a relação exata [1].
- A separação exata satisfaz $0<r<2l$. A aproximação não deve ser extrapolada para separações próximas de $2l$.
- Se $q=0$, o modelo de partículas pontuais coincidentes deixa de ter interação de Coulomb definida em $r=0$; o limite físico de abertura é zero, mas não se substitui $r=0$ diretamente em F1.

## 8. Resumo para o exame

| Pergunta | O que reter |
|---|---|
| Matéria? | «cargas iguais», «equilíbrio», «ângulos pequenos»: eletrostática e estática |
| Fórmulas? | Lei de Coulomb e segunda lei de Newton (formulário, p. 1); constante de Coulomb (p. 2 e sebenta p. 5) |
| Hipóteses? | (X) fios ideais; (Y) simetria e equilíbrio; (Z) meio equivalente ao vácuo; (W) gravidade uniforme; (U) ângulo pequeno só em b) |
| Resposta a) | $\sin^2\theta\tan\theta=kq^2/(4l^2mg)$ |
| Resposta b) | $x\approx(lq^2/(2\pi\varepsilon_0mg))^{1/3}$ |
| O que memorizar? | Medir o ângulo a partir da vertical, desenhar as três forças, distinguir $r/2$ de $r$, eliminar a tensão e só aproximar seno e tangente quando o ângulo for pequeno em radianos |

**Fontes consultadas:** `Formulário.pdf`, pp. 1–2; `2_3_aulas_cargas_campos_potencial.pdf`, pp. 5–6 (diapositivos 9–12). A resolução foi deduzida das duas leis físicas do formulário; a geometria, trigonometria e álgebra são ferramentas matemáticas.

**Pré-visualização:** extraia o ZIP mantendo este Markdown e o PNG na mesma pasta e abra o ficheiro com `Ctrl + Shift + V` no VS Code. O JPEG é uma alternativa para visualizar o esquema separadamente.
