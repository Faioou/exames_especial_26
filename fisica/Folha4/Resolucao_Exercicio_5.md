![alt text](image-27.png)
![alt text](image-26.png)

O desenho representa o intervalo de frequências dado e duas ondas à mesma escala espacial. As cores são ilustrativas e as amplitudes não são dados do problema. Os comprimentos de onda e as cores dos limites são as incógnitas.

## 2. Fundamentação exclusivamente a partir do enunciado

### 2.1 Leitura literal

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «A luz é uma onda eletromagnética» | Identifica a natureza da onda. | Podemos utilizar a relação ondulatória do formulário para a luz no vácuo, sob (X). |
| «pela sua frequência de oscilação do campo elétrico (e magnético)» | $f$ representa o número de oscilações por segundo. | A frequência é uma grandeza da relação $c=\lambda f$. |
| «A perceção da cor é determinada pela frequência» | As cores estão associadas às frequências da luz visível. | Consultar o espectro da sebenta para interpretar os limites; não é necessária uma fórmula física adicional. |
| «a frequência detetada varia aproximadamente entre os 430 THz» | ✅ (1) $f_{\min}=430\ \mathrm{THz}$ | Usar a frequência mínima para calcular o comprimento de onda correspondente. |
| «e os 760 THz» | ✅ (2) $f_{\max}=760\ \mathrm{THz}$ | Usar a frequência máxima para calcular o outro limite. |
| «qual o intervalo de comprimentos de onda correspondente» | 🟧 [1] $\lambda_{\max}$ e 🟧 [2] $\lambda_{\min}$ — a calcular. | Isolar $\lambda$ na relação entre velocidade, comprimento de onda e frequência. |
| «e a que cores correspondem esses limites?» | 🟧 [3] Cores e intervalo final — a determinar. | Interpretar as posições dos comprimentos de onda no espectro visível. |

A referência às células da retina (cones) contextualiza a perceção da cor, mas não introduz nenhuma grandeza necessária aos cálculos.

### 2.2 Conceitos confirmados nas sebentas

| Documento | Página do PDF | Diapositivo | Informação relevante |
|---|---:|---:|---|
| Aulas_8_9.pdf | 1 | 4 | A luz visível pertence às ondas eletromagnéticas. |
| Aulas_8_9.pdf | 2 | 5 | O espectro visível situa-se aproximadamente entre 400 e 700 nm; o gráfico mostra sentidos opostos para o aumento da frequência e do comprimento de onda. |
| Aulas_8_9.pdf | 3 | 9–10 | Comprimento de onda: distância entre cristas consecutivas; frequência: número de oscilações por unidade de tempo, em Hz. |
| Aulas_8_9.pdf | 5 | 19 | Relação $c=\lambda f$; $c$ é a velocidade da luz no vácuo. |
| Aulas_8_9.pdf | 8 | 32 | Em meio material usa-se $v=c/n$; a frequência permanece a mesma na passagem entre meios. |
| 1_aula inicial.pdf | 10 | 19 | Prefixos tera ($10^{12}$) e nano ($10^{-9}$). |

O diapositivo 5 apresenta uma faixa visível aproximada, em escala de cinzentos na cópia disponível. A identificação vermelho/violeta é a interpretação convencional dos extremos de maior/menor comprimento de onda, consistente com a resposta fornecida no enunciado. Os limites do visível não são fronteiras biológicas exatas.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Comprimentos de onda no vácuo ou no ar tratado como vácuo. | O enunciado não indica outro meio nem o seu índice de refração; o formulário dá a velocidade no vácuo. | Usar $c=3,0\times10^8\ \mathrm{m/s}$ em ambos os limites. |
| (Y) | Consideram-se as frequências extremas fornecidas como limites aproximados da luz visível. | O próprio enunciado diz «aproximadamente». | Interpretar as cores e o intervalo, sem os transformar em limites universais rigorosos. |

Se fosse pedido o comprimento de onda num material de índice $n$, seria necessário conhecer esse índice (eventualmente dependente da frequência). Não foi fornecido. A resposta abaixo é, por isso, condicionada a (X). A velocidade da luz não é um dado direto do enunciado: é uma constante do formulário.

