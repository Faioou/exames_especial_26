![alt text](image-1.png)
![alt text](image.png)

# Exercício 18 — Refração e reflexão da luz

**Objetivos:** a) calcular o índice de refração do líquido, $n_L$; b) calcular o índice de refração do plástico, $n$; c) calcular o tempo $t$ que a luz permanece no plástico.

**Atenção ao desenho original:** $\theta_1$ é medido em relação à **normal** ao topo; $\theta_2$ é medido em relação à **face lateral vertical**; e $\theta_3$ é medido em relação à **face inferior horizontal**. A lei de Snell, pelo contrário, usa sempre ângulos medidos **em relação à normal**. Esta é a principal dificuldade do exercício.

Os pontos **A**, **B** e **C** do esboço representam, respetivamente, a entrada no plástico, a reflexão na parede lateral e a saída pela face inferior. As setas indicam o sentido de propagação, conforme a figura do enunciado.

---

## 1. Fundamentação — leitura literal do enunciado e dados ✅

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um feixe de luz que viaja no ar ($n_{ar}=1$)» | ✅ **(1)** Índice de refração do ar: $n_{ar}=1$ (sem unidade). | Como a luz atravessa a interface ar–plástico, justifica-se a **lei de Snell** nessa interface. |
| «incide sobre um bloco de plástico segundo um ângulo $\theta_1=45°$» | ✅ **(2)** Ângulo de incidência no topo: $\theta_1=45°$, medido em relação à normal vertical. | Permite escrever $n_{ar}\sin\theta_1=n\sin\alpha$. O índice $n$ e o ângulo interno $\alpha$ estão por determinar. |
| «sofre uma reflexão na parede vertical do bloco, refratando parte do feixe, em que o ângulo $\theta_2=14°$» | ✅ **(3)** Ângulo do raio transmitido para o líquido na face lateral: $\theta_2=14°$, **medido à face vertical**. O raio que permanece no plástico é refletido. | Na parede lateral, usam-se a **lei da reflexão** para o raio que continua no bloco e a **lei de Snell** para o raio que sai para o líquido. Primeiro é necessário converter $\theta_2$ para o ângulo com a normal horizontal. |
| «A componente transmitida dentro do bloco emerge para o líquido segundo um ângulo $\theta_3=60°$» | ✅ **(4)** Ângulo de saída pela face inferior: $\theta_3=60°$, **medido à superfície horizontal**. | Justifica a **lei de Snell** na interface plástico–líquido; o ângulo com a normal vertical é o complementar de $60°$. |
| «Se a luz entrar no plástico a uma distância da extremidade, $L=50\ \mathrm{cm}$ (ver figura)» | ✅ **(5)** Distância horizontal entre A e a face lateral B: $L=50\ \mathrm{cm}$. | Justifica a **geometria trigonométrica** do percurso no plástico, depois de converter $L$ para metros. |
| «quanto tempo demora o raio a viajar dentro do plástico?» | Incógnita **🟧 [10]**: $t=?$ (s). Não é fornecido um tempo. | Justifica usar a **velocidade de propagação** $v=c/n$ e a relação entre distância, velocidade e tempo, deduzida de $v=dx/dt$. |

**Não confundir:** $\theta_2$ e $\theta_3$ são ângulos que o enunciado assinala junto às **faces**; os ângulos usados na lei de Snell são os correspondentes ângulos com as **normais**. A normal é a reta perpendicular à superfície no ponto onde o raio a encontra.

### Valor de referência do formulário

O *Formulário.pdf*, **página 1**, indica $c=3,0\times10^8\ \mathrm{m/s}$ como constante física (velocidade da luz no vácuo). É uma constante fornecida pelo material da disciplina, **não** um dado numérico do texto do exercício.

### Confirmação nas sebentas do professor

- **Aulas_8_9.pdf, página 8, diapositivos 29–30:** reflexão, refração, definição da normal e lei de Snell.
- **Aulas_8_9.pdf, página 8, diapositivos 31–32:** aproximação/afastamento da normal; relação $v=c/n$.
- **Aulas_8_9.pdf, página 9, diapositivo 33:** forma $n_1\sin\theta_1=n_2\sin\theta_2$.
- **Aulas_8_9.pdf, página 9, diapositivos 34–35:** reflexão interna total e ângulo crítico (úteis na verificação, embora não sejam necessários às contas principais).
- **1_aula inicial.pdf, página 5, diapositivo 9:** utilização de unidades SI; **página 9, diapositivos 17–18:** análise dimensional e notação científica.

Estas referências **confirmam os conceitos**. A escolha de cada expressão é justificada pelos excertos do exercício na tabela anterior.

