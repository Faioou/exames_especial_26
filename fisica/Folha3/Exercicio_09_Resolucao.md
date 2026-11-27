![alt text](image-14.png)
![alt text](image-15.png)
## 1. Esboço visual — o que tenho, onde e o que procuro?

O esquema representa a trajetória no plano $xz$, com $+x$ para a direita, $+z$ para cima e $+y$ para dentro da folha (símbolo $\otimes$). Assim, o referencial é destro: $\hat e_x\times\hat e_y=\hat e_z$.

A partícula entra em A e sai em P (designações escolhidas para organizar a resolução). A fronteira desenhada é **ilustrativa**: o enunciado não fornece a forma ou as dimensões da região magnética. A semicircunferência é dada no enunciado; a curvatura para $+z$ será demonstrada na alínea a). As setas verdes representam velocidades tangentes à trajetória, não forças. Os campos e o movimento não estão desenhados à escala.

**Incógnitas finais:** a) 🟧 [1] $\vec F_m(A)$; b) 🟧 [2] $R$; c) 🟧 [4] $\Delta t$; d) 🟧 [6] $E_{C,f}$; e) 🟧 [7] $W_m$. Auxiliares: 🟧 [3] comprimento do arco $s$ e 🟧 [5] rapidez de saída $v_f$.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um protão» | ✅ (1) Identidade da partícula: carga positiva e massa de protão. Os valores numéricos vêm do formulário, não do enunciado. | A força magnética sobre a carga é dada pelo produto vetorial da velocidade com o campo, multiplicado por $q$. A massa é necessária para a força centrípeta e energia cinética. |
| «campo magnético uniforme, $\vec B=2,0\times10^{-2}\vec e_y$ Tesla» | ✅ (2) $B=2,0\times10^{-2}\ \mathrm T$; direção $y$, sentido positivo; campo constante no espaço considerado. | Permite calcular a força magnética e, se esta for a única força relevante, obter movimento circular com raio constante. |
| «com uma velocidade, $\vec v=3,0\times10^5\vec e_x\ \mathrm{m/s}$» | ✅ (3) $v_i=3,0\times10^5\ \mathrm{m/s}$; direção $x$, sentido positivo. | Dado necessário na força magnética, na força centrípeta, no cálculo do tempo e na energia cinética. |
| «perpendicular ao campo» | ✅ (4) $\theta=90^\circ=\pi/2\ \mathrm{rad}$. | O módulo do produto vetorial é $vB\sin\theta$; inicialmente $\sin90^\circ=1$. |
| «A força magnética, $\vec F_m$, que atua no protão, no momento em que entra no campo» | 🟧 [1] $\vec F_m(A)$ a calcular. | Aplicar a força magnética de uma carga em movimento, preservando a direção e o sentido. |
| «O raio da trajetória» | 🟧 [2] $R$ a calcular. | Relacionar a força magnética com a força centrípeta. |
| «descreve uma trajetória semicircular até abandonar o campo» | ✅ (5) Ângulo percorrido $\varphi=180^\circ=\pi\ \mathrm{rad}$; meia volta. 🟧 [4] $\Delta t$ a calcular. | O comprimento do arco é meia circunferência; a rapidez constante permite determinar o tempo. |
| «A energia cinética da partícula no instante em que abandona o campo» | 🟧 [6] $E_{C,f}$ a calcular. | Usar a expressão da energia cinética com a rapidez de saída, que deve ser justificada primeiro. |
| «O trabalho realizado pela força magnética desde que a partícula entra no campo até que o abandona» | 🟧 [7] $W_m$ a calcular. | Analisar o produto escalar da força com cada deslocamento infinitesimal tangente ao percurso. |

### 2.1. Constantes físicas — Formulário.pdf, p. 2

| Referência | Grandeza | Valor e origem |
|---|---|---|
| (C1) | Carga elementar $e$ | $1,60217653\times10^{-19}\ \mathrm C$ — Formulário.pdf, p. 2. Sendo protão, $q=+e$ por ✅ (1). |
| (C2) | Massa do protão $m_p$ | $1,673\times10^{-27}\ \mathrm{kg}$ — Formulário.pdf, p. 2, por ✅ (1). |

Não confundir $e$ (módulo da carga elementar, em coulomb) com os versores $\hat e_x,\hat e_y,\hat e_z$ (adimensionais, identificam os sentidos positivos dos eixos).