## 4. Fórmulas do formulário, unidades SI e incógnitas

### 4.1 Relação entre comprimento de onda, frequência e velocidade

**Expressão original — Formulário.pdf, página 1:**

$$
c=\lambda f
$$

**Justificação:** o enunciado identifica uma onda eletromagnética e fornece ✅ (1) e ✅ (2), pedindo os comprimentos de onda. A hipótese (X) permite usar a velocidade da luz no vácuo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade da luz no vácuo | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz = s⁻¹ |

**Unidades escolhidas e aplicação (antes dos cálculos):**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$ — Formulário.pdf, pág. 2, constantes físicas; (X) |
| $f_{\min}$ | Hz | Hz | 430 THz — ✅ (1), converter |
| $f_{\max}$ | Hz | Hz | 760 THz — ✅ (2), converter |
| $\lambda_{\max}$ | m | m e nm | a calcular — 🟧 [1] |
| $\lambda_{\min}$ | m | m e nm | a calcular — 🟧 [2] |

**Dedução algébrica (não é uma fórmula física nova):** dividir ambos os membros por $f$, que é positivo:

$$
\frac{c}{f}=\frac{\lambda f}{f}\quad\Rightarrow\quad\lambda=\frac{c}{f}
$$

Com $c$ fixo e positivo, quanto maior for $f$, menor será $\lambda$. Por isso, $f_{\min}$ corresponde a $\lambda_{\max}$, e não a $\lambda_{\min}$.

### 4.2 Identificação das incógnitas pela ordem de cálculo

| Referência | Grandeza | Unidade escolhida | Estado inicial |
|---|---|---|---|
| 🟧 [1] | $\lambda_{\max}$ | m, nm | a calcular |
| 🟧 [2] | $\lambda_{\min}$ | m, nm | a calcular |
| 🟧 [3] | Intervalo $[\lambda_{\min},\lambda_{\max}]$ e cores extremas | m, nm; cores sem unidade | a determinar |

## 5. Tabelas por região e conversões

### 5.1 Meio de propagação (vácuo/ar aproximado)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Velocidade da luz | $c$ | Formulário, pág. 2; (X) | Já em SI | $3,0\times10^8\ \mathrm{m/s}$ |

### 5.2 Extremo de frequência inferior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência mínima | $f_{\min}$ | ✅ (1) 430 THz | $430\times10^{12}=4,30\times10^{14}$ Hz | $4,30\times10^{14}\ \mathrm{Hz}$ |
| Comprimento de onda | $\lambda_{\max}$ | 🟧 [1] | A calcular no passo [1] | a calcular |
| Cor | — | 🟧 [3] | Interpretar o espectro | a determinar |

### 5.3 Extremo de frequência superior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência máxima | $f_{\max}$ | ✅ (2) 760 THz | $760\times10^{12}=7,60\times10^{14}$ Hz | $7,60\times10^{14}\ \mathrm{Hz}$ |
| Comprimento de onda | $\lambda_{\min}$ | 🟧 [2] | A calcular no passo [2] | a calcular |
| Cor | — | 🟧 [3] | Interpretar o espectro | a determinar |

As conversões usam o diapositivo 19 da aula inicial (pág. 10 do PDF):

$$
1\ \mathrm{THz}=10^{12}\ \mathrm{Hz},\qquad 1\ \mathrm{nm}=10^{-9}\ \mathrm{m}
$$

Para passar de metros a nanómetros, divide-se o valor em metros por $10^{-9}$ (equivale a multiplicar por $10^9$).

## 6. Resolução — fórmula antes de cada conta

### 🟧 [1] Calcular o comprimento de onda máximo

**Objetivo:** determinar o comprimento de onda que corresponde à frequência mínima ✅ (1).

**1. Fórmula original (Formulário, pág. 1):**

$$
c=\lambda f\quad\Rightarrow\quad\lambda_{\max}=\frac{c}{f_{\min}}
$$

Aplica-se (X); a identificação do máximo resulta da proporcionalidade inversa.

**2. Valores e origem:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $c$ | m/s | $3,0\times10^8$ — constante do formulário, pág. 2; (X) |
| $f_{\min}$ | Hz | $4,30\times10^{14}$ — ✅ (1), conversão §5.2 |
| $\lambda_{\max}$ | m | a calcular — [1] |

