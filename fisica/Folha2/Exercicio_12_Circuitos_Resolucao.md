![alt text](image-27.png)
![alt text](image-26.png)

**Física Aplicada — Temática 2: capacitância e dielétricos.**

## 1. Esboço visual: o que tenho, onde e o que procuro?

O desenho apresenta um corte lateral da tecla em dois estados. A armadura superior acompanha a tecla; a inferior mantém-se fixa. O material isolante flexível ocupa o espaço entre ambas. Ao pressionar a tecla, a separação diminui. O desenho não está à escala e a orientação vertical é meramente ilustrativa.

Não há informação sobre a tensão, a carga elétrica das armaduras ou a intensidade do campo elétrico: não se atribuem valores nem sentidos a essas grandezas. A capacidade elétrica é uma propriedade da geometria e do material e pode ser determinada sem esses dados.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «pequena placa metálica (área igual a 100,0 mm²)» | ✅ (1) Área de uma armadura, $A=100,0\ \mathrm{mm^2}$ | É a área de sobreposição das placas no modelo ideal; entra na expressão da capacidade. |
| «uma das armaduras de um condensador plano. A outra placa é fixa» | Duas placas condutoras; uma móvel e outra fixa | A geometria plana justifica $C=\varepsilon A/d$. |
| «o isolador entre ambas é dum material flexível cuja constante dielétrica é igual a 3,0» | ✅ (2) Permissividade relativa $\varepsilon_r=3,0$, sem unidade | Permite determinar a permissividade absoluta pela relação $\varepsilon_r=\varepsilon/\varepsilon_0$. |
| «Pressionar uma tecla faz com que a separação das placas do condensador diminua» | ✅ (3) $d_f<d_i$ (relação qualitativa) | Mantendo área e permissividade constantes, $C$ aumenta quando $d$ diminui. |
| «a separação inicial entre as armaduras for de 5,0 mm» | ✅ (4) $d_i=5,0\ \mathrm{mm}$ | Permite obter a capacidade inicial com a geometria inicial. |
| «uma variação na capacidade igual a 20,0 pF» | ✅ (5) $\lvert\Delta C\rvert=20,0\ \mathrm{pF}$ | Pelo sentido da variação indicado em (3), deduz-se $\Delta C=C_f-C_i>0$; obter $C_f$ depois de calcular $C_i$. |
| «qual a variação correspondente na distância entre as placas?» | 🟧 [8] $\Delta d=d_f-d_i$ e $\lvert\Delta d\rvert$, a calcular | Determinar primeiro $d_f$ a partir de $C_f$, depois comparar com $d_i$. |

### 2.1. Constante física (não é um dado direto do enunciado)

**(K1)** — Formulário.pdf, página 2, secção «Constantes Físicas»:

$$\varepsilon_0=8,85\times10^{-12}\ \mathrm{C^2\,N^{-1}\,m^{-2}}=8,85\times10^{-12}\ \mathrm{F/m}.$$

A permissividade elétrica do vácuo é a referência para obter a permissividade do isolador. A equivalência de unidades decorre de $1\ \mathrm F=1\ \mathrm C/\mathrm V$ e $1\ \mathrm V=1\ \mathrm{J/C}$, com $1\ \mathrm J=1\ \mathrm{N\,m}$.

### 2.2. Conceitos na sebenta

- **Aula 4_5.pdf, página 4, diapositivo 14:** o condensador armazena carga e energia elétrica; a unidade SI da capacidade é o farad (F).
- **Página 4, diapositivo 15:** um condensador de placas paralelas contém duas placas condutoras separadas por um dielétrico (isolador); desprezando os efeitos nas bordas, o campo interior é uniforme.
- **Página 4, diapositivo 16:** a capacidade depende da forma e do material do condensador, e é apresentada a expressão $C=\varepsilon A/d$.