### 2.2. Conceitos confirmados nas sebentas

- **aula_6_7.pdf, p. 2 do PDF, diapositivos 6 e 7:** força magnética, produto vetorial, perpendicularidade e regra da mão direita; o diapositivo 7 apresenta também o módulo $|q|vB\sin\theta$.
- **aula_6_7.pdf, p. 2, diapositivo 8:** a força magnética não tem componente na direção da velocidade; não altera a rapidez nem a energia cinética, mas pode alterar a trajetória.
- **1_aula inicial.pdf, p. 5, diapositivos 9 e 10, e p. 9, diapositivos 17 e 18:** distinção entre grandezas escalares e vetoriais, Sistema Internacional e notação científica.

As fórmulas físicas de partida são retiradas exclusivamente do **Formulário.pdf**. As relações adicionais abaixo são deduções algébricas, definições matemáticas de operações vetoriais ou relações geométricas, não novas leis físicas introduzidas externamente.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Considera-se a força magnética como única força relevante dentro da região. | O enunciado só identifica um campo magnético e especifica uma trajetória semicircular. Não afirma literalmente que a gravidade e outros campos são nulos. | Igualar a intensidade da força magnética à da força centrípeta e conservar a rapidez. |
| (Y) | Modelo de campo uniforme e estacionário durante a passagem do protão. | O campo é declarado uniforme, com um vetor fixo fornecido; assume-se que permanece constante no tempo. | Manter o módulo da força e o raio constantes durante a trajetória. |
| (Z) | Referencial cartesiano destro; movimento no plano $xz$. | Os versores do enunciado são interpretados na convenção cartesiana usual. Como a velocidade é inicialmente perpendicular a $\vec B$, e a força magnética não tem componente segundo $y$, o movimento mantém-se no plano perpendicular ao campo. | Determinar corretamente o sentido dos vetores e representar o movimento. |
| (W) | A entrada e a saída correspondem ao início e ao fim de exatamente meia volta. | É uma condição explicitamente indicada em ✅ (5), não uma hipótese de volta completa. A forma da fronteira é apenas ilustrativa. | Determinar o comprimento do arco e o tempo de permanência. |

O resultado é condicionado ao modelo ideal (X)–(Z). Não são necessários dados sobre o aparelho que produz o campo.

## 4. Fórmulas do formulário, símbolos e unidades

### 4.1. Força magnética — Formulário.pdf, p. 1

$$\boxed{\vec F_m=q\vec v\times\vec B}$$

Justificação: ✅ (1) identifica uma carga, ✅ (2) fornece o campo, ✅ (3) a velocidade e ✅ (4) a perpendicularidade. A expressão aplica-se à força magnética mesmo se outras forças existirem; (Z) é necessária para escrever as componentes.

Pela definição matemática do produto vetorial (ver também aula_6_7.pdf, p. 2, diapositivo 7):

$$F_m=|q|vB\sin\theta.$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$, $F_m$ | Força magnética e seu módulo | N |
| $q$ | Carga com sinal | C |
| $\vec v$, $v$ | Velocidade e rapidez | m/s |
| $\vec B$, $B$ | Campo magnético e seu módulo | T |
| $\theta$ | Ângulo entre os vetores | rad |
| $\hat e_x,\hat e_y,\hat e_z$ | Versores cartesianos | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_m$, $F_m$ | N | N | 🟧 [1] A calcular |
| $q$ | C | C | $+1,60217653\times10^{-19}$ (C1), ✅ (1) |
| $\vec v_i$ | m/s | m/s | $3,0\times10^5\hat e_x$ ✅ (3) |
| $\vec B$ | T | T | $2,0\times10^{-2}\hat e_y$ ✅ (2) |
| $\theta$ | rad | rad ou graus | $\pi/2=90^\circ$ ✅ (4) |
| Versores | — | — | Base destra (Z) |

### 4.2. Força centrípeta — Formulário.pdf, p. 1

$$\boxed{F_c=m\frac{v^2}{R}}$$

