# Época Especial 2026 — P.1 | Eletrostática: plano infinito e equilíbrio de um pêndulo elétrico

![Esboço visual](Esquema_Especial_2026_P1.png)

A figura mostra a partícula à **direita** do plano. O ângulo é medido em relação à vertical, não em relação à horizontal. O comprimento das setas e a geometria do desenho são ilustrativos. O símbolo $\vec P$ representa o peso e $\vec T$ a tensão mecânica do fio.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma partícula pontual com massa igual a 50 g» | ✅ (1) $m=50\,\mathrm g$ | A massa permite obter o peso mediante a segunda lei de Newton aplicada à gravidade. |
| «carga de 80 nC» | ✅ (2) $q=+80\,\mathrm{nC}$; não existe sinal negativo indicado. | A força elétrica é dada pela relação entre carga e campo. Para uma carga positiva, tem o mesmo sentido do campo. |
| «pendurada de um fio de 7 cm que está fixo a um plano vertical» | ✅ (3) $L=7\,\mathrm{cm}$; existe uma tensão mecânica ao longo do fio. | É necessário considerar a tensão no diagrama de forças e decompor essa tensão relativamente à vertical. |
| «carga superficial constante $\sigma=25\,\mathrm{nC/cm^2}$» | ✅ (4) $\sigma=+25\,\mathrm{nC/cm^2}$; densidade superficial uniforme. | Identifica a grandeza que determina o campo de uma lâmina carregada. Não se trata de uma carga total. |
| «pode ser considerado infinito» | ✅ (5) Plano ideal infinito. | Em conjunto com (4), justifica a fórmula do campo de um plano infinito, não a de uma carga pontual. |
| «Faça um esquema das forças a que a partícula está sujeita» | Alínea a), 8%: identificar as forças e os sentidos. | Considerar peso, força elétrica e tensão do fio. |
| «Calcule o campo elétrico produzido pelo plano vertical» | Alínea b), 11%: campo a calcular [4]. | Aplicar a expressão específica do campo de uma distribuição plana infinita. |
| «Calcule o ângulo $\theta$ que o fio faz com o plano vertical» | Alínea c), 11%: ângulo a calcular [7]. | Admitindo equilíbrio, utilizar a segunda lei de Newton por componentes e as relações trigonométricas. |

A figura é também parte do enunciado: a partícula encontra-se à direita do plano e o fio está inclinado. Não há um valor numérico do ângulo indicado na figura.

### Fundamentação teórica confirmada nas sebentas

Fonte: `2_3_aulas_cargas_campos_potencial.pdf`, Temática 1 — aulas 2 e 3. Páginas do PDF, não números dos diapositivos.

| Página / diapositivo | Conceito confirmado | Utilização |
|---|---|---|
| p. 6, diapositivo 12, «Pêndulo Elétrico» | Decomposição da tensão, equilíbrio horizontal e vertical, eliminação de $T$ por divisão das equações. | Alínea c). O exemplo da sebenta tem a força elétrica para a esquerda; neste exercício, o plano está à esquerda e a força é para a direita. |
| p. 13, diapositivo 26, «Lei de Gauss - Campo elétrico num plano infinito» | Campo perpendicular ao plano, com intensidade $\sigma/(2\varepsilon_0)$ para uma lâmina uniforme. | Alíneas a) e b). |

**Conceitos novos:** o campo elétrico indica a força elétrica por unidade de carga positiva; a densidade superficial indica a carga por unidade de área. A tensão mecânica é a força de tração do fio. O campo elétrico não é uma força adicional no diagrama: é a causa da força elétrica.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Equilíbrio estático, $\vec a=\vec 0$. | A partícula está pendurada e é pedido um ângulo único; não são dadas condições de movimento. | Impor soma das forças nula. Sem equilíbrio, não se obtém um ângulo único com os dados fornecidos. |
| (Y) | Fio ideal, esticado, de massa e carga desprezáveis. | Modelo de pêndulo utilizado na sebenta. | A tensão puxa a partícula ao longo do fio, em direção ao ponto fixo. |
| (Z) | Plano modelado como uma lâmina isolada, infinita, com densidade superficial prescrita e uniforme; meio equivalente ao vácuo. | A distribuição constante e infinita é explícita; o meio não é indicado. | Utilizar $\varepsilon_0$ e o fator 2 do modelo do formulário. |
| (W) | Gravidade terrestre uniforme, para baixo; outras forças desprezáveis. | A partícula encontra-se suspensa e não são descritas outras interações. | Calcular o peso com $g=9{,}81\,\mathrm{m/s^2}$ do formulário. |
| (U) | Referencial cartesiano: $+x$ para a direita, $+y$ para cima. | Escolha compatível com a figura. | Identificar sinais e sentidos das componentes. |

