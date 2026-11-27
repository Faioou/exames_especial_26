# Exercício 7 — Eletrostática: condensador plano, campo elétrico, força e trabalho

![Esboço visual](Esquema_Exercicio_07_Eletrostatica.png)

O esquema representa um corte lateral do condensador. As letras A e B identificam as armaduras, não a bateria (que também tem a letra B na figura original). A orientação horizontal é uma escolha de referencial, não uma nova condição física. Os vetores estão representados qualitativamente, sem escala comum entre força e campo.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «duas placas metálicas que tendo sido ligadas a uma bateria ficaram carregadas com igual quantidade de carga, mas de sinal contrário» | ✅ (1) Cargas das armaduras $+Q$ e $-Q$, com $Q$ não especificado (C). | Permite identificar um condensador plano e o sentido do campo, da placa positiva para a negativa; não é necessário conhecer $Q$. |
| «$V_1$ e $V_2$ são os potenciais elétricos a que se encontra cada uma destas placas, afastadas de uma distância $d$» | ✅ (2) Potenciais $V_1,V_2$ (V) e separação $d$ (m), inicialmente simbólicos. | Permite relacionar a diferença de potencial e o campo entre placas. |
| «no seu interior o campo elétrico em qualquer ponto é constante (exceto perto dos bordos das placas)» | ✅ (3) Campo uniforme no interior, longe dos bordos. | Justifica o trabalho como produto escalar de uma força constante e do deslocamento; não é necessário integrar um campo variável. |
| «Mostre que a intensidade do campo elétrico é igual a $(V_1-V_2)/d$. Represente na figura o vetor campo elétrico.» | Pede-se a demonstração da expressão de $E$ e o sentido de $\vec E$, 🟧 [1]. | Igualar as duas expressões de trabalho do formulário e utilizar a relação força–campo. |
| «a diferença de potencial $V_1-V_2$ é igual a 300 V» | ✅ (4) $V_1-V_2=300\ \mathrm{V}$. | Identifica a placa 1 como a de maior potencial e permite quantificar $E$ e o trabalho. |
| «as placas estão separadas da distância de 50 mm» | ✅ (5) $d=50\ \mathrm{mm}$. | Converter para metros 🟧 [2] e calcular $E$ 🟧 [3]. |
| «uma carga $q$ igual a $+2,0\times10^{-7}$ C» | ✅ (6) $q=+2,0\times10^{-7}\ \mathrm C$. | Aplicar $\vec F=q\vec E$; por ser positiva, a força tem o sentido do campo. |
| «qual o valor da força que atuaria nessa carga. Represente na figura a direção e o sentido dessa força elétrica.» | Pede-se $\vec F$, 🟧 [4]. | O campo é uniforme e a carga é conhecida; basta a relação força–campo. |
| «trabalho realizado pelo campo elétrico para deslocar a carga elétrica $q$ da placa A para a placa B» | ✅ (7) Deslocamento A → B; pretende-se trabalho elétrico, 🟧 [5]. | Usar $W_{A\to B}=q(V_A-V_B)$, não o trabalho de um agente exterior. |

### Conceitos novos essenciais

- **Armaduras:** as duas placas condutoras do condensador, cada uma equipotencial em equilíbrio eletrostático.
- **Campo elétrico:** grandeza vetorial que descreve a força elétrica por unidade de carga positiva. O seu módulo mede-se em V/m ou N/C.
- **Potencial elétrico:** grandeza escalar que relaciona energia potencial elétrica e carga. Uma diferença de 1 V corresponde a 1 J por coulomb.
- **Trabalho elétrico:** transferência de energia pela ação da força elétrica ao longo de um deslocamento. O sinal depende do sentido da força relativamente ao deslocamento.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese ou escolha | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Placas paralelas, equipotenciais e campo eletrostático uniforme entre elas, desprezando os bordos. | ✅ (1)–(3) descrevem um condensador plano com campo constante. | Usar a relação entre campo e diferença de potencial e a fórmula do trabalho de força constante. |
| (Y) | Identificar A com a placa 1 e B com a placa 2; eixo $x$ orientado de A para B. | A figura não rotula as armaduras A/B ou 1/2. É uma escolha explícita, coerente com ✅ (4) e com a resposta positiva impressa para c). | Fixar o sentido dos vetores e o sinal do trabalho. Se os nomes forem invertidos, o trabalho muda de sinal. |
| (Z) | Para a expressão de a), considerar $V_1\geq V_2$; se não se conhecer a ordem, usar o valor absoluto da diferença. | O módulo de um vetor nunca é negativo; em b) a ordem é confirmada por ✅ (4). | Demonstrar corretamente a expressão pedida, sem confundir grandeza escalar assinada com módulo. |
| (T) | A carga introduzida é tratada como carga de prova: não altera significativamente o campo ou os potenciais das placas. | O enunciado pede a força no campo já existente, sem fornecer geometria ou carga das placas. | Aplicar o campo calculado em b) também durante o deslocamento em c). |

