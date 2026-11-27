# Época de Recurso 2026 — P.1 | Eletrostática

![Esboço visual](Esquema_Recurso_2026_P1.png)

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado / figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «o ponto P, encontra-se no centro do retângulo» | P é o ponto de observação; os quatro cantos estão à mesma distância de P | Permite determinar as distâncias por geometria e identificar pares simétricos |
| «$q_1=5,0\ \mu\mathrm C$» | ✅ (1) $q_1=5,0\ \mu\mathrm C$, módulo das duas cargas positivas nos cantos opostos | Campo e potencial de cargas pontuais dependem da carga e da distância |
| «$q_2=2,0\ \mu\mathrm C$» | ✅ (2) $q_2=2,0\ \mu\mathrm C$, módulo das duas cargas negativas nos pontos médios | As cargas efetivas são $-q_2$; os potenciais são negativos |
| «$q_3=3,0\ \mu\mathrm C$» | ✅ (3) $q_3=3,0\ \mu\mathrm C$, módulo de duas cargas de sinais opostos | Os potenciais podem cancelar; os campos não necessariamente |
| «A distância d, é de 2,50 cm» | ✅ (4) $d=2,50\ \mathrm{cm}$; a figura mostra largura $2d$ e altura $d$ | As distâncias à carga são obtidas por Pitágoras, não se usa $d$ indiscriminadamente |
| «A constante eletrostática no vácuo é, $k=9\times10^9$» | ✅ (5) $k=9\times10^9\ \mathrm{N\,m^2/C^2}$ | Usar exatamente o valor dado, não substituir pelo valor mais preciso de outra fonte |
| «o potencial elétrico no ponto P» | a) 🟧 [6] $V(P)$ a calcular | Potencial de carga pontual $V=kq/r$; soma escalar com sinais |
| «a intensidade, direção e o sentido do campo elétrico no ponto P» | b) 🟧 [10] $\vec E(P)$ a calcular | Campo de carga pontual e sobreposição vetorial |
| «sobre uma carga, $q=-0,5\ \mu\mathrm C$, que é colocada no ponto P» | ✅ (6) $q_0=-0,5\ \mu\mathrm C$; c) 🟧 [11] $\vec F$ a calcular | $\vec F=q_0\vec E$; a carga negativa inverte o sentido do campo |
| Figura: linha superior $+q_1,-q_2,-q_3$; linha inferior $+q_3,-q_2,+q_1$ | ✅ (7) posições e sinais das seis cargas fontes | Identificar cada contribuição antes de somar; a carga de prova não é uma sétima fonte nas alíneas a) e b) |

**Conceitos novos.** O potencial elétrico é uma grandeza escalar (tem valor e sinal, não direção). O campo elétrico é vetorial: indica a força por unidade de carga positiva. Para uma carga fonte positiva, aponta para fora da carga; para uma negativa, aponta para ela. A força elétrica sobre uma carga negativa aponta no sentido oposto ao campo.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese / escolha | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Seis cargas pontuais fixas; vácuo | O enunciado fornece as cargas e a constante eletrostática no vácuo; os símbolos da figura são pontuais | Aplicar as expressões de campo e potencial de carga pontual e a sobreposição |
| (Y) | Referencial com origem em P, $+x$ para a direita e $+y$ para cima | O enunciado não desenha eixos; escolha convencional e coerente com a figura | Exprimir componentes e ângulos sem ambiguidade |
| (Z) | Potencial nulo no infinito | Referência implícita na expressão $V=kq/r$ | Fixar o valor absoluto do potencial |
| (T) | Carga de prova não altera as posições ou valores das fontes; não se inclui o seu autocampo | É colocada em P apenas na alínea c) | Aplicar a força ao campo externo já calculado |

### Confirmação nas sebentas e formulário

- **Formulário.pdf, p. 1**, primeiras duas linhas: campo de carga pontual, força elétrica e potencial de carga pontual.
- **2_3_aulas_cargas_campos_potencial.pdf, p. 7, diapositivos 13–14**: princípio de sobreposição das forças e definição do campo.
- **Mesma sebenta, p. 8, diapositivos 15–16**: soma vetorial dos campos, vetor unitário diretor e sentido do campo para cargas positivas e negativas.
- **Mesma sebenta, p. 14, diapositivo 28**: potencial como razão entre energia potencial e carga; grandeza escalar.
- **Mesma sebenta, p. 15, diapositivo 29**: potencial de uma carga pontual a uma distância $r$.