---

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | As faces do plástico representadas são planas; topo e base são horizontais, e a parede lateral é vertical. | É a geometria explícita da figura. | Para estabelecer normais horizontais e verticais, ângulos complementares e triângulos retângulos. |
| **(Y)** | Aplicam-se as leis de Snell e da reflexão especular nas interfaces; o plástico e o líquido são meios homogéneos e isotrópicos. | É o modelo de ótica geométrica usado no formulário e nas aulas; o enunciado não descreve variação do material. | Para conservar o índice e a velocidade no interior de cada material e manter os raios retilíneos entre interfaces. |
| **(Z)** | Após a reflexão na parede lateral vertical, a componente do raio que continua no plástico percorre B–C com o mesmo ângulo $\alpha$ em relação à vertical que percorria A–B. | Decorre da lei da reflexão aplicada a uma parede vertical: a componente horizontal inverte o sentido, mantendo-se a inclinação em módulo. | Para comparar a refração no topo com a refração na base e construir os triângulos da alínea c). |
| **(W)** | Os pontos A (entrada superior) e C (saída inferior) estão alinhados verticalmente, tal como representa o tracejado da figura. | É uma característica **do desenho**, não uma distância expressamente enunciada por palavras. | **Essencial para c):** permite concluir que a projeção horizontal de B–C também mede $L$. Sem este alinhamento, o tempo não fica determinado apenas com $L$. |
| **(V)** | Considera-se a velocidade de propagação constante dentro do plástico e desprezam-se atrasos microscópicos associados à interação com as interfaces. | Modelo habitual da ótica geométrica em meios homogéneos. | Para somar os tempos dos dois troços através de $t=d/v$. |

**Distinguir facto de hipótese:** a reflexão lateral, a refração e os três ângulos são dados; o alinhamento vertical A–C é lido na figura **(W)**. Se não se aceitar (W), a resposta de **c)** será apenas **condicionada** à posição de C. Não há qualquer necessidade de admitir «regime estacionário»; trata-se de uma propagação de luz, não de um problema de transferência de calor.

---

## 3. Fórmulas do formulário, com justificação e unidades SI

### F1 — Lei de Snell (Formulário.pdf, p. 2)

**Expressão original do formulário:**

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}$$

**Justificada por:** ✅ (1), ✅ (2), ✅ (3) e ✅ (4), consoante a interface. **Hipóteses:** (X), (Y) e, na base, (Z).

**Tabela SI — todos os símbolos:**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1$ | Índice de refração do meio de incidência | Sem unidade (adimensional) |
| $n_2$ | Índice de refração do meio de transmissão | Sem unidade (adimensional) |
| $\theta_{incidente}$ | Ângulo do raio incidente com a normal | rad (radiano; adimensional) |
| $\theta_{refractado}$ | Ângulo do raio refratado com a normal | rad (radiano; adimensional) |

**Tabela de aplicação — interface superior A, ar $\rightarrow$ plástico:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_1=n_{ar}$ | Sem unidade | Sem unidade | $1$, ✅ (1) |
| $n_2=n$ | Sem unidade | Sem unidade | **a calcular**, 🟧 [4] |
| $\theta_{incidente}=\theta_1$ | rad | graus (°), modo DEG | $45°$, ✅ (2) |
| $\theta_{refractado}=\alpha$ | rad | graus (°), modo DEG | **a calcular**, 🟧 [5] |

**Tabela de aplicação — interface lateral B, plástico $\rightarrow$ líquido:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_1=n$ | Sem unidade | Sem unidade | **a calcular**, 🟧 [4] |
| $n_2=n_L$ | Sem unidade | Sem unidade | **a calcular**, 🟧 [2] |
| $\theta_{incidente}=90°-\alpha$ | rad | graus (°), modo DEG | **a calcular**, a partir de 🟧 [5], (X) e (Z) |
| $\theta_{refractado}=\beta_2$ | rad | graus (°), modo DEG | **a calcular**, 🟧 [3], a partir de ✅ (3) |

**Tabela de aplicação — interface inferior C, plástico $\rightarrow$ líquido:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_1=n$ | Sem unidade | Sem unidade | **a calcular**, 🟧 [4] |
| $n_2=n_L$ | Sem unidade | Sem unidade | **a calcular**, 🟧 [2] |
| $\theta_{incidente}=\alpha$ | rad | graus (°), modo DEG | **a calcular**, 🟧 [5], hipótese (Z) |
| $\theta_{refractado}=\beta_3$ | rad | graus (°), modo DEG | **a calcular**, 🟧 [1], a partir de ✅ (4) |

**Porquê graus?** O radiano é a unidade SI de ângulo plano; os dados estão em graus. É válido calcular $\sin45°$, $\sin30°$, etc., desde que a calculadora esteja em **DEG**. Se estiver em radianos, deve-se converter $\theta(\mathrm{rad})=\theta(°)\pi/180$.

### F2 — Lei da reflexão (Formulário.pdf, p. 2)

**Expressão original do formulário:**

$$\theta_{incidente}=\theta_{reflectido}$$