**Limitação do modelo (Z):** não se trata do campo imediatamente exterior de uma única face de um condutor, nem de um condensador com duas placas. O formulário e o diapositivo 26 apresentam uma lâmina infinita com campo dos dois lados. Se a permissividade do meio fosse diferente ou se houvesse redistribuição relevante das cargas do plano, seria necessário outro modelo.

## 3. Fórmulas do formulário e unidades SI

### F1 — Campo elétrico de um plano infinito

Original — `Formulário.pdf`, p. 1, primeira linha:

$$|\vec E|=\frac{\sigma}{2\varepsilon_0}$$

Justificação: ✅ (4), (5); pedido b); hipótese (Z). Neste caso $\sigma>0$. A expressão dá o módulo; o sentido resulta da carga positiva do plano (campo a afastar-se dele).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E$ | Campo elétrico | N/C ou V/m |
| $\sigma$ | Densidade superficial de carga | C/m² |
| $\varepsilon_0$ | Permissividade do vácuo | C²/(N·m²) ou F/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E=|\vec E|$ | N/C | N/C | a calcular [4] |
| $\sigma$ | C/m² | C/m² | a converter [3], ✅ (4) |
| $\varepsilon_0$ | C²/(N·m²) | C²/(N·m²) | $8{,}85\times10^{-12}$, formulário p. 2, (Z) |

### F2 — Força elétrica

Original — `Formulário.pdf`, p. 1:

$$\vec F=q\vec E$$

Designaremos esta força por $\vec F_e$. Justificação: ✅ (2), (4), (5); pedidos a) e c); hipóteses (Z), (U).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica sobre a partícula | N |
| $q$ | Carga da partícula, com sinal | C |
| $\vec E$ | Campo elétrico produzido pelo plano | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_e$ | N | N | a calcular [5] |
| $q$ | C | C | a converter [2], ✅ (2) |
| $\vec E$ | N/C | N/C | a calcular [4], sentido $+x$ |

### F3 — Segunda lei de Newton

Original — `Formulário.pdf`, p. 1:

$$\sum_i\vec F_i=m\vec a$$

Justificação: ✅ (1), (3), pedidos a) e c); hipóteses (X), (Y), (W), (U).

**Dedução do peso:** se uma partícula estiver sujeita apenas à gravidade, por definição a sua aceleração é $\vec g$. Aplicando F3 a esse caso, obtém-se $\vec P=m\vec g$. Esta expressão é deduzida, e não apresentada como uma fórmula autónoma do formulário. A gravidade fornece $g=9{,}81\,\mathrm{m/s^2}$ (p. 2).

No equilíbrio, F3 implica $\vec F_e+\vec P+\vec T=\vec 0$. As projeções da tensão obtêm-se por trigonometria, e não por uma nova lei física.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$, $\sum_i\vec F_i$ | Forças individuais e resultante | N |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração | m/s² |
| $\vec g$ | Aceleração gravítica | m/s² |
| $\vec P$ | Peso | N |
| $\vec T$, $T$ | Tensão do fio e seu módulo | N |
| $\vec F_e$ | Força elétrica | N |
| $\theta$ | Ângulo com a vertical | rad (SI) |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_i$ | N | N | peso, força elétrica e tensão, (Y), (W), F2 |
| $\sum_i\vec F_i$ | N | N | $\vec 0$, (X) |
| $m$ | kg | kg | a converter [1], ✅ (1) |
| $\vec a$ | m/s² | m/s² | $\vec 0$, (X) |
| $\vec g$ | m/s² | m/s² | $-9{,}81\vec e_y$, formulário p. 2, (W), (U) |
| $\vec P$ | N | N | a calcular [6] |
| $\vec T$, $T$ | N | N | incógnita auxiliar a eliminar |
| $\vec F_e$ | N | N | a calcular [5] |
| $\theta$ | rad | graus | a calcular [7] |

## 4. Tabelas por objeto e conversões

As conversões [1]–[3] são operações matemáticas sobre os dados, não novas fórmulas físicas. As restantes grandezas serão calculadas na secção seguinte.

