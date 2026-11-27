![alt text](image-50.png)
![alt text](image-49.png)

O esquema apresenta o fio, a sua secção transversal e os eletrões livres. A direção da corrente é escolhida apenas para ilustrar: o enunciado não fixa um referencial. Os eletrões têm carga negativa e a sua deriva é contrária à corrente convencional. O que se procura é o módulo da velocidade média de deriva, não a velocidade do movimento microscópico aleatório dos eletrões.

## 2. Fundamentação exclusivamente a partir do enunciado

> O número de eletrões livres por metro cúbico existente num fio de cobre é aproximadamente igual a $5,8\times10^{28}$. Se existir uma corrente de 1,0 A num fio de cobre de diâmetro igual a 1,0 mm qual o valor da velocidade média dos eletrões livres ao longo do fio?

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «número de eletrões livres por metro cúbico […] aproximadamente igual a 5,8×10²⁸» | ✅ (1) $n=5,8\times10^{28}\ \mathrm{m^{-3}}$, densidade numérica de portadores | Permite contar os eletrões que atravessam a secção do fio num intervalo de tempo. Não é a carga total nem o número total de eletrões do fio. |
| «uma corrente de 1,0 A» | ✅ (2) $I=1,0\ \mathrm A$ | Justifica a definição de corrente média $I=\Delta Q/\Delta t$ do formulário. |
| «fio de cobre de diâmetro igual a 1,0 mm» | ✅ (3) $d=1,0\ \mathrm{mm}$ | Permite calcular a área transversal por geometria circular. |
| «velocidade média dos eletrões livres ao longo do fio» | 🟧 [3] $v_d$ — a calcular | Justifica relacionar a carga que atravessa a secção com o volume varrido pelos portadores durante $\Delta t$. |

**Constante física adicional (C1):** o formulário, p. 2, indica $q_{\text{elementar}}=1,60217653\times10^{-19}\ \mathrm C$. Usaremos $e=q_{\text{elementar}}>0$ como módulo da carga, e $q_e=-e$ para a carga de um eletrão. Esta constante não é um dado explícito do enunciado.

**Sebenta consultada:** `Aula 4_5.pdf`, p. 1, diapositivo 3 (intensidade de corrente elétrica) e diapositivo 4 (modelo microscópico e velocidade de deriva). O diapositivo 4 deduz $I=nq_{\text{elementar}}Av_d$. Vamos reproduzir essa dedução a partir das expressões do formulário, sem introduzir uma fórmula física independente.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fio cilíndrico com secção circular uniforme | É fornecido um único diâmetro de um fio | Aplicar a geometria da secção e considerar uma área constante |
| (Y) | Densidade de eletrões livres aproximadamente uniforme, com deriva média ao longo do fio | O enunciado fornece um único valor de densidade e pede uma velocidade média | Contar portadores no volume atravessado e usar uma velocidade média representativa |
| (Z) | Corrente constante durante o intervalo considerado, ou valores médios representativos | O problema fornece um único valor de intensidade; não refere variação temporal | Usar a definição de corrente média e cancelar o intervalo de tempo |
| (W) | Eletrões livres são os portadores móveis do metal | São expressamente identificados pelo enunciado | Usar o módulo da carga elementar e interpretar o sentido da deriva |

Não é necessário conhecer o comprimento total, a tensão, a resistividade nem a temperatura do fio. A velocidade pedida é a velocidade média de deriva; os movimentos microscópicos individuais podem ser muito mais rápidos e ter direções diferentes. O modelo descreve o transporte líquido de carga.

## 4. Fórmulas do formulário, unidades e incógnitas

### F1 — Intensidade de corrente elétrica

**Formulário.pdf, p. 1:**

$$
I=\frac{\Delta Q}{\Delta t}
$$

O formulário também apresenta $i=dq/dt$ para a corrente instantânea. Escolhemos a primeira expressão porque o exercício fornece a intensidade e pede uma velocidade média.