**Justificada por:** excerto «sofre uma reflexão na parede vertical», ✅ (3). **Hipóteses:** (X), (Y).

**Tabela SI — todos os símbolos:**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\theta_{incidente}$ | Ângulo de incidência com a normal à parede lateral | rad |
| $\theta_{reflectido}$ | Ângulo de reflexão com a mesma normal | rad |

**Tabela de aplicação:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\theta_{incidente}$ | rad | graus (°) | $90°-\alpha$; $\alpha$ **a calcular**, 🟧 [5] |
| $\theta_{reflectido}$ | rad | graus (°) | Igual ao incidente, por F2; (Y), (Z) |

Consequência geométrica: os troços **A–B** e **B–C** fazem ambos o ângulo $\alpha$ com a **vertical**, embora um tenha componente horizontal para a esquerda e o outro para a direita.

### F3 — Índice de refração (Formulário.pdf, p. 2)

**Expressão original:**

$$n=\frac{c}{v}$$

**Justificada por:** a luz propaga-se dentro do plástico e pede-se o respetivo tempo, ✅ (5) e pergunta c). **Hipóteses:** (Y), (V).

**Tabela SI — todos os símbolos:**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n$ | Índice de refração do plástico | Sem unidade |
| $c$ | Velocidade da luz no vácuo | $\mathrm{m/s}$ |
| $v$ | Velocidade da luz no plástico | $\mathrm{m/s}$ |

**Tabela de aplicação:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n$ | Sem unidade | Sem unidade | **a calcular**, 🟧 [4] |
| $c$ | $\mathrm{m/s}$ | $\mathrm{m/s}$ | $3,0\times10^8\ \mathrm{m/s}$, constante do *Formulário.pdf*, p. 1 |
| $v$ | $\mathrm{m/s}$ | $\mathrm{m/s}$ | **a calcular**, 🟧 [9] |

Da expressão original, por álgebra: $v=c/n$.

### F4 — Velocidade (Formulário.pdf, p. 1)

**Expressão original:**

$$v=\frac{dx}{dt}$$

**Justificada por:** «quanto tempo demora o raio a viajar dentro do plástico?», pergunta c), e distância ✅ (5). **Hipóteses:** (Y), (V).

**Tabela SI — todos os símbolos:**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $v$ | Velocidade ao longo do percurso retilíneo | $\mathrm{m/s}$ |
| $x$ | Coordenada de distância ao longo do raio | m |
| $t$ | Tempo | s |
| $dx$, $dt$ | Incrementos infinitesimais de distância e tempo | m, s |

**Tabela de aplicação:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $v$ | $\mathrm{m/s}$ | $\mathrm{m/s}$ | **a calcular**, 🟧 [9] |
| $x$ / $dx$ | m | m | Comprimento total $d$ **a calcular**, 🟧 [8] |
| $t$ / $dt$ | s | s | Tempo total **a calcular**, 🟧 [10] |

Com velocidade constante (V) e somando os tempos ao longo dos dois segmentos, a integração de F4 dá $d=vt$, logo **$t=d/v$**. Isto é uma **dedução** de F4, não uma fórmula física introduzida fora do formulário.

### Geometria e trigonometria auxiliares (não são novas leis físicas)

Pelas faces perpendiculares (X), os ângulos medidos com a face e com a normal são complementares:

$$\beta_2=90°-\theta_2,\qquad \beta_3=90°-\theta_3.$$

Pelos triângulos retângulos, $\sin\alpha=\text{cateto oposto}/\text{hipotenusa}$; logo $L=s_1\sin\alpha$ e, se (W) for válido, $L=s_2\sin\alpha$. Usaremos também a identidade matemática $\sin^2\alpha+\cos^2\alpha=1$. Estas relações resultam da **geometria do desenho**.

---

## 4. Sistema de unidades e incógnitas pela ordem de cálculo 🟧

| Referência | Alínea | Incógnita / valor derivado | Unidade pretendida | Antes da conta |
|---|---|---|---|---|
| 🟧 **[1]** | a) | $\beta_3$, ângulo de saída na base medido à normal | ° | **a calcular** |
| 🟧 **[2]** | a) | $n_L$, índice do líquido | Sem unidade | **a calcular** |
| 🟧 **[3]** | b) | $\beta_2$, ângulo na lateral medido à normal | ° | **a calcular** |
| 🟧 **[4]** | b) | $n$, índice do plástico | Sem unidade | **a calcular** |
| 🟧 **[5]** | c) | $\alpha$, ângulo do raio interno com a vertical | ° | **a calcular** |
| 🟧 **[6]** | c) | $s_1$, percurso A–B | m | **a calcular** |
| 🟧 **[7]** | c) | $s_2$, percurso B–C | m | **a calcular** |
| 🟧 **[8]** | c) | $d=s_1+s_2$, percurso total no plástico | m | **a calcular** |
| 🟧 **[9]** | c) | $v$, velocidade no plástico | m/s | **a calcular** |
| 🟧 **[10]** | c) | $t$, tempo de permanência no plástico | s | **a calcular** |