### Partícula

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Massa | $m$ | 50 g, ✅ (1) | $50\times10^{-3}$ kg | [1] $0{,}050$ kg |
| Carga | $q$ | +80 nC, ✅ (2) | $80\times10^{-9}$ C | [2] $+8{,}0\times10^{-8}$ C |
| Aceleração | $\vec a$ | (X) | Equilíbrio | $\vec 0$ |
| Força elétrica | $\vec F_e$ | F2 | Usar [2] e [4] | a calcular [5] |
| Peso | $\vec P$ | F3 deduzida | Usar [1] e $g$ | a calcular [6] |

### Plano carregado e meio

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Densidade superficial | $\sigma$ | +25 nC/cm², ✅ (4) | $25\times10^{-9}/10^{-4}$ C/m² | [3] $2{,}5\times10^{-4}$ C/m² |
| Permissividade | $\varepsilon_0$ | Formulário p. 2, (Z) | Já em SI | $8{,}85\times10^{-12}$ C²/(N·m²) |
| Campo | $\vec E$ | F1 | Usar [3] e $\varepsilon_0$ | a calcular [4] |

### Fio e gravidade

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Comprimento | $L$ | 7 cm, ✅ (3) | $7\times10^{-2}$ m | 0,07 m; não necessário para o ângulo |
| Tensão mecânica | $\vec T$ | (Y) | Equilíbrio | incógnita auxiliar |
| Gravidade | $\vec g$ | Formulário p. 2, (W) | Para baixo | $-9{,}81\vec e_y$ m/s² |
| Ângulo | $\theta$ | Pedido c) | Equilíbrio e trigonometria | a calcular [7] |

**Atenção à unidade de área:** $1\,\mathrm{cm}=10^{-2}\,\mathrm m$ e, portanto, $1\,\mathrm{cm^2}=(10^{-2}\,\mathrm m)^2=10^{-4}\,\mathrm{m^2}$. Não se deve multiplicar a densidade por $10^{-4}$: a área está no denominador.

## 5. Resolução sequencial

### 🟧 [1] — Converter a massa

**Objetivo:** trabalhar em kg para aplicar F3. Conversão: $1\,\mathrm g=10^{-3}\,\mathrm{kg}$.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $m$ | kg | 50 g, ✅ (1); valor SI a calcular |

$$m=50\times10^{-3}\,\mathrm{kg}=0{,}050\,\mathrm{kg}.$$

**Resultado [1]:** $m=0{,}050\,\mathrm{kg}$. Será utilizado no peso [6].

### 🟧 [2] — Converter a carga

**Objetivo:** obter a carga em C para F2. Conversão: $1\,\mathrm{nC}=10^{-9}\,\mathrm C$.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $q$ | C | +80 nC, ✅ (2); valor SI a calcular |

$$q=+80\times10^{-9}\,\mathrm C=+8{,}0\times10^{-8}\,\mathrm C.$$

**Resultado [2]:** $q=+8{,}0\times10^{-8}\,\mathrm C$. O sinal positivo determina o sentido da força.

### 🟧 [3] — Converter a densidade superficial

**Objetivo:** obter a densidade em C/m² para F1. Conversões: $1\,\mathrm{nC}=10^{-9}\,\mathrm C$ e $1\,\mathrm{cm^2}=10^{-4}\,\mathrm{m^2}$.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $\sigma$ | C/m² | +25 nC/cm², ✅ (4); valor SI a calcular |

$$\sigma=\frac{25\times10^{-9}\,\mathrm C}{10^{-4}\,\mathrm{m^2}}=25\times10^{-5}\,\mathrm{C/m^2}=2{,}5\times10^{-4}\,\mathrm{C/m^2}.$$

**Resultado [3]:** $\sigma=+2{,}5\times10^{-4}\,\mathrm{C/m^2}$. Será utilizado no campo [4].

---

### Alínea a) — Diagrama das forças (8%)

**Objetivo:** identificar as forças e os respetivos sentidos, sem necessitar ainda dos módulos.

**Fórmulas originais (formulário p. 1):**

$$\vec F=q\vec E\qquad\text{e}\qquad\sum_i\vec F_i=m\vec a.$$