**3. Substituição:**

$$
\lambda_{\max}=\frac{3,0\times10^8\ \mathrm{m/s}}{4,30\times10^{14}\ \mathrm{Hz}}
$$

**4. Cálculos:**

$$
\begin{aligned}
\lambda_{\max}&=\frac{3,0}{4,30}\times10^{8-14}\ \mathrm{m}\\
&=0,6976744186\ldots\times10^{-6}\ \mathrm{m}\\
&=6,976744186\ldots\times10^{-7}\ \mathrm{m}\\
&=697,6744186\ldots\times10^{-9}\ \mathrm{m}
\end{aligned}
$$

Conversão (aula inicial, pág. 10):

$$
\lambda_{\max}=\frac{697,6744186\ldots\times10^{-9}\ \mathrm{m}}{10^{-9}\ \mathrm{m/nm}}=697,6744186\ldots\ \mathrm{nm}
$$

**5. Resultado [1]:**

$$
\boxed{\lambda_{\max}\approx698\times10^{-9}\ \mathrm{m}=698\ \mathrm{nm}}
$$

É a maior distância entre duas cristas consecutivas dentro do intervalo dado. Conserva-se o valor não arredondado para as comparações.

**6. Próximo passo:** calcular o comprimento de onda associado à frequência máxima.

### 🟧 [2] Calcular o comprimento de onda mínimo

**Objetivo:** determinar o comprimento de onda associado à frequência máxima ✅ (2).

**1. Fórmula original (Formulário, pág. 1):**

$$
c=\lambda f\quad\Rightarrow\quad\lambda_{\min}=\frac{c}{f_{\max}}
$$

Aplica-se (X), com a mesma velocidade do passo anterior.

**2. Valores e origem:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $c$ | m/s | $3,0\times10^8$ — formulário, pág. 2; (X) |
| $f_{\max}$ | Hz | $7,60\times10^{14}$ — ✅ (2), conversão §5.3 |
| $\lambda_{\min}$ | m | a calcular — [2] |

**3. Substituição:**

$$
\lambda_{\min}=\frac{3,0\times10^8\ \mathrm{m/s}}{7,60\times10^{14}\ \mathrm{Hz}}
$$

**4. Cálculos:**

$$
\begin{aligned}
\lambda_{\min}&=\frac{3,0}{7,60}\times10^{8-14}\ \mathrm{m}\\
&=0,3947368421\ldots\times10^{-6}\ \mathrm{m}\\
&=3,947368421\ldots\times10^{-7}\ \mathrm{m}\\
&=394,7368421\ldots\times10^{-9}\ \mathrm{m}
\end{aligned}
$$

Conversão (aula inicial, pág. 10):

$$
\lambda_{\min}=\frac{394,7368421\ldots\times10^{-9}\ \mathrm{m}}{10^{-9}\ \mathrm{m/nm}}=394,7368421\ldots\ \mathrm{nm}
$$

**5. Resultado [2]:**

$$
\boxed{\lambda_{\min}\approx395\times10^{-9}\ \mathrm{m}=395\ \mathrm{nm}}
$$

É a menor distância entre cristas no intervalo fornecido.

**6. Próximo passo:** ordenar os limites e identificar as cores correspondentes.

### 🟧 [3] Determinar o intervalo e as cores — resposta final

**Objetivo:** responder integralmente à pergunta do exercício.

**1. Relação matemática (ordenação, não fórmula física nova):**

$$
\lambda\in[\lambda_{\min},\lambda_{\max}]
$$

A classificação das cores é uma interpretação do espectro (Aulas_8_9.pdf, pág. 2, diap. 5; convenção de cores descrita em §2.2), sob (Y).

**2. Valores e origem:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\lambda_{\min}$ | nm | $394,7368421\ldots$ — [2] |
| $\lambda_{\max}$ | nm | $697,6744186\ldots$ — [1] |
| $\lambda$ | nm | intervalo a determinar — [3] |
| Cor dos extremos | — | a identificar — [3] |

**3. Substituição e ordenação:**

