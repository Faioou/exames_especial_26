![alt text](image-31.png)
![alt text](image-30.png)

> Física Aplicada — LEI / ISEP. Temática 4: ondas eletromagnéticas.
> As setas no esquema são exemplos de direções de propagação transversal; não representam um feixe único obrigatório. Os números em laranja correspondem à sequência de cálculo. O desenho não está à escala.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Ondas rádio» | Ondas eletromagnéticas | Usar a relação entre velocidade, frequência e comprimento de onda, no modelo (X). |
| «a banda de frequência das ondas AM é entre 520 kHz a 1610 kHz» | ✅ (1) $f_{AM,min}=520\,\mathrm{kHz}$; ✅ (2) $f_{AM,max}=1610\,\mathrm{kHz}$ | Calcular ambos os extremos com a relação ondulatória. |
| «das ondas FM de 88,0 MHz a 108,0 MHz» | ✅ (3) $f_{FM,min}=88,0\,\mathrm{MHz}$; ✅ (4) $f_{FM,max}=108,0\,\mathrm{MHz}$ | Calcular ambos os extremos da mesma maneira. |
| «Determine qual o intervalo de comprimentos de onda de cada uma destas gamas de transmissão.» | 🟧 [1]–[5] — extremos e intervalos | Organizar do comprimento menor para o maior; frequência e comprimento variam em sentidos opostos. |
| «uma antena horizontal de quarto comprimento de onda» | ✅ (6) orientação horizontal; $L_H=\lambda_H/4$ | O comprimento da antena é um quarto do comprimento de onda; a orientação informa sobre a polarização no modelo (Y). |
| «frequência igual a 1000 kHz» | ✅ (5) $f_H=1000\,\mathrm{kHz}$ | Calcular primeiro o comprimento de onda e depois o comprimento da antena. |
| «qual o comprimento de onda e o comprimento da antena? Qual a direção da onda emitida?» | 🟧 [6], [7], [8] | Determinar as duas distâncias e distinguir polarização e propagação. |
| «antenas verticais de meio comprimento de onda» | ✅ (8) orientação vertical; $L_V=\lambda_V/2$ | A onda tem comprimento igual ao dobro do comprimento da antena. |
| «comprimento aproximado de 246 m» | ✅ (7) $L_V\approx246\,\mathrm m$ | Determinar o comprimento de onda e depois a frequência. |
| «qual a frequência emitida? Qual a direção da onda emitida?» | 🟧 [9], [10], [11] | Calcular a frequência e interpretar a orientação. |
| «frequência de 900 MHz» | ✅ (9) $f_T=900\,\mathrm{MHz}$ | Determinar o comprimento de onda da radiação do telefone. |
| «qual o comprimento de onda da radiação? O que pode concluir sobre o comprimento da antena transmissora deste sinal?» | 🟧 [12], [13] | Calcular o comprimento de onda; a dimensão exata da antena exige conhecer a sua configuração. |

**Conceitos novos:** comprimento de onda ($\lambda$) é a distância entre dois pontos consecutivos em fase (por exemplo, duas cristas); frequência ($f$) é o número de oscilações por segundo. AM e FM são bandas indicadas no enunciado; não é necessário estudar a modulação para resolver este exercício.

## 2. Hipóteses, limitações e sebentas

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Propagação no vácuo ou no ar aproximado pelo vácuo, com $v\approx c$. | São ondas de rádio de sistemas de comunicação; não foi indicado outro meio. | Aplicar $c=\lambda f$ a todas as alíneas. |
| (Y) | Antenas retilíneas, polarização linear e observação numa direção transversal de emissão máxima do modelo de dipolo. | É o modelo das aulas 8–9 (diapositivos 22–24), com antena horizontal ou vertical. | Interpretar b) e c). A orientação da antena não determina uma única direção de propagação. |
| (Z) | Para d), considerar apenas exemplos condicionais de quarto ou meio comprimento de onda. | São os dois modelos fornecidos em b) e c). Não há especificação da antena do telefone. | Ilustrar a ordem de grandeza sem inventar uma dimensão única. |

