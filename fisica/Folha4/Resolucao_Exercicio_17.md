![alt text](image-3.png)
![alt text](image-2.png)
**Leitura:** A é a entrada, B e C são reflexões consecutivas em paredes opostas. A normal de entrada coincide com o eixo; as normais laterais são perpendiculares ao eixo. O desenho é meridional e não está à escala. Os ângulos foram exagerados para facilitar a leitura.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «uma fibra ótica no ar» | ✅ (1) $n_{ar}=1$ (valor do formulário, p. 2, associado ao meio indicado) | A entrada é uma interface ar–núcleo; permite usar a Lei de Snell e a expressão de abertura numérica no ar. |
| «o índice de refração do núcleo é igual a 1,475» | ✅ (2) $n_n=1,475$, adimensional | Meio incidente na interface lateral; entra na razão de índices do ângulo crítico. |
| «o índice de refração da bainha é igual a 1,460» | ✅ (3) $n_b=1,460$, adimensional | Meio transmitido na interface lateral; comparar com o núcleo para verificar possibilidade de reflexão interna total. |
| «O raio do núcleo é de 25 µm» | ✅ (4) $r=25\,\mu\mathrm m$ | Permite obter o diâmetro e a projeção transversal do trajeto entre reflexões opostas. |
| «ângulo θ₁, que se deve criar na interface núcleo-bainha para existir propagação do feixe na fibra» | 🟧 [1] ângulo crítico $\theta_c$ (limite pretendido) | Escolher a expressão do ângulo crítico, pois se pretende confinamento por reflexão interna total. |
| «valor máximo do ângulo de incidência na interface ar-núcleo da fibra» | 🟧 [4] $\phi_{max}$, ângulo de aceitação | Escolher abertura numérica no ar ou deduzi-la por Snell e geometria. |
| «Considerando o valor de θ₁ anteriormente calculado» | Usar o ângulo crítico [1] como condição limite na alínea c) | Lei da reflexão e geometria do raio meridional. |
| «número de reflexões do feixe ótico» | 🟧 [8] $N$ | Contar contactos sucessivos com as paredes, dividindo o comprimento axial pelo intervalo axial entre reflexões. |
| «se propagou ao longo de 1 km, na fibra ótica» | ✅ (5) $L=1\,\mathrm{km}$ | Comprimento axial da fibra sob hipótese (Z); não é automaticamente o comprimento do raio inclinado. |

### 2.1. Conceitos da sebenta

Fonte: `Aulas_8_9.pdf`, temática 4, páginas físicas do PDF (quatro diapositivos por página).

| Página PDF | Diapositivo | Conceito e aplicação |
|---|---|---|
| 8 | 29–32 | Reflexão e refração; a luz muda de direção ao atravessar meios com índices diferentes. Os ângulos óticos são medidos relativamente à normal. |
| 9 | 33–35 | Lei de Snell, reflexão interna total e ângulo crítico. O diapositivo 35 apresenta explicitamente a condição $n_1>n_2$ e o raio transmitido a 90° no limite crítico. |
| 10 | 37 | Propagação por reflexão interna total na interface núcleo–bainha; figura do raio em ziguezague e expressão da abertura numérica. |

**Normal:** reta perpendicular à superfície no ponto de incidência. Na entrada é horizontal; na parede lateral é vertical (no corte meridional). Não confundir ângulo com a superfície e ângulo com a normal.

**Índice de refração:** caracteriza a velocidade de propagação da luz num meio; não tem unidade. O formulário, p. 2, apresenta $n=c/v$. Não precisamos de calcular velocidades neste exercício.

**Reflexão interna total:** quando a luz incide do meio de índice maior para o de índice menor, acima do ângulo crítico deixa de existir um raio refratado propagante para o segundo meio. No limite crítico o raio refratado é tangente à interface (90° com a normal). O limite é usado nas contas de exame.