Justificação: ✅ (5) indica uma trajetória circular (meia volta) e ✅ (2)–(4) permitem obter a força que curva essa trajetória. Sob (X), (Y) e (Z), a força magnética fornece toda a força centrípeta, de modo que $F_c=F_m$ (igualdade de módulos, não uma força adicional).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_c$ | Intensidade da força resultante radial para o centro | N |
| $m$ | Massa da partícula | kg |
| $v$ | Rapidez | m/s |
| $R$ | Raio da trajetória | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_c$ | N | N | A calcular; igual a $F_m$ [1] por (X)–(Z) |
| $m$ | kg | kg | $1,673\times10^{-27}$ (C2) |
| $v$ | m/s | m/s | $3,0\times10^5$ ✅ (3) |
| $R$ | m | m | 🟧 [2] A calcular |

### 4.3. Velocidade — Formulário.pdf, p. 1

$$\boxed{v=\frac{dx}{dt}}$$

O formulário apresenta a velocidade segundo uma coordenada $x$. Para o cálculo do percurso curvo, usamos a mesma definição de velocidade aplicada localmente à direção tangente ao movimento: o incremento de comprimento do arco $ds$ corresponde ao módulo do deslocamento infinitesimal. Logo, para a rapidez, $v=ds/dt$. Com $v$ constante, obtemos $s=v\Delta t$ e $\Delta t=s/v$.

Justificação: ✅ (3) fornece a rapidez e ✅ (5) fixa a trajetória semicircular. Aplicam-se (X)–(W) e o resultado da sebenta sobre a conservação da rapidez (diapositivo 8).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $v$ | Rapidez | m/s |
| $x$, $dx$ | Coordenada e incremento local na direção do movimento | m |
| $s$, $ds$ | Comprimento percorrido e seu incremento infinitesimal | m |
| $t$, $dt$, $\Delta t$ | Tempo, incremento infinitesimal e intervalo | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $v$ | m/s | m/s | $3,0\times10^5$ ✅ (3), constante por (X)–(Z) |
| $x$, $dx$ | m | m | Coordenada/incremento local; substituídos por comprimento tangencial, não por deslocamento horizontal total |
| $s$, $ds$ | m | m | 🟧 [3] A calcular; $ds$ é incremento genérico |
| $t$, $dt$, $\Delta t$ | s | s | 🟧 [4] A calcular; $t$ e $dt$ são variáveis genéricas |

### 4.4. Energia cinética — Formulário.pdf, p. 1

$$\boxed{E_C=\frac12mv^2}$$

Justificação: ✅ (1) fornece a identidade da partícula, ✅ (3) a rapidez inicial, e a alínea d) pede a energia cinética à saída. É necessário justificar a rapidez final em (X)–(Z) antes de substituir.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_C$ | Energia cinética | J |
| $m$ | Massa | kg |
| $v$ | Rapidez | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{C,f}$ | J | J | 🟧 [6] A calcular |
| $m$ | kg | kg | $1,673\times10^{-27}$ (C2) |
| $v_f$ | m/s | m/s | 🟧 [5] A determinar |

### 4.5. Trabalho de uma força — Formulário.pdf, p. 1

$$\boxed{W=\vec F\cdot\vec d}$$

A expressão direta é válida para uma força constante ao longo do deslocamento. Aqui a força magnética muda de direção durante o movimento; por isso aplicamos a definição de produto escalar a deslocamentos infinitesimais tangentes e somamos as contribuições ao longo do arco. Matematicamente, cada contribuição é $dW=\vec F\cdot d\vec r=F\,ds\cos\alpha$, com $\alpha$ o ângulo entre a força e o deslocamento local.