A soma de potenciais segue a linearidade da energia potencial / diferença de potencial e a sobreposição dos campos. Não se introduz uma lei física externa. A geometria, as conversões e a trigonometria são ferramentas matemáticas.

## 3. Fórmulas do formulário, símbolos e SI

### F1 — Potencial de carga pontual (formulário, p. 1)

$$V=k\frac{q}{r}$$

Justificação: ✅ (1–5), (7) e pedido a); hipóteses (X), (Z). O sinal de $q$ é conservado. Por superposição escalar, $V(P)=\sum_i V_i$ (dedução: a diferença de potencial é linear no campo; todos os potenciais têm a mesma referência).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V,V_i,V(P)$ | Potencial individual ou total | V = J/C |
| $k$ | Constante eletrostática | N·m²/C² |
| $q$ | Carga fonte com sinal | C |
| $r$ | Distância fonte–P | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | $9\times10^9$, ✅ (5) |
| $q$ | C | C | ✅ (1–3), (7), após conversão |
| $r$ | m | m | 🟧 [1–2], a calcular |
| $V_i,V(P)$ | V | V | 🟧 [3–6], a calcular |

### F2 — Módulo do campo de uma carga pontual (formulário, p. 1)

Expressão original impressa:

$$|\vec E|=k\frac{q}{r^2}$$

**Nota de rigor:** no numerador da expressão de um módulo deve estar o módulo da carga, $|q|$. O sinal é tratado separadamente no sentido do vetor. O diapositivo 16 apresenta a forma vetorial com a carga algébrica e o versor dirigido da fonte para P.

Justificação: ✅ (1–5), (7) e pedido b); hipóteses (X), (Y). Aplicamos a relação do formulário e somamos os vetores segundo os diapositivos 15 e 16.

$$\vec E(P)=\sum_i\vec E_i$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E_i,\vec E(P)$ | Campo individual ou resultante | N/C = V/m |
| $q$ | Carga fonte | C |
| $r$ | Distância fonte–P | m |
| $k$ | Constante eletrostática | N·m²/C² |
| $\hat e_x,\hat e_y$ | Versores cartesianos | Adimensional |
| $\alpha$ | Ângulo com $+x$ | rad (ou ° para apresentação) |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | ✅ (5) |
| $q$ | C | C | ✅ (1–3), (7), após conversão |
| $r$ | m | m | 🟧 [1–2], a calcular |
| $\vec E_i$ | N/C | N/C | 🟧 [7–9], a calcular |
| $\vec E(P),\alpha$ | N/C, rad | N/C, ° | 🟧 [10], a calcular |

### F3 — Força elétrica (formulário, p. 1)

$$\vec F=q\vec E$$

Justificação: ✅ (6) e pedido c), campo da alínea b); hipóteses (X), (Y), (T).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica resultante | N |
| $q$ | Carga que sofre a força | C |
| $\vec E$ | Campo externo na posição da carga | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q=q_0$ | C | C | ✅ (6), após conversão |
| $\vec E$ | N/C | N/C | 🟧 [10], a calcular |
| $\vec F$ | N | N | 🟧 [11], a calcular |

## 4. Unidades, incógnitas e tabelas por objeto

### 4.1 Conversões diretas dos dados

Não são novas fórmulas físicas; são conversões de unidades. $1\ \mu\mathrm C=10^{-6}\ \mathrm C$ e $1\ \mathrm{cm}=10^{-2}\ \mathrm m$.

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Módulo de carga 1 | $q_1$ | 5,0 µC ✅ (1) | $5,0\times10^{-6}$ C | $5,0\times10^{-6}$ C |
| Módulo de carga 2 | $q_2$ | 2,0 µC ✅ (2) | $2,0\times10^{-6}$ C | $2,0\times10^{-6}$ C |
| Módulo de carga 3 | $q_3$ | 3,0 µC ✅ (3) | $3,0\times10^{-6}$ C | $3,0\times10^{-6}$ C |
| Distância básica | $d$ | 2,50 cm ✅ (4) | $2,50\times10^{-2}$ m | 0,0250 m |
| Constante | $k$ | ✅ (5) | Já em SI | $9\times10^9$ N·m²/C² |
| Carga de prova | $q_0$ | −0,5 µC ✅ (6) | $-0,5\times10^{-6}$ C | $-5,0\times10^{-7}$ C |