Não é necessário assumir um valor da permissividade, da área das placas ou da carga $Q$ da bateria. O campo é obtido a partir dos potenciais e da distância, independentemente dessas grandezas no modelo indicado. Não se calcula a força resultante de outras interações; a pergunta pede apenas a força elétrica.

## 3. Fórmulas do formulário e confirmação nas sebentas

**Fontes consultadas diretamente:**

- `Formulário.pdf`, página 1, primeiras duas linhas: força elétrica, campo uniforme, trabalho e produto escalar.
- `2_3_aulas_cargas_campos_potencial.pdf`, página 14, diapositivos 27 e 28: caráter conservativo da força elétrica e trabalho em função da diferença de potencial.
- `Aula 4_5.pdf`, página 4, diapositivos 15 e 16: condensador de placas paralelas, campo uniforme longe dos bordos e relação $\Delta V=|\vec E|d$.

Não se introduz nenhuma fórmula física externa. O produto escalar é desenvolvido por uma identidade matemática e a relação pedida em a) é deduzida a partir das expressões do trabalho e da força que já constam no formulário.

### F1 — Força elétrica (Formulário, p. 1)

$$\vec F=q\vec E$$

**Justificação:** ✅ (3) e ✅ (6): campo existente e carga colocada nele. Hipóteses (X), (T) e (Y) para a orientação cartesiana.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica sobre a carga | N |
| $q$ | Carga de prova, com sinal | C |
| $\vec E$ | Campo elétrico | N/C = V/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F$ | N | N | a calcular [4] |
| $q$ | C | C | $+2,0\times10^{-7}$, ✅ (6); em a), carga auxiliar não nula |
| $\vec E$ | N/C | V/m | a calcular [1] (simbólico), [3] (numérico) |

### F2 — Trabalho de uma força constante (Formulário, p. 1)

$$W=\vec F\cdot\vec d$$

**Justificação:** ✅ (2), (3), (7); o deslocamento perpendicular às placas tem comprimento $d$, o campo é uniforme e a força elétrica é constante. Hipóteses (X), (Y), (T).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W$ | Trabalho realizado pela força | J |
| $\vec F$ | Força constante | N |
| $\vec d$ | Vetor deslocamento | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $W$ | J | J | a calcular [5]; simbólico em a) |
| $\vec F$ | N | N | a calcular [4]; em a), $q\vec E$ (F1) |
| $\vec d$ | m | m | $d\vec e_x$, ✅ (2), (5), (7), (Y); módulo a converter [2] |

A identidade matemática do produto escalar é $\vec F\cdot\vec d=|\vec F||\vec d|\cos\alpha$, sendo $\alpha$ o ângulo entre os vetores (rad em SI; graus também usados em trigonometria). Com uma carga auxiliar positiva deslocada de A para B, ambos têm o mesmo sentido, logo $\alpha=0^\circ$ (escolha e (Y), (Z)).

### F3 — Trabalho da força elétrica (Formulário, p. 1)

$$W_{A\to B}=q(V_A-V_B)$$

**Justificação:** ✅ (2), (4), (6), (7); pretende-se o trabalho do campo elétrico entre pontos de potenciais conhecidos. Hipóteses (X), (Y), (T).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W_{A\to B}$ | Trabalho da força elétrica de A até B | J |
| $q$ | Carga deslocada | C |
| $V_A$ | Potencial elétrico inicial | V |
| $V_B$ | Potencial elétrico final | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $W_{A\to B}$ | J | J | a calcular [5]; simbólico em a) |
| $q$ | C | C | $+2,0\times10^{-7}$, ✅ (6); em a), carga auxiliar não nula |
| $V_A$ | V | V | $V_1$, valor individual indeterminado, (Y) |
| $V_B$ | V | V | $V_2$, valor individual indeterminado, (Y) |
| $V_A-V_B$ | V | V | 300, ✅ (4), (Y) |