Justificação: a alínea e) pede o trabalho ao longo da semicircunferência ✅ (5); a perpendicularidade da força à velocidade decorre da fórmula da força magnética, e é confirmada na aula_6_7.pdf, p. 2, diapositivos 6–8. Aplicam-se (X)–(W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W$, $dW$ | Trabalho total e contribuição infinitesimal | J |
| $\vec F$, $F$ | Força e seu módulo | N |
| $\vec d$, $d\vec r$, $ds$ | Deslocamento, deslocamento infinitesimal e seu comprimento | m |
| $\alpha$ | Ângulo entre a força e o deslocamento local | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_m$, $dW_m$ | J | J | 🟧 [7] A calcular |
| $\vec F_m$, $F_m$ | N | N | [1] A calcular; direção variável |
| $\vec d$, $d\vec r$, $ds$ | m | m | Deslocamentos locais tangentes; não é preciso conhecer valores individuais |
| $\alpha$ | rad | graus ou rad | A justificar pela perpendicularidade da força magnética ao movimento |

## 5. Tabelas por objeto e conversões

Todos os valores numéricos relevantes já se encontram no SI. O ângulo reto e o ângulo de meia volta podem ser expressos em graus ou radianos, coerentemente com as funções trigonométricas e o cálculo geométrico do arco.

### 5.1. Protão

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Massa | $m$ | (C2) | Nenhuma | $1,673\times10^{-27}\ \mathrm{kg}$ |
| Carga | $q$ | ✅ (1), (C1) | $q=+e$ | $+1,60217653\times10^{-19}\ \mathrm C$ |
| Velocidade inicial | $\vec v_i$ | ✅ (3) | Nenhuma | $3,0\times10^5\hat e_x\ \mathrm{m/s}$ |
| Força magnética à entrada | $\vec F_m(A)$ | [1] | Produto vetorial | A calcular |
| Rapidez final | $v_f$ | [5] | Conservação da rapidez | A determinar |
| Energia cinética final | $E_{C,f}$ | [6] | Energia cinética | A calcular |
| Trabalho magnético | $W_m$ | [7] | Soma dos trabalhos locais | A calcular |

### 5.2. Região magnética

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Campo magnético | $\vec B$ | ✅ (2) | Nenhuma | $2,0\times10^{-2}\hat e_y\ \mathrm T$ |
| Ângulo entre velocidade e campo | $\theta$ | ✅ (4) | $90^\circ\times\pi/180^\circ$ | $\pi/2\ \mathrm{rad}$ |

### 5.3. Trajetória

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Ângulo percorrido | $\varphi$ | ✅ (5) | $180^\circ\times\pi/180^\circ$ | $\pi\ \mathrm{rad}$ |
| Raio | $R$ | [2] | Força centrípeta | A calcular |
| Comprimento do arco | $s$ | [3] | Geometria de uma semicircunferência | A calcular |
| Tempo de permanência | $\Delta t$ | [4] | Rapidez e percurso | A calcular |

**Ordem de cálculo:** [1] força → [2] raio → [3] arco → [4] tempo → [5] rapidez final → [6] energia cinética → [7] trabalho.

---

## 6. Resolução passo a passo

### Alínea a) Força magnética no instante da entrada

#### 🟧 [1] Determinar o vetor força magnética e a sua intensidade

**1 — Fórmula original (Formulário.pdf, p. 1):**

$$\vec F_m=q\vec v\times\vec B$$

**2 — Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_m$, $F_m$ | A calcular | N | [1] |
| $q$ | $+1,60217653\times10^{-19}$ | C | (C1), ✅ (1) |
| $\vec v_i$ | $3,0\times10^5\hat e_x$ | m/s | ✅ (3) |
| $\vec B$ | $2,0\times10^{-2}\hat e_y$ | T | ✅ (2) |
| $\theta$ | $90^\circ$ | graus | ✅ (4) |
| Versores | $\hat e_x,\hat e_y,\hat e_z$ | — | (Z) |

**3 — Substituição:**

$$\vec F_m=(+1,60217653\times10^{-19}\ \mathrm C)(3,0\times10^5\hat e_x\ \mathrm{m/s})\times(2,0\times10^{-2}\hat e_y\ \mathrm T)$$

**4 — Cálculos e sentido:**

O produto vetorial não é um produto escalar. Numa base destra, $\hat e_x\times\hat e_y=\hat e_z$. Pela regra da mão direita (aula_6_7.pdf, p. 2, diapositivo 7), o indicador aponta para $+x$, o dedo médio para $+y$, e o polegar para $+z$. A carga é positiva, portanto não se inverte o sentido.

Confirmação por determinante (componentes em SI):

$$\vec v_i\times\vec B=\begin{vmatrix}\hat e_x&\hat e_y&\hat e_z\\3,0\times10^5&0&0\\0&2,0\times10^{-2}&0\end{vmatrix}$$

$$=0\hat e_x-0\hat e_y+(3,0\times10^5)(2,0\times10^{-2})\hat e_z$$

$$=6,0\times10^3\hat e_z\ \mathrm{T\,m/s}$$

$$\vec F_m=(1,60217653\times10^{-19})(6,0\times10^3)\hat e_z\ \mathrm N$$

$$\vec F_m=9,61305918\times10^{-16}\hat e_z\ \mathrm N.$$

Verificação do módulo: $F_m=|q|vB\sin90^\circ$, com $\sin90^\circ=1$, produz o mesmo valor positivo.

**5 — Resultado [1]:**

$$\boxed{\vec F_m(A)\approx9,6\times10^{-16}\hat e_z\ \mathrm N}$$

Direção: eixo $z$. Sentido: positivo. No esquema, aponta inicialmente para cima, em direção ao centro da semicircunferência.

**6 — Próximo passo:** conservar $F_m=9,61305918\times10^{-16}\ \mathrm N$ para determinar o raio.

**Comparação com o professor:** coincide com $9,6\times10^{-16}\hat e_z\ \mathrm N$.

### Alínea b) Raio da trajetória

#### 🟧 [2] Determinar o raio da circunferência

**1 — Fórmulas originais (Formulário.pdf, p. 1):**

$$F_c=m\frac{v^2}{R},\qquad \vec F_m=q\vec v\times\vec B.$$

**Porque podemos igualar os módulos?** A força magnética é sempre perpendicular à velocidade. Como não existe outra força relevante (X), a rapidez mantém-se constante (aula_6_7.pdf, p. 2, diapositivo 8). A força não tem componente segundo $y$, pelo que a velocidade continua perpendicular ao campo (Z). Com campo constante (Y), o módulo da força é constante. A força resultante aponta para o centro da trajetória circular e desempenha a função de força centrípeta. Não se somam duas forças distintas.

Assim, $F_c=F_m$ e podemos isolar o raio:

$$F_m=m\frac{v^2}{R}\quad\Longrightarrow\quad F_mR=mv^2\quad\Longrightarrow\quad\boxed{R=\frac{mv^2}{F_m}}.$$

**2 — Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R$ | A calcular | m | [2] |
| $F_c=F_m$ | $9,61305918\times10^{-16}$ | N | [1], (X)–(Z) |
| $m$ | $1,673\times10^{-27}$ | kg | (C2) |
| $v$ | $3,0\times10^5$ | m/s | ✅ (3), rapidez constante |

**3 — Substituição:**

$$R=\frac{(1,673\times10^{-27}\ \mathrm{kg})(3,0\times10^5\ \mathrm{m/s})^2}{9,61305918\times10^{-16}\ \mathrm N}.$$

**4 — Cálculos:**

$$(3,0\times10^5)^2=9,0\times10^{10}$$

$$R=\frac{1,673\times9,0}{9,61305918}\times10^{-27+10+16}\ \mathrm m$$

$$R=\frac{15,057}{9,61305918}\times10^{-1}\ \mathrm m=0,1566306804\ \mathrm m.$$

**5 — Resultado [2]:**

$$\boxed{R\approx1,6\times10^{-1}\ \mathrm m\;(16\ \mathrm{cm})}$$

**6 — Próximo passo:** determinar o comprimento de meia circunferência com este raio, sem arredondar prematuramente.

**Comparação com o professor:** coincide com $1,6\times10^{-1}\ \mathrm m$.

### Alínea c) Tempo de permanência no campo

#### 🟧 [3] Determinar o comprimento do arco percorrido

**1 — Relação geométrica (não é uma nova fórmula física):**

Uma volta completa mede $2\pi R$. Como ✅ (5) estabelece meia volta, o percurso é

$$s=\frac{2\pi R}{2}=\pi R.$$

**2 — Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $s$ | A calcular | m | [3] |
| $R$ | $0,1566306804$ | m | [2] |
| $\pi$ | Constante matemática | — | Geometria |
| $2$ | Divisor pela meia volta | — | ✅ (5), (W) |

**3 — Substituição:**

$$s=\pi(0,1566306804\ \mathrm m).$$

**4 — Cálculo:** $s=0,4920697948\ \mathrm m$.

**5 — Resultado [3]:**

$$\boxed{s\approx0,49207\ \mathrm m}$$

O comprimento do arco não é o diâmetro (distância em linha reta entre a entrada e a saída).

**6 — Próximo passo:** usar o comprimento percorrido e a rapidez para obter o tempo.

#### 🟧 [4] Calcular o intervalo de tempo

**1 — Fórmula original (Formulário.pdf, p. 1):**

$$v=\frac{dx}{dt}.$$

Aplicada à direção tangente, a rapidez é $ds/dt$. Como é constante, $ds=v\,dt$. Somando os pequenos percursos entre a entrada e a saída, $s=v\Delta t$. Isolamos:

$$\boxed{\Delta t=\frac{s}{v}}.$$

A relação foi deduzida, não importada de outro formulário.

**2 — Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\Delta t$ | A calcular | s | [4] |
| $s$ | $0,4920697948$ | m | [3] |
| $v$ | $3,0\times10^5$ | m/s | ✅ (3), (X)–(Z) |
| $x$, $dx$ | Coordenada/incremento local | m | Definição original; substituída pelo percurso tangencial |
| $ds$, $dt$ | Incrementos genéricos | m, s | Somados ao longo do percurso |

**3 — Substituição:**

$$\Delta t=\frac{0,4920697948\ \mathrm m}{3,0\times10^5\ \mathrm{m/s}}.$$

**4 — Cálculos:**

$$\Delta t=\frac{4,920697948\times10^{-1}}{3,0\times10^5}\ \mathrm s$$

$$=1,640232649\times10^{-6}\ \mathrm s.$$

**5 — Resultado [4]:**

$$\boxed{\Delta t\approx1,6\times10^{-6}\ \mathrm s}$$

O valor não arredondado corresponde a cerca de $1,64\ \mu\mathrm s$.

**Confirmação independente com fórmulas do formulário (p. 1):**

$$\omega=\frac vR,\qquad \omega=2\pi f,\qquad f=\frac1T.$$

Combinando estas expressões, $\omega=2\pi/T=v/R$, logo $T=2\pi R/v$. Uma meia volta dura $T/2=\pi R/v$.

| Símbolo | Significado e unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\omega$ | Velocidade angular, rad/s | rad/s | A calcular nesta verificação ou eliminar por substituição |
| $f$ | Frequência, Hz | Hz | A calcular ou eliminar por substituição |
| $T$ | Período, s | s | A calcular nesta verificação |
| $v$ | Rapidez, m/s | m/s | $3,0\times10^5$ ✅ (3) |
| $R$ | Raio, m | m | $0,1566306804$ [2] |
| $\pi$ | Constante matemática, adimensional | — | Geometria |

Justificação: ✅ (5) identifica o movimento circular e a meia volta; (X)–(Z) asseguram o movimento circular uniforme. Substituindo diretamente na expressão deduzida:

$$T=\frac{2\pi(0,1566306804\ \mathrm m)}{3,0\times10^5\ \mathrm{m/s}}=3,280465299\times10^{-6}\ \mathrm s.$$

$$\frac T2=1,640232649\times10^{-6}\ \mathrm s.$$

**Comparação com o professor — divergência real, não mero arredondamento:** a resposta fornecida é $3,3\times10^{-6}\ \mathrm s$, que coincide com o período de uma volta completa, não com a meia volta descrita. Mantendo literalmente a condição «trajetória semicircular», o resultado é $1,6\times10^{-6}\ \mathrm s$ (aproximadamente $1,64\times10^{-6}$). Existe um provável lapso na solução ou no enunciado. Não alteramos a geometria para forçar coincidência.

**6 — Próximo passo:** o movimento mantém a rapidez; precisamos de a justificar explicitamente para a energia cinética final.

### Alínea d) Energia cinética à saída

#### 🟧 [5] Determinar a rapidez quando o protão abandona o campo

**1 — Fórmula original (Formulário.pdf, p. 1):**

$$\vec F_m=q\vec v\times\vec B.$$

Pela propriedade matemática do produto vetorial, $\vec F_m\perp\vec v$ em todos os pontos. A componente da força na direção da velocidade é nula. Conforme explica a sebenta aula_6_7.pdf, p. 2, diapositivo 8, a força magnética só pode alterar a direção da velocidade, não a rapidez. Sob (X)–(Z), concluímos $v_f=v_i$.

**2 — Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_m$ | Módulo [1], direção variável | N | Fórmula da força magnética |
| $q$ | $+1,60217653\times10^{-19}$ | C | (C1) |
| $\vec B$ | $2,0\times10^{-2}\hat e_y$ | T | ✅ (2) |
| $\vec v$ | Tangente, módulo constante | m/s | (X)–(Z), sebenta |
| $v_i$ | $3,0\times10^5$ | m/s | ✅ (3) |
| $v_f$ | A determinar | m/s | [5] |

**3 — Substituição na igualdade deduzida:** $v_f=v_i=3,0\times10^5\ \mathrm{m/s}$.

**4 — Resultado [5]:**

$$\boxed{v_f=3,0\times10^5\ \mathrm{m/s}}$$

Após meia volta, o vetor velocidade é $\vec v_f=-3,0\times10^5\hat e_x\ \mathrm{m/s}$, mas o seu módulo não muda. A energia cinética depende do módulo, nunca do sinal de uma componente.

**5 — Próximo passo:** calcular a energia cinética usando $v_f$.

#### 🟧 [6] Determinar a energia cinética final

**1 — Fórmula original (Formulário.pdf, p. 1):**

$$E_C=\frac12mv^2.$$

**2 — Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $E_{C,f}$ | A calcular | J | [6] |
| $m$ | $1,673\times10^{-27}$ | kg | (C2) |
| $v_f$ | $3,0\times10^5$ | m/s | [5] |

**3 — Substituição:**

$$E_{C,f}=\frac12(1,673\times10^{-27}\ \mathrm{kg})(3,0\times10^5\ \mathrm{m/s})^2.$$

**4 — Cálculos:**

$$E_{C,f}=\frac12\times1,673\times9,0\times10^{-27+10}\ \mathrm J$$

$$=7,5285\times10^{-17}\ \mathrm J.$$

**5 — Resultado [6]:**

$$\boxed{E_{C,f}\approx7,5\times10^{-17}\ \mathrm J}$$

**Comparação com o professor:** coincide com $7,5\times10^{-17}\ \mathrm J$.

**6 — Próximo passo:** verificar o trabalho da força magnética durante todo o percurso.

### Alínea e) Trabalho realizado pela força magnética

#### 🟧 [7] Determinar o trabalho magnético ao longo da trajetória

**1 — Fórmula original (Formulário.pdf, p. 1):**

$$W=\vec F\cdot\vec d.$$

A definição matemática do produto escalar é $\vec F\cdot\vec d=F d\cos\alpha$. Como a força muda de direção, não se pode multiplicar a força inicial pelo deslocamento total entre A e P. Aplica-se o produto escalar localmente: $dW_m=\vec F_m\cdot d\vec r=F_m\,ds\cos\alpha$.

A força magnética é perpendicular à velocidade em cada instante; o deslocamento infinitesimal é tangente à trajetória, no sentido da velocidade. Portanto $\alpha=90^\circ$ em todos os pontos (aula_6_7.pdf, p. 2, diapositivos 6–8).

**2 — Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $W_m$ | A calcular | J | [7] |
| $dW_m$ | A calcular localmente | J | Produto escalar local |
| $F_m$ | $9,61305918\times10^{-16}$ | N | [1], módulo constante |
| $\vec F_m$ | Radial para o centro, direção variável | N | (X)–(Z) |
| $\vec d$, $d\vec r$, $ds$ | Deslocamentos locais; valores individuais desnecessários | m | Geometria tangencial |
| $\alpha$ | $90^\circ$ | graus | Perpendicularidade demonstrada |

**3 — Substituição local:**

$$dW_m=(9,61305918\times10^{-16}\ \mathrm N)\,ds\cos90^\circ.$$

**4 — Cálculos:**

$$\cos90^\circ=0\quad\Longrightarrow\quad dW_m=0.$$

Como todas as contribuições elementares são nulas, a soma de todas elas ao longo da semicircunferência também é nula:

$$W_m=0\ \mathrm J.$$

**5 — Resultado [7]:**

$$\boxed{W_m=0\ \mathrm J}$$

**Comparação com o professor:** coincide com $0\ \mathrm J$.

**6 — Interpretação:** uma força pode existir e curvar a trajetória sem realizar trabalho. Neste caso, não aumenta nem diminui a energia cinética do protão. Terminámos as cinco alíneas.

---

## 7. Verificação e interpretação

| Grandeza | Verificação dimensional | Resultado |
|---|---|---|
| Força magnética | $\mathrm C\,(\mathrm{m/s})\,\mathrm T$, com $1\ \mathrm T=1\ \mathrm N/(\mathrm{A\,m})$ e $\mathrm A=\mathrm{C/s}$ | N |
| Raio | $\mathrm{kg}\,\mathrm{m^2/s^2}/\mathrm N$ | m |
| Comprimento do arco | Constante adimensional vezes m | m |
| Tempo | $\mathrm m/(\mathrm{m/s})$ | s |
| Energia cinética | $\mathrm{kg\,m^2/s^2}$ | J |
| Trabalho | $\mathrm{N\,m}$ | J |

- **Sentidos:** à entrada, $\vec v$ aponta para $+x$, $\vec B$ para $+y$ e $\vec F_m$ para $+z$. O raio aponta para o centro quando considerado a partir do protão. À saída, $\vec v_f$ aponta para $-x$; a força imediatamente antes da saída aponta para $-z$. Coerente com o esquema.
- **Rapidez:** constante, pois a força magnética permanece perpendicular à velocidade. A velocidade vetorial não é constante.
- **Energia:** $E_{C,f}=E_{C,i}$, coerente com o trabalho magnético nulo.
- **Tempo:** o período calculado é o dobro do tempo pedido. A divergência da alínea c) foi demonstrada por dois métodos.
- **Precisão:** mantivemos os valores do formulário e dos cálculos intermédios antes do arredondamento final a dois algarismos significativos (dados do enunciado).