### 4.2 Tabelas individuais das seis cargas fontes

As letras A, B, C, D, E e F foram acrescentadas ao esquema para distinguir posições. A letra B aqui designa a carga do ponto médio superior. P é o centro, não uma carga fonte.

#### Carga A

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga algébrica | $Q_A$ | ✅ (1), (7) | Sinal da figura; µC para C | $+5,0\times10^{-6}$ C |
| Posição | $\vec r_A$ | ✅ (4), (7), (Y) | Geometria em relação a P | $(-d,+d/2)$ |
| Distância a P | $r_c$ | Figura | Geometria | a calcular [2] |
| Potencial | $V_A$ | F1 | — | a calcular [3] |
| Campo | $\vec E_A$ | F2 e sinal | — | a calcular [7]; direita e baixo |

#### Carga B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga algébrica | $Q_B$ | ✅ (2), (7) | Sinal da figura; µC para C | $-2,0\times10^{-6}$ C |
| Posição | $\vec r_B$ | ✅ (4), (7), (Y) | Geometria em relação a P | $(0,+d/2)$ |
| Distância a P | $r_m$ | Figura | Geometria | a calcular [1] |
| Potencial | $V_B$ | F1 | — | a calcular [4] |
| Campo | $\vec E_B$ | F2 e sinal | — | a calcular [8]; cima |

#### Carga C

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga algébrica | $Q_C$ | ✅ (3), (7) | Sinal da figura; µC para C | $-3,0\times10^{-6}$ C |
| Posição | $\vec r_C$ | ✅ (4), (7), (Y) | Geometria em relação a P | $(+d,+d/2)$ |
| Distância a P | $r_c$ | Figura | Geometria | a calcular [2] |
| Potencial | $V_C$ | F1 | — | a calcular [5] |
| Campo | $\vec E_C$ | F2 e sinal | — | a calcular [9]; direita e cima |

#### Carga D

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga algébrica | $Q_D$ | ✅ (3), (7) | Sinal da figura; µC para C | $+3,0\times10^{-6}$ C |
| Posição | $\vec r_D$ | ✅ (4), (7), (Y) | Geometria em relação a P | $(-d,-d/2)$ |
| Distância a P | $r_c$ | Figura | Geometria | a calcular [2] |
| Potencial | $V_D$ | F1 | — | a calcular [5] |
| Campo | $\vec E_D$ | F2 e sinal | — | a calcular [9]; direita e cima |

#### Carga E

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga algébrica | $Q_E$ | ✅ (2), (7) | Sinal da figura; µC para C | $-2,0\times10^{-6}$ C |
| Posição | $\vec r_E$ | ✅ (4), (7), (Y) | Geometria em relação a P | $(0,-d/2)$ |
| Distância a P | $r_m$ | Figura | Geometria | a calcular [1] |
| Potencial | $V_E$ | F1 | — | a calcular [4] |
| Campo | $\vec E_E$ | F2 e sinal | — | a calcular [8]; baixo |

#### Carga F

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga algébrica | $Q_F$ | ✅ (1), (7) | Sinal da figura; µC para C | $+5,0\times10^{-6}$ C |
| Posição | $\vec r_F$ | ✅ (4), (7), (Y) | Geometria em relação a P | $(+d,-d/2)$ |
| Distância a P | $r_c$ | Figura | Geometria | a calcular [2] |
| Potencial | $V_F$ | F1 | — | a calcular [3] |
| Campo | $\vec E_F$ | F2 e sinal | — | a calcular [7]; esquerda e cima |

#### Retângulo e ponto P

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Largura | $2d$ | ✅ (4), (7) | $2(0,0250)$ m | 0,0500 m |
| Altura | $d$ | ✅ (4), (7) | Conversão anterior | 0,0250 m |
| Distância aos pontos médios | $r_m$ | Figura | divisão por dois | a calcular [1] |
| Distância aos cantos | $r_c$ | Figura | Pitágoras | a calcular [2] |
| Potencial total | $V(P)$ | a) | Soma escalar | a calcular [6] |
| Campo total | $\vec E(P)$ | b) | Soma vetorial | a calcular [10] |