**Conversão necessária:**

$$L=50\ \mathrm{cm}\times\frac{1\ \mathrm{m}}{100\ \mathrm{cm}}=0,50\ \mathrm{m}\quad\text{(✅ (5)).}$$

Não se atribui qualquer valor à **altura** nem à **largura total** do bloco: não são fornecidas. A dimensão $L$ é apenas a separação horizontal do ponto de entrada à parede lateral.

---

## 5. Tabelas por objeto, material e interface

### 5.1. Meio exterior: ar

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final disponível |
|---|---|---|---|---|
| Índice de refração | $n_{ar}$ | ✅ (1), $1$ | Nenhuma | $1$ (sem unidade) |
| Ângulo de incidência no topo | $\theta_1$ | ✅ (2), $45°$ | Já é medido à normal | $45°$ |
| Velocidade da luz no vácuo (constante de referência) | $c$ | Formulário, p. 1 | Já em SI | $3,0\times10^8\ \mathrm{m/s}$ |

### 5.2. Meio exterior: líquido

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final disponível |
|---|---|---|---|---|
| Ângulo de saída na face lateral, com a face | $\theta_2$ | ✅ (3), $14°$ | Subtrair a $90°$ para obter o ângulo à normal | $\beta_2$: **a calcular**, [3] |
| Ângulo de saída na face inferior, com a face | $\theta_3$ | ✅ (4), $60°$ | Subtrair a $90°$ para obter o ângulo à normal | $\beta_3$: **a calcular**, [1] |
| Índice de refração do líquido | $n_L$ | Pergunta a) | Snell no topo e na base | **a calcular**, [2] |

### 5.3. Bloco de plástico

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final disponível |
|---|---|---|---|---|
| Índice de refração | $n$ | Pergunta b) | Combinar Snell nas interfaces superior e lateral | **a calcular**, [4] |
| Inclinação do raio com a vertical | $\alpha$ | Decorre de ✅ (1), ✅ (2), (Y) | Snell na face superior | **a calcular**, [5] |
| Velocidade de propagação | $v$ | Nenhum valor direto | $v=c/n$ (F3) | **a calcular**, [9] |
| Tempo de percurso | $t$ | Pergunta c) | $t=d/v$ (F4) | **a calcular**, [10] |

### 5.4. Segmento A–B (entrada até à reflexão lateral)

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final disponível |
|---|---|---|---|---|
| Projeção horizontal | $L$ | ✅ (5), $50\ \mathrm{cm}$ | $50/100=0,50$ | $0,50\ \mathrm{m}$ |
| Inclinação com a vertical | $\alpha$ | (X), (Y) | $\sin\alpha=L/s_1$ | **a calcular**, [5] |
| Comprimento do raio | $s_1$ | Geometria | $s_1=L/\sin\alpha$ | **a calcular**, [6] |

### 5.5. Segmento B–C (após reflexão até à saída)

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final disponível |
|---|---|---|---|---|
| Projeção horizontal | $L$ | ✅ (5) e alinhamento (W) | $|x_C-x_B|=|x_A-x_B|=L$ | $0,50\ \mathrm{m}$, condicionado a (W) |
| Inclinação com a vertical | $\alpha$ | Reflexão lateral, (Z) | A mesma de A–B, em módulo | **a calcular**, [5] |
| Comprimento do raio | $s_2$ | Geometria, (W) | $s_2=L/\sin\alpha$ | **a calcular**, [7] |

### 5.6. Conjunto dos dois segmentos dentro do plástico

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final disponível |
|---|---|---|---|---|
| Distância percorrida | $d$ | Segmentos [6] e [7] | $d=s_1+s_2$ | **a calcular**, [8] |
| Velocidade comum | $v$ | Índice [4], constante $c$ | $v=c/n$ | **a calcular**, [9] |
| Tempo total | $t$ | Distância [8], velocidade [9] | $t=d/v$ | **a calcular**, [10] |

---

# 6. Resolução passo a passo

## Alínea a) — Determinar o índice de refração do líquido, $n_L$

### Passo 🟧 [1] — Converter o ângulo de saída na base para a normal

**Objetivo:** encontrar o ângulo efetivamente usado pela lei de Snell na interface inferior.

**Fórmula primeiro:** relação geométrica entre uma face e a sua normal (X):

$$\beta_3=90°-\theta_3.$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\theta_3$ | $60°$ | ✅ (4), ângulo com a face horizontal |
| $90°$ | Ângulo reto | Perpendicularidade da normal e da face, (X) |
| $\beta_3$ | **a calcular**, ° | 🟧 [1], ângulo com a normal |

**Substituição:** $\beta_3=90°-60°$.

**Cálculo:** $90-60=30$.

**Resultado 🟧 [1]:**