**Indeterminado:** o diagrama de radiação completo, o azimute e a direção efetiva de receção, o tipo de antena do telefone e as suas dimensões reais. A direção de polarização é a do campo elétrico; não é sinónimo de direção de propagação.

### 2.1. Confirmação nos materiais do professor

| Documento | Página PDF | Diapositivo | Informação que sustenta a resolução |
|---|---:|---:|---|
| Formulário.pdf | 1 | — | $c=\lambda f$; equações dos campos e vetor de Poynting (não é preciso calculá-los aqui). |
| Formulário.pdf | 2 | — | Constante $c=3,0\times10^8\,\mathrm{m/s}$. |
| Aulas_8_9.pdf | 1 | 3–4 | Ondas eletromagnéticas e exemplos de ondas de rádio. |
| Aulas_8_9.pdf | 3 | 9–10 | Definição de comprimento de onda e frequência. |
| Aulas_8_9.pdf | 5 | 18–19 | Campos elétrico e magnético perpendiculares entre si e à propagação; relação ondulatória. |
| Aulas_8_9.pdf | 6 | 22–23 | Produção de ondas por antenas; no dipolo, cada haste tem um quarto de comprimento de onda e a intensidade é máxima perpendicularmente ao eixo. O desenho do diapositivo 23 mostra os lóbulos de radiação e o mínimo no eixo. |
| Aulas_8_9.pdf | 6 | 24 | Polarização vertical: campo elétrico a oscilar na vertical. |
| 1_aula inicial.pdf | 10 | 19 | Prefixos kilo ($10^3$) e mega ($10^6$). |

## 3. Fórmulas do formulário e unidades SI

### F1 — Relação ondulatória (Formulário, p. 1)

$$c=\lambda f$$