**Abertura numérica (A.N.):** caracteriza a aceitação angular da fibra. No ar, é o seno do semiângulo máximo de entrada.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fibra reta, núcleo e bainha homogéneos, interfaces ideais, ótica geométrica | O enunciado dá um índice para cada meio e a figura mostra uma fibra reta | Aplicar Snell, reflexão especular e manter o ângulo ao longo da fibra |
| (Y) | Raio meridional: trajetória num plano que contém o eixo, cruzando o diâmetro entre reflexões opostas | O desenho do enunciado representa um ziguezague desse tipo | Determinar a abertura de aceitação usual e o passo axial a partir de $D=2r$ |
| (Z) | 1 km é o comprimento axial da fibra | Expressão «ao longo de 1 km, na fibra ótica» e geometria da figura | Calcular o número aproximado de reflexões |
| (W) | Usar a condição limite $\theta_1=\theta_c$ na alínea c) | A alínea pede o valor anteriormente calculado; a solução fornecida corresponde ao limite | Fixar a inclinação do raio |
| (V) | Desprezar a posição inicial e final na contagem aproximada | A fibra é muito longa relativamente ao passo entre reflexões | Dar $N$ com dois algarismos significativos; a contagem inteira exata depende do ponto de entrada |

**Atenção à alínea a):** se $\theta_1$ for medido com a normal, o ângulo crítico é o mínimo limiar, não o máximo. A condição estrita de reflexão interna total é $\theta_i>\theta_c$; a igualdade é o limite. Não existe um máximo de 81,8° para a incidência lateral. O limite superior geométrico é 90° (raio paralelo à parede, sem a atingir). A resposta esperada é, portanto, interpretada como ângulo crítico. Se se medisse com a parede, o máximo limite seria o complementar, cerca de 8,18°.

**Dados indeterminados:** posição exata de entrada no núcleo, trajetória tridimensional e fase do último segmento. Sem (Y) não se pode assumir que a distância transversal entre contactos é sempre o diâmetro; sem (V) não se fixa a contagem inteira exata.

## 4. Fórmulas do formulário e unidades SI

Só são usadas relações físicas do `Formulário.pdf`, p. 2. As restantes relações são geometria, trigonometria ou contagem, explicitamente deduzidas.

### F1 — Ângulo crítico (p. 2)

$$\theta_{crítico}=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

Justificação: ✅ (2), ✅ (3), pedido a), hipótese (X). Requer índice incidente superior ao transmitido. $\sin^{-1}$ significa arco-seno, não o inverso multiplicativo de seno.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\theta_c$ | Ângulo crítico | rad |
| $n_{transmitido}$ | Índice da bainha | 1 |
| $n_{incidente}$ | Índice do núcleo | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\theta_c$ | rad | ° | 🟧 [1] a calcular |
| $n_{transmitido}$ | 1 | 1 | 1,460 ✅ (3) |
| $n_{incidente}$ | 1 | 1 | 1,475 ✅ (2) |

### F2 — Lei de Snell (p. 2)

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

Justificação: pedido a) e b), ✅ (1), (2), (3); hipóteses (X), (Y), (W). Relaciona os ângulos em ambos os meios na mesma interface. Em a), o ângulo transmitido limite é 90° (sebenta, p. 9, diapositivo 35); em b), a normal da entrada é o eixo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1$ | Índice do meio incidente | 1 |
| $n_2$ | Índice do meio refratado | 1 |
| $\theta_{incidente}$ | Ângulo incidente com a normal | rad |
| $\theta_{refratado}$ | Ângulo refratado com a normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem (entrada) |
|---|---|---|---|
| $n_1$ | 1 | 1 | $n_{ar}=1$ ✅ (1) |
| $n_2$ | 1 | 1 | $n_n=1,475$ ✅ (2) |
| $\theta_{incidente}$ | rad | ° | $\phi_{max}$ 🟧 [4] a calcular |
| $\theta_{refratado}$ | rad | ° | $\alpha$ 🟧 [2] a calcular |