### F4 — Campo elétrico uniforme (Formulário, p. 1)

$$|\vec E|=\frac{\Delta V}{d}$$

Nesta expressão, $\Delta V$ representa a diferença de potencial em módulo (ou a queda de potencial no sentido do campo). Não se deve substituir automaticamente pela variação final menos inicial, que pode ser negativa.

**Justificação:** ✅ (2), (3), (4), (5). Hipóteses (X), (Z), (T). A expressão também será demonstrada em a), pois o enunciado não pede apenas que seja aplicada.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $|\vec E|=E$ | Intensidade (módulo) do campo | V/m |
| $\Delta V$ | Módulo da diferença de potencial | V |
| $d$ | Separação perpendicular das placas | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E$ | V/m | V/m | a calcular [1], [3] |
| $\Delta V$ | V | V | $V_1-V_2=300$, ✅ (4), (Z) |
| $d$ | m | m | 50 mm, ✅ (5), a converter [2] |

## 4. Unidades e cadeia das incógnitas

| Referência | Grandeza | Unidade escolhida | Estado antes da resolução |
|---|---|---|---|
| 🟧 [1] | $E$ (expressão simbólica) | V/m | a calcular/demonstrar — resposta a) |
| 🟧 [2] | $d$ convertido | m | a calcular |
| 🟧 [3] | $\vec E$ numérico | V/m | a calcular |
| 🟧 [4] | $\vec F$ | N | a calcular — resposta b) |
| 🟧 [5] | $W_{A\to B}$ | J | a calcular — resposta c) |

**Ordem:** [1] → [2] → [3] → [4] → [5]. As conversões são relações de unidades, não fórmulas físicas adicionais.

## 5. Tabelas por objeto e região

### Armadura 1 (A)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Carga da armadura | $+Q$ | ✅ (1), (Y), (Z) | — | módulo indeterminado (C) |
| Potencial | $V_1=V_A$ | ✅ (2), (Y) | — | indeterminado (V) |

### Armadura 2 (B)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Carga da armadura | $-Q$ | ✅ (1), (Y), (Z) | — | módulo indeterminado (C) |
| Potencial | $V_2=V_B$ | ✅ (2), (Y) | — | indeterminado (V) |

### Região interior do condensador

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Distância entre placas | $d$ | 50 mm, ✅ (5) | mm × $10^{-3}$ → m | a calcular [2] |
| Diferença de potencial | $V_1-V_2$ | 300 V, ✅ (4) | já no SI | 300 V |
| Campo elétrico | $\vec E$ | uniforme, ✅ (3) | F4 ou dedução [1] | a calcular [3] |

### Carga de prova

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Carga | $q$ | $+2,0\times10^{-7}$ C, ✅ (6) | já no SI | $+2,0\times10^{-7}$ C |
| Força elétrica | $\vec F$ | pedido b) | F1 | a calcular [4] |
| Trabalho elétrico | $W_{A\to B}$ | pedido c) | F3 | a calcular [5] |

## 6. Resolução detalhada

### Alínea a) — Demonstrar a expressão da intensidade do campo e representar o vetor

#### 🟧 [1] Deduzir o campo a partir do trabalho elétrico

**Objetivo:** demonstrar a expressão sem começar por assumir precisamente a relação que se pretende provar. Escolhemos uma carga auxiliar $q_*>0$, não nula, que se desloca perpendicularmente às placas, de A para B. O seu valor não precisa de ser conhecido: será cancelado.

**Fórmulas originais (Formulário, p. 1 — F1, F2, F3):**

$$\vec F=q\vec E,\qquad W=\vec F\cdot\vec d,\qquad W_{A\to B}=q(V_A-V_B)$$

Justificação: ✅ (1)–(3), (X), (Y), (Z), (T). O campo é uniforme, as placas estão a potenciais diferentes e o trabalho elétrico pode ser calculado de duas formas equivalentes.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F$ | N | N | $q_*\vec E$, F1; valor numérico não necessário |
| $q_*$ | C | C | carga auxiliar positiva não nula, escolha conveniente; cancela-se |
| $\vec E$ | V/m | V/m | a calcular/demonstrar [1] |
| $\vec d$ | m | m | $d\vec e_x$, ✅ (2), (Y) |
| $d$ | m | m | simbólico, positivo, ✅ (2) |
| $W=W_{A\to B}$ | J | J | simbólico; igualdade dos dois métodos, cancela-se |
| $V_A$ | V | V | $V_1$, ✅ (2), (Y) |
| $V_B$ | V | V | $V_2$, ✅ (2), (Y) |
| $\alpha$ | rad | graus | $0^\circ$, deslocamento e força no mesmo sentido, (Y), (Z) |
| $\vec e_x$ | 1 | 1 | versor de A para B, (Y) |