#### Carga de prova (apenas alínea c)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_0$ | ✅ (6) | Conversão anterior | $-5,0\times10^{-7}$ C |
| Posição | P | ✅ (6), (Y) | Origem | $(0,0)$ |
| Campo externo | $\vec E(P)$ | b) | Reutilizar [10] | a calcular |
| Força elétrica | $\vec F$ | c) | F3 | a calcular [11] |

## 5. Resolução — alínea a) Potencial elétrico

### 🟧 [1] Distância dos pontos médios B e E a P

**Objetivo:** identificar a distância correta das duas cargas centrais.

**Relação geométrica:** $r_m=d/2$, pois P é o centro do retângulo.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $d$ | m | 0,0250, ✅ (4) |
| $r_m$ | m | a calcular [1] |

$$r_m=\frac{0,0250\ \mathrm m}{2}=0,01250\ \mathrm m$$

**Resultado [1]:** $r_m=1,25\times10^{-2}\ \mathrm m$.

Usaremos esta distância tanto no potencial como no campo das duas cargas $-q_2$.

### 🟧 [2] Distância dos quatro cantos a P

**Objetivo:** determinar a distância das cargas A, C, D e F.

**Relação geométrica (Pitágoras):** o cateto horizontal é $d$ (metade de $2d$) e o vertical é $d/2$.

$$r_c=\sqrt{d^2+(d/2)^2}=\frac{\sqrt5}{2}d$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $d$ | m | 0,0250 ✅ (4) |
| $d/2$ | m | 0,01250 [1] |
| $r_c$ | m | a calcular [2] |

$$r_c=\sqrt{(0,0250\ \mathrm m)^2+(0,01250\ \mathrm m)^2}$$

$$r_c=\sqrt{7,8125\times10^{-4}\ \mathrm{m^2}}=0,0279508497\ \mathrm m$$

**Resultado [2]:** $r_c=2,79508497\times10^{-2}\ \mathrm m$. Conservar a expressão exata ou mais algarismos até ao fim.

### 🟧 [3] Potencial das duas cargas positivas $+q_1$ (A e F)

**Objetivo:** calcular a primeira contribuição escalar.

**Fórmula original F1 (formulário, p. 1):** $V=kq/r$. Pela soma escalar, $V_{AF}=V_A+V_F$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$ ✅ (5) |
| $Q_A,Q_F$ | C | $+5,0\times10^{-6}$ ✅ (1), (7) |
| $r$ | m | $r_c=0,0279508497$ [2] |
| $V_A,V_F,V_{AF}$ | V | a calcular [3] |

$$V_A=V_F=\frac{(9\times10^9\ \mathrm{N\,m^2/C^2})(5,0\times10^{-6}\ \mathrm C)}{0,0279508497\ \mathrm m}$$

$$V_A=V_F=1\,609\,968,94\ \mathrm V$$

$$V_{AF}=2(1\,609\,968,94)=3\,219\,937,89\ \mathrm V$$

**Resultado [3]:** $V_{AF}=+3,21993789\times10^6\ \mathrm V$.

Os potenciais somam-se mesmo sendo as cargas geometricamente opostas.

### 🟧 [4] Potencial das duas cargas negativas $-q_2$ (B e E)

**Objetivo:** calcular a contribuição das cargas dos pontos médios.

**Fórmula original F1 (formulário, p. 1):** $V=kq/r$; $V_{BE}=V_B+V_E$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$ ✅ (5) |
| $Q_B,Q_E$ | C | $-2,0\times10^{-6}$ ✅ (2), (7) |
| $r$ | m | $r_m=0,01250$ [1] |
| $V_B,V_E,V_{BE}$ | V | a calcular [4] |

$$V_B=V_E=\frac{(9\times10^9\ \mathrm{N\,m^2/C^2})(-2,0\times10^{-6}\ \mathrm C)}{0,01250\ \mathrm m}=-1,44\times10^6\ \mathrm V$$

$$V_{BE}=2(-1,44\times10^6)=-2,88\times10^6\ \mathrm V$$

**Resultado [4]:** $V_{BE}=-2,88\times10^6\ \mathrm V$.

### 🟧 [5] Potencial do par $-q_3$ e $+q_3$ (C e D)

**Objetivo:** demonstrar o cancelamento de potenciais de sinais contrários.