### F3 — Abertura numérica (p. 2)

$$A.N.=\sin\phi=\sqrt{n_{núcleo}^2-n_{bainha}^2}$$

Justificação: ✅ (1), (2), (3) e pedido b); (X), (Y), (W). A expressão $A.N.=\sin\phi$ aplica-se à entrada no ar, como no enunciado e na figura da sebenta, p. 10, diapositivo 37.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $A.N.$ | Abertura numérica | 1 |
| $\phi$ | Semiângulo de aceitação | rad |
| $n_{núcleo}$ | Índice do núcleo | 1 |
| $n_{bainha}$ | Índice da bainha | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A.N.$ | 1 | 1 | 🟧 [3] a calcular |
| $\phi$ | rad | ° | 🟧 [4] a calcular |
| $n_{núcleo}$ | 1 | 1 | 1,475 ✅ (2) |
| $n_{bainha}$ | 1 | 1 | 1,460 ✅ (3) |

### F4 — Lei da reflexão (p. 2)

$$\theta_{incidente}=\theta_{reflectido}$$

Justificação: pedido c), referência ao ângulo de a), (X), (W). A lei mantém a inclinação em cada contacto com a parede.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\theta_{incidente}$ | Ângulo incidente com a normal lateral | rad |
| $\theta_{reflectido}$ | Ângulo refletido com a mesma normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\theta_{incidente}$ | rad | ° | $\theta_c$ [1], a calcular |
| $\theta_{reflectido}$ | rad | ° | 🟧 [5] a calcular |

### G — Relações geométricas e de contagem (não são novas leis físicas)

A normal lateral é perpendicular ao eixo: $\alpha+\theta_c=90^\circ$. O diâmetro é $D=2r$. Num triângulo retângulo entre reflexões, o cateto oposto a $\alpha$ é $D$ e o adjacente é o passo axial $p$, pelo que $\tan\alpha=D/p$. Repetindo esse passo ao longo de $L$, temos $N\approx L/p$ sob (V).

| Símbolo | Significado | SI | Unidade escolhida | Valor/origem |
|---|---|---|---|---|
| $\alpha$ | Ângulo com eixo | rad | ° | [2] a calcular |
| $\theta_c$ | Ângulo crítico lateral | rad | ° | [1] a calcular |
| $r$ | Raio do núcleo | m | m | ✅ (4), converter |
| $D$ | Diâmetro | m | m | [6] a calcular |
| $p$ | Intervalo axial entre reflexões | m | m | [7] a calcular |
| $L$ | Comprimento axial | m | m | ✅ (5), converter |
| $N$ | Número aproximado de reflexões | 1 | reflexões | [8] a calcular |

**Convenção de cálculo:** o SI usa radianos para ângulos; usamos graus por conveniência, pois são os usados pelo professor. Colocar a calculadora em modo DEG. Se se usar RAD, converter os ângulos antes de avaliar as funções trigonométricas. Índices e abertura numérica são adimensionais (unidade 1).

## 5. Tabelas por objeto e conversões

### 5.1. Ar

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_{ar}$ | ✅ (1), formulário p. 2 | Nenhuma | 1 |
| Ângulo de entrada máximo | $\phi_{max}$ | Pedido b) | F3 | [4] a calcular |

### 5.2. Núcleo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_n$ | ✅ (2) 1,475 | Nenhuma | 1,475 |
| Raio | $r$ | ✅ (4) 25 µm | $25\times10^{-6}\,\mathrm m$ | $2,5\times10^{-5}\,\mathrm m$ |
| Diâmetro | $D$ | A partir de ✅ (4) | $2r$ | [6] a calcular |
| Inclinação do raio | $\alpha$ | Geometria | Complementar de [1] | [2] a calcular |