**Substituição e cálculos simbólicos:**

Pelo modelo de placas paralelas, o campo é perpendicular às armaduras e aponta da placa positiva para a negativa (Aula 4_5, p. 4, diapositivo 16). Com a orientação escolhida:

$$\vec E=E\vec e_x,\qquad \vec d=d\vec e_x,\qquad \vec F=q_*E\vec e_x.$$

O produto escalar é um número, não um vetor. Como $\vec e_x\cdot\vec e_x=1$:

$$W=(q_*E\vec e_x)\cdot(d\vec e_x)=q_*Ed.$$

Pela fórmula do trabalho em função dos potenciais:

$$W_{A\to B}=q_*(V_1-V_2).$$

As duas fórmulas referem-se ao mesmo trabalho sobre a mesma carga, no mesmo deslocamento. Assim:

$$q_*Ed=q_*(V_1-V_2).$$

Dividindo por $q_*$ (que não é zero):

$$Ed=V_1-V_2.$$

Dividindo por $d$ (distância positiva):

$$\boxed{E=\frac{V_1-V_2}{d}}$$

**Resultado [1]:** esta é a expressão pedida se $V_1\geq V_2$. No caso geral, sem saber qual placa está a maior potencial:

$$\boxed{|\vec E|=\frac{|V_1-V_2|}{d}}$$

No referencial escolhido, a expressão vetorial assinada é $\vec E=\frac{V_1-V_2}{d}\vec e_x$. Se a diferença de potencial for negativa, o vetor aponta no sentido contrário a $\vec e_x$.

**Resposta da alínea a):** $E=(V_1-V_2)/d$ para a ordem indicada, com direção perpendicular às placas e sentido da placa de maior potencial para a de menor potencial. A representação está no esquema (setas verdes). Coincide com a resposta do professor. A expressão de F4 é confirmada pela dedução, não usada como premissa circular.

**Próximo passo:** converter a distância dada na alínea b) e calcular o campo numericamente.

### Alínea b) — Calcular e representar a força elétrica

#### 🟧 [2] Converter a distância entre placas

**Objetivo:** expressar a distância em metros antes de calcular o campo.

**Relação de conversão (não é fórmula física):** $1\ \mathrm{mm}=10^{-3}\ \mathrm m$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $d$ (entrada) | m | mm | 50 mm, ✅ (5) |
| $d$ (saída) | m | m | a calcular [2] |

$$d=50\ \mathrm{mm}\times\frac{10^{-3}\ \mathrm m}{1\ \mathrm{mm}}=50\times10^{-3}\ \mathrm m=0,050\ \mathrm m.$$

**Resultado [2]:** $\boxed{d=0,050\ \mathrm m}$.

**Próximo passo:** aplicar F4 com a diferença de potencial conhecida.

#### 🟧 [3] Determinar o campo elétrico uniforme

**Objetivo:** obter a intensidade do campo e o seu vetor, necessário ao cálculo da força elétrica.

**Fórmula original (Formulário, p. 1 — F4):**

$$|\vec E|=\frac{\Delta V}{d}$$

Justificação: ✅ (2)–(5), hipóteses (X), (Y), (Z), (T), e dedução [1].

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E$ | V/m | V/m | a calcular [3] |
| $\Delta V$ | V | V | 300, ✅ (4) |
| $d$ | m | m | 0,050, [2] |

**Substituição e cálculo:**

$$E=\frac{300\ \mathrm V}{0,050\ \mathrm m}=6000\ \mathrm{V/m}=6,0\times10^3\ \mathrm{V/m}.$$

Como $V_1-V_2>0$, a placa A está a maior potencial. A seta aponta para B (sentido positivo do eixo $x$ escolhido).

**Resultado [3]:**

$$\boxed{\vec E=6,0\times10^3\vec e_x\ \mathrm{V/m}}$$

O módulo em N/C tem o mesmo valor numérico, uma vez que $1\ \mathrm{V/m}=1\ \mathrm{N/C}$.