**Justificação pelo enunciado:** ondas de rádio e frequências (1)–(5), (9), além da dimensão (7) e do modelo (8) que permitem obter $\lambda_V$. Hipótese (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade da luz no vácuo | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz (s$^{-1}$) |

Isolando algebricamente as incógnitas:

$$\lambda=\frac{c}{f},\qquad f=\frac{c}{\lambda}$$

### F1 — Tabela de aplicação inicial

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$, constante do Formulário, p. 2 (X) |
| $f$ | Hz | Hz | (1)–(5), (9), a converter; $f_V$ a calcular [10] |
| $\lambda$ | m | m | A calcular [1]–[4], [6], [9], [12] |

### Relações fornecidas pelo enunciado (não são fórmulas físicas externas)

$$L_H=\frac{\lambda_H}{4}\quad\text{(6)},\qquad L_V=\frac{\lambda_V}{2}\quad\text{(8)}$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $L_H,L_V,L_T$ | Comprimento da antena horizontal, vertical ou do telefone | m |
| $\lambda_H,\lambda_V,\lambda_T$ | Comprimento de onda correspondente | m |
| 4, 2 | Fatores numéricos fornecidos pelos modelos | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $L_H$ | m | m | A calcular [7], (6) |
| $\lambda_H$ | m | m | A calcular [6] |
| $L_V$ | m | m | 246 (7) |
| $\lambda_V$ | m | m | A calcular [9] |
| $L_T$ | m | m ou cm | A discutir [13], hipótese (Z) |
| $\lambda_T$ | m | m | A calcular [12] |
| 4, 2 | 1 | 1 | (6), (8), ou modelos condicionais (Z) |

A única fórmula física de cálculo necessária é F1. A interpretação das direções usa a informação qualitativa das sebentas, não uma nova fórmula física.

## 4. Tabelas por objeto/região e conversões

### Banda AM

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência mínima | $f_{AM,min}$ | 520 kHz (1) | $520\times10^3$ Hz | $5,20\times10^5$ Hz |
| Frequência máxima | $f_{AM,max}$ | 1610 kHz (2) | $1610\times10^3$ Hz | $1,610\times10^6$ Hz |
| Comprimento máximo | $\lambda_{AM,max}$ | 🟧 [1] | — | A calcular |
| Comprimento mínimo | $\lambda_{AM,min}$ | 🟧 [2] | — | A calcular |

### Banda FM

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência mínima | $f_{FM,min}$ | 88,0 MHz (3) | $88,0\times10^6$ Hz | $8,80\times10^7$ Hz |
| Frequência máxima | $f_{FM,max}$ | 108,0 MHz (4) | $108,0\times10^6$ Hz | $1,080\times10^8$ Hz |
| Comprimento máximo | $\lambda_{FM,max}$ | 🟧 [3] | — | A calcular |
| Comprimento mínimo | $\lambda_{FM,min}$ | 🟧 [4] | — | A calcular |

### Antena horizontal

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência | $f_H$ | 1000 kHz (5) | $1000\times10^3$ Hz | $1,000\times10^6$ Hz |
| Comprimento de onda | $\lambda_H$ | 🟧 [6] | — | A calcular |
| Comprimento da antena | $L_H$ | (6), 🟧 [7] | — | A calcular |
| Orientação e direção | — | (6), 🟧 [8] | — | A interpretar |

### Antena vertical

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Comprimento da antena | $L_V$ | 246 m (7) | Já em SI | 246 m |
| Comprimento de onda | $\lambda_V$ | (8), 🟧 [9] | — | A calcular |
| Frequência | $f_V$ | 🟧 [10] | — | A calcular |
| Orientação e direção | — | (8), 🟧 [11] | — | A interpretar |

### Telefone celular

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência | $f_T$ | 900 MHz (9) | $900\times10^6$ Hz | $9,00\times10^8$ Hz |
| Comprimento de onda | $\lambda_T$ | 🟧 [12] | — | A calcular |
| Comprimento da antena | $L_T$ | 🟧 [13] | — | Indeterminado sem tipo de antena; exemplos a calcular |

**Conversões:** $1\,\mathrm{kHz}=10^3\,\mathrm{Hz}$; $1\,\mathrm{MHz}=10^6\,\mathrm{Hz}$; $1\,\mathrm m=100\,\mathrm{cm}$. Atenção: kHz e Hz diferem por um fator de 1000.

## 5. Resolução sequencial

### Alínea a) — Intervalos de comprimento de onda

Como a velocidade é constante (X), a divisão por uma frequência maior produz um comprimento de onda menor. Por isso calculamos o extremo máximo com a frequência mínima e vice-versa.

#### 🟧 [1] Comprimento máximo AM

**Objetivo:** determinar $\lambda_{AM,max}$ para responder à alínea.

**Fórmula original:** Formulário, p. 1, F1; (X), ✅ (1).

$$c=\lambda f \quad\Longrightarrow\quad \lambda_{AM,max}=\frac{c}{f_{AM,min}}$$

**Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$ — Formulário p. 2 |
| $f_{AM,min}$ | Hz | Hz | $5,20\times10^5$ — ✅ (1) |
| $\lambda_{AM,max}$ | m | m | A calcular |

**Substituição e cálculos:**

$$\lambda_{AM,max}=\frac{3,0\times10^8\,\mathrm{m/s}}{5,20\times10^5\,\mathrm{Hz}}=576,9230769\ldots\,\mathrm m$$

**Resultado [1]:** $\lambda_{AM,max}\approx576,923\,\mathrm m$.

**Próximo passo:** Calcular o outro extremo AM.

#### 🟧 [2] Comprimento mínimo AM

**Objetivo:** determinar $\lambda_{AM,min}$ para responder à alínea.

**Fórmula original:** Formulário, p. 1, F1; (X), ✅ (2).

$$c=\lambda f \quad\Longrightarrow\quad \lambda_{AM,min}=\frac{c}{f_{AM,max}}$$

**Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$ — Formulário p. 2 |
| $f_{AM,max}$ | Hz | Hz | $1,610\times10^6$ — ✅ (2) |
| $\lambda_{AM,min}$ | m | m | A calcular |

**Substituição e cálculos:**

$$\lambda_{AM,min}=\frac{3,0\times10^8\,\mathrm{m/s}}{1,610\times10^6\,\mathrm{Hz}}=186,3354037\ldots\,\mathrm m$$

**Resultado [2]:** $\lambda_{AM,min}\approx186,335\,\mathrm m$.

**Próximo passo:** Passar à banda FM.

#### 🟧 [3] Comprimento máximo FM

**Objetivo:** determinar $\lambda_{FM,max}$ para responder à alínea.

**Fórmula original:** Formulário, p. 1, F1; (X), ✅ (3).

$$c=\lambda f \quad\Longrightarrow\quad \lambda_{FM,max}=\frac{c}{f_{FM,min}}$$

**Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$ — Formulário p. 2 |
| $f_{FM,min}$ | Hz | Hz | $8,80\times10^7$ — ✅ (3) |
| $\lambda_{FM,max}$ | m | m | A calcular |

**Substituição e cálculos:**

$$\lambda_{FM,max}=\frac{3,0\times10^8\,\mathrm{m/s}}{8,80\times10^7\,\mathrm{Hz}}=3,409090909\ldots\,\mathrm m$$

**Resultado [3]:** $\lambda_{FM,max}\approx3,40909\,\mathrm m$.

**Próximo passo:** Calcular o outro extremo FM.

#### 🟧 [4] Comprimento mínimo FM

**Objetivo:** determinar $\lambda_{FM,min}$ para responder à alínea.

**Fórmula original:** Formulário, p. 1, F1; (X), ✅ (4).

$$c=\lambda f \quad\Longrightarrow\quad \lambda_{FM,min}=\frac{c}{f_{FM,max}}$$

**Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$ — Formulário p. 2 |
| $f_{FM,max}$ | Hz | Hz | $1,080\times10^8$ — ✅ (4) |
| $\lambda_{FM,min}$ | m | m | A calcular |

**Substituição e cálculos:**

$$\lambda_{FM,min}=\frac{3,0\times10^8\,\mathrm{m/s}}{1,080\times10^8\,\mathrm{Hz}}=2,777777778\ldots\,\mathrm m$$

**Resultado [4]:** $\lambda_{FM,min}\approx2,77778\,\mathrm m$.

**Próximo passo:** Organizar os intervalos.

#### 🟧 [5] Organizar os intervalos — resposta da alínea a)

**Relação matemática:** $\lambda_{min}\leq\lambda\leq\lambda_{max}$. Não é uma fórmula física adicional.

**Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\lambda_{AM,min}$ | m | m | 186,3354037… [2] |
| $\lambda_{AM,max}$ | m | m | 576,9230769… [1] |
| $\lambda_{FM,min}$ | m | m | 2,777777778… [4] |
| $\lambda_{FM,max}$ | m | m | 3,409090909… [3] |
| Intervalos AM e FM | m | m | A calcular |

**Substituição:** $186,3354\ldots\leq\lambda_{AM}\leq576,9231\ldots$ m; $2,77778\ldots\leq\lambda_{FM}\leq3,40909\ldots$ m.

**Resultado [5], com extremos aproximados:**

$$\boxed{\lambda_{AM}\in[186;577]\,\mathrm m}$$

$$\boxed{\lambda_{FM}\in[2,8;3,4]\,\mathrm m}$$

**Comparação com o professor:** coincide com os limites apresentados. A inclusão dos extremos é a interpretação habitual de uma banda especificada pelos seus limites; o professor escreve desigualdades estritas, sem consequência prática aqui. Os valores nos intervalos são arredondados, não limites exatos.

**Próximo passo:** aplicar a mesma relação à antena horizontal.

### Alínea b) — Antena horizontal de quarto comprimento de onda

#### 🟧 [6] Comprimento de onda da antena horizontal

**Objetivo:** determinar $\lambda_H$ para responder à alínea.

**Fórmula original:** Formulário, p. 1, F1; (X), ✅ (5).

$$c=\lambda f \quad\Longrightarrow\quad \lambda_H=\frac{c}{f_H}$$

**Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$ — Formulário p. 2 |
| $f_H$ | Hz | Hz | $1,000\times10^6$ — ✅ (5) |
| $\lambda_H$ | m | m | A calcular |

**Substituição e cálculos:**

$$\lambda_H=\frac{3,0\times10^8\,\mathrm{m/s}}{1,000\times10^6\,\mathrm{Hz}}=300\,\mathrm m$$

**Resultado [6]:** $\lambda_H=300\,\mathrm m$.

**Próximo passo:** Utilizar a fração de comprimento fornecida em (6).

#### 🟧 [7] Comprimento da antena horizontal

**Relação original do enunciado (6):** $L_H=\lambda_H/4$. A sebenta, p. 6, diapositivo 23, ilustra também uma haste de um quarto de comprimento de onda.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $L_H$ | m | m | A calcular |
| $\lambda_H$ | m | m | 300 [6] |
| 4 | 1 | 1 | Quarto comprimento (6) |

**Substituição e cálculos:**

$$L_H=\frac{300\,\mathrm m}{4}=75\,\mathrm m$$

**Resultado [7]:** $L_H=75\,\mathrm m$.

**Próximo passo:** interpretar a orientação da emissão.

#### 🟧 [8] Direção da onda emitida e polarização

**Relação física qualitativa:** Aulas 8–9, p. 5, diapositivo 18, e p. 6, diapositivos 22–24: os campos são transversais; a emissão máxima do dipolo é perpendicular à haste. Hipótese (Y). Não há uma conta numérica nem uma fórmula física adicional.

| Grandeza | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| Orientação da haste | — | — | Horizontal (6) |
| Direção de oscilação de $\vec E$ | — | — | A interpretar |
| Direção de propagação máxima | — | — | A interpretar |

**Aplicação:** uma haste horizontal tem, na direção transversal de emissão máxima, campo elétrico horizontal (polarização horizontal). A emissão máxima ocorre nas direções perpendiculares ao eixo da antena; uma direção vertical é um exemplo, mas há também direções horizontais perpendiculares à haste. Não se pode determinar uma única direção espacial a partir do enunciado. O campo magnético é perpendicular ao campo elétrico e à propagação.

**Resultado [8] e resposta da alínea b):**

