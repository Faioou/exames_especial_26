# Exercício 6 — Eletrostática: deflexão de uma gota de tinta

![Esboço visual](Esquema_Exercicio_06_Eletrostatica.png)

*Esquema original: a gota entra na origem, com velocidade horizontal para a direita, e sai em $x=L$. A deflexão vertical foi ampliada para facilitar a leitura. A separação entre as placas não é conhecida. As polaridades são inferidas do campo dirigido para baixo.*

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «uma gota de tinta com massa m de 1,3×10⁻¹⁰ kg» | ✅ (1) $m=1{,}3\times10^{-10}\,\mathrm{kg}$ | A massa relaciona a força resultante com a aceleração pela segunda lei de Newton. |
| «uma carga negativa de valor absoluto q = 1,5×10⁻¹³ C» | ✅ (2) $q=1{,}5\times10^{-13}\,\mathrm C$ (módulo); carga algébrica $Q=-q$ | Em $\vec F=Q\vec E$, a carga negativa inverte o sentido da força relativamente ao campo. |
| «movendo-se inicialmente na direção do eixo x com velocidade vₓ = 18 m/s» | ✅ (3) $v_{0x}=18\,\mathrm{m/s}$; $v_{0y}=0\,\mathrm{m/s}$ (consequência direta de entrar horizontalmente) | A definição de velocidade permite determinar o tempo de travessia; a velocidade vertical começa em zero. |
| «O comprimento L de cada placa é 1,6 cm» | ✅ (4) $L=1{,}6\,\mathrm{cm}$ | A gota sai da região em $x=L$, como na figura. Esta distância é horizontal, não é a separação entre placas. |
| «esteja dirigido verticalmente para baixo, seja uniforme» | ✅ (5) $\vec E$ tem sentido $-\vec e_y$; é constante no espaço | A força elétrica é vertical e constante. Não há componente horizontal; a aceleração vertical é constante. |
| «tenha um módulo de 1,4×10⁶ N/C» | ✅ (6) $E=1{,}4\times10^6\,\mathrm{N/C}$ | Permite calcular a força por multiplicação pela carga. |
| «desprezar a força gravitacional» | ✅ (7) $\vec F_g\approx\vec 0\,\mathrm N$ no modelo | A força elétrica é a resultante se não houver outras forças relevantes. |
| «Qual é a deflexão vertical da gota ao deixar a região entre as placas?» | 🟧 [5] $\Delta y=y_f-y_0$, em m, a calcular | É necessário determinar a aceleração vertical e o tempo de permanência. |
| Figura: entrada em $O$, eixos $x,y$ e saída em $x=L$ | ✅ (8) $x_0=y_0=0\,\mathrm m$, $x_f=L$ | Fixa as condições iniciais da integração do movimento. |

**Matéria:** força elétrica sobre uma carga pontual em campo elétrico uniforme e movimento de uma partícula com aceleração constante. A palavra «deflexão» designa aqui a diferença de coordenadas verticais entre a entrada e a saída, não o comprimento da trajetória curva.

### Confirmação nas sebentas do professor

- **2_3_aulas_cargas_campos_potencial.pdf, página PDF 9, diapositivo 17:** «Carga pontual num Campo elétrico constante». O campo uniforme origina aceleração constante; a relação entre força elétrica e aceleração é apresentada como $F_e=qE=ma$. Para carga negativa, a aceleração é oposta ao campo.
- **Mesma página, diapositivo 18 — Aplicações tecnológicas:** apresenta precisamente a impressora a jato de tinta e um exemplo de partícula carregada entre placas defletoras, com $v_x$ constante, $x_f=v_i t$ e $y_f=\frac12a_y t^2$ nas condições iniciais do exemplo. Atenção: nesse exemplo o campo está orientado de modo diferente; não devemos copiar o sinal da aceleração sem analisar o nosso enunciado.
- **Formulário.pdf, página 1:** força elétrica, segunda lei de Newton e definição de velocidade. As relações cinemáticas serão deduzidas a partir destas expressões e da definição matemática de aceleração, e não introduzidas como novas fórmulas físicas do formulário.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | A massa e a carga da gota não variam durante a passagem. | O enunciado fornece um único valor para cada grandeza. | Força e aceleração constantes. |
| (Y) | Não há forças relevantes além da elétrica (gravidade expressamente desprezada; resistência do ar e outras forças não modeladas). | Trata-se do modelo ideal de partícula em campo uniforme usado na sebenta. | Identificar a força elétrica com a resultante e concluir que $a_x=0$. |
| (Z) | O campo é uniforme e atua durante toda a travessia de $x=0$ a $x=L$; a gota não colide com as placas. | Uniformidade e saída são indicadas no enunciado e na figura. | Determinar o tempo e a deflexão na saída. |