### 5.3. Bainha

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_b$ | ✅ (3) 1,460 | Nenhuma | 1,460 |

### 5.4. Interface núcleo–bainha e fibra completa

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ângulo crítico | $\theta_c$ | Pedido a) | F1 | [1] a calcular |
| Abertura numérica | $A.N.$ | Pedido b), intermédio | F3 | [3] a calcular |
| Ângulo refletido | $\theta_r$ | Pedido c), intermédio | F4 | [5] a calcular |
| Comprimento axial | $L$ | ✅ (5) 1 km | $1\times1000\,\mathrm m$ | $1000\,\mathrm m$ |
| Passo axial | $p$ | Geometria | $D/\tan\alpha$ | [7] a calcular |
| Reflexões | $N$ | Pedido c) | $L/p$ | [8] a calcular |

## 6. Resolução — alínea a)

### 🟧 [1] Calcular o ângulo crítico na interface núcleo–bainha

**Objetivo:** encontrar o limiar de incidência lateral para a luz ficar confinada.

**Fórmula original (F1, formulário, p. 2):**

$$\theta_{crítico}=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

**Justificação:** ✅ (2), (3); (X). O núcleo tem índice 1,475 e a bainha 1,460; logo $n_n>n_b$. A luz incide a partir do núcleo, não do ar. O limite de transmissão é 90° com a normal.

**Dedução a partir de F2 (formulário, p. 2):**

$$n_n\sin\theta_c=n_b\sin90^\circ$$
$$\sin\theta_c=\frac{n_b}{n_n}$$
$$\theta_c=\arcsin\left(\frac{n_b}{n_n}\right)$$

**Valores e origem:**

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_{incidente}=n_n$ | 1 | 1 | 1,475 ✅ (2) |
| $n_{transmitido}=n_b$ | 1 | 1 | 1,460 ✅ (3) |
| $\theta_{transmitido}$ | rad | ° | 90° no limite crítico (sebenta p. 9, diap. 35) |
| $\theta_c$ | rad | ° | [1] a calcular |

**Substituição e cálculo:**

$$\theta_c=\arcsin\left(\frac{1,460}{1,475}\right)$$
$$\theta_c=\arcsin(0,9898305085)$$
$$\boxed{\theta_c=81,82183283^\circ}$$

**Resultado [1]:** ângulo crítico de aproximadamente 81,82° com a normal lateral. A luz pode sofrer reflexão interna total quando o ângulo de incidência excede esse limite.

**Próximo passo:** converter este ângulo lateral num ângulo com o eixo.

### Resposta da alínea a)

$$\boxed{\theta_c\approx81,8^\circ}$$

Coincide numericamente com a resposta do professor. A designação «máximo» é imprecisa para o ângulo medido relativamente à normal; a resposta é o ângulo crítico (limite inferior).

## 7. Resolução — alínea b)

### 🟧 [2] Calcular o ângulo máximo do raio dentro do núcleo com o eixo

**Objetivo:** relacionar a normal lateral com a normal da entrada.

**Relação geométrica:** as duas normais são perpendiculares (Y), pelo que

$$\alpha+\theta_c=90^\circ\quad\Longrightarrow\quad\alpha=90^\circ-\theta_c$$

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\alpha$ | rad | ° | [2] a calcular |
| $\theta_c$ | rad | ° | 81,82183283° [1] |
| Ângulo reto | rad | ° | 90° pela geometria da fibra |

**Substituição e cálculo:**

$$\alpha=90^\circ-81,82183283^\circ$$
$$\boxed{\alpha=8,17816717^\circ}$$

**Resultado [2]:** o raio limite viaja dentro do núcleo a aproximadamente 8,18° relativamente ao eixo. Este é o ângulo refratado na entrada, não o ângulo incidente no ar.

**Próximo passo:** calcular a abertura numérica, que relaciona os índices com a aceitação angular.

### 🟧 [3] Calcular a abertura numérica