Dados ✅ (1), (2), (3), (4), (5); hipóteses (X), (Y), (Z), (W), (U).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $q$ | C | positivo, [2] |
| $\vec E$ | N/C | para a direita, módulo a calcular [4] |
| $\vec F_e$ | N | a calcular [5]; para a direita, F2 |
| $m$ | kg | [1] |
| $\vec g$ | m/s² | $-9{,}81\vec e_y$, formulário p. 2 |
| $\vec P$ | N | a calcular [6]; para baixo |
| $\vec T$ | N | a calcular se necessário; para cima e esquerda, ao longo do fio |
| $\vec a$ | m/s² | $\vec 0$, (X) |
| $\sum_i\vec F_i$ | N | $\vec 0$, por F3 |

**Identificação física:**

1. A carga do plano é positiva e o campo afasta-se dele. Como a partícula está à direita e também é positiva, a força elétrica é horizontal, para a direita ($+x$).
2. O peso aponta verticalmente para baixo ($-y$).
3. A tensão puxa a partícula na direção do ponto de suspensão: oblíqua para cima e para a esquerda. Um fio esticado não empurra a partícula.

Substituindo as três forças em F3 e a aceleração pela condição (X):

$$\vec T+\vec F_e+\vec P=m\vec 0=\vec 0.$$

**Resposta da alínea a):** o diagrama no PNG inicial representa as três forças com origem na partícula: $\vec F_e$ para a direita, $\vec P$ para baixo e $\vec T$ para cima e para a esquerda. O campo (azul) não constitui uma quarta força.

Não foi fornecida uma solução oficial do professor para comparação. O diagrama é coerente com o equilíbrio do pêndulo da sebenta, p. 6, diapositivo 12, adaptado à orientação da figura deste exame.

---

### Alínea b) — 🟧 [4] Campo elétrico do plano (11%)

**Objetivo:** determinar o módulo, a direção e o sentido de $\vec E$.

**Fórmula original (F1, formulário p. 1):**

$$|\vec E|=\frac{\sigma}{2\varepsilon_0}.$$

Justificação: ✅ (4), (5), (Z). É a expressão confirmada na sebenta p. 13, diapositivo 26, para uma distribuição uniforme num plano infinito. O fator 2 corresponde ao modelo de lâmina que produz campo de ambos os lados.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $E$ | N/C | a calcular [4] |
| $\sigma$ | C/m² | $2{,}5\times10^{-4}$, [3] |
| $\varepsilon_0$ | C²/(N·m²) | $8{,}85\times10^{-12}$, formulário p. 2 |

**Substituição:**

$$E=\frac{2{,}5\times10^{-4}\,\mathrm{C/m^2}}{2(8{,}85\times10^{-12}\,\mathrm{C^2/(N\cdot m^2)})}.$$

**Cálculo:**

$$E=\frac{2{,}5\times10^{-4}}{1{,}77\times10^{-11}}\,\mathrm{N/C}=1{,}4124293785\times10^7\,\mathrm{N/C}.$$

**Resultado [4] e resposta da alínea b):**

$$\boxed{\vec E\simeq1{,}41\times10^7\vec e_x\;\mathrm{N/C}}$$

Intensidade: $1{,}41\times10^7\,\mathrm{N/C}$ (equivalentemente V/m). Direção: horizontal, perpendicular ao plano. Sentido: para a direita, afastando-se do plano positivo. O valor não depende da distância ao plano neste modelo.

Não há resposta oficial fornecida. A expressão e o sentido foram conferidos com a sebenta. Utilizaremos o valor não arredondado no passo [5].

---

### Alínea c) — Ângulo do fio com o plano vertical (11%)

#### 🟧 [5] — Determinar a força elétrica

**Objetivo:** calcular a força horizontal a equilibrar pela componente horizontal da tensão.

**Fórmula original (F2, formulário p. 1):**

$$\vec F=q\vec E.$$

Justificação: ✅ (2), [4]; (Z), (U).

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\vec F_e$ | N | a calcular [5] |
| $q$ | C | $+8{,}0\times10^{-8}$, [2] |
| $\vec E$ | N/C | $1{,}4124293785\times10^7\vec e_x$, [4] |

**Substituição e cálculo:**

$$\vec F_e=(+8{,}0\times10^{-8}\,\mathrm C)(1{,}4124293785\times10^7\vec e_x\,\mathrm{N/C})$$

$$\vec F_e=11{,}299435028\times10^{-1}\vec e_x\,\mathrm N=1{,}1299435028\vec e_x\,\mathrm N.$$

**Resultado [5]:** $\vec F_e\simeq1{,}13\vec e_x\,\mathrm N$. A força é para a direita porque $q>0$. Passamos à força vertical.

#### 🟧 [6] — Determinar o peso

**Objetivo:** calcular a força vertical que a componente vertical da tensão deve equilibrar.