$$\boxed{\lambda_H=300\,\mathrm m,\qquad L_H=75\,\mathrm m}$$

Polarização horizontal, emissão máxima transversal à antena no modelo (Y).

**Comparação com o professor:** os dois valores numéricos coincidem; não foi fornecida resposta para a direção.

**Próximo passo:** utilizar o modelo de meio comprimento de onda para a antena vertical.

### Alínea c) — Antena vertical de meio comprimento de onda

#### 🟧 [9] Comprimento de onda

**Relação original (8):** $L_V=\lambda_V/2$. Isolando: $\lambda_V=2L_V$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $L_V$ | m | m | 246 (7) |
| $\lambda_V$ | m | m | A calcular |
| 2 | 1 | 1 | Meio comprimento (8) |

**Substituição e cálculos:**

$$\lambda_V=2\times246\,\mathrm m=492\,\mathrm m$$

**Resultado [9]:** $\lambda_V\approx492\,\mathrm m$.

**Próximo passo:** obter a frequência a partir da F1.

#### 🟧 [10] Frequência emitida

**Fórmula original:** Formulário p. 1, F1, (X), dados (7) e (8) através de [9].

$$c=\lambda f\quad\Longrightarrow\quad f_V=\frac{c}{\lambda_V}$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$ — Formulário p. 2 |
| $\lambda_V$ | m | m | 492 [9] |
| $f_V$ | Hz | Hz, depois kHz | A calcular |