**Fórmula original (F3, formulário, p. 2):**

$$A.N.=\sin\phi=\sqrt{n_{núcleo}^2-n_{bainha}^2}$$

Justificação: ✅ (1), (2), (3), pedido b), (X), (Y), (W). Esta expressão consta também da sebenta, p. 10, diapositivo 37.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A.N.$ | 1 | 1 | [3] a calcular |
| $\phi$ | rad | ° | [4] a calcular (não é necessária nesta conta) |
| $n_n$ | 1 | 1 | 1,475 ✅ (2) |
| $n_b$ | 1 | 1 | 1,460 ✅ (3) |

**Substituição e cálculo:**

$$A.N.=\sqrt{1,475^2-1,460^2}$$
$$A.N.=\sqrt{2,175625-2,131600}=\sqrt{0,044025}$$
$$\boxed{A.N.\approx0,20982135}$$

**Resultado [3]:** abertura numérica adimensional; permite calcular o ângulo de incidência máximo no ar.

### 🟧 [4] Calcular o ângulo máximo de incidência no ar

**Fórmula original (F3, formulário p. 2):**

$$A.N.=\sin\phi=\sqrt{n_n^2-n_b^2}$$

Isolando a incógnita: $\phi_{max}=\arcsin(A.N.)$.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A.N.$ | 1 | 1 | 0,20982135 [3] |
| $n_n$ | 1 | 1 | 1,475 ✅ (2), já incorporado em [3] |
| $n_b$ | 1 | 1 | 1,460 ✅ (3), já incorporado em [3] |
| $\phi_{max}$ | rad | ° | [4] a calcular |

**Substituição e cálculo:**

$$\phi_{max}=\arcsin(0,20982135)$$
$$\boxed{\phi_{max}\approx12,11188326^\circ}$$

**Verificação e dedução alternativa com F2 (Lei de Snell, formulário p. 2):**

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1$ | 1 | 1 | 1 ✅ (1) |
| $n_2$ | 1 | 1 | 1,475 ✅ (2) |
| $\theta_{incidente}$ | rad | ° | $\phi_{max}$ [4], a verificar |
| $\theta_{refratado}$ | rad | ° | $\alpha=8,17816717^\circ$ [2] |

$$1\sin\phi_{max}=1,475\sin8,17816717^\circ$$
$$\phi_{max}=\arcsin(1,475\sin8,17816717^\circ)\approx12,11188326^\circ$$

Também se pode deduzir F3 de F1 e F2: como $\sin\alpha=\cos\theta_c$ e $\sin\theta_c=n_b/n_n$,

$$\sin\phi_{max}=n_n\cos\theta_c=n_n\sqrt{1-\sin^2\theta_c}$$
$$\sin\phi_{max}=n_n\sqrt{1-(n_b/n_n)^2}=\sqrt{n_n^2-n_b^2}.$$

A raiz positiva é escolhida por serem ângulos agudos e índices positivos. Não foi introduzida nenhuma nova lei física.

**Resultado [4]:** ângulo de entrada máximo de 12,11° com a normal de entrada. O raio aproxima-se da normal ao entrar no núcleo, coerentemente com $n_n>n_{ar}$.

### Resposta da alínea b)

$$\boxed{\phi_{max}\approx12,1^\circ}$$

Coincide com o professor. Trata-se do semiângulo de aceitação, não da abertura angular total do cone (que seria o dobro).

**Próximo passo:** usar a inclinação interna [2] para contar reflexões.

## 8. Resolução — alínea c)

### 🟧 [5] Determinar o ângulo de reflexão na parede lateral

**Fórmula original F4 (formulário, p. 2):**

$$\theta_{incidente}=\theta_{reflectido}$$

Justificação: pedido c), (X), (W), valor [1].

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\theta_{incidente}$ | rad | ° | 81,82183283° [1] |
| $\theta_{reflectido}$ | rad | ° | [5] a calcular |