**Próximo passo:** multiplicar o campo pela carga de prova, preservando o sinal desta.

#### 🟧 [4] Calcular a força elétrica sobre a carga positiva

**Objetivo:** determinar intensidade, direção e sentido da força que atua em $q$.

**Fórmula original (Formulário, p. 1 — F1):**

$$\vec F=q\vec E$$

Justificação: ✅ (3), (6); carga colocada num campo elétrico. Hipóteses (X), (Y), (T).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F$ | N | N | a calcular [4] |
| $q$ | C | C | $+2,0\times10^{-7}$, ✅ (6) |
| $\vec E$ | N/C | V/m | $6,0\times10^3\vec e_x$, [3] |

**Substituição e cálculos:**

$$\begin{aligned}
\vec F&=(+2,0\times10^{-7}\ \mathrm C)(6,0\times10^3\vec e_x\ \mathrm{N/C})\\
&=+12,0\times10^{-4}\vec e_x\ \mathrm N\\
&=+1,2\times10^{-3}\vec e_x\ \mathrm N.
\end{aligned}$$

O produto de um escalar positivo por um vetor conserva o sentido deste vetor. Se a carga fosse negativa, a força teria sentido oposto ao do campo, mas aqui não é esse o caso.

**Resultado [4] e resposta da alínea b):**

$$\boxed{\vec F=+1,2\times10^{-3}\vec e_x\ \mathrm N}$$

| Característica | Resultado |
|---|---|
| Intensidade | $1,2\times10^{-3}\ \mathrm N$ |
| Direção | Perpendicular às armaduras, eixo $x$ |
| Sentido | De A (positiva) para B (negativa), para a direita no esquema |

Coincide com o professor: $1,2\times10^{-3}\ \mathrm N$. A seta laranja no esquema representa esta força.

**Próximo passo:** calcular o trabalho de A para B, utilizando a diferença de potencial e não o potencial absoluto de cada placa.

### Alínea c) — Trabalho realizado pelo campo elétrico

#### 🟧 [5] Calcular o trabalho de A para B

**Objetivo:** obter o trabalho da força elétrica no deslocamento completo entre as duas armaduras.

**Fórmula original (Formulário, p. 1 — F3):**

$$W_{A\to B}=q(V_A-V_B)$$

Justificação: ✅ (4), (6), (7); são dados a carga e a diferença de potencial entre as armaduras. Hipóteses (X), (Y), (T).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_{A\to B}$ | J | J | a calcular [5] |
| $q$ | C | C | $+2,0\times10^{-7}$, ✅ (6) |
| $V_A$ | V | V | $V_1$, (Y), indeterminado isoladamente |
| $V_B$ | V | V | $V_2$, (Y), indeterminado isoladamente |
| $V_A-V_B$ | V | V | $+300$, ✅ (4), (Y) |

**Substituição e cálculos:**

$$\begin{aligned}
W_{A\to B}&=(+2,0\times10^{-7}\ \mathrm C)(+300\ \mathrm V)\\
&=6,0\times10^{-5}\ \mathrm{C\,V}\\
&=+6,0\times10^{-5}\ \mathrm J.
\end{aligned}$$

Usamos $1\ \mathrm{C\,V}=1\ \mathrm J$, pela definição de volt. O trabalho é positivo porque a força elétrica favorece o deslocamento da carga positiva no sentido do campo.

**Resultado [5] e resposta da alínea c):**

$$\boxed{W_{A\to B}=+6,0\times10^{-5}\ \mathrm J}$$

Coincide com o professor, assumindo A = placa 1 e B = placa 2. Se A fosse a placa 2 e B a placa 1, a mesma expressão daria $-6,0\times10^{-5}\ \mathrm J$. A resposta impressa é compatível com a primeira identificação; a figura por si só não rotula as armaduras.

## 7. Verificação e interpretação

### Verificação independente do trabalho pelo produto escalar

**Fórmula original (Formulário, p. 1 — F2):** $W=\vec F\cdot\vec d$.

Justificação: ✅ (3), (5), (7), (X), (Y), (T). A força é constante e o deslocamento entre placas pode ser escolhido perpendicularmente a estas. Por ser conservativa, a força elétrica produz o mesmo trabalho para qualquer percurso admissível entre os mesmos pontos.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W$ | J | J | a verificar, [5] |
| $\vec F$ | N | N | $1,2\times10^{-3}\vec e_x$, [4] |
| $\vec d$ | m | m | $0,050\vec e_x$, [2], (Y) |