$$
\lambda\in[394,7368421\ldots;697,6744186\ldots]\ \mathrm{nm}
$$

**4. Interpretação:** o limite de frequência inferior, com comprimento de onda maior, corresponde ao vermelho; o limite de frequência superior, com comprimento de onda menor, corresponde ao violeta. Os valores situam-se junto dos extremos aproximados 400–700 nm da sebenta; 395 nm fica ligeiramente abaixo de 400 nm por se tratar de limites aproximados diferentes.

**5. Resultado [3] — resposta do exercício:**

$$
\boxed{\lambda\in[395;698]\ \mathrm{nm}\ \text{(aproximadamente)}}
$$

$$
\boxed{\lambda_{\text{vermelho}}\approx698\times10^{-9}\ \mathrm{m}}
$$

$$
\boxed{\lambda_{\text{violeta}}\approx395\times10^{-9}\ \mathrm{m}}
$$

| Frequência | Comprimento de onda | Cor | Resposta do professor |
|---|---|---|---|
| 430 THz | 698 nm [1] | Vermelho | $698\times10^{-9}$ m — coincide |
| 760 THz | 395 nm [2] | Violeta | $395\times10^{-9}$ m — coincide |

**6. Ligação:** verificar as unidades e a coerência dos limites.

## 7. Verificação e interpretação

**Unidades:** como $\mathrm{Hz}=\mathrm{s^{-1}}$, temos

$$
[\lambda]=\frac{\mathrm{m\,s^{-1}}}{\mathrm{s^{-1}}}=\mathrm{m}
$$

**Verificação inversa — fórmula original do formulário, pág. 1:**

$$
c=\lambda f
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\lambda$ | m | $c/f_{\min}$ [1] ou $c/f_{\max}$ [2], sem arredondar |
| $f$ | Hz | $4,30\times10^{14}$ ✅ (1) ou $7,60\times10^{14}$ ✅ (2) |
| $c$ | m/s | a verificar contra $3,0\times10^8$, formulário pág. 2 |

$$
(6,976744186\ldots\times10^{-7})(4,30\times10^{14})\ \mathrm{m/s}=3,0\times10^8\ \mathrm{m/s}
$$

$$
(3,947368421\ldots\times10^{-7})(7,60\times10^{14})\ \mathrm{m/s}=3,0\times10^8\ \mathrm{m/s}
$$

Ambos os extremos são coerentes com a velocidade adotada. Os valores são positivos e $\lambda_{\min}<\lambda_{\max}$, de acordo com o esboço. Não há necessidade de determinar amplitudes, polarização, energia ou a direção de propagação: nenhuma é solicitada.

**Precisão:** mantiveram-se os algarismos intermédios e apresentaram-se três algarismos significativos no fim, para comparar com o professor. A constante $3,0\times10^8$ do formulário tem formalmente dois algarismos significativos; com esse critério mais estrito os resultados seriam aproximadamente $7,0\times10^{-7}$ m e $3,9\times10^{-7}$ m. Os limites biológicos da visão são aproximados.

## 8. Resumo para o exame

| Questão | O que saber |
|---|---|
| Matéria? | Ondas eletromagnéticas: «frequência detetada» e «intervalo de comprimentos de onda». |
| Fórmula? | $c=\lambda f$ (formulário, pág. 1), porque são fornecidas frequências e pedidos comprimentos de onda. |
| Hipóteses? | (X) vácuo/ar aproximado; (Y) limites visíveis aproximados. |
| Resposta? | [3] 395–698 nm; 395 nm violeta; 698 nm vermelho. |
| O que memorizar? | Tera = $10^{12}$; nano = $10^{-9}$; frequência maior implica comprimento de onda menor se a velocidade for constante; vermelho tem comprimento de onda maior que violeta. |

**Método de exame:** identificar a natureza da onda → converter para SI → isolar a incógnita → calcular os dois limites → ordenar → identificar cores → verificar as unidades.

## 9. Utilização no VS Code

Manter este ficheiro e `Esquema_Exercicio_5.png` na mesma pasta. Abrir o Markdown e premir `Ctrl + Shift + V`. As equações utilizam delimitadores LaTeX `$...$` e `$$...$$`.