**Substituição e cálculos:**

$$f_V=\frac{3,0\times10^8\,\mathrm{m/s}}{492\,\mathrm m}=609756,09756\ldots\,\mathrm{Hz}$$

$$f_V=609756,09756\ldots\times10^{-3}\,\mathrm{kHz}=609,75609756\ldots\,\mathrm{kHz}$$

**Resultado [10]:** $f_V\approx6,10\times10^5\,\mathrm{Hz}\approx610\,\mathrm{kHz}$.

**Próximo passo:** interpretar a polarização e a propagação.

#### 🟧 [11] Direção da onda emitida

**Relação física qualitativa:** sebenta, p. 5, diapositivo 18, p. 6, diapositivos 22–24. Hipótese (Y).

| Grandeza | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| Orientação da haste | — | — | Vertical (8) |
| Direção de oscilação de $\vec E$ | — | — | A interpretar |
| Direção de emissão máxima | — | — | A interpretar |

**Aplicação:** para a antena vertical, na direção transversal de emissão máxima, o campo elétrico oscila verticalmente e a propagação ocorre horizontalmente. Não se escolhe uma direção horizontal particular, pois o enunciado não fornece o azimute. O campo magnético é perpendicular ao campo elétrico e à propagação.

**Resultado [11] e resposta da alínea c):**