**Fórmula original F1 (formulário, p. 1):** $V=kq/r$; $V_{CD}=V_C+V_D$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$ ✅ (5) |
| $Q_C$ | C | $-3,0\times10^{-6}$ ✅ (3), (7) |
| $Q_D$ | C | $+3,0\times10^{-6}$ ✅ (3), (7) |
| $r$ | m | $r_c=0,0279508497$ [2] |
| $V_C,V_D,V_{CD}$ | V | a calcular [5] |

$$V_C=\frac{(9\times10^9)(-3,0\times10^{-6})}{0,0279508497}\ \mathrm V=-965\,981,37\ \mathrm V$$

$$V_D=\frac{(9\times10^9)(+3,0\times10^{-6})}{0,0279508497}\ \mathrm V=+965\,981,37\ \mathrm V$$

$$V_{CD}=V_C+V_D=0\ \mathrm V$$

**Resultado [5]:** $V_{CD}=0\ \mathrm V$ (cancelamento exato).

### 🟧 [6] Potencial elétrico resultante em P

**Objetivo:** somar os três resultados anteriores.

**Fórmula original F1 (formulário, p. 1):** $V=kq/r$; por sobreposição escalar, $V(P)=V_{AF}+V_{BE}+V_{CD}$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $V_{AF}$ | V | $+3\,219\,937,8876$ [3] |
| $V_{BE}$ | V | $-2\,880\,000$ [4] |
| $V_{CD}$ | V | 0 [5] |
| $V(P)$ | V | a calcular [6] |

$$V(P)=3\,219\,937,8876\ \mathrm V-2\,880\,000\ \mathrm V+0\ \mathrm V$$

$$V(P)=339\,937,8876\ \mathrm V$$

> **Resposta a) [6]:** $\boxed{V(P)\simeq+3,40\times10^5\ \mathrm V}$ (aproximadamente 340 kV). A duas cifras significativas: $3,4\times10^5\ \mathrm V$.
>
> Não foram fornecidas respostas oficiais do professor para esta prova. O resultado é verificado na secção 8.

O potencial é positivo: a contribuição positiva do par A–F supera a contribuição negativa do par B–E. Não há direção nem sentido associados ao potencial.

## 6. Resolução — alínea b) Campo elétrico em P

### 🟧 [7] Campos do par de cargas positivas A e F

**Objetivo:** provar que as duas contribuições são opostas.

**Fórmula original F2 (formulário, p. 1):** $|\vec E|=kq/r^2$; para o módulo usa-se $|q|$. A direção é a reta fonte–P (sebenta, p. 8).

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$ ✅ (5) |
| $Q_A,Q_F$ | C | $+5,0\times10^{-6}$ ✅ (1), (7) |
| $r_c^2$ | m² | $7,8125\times10^{-4}$ [2] |
| $|\vec E_A|,|\vec E_F|$ | N/C | a calcular [7] |

$$|\vec E_A|=|\vec E_F|=\frac{(9\times10^9\ \mathrm{N\,m^2/C^2})(5,0\times10^{-6}\ \mathrm C)}{7,8125\times10^{-4}\ \mathrm{m^2}}=5,76\times10^7\ \mathrm{N/C}$$

A carga A está acima e à esquerda de P: o seu campo aponta para a direita e para baixo. A carga F está abaixo e à direita: o seu campo aponta para a esquerda e para cima. Os vetores têm a mesma intensidade e a mesma direção, mas sentidos opostos.

$$\vec E_A+\vec E_F=\vec 0$$

**Resultado [7]:** campos individuais de $5,76\times10^7\ \mathrm{N/C}$; resultante do par nula.

### 🟧 [8] Campos do par de cargas negativas B e E

**Objetivo:** verificar o segundo cancelamento.

**Fórmula original F2 (formulário, p. 1):** $|\vec E|=kq/r^2$, usando $|q|$ no módulo.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$ ✅ (5) |
| $Q_B,Q_E$ | C | $-2,0\times10^{-6}$ ✅ (2), (7) |
| $r_m$ | m | 0,01250 [1] |
| $|\vec E_B|,|\vec E_E|$ | N/C | a calcular [8] |

$$|\vec E_B|=|\vec E_E|=\frac{(9\times10^9\ \mathrm{N\,m^2/C^2})(2,0\times10^{-6}\ \mathrm C)}{(0,01250\ \mathrm m)^2}=1,152\times10^8\ \mathrm{N/C}$$

Como são negativas, o campo de B aponta para cima (para B), e o de E para baixo (para E).