$$\boxed{\beta_3=30°}$$

**Próximo passo:** aplicar Snell na entrada A e na saída C, ligando as duas expressões pelo mesmo ângulo interno $\alpha$ (Z).

### Passo 🟧 [2] — Calcular $n_L$

**Objetivo:** eliminar o índice do plástico $n$ e o ângulo interno $\alpha$, ainda desconhecidos, para determinar apenas o índice do líquido.

**Fórmula original F1 (Formulário.pdf, p. 2):**

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}.$$

**Aplicação no topo A:**

$$n_{ar}\sin\theta_1=n\sin\alpha.\qquad\text{(I)}$$

**Aplicação na base C:** pela reflexão na parede vertical, o raio B–C conserva o ângulo $\alpha$ com a normal vertical à base (Z):

$$n\sin\alpha=n_L\sin\beta_3.\qquad\text{(II)}$$

**Valores e origens — todos os símbolos:**

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $n_{ar}$ | $1$ (sem unidade) | ✅ (1) |
| $\theta_1$ | $45°$ | ✅ (2) |
| $n$ | **a calcular** | 🟧 [4], cancela ao combinar as equações |
| $\alpha$ | **a calcular**, ° | 🟧 [5], cancela ao combinar as equações |
| $n_L$ | **a calcular** | 🟧 [2] |
| $\beta_3$ | $30°$ | 🟧 [1] |

**Igualdade física:** o lado direito de (I) e o lado esquerdo de (II) são precisamente o mesmo produto $n\sin\alpha$; esta igualdade resulta de se tratar do **mesmo plástico** e do mesmo ângulo com a vertical em A–B e B–C, após a reflexão (Y), (Z).

**Substituição:**

$$1\sin45°=n_L\sin30°.$$

**Cálculos:**

$$n_L=\frac{1\sin45°}{\sin30°}$$

$$n_L=\frac{0,7071067812}{0,5}=1,414213562\ldots$$

**Resultado 🟧 [2]:**

$$\boxed{n_L\approx1,41\quad\text{(adimensional)}}$$

**Sentido físico:** o índice é superior a 1, pelo que a luz se propaga no líquido mais lentamente do que no vácuo. **Próximo passo:** obter o índice do plástico usando a refração lateral.

**Resposta da alínea a):** $\boxed{n_L\approx1,41}$. **Professor:** 1,41 — **coincide**.

---

## Alínea b) — Determinar o índice de refração do plástico, $n$

### Passo 🟧 [3] — Converter o ângulo lateral para a normal

**Objetivo:** obter o ângulo do raio refratado B–líquido em relação à normal **horizontal** à parede.

**Fórmula primeiro (geometria, X):**

$$\beta_2=90°-\theta_2.$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\theta_2$ | $14°$ | ✅ (3), medido com a parede vertical |
| $90°$ | Ângulo reto | Normal perpendicular à parede, (X) |
| $\beta_2$ | **a calcular**, ° | 🟧 [3] |

**Substituição:** $\beta_2=90°-14°$.

**Cálculo:** $90-14=76$.

**Resultado 🟧 [3]:**

$$\boxed{\beta_2=76°}$$

**Próximo passo:** combinar Snell na lateral com Snell no topo.

### Passo 🟧 [4] — Calcular $n$

**Objetivo:** determinar $n$ sem precisar de conhecer antecipadamente $\alpha$.

**Fórmula original F1 (Formulário.pdf, p. 2):**

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}.$$

**Na parede lateral B:** a normal é horizontal e o raio incidente faz $\alpha$ com a vertical. Portanto, faz **$90°-\alpha$ com a horizontal**:

$$n\sin(90°-\alpha)=n_L\sin\beta_2.$$

Pelas identidades trigonométricas $\sin(90°-\alpha)=\cos\alpha$ e $\sin76°=\cos14°$:

$$n\cos\alpha=n_L\cos14°.\qquad\text{(III)}$$

**No topo A**, mantém-se a equação já justificada:

$$n\sin\alpha=n_{ar}\sin45°.\qquad\text{(I)}$$

**Valores e origens — todos os símbolos:**

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $n$ | **a calcular** | 🟧 [4] |
| $\alpha$ | **a calcular**, ° | 🟧 [5], será eliminado matematicamente |
| $n_L$ | $1,414213562\ldots$ | 🟧 [2], não arredondado nas contas |
| $\beta_2$ | $76°$ | 🟧 [3] |
| $\theta_2$ | $14°$ | ✅ (3) |
| $n_{ar}$ | $1$ | ✅ (1) |
| $\theta_1$ | $45°$ | ✅ (2) |

**Dedução algébrica:** elevando (I) e (III) ao quadrado e somando:

$$n^2\sin^2\alpha+n^2\cos^2\alpha=(n_{ar}\sin45°)^2+(n_L\cos14°)^2.$$

Como $\sin^2\alpha+\cos^2\alpha=1$:

$$n^2=(n_{ar}\sin45°)^2+(n_L\cos14°)^2.$$

**Substituição numérica:**

$$n=\sqrt{(1\sin45°)^2+(1,414213562\ldots\cos14°)^2}.$$

**Cálculos:**

$$n=\sqrt{(0,7071067812)^2+(1,3722053756)^2}$$

$$n=\sqrt{0,5000000000+1,8829475929}$$

$$n=\sqrt{2,3829475929}=1,5436798868\ldots$$

Escolhe-se a raiz **positiva**, porque o índice de refração é uma grandeza positiva.

**Resultado 🟧 [4]:**

$$\boxed{n\approx1,54\quad\text{(adimensional)}}$$

**Sentido físico:** o plástico apresenta um índice ligeiramente superior ao do líquido, $n>n_L$, de acordo com a direção observada dos raios transmitidos. **Próximo passo:** conhecer $\alpha$ para calcular os comprimentos dos percursos.

**Resposta da alínea b):** $\boxed{n\approx1,54}$. **Professor:** 1,54 — **coincide**.

---

## Alínea c) — Tempo de viagem dentro do plástico

### Passo 🟧 [5] — Calcular o ângulo interno $\alpha$

**Objetivo:** encontrar a inclinação do raio que permite calcular as distâncias percorridas.

**Fórmula original F1 (Formulário.pdf, p. 2):**

$$n_{ar}\sin\theta_1=n\sin\alpha.$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $n_{ar}$ | $1$ | ✅ (1) |
| $\theta_1$ | $45°$ | ✅ (2) |
| $n$ | $1,5436798868\ldots$ | 🟧 [4] |
| $\alpha$ | **a calcular**, ° | 🟧 [5] |

**Substituição:** $1\sin45°=1,5436798868\ldots\sin\alpha$.

**Cálculos:**

$$\sin\alpha=\frac{0,7071067812}{1,5436798868\ldots}=0,4580656827\ldots$$

$$\alpha=\arcsin(0,4580656827\ldots)=27,26235981°.$$ 

O ângulo é agudo porque, pela figura, o raio interno avança para baixo e para a esquerda; não se escolhe outra solução matemática do seno incompatível com a geometria.

**Resultado 🟧 [5]:**

$$\boxed{\alpha\approx27,26°}$$

**Próximo passo:** usar o triângulo retângulo A–B, cuja projeção horizontal mede $L=0,50\ \mathrm{m}$.

### Passo 🟧 [6] — Percurso A–B, $s_1$

**Objetivo:** calcular o comprimento do primeiro segmento, do topo até à parede lateral.

**Fórmula primeiro (geometria do triângulo retângulo, X):**

$$\sin\alpha=\frac{L}{s_1}\quad\Longrightarrow\quad s_1=\frac{L}{\sin\alpha}.$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $L$ | $0,50\ \mathrm{m}$ | ✅ (5), conversão $50\ \mathrm{cm}/100$ |
| $\alpha$ | $27,26235981°$ | 🟧 [5] |
| $s_1$ | **a calcular**, m | 🟧 [6] |

**Substituição:**

$$s_1=\frac{0,50\ \mathrm{m}}{\sin27,26235981°}.$$

**Cálculos:**

$$s_1=\frac{0,50\ \mathrm{m}}{0,4580656827\ldots}=1,0915465159\ldots\ \mathrm{m}.$$

**Resultado 🟧 [6]:**

$$\boxed{s_1\approx1,09155\ \mathrm{m}}$$

**Sentido físico:** o percurso inclinado é maior do que a sua projeção horizontal $L$. **Próximo passo:** calcular B–C.

### Passo 🟧 [7] — Percurso B–C, $s_2$

**Objetivo:** encontrar o comprimento do segundo segmento, após a reflexão.

**Fórmula primeiro (geometria):**

$$\sin\alpha=\frac{L}{s_2}\quad\Longrightarrow\quad s_2=\frac{L}{\sin\alpha}.$$

**Justificação específica:** pela reflexão na parede vertical (Z), o segmento B–C faz o mesmo ângulo $\alpha$ com a vertical; pela posição de C debaixo de A indicada na figura (W), a projeção horizontal B–C mede **também** $L$.

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $L$ | $0,50\ \mathrm{m}$ | ✅ (5) e hipótese geométrica (W) |
| $\alpha$ | $27,26235981°$ | 🟧 [5] e reflexão (Z) |
| $s_2$ | **a calcular**, m | 🟧 [7] |

**Substituição:** $s_2=0,50\ \mathrm{m}/\sin27,26235981°$.

**Cálculo:** $s_2=0,50\ \mathrm{m}/0,4580656827\ldots=1,0915465159\ldots\ \mathrm{m}$.

**Resultado 🟧 [7]:**

$$\boxed{s_2\approx1,09155\ \mathrm{m}}$$

