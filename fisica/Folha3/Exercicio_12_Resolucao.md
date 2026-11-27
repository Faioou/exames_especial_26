![alt text](image-8.png)
![alt text](image-9.png)

## 1. Esboço visual — O que tenho? Onde? O que procuro?

O circuito primário (azul) recebe energia elétrica de uma fonte de corrente alternada (CA). O secundário (verde) alimenta a instalação, representada pela sua resistência equivalente. Entre os dois enrolamentos existe um núcleo magnético que estabelece o acoplamento entre eles. Não existe ligação elétrica direta entre os dois circuitos no modelo desenhado.

- No primário conhecemos a corrente eficaz $I_P$; no secundário conhecemos a tensão eficaz $V_S$ e a resistência da carga $R_{eq}$.
- 🟧 [1], alínea a): razão entre o número de espiras do primário e do secundário, $N_P/N_S$ = ?.
- 🟧 [2], alínea b): corrente eficaz no secundário, $I_S$ = ?.

O desenho é simbólico: o número de arcos não corresponde ao número real de espiras, que não é fornecido. A fonte CA e o núcleo representam o modelo de transformador convencional da sebenta. Não são indicados sentidos instantâneos das correntes, pois os valores dados são eficazes e não instantâneos. Não foi necessário conhecer o material ou as dimensões do núcleo.

## 2. Fundamentação exclusivamente a partir do enunciado

**Matéria:** Temática 3 — Transformador ideal; Temática 2 — Lei de Ohm.

Antes de procurar uma fórmula, identificamos o que o enunciado efetivamente nos diz.

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um transformador suposto ideal» | Modelo ideal: não há perdas de potência nem fluxo de dispersão no modelo | Autoriza a relação inversa entre as correntes e os números de espiras do transformador ideal. |
| «apresenta uma tensão de 230 V no secundário» | ✅ (1) $V_S=230\ \mathrm{V}$ | É a tensão à qual está submetida a carga ligada ao secundário; permite aplicar a Lei de Ohm nessa carga. |
| «alimenta uma instalação elétrica puramente resistiva, cuja resistência equivalente é de 4,4 Ω» | ✅ (2) $R_{eq}=4,4\ \Omega$ | Permite representar a instalação por uma única resistência equivalente e relacionar a sua tensão com a corrente. Não precisamos de calcular uma associação de resistências. |
| «a corrente medida no primário é de 2 A» | ✅ (3) $I_P=2\ \mathrm{A}$ | Permite relacionar a corrente do secundário com a do primário através da razão de espiras. |
| «considere os valores referidos como valores eficazes» | ✅ (4) As tensões e as correntes referem-se a valores eficazes (RMS); não é fornecido um valor numérico adicional. | As relações serão aplicadas a valores eficazes coerentes; não é necessário converter para valores máximos ou instantâneos. |
| «Calcule a razão entre o número de espiras do primário e do secundário.» | 🟧 [1] $N_P/N_S$ = a calcular | A razão pode ser obtida a partir das correntes dos dois enrolamentos. |
| «Qual a corrente no secundário?» | 🟧 [2] $I_S$ = a calcular | A Lei de Ohm e a relação entre correntes e espiras permitem determinar a corrente que atravessa a carga. |

### 2.1. Conceitos essenciais confirmados nas sebentas

As páginas indicadas são as páginas físicas dos PDF; o número do diapositivo é o que aparece na sebenta.

| Fonte | Conceito confirmado | Aplicação ao exercício |
|---|---|---|
| `Aula 4_5.pdf`, p. 1, diapositivo 3 | A intensidade de corrente representa a taxa de passagem de carga elétrica; a unidade SI é o ampere. | Interpretar $I_P$ e $I_S$. |
| `Aula 4_5.pdf`, p. 2, diapositivos 5 e 6 | Lei de Ohm e relação entre diferença de potencial, resistência e corrente. | Relacionar a tensão do secundário com a corrente da instalação resistiva. |
| `aula_6_7.pdf`, p. 7, diapositivo 28 | No transformador ideal, o fluxo magnético é comum aos enrolamentos e a potência no primário é igual à do secundário. O diapositivo apresenta as relações entre tensão, corrente e espiras. | Justificar fisicamente a relação inversa entre corrente e número de espiras. |

**O que é uma espira?** Uma volta do fio condutor que constitui um enrolamento. $N_P$ é o número de voltas no primário e $N_S$ o número de voltas no secundário.