**Dados indeterminados:** separação vertical entre placas, tensão aplicada e propriedades da tinta/ar. Não são necessários para a solução ideal. Não é possível verificar independentemente se há colisão com a placa superior sem conhecer a folga inicial. Não confundir $L$ com essa folga.

## 3. Fórmulas do formulário, símbolos SI e aplicação

### F1 — Força elétrica (Formulário, p. 1)

$$\vec F=q\vec E$$

O $q$ desta fórmula é a **carga com sinal**. Como o enunciado usa $q$ para o módulo, nesta resolução escrevemos $\vec F_e=Q\vec E$ com $Q=-q$. Justificação: ✅ (2), (5), (6). Hipóteses: (X), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $Q$ | Carga algébrica da gota | C |
| $\vec E$ | Campo elétrico | N/C ou V/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_e$ | N | N | 🟧 [2] a calcular |
| $Q$ | C | C | $-1{,}5\times10^{-13}$, ✅ (2) |
| $\vec E$ | N/C | N/C | $-1{,}4\times10^6\vec e_y$, ✅ (5), (6) |

### F2 — Segunda lei de Newton (Formulário, p. 1)

$$\sum_i\vec F_i=m\vec a$$

Justificação: ✅ (1), (2), (5), (6), (7). Hipóteses: (X), (Y), (Z). Como não há outras forças relevantes, $\sum_i\vec F_i=\vec F_e$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\sum_i\vec F_i$ | Soma vetorial das forças, resultante | N |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração | m/s² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\sum_i\vec F_i$ | N | N | 🟧 [2] a calcular; igual à força elétrica por (Y) |
| $m$ | kg | kg | $1{,}3\times10^{-10}$, ✅ (1) |
| $\vec a$ | m/s² | m/s² | 🟧 [3] a calcular |

### F3 — Definição de velocidade (Formulário, p. 1)

$$v=\frac{dx}{dt}$$