## 8. Resumo para o exame

### Matéria?

«Protão» + «campo magnético uniforme» + «velocidade perpendicular» → força magnética sobre carga em movimento. «Trajetória semicircular» → movimento circular uniforme, nas hipóteses indicadas. «Energia cinética» e «trabalho» → distinguir mudança da direção da velocidade de mudança da rapidez.

### Fórmulas?

| Procurar no Formulário.pdf, p. 1 | Quando utilizar |
|---|---|
| $\vec F_m=q\vec v\times\vec B$ | Carga em movimento num campo magnético |
| $F_c=mv^2/R$ | Força resultante responsável pela curvatura circular |
| $v=dx/dt$ | Rapidez e tempo; deduzir a relação para o comprimento do arco |
| $\omega=v/R$, $\omega=2\pi f$, $f=1/T$ | Verificação independente do período e da meia volta |
| $E_C=mv^2/2$ | Energia cinética, usando a rapidez |
| $W=\vec F\cdot\vec d$ | Trabalho; aplicação local quando a força muda de direção |

### Hipóteses?

(X) Só força magnética relevante; (Y) campo constante durante o movimento; (Z) base destra e movimento perpendicular ao campo; (W) meia volta, explicitamente dada no enunciado.

### Respostas por alínea

| Alínea | Resolução | Resposta do professor | Comparação |
|---|---|---|---|
| a) [1] | $\vec F_m=9,6\times10^{-16}\hat e_z\ \mathrm N$ | Mesmo resultado | Coincide |
| b) [2] | $R=1,6\times10^{-1}\ \mathrm m$ | Mesmo resultado | Coincide |
| c) [4] | $\Delta t=1,6\times10^{-6}\ \mathrm s$ ($1,64\times10^{-6}$ antes do arredondamento a 2 algarismos) | $3,3\times10^{-6}\ \mathrm s$ | Divergência: professor indica uma volta completa |
| d) [6] | $E_{C,f}=7,5\times10^{-17}\ \mathrm J$ | Mesmo resultado | Coincide |
| e) [7] | $W_m=0\ \mathrm J$ | Mesmo resultado | Coincide |