O valor de $\varepsilon_0$ utilizado nas contas será o do formulário (8,85), e não o valor com mais algarismos apresentado no diapositivo 16 (8,8542), para manter a consistência com o material de exame.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Armaduras planas, paralelas, com área de sobreposição constante e igual a $A$ | O enunciado identifica um condensador plano e descreve apenas a alteração da separação | Usar a expressão de capacidade nos dois estados |
| (Y) | Dielétrico homogéneo que preenche totalmente o espaço entre placas, com $\varepsilon_r$ constante durante a compressão | É fornecida uma única constante dielétrica para o material flexível | Usar a mesma permissividade inicial e final |
| (Z) | Efeitos de borda e capacidades parasitas desprezáveis ou sem alteração relevante | Modelo de condensador ideal da sebenta, diapositivos 15–16 | Relacionar a variação medida unicamente com a alteração da distância |
| (W) | A indicação de 20,0 pF corresponde à variação, não à capacidade final | O enunciado utiliza a expressão «uma variação na capacidade» | Obter $C_f$ adicionando a variação a $C_i$ |

**Limitação:** a geometria real de uma tecla, a deformação do dielétrico e as capacidades do circuito eletrónico não são especificadas. Em especial, a separação inicial não é necessariamente muito pequena face às dimensões laterais da placa (por exemplo, uma placa quadrada de 100 mm² teria lado de 10 mm). Os efeitos de borda podem ser relevantes num dispositivo real. O resultado é condicionado ao modelo ideal (X)–(Z), não uma previsão experimental exata.

## 4. Fórmulas do formulário, símbolos e unidades

### 4.1. Fórmula F1 — Permissividade relativa

**Expressão original, Formulário.pdf, página 1:**

$$\boxed{\varepsilon_r=\frac{\varepsilon}{\varepsilon_0}}$$

**Justificação:** o excerto ✅ (2) fornece a constante dielétrica do isolador; (K1) dá a permissividade do vácuo. Pela hipótese (Y), a permissividade calculada é a mesma nos dois estados.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\varepsilon_r$ | Permissividade relativa (constante dielétrica) | 1 (adimensional) |
| $\varepsilon$ | Permissividade absoluta do isolador | F/m |
| $\varepsilon_0$ | Permissividade do vácuo | F/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\varepsilon_r$ | 1 | 1 | 3,0 ✅ (2) |
| $\varepsilon_0$ | F/m | F/m | $8,85\times10^{-12}$ (K1), formulário p. 2 |
| $\varepsilon$ | F/m | F/m | 🟧 [4] A calcular |

### 4.2. Fórmula F2 — Capacidade do condensador plano

**Expressão original, Formulário.pdf, página 1:**

$$\boxed{C=\varepsilon\frac{A}{d}}$$