**Próximo passo:** somar os segmentos. Note-se que $s_1=s_2$ **não é uma lei geral** da reflexão: aqui resulta da geometria particular (W).

### Passo 🟧 [8] — Percurso total no plástico, $d$

**Objetivo:** determinar a distância sobre a qual a luz se propaga **dentro do plástico**, sem incluir os trajetos no ar ou no líquido.

**Fórmula primeiro (soma geométrica de segmentos consecutivos):**

$$d=s_1+s_2.$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $s_1$ | $1,0915465159\ldots\ \mathrm{m}$ | 🟧 [6] |
| $s_2$ | $1,0915465159\ldots\ \mathrm{m}$ | 🟧 [7] |
| $d$ | **a calcular**, m | 🟧 [8] |

**Substituição:** $d=1,0915465159\ldots\ \mathrm{m}+1,0915465159\ldots\ \mathrm{m}$.

**Cálculo:** $d=2,1830930319\ldots\ \mathrm{m}$.

**Resultado 🟧 [8]:**

$$\boxed{d\approx2,18309\ \mathrm{m}}$$

**Próximo passo:** calcular a velocidade da luz no plástico.

### Passo 🟧 [9] — Velocidade da luz dentro do plástico, $v$

**Objetivo:** converter o índice de refração do plástico numa velocidade de propagação.

**Fórmula original F3 (Formulário.pdf, p. 2):**

$$n=\frac{c}{v}\quad\Longrightarrow\quad v=\frac{c}{n}.$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $n$ | $1,5436798868\ldots$ (sem unidade) | 🟧 [4] |
| $c$ | $3,0\times10^8\ \mathrm{m/s}$ | Constante, *Formulário.pdf*, p. 1 |
| $v$ | **a calcular**, m/s | 🟧 [9] |

**Substituição:**

$$v=\frac{3,0\times10^8\ \mathrm{m/s}}{1,5436798868\ldots}.$$

**Cálculo:**

$$v=194\,340\,810,3\ldots\ \mathrm{m/s}.$$

**Resultado 🟧 [9]:**

$$\boxed{v\approx1,94341\times10^8\ \mathrm{m/s}}$$

**Sentido físico:** $v<c$, pois $n>1$. **Próximo passo:** dividir o percurso total por esta velocidade.

### Passo 🟧 [10] — Tempo total de viagem no plástico, $t$

**Objetivo:** calcular o tempo que o raio gasta desde A até C, **somando ambos os segmentos**.

**Fórmula original F4 (Formulário.pdf, p. 1):** $v=dx/dt$. Como $v$ é constante no plástico (V), deduz-se $d=vt$ e:

$$t=\frac{d}{v}.$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $d$ | $2,1830930319\ldots\ \mathrm{m}$ | 🟧 [8], soma de [6] e [7] |
| $v$ | $1,9434081027\ldots\times10^8\ \mathrm{m/s}$ | 🟧 [9] |
| $t$ | **a calcular**, s | 🟧 [10] |

**Substituição:**

$$t=\frac{2,1830930319\ldots\ \mathrm{m}}{1,9434081027\ldots\times10^8\ \mathrm{m/s}}.$$

**Cálculo e unidades:**

$$t=1,1233322681\ldots\times10^{-8}\ \mathrm{s}.$$

Arredondando a dois algarismos significativos:

**Resultado 🟧 [10]:**

$$\boxed{t\approx1,1\times10^{-8}\ \mathrm{s}}$$

**Interpretação:** o raio demora aproximadamente **11 nanossegundos** a percorrer os dois segmentos dentro do plástico.

**Resposta da alínea c):** $\boxed{t\approx1,1\times10^{-8}\ \mathrm{s}}$, **condicionada** à geometria da figura, nomeadamente a (W). **Professor:** $1,1\times10^{-8}\ \mathrm{s}$ — **coincide**.

---

## 7. Verificação, coerência física e limitações

### 7.1. Verificação das interfaces pela lei de Snell

**Topo A:**

$$n_{ar}\sin45°=1\times0,707107\approx0,707107,$$

$$n\sin27,26236°\approx1,543680\times0,458066\approx0,707107.$$

**Lateral B:** o ângulo interno com a normal horizontal é $90°-27,26236°=62,73764°$; o externo é $\beta_2=76°$.

$$n\sin62,73764°\approx1,543680\times0,888918=1,372205,$$

$$n_L\sin76°\approx1,414214\times0,970296=1,372205.$$

**Base C:**

$$n\sin27,26236°\approx0,707107,\qquad n_L\sin30°\approx1,414214\times0,5=0,707107.$$

Portanto, as três interfaces são **mutuamente coerentes**, sem substituir indevidamente um ângulo com a face por um ângulo com a normal.

### 7.2. Verificação de unidades