**O que é uma tensão eficaz?** É o valor de tensão que, aplicado à mesma resistência em corrente contínua, produziria a mesma potência média dissipada. A corrente eficaz tem interpretação análoga. O enunciado já fornece os valores eficazes; não se aplica qualquer fator de conversão.

**O que significa carga puramente resistiva?** A instalação comporta-se como uma resistência, sem efeitos reativos no modelo. A sua tensão e a sua corrente estão em fase. Assim, a Lei de Ohm é aplicável diretamente aos valores eficazes.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou condição de modelação | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Transformador ideal, sem perdas e com acoplamento magnético ideal. É uma condição explícita, não uma hipótese inventada. | «transformador suposto ideal» | Aplicar as relações ideais entre espiras, correntes e tensões. |
| (Y) | Carga puramente resistiva de resistência equivalente constante. A natureza resistiva é explícita; a resistência indicada é usada nas condições de funcionamento. | «puramente resistiva», 4,4 Ω | Aplicar a Lei de Ohm à carga usando valores eficazes. |
| (Z) | Instalação ligada aos terminais do secundário, sem impedância adicional relevante nas ligações. | O transformador alimenta a instalação; não são indicadas outras impedâncias. | Identificar a tensão da carga com $V_S$ e a corrente da carga com $I_S$. |
| (W) | Funcionamento convencional em corrente alternada, com valores eficazes coerentes. | Trata-se de um transformador e o enunciado especifica valores eficazes. | Interpretar as relações do transformador ideal, sem atribuir sentidos instantâneos às correntes. |

**Dados indeterminados:** $N_P$ e $N_S$ individualmente, tensão do primário $V_P$, frequência e dimensões do núcleo. Nenhum deles é necessário para resolver as duas alíneas. Não se assume um número de espiras específico. A tensão primária poderia ser deduzida posteriormente da razão de tensões, mas não é pedida.

## 4. Fórmulas do formulário, unidades SI e incógnitas

Usamos apenas as fórmulas físicas presentes em `Formulário.pdf`, página física 1. Os rearranjos apresentados são operações algébricas sobre essas fórmulas, não novas leis físicas.

### 4.1. Fórmula F1 — Lei de Ohm

**Expressão original do formulário (p. 1):**

$$V=R\,I$$

**Justificação:** a tensão de 230 V ✅ (1) está aplicada à instalação de resistência equivalente 4,4 Ω ✅ (2). Como a instalação é puramente resistiva e os valores são eficazes ✅ (4), podemos utilizar a Lei de Ohm nas condições (Y), (Z) e (W). A aplicação ao secundário é:

$$V_S=R_{eq}I_S$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ (aqui $V_S$) | Tensão elétrica eficaz | V (volt) |
| $R$ (aqui $R_{eq}$) | Resistência elétrica equivalente | $\Omega$ (ohm) |
| $I$ (aqui $I_S$) | Intensidade eficaz da corrente | A (ampere) |

**Tabela de aplicação (antes do cálculo):**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_S$ | V | V | 230, ✅ (1) |
| $R_{eq}$ | Ω | Ω | 4,4, ✅ (2) |
| $I_S$ | A | A | 🟧 [2] a calcular; será inicialmente isolada simbolicamente |

### 4.2. Fórmula F2 — Relação entre correntes e números de espiras

**Expressão original do formulário (p. 1):**

$$\frac{i_P}{i_S}=\frac{N_S}{N_P}$$

O formulário utiliza a letra minúscula $i$ nesta relação. Neste exercício adotaremos $I_P$ e $I_S$ para os valores eficazes, de acordo com ✅ (4). A relação ideal também se aplica a esses valores, pelo que:

$$\frac{I_P}{I_S}=\frac{N_S}{N_P}$$

**Justificação:** o enunciado estabelece um transformador ideal, fornece a corrente do primário ✅ (3) e pede a razão entre as espiras. A carga resistiva ✅ (2) e a tensão do secundário ✅ (1) permitem eliminar a corrente desconhecida através de F1. Aplicam-se (X), (Z) e (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $i_P$, $I_P$ | Corrente no primário; $I_P$ representa o valor eficaz | A |
| $i_S$, $I_S$ | Corrente no secundário; $I_S$ representa o valor eficaz | A |
| $N_P$ | Número de espiras no primário | 1 (adimensional) |
| $N_S$ | Número de espiras no secundário | 1 (adimensional) |
| $n=N_P/N_S$ | Razão de espiras pedida; abreviatura algébrica adotada | 1 (adimensional) |

**Tabela de aplicação (antes do cálculo):**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I_P$ | A | A | 2, ✅ (3) |
| $I_S$ | A | A | 🟧 [2] a calcular |
| $N_P$ | 1 | 1 | Indeterminado individualmente |
| $N_S$ | 1 | 1 | Indeterminado individualmente |
| $n$ | 1 | 1 | 🟧 [1] a calcular |

**Cuidado com a ordem da fração:** a expressão original contém $N_S/N_P$, mas a alínea a) pede $N_P/N_S$. Teremos de inverter ambos os membros. Não devemos inverter apenas um membro de uma igualdade.