**Fórmula original (F3, formulário p. 1):**

$$\sum_i\vec F_i=m\vec a.$$

Dedução: para a ação gravítica isolada, a aceleração é $\vec g$; logo $\vec P=m\vec g$. A partícula real está em equilíbrio, mas esta relação determina a contribuição gravítica individual, não a aceleração resultante.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\vec P$ | N | a calcular [6] |
| $m$ | kg | $0{,}050$, [1] |
| $\vec g$ | m/s² | $-9{,}81\vec e_y$, formulário p. 2, (W), (U) |

**Substituição e cálculo:**

$$\vec P=(0{,}050\,\mathrm{kg})(-9{,}81\vec e_y\,\mathrm{m/s^2})=-0{,}4905\vec e_y\,\mathrm N.$$

**Resultado [6]:** $\vec P=-0{,}4905\vec e_y\,\mathrm N$, módulo $P=0{,}4905\,\mathrm N$. A força é para baixo. Já conhecemos as duas forças que a tensão equilibra.

#### 🟧 [7] — Calcular o ângulo de equilíbrio

**Objetivo:** eliminar a tensão desconhecida e obter $\theta$, ângulo medido a partir da vertical.

**Fórmula original (F3, formulário p. 1):**

$$\sum_i\vec F_i=m\vec a.$$

Pelos dados ✅ (1), (2), (3), (4), (5) e hipóteses (X), (Y), (Z), (W), (U), substitui-se $\vec a=\vec 0$ e resulta:

$$\vec F_e+\vec P+\vec T=\vec 0.$$

**Geometria da tensão:** o ângulo do fio com a vertical é $\theta$. A componente vertical da tensão é o cateto adjacente ao ângulo, e a horizontal é o cateto oposto. Assim:

$$\cos\theta=\frac{|T_y|}{T},\qquad\sin\theta=\frac{|T_x|}{T}.$$

A tensão aponta para cima e para a esquerda; portanto, $T_x=-T\sin\theta$ e $T_y=+T\cos\theta$. Em forma vetorial:

$$\vec T=-T\sin\theta\,\vec e_x+T\cos\theta\,\vec e_y.$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $m$ | kg | $0{,}050$, [1] |
| $\vec a$ | m/s² | $\vec 0$, (X) |
| $\sum_i\vec F_i$ | N | $\vec 0$, F3 |
| $\vec F_e$ | N | $+1{,}1299435028\vec e_x$, [5] |
| $\vec P$ | N | $-0{,}4905\vec e_y$, [6] |
| $T$, $\vec T$ | N | a calcular se necessário; eliminada neste passo |
| $T_x$, $T_y$ | N | desconhecidas; projeções geométricas |
| $\theta$ | rad / graus | a calcular [7] |

**Substituição por componentes:**

$$\left(1{,}1299435028\,\mathrm N-T\sin\theta\right)\vec e_x+\left(T\cos\theta-0{,}4905\,\mathrm N\right)\vec e_y=\vec 0.$$

Como os dois eixos são independentes, cada componente deve ser nula:

$$\begin{cases}1{,}1299435028\,\mathrm N-T\sin\theta=0\\T\cos\theta-0{,}4905\,\mathrm N=0\end{cases}$$

Isolando as projeções:

$$T\sin\theta=1{,}1299435028\,\mathrm N$$

$$T\cos\theta=0{,}4905\,\mathrm N.$$

Dividimos a primeira igualdade pela segunda, porque ambas contêm o mesmo módulo $T$, que é não nulo:

$$\frac{T\sin\theta}{T\cos\theta}=\frac{1{,}1299435028\,\mathrm N}{0{,}4905\,\mathrm N}.$$

Cancelam-se a tensão $T$ e as unidades N. Pela identidade trigonométrica $\tan\theta=\sin\theta/\cos\theta$:

$$\tan\theta=\frac{F_e}{P}=\frac{1{,}1299435028}{0{,}4905}=2{,}3036564787.$$

Esta é uma relação **deduzida da segunda lei de Newton**, confirmada no exemplo do diapositivo 12. Não foi introduzida como fórmula física independente.

Aplicamos a função inversa da tangente (na calculadora em DEG para obter graus):

$$\theta=\arctan(2{,}3036564787)=66{,}53469681^\circ.$$

**Resultado [7] e resposta da alínea c):**

$$\boxed{\theta\simeq66{,}53^\circ\quad\text{com a vertical}}$$