- Os índices de refração $n_L$ e $n$ são **adimensionais**.
- As distâncias $s_1$, $s_2$, $d$ estão em **metros**.
- $v=c/n$ tem unidade **m/s**.
- Em $t=d/v$: $\mathrm{m}/(\mathrm{m/s})=\mathrm{s}$.
- $1,1233\times10^{-8}\ \mathrm{s}=11,233\ \mathrm{ns}$, porque $1\ \mathrm{ns}=10^{-9}\ \mathrm{s}$.

### 7.3. Verificação dos sentidos e da reflexão

A luz entra **para baixo e para a esquerda**. Na parede lateral vertical, a reflexão inverte a componente horizontal, passando a mover-se **para baixo e para a direita** no bloco. Na base horizontal, o raio emerge **para baixo e para a direita** no líquido, como no desenho. Na parede lateral, uma parte é transmitida **para baixo e para a esquerda** ao líquido. Os sentidos são os da figura, não uma escolha arbitrária.

Além disso, $n\approx1,54368>n_L\approx1,41421$. O ângulo crítico da interface lateral seria, só como **verificação** (expressão disponível no *Formulário.pdf*, p. 2):

$$\theta_c=\arcsin\left(\frac{n_L}{n}\right)\approx66,37°.$$

Como o ângulo de incidência lateral é $62,74°<66,37°$, é possível haver **transmissão lateral**, como indica o enunciado: não há reflexão interna total nessa parede.

### 7.4. A limitação importante da alínea c)

A igualdade $s_2=s_1$ depende de C estar **verticalmente abaixo de A**, tal como sugere a linha vertical tracejada original (W). Se C estivesse noutro ponto da base, a projeção horizontal de B–C seria uma distância desconhecida $D$, e não necessariamente $L$. Nesse caso:

$$t=\frac{L+D}{v\sin\alpha},$$

com $D$ **indeterminado**. Logo, o texto isolado (sem a figura ou outra dimensão geométrica) não permitiria fixar o valor numérico de c). A resolução usual do professor adota o alinhamento representado.

---

## 8. Resumo para o exame

| Pergunta | Resposta que deve saber justificar |
|---|---|
| **Matéria?** | Refração em três interfaces, reflexão numa face lateral, índice de refração e velocidade/tempo de propagação. Excerto-chave: «sofre uma reflexão [...] refratando parte do feixe». |
| **Fórmulas?** | **Snell:** $n_1\sin i=n_2\sin r$ (*Formulário.pdf*, p. 2) porque a luz muda de meio. **Reflexão:** $i=r$ (p. 2) porque o raio reflete na parede. **Índice:** $n=c/v$ (p. 2) porque a velocidade depende do meio. **Velocidade:** $v=dx/dt$ (p. 1) porque se pretende calcular tempo. Geometria: $\sin\alpha=L/s$. |
| **Hipóteses?** | (X) faces perpendiculares; (Y) meios homogéneos e leis da ótica geométrica; (Z) reflexão especular com igual inclinação à vertical; (W) C por baixo de A; (V) velocidade constante nos segmentos. |
| **Resposta a)?** | 🟧 [2] $\boxed{n_L=1,41}$, adimensional. |
| **Resposta b)?** | 🟧 [4] $\boxed{n=1,54}$, adimensional. |
| **Resposta c)?** | 🟧 [10] $\boxed{t=1,1\times10^{-8}\ \mathrm{s}}$, condicionada a (W). |
| **O que memorizar?** | **1.** Na lei de Snell, o ângulo mede-se à **normal**. **2.** Numa parede vertical, a normal é horizontal. **3.** Não calcular tempo usando apenas a projeção horizontal $L$: a luz percorre os **dois troços inclinados**. **4.** Não arredondar índices e ângulos até ao resultado final. |

**Comparação com a resolução fornecida pelo professor:** a) $1,41$; b) $1,54$; c) $1,1\times10^{-8}\ \mathrm{s}$. **As três respostas coincidem**, mantendo explícita a hipótese geométrica (W).

---

## 9. Ficheiros e utilização no VS Code

Esta resolução utiliza a imagem relativa `![Esboço visual](Esquema_Exercicio.png)`. Guarde **`Resolucao_Exercicio_18.md`** e **`Esquema_Exercicio.png`** na mesma pasta, ou extraia ambos do ZIP mantendo os nomes. No Visual Studio Code, abra o `.md` e prima **Ctrl + Shift + V** para abrir a pré-visualização Markdown. Verifique que a figura aparece, que os sinais $\theta$, $\alpha$ e as equações LaTeX são apresentados corretamente e que os percursos A–B–C estão identificados.

**Fontes consultadas (ficheiros da disciplina):** `Formulário.pdf`, páginas 1–2; `Aulas_8_9.pdf`, páginas 8–9 (diapositivos 29–35); `1_aula inicial.pdf`, páginas 5 e 9 (SI, conversão de unidades e análise dimensional). A verificação real da pré-visualização na instalação local do VS Code depende da configuração das extensões do utilizador.