### 4.3. Ordem de cálculo

Para respeitar a ordem das alíneas, na alínea a) eliminaremos $I_S$ por substituição algébrica, sem calcular primeiro o seu valor numérico.

| Referência | Objetivo | Dependências |
|---|---|---|
| 🟧 [1] | Razão $n=N_P/N_S$ — resposta a) | F1 + F2, ✅ (1), (2), (3), (4) |
| 🟧 [2] | Corrente eficaz $I_S$ — resposta b) | F2, resultado [1] sem arredondamento, ✅ (3) |

## 5. Tabelas por objeto e conversões

### 5.1. Enrolamento primário

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Corrente eficaz | $I_P$ | ✅ (3) 2 A | Já está no SI | 2 A |
| Número de espiras | $N_P$ | Não indicado | Nenhuma possível individualmente | Indeterminado |

### 5.2. Enrolamento secundário

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Tensão eficaz | $V_S$ | ✅ (1) 230 V | Já está no SI | 230 V |
| Corrente eficaz | $I_S$ | 🟧 [2] | F2, depois de [1] | A calcular |
| Número de espiras | $N_S$ | Não indicado | Nenhuma possível individualmente | Indeterminado |

### 5.3. Instalação elétrica — carga

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência equivalente | $R_{eq}$ | ✅ (2) 4,4 Ω | Já está no SI | 4,4 Ω |
| Tensão eficaz na carga | $V_S$ | ✅ (1), (Z) | Igual à tensão nos terminais secundários | 230 V |
| Corrente eficaz na carga | $I_S$ | (Z), 🟧 [2] | Igual à corrente do secundário | A calcular |

### 5.4. Transformador completo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Razão de espiras | $n=N_P/N_S$ | 🟧 [1] | Combinar F1 e F2 | A calcular |
| Tipo de valores | — | ✅ (4) | Não converter para valores máximos | Eficazes |

Não há conversões de unidades numéricas a efetuar: V, Ω e A são unidades SI. As contagens e a razão de espiras são adimensionais.

---

## 6. Resolução passo a passo

## Alínea a) — Calcular a razão entre o número de espiras do primário e do secundário

### 🟧 [1] Determinar $n=N_P/N_S$

**Objetivo:** obter a razão de espiras diretamente dos dados do enunciado, sem necessitar dos números de espiras individuais nem de conhecer antecipadamente a resposta da alínea b).

#### 1.º — Fórmulas originais

`Formulário.pdf`, p. 1:

$$\boxed{V=RI}\qquad\text{(F1)}$$

$$\boxed{\frac{i_P}{i_S}=\frac{N_S}{N_P}}\qquad\text{(F2)}$$

Aplicam-se ✅ (1), (2), (3), (4) e as condições (X), (Y), (Z), (W).

Aplicando F1 à carga ligada ao secundário:

$$V_S=R_{eq}I_S$$

Dividimos ambos os membros por $R_{eq}$, que é diferente de zero:

$$I_S=\frac{V_S}{R_{eq}}$$

Neste momento apenas isolámos simbolicamente a corrente. O seu valor ainda está **a calcular**.

Aplicando F2 aos valores eficazes:

$$\frac{I_P}{I_S}=\frac{N_S}{N_P}$$

Invertendo ambos os membros, não nulos nas condições do problema:

$$\frac{I_S}{I_P}=\frac{N_P}{N_S}$$

Definindo $n=N_P/N_S$, obtemos:

$$n=\frac{I_S}{I_P}$$

Substituindo a expressão de $I_S$ deduzida de F1:

$$n=\frac{\frac{V_S}{R_{eq}}}{I_P}$$

Simplificando a fração:

$$\boxed{n=\frac{V_S}{R_{eq}I_P}}$$

Esta última expressão não é uma nova fórmula física: é uma dedução algébrica de F1 e F2 do formulário.