$$\boxed{f_V\approx610\,\mathrm{kHz}=6,10\times10^5\,\mathrm{Hz}}$$

Polarização vertical, emissão máxima horizontal no modelo (Y).

**Comparação com o professor:** o enunciado imprime «609 Hz». O valor calculado é 609,756 kHz, e não 609 Hz. A diferença é de aproximadamente três ordens de grandeza; a resposta poderá conter uma omissão do prefixo k, e 609 kHz seria próximo (por truncatura), mas não é possível confirmar a intenção do autor. Não se altera a resolução para coincidir.

**Próximo passo:** calcular o comprimento de onda do telefone.

### Alínea d) — Telefone celular a 900 MHz

#### 🟧 [12] Comprimento de onda da radiação

**Objetivo:** determinar $\lambda_T$ para responder à alínea.

**Fórmula original:** Formulário, p. 1, F1; (X), ✅ (9).

$$c=\lambda f \quad\Longrightarrow\quad \lambda_T=\frac{c}{f_T}$$

**Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$ — Formulário p. 2 |
| $f_T$ | Hz | Hz | $9,00\times10^8$ — ✅ (9) |
| $\lambda_T$ | m | m | A calcular |

**Substituição e cálculos:**

$$\lambda_T=\frac{3,0\times10^8\,\mathrm{m/s}}{9,00\times10^8\,\mathrm{Hz}}=0,333333333\ldots\,\mathrm m$$

**Resultado [12]:** $\lambda_T\approx0,3333\,\mathrm m$.

**Próximo passo:** Analisar as dimensões possíveis de uma antena.

#### 🟧 [13] Comprimento da antena do telefone — conclusão condicionada

**Relações de exemplo:** o enunciado fornece $L=\lambda/4$ em (6) e $L=\lambda/2$ em (8). Usam-se aqui exclusivamente como modelos alternativos (Z), não como dados do telefone.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\lambda_T$ | m | m | $0,333333\ldots$ [12] |
| $L_{T,1/4}$ | m | m e cm | A calcular se for de quarto de onda (Z) |
| $L_{T,1/2}$ | m | m e cm | A calcular se for de meia onda (Z) |
| 4, 2 | 1 | 1 | Modelos (6), (8), usados condicionalmente (Z) |