$$\vec E_B=(1,152\times10^8)\hat e_y,\qquad \vec E_E=-(1,152\times10^8)\hat e_y$$

$$\vec E_B+\vec E_E=\vec 0$$

**Resultado [8]:** campos individuais de $1,152\times10^8\ \mathrm{N/C}$; resultante do par nula.

### 🟧 [9] Campos do par de cargas opostas C e D

**Objetivo:** determinar as contribuições que não se anulam.

**Fórmula original F2 (formulário, p. 1):** $|\vec E|=kq/r^2$, usando $|q|$ no módulo.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$ ✅ (5) |
| $Q_C,Q_D$ | C | $-3,0\times10^{-6}$ e $+3,0\times10^{-6}$ ✅ (3), (7) |
| $r_c^2$ | m² | $7,8125\times10^{-4}$ [2] |
| $|\vec E_C|,|\vec E_D|$ | N/C | a calcular [9] |

$$|\vec E_C|=|\vec E_D|=\frac{(9\times10^9\ \mathrm{N\,m^2/C^2})(3,0\times10^{-6}\ \mathrm C)}{7,8125\times10^{-4}\ \mathrm{m^2}}=3,456\times10^7\ \mathrm{N/C}$$

- C é negativa e está acima e à direita de P: o campo aponta de P para C.
- D é positiva e está abaixo e à esquerda de P: o campo aponta de D para P e, prolongado, para C.

**Resultado [9]:** $|\vec E_C|=|\vec E_D|=3,456\times10^7\ \mathrm{N/C}$; ambos apontam ao longo da diagonal D–C, para cima e para a direita. São dois vetores iguais, não opostos.

### 🟧 [10] Campo resultante: intensidade, componentes, direção e sentido

**Objetivo:** somar os seis campos e caracterizar o resultado.

**Fórmula original F2 (formulário, p. 1):** $|\vec E|=kq/r^2$; sobreposição vetorial, sebenta p. 8: $\vec E(P)=\sum_i\vec E_i$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $\vec E_A+\vec E_F$ | N/C | vetor nulo [7] |
| $\vec E_B+\vec E_E$ | N/C | vetor nulo [8] |
| $|\vec E_C|,|\vec E_D|$ | N/C | $3,456\times10^7$ [9] |
| $d,d/2,r_c$ | m | 0,0250 ✅ (4); 0,01250 [1]; 0,0279508497 [2] |
| $\alpha$ | ° | a calcular [10] |
| $\vec E(P),E_x,E_y,|\vec E(P)|$ | N/C | a calcular [10] |

$$\vec E(P)=\underbrace{(\vec E_A+\vec E_F)}_{\vec 0}+\underbrace{(\vec E_B+\vec E_E)}_{\vec 0}+\vec E_C+\vec E_D$$

Os dois vetores restantes têm o mesmo sentido; podemos somar os módulos:

$$|\vec E(P)|=2(3,456\times10^7\ \mathrm{N/C})=6,912\times10^7\ \mathrm{N/C}$$

**Direção:** diagonal D–C. O ângulo não é 45°, pois o retângulo não é quadrado. Pela trigonometria do triângulo retângulo:

$$\tan\alpha=\frac{d/2}{d}=\frac12$$

$$\alpha=\arctan(0,5)=26,565051^\circ$$

As razões trigonométricas são $\cos\alpha=d/r_c=2/\sqrt5$ e $\sin\alpha=(d/2)/r_c=1/\sqrt5$.

$$E_x=|\vec E|\cos\alpha=(6,912\times10^7\ \mathrm{N/C})\frac{2}{\sqrt5}=6,18228074\times10^7\ \mathrm{N/C}$$

$$E_y=|\vec E|\sin\alpha=(6,912\times10^7\ \mathrm{N/C})\frac{1}{\sqrt5}=3,09114037\times10^7\ \mathrm{N/C}$$

Ambas as componentes são positivas porque o vetor aponta para cima e para a direita.

> **Resposta b) [10]:**
>
> $$\boxed{\vec E(P)\simeq(6,18\times10^7\hat e_x+3,09\times10^7\hat e_y)\ \mathrm{N/C}}$$
>
> $$\boxed{|\vec E(P)|=6,912\times10^7\ \mathrm{N/C}\simeq6,91\times10^7\ \mathrm{N/C}}$$
>
> Direção: reta D–C, a $26,6^\circ$ com o semieixo positivo de x. Sentido: para cima e para a direita, de P para C.
>
> A duas cifras significativas: $6,9\times10^7\ \mathrm{N/C}$. Não há resposta oficial do professor fornecida.