#### 2.º — Valores e respetivas origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n$ | 1 | 1 | 🟧 [1] a calcular |
| $N_P$ | 1 | 1 | Indeterminado individualmente; apenas a razão é pedida |
| $N_S$ | 1 | 1 | Indeterminado individualmente; apenas a razão é pedida |
| $I_S$ | A | A | 🟧 [2] a calcular; eliminado por substituição simbólica |
| $V_S$ | V | V | 230, ✅ (1) |
| $R_{eq}$ | Ω | Ω | 4,4, ✅ (2) |
| $I_P$ | A | A | 2, ✅ (3) |

#### 3.º — Substituição com unidades

$$n=\frac{230\ \mathrm{V}}{(4,4\ \Omega)(2\ \mathrm{A})}$$

#### 4.º — Cálculos

Primeiro calculamos o denominador:

$$n=\frac{230\ \mathrm{V}}{8,8\ \Omega\cdot\mathrm{A}}$$

Da Lei de Ohm, $\Omega\cdot\mathrm{A}=\mathrm{V}$. As unidades de tensão cancelam-se:

$$n=\frac{230}{8,8}\frac{\mathrm{V}}{\mathrm{V}}$$

$$n=\frac{575}{22}=26,136363636\ldots$$

A razão não tem unidade, pois divide duas contagens de espiras.

#### 5.º — Resultado [1] e interpretação

$$\boxed{\frac{N_P}{N_S}=26,136363636\ldots\approx26}$$

O enrolamento primário tem aproximadamente 26 vezes o número de espiras do secundário. Como a razão é superior a 1, o transformador é redutor de tensão e elevador de corrente no modelo ideal da sebenta. Isto não significa que cria energia: a potência é conservada no modelo ideal.

#### 6.º — Ligação ao próximo passo

O resultado [1] permite usar diretamente a relação F2 para obter a corrente secundária. Para evitar erros acumulados, guardamos a fração exata $575/22$ obtida com os dados fornecidos, em vez de utilizar o valor arredondado 26.

### Resposta final da alínea a)

> **🟧 [1] $N_P/N_S\approx26$ (adimensional).**
>
> Professor: 26. O resultado coincide após arredondamento à unidade.

---

## Alínea b) — Calcular a corrente no secundário

### 🟧 [2] Determinar $I_S$

**Objetivo:** calcular a intensidade eficaz de corrente que atravessa o secundário e a carga resistiva.

#### 1.º — Fórmula original

`Formulário.pdf`, p. 1:

$$\boxed{\frac{i_P}{i_S}=\frac{N_S}{N_P}}\qquad\text{(F2)}$$

Aplicação justificada por ✅ (3), ✅ (4), [1] e (X), (Z), (W).

Em valores eficazes, invertendo os dois membros da igualdade:

$$\frac{I_S}{I_P}=\frac{N_P}{N_S}$$

Multiplicando ambos os membros por $I_P$:

$$I_S=I_P\frac{N_P}{N_S}$$

Como $n=N_P/N_S$:

$$\boxed{I_S=nI_P}$$

#### 2.º — Valores e respetivas origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_S$ | A | A | 🟧 [2] a calcular |
| $I_P$ | A | A | 2, ✅ (3) |
| $N_P$ | 1 | 1 | Indeterminado individualmente |
| $N_S$ | 1 | 1 | Indeterminado individualmente |
| $n=N_P/N_S$ | 1 | 1 | $575/22=26,136363636\ldots$, 🟧 [1] |

#### 3.º — Substituição com unidades

$$I_S=\frac{575}{22}\times2\ \mathrm{A}$$

#### 4.º — Cálculos

$$I_S=\frac{1150}{22}\ \mathrm{A}$$

$$I_S=\frac{575}{11}\ \mathrm{A}$$

$$I_S=52,272727272\ldots\ \mathrm{A}$$

#### 5.º — Resultado [2] e interpretação

$$\boxed{I_S\approx52\ \mathrm{A}}$$

A corrente eficaz no secundário é superior à corrente eficaz no primário, como esperado para este transformador ideal. O valor positivo representa uma intensidade eficaz, não um sentido instantâneo da corrente alternada.

#### 6.º — Ligação à verificação

Podemos agora substituir [2] diretamente na Lei de Ohm, para verificar se a corrente produz a tensão indicada no enunciado.

### Resposta final da alínea b)

> **🟧 [2] $I_S\approx52\ \mathrm{A}$ (valor eficaz).**
>
> Professor: $I_S=52\ \mathrm{A}$. Coincide após arredondamento à unidade.

---