**Substituição e cálculos:**

$$L_{T,1/4}=\frac{0,333333\ldots\,\mathrm m}{4}=0,083333\ldots\,\mathrm m\approx8,33\,\mathrm{cm}$$

$$L_{T,1/2}=\frac{0,333333\ldots\,\mathrm m}{2}=0,166667\ldots\,\mathrm m\approx16,7\,\mathrm{cm}$$

**Resultado [13] e resposta da alínea d):**

$$\boxed{\lambda_T\approx0,33\,\mathrm m}$$

A antena pode ser relativamente pequena (ordem de centímetros nos modelos dados): cerca de 8,33 cm se for de quarto de onda, ou 16,7 cm se for de meia onda. O comprimento real não é determinável sem conhecer o projeto da antena. Não se deve confundir o comprimento de onda de 33 cm com o comprimento obrigatório da antena.

**Comparação com o professor:** o comprimento de onda de 0,33 m coincide. Não foi indicada dimensão de antena na resposta.

**Próximo passo:** verificar resultados e unidades.

## 6. Verificação e interpretação

- Dimensional: $[c/f]=(\mathrm{m/s})/(\mathrm{s^{-1}})=\mathrm m$; $[c/\lambda]=(\mathrm{m/s})/\mathrm m=\mathrm{Hz}$. Dividir por 2 ou 4 não altera a unidade de comprimento.
- Ordem dos extremos: $f_{min}$ dá $\lambda_{max}$, e $f_{max}$ dá $\lambda_{min}$. A banda FM tem frequências maiores e comprimentos menores do que AM.
- Verificação da alínea c): $492\,\mathrm m\times609756,09756\ldots\,\mathrm{Hz}=3,0\times10^8\,\mathrm{m/s}$. Se se usasse 609 Hz, o produto seria apenas $299628\,\mathrm{m/s}$, incompatível com (X).
- Verificação de polarização: a orientação de $\vec E$ não é a de propagação. No modelo (Y) a radiação máxima é transversal à haste, como no diapositivo 23. A radiação também pode existir em direções oblíquas; o esquema mostra apenas exemplos de máximo.
- Limitações: não se conhece o meio com exatidão, o diagrama real de radiação nem o tipo de antena do telefone. As dimensões condicionais não são especificações de um aparelho real.

## 7. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «Ondas rádio», «frequência», «comprimento de onda», «antena horizontal», «antenas verticais». Ondas eletromagnéticas e polarização. |
| Fórmula? | $c=\lambda f$ (Formulário, p. 1) porque são ondas eletromagnéticas no modelo (X). |
| Relações adicionais? | $L=\lambda/4$ ou $L=\lambda/2$ apenas quando o enunciado define o tipo de antena. |
| Hipóteses? | (X) ar/vácuo; (Y) modelo de antena retilínea e observação transversal; (Z) exemplos condicionais para o telefone. |
| a) | AM ≈ 186–577 m; FM ≈ 2,8–3,4 m. |
| b) | 300 m; 75 m; polarização horizontal e máximo transversal à haste. |
| c) | ≈ 610 kHz; polarização vertical e máximo horizontal. Atenção à unidade incorreta na resposta impressa. |
| d) | ≈ 0,33 m; antena pequena, por exemplo 8,33 cm (quarto de onda) ou 16,7 cm (meia onda). |
| O que memorizar? | $1\,\mathrm{kHz}=10^3\,\mathrm{Hz}$, $1\,\mathrm{MHz}=10^6\,\mathrm{Hz}$; maior frequência implica menor comprimento de onda; polarização é a direção de oscilação do campo elétrico, não a direção da propagação. |

**Pré-visualização no VS Code:** extrair os dois ficheiros do ZIP para a mesma pasta, abrir este Markdown e premir Ctrl + Shift + V. A imagem usa um caminho relativo; as equações usam delimitadores LaTeX `$...$` e `$$...$$`.