**Substituição e cálculo:**

$$\theta_{reflectido}=81,82183283^\circ$$

**Resultado [5]:** a reflexão altera o sentido da componente transversal do raio, mas mantém a inclinação de 8,17816717° [2] relativamente ao eixo. As paredes opostas têm normais paralelas (sentidos opostos); a magnitude dos ângulos repete-se ao longo da fibra.

**Próximo passo:** determinar a distância transversal entre paredes opostas.

### 🟧 [6] Calcular o diâmetro do núcleo

**Relação geométrica:** $D=2r$ (diâmetro é o dobro do raio). Justificação: ✅ (4), (Y).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $r$ | m | m | $25\times10^{-6}$ m ✅ (4), convertido |
| $D$ | m | m | [6] a calcular |
| 2 | 1 | 1 | Dois raios formam um diâmetro |

**Substituição e cálculo:**

$$D=2\times25\times10^{-6}\,\mathrm m$$
$$\boxed{D=50\times10^{-6}\,\mathrm m=5,0\times10^{-5}\,\mathrm m}$$

**Resultado [6]:** diâmetro de 50 µm. Não usar 25 µm: esse é apenas o raio.

**Próximo passo:** calcular a distância horizontal entre B e C.

### 🟧 [7] Calcular o passo axial entre duas reflexões consecutivas

**Relação geométrica:** tangente de um ângulo num triângulo retângulo é cateto oposto dividido por cateto adjacente. No triângulo formado por B e C, o oposto a $\alpha$ é $D$ e o adjacente é $p$.

$$\tan\alpha=\frac{D}{p}\quad\Longrightarrow\quad p=\frac{D}{\tan\alpha}$$

Justificação: ✅ (4), [2], [5], [6]; (X), (Y), (W). A relação é trigonométrica, não uma fórmula física externa. Equivalentemente, $p=D\tan\theta_c$, porque os ângulos são complementares.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\alpha$ | rad | ° | 8,17816717° [2] |
| $D$ | m | m | $5,0\times10^{-5}$ m [6] |
| $p$ | m | m | [7] a calcular |

**Substituição e cálculo:**

$$p=\frac{5,0\times10^{-5}\,\mathrm m}{\tan(8,17816717^\circ)}$$
$$\tan(8,17816717^\circ)\approx0,14371326$$
$$\boxed{p\approx3,47915020\times10^{-4}\,\mathrm m}$$

**Resultado [7]:** aproximadamente 0,348 mm de avanço axial entre reflexões em paredes opostas. Esta distância não é o comprimento do segmento inclinado.

**Próximo passo:** dividir o comprimento axial total por este passo.

### 🟧 [8] Calcular o número aproximado de reflexões

**Relação de contagem:** se cada intervalo axial entre reflexões mede $p$, então um conjunto de $k$ intervalos completos ocupa $kp$. Para uma fibra de comprimento $L$, o número aproximado de contactos é $N\approx L/p$. A diferença devida aos segmentos inicial e final é da ordem de uma reflexão (V), não sendo possível fixar a contagem inteira exata sem a posição de entrada.

Justificação: ✅ (5), [7], (Y), (Z), (W), (V).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $L$ | m | m | $1\times1000=1000$ m ✅ (5) |
| $p$ | m | m | $3,47915020\times10^{-4}$ m [7] |
| $N$ | 1 | reflexões | [8] a calcular |

**Substituição e cálculo:**

$$N\approx\frac{1000\,\mathrm m}{3,47915020\times10^{-4}\,\mathrm m}$$
$$N\approx\frac{1}{3,47915020}\times10^7$$
$$N\approx2,8742651\times10^6$$

**Resultado [8]:** cerca de 2,87 milhões de reflexões. As unidades metro cancelam-se. Arredondando a dois algarismos significativos:

$$\boxed{N\approx2,9\times10^6\text{ reflexões}}$$

### Resposta da alínea c)