## 7. Verificação e interpretação física

### 7.1. Verificação independente da corrente pela Lei de Ohm

`Formulário.pdf`, p. 1, F1:

$$V=RI$$

Na carga, isolando $I_S$:

$$I_S=\frac{V_S}{R_{eq}}$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_S$ | A | A | [2], a confirmar independentemente pela Lei de Ohm |
| $V_S$ | V | V | 230, ✅ (1) |
| $R_{eq}$ | Ω | Ω | 4,4, ✅ (2) |

$$I_S=\frac{230\ \mathrm{V}}{4,4\ \Omega}=\frac{575}{11}\ \mathrm{A}=52,272727272\ldots\ \mathrm{A}$$

A unidade é A porque $\Omega=\mathrm{V}/\mathrm{A}$, de acordo com F1. O resultado confirma exatamente [2], antes de arredondar.

### 7.2. Verificação da razão e da coerência física

- F2 estabelece que a razão das correntes é inversa da razão das espiras na ordem primário/secundário. Como $I_S>I_P$, devemos obter $N_P>N_S$. O resultado [1] satisfaz esta condição.
- O diapositivo 28 da aula 6/7 (p. 7) explica que a potência do primário é igual à do secundário no modelo ideal. A elevação de corrente é acompanhada de redução da tensão; o transformador não multiplica a potência.
- A instalação é resistiva, pelo que a aplicação de F1 aos valores eficazes é coerente com o modelo.
- O esquema mostra apenas a topologia do circuito; não pretende representar a proporção real dos enrolamentos.

### 7.3. Arredondamento e comparação com o professor

| Alínea | Resultado sem arredondar | Resposta do professor | Conclusão |
|---|---|---|---|
| a) | $26,136363636\ldots$ | 26 | Coincide à unidade |
| b) | $52,272727272\ldots\ \mathrm{A}$ | 52 A | Coincide à unidade |

Mantivemos as frações exatas durante a resolução. O enunciado não especifica uma regra de arredondamento; apresentamos os resultados não arredondados e os valores aproximados à unidade, tal como na solução fornecida. A notação «2 A» não explicita a precisão da medição; não presumimos uma incerteza de medição adicional.

### 7.4. Estratégia alternativa para o exame

Embora a alínea a) seja apresentada primeiro, também seria correto calcular a corrente do secundário pela Lei de Ohm (como na verificação de 7.1) e depois calcular a razão de espiras pela F2 invertida. Aqui optámos por eliminar simbolicamente a corrente na alínea a), para manter a ordem do enunciado e das incógnitas.

## 8. Resumo para o exame

| Pergunta | O que devo saber |
|---|---|
| Matéria? | «transformador suposto ideal» → transformador ideal; «puramente resistiva» → Lei de Ohm. |
| Fórmulas? | F1: $V=RI$; F2: $i_P/i_S=N_S/N_P$. Ambas na p. 1 do formulário. |
| Hipóteses? | (X) transformador ideal; (Y) carga resistiva; (Z) ligação direta da carga; (W) valores eficazes em CA. |
| Resposta a)? | [1] $N_P/N_S=26,13636\ldots\approx26$. |
| Resposta b)? | [2] $I_S=52,27272\ldots\ \mathrm{A}\approx52\ \mathrm{A}$. |
| O que memorizar? | A razão de espiras na ordem P/S corresponde à razão de correntes na ordem S/P. Aplicar a Lei de Ohm na carga. |

**Erros frequentes:** trocar primário com secundário; usar a relação de correntes sem inverter a fração pedida; aplicar 230 V ao primário quando pertence ao secundário; converter valores eficazes para máximos sem necessidade; arredondar a razão de espiras antes de terminar os cálculos.

## 9. Fontes e utilização no VS Code

- `Formulário.pdf`, p. 1: Lei de Ohm e relação de correntes/espiras do transformador ideal.
- `Aula 4_5.pdf`, p. 1 (diapositivo 3) e p. 2 (diapositivos 5–6).
- `aula_6_7.pdf`, p. 7 (diapositivo 28, Transformador Ideal).

O esquema é original e está incluído no ZIP com o nome `Esquema_Exercicio.png`. Extraia os dois ficheiros para a mesma pasta, abra este Markdown no VS Code e pressione **Ctrl + Shift + V**. As expressões matemáticas utilizam delimitadores LaTeX `$...$` e `$$...$$`. Se não forem renderizadas, confirme se a opção de matemática da pré-visualização Markdown está ativa (`markdown.math.enabled`).