**Justificação:** o enunciado identifica um condensador plano, fornece a área ✅ (1), a constante dielétrica ✅ (2) e a separação inicial ✅ (4). A separação muda quando se pressiona a tecla ✅ (3). Hipóteses (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $C$ | Capacidade elétrica | F |
| $\varepsilon$ | Permissividade do material entre as placas | F/m |
| $A$ | Área comum das armaduras | m² |
| $d$ | Distância perpendicular entre armaduras | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\varepsilon$ | F/m | F/m | 🟧 [4] A calcular por F1 |
| $A$ | m² | m² | 100,0 mm² ✅ (1), converter [1] |
| $d_i$ | m | m | 5,0 mm ✅ (4), converter [2] |
| $d_f$ | m | m | 🟧 [7] A calcular |
| $C_i$ | F | F | 🟧 [5] A calcular |
| $C_f$ | F | F | 🟧 [6] A calcular |

O índice $i$ significa estado inicial (tecla em repouso) e $f$ significa estado final (tecla pressionada). Nesta fórmula, $C$ designa capacidade, não carga; a unidade de capacidade é F, não C (coulomb).

### 4.3. Relações matemáticas de variação (não são novas fórmulas físicas)

$$\Delta C=C_f-C_i,\qquad \Delta d=d_f-d_i,\qquad \lvert\Delta d\rvert=\lvert d_f-d_i\rvert.$$

Como $d_f<d_i$ por ✅ (3), de F2 e (X)–(Y) deduz-se $C_f>C_i$. Assim, $\Delta C=+20,0\ \mathrm{pF}$ (✅ (5), hipótese (W)). A variação da distância é negativa, mas o módulo da diminuição é positivo.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\Delta C,C_i,C_f$ | Variação e capacidades inicial e final | F |
| $\Delta d,d_i,d_f,\lvert\Delta d\rvert$ | Variação, separações e módulo da variação | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\Delta C$ | F | F | +20,0 pF, ✅ (3), (5); converter [3] |
| $C_i$ | F | F | 🟧 [5] A calcular |
| $C_f$ | F | F | 🟧 [6] A calcular |
| $d_i$ | m | m | 5,0 mm ✅ (4), converter [2] |
| $d_f$ | m | m | 🟧 [7] A calcular |
| $\Delta d,\lvert\Delta d\rvert$ | m | m e mm | 🟧 [8] A calcular |

## 5. Organização dos dados e incógnitas por objeto

### 5.1. Armaduras metálicas

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Área de cada armadura | $A$ | 100,0 mm² ✅ (1) | Converter mm² em m² [1] | A calcular |
| Separação em repouso | $d_i$ | 5,0 mm ✅ (4) | Converter mm em m [2] | A calcular |
| Separação após pressão | $d_f$ | Não dada | Isolar $d$ em F2 [7] | A calcular |
| Variação da separação | $\Delta d$ | Diminui ✅ (3) | Final menos inicial [8] | A calcular |

### 5.2. Material isolante

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Permissividade relativa | $\varepsilon_r$ | 3,0 ✅ (2) | Nenhuma | 3,0 (adimensional) |
| Permissividade de referência | $\varepsilon_0$ | (K1), formulário p. 2 | Nenhuma (F/m equivalente à unidade impressa) | $8,85\times10^{-12}$ F/m |
| Permissividade absoluta | $\varepsilon$ | (Y) | Aplicar F1 [4] | A calcular |

### 5.3. Condensador e circuito de deteção

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade inicial | $C_i$ | Não dada | Aplicar F2 [5] | A calcular |
| Alteração medida | $\Delta C$ | 20,0 pF ✅ (5); positiva por ✅ (3) e F2 | Converter pF em F [3] | A calcular |
| Capacidade final | $C_f$ | Não dada | Somar a variação à capacidade inicial [6] | A calcular |
| Tensão e carga | $V,Q$ | Não dadas | Não necessárias para F2 | Indeterminadas |

**Ordem de cálculo:** [1] área → [2] separação inicial → [3] variação da capacidade → [4] permissividade → [5] capacidade inicial → [6] capacidade final → [7] separação final → [8] variação da separação (resposta).

## 6. Resolução passo a passo

### 🟧 [1] Converter a área para m²

**Objetivo:** utilizar a área em SI na expressão F2.

**Relação de conversão (não é fórmula física):**

$$1\ \mathrm{mm}=10^{-3}\ \mathrm m\quad\Longrightarrow\quad 1\ \mathrm{mm^2}=(10^{-3}\ \mathrm m)^2=10^{-6}\ \mathrm{m^2}.$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $A$ original | mm² | 100,0 ✅ (1) |
| $A$ convertido | m² | A calcular [1] |

**Substituição e cálculo:**

$$A=100,0\times10^{-6}\ \mathrm{m^2}=1,000\times10^{-4}\ \mathrm{m^2}.$$

**Resultado [1]:** $\boxed{A=1,000\times10^{-4}\ \mathrm{m^2}}$.

A conversão é elevada ao quadrado porque se trata de uma área, não de um comprimento. Usaremos [1] nos passos [5] e [7].

### 🟧 [2] Converter a distância inicial para metros

**Objetivo:** obter a distância inicial em SI.

**Relação de conversão:** $1\ \mathrm{mm}=10^{-3}\ \mathrm m$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $d_i$ original | mm | 5,0 ✅ (4) |
| $d_i$ convertido | m | A calcular [2] |

**Substituição e cálculo:**

$$d_i=5,0\times10^{-3}\ \mathrm m.$$

**Resultado [2]:** $\boxed{d_i=0,0050\ \mathrm m}$.

Utilizaremos [2] para calcular a capacidade inicial e a variação final da distância.

### 🟧 [3] Converter a variação de capacidade para farad

**Objetivo:** obter a variação em SI, mantendo o seu sinal.

**Relação de conversão:** $1\ \mathrm{pF}=10^{-12}\ \mathrm F$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\lvert\Delta C\rvert$ | pF | 20,0 ✅ (5) |
| $\Delta C$ | pF | +20,0; deduzido de ✅ (3) por F2, hipóteses (X), (Y), (W) |
| $\Delta C$ convertido | F | A calcular [3] |

**Substituição e cálculo:**

$$\Delta C=+20,0\times10^{-12}\ \mathrm F=+2,00\times10^{-11}\ \mathrm F.$$

**Resultado [3]:** $\boxed{\Delta C=+2,00\times10^{-11}\ \mathrm F}$.

A variação será adicionada à capacidade inicial, não confundida com a capacidade final.

### 🟧 [4] Calcular a permissividade absoluta do dielétrico

**Objetivo:** determinar a propriedade do isolador que entra na expressão da capacidade.

**Fórmula original F1 — Formulário.pdf, p. 1:**

$$\varepsilon_r=\frac{\varepsilon}{\varepsilon_0}.$$

Multiplicando os dois membros por $\varepsilon_0$:

$$\varepsilon=\varepsilon_r\varepsilon_0.$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\varepsilon$ | F/m | A calcular [4] |
| $\varepsilon_r$ | 1 | 3,0 ✅ (2) |
| $\varepsilon_0$ | F/m | $8,85\times10^{-12}$ (K1), formulário p. 2 |

**Substituição:**

$$\varepsilon=3,0\,(8,85\times10^{-12}\ \mathrm{F/m}).$$

**Cálculo:**

$$\varepsilon=26,55\times10^{-12}\ \mathrm{F/m}=2,655\times10^{-11}\ \mathrm{F/m}.$$

**Resultado [4]:** $\boxed{\varepsilon=2,655\times10^{-11}\ \mathrm{F/m}}$ (valor de trabalho não arredondado).

O isolador possui uma permissividade três vezes superior à do vácuo. Pela hipótese (Y), utilizaremos o mesmo valor no estado inicial e final.

### 🟧 [5] Calcular a capacidade inicial do condensador

**Objetivo:** conhecer a capacidade antes de pressionar a tecla.

**Fórmula original F2 — Formulário.pdf, p. 1:**

$$C=\varepsilon\frac{A}{d}.$$

Aplicação ao estado inicial, com (X), (Y), (Z):

$$C_i=\varepsilon\frac{A}{d_i}.$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $C_i$ | F | A calcular [5] |
| $\varepsilon$ | F/m | $2,655\times10^{-11}$ [4] |
| $A$ | m² | $1,000\times10^{-4}$ [1] |
| $d_i$ | m | $5,0\times10^{-3}$ [2] |

**Substituição:**

$$C_i=\frac{(2,655\times10^{-11}\ \mathrm{F/m})(1,000\times10^{-4}\ \mathrm{m^2})}{5,0\times10^{-3}\ \mathrm m}.$$

**Cálculo:**

$$\begin{aligned}C_i&=\frac{2,655}{5,0}\times10^{-11-4-(-3)}\ \mathrm F\\&=0,531\times10^{-12}\ \mathrm F\\&=5,31\times10^{-13}\ \mathrm F.\end{aligned}$$

Como $1\ \mathrm{pF}=10^{-12}\ \mathrm F$, obtemos:

**Resultado [5]:** $\boxed{C_i=5,31\times10^{-13}\ \mathrm F=0,531\ \mathrm{pF}}$.

Esta é a capacidade inicial, não a alteração de capacidade fornecida pelo enunciado. Usaremos [5] no próximo passo.

### 🟧 [6] Calcular a capacidade após pressionar a tecla

**Objetivo:** determinar $C_f$ utilizando a variação medida pelo circuito.

**Relação matemática de variação:**

$$\Delta C=C_f-C_i\quad\Longleftrightarrow\quad C_f=C_i+\Delta C.$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $C_f$ | F | A calcular [6] |
| $C_i$ | F | $5,31\times10^{-13}$ [5] |
| $\Delta C$ | F | $+2,00\times10^{-11}$ [3] |

**Substituição:**

$$C_f=5,31\times10^{-13}\ \mathrm F+20,0\times10^{-12}\ \mathrm F.$$

**Cálculo:**

$$C_f=(0,531+20,0)\times10^{-12}\ \mathrm F=20,531\times10^{-12}\ \mathrm F.$$

**Resultado [6]:** $\boxed{C_f=2,0531\times10^{-11}\ \mathrm F=20,531\ \mathrm{pF}}$ (precisão de trabalho).

A capacidade aumentou, o que é coerente com a redução da distância. Este valor permitirá calcular a nova separação.

### 🟧 [7] Calcular a distância final entre as placas

**Objetivo:** determinar a nova distância, que ainda não é a resposta pedida.

**Fórmula original F2 — Formulário.pdf, p. 1:**

$$C=\varepsilon\frac{A}{d}.$$

Para o estado final, com (X), (Y), (Z):

$$C_f=\frac{\varepsilon A}{d_f}.$$

Multiplicando ambos os membros por $d_f$ e dividindo por $C_f$ (não nula):

$$C_fd_f=\varepsilon A\quad\Longleftrightarrow\quad d_f=\frac{\varepsilon A}{C_f}.$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $d_f$ | m | A calcular [7] |
| $\varepsilon$ | F/m | $2,655\times10^{-11}$ [4] |
| $A$ | m² | $1,000\times10^{-4}$ [1] |
| $C_f$ | F | $2,0531\times10^{-11}$ [6] |

**Substituição:**

$$d_f=\frac{(2,655\times10^{-11}\ \mathrm{F/m})(1,000\times10^{-4}\ \mathrm{m^2})}{2,0531\times10^{-11}\ \mathrm F}.$$

**Cálculo:**

$$\begin{aligned}d_f&=\frac{2,655}{2,0531}\times10^{-11-4-(-11)}\ \mathrm m\\&\approx1,293166431\times10^{-4}\ \mathrm m.\end{aligned}$$

Convertendo para milímetros (1 m = 1000 mm):

$$d_f\approx1,293166431\times10^{-4}\times10^3\ \mathrm{mm}=0,1293166431\ \mathrm{mm}.$$

**Resultado [7]:** $\boxed{d_f\approx0,1293\ \mathrm{mm}}$ (valor intermédio).

A distância entre as placas passou de 5,0 mm para aproximadamente 0,1293 mm. Falta determinar quanto diminuiu.

### 🟧 [8] Calcular a variação da distância — resposta final

**Objetivo:** distinguir a variação com sinal do módulo da diminuição.

**Relação matemática:**

$$\Delta d=d_f-d_i,\qquad \lvert\Delta d\rvert=\lvert d_f-d_i\rvert.$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\Delta d$ | m | m e mm | A calcular [8] |
| $\lvert\Delta d\rvert$ | m | m e mm | A calcular [8] |
| $d_f$ | m | m | $1,293166431\times10^{-4}$ [7] |
| $d_i$ | m | m | $5,0\times10^{-3}$ [2] |

**Substituição:**

$$\Delta d=(1,293166431\times10^{-4}-5,0\times10^{-3})\ \mathrm m.$$

**Cálculo:**

$$\begin{aligned}\Delta d&=-4,870683357\times10^{-3}\ \mathrm m\\&=-4,870683357\ \mathrm{mm}.\end{aligned}$$

$$\lvert\Delta d\rvert=4,870683357\ \mathrm{mm}\approx4,87\ \mathrm{mm}.$$

**Resultado final [8]:**

$$\boxed{\Delta d\approx-4,87\ \mathrm{mm}}$$

$$\boxed{\lvert\Delta d\rvert\approx4,87\ \mathrm{mm}}$$

**Resposta por extenso:** a distância entre as armaduras diminui aproximadamente 4,87 mm. A distância final é aproximadamente 0,129 mm.

**Comparação com o professor:** a resposta impressa é 4,87 mm, que coincide com o módulo calculado. O sinal negativo da variação indica aproximação das placas; não contradiz a resposta positiva do professor. Mantiveram-se os algarismos durante as contas. Com uma aplicação estrita de dois algarismos significativos (dados 3,0 e 5,0), o resultado seria aproximadamente 4,9 mm; 4,87 mm é apresentado para comparação com a precisão da solução publicada.

## 7. Verificação e interpretação

### 7.1. Verificação dimensional

Para F1, $\varepsilon_r$ não tem dimensão e $[\varepsilon]=[\varepsilon_0]=\mathrm{F/m}$.

Para F2:

$$[C]=\frac{(\mathrm{F/m})\,\mathrm{m^2}}{\mathrm m}=\mathrm F.$$

Para a distância isolada em F2:

$$[d]=\frac{(\mathrm{F/m})\,\mathrm{m^2}}{\mathrm F}=\mathrm m.$$

A variação tem a mesma unidade da distância.

### 7.2. Confirmação por substituição na fórmula original

Aplicando F2 ao estado final com [4], [1] e [7]:

$$C_f=\frac{(2,655\times10^{-11})(1,000\times10^{-4})}{1,293166431\times10^{-4}}\ \mathrm F\approx20,531\ \mathrm{pF}.$$

Subtraindo [5]:

$$\Delta C=20,531-0,531=20,000\ \mathrm{pF}.$$

Reproduz-se a variação fornecida ✅ (5), à precisão do cálculo.

### 7.3. Verificação alternativa por uma razão deduzida de F2

Sob (X) e (Y), a mesma expressão aplica-se aos dois estados. Dividindo uma pela outra, cancelam-se $\varepsilon$ e $A$:

$$\frac{C_f}{C_i}=\frac{\varepsilon A/d_f}{\varepsilon A/d_i}=\frac{d_i}{d_f}.$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $C_f$ | pF | 20,531 [6] |
| $C_i$ | pF | 0,531 [5] |
| $d_i$ | mm | 5,0 ✅ (4), [2] |
| $d_f$ | mm | A confirmar [7] |
| $\varepsilon,A$ | F/m, m² | [4], [1]; cancelam-se |

$$d_f=d_i\frac{C_i}{C_f}=5,0\frac{0,531}{20,531}\ \mathrm{mm}\approx0,1293\ \mathrm{mm}.$$

Logo $d_i-d_f\approx4,8707\ \mathrm{mm}$, confirmando [8]. É uma relação deduzida do formulário, não uma nova fórmula a memorizar.

### 7.4. Coerência física

- $d_f>0$: não existe sobreposição física das armaduras.
- $d_f<d_i$: a tecla efetivamente aproxima as placas, conforme o enunciado.
- $C_f>C_i$: a redução da separação aumenta a capacidade quando a área e a permissividade são constantes.
- $0<\lvert\Delta d\rvert<d_i$: a diminuição é inferior à distância inicial.
- A elevada compressão é uma consequência dos valores do exercício no modelo ideal. Não se pode garantir que uma tecla real suporte tal deformação ou que os efeitos de borda sejam desprezáveis.

## 8. Resumo para o exame

| Pergunta | O que reconhecer e fazer |
|---|---|
| **Matéria?** | Condensador plano, capacitância e dielétricos: «armaduras», «constante dielétrica», «separação», «variação na capacidade». |
| **Fórmulas?** | Formulário p. 1: $\varepsilon_r=\varepsilon/\varepsilon_0$ e $C=\varepsilon A/d$; p. 2: $\varepsilon_0=8,85\times10^{-12}$ F/m. |
| **Hipóteses?** | (X) placas paralelas e área constante; (Y) isolador homogéneo e permissividade constante; (Z) efeitos de borda e parasitas desprezáveis; (W) variação, não valor final. |
| **Resposta?** | [8] $\Delta d\approx-4,87$ mm, ou diminuição de 4,87 mm. |
| **O que memorizar?** | mm² → m²: multiplicar por $10^{-6}$; mm → m: por $10^{-3}$; pF → F: por $10^{-12}$. Com $A$ e $\varepsilon$ constantes, reduzir $d$ aumenta $C$. A variação é final menos inicial. |

**Sequência mental:** identificar a geometria e o material, converter as unidades, calcular $\varepsilon$, depois $C_i$, somar $\Delta C$, isolar $d_f$ e só então calcular $\Delta d$.

## 9. Ficheiros e visualização no VS Code

O ZIP contém este Markdown, o esquema PNG e a alternativa JPEG. Extraia todos os ficheiros para a mesma pasta e abra este `.md`. Pressione `Ctrl + Shift + V`. A imagem utiliza um caminho relativo, e as equações são escritas com delimitadores `$...$` e `$$...$$`. Se necessário, confirme que a opção `markdown.math.enabled` está ativa no VS Code.

**Fontes consultadas:** Formulário.pdf, pp. 1–2; Aula 4_5.pdf, p. 4 (diapositivos 14–16); enunciado e solução impressa do exercício 12.