## 7. Resolução — alínea c) Força elétrica resultante

### 🟧 [11] Força sobre a carga de prova negativa

**Objetivo:** usar o campo externo já calculado para determinar o vetor força.

**Fórmula original F3 (formulário, p. 1):**

$$\vec F=q\vec E$$

Justificação: ✅ (6) e [10]; hipóteses (X), (Y), (T). A carga $q$ desta expressão é a carga que sofre a força, não uma das fontes.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q=q_0$ | C | $-5,0\times10^{-7}$ ✅ (6) |
| $\vec E(P)$ | N/C | $(6,18228074\times10^7\hat e_x+3,09114037\times10^7\hat e_y)$ [10] |
| $|\vec E(P)|$ | N/C | $6,912\times10^7$ [10] |
| $\vec F,F_x,F_y,|\vec F|$ | N | a calcular [11] |

**Substituição vetorial:**

$$\vec F=(-5,0\times10^{-7}\ \mathrm C)(6,18228074\times10^7\hat e_x+3,09114037\times10^7\hat e_y)\ \mathrm{N/C}$$

$$F_x=-30,9114037\ \mathrm N,\qquad F_y=-15,4557019\ \mathrm N$$

$$\vec F=(-30,9114037\hat e_x-15,4557019\hat e_y)\ \mathrm N$$

**Intensidade:** tomando o módulo da fórmula original, $|\vec F|=|q_0||\vec E|$.

$$|\vec F|=(5,0\times10^{-7}\ \mathrm C)(6,912\times10^7\ \mathrm{N/C})=34,56\ \mathrm N$$

**Direção e sentido:** a força é colinear com o campo, mas o sinal negativo da carga inverte o sentido. As duas componentes negativas colocam o vetor no terceiro quadrante. O ângulo orientado, medido no sentido anti-horário a partir do semieixo positivo de x, é:

$$\theta_F=180^\circ+26,565051^\circ=206,565051^\circ$$

> **Resposta c) [11]:**
>
> $$\boxed{\vec F\simeq(-30,9\hat e_x-15,5\hat e_y)\ \mathrm N}$$
>
> $$\boxed{|\vec F|=34,56\ \mathrm N\simeq34,6\ \mathrm N}$$
>
> Direção: reta C–D, a $26,6^\circ$ abaixo do semieixo negativo de x. Sentido: para baixo e para a esquerda, de P para D. Ângulo orientado: $206,6^\circ$ com +x.
>
> Se se interpretar estritamente a única cifra significativa de −0,5 µC, a intensidade arredondada é $3\times10^1\ \mathrm N$. Apresenta-se 34,6 N para tornar visível o cálculo e evitar perda de informação intermédia. Não há resposta oficial do professor fornecida.

## 8. Verificação e interpretação física

### 8.1 Potencial por substituição direta

A expressão de F1 (formulário, p. 1) somada pelas seis cargas permite uma verificação algébrica independente da organização em pares. Com (X) e (Z):

$$V(P)=k\left(\frac{Q_A}{r_c}+\frac{Q_B}{r_m}+\frac{Q_C}{r_c}+\frac{Q_D}{r_c}+\frac{Q_E}{r_m}+\frac{Q_F}{r_c}\right)$$

| Símbolo | Valor SI e origem |
|---|---|
| $k$ | $9\times10^9$ N·m²/C² ✅ (5) |
| $Q_A,Q_F$ | $+5,0\times10^{-6}$ C ✅ (1), (7) |
| $Q_B,Q_E$ | $-2,0\times10^{-6}$ C ✅ (2), (7) |
| $Q_C,Q_D$ | $-3,0\times10^{-6},+3,0\times10^{-6}$ C ✅ (3), (7) |
| $r_c,r_m$ | 0,0279508497 m [2], 0,01250 m [1] |
| $V(P)$ | a verificar [6] |

$$V(P)=9\times10^9\left(\frac{10\times10^{-6}}{0,0279508497}-\frac{4\times10^{-6}}{0,01250}\right)\mathrm V=339\,937,8876\ \mathrm V$$