$$W=(1,2\times10^{-3}\vec e_x\ \mathrm N)\cdot(0,050\vec e_x\ \mathrm m)=6,0\times10^{-5}\ \mathrm{N\,m}=6,0\times10^{-5}\ \mathrm J.$$

O resultado confirma [5]. A unidade está correta, pois N·m = J.

### Verificação pela energia potencial elétrica

**Fórmula original (Formulário, p. 1):** $E_p=qV$.

Justificação: ✅ (4), (6), (7), (Y), (T); confirma a distinção entre variação da energia potencial e trabalho. A relação $\Delta E_p=E_{p,B}-E_{p,A}$ é a definição matemática de variação.

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|---|
| $E_p$ | Energia potencial elétrica | J | J | valores individuais indeterminados |
| $q$ | Carga de prova | C | C | $+2,0\times10^{-7}$, ✅ (6) |
| $V$ | Potencial elétrico | V | V | $V_A,V_B$, ✅ (2), (Y) |
| $\Delta E_p$ | Variação de energia potencial | J | J | a verificar |

$$\Delta E_p=qV_B-qV_A=q(V_B-V_A)=-W_{A\to B}.$$

$$\Delta E_p=(+2,0\times10^{-7}\ \mathrm C)(-300\ \mathrm V)=-6,0\times10^{-5}\ \mathrm J.$$

A carga perde energia potencial elétrica quando o campo realiza trabalho positivo. Esta interpretação concorda com a sebenta das aulas 2 e 3, p. 14, diapositivo 27. A energia cinética aumentaria desse valor se não houvesse outras forças a realizar trabalho; o enunciado não exige calcular o movimento.

### Coerência das unidades e do esquema

| Verificação | Conclusão |
|---|---|
| $\mathrm V/\mathrm m=\mathrm{N/C}$ | Unidade correta para campo elétrico. |
| $\mathrm C\times\mathrm{N/C}=\mathrm N$ | Unidade correta para força. |
| $\mathrm C\times\mathrm V=\mathrm J$ | Unidade correta para trabalho. |
| $V_A>V_B$ | Campo de A para B. |
| $q>0$ | Força no mesmo sentido do campo. |
| $W>0$ para A → B | O campo favorece o deslocamento. |
| Campo uniforme | A força elétrica sobre a mesma carga não depende da posição, longe dos bordos. |

## 8. Resumo para o exame

| Pergunta | O que reter |
|---|---|
| Matéria? | Eletrostática: «condensador plano», «campo elétrico […] constante», «diferença de potencial», «trabalho realizado pelo campo elétrico». |
| Fórmulas? | Formulário p. 1: $\vec F=q\vec E$; $W=\vec F\cdot\vec d$; $W_{A\to B}=q(V_A-V_B)$; $E=\Delta V/d$ (diferença em módulo). |
| Hipóteses? | Campo uniforme longe dos bordos, carga de prova, A = placa 1 e B = placa 2; ordem dos potenciais para definir os sinais. |
| Resposta a) | $E=(V_1-V_2)/d$ se $V_1\ge V_2$; no geral usar módulo; campo do maior para o menor potencial. |
| Resposta b) | $F=1,2\times10^{-3}\ \mathrm N$, perpendicular às placas, sentido da positiva para a negativa. |
| Resposta c) | $W_{A\to B}=+6,0\times10^{-5}\ \mathrm J$ com a identificação escolhida. |
| O que memorizar? | Campo é vetor, potencial é escalar. Carga positiva: força no sentido de $\vec E$; carga negativa: força no sentido oposto. Para trabalho elétrico, usar potencial inicial menos final; para variação do potencial, usar final menos inicial. Converter mm em m antes de aplicar o formulário. |

## 9. Ficheiros e visualização no VS Code

O esquema PNG encontra-se na mesma pasta deste Markdown. O ZIP inclui também a alternativa JPEG. Extraia todos os ficheiros para a mesma pasta, abra o Markdown no VS Code e pressione `Ctrl + Shift + V`. O caminho relativo usado no início é `Esquema_Exercicio_07_Eletrostatica.png`.

As referências de páginas dizem respeito à numeração das páginas dos PDFs e os diapositivos à numeração impressa nas sebentas. A abertura do PNG/JPEG e a integridade do ZIP foram verificadas localmente; a renderização na instalação do VS Code do utilizador não foi testada diretamente.