Coincide com a resposta do professor: $2,9\times10^6$ reflexões em 1000 m, no modelo meridional e no limite crítico. Uma incidência ligeiramente superior ao ângulo crítico produziria um passo axial maior e menos reflexões para o mesmo comprimento. Se o raio entrasse exatamente no eixo com a direção do eixo, não atingiria a parede lateral.

## 9. Verificação e interpretação

| Verificação | Resultado |
|---|---|
| Condição dos índices | $1,475>1,460$: reflexão interna total possível |
| Razão dos índices | $0,98983<1$: arco-seno definido |
| Ângulos complementares | $81,82183283^\circ+8,17816717^\circ=90^\circ$ |
| Refração ar–núcleo | $12,11^\circ>8,18^\circ$: aproximação à normal |
| Reflexão lateral | Ângulo refletido igual ao incidente, no mesmo meio |
| Dimensões | $p$ em metros; $N$ adimensional |
| Ordem de grandeza | Passo inferior a 1 mm e fibra de 1000 m justificam milhões de reflexões |
| Contagem | Cada contacto conta como uma reflexão; não contar só os contactos na mesma parede (o período completo seria $2p$) |

| Alínea | Resultado | Resposta do professor | Comparação |
|---|---|---|---|
| a) | 81,8° | 81,8° | Coincide; é o ângulo crítico, não o máximo lateral |
| b) | 12,1° | 12,1° | Coincide |
| c) | $2,9\times10^6$ reflexões | $2,9\times10^6$ | Coincide sob as hipóteses explicitadas |

O modelo não calcula perdas, dispersão ou modos eletromagnéticos reais; não foram pedidos nem fornecidos dados para isso. As sebentas tratam da propagação ideal por reflexão interna total.

## 10. Resumo para o exame

**Matéria?** «fibra ótica», «interface núcleo-bainha», «ângulo de incidência», «número de reflexões»: reflexão interna total, refração, abertura numérica e geometria.

**Fórmulas?** Ângulo crítico (F1) para a interface lateral; Snell (F2) ou abertura numérica (F3) para entrada; reflexão (F4) para conservar o ângulo; trigonometria e contagem para a alínea c). Todas as leis físicas utilizadas estão na página 2 do formulário.

**Hipóteses?** (X) fibra ideal reta e homogénea; (Y) raio meridional; (Z) comprimento axial; (W) limite crítico; (V) contagem aproximada.

**Respostas por alínea?**

- a) $\theta_c\approx81,8^\circ$ (limite inferior da incidência lateral).
- b) $\phi_{max}\approx12,1^\circ$ (semiângulo máximo de entrada no ar).
- c) $N\approx2,9\times10^6$ reflexões.

**O que memorizar?** Identificar o meio incidente, desenhar a normal, distinguir ângulo com o eixo e com a parede, converter micrómetros para metros, usar o diâmetro entre paredes opostas e distinguir passo axial do trajeto inclinado. Não arredondar os ângulos demasiado cedo.

**Cadeia de cálculo:** [1] ângulo crítico → [2] ângulo interno → [3] abertura numérica → [4] entrada máxima → [5] reflexão → [6] diâmetro → [7] passo axial → [8] contagem.

## 11. Referências e utilização no VS Code

- `Formulário.pdf`, página 2: índice do ar, ângulo crítico, lei de Snell, lei da reflexão e abertura numérica.
- `Aulas_8_9.pdf`, páginas 8–10 (diapositivos 29–37): conceitos e esquema da fibra.
- Enunciado e respostas fornecidos pelo professor.

Extrair o ZIP mantendo o PNG e o Markdown na mesma pasta. Abrir `Resolucao_Exercicio_17.md` no VS Code e usar `Ctrl + Shift + V`. A imagem tem caminho relativo e as expressões usam delimitadores LaTeX Markdown. A pré-visualização depende do suporte matemático do VS Code.