Coincide com [6]. Não se deve somar simplesmente todas as cargas e dividir por uma só distância, porque as cargas centrais estão mais próximas de P do que as dos cantos.

### 8.2 Verificação vetorial de cada contribuição

A partir de F2 e do versor diretor da sebenta (p. 8, diapositivo 16), escrevemos os campos em componentes. A tabela seguinte usa os módulos já calculados, sem novos dados físicos. Para A e F, a direção diagonal tem fatores $2/\sqrt5$ e $1/\sqrt5$, com sinais de acordo com a figura; para C e D ambos os sinais são positivos.

| Fonte | Módulo (N/C) | $E_x$ (N/C) | $E_y$ (N/C) | Origem |
|---|---:|---:|---:|---|
| A | $5,76\times10^7$ | $+5,1519\times10^7$ | $-2,5760\times10^7$ | [7] |
| B | $1,152\times10^8$ | 0 | $+1,152\times10^8$ | [8] |
| C | $3,456\times10^7$ | $+3,09114\times10^7$ | $+1,54557\times10^7$ | [9] |
| D | $3,456\times10^7$ | $+3,09114\times10^7$ | $+1,54557\times10^7$ | [9] |
| E | $1,152\times10^8$ | 0 | $-1,152\times10^8$ | [8] |
| F | $5,76\times10^7$ | $-5,1519\times10^7$ | $+2,5760\times10^7$ | [7] |
| Soma | — | $+6,18228\times10^7$ | $+3,09114\times10^7$ | [10] |

O módulo da soma confirma-se por Pitágoras: $\sqrt{E_x^2+E_y^2}=6,912\times10^7\ \mathrm{N/C}$. A força tem a orientação contrária e $\sqrt{F_x^2+F_y^2}=34,56\ \mathrm N$, confirmando [11].

### 8.3 Unidades, sinais e coerência

| Expressão | Verificação dimensional |
|---|---|
| $kq/r$ | $(\mathrm{N\,m^2/C^2})(\mathrm C)/\mathrm m=\mathrm{N\,m/C}=\mathrm V$ |
| $k|q|/r^2$ | $(\mathrm{N\,m^2/C^2})(\mathrm C)/\mathrm{m^2}=\mathrm{N/C}$ |
| $q_0\vec E$ | $\mathrm C\,(\mathrm{N/C})=\mathrm N$ |

- O par A–F e o par B–E têm campos nulos no centro, mas potenciais não nulos.
- O par C–D tem potencial nulo no centro, mas campo não nulo: os campos têm o mesmo sentido.
- O campo total tem componentes positivas, em conformidade com o esquema.
- A carga de prova negativa é atraída pela carga positiva D e repelida pela carga negativa C: a força resultante destes dois efeitos aponta para baixo e esquerda. Os restantes pares anulam-se em P.
- As cargas são muito elevadas para uma montagem de poucos centímetros; os valores calculados são os do modelo ideal de cargas pontuais fixas, no vácuo. Não se infere estabilidade mecânica das fontes nem se introduzem efeitos de descarga no modelo.

## 9. Resumo para o exame

| Questão | O que recordar |
|---|---|
| Matéria? | «potencial elétrico», «campo elétrico», «força elétrica» → eletrostática de cargas pontuais |
| Fórmulas? | Formulário p. 1: $V=kq/r$ (escalar), $|\vec E|=k|q|/r^2$ (módulo), $\vec F=q\vec E$ (vetor) |
| Hipóteses? | Cargas fixas, vácuo, origem em P, potencial zero no infinito, sem autocampo da carga de prova |
| a) | $V(P)=+3,40\times10^5$ V |
| b) | $|\vec E|=6,91\times10^7$ N/C; diagonal, 26,6° acima de +x, sentido superior direito |
| c) | $|\vec F|=34,6$ N; diagonal, 26,6° abaixo de −x, sentido inferior esquerdo |
| O que memorizar? | Identificar distâncias antes das fórmulas; somar potenciais com sinais e campos como vetores; aproveitar simetrias; carga negativa inverte a força, não o campo externo |

**Sequência de exame:** geometria [1–2] → potenciais [3–6] → campos [7–10] → força [11].

**Referências consultadas:** Formulário.pdf (p. 1); 2_3_aulas_cargas_campos_potencial.pdf (pp. 7, 8, 14 e 15). Paginação física dos PDFs. Não se utilizaram outras fontes para as fórmulas físicas.