O fio inclina-se para a direita, afastando a partícula do plano. O ângulo com a horizontal seria o complementar, cerca de $23{,}47^\circ$, que não é o pedido. Não foi fornecida resposta oficial do professor; a dedução e o resultado foram verificados abaixo.

**Por que não foi utilizado o comprimento do fio?** O campo de um plano infinito não varia com a distância e o peso é constante neste modelo. O ângulo resulta da razão entre as forças horizontal e vertical. O comprimento seria necessário para determinar a posição geométrica da partícula, mas não o ângulo de equilíbrio.

## 6. Verificação e interpretação física

### Unidades

- Campo: $(\mathrm{C/m^2})/(\mathrm{C^2/(N\cdot m^2)})=\mathrm{N/C}$.
- Força elétrica: $\mathrm C\times\mathrm{N/C}=\mathrm N$.
- Peso: $\mathrm{kg\cdot m/s^2}=\mathrm N$.
- A razão $F_e/P$ não tem unidade, como exigido para uma função trigonométrica.

### Verificação independente pelo triângulo de forças

**Fórmula de origem:** F3, formulário p. 1, com (X). Da soma vetorial nula decorre $\vec T=-\vec F_e-\vec P$. Aplicando Pitágoras às componentes perpendiculares, podemos obter o módulo auxiliar da tensão, sem o tornar uma nova incógnita necessária à resolução.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $\vec F_e$ | N | [5] |
| $\vec P$ | N | [6] |
| $\vec T$, $T$ | N | a verificar (auxiliar) |
| $\theta$ | rad / graus | [7] |

$$\vec T=-1{,}1299435028\vec e_x+0{,}4905\vec e_y\quad(\mathrm N).$$

$$T=\sqrt{(1{,}1299435028\,\mathrm N)^2+(0{,}4905\,\mathrm N)^2}\simeq1{,}231812717\,\mathrm N.$$

Usando o cosseno geométrico, obtemos independentemente do cálculo pela tangente:

$$\theta=\arccos\left(\frac{0{,}4905}{1{,}231812717}\right)\simeq66{,}53^\circ.$$

As componentes verificam o equilíbrio: $F_x=1{,}1299435028-1{,}1299435028=0$ N e $F_y=0{,}4905-0{,}4905=0$ N. A força elétrica é superior ao peso; por isso o ângulo com a vertical deve ser superior a $45^\circ$, tal como o resultado.

### Condições e arredondamento

Se fosse utilizada a aproximação $g=10\,\mathrm{m/s^2}$, obter-se-ia um ângulo ligeiramente diferente (aproximadamente $66{,}13^\circ$). A resposta principal usa o valor de $g$ efetivamente indicado no formulário, não uma aproximação escolhida para coincidir com uma solução. O equilíbrio, o fio ideal, o meio equivalente ao vácuo e a lâmina uniforme são condições do modelo; não foram fornecidas respostas oficiais do exame.

## 7. Resumo para o exame

| Pergunta de revisão | Resposta |
|---|---|
| Matéria? | «plano vertical», «carga superficial constante», «infinito», «fio» e «ângulo»: eletrostática de distribuições contínuas e equilíbrio de forças. |
| Fórmulas? | F1: campo de plano infinito, justificado por ✅ (4), (5); F2: força elétrica, justificada por ✅ (2); F3: equilíbrio, justificado pela suspensão e (X). Todas na p. 1 do formulário. |
| Hipóteses? | (X) equilíbrio; (Y) fio ideal; (Z) lâmina uniforme e meio equivalente ao vácuo; (W) gravidade terrestre; (U) referencial escolhido. |
| a) | Força elétrica para a direita, peso para baixo, tensão oblíqua para cima e para a esquerda. Ver PNG. |
| b) | $\vec E\simeq1{,}41\times10^7\vec e_x\,\mathrm{N/C}$. |
| c) | $\theta\simeq66{,}53^\circ$ com a vertical. |
| O que memorizar? | Distinguir campo e força; converter nC/cm² corretamente; usar a fórmula específica do plano infinito; desenhar as três forças antes das contas; decompor a tensão de acordo com o ângulo dado e dividir as equações de equilíbrio. |

**Para abrir no VS Code:** extrair o ZIP para uma pasta, manter o ficheiro Markdown e o PNG na mesma pasta e usar `Ctrl + Shift + V`. As equações utilizam delimitadores Markdown `$...$` e `$$...$$`. A imagem JPEG é uma alternativa de consulta.