### O que memorizar?

1. O produto vetorial determina a direção da força magnética. O sinal da carga determina se é necessário inverter o sentido.
2. A força centrípeta não é uma força adicional: é a componente radial da resultante.
3. Meia volta: comprimento $\pi R$ e tempo $T/2$; volta inteira: comprimento $2\pi R$ e tempo $T$. Não confundir arco e deslocamento em linha reta.
4. A força magnética, por ser perpendicular à velocidade, não altera a rapidez, não altera a energia cinética e não realiza trabalho.
5. Usar unidades SI e guardar precisão até ao último passo.

## 9. Fontes e utilização no VS Code

- Formulário.pdf, p. 1: força magnética, força centrípeta, velocidade, frequência, velocidade angular, energia cinética e trabalho. P. 2: carga elementar e massa do protão.
- aula_6_7.pdf, p. 2, diapositivos 6, 7 e 8: força magnética, produto vetorial, sentido e efeito sobre a velocidade e a energia cinética.
- 1_aula inicial.pdf, p. 5 (diapositivos 9–10) e p. 9 (diapositivos 17–18): grandezas vetoriais e escalares, SI, dimensão e notação científica.

Extrair os dois ficheiros na mesma pasta e abrir este Markdown no VS Code. Usar `Ctrl + Shift + V` para a pré-visualização. A imagem utiliza um caminho relativo e as equações usam delimitadores `$...$` e `$$...$$`.