Justificação: ✅ (1), ✅ (2) e a expressão «velocidade média dos eletrões livres». Hipóteses (Y), (Z), (W). $\Delta Q$ representa aqui o módulo da carga transportada.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I$ | Intensidade média de corrente | A = C/s |
| $\Delta Q$ | Módulo da carga que atravessa a secção | C |
| $\Delta t$ | Intervalo de tempo | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I$ | A | A | 1,0 — ✅ (2) |
| $\Delta Q$ | C | C | A calcular simbolicamente na dedução |
| $\Delta t$ | s | s | Intervalo positivo arbitrário; cancela-se |

### F2 — Definição de velocidade

**Formulário.pdf, p. 1:**

$$
v=\frac{dx}{dt}
$$

No modelo de deriva média uniforme, a integração em um intervalo $\Delta t$ dá, em módulo, $\Delta x=v_d\Delta t$. Mais geralmente, esta igualdade é a definição da velocidade média de deriva ao longo da direção de transporte. Justificação: o enunciado pede a velocidade média ao longo do fio; hipóteses (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $v$, $v_d$ | Velocidade e módulo da velocidade média de deriva | m/s |
| $dx$, $\Delta x$ | Deslocamento infinitesimal e distância de deriva | m |
| $dt$, $\Delta t$ | Intervalo infinitesimal e intervalo de tempo | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $v_d$ | m/s | m/s | A calcular 🟧 [3] |
| $\Delta x$ | m | m | A determinar simbolicamente |
| $\Delta t$ | s | s | Arbitrário, positivo; cancela-se |

### G1 — Geometria da secção circular (não é uma fórmula física adicional)

$$
r=\frac d2,\qquad A=\pi r^2=\frac{\pi d^2}{4}
$$

Justificação: ✅ (3) indica o diâmetro; hipótese (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $A$ | Área da secção transversal | m² |
| $r$ | Raio do fio | m |
| $d$ | Diâmetro do fio | m |
| $\pi$ | Constante matemática | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $A$ | m² | m² | A calcular 🟧 [2] |
| $r$ | m | m | A calcular dentro de [2] |
| $d$ | m | m | A converter 🟧 [1], de ✅ (3) |
| $\pi$ | 1 | 1 | Constante matemática |

### D1 — Dedução do modelo microscópico, a partir de F1 e F2

Considere uma secção transversal de área $A$. Em um intervalo de tempo $\Delta t>0$, a distância de deriva é $\Delta x=v_d\Delta t$ (F2). O volume correspondente é $\mathcal V=A\Delta x$ (geometria do cilindro).

Por definição da densidade numérica, o número líquido de portadores que atravessa essa secção no modelo é $N=n\mathcal V=nA\Delta x$. Como cada eletrão transporta uma carga de módulo $e$, a carga transportada em módulo é:

$$
\Delta Q=Ne=nA\Delta x\,e=n e A v_d\Delta t.
$$

Substituindo na expressão original F1:

$$
I=\frac{\Delta Q}{\Delta t}
=\frac{n e A v_d\Delta t}{\Delta t}
=n e A v_d.
$$

Logo, como $n$, $e$ e $A$ são positivos:

$$
\boxed{v_d=\frac{I}{n e A}}
$$

É a mesma relação microscópica apresentada em `Aula 4_5.pdf`, p. 1, diapositivo 4, deduzida aqui das definições do formulário (p. 1). Não é necessário memorizar uma fórmula adicional se souber reconstruir esta relação. Justificação: ✅ (1), ✅ (2), ✅ (3), constante (C1) e hipóteses (X), (Y), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I$ | Intensidade de corrente | A |
| $n$ | Densidade numérica de eletrões livres | m⁻³ |
| $e$ | Módulo da carga elementar | C |
| $A$ | Área da secção transversal | m² |
| $v_d$ | Módulo da velocidade de deriva | m/s |
| $\Delta t$ | Intervalo de tempo | s |
| $\Delta x$ | Distância de deriva | m |
| $\mathcal V$ | Volume varrido | m³ |
| $N$ | Número de portadores | 1 |
| $\Delta Q$ | Módulo de carga transportada | C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I$ | A | A | 1,0 — ✅ (2) |
| $n$ | m⁻³ | m⁻³ | $5,8\times10^{28}$ — ✅ (1) |
| $e$ | C | C | $1,60217653\times10^{-19}$ — (C1) |
| $A$ | m² | m² | A calcular 🟧 [2] |
| $v_d$ | m/s | m/s | A calcular 🟧 [3] |
| $\Delta t$ | s | s | Arbitrário positivo, cancelado na dedução |
| $\Delta x$ | m | m | Expressão simbólica $v_d\Delta t$ |
| $\mathcal V$ | m³ | m³ | Expressão simbólica $A\Delta x$ |
| $N$ | 1 | 1 | Expressão simbólica $n\mathcal V$ |
| $\Delta Q$ | C | C | Expressão simbólica $Ne$ |

## 5. Tabelas por objeto e conversões

Os valores derivados permanecem «a calcular» até aos passos da secção 6.

### Fio de cobre

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Diâmetro | $d$ | 1,0 mm — ✅ (3) | Multiplicar por $10^{-3}$ m/mm | A calcular [1] |
| Raio | $r$ | Dependente de ✅ (3) | Dividir diâmetro convertido por 2 | A calcular em [2] |
| Área transversal | $A$ | Hipótese (X) e ✅ (3) | $\pi r^2$ | A calcular [2] |
| Corrente | $I$ | 1,0 A — ✅ (2) | Já em SI | 1,0 A |

### Eletrões livres

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Densidade numérica | $n$ | $5,8\times10^{28}$ m⁻³ — ✅ (1) | Já em SI | $5,8\times10^{28}$ m⁻³ |
| Módulo da carga elementar | $e$ | Formulário p. 2 — (C1) | Já em SI | $1,60217653\times10^{-19}$ C |
| Carga de um eletrão | $q_e$ | Portador negativo — (W), (C1) | Atribuir sinal negativo ao módulo | $-1,60217653\times10^{-19}$ C |
| Velocidade de deriva | $v_d$ | Incógnita | Aplicar D1 após [2] | A calcular [3] |

## 6. Resolução passo a passo

### 🟧 [1] Converter o diâmetro em metros

**Objetivo:** preparar o valor para calcular uma área em m².

**Relação de conversão:** $1\ \mathrm{mm}=10^{-3}\ \mathrm m$ (prefixo SI mili).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $d$ original | m | mm | 1,0 — ✅ (3) |
| $d$ convertido | m | m | A calcular [1] |

**Substituição e cálculo:**

$$
d=1,0\ \mathrm{mm}\times\frac{10^{-3}\ \mathrm m}{1\ \mathrm{mm}}=1,0\times10^{-3}\ \mathrm m.
$$

**Resultado [1]:** $\boxed{d=1,0\times10^{-3}\ \mathrm m}$.

**Próximo passo:** obter a área da secção transversal. Atenção: o valor dado é o diâmetro, não o raio.

### 🟧 [2] Calcular a área da secção transversal

**Objetivo:** determinar a superfície perpendicular à corrente através da qual os eletrões se deslocam.

**Relação geométrica G1:**

$$
r=\frac d2,\qquad A=\pi r^2=\frac{\pi d^2}{4}.
$$

Justificação: ✅ (3), hipótese (X). Não utilizamos a área lateral do cilindro.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $d$ | m | m | $1,0\times10^{-3}$ — [1] |
| $r$ | m | m | A calcular neste passo |
| $A$ | m² | m² | A calcular [2] |
| $\pi$ | 1 | 1 | Constante matemática |

**Substituição e cálculos:**

$$
r=\frac{1,0\times10^{-3}\ \mathrm m}{2}=5,0\times10^{-4}\ \mathrm m.
$$

$$
\begin{aligned}
A&=\pi(5,0\times10^{-4}\ \mathrm m)^2\\
 &=\pi\times25\times10^{-8}\ \mathrm{m^2}\\
 &=\pi\times2,5\times10^{-7}\ \mathrm{m^2}\\
 &=7,85398163397448\times10^{-7}\ \mathrm{m^2}.
\end{aligned}
$$

**Resultado [2]:** $\boxed{A\approx7,85398\times10^{-7}\ \mathrm{m^2}}$.

Mantemos a expressão exata em função de $\pi$ nos cálculos intermédios. A área é pequena porque o fio é fino. Não se deve converter uma unidade de área pelo mesmo fator que uma unidade de comprimento: o fator fica elevado ao quadrado.

**Próximo passo:** combinar área, intensidade de corrente e densidade de eletrões livres.

### 🟧 [3] Determinar a velocidade média de deriva

**Objetivo:** calcular o módulo da velocidade média dos eletrões livres ao longo do fio.

**Fórmulas originais F1 e F2 — Formulário.pdf, p. 1:**

$$
I=\frac{\Delta Q}{\Delta t},\qquad v=\frac{dx}{dt}.
$$

Aplicamos a relação D1 já deduzida na secção 4, também apresentada na sebenta, p. 1, diapositivo 4:

$$
I=n e A v_d \quad\Longrightarrow\quad v_d=\frac{I}{n e A}.
$$

Justificação: ✅ (1), ✅ (2), ✅ (3), (C1) e hipóteses (X), (Y), (Z), (W).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $v_d$ | m/s | m/s | A calcular [3] |
| $I$ | A | A | 1,0 — ✅ (2) |
| $n$ | m⁻³ | m⁻³ | $5,8\times10^{28}$ — ✅ (1) |
| $e$ | C | C | $1,60217653\times10^{-19}$ — (C1) |
| $A$ | m² | m² | $\pi(5,0\times10^{-4})^2$ — [2] |
| $\Delta Q$ | C | C | $neAv_d\Delta t$ — D1 |
| $\Delta t$ | s | s | Arbitrário positivo, cancelado — D1 |
| $\Delta x$ | m | m | $v_d\Delta t$ — D1 |
| $\mathcal V$ | m³ | m³ | $A\Delta x$ — D1 |
| $N$ | 1 | 1 | $n\mathcal V$ — D1 |

**Substituição:**

$$
v_d=\frac{1,0\ \mathrm A}{(5,8\times10^{28}\ \mathrm{m^{-3}})(1,60217653\times10^{-19}\ \mathrm C)(\pi(5,0\times10^{-4})^2\ \mathrm{m^2})}.
$$

**Cálculos:**

$$
\begin{aligned}
neA&=(5,8\times1,60217653\times2,5\pi)\times10^{28-19-7}\ \mathrm{C/m}\\
&\approx7298,41\ \mathrm{C/m}.
\end{aligned}
$$

$$
v_d\approx\frac{1,0\ \mathrm{C/s}}{7298,41\ \mathrm{C/m}}\approx1,37016149798\times10^{-4}\ \mathrm{m/s}.
$$

**Resultado [3]:**

$$
\boxed{v_d\approx1,37\times10^{-4}\ \mathrm{m/s}}
$$

**Sentido físico:** a velocidade média de deriva dos eletrões aponta em sentido oposto à corrente convencional porque os eletrões possuem carga negativa. A orientação absoluta não pode ser determinada sem conhecer o sentido da corrente no espaço. A seta no esboço é ilustrativa.

**Resposta final do exercício:** $v_d\approx1,37\times10^{-4}\ \mathrm{m/s}$, aproximadamente $0,137\ \mathrm{mm/s}$. Coincide com a resposta impressa do professor. Com dois algarismos significativos, correspondentes aos dados, também se pode escrever $1,4\times10^{-4}\ \mathrm{m/s}$. Foi conservada uma terceira casa significativa para permitir a comparação.

## 7. Verificação e interpretação

### 7.1. Unidades

$$
[v_d]=\frac{\mathrm{C/s}}{\mathrm{m^{-3}}\cdot\mathrm C\cdot\mathrm{m^2}}=\frac{\mathrm{C/s}}{\mathrm{C/m}}=\mathrm{m/s}.
$$

A unidade está correta. O denominador representa carga móvel em módulo por unidade de comprimento, e a corrente representa carga por unidade de tempo.

### 7.2. Verificação por contagem de eletrões

Escolhemos agora, apenas para conferir a resposta, $\Delta t=1\ \mathrm s$. Pela definição de corrente F1 (p. 1 do formulário):

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $I$ | A | 1,0 — ✅ (2) |
| $\Delta t$ | s | 1 — escolha conveniente de verificação |
| $\Delta Q$ | C | A calcular para verificação |

$$
\Delta Q=I\Delta t=(1,0\ \mathrm A)(1\ \mathrm s)=1,0\ \mathrm C.
$$

Pela contagem de cargas D1 (constante (C1)), $N=\Delta Q/e$:

$$
N=\frac{1,0\ \mathrm C}{1,60217653\times10^{-19}\ \mathrm C}\approx6,2415\times10^{18}.
$$

Este número de eletrões atravessa a secção por segundo em termos de transporte líquido. Da geometria e definição de densidade, $N=nA\Delta x$, com $n$ de ✅ (1) e $A$ de [2]. Logo:

$$
\Delta x=\frac{6,2415\times10^{18}}{(5,8\times10^{28}\ \mathrm{m^{-3}})(7,85398163397448\times10^{-7}\ \mathrm{m^2})}\approx1,37016\times10^{-4}\ \mathrm m.
$$

Pela velocidade média deduzida de F2, $v_d=\Delta x/\Delta t$:

$$
v_d\approx\frac{1,37016\times10^{-4}\ \mathrm m}{1\ \mathrm s}=1,37016\times10^{-4}\ \mathrm{m/s}.
$$

Confirma [3]. Não se trata de uma medição independente, mas de uma verificação por contagem que reordena a cadeia de cálculo.

### 7.3. Interpretação física

- Uma corrente de 1 A não significa que cada eletrão viaje rapidamente: existem muitos portadores em cada unidade de volume.
- A deriva média é lenta; não se deve confundir esta velocidade com a propagação do sinal elétrico no circuito.
- Para a mesma corrente e densidade de portadores, uma secção transversal maior implica uma velocidade de deriva menor, como se conclui de D1.
- O sentido convencional da corrente é contrário à deriva dos eletrões, independentemente da escolha de esquerda ou direita no esquema.

## 8. Resumo para o exame

| Questão | Resposta |
|---|---|
| Matéria? | «Eletrões livres por metro cúbico» e «corrente» → modelo microscópico da intensidade de corrente, velocidade de deriva. |
| Fórmulas? | $I=\Delta Q/\Delta t$ e $v=dx/dt$, formulário p. 1; deduzir $I=neAv_d$; área circular por geometria. |
| Hipóteses? | (X) secção uniforme, (Y) densidade uniforme, (Z) corrente representativa constante, (W) eletrões como portadores móveis. |
| Resposta? | $v_d\approx1,37\times10^{-4}\ \mathrm{m/s}$, em sentido contrário à corrente convencional. |
| O que memorizar? | Converter mm em m antes de elevar ao quadrado; usar raio igual a metade do diâmetro; distinguir densidade numérica de carga; usar o módulo da carga elementar para calcular intensidades; distinguir velocidade de deriva de propagação do sinal. |

**Fontes utilizadas:** `Formulário.pdf`, páginas 1 e 2; `Aula 4_5.pdf`, página 1, diapositivos 3 e 4. Enunciado e resposta do professor fornecidos na imagem do exercício. As relações geométricas, as conversões SI e a álgebra são explicitadas separadamente.

## 9. Pré-visualização no VS Code

Manter este Markdown e `Esquema_Exercicio_01_Circuitos.png` na mesma pasta. Abrir o Markdown e usar `Ctrl + Shift + V`. O ficheiro JPEG é uma alternativa de visualização do esquema. As equações estão delimitadas por `$...$` e `$$...$$`.