Aplicamos a definição às coordenadas $x$ e $y$: $v_x=dx/dt$ e $v_y=dy/dt$. A aceleração é, por definição cinemática, a taxa de variação da velocidade: $a_x=dv_x/dt$ e $a_y=dv_y/dt$. Esta definição serve para integrar a segunda lei de Newton; não é uma fórmula adicional transcrita do formulário. Justificação: ✅ (3), (4), (5), (7), (8). Hipóteses: (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $v,v_x,v_y$ | Velocidade e componentes | m/s |
| $x,y$ | Coordenadas | m |
| $t$ | Tempo | s |
| $dx,dy$ | Diferenciais de posição | m |
| $dt$ | Diferencial de tempo | s |
| $a_x,a_y$ | Componentes da aceleração | m/s² |
| $dv_x,dv_y$ | Diferenciais de velocidade | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $v_{0x}$ | m/s | m/s | $18$, ✅ (3) |
| $v_{0y}$ | m/s | m/s | $0$, ✅ (3) |
| $x_0,y_0$ | m | m | $0$, ✅ (8) |
| $x_f=L$ | m | m | 🟧 [1] a converter, ✅ (4) |
| $a_x,a_y$ | m/s² | m/s² | 🟧 [3] a calcular |
| $t_f$ | s | s | 🟧 [4] a calcular; $t_0=0$ por escolha da origem temporal |
| $y_f,\Delta y$ | m | m | 🟧 [5] a calcular |
| $v_y,dv_x,dv_y,dx,dy,dt$ | m/s ou m ou s (conforme tabela SI) | SI | Variáveis de integração, não são dados numéricos adicionais |

## 4. Unidades escolhidas e cadeia de incógnitas

Usamos integralmente SI para evitar fatores de conversão durante a resolução. A única conversão necessária antes do cálculo físico é a do comprimento.

| Referência | Grandeza | Unidade escolhida | Estado inicial |
|---|---|---|---|
| 🟧 [1] | Comprimento $L$ | m | a calcular |
| 🟧 [2] | Força elétrica $\vec F_e$ | N | a calcular |
| 🟧 [3] | Aceleração $\vec a$ | m/s² | a calcular |
| 🟧 [4] | Tempo de travessia $t_f$ | s | a calcular |
| 🟧 [5] | Deflexão vertical $\Delta y$ | m | a calcular — resposta |

## 5. Tabelas por objeto e região

### Gota de tinta

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Massa | $m$ | ✅ (1) | Já em SI | $1{,}3\times10^{-10}\,\mathrm{kg}$ |
| Carga | $Q$ | ✅ (2) módulo e sinal | $-(1{,}5\times10^{-13})$ | $-1{,}5\times10^{-13}\,\mathrm C$ |
| Velocidade horizontal inicial | $v_{0x}$ | ✅ (3) | Já em SI | $18\,\mathrm{m/s}$ |
| Velocidade vertical inicial | $v_{0y}$ | ✅ (3) | Entrada paralela ao eixo x | $0\,\mathrm{m/s}$ |
| Força elétrica | $\vec F_e$ | ✅ (2), (5), (6) | F1 | a calcular [2] |
| Aceleração | $\vec a$ | ✅ (1), (7) | F2 | a calcular [3] |

### Placas defletoras e região do campo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Comprimento horizontal | $L$ | ✅ (4) $1{,}6\,\mathrm{cm}$ | Multiplicar por $10^{-2}\,\mathrm{m/cm}$ | a calcular [1] |
| Campo elétrico | $\vec E$ | ✅ (5), (6) | Componente vertical negativa | $-1{,}4\times10^6\vec e_y\,\mathrm{N/C}$ |
| Separação entre placas | $d$ | Não fornecida | Não utilizada | Indeterminada |

### Trajetória da gota

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Posição inicial | $(x_0,y_0)$ | ✅ (8) | Origem da figura | $(0,0)\,\mathrm m$ |
| Instante de entrada | $t_0$ | Escolha conveniente | Origem temporal na entrada | $0\,\mathrm s$ |
| Coordenada horizontal final | $x_f$ | ✅ (4), (8) | $x_f=L$ | a calcular [1] |
| Tempo de travessia | $t_f$ | [1], [3], ✅ (3) | Integrar F3 em x | a calcular [4] |
| Deflexão vertical | $\Delta y$ | [3], [4], ✅ (3) | Integrar F3 em y | a calcular [5] |

## 6. Resolução completa

### 🟧 [1] — Converter o comprimento das placas para metros

**Objetivo:** determinar o deslocamento horizontal necessário para sair do campo.

**Relação de conversão (não é uma fórmula física):** $1\,\mathrm{cm}=10^{-2}\,\mathrm m$.

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $L$ em cm | $1{,}6\,\mathrm{cm}$ | ✅ (4) |
| Fator de conversão | $10^{-2}\,\mathrm{m/cm}$ | Prefixo centi |
| $L$ em m | a calcular | [1] |

**Substituição e cálculo:**

$$L=1{,}6\,\mathrm{cm}\times10^{-2}\,\frac{\mathrm m}{\mathrm{cm}}=0{,}016\,\mathrm m$$

**Resultado [1]:** $\boxed{L=1{,}6\times10^{-2}\,\mathrm m}$.

O comprimento será usado no passo [4].

### 🟧 [2] — Determinar a força elétrica sobre a gota

**Objetivo:** conhecer a força que origina o desvio vertical.

**Fórmula original (Formulário, p. 1):**

$$\vec F=q\vec E$$

Aplicação: $\vec F_e=Q\vec E$. Justificação: ✅ (2), (5), (6); (X), (Z).

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $Q$ | $-1{,}5\times10^{-13}\,\mathrm C$ | ✅ (2), carga negativa |
| $\vec E$ | $-1{,}4\times10^6\vec e_y\,\mathrm{N/C}$ | ✅ (5), (6) |
| $\vec e_y$ | Versor vertical para cima, adimensional | Referencial da figura |
| $\vec F_e$ | a calcular, N | [2] |

**Substituição:**

$$\vec F_e=(-1{,}5\times10^{-13}\,\mathrm C)(-1{,}4\times10^6\,\mathrm{N/C})\vec e_y$$

**Cálculo:**

$$(-1{,}5)(-1{,}4)=+2{,}1,\qquad 10^{-13}\times10^6=10^{-7}$$

As unidades C cancelam, restando N.

**Resultado [2]:**

$$\boxed{\vec F_e=+2{,}1\times10^{-7}\vec e_y\,\mathrm N}$$

Direção vertical, sentido para cima, módulo $2{,}1\times10^{-7}\,\mathrm N$. A força é oposta ao campo porque a carga é negativa. A componente horizontal da força é nula. A força será utilizada no passo [3].

### 🟧 [3] — Determinar a aceleração da gota

**Objetivo:** conhecer as componentes da aceleração antes de estudar o movimento.

**Fórmula original (Formulário, p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Pela hipótese (Y) e ✅ (7), $\sum_i\vec F_i=\vec F_e$. Dividindo por $m$ (massa positiva, não nula):

$$\vec a=\frac{\vec F_e}{m}$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\sum_i\vec F_i$ | $2{,}1\times10^{-7}\vec e_y\,\mathrm N$ | [2], (Y) |
| $m$ | $1{,}3\times10^{-10}\,\mathrm{kg}$ | ✅ (1) |
| $\vec a$ | a calcular, m/s² | [3] |

**Substituição:**

$$\vec a=\frac{2{,}1\times10^{-7}\,\mathrm N}{1{,}3\times10^{-10}\,\mathrm{kg}}\vec e_y$$

**Cálculo:**

$$\vec a=\frac{2{,}1}{1{,}3}\times10^3\vec e_y\,\mathrm{m/s^2}=1615{,}384615\ldots\vec e_y\,\mathrm{m/s^2}$$

**Resultado [3]:**

$$\boxed{a_x=0\,\mathrm{m/s^2},\quad a_y=1615{,}384615\ldots\,\mathrm{m/s^2}}$$

A ausência de força horizontal implica velocidade horizontal constante; não significa que a gota esteja parada horizontalmente. Como o campo é uniforme, a aceleração vertical é constante, em conformidade com o diapositivo 17. Esta conclusão permite os passos [4] e [5].

### 🟧 [4] — Calcular o tempo de permanência no campo

**Objetivo:** descobrir durante quanto tempo atua a força vertical enquanto a gota percorre o comprimento horizontal.

**Fórmulas originais (Formulário, p. 1):**

$$\sum_i\vec F_i=m\vec a,\qquad v=\frac{dx}{dt}$$

**Dedução:** [3] estabelece $a_x=0$. Pela definição de aceleração, $dv_x/dt=0$. Logo $v_x=v_{0x}$ é constante. Aplicando a definição de velocidade na coordenada x:

$$\frac{dx}{dt}=v_{0x}\quad\Longrightarrow\quad dx=v_{0x}\,dt$$

Integrar entre a entrada e a saída (a velocidade pode sair do integral porque é constante):

$$\int_{x_0}^{x_f}dx=\int_0^{t_f}v_{0x}\,dt$$

$$x_f-x_0=v_{0x}t_f$$

Como $x_0=0$ e $x_f=L$, resulta $t_f=L/v_{0x}$. Relação deduzida, também confirmada pelo diapositivo 18. Hipóteses (X), (Y), (Z).

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $a_x$ | $0\,\mathrm{m/s^2}$ | [3] |
| $v_x=v_{0x}$ | $18\,\mathrm{m/s}$ | ✅ (3), [3] |
| $x_0$ | $0\,\mathrm m$ | ✅ (8) |
| $x_f=L$ | $0{,}016\,\mathrm m$ | [1], ✅ (8) |
| $t_0$ | $0\,\mathrm s$ | Escolha conveniente |
| $t_f$ | a calcular, s | [4] |
| $dx,dt$ | Variáveis diferenciais, m e s | Integração, não requerem valor numérico |

**Substituição e cálculo:**

$$t_f=\frac{0{,}016\,\mathrm m}{18\,\mathrm{m/s}}=0{,}000888888888\ldots\,\mathrm s$$

**Resultado [4]:**

$$\boxed{t_f=8{,}888888888\ldots\times10^{-4}\,\mathrm s}$$

Este tempo é comum aos dois movimentos. Não se deve usar a velocidade total na fórmula do tempo horizontal, pois o módulo da velocidade total muda quando a gota acelera para cima.

### 🟧 [5] — Calcular a deflexão vertical à saída

**Objetivo:** obter $\Delta y=y_f-y_0$ durante o tempo [4].

**Fórmulas originais (Formulário, p. 1):**

$$\sum_i\vec F_i=m\vec a,\qquad v=\frac{dx}{dt}$$

**Dedução das relações cinemáticas:** da segunda lei, [3], temos $a_y$ constante. Pela definição de aceleração, $dv_y/dt=a_y$. Integramos primeiro a velocidade:

$$\int_{v_{0y}}^{v_y(t)}dv_y=\int_0^t a_y\,dt'$$

$$v_y(t)-v_{0y}=a_yt$$

Aplicamos agora a definição de velocidade do formulário à coordenada vertical ($v_y=dy/dt$):

$$dy=(v_{0y}+a_yt)\,dt$$

$$\int_{y_0}^{y_f}dy=\int_0^{t_f}(v_{0y}+a_yt)\,dt$$

$$y_f-y_0=v_{0y}t_f+\frac12a_yt_f^2$$

Como $v_{0y}=0$ por ✅ (3), segue-se a relação específica deste exercício:

$$\Delta y=\frac12a_yt_f^2$$

Esta é a expressão apresentada no diapositivo 18, página 9, da sebenta para entrada horizontal. Foi deduzida, em vez de ser tomada como fórmula adicional do formulário. O fator $1/2$ aparece ao integrar $t$; a gota não percorre todo o intervalo temporal à sua velocidade vertical final.

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $a_y$ | $1615{,}384615\ldots\,\mathrm{m/s^2}$ | [3] |
| $t_f$ | $8{,}888888888\ldots\times10^{-4}\,\mathrm s$ | [4] |
| $t_0$ | $0\,\mathrm s$ | Escolha da origem temporal |
| $v_{0y}$ | $0\,\mathrm{m/s}$ | ✅ (3) |
| $y_0$ | $0\,\mathrm m$ | ✅ (8) |
| $v_y(t)$ | Variável, m/s | Relação integrada, não é necessário calcular separadamente |
| $t,t',dy,dt,dt',dv_y$ | Variáveis de integração, s, m e m/s | Definições cinemáticas |
| $y_f=\Delta y$ | a calcular, m | [5] |
| $1/2$ | Adimensional | Integração de $t$ |

**Substituição (conservando a precisão):**

$$\Delta y=\frac12\left(\frac{2{,}1\times10^{-7}\,\mathrm N}{1{,}3\times10^{-10}\,\mathrm{kg}}\right)\left(\frac{0{,}016\,\mathrm m}{18\,\mathrm{m/s}}\right)^2$$

**Cálculo:**

$$\Delta y=\frac12(1615{,}384615\ldots\,\mathrm{m/s^2})(7{,}901234567\ldots\times10^{-7}\,\mathrm{s^2})$$

$$\Delta y=6{,}3817663817\ldots\times10^{-4}\,\mathrm m$$

**Resultado [5] — resposta final:**

$$\boxed{\Delta y=+6{,}4\times10^{-4}\,\mathrm m}$$

Ou seja, uma deflexão de cerca de $0{,}64\,\mathrm{mm}$ **para cima** (sentido positivo de y, oposto ao campo elétrico). A conversão para milímetros resulta de multiplicar o valor em metros por $10^3\,\mathrm{mm/m}$. O resultado coincide com o professor: $6{,}4\times10^{-4}\,\mathrm m$.

## 7. Verificação e interpretação física

**Unidades:** na força, $\mathrm C\times\mathrm{N/C}=\mathrm N$; na aceleração, $\mathrm{N/kg}=\mathrm{m/s^2}$; no tempo, $\mathrm{m/(m/s)}=\mathrm s$; na deflexão, $(\mathrm{m/s^2})\mathrm{s^2}=\mathrm m$.

**Sinais e sentidos:** campo para baixo, carga negativa, força e aceleração para cima. A velocidade inicial não tem componente vertical, mas adquire uma componente vertical positiva durante a travessia.

**Trajetória:** das relações deduzidas, para qualquer instante entre a entrada e a saída, $x=v_{0x}t$ e $y=\frac12a_yt^2$. Eliminar $t=x/v_{0x}$ dá

$$y(x)=\frac{a_y}{2v_{0x}^2}x^2$$

A trajetória é uma parábola, com tangente horizontal na origem e curvatura para cima, como no esquema. Em $x=L$ recuperamos [5]. A deflexão é pequena comparada com o comprimento horizontal; o esquema amplia-a deliberadamente.

**Verificação alternativa algébrica:** substituir [3] e [4] simbolicamente na relação do passo [5]:

$$\Delta y=\frac{qEL^2}{2mv_{0x}^2}$$

Nesta expressão $q$ e $E$ são módulos positivos porque o sentido já foi determinado. Substituindo os dados SI de ✅ (1) a (6) e [1], obtém-se novamente $6{,}3817663817\ldots\times10^{-4}\,\mathrm m$. É uma confirmação por substituição direta das relações já deduzidas, não uma lei física nova.

**Limitações:** não conhecemos a distância entre placas nem a resistência aerodinâmica. A solução é válida se a gota permanecer na região de campo uniforme até à saída e a resistência do ar for desprezável. A gravidade foi excluída pelo próprio enunciado. O movimento depois da saída não é pedido e não foi calculado.

## 8. Resumo para o exame

| Questão | O que recordar |
|---|---|
| Matéria? | «carga negativa», «campo elétrico uniforme», «inicialmente na direção do eixo x», «deflexão vertical». |
| Fórmulas? | Formulário p. 1: $\vec F=Q\vec E$, $\sum_i\vec F_i=m\vec a$, $v=dx/dt$. Integrar com as condições iniciais para obter as relações cinemáticas. |
| Hipóteses? | (X), (Y), (Z): carga/massa constantes, sem outras forças relevantes, campo uniforme durante a travessia sem colisão. |
| Resposta? | [5] $\Delta y=+6{,}4\times10^{-4}\,\mathrm m$, para cima. |
| O que memorizar? | O campo indica a força sobre uma carga positiva; a negativa sofre força oposta. Separar x e y; o tempo é comum. Usar o comprimento horizontal das placas no cálculo do tempo, não a separação vertical. Converter cm em m e arredondar apenas no fim. |

**Sequência de exame:** [1] comprimento SI → [2] força → [3] aceleração → [4] tempo horizontal → [5] deflexão vertical.

**Fontes consultadas:** Formulário.pdf, p. 1; 2_3_aulas_cargas_campos_potencial.pdf, p. 9, diapositivos 17 e 18.
