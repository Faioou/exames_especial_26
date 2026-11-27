![alt text](image-44.png)
![alt text](image-43.png)

A figura representa **dois estados de funcionamento da mesma lâmpada**, não duas lâmpadas ligadas simultaneamente. Os sentidos das correntes e a alimentação contínua desenhada são ilustrativos. Os índices 1 e 2 identificam o regime nominal e o regime de corrente reduzida, respetivamente.

**Matéria:** circuitos elétricos, potência, lei de Ohm e efeito de Joule — aulas 4 e 5.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «60 W, 120 V» | ✅ (1) $P_n=60\,\mathrm W$; ✅ (2) $V_n=120\,\mathrm V$. Valores nominais inscritos pelo fabricante. | Potência e tensão permitem relacionar a corrente através de $P=VI$. |
| «Qual o significado destes valores?» | Interpretar os valores nominais, não calcular ainda a corrente. | A definição $P=\Delta E/\Delta t$ explica o significado de watt. |
| «Se os terminais forem ligados a 120 V» | ✅ (3) $V_1=120\,\mathrm V$, igual à tensão nominal. | Nas condições nominais, $P_1=P_n$. A lei de Ohm permite determinar a resistência nesse ponto. |
| «qual a intensidade da corrente que atravessa o filamento? Qual a resistência do filamento?» | 🟧 [1] $I_1$ e 🟧 [2] $R_1$, a calcular. | Primeiro $P=VI$; depois $V=RI$. |
| «a corrente que atravessa o filamento seja 0,25 A» | ✅ (4) $I_2=0,25\,\mathrm A$. A nova tensão não é dada. | A potência pode ser obtida de $P=VI$ e $V=RI$ se a resistência neste regime for conhecida. |
| «qual a potência elétrica dissipa? Qual a resistência do filamento?» | 🟧 [3] $R_2$, 🟧 [4] $V_2$ (intermédia), 🟧 [5] $P_2$, a calcular ou determinar condicionalmente. | É necessário avaliar se se pode reutilizar a resistência nominal. |

**Atenção:** a inscrição de 120 V não significa que a lâmpada se encontre sempre submetida a 120 V; a inscrição de 60 W não significa que dissipe sempre 60 W. São valores associados ao funcionamento nominal.

### Conceitos das sebentas

- **Aula 4_5.pdf, página 2, diapositivos 5 e 6:** lei de Ohm a temperatura constante; a resistência é a razão entre a diferença de potencial e a corrente.
- **Página 2, diapositivo 7:** a resistividade de um material varia quando varia a temperatura. Assim, a resistência de um filamento real não tem necessariamente o mesmo valor em dois regimes de funcionamento.
- **Página 2, diapositivo 8:** efeito de Joule, potência elétrica $P=VI$ e expressões deduzidas para um elemento resistivo; $1\,\mathrm W=1\,\mathrm J/\mathrm s$.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Funcionamento estabilizado à tensão nominal na alínea b). | Os valores inscritos pelo fabricante caracterizam o regime nominal. | Usar $P_1=60\,\mathrm W$ quando $V_1=120\,\mathrm V$. |
| (Y) | Filamento tratado como carga resistiva, com tensão e corrente contínuas ou valores eficazes de uma carga puramente resistiva. | O enunciado refere um filamento e a sua resistência; não menciona efeitos reativos. | Aplicar $P=VI$ e $V=RI$ aos valores indicados. |
| (Z) | Na resolução escolar da alínea c), admitir $R_2=R_1$, isto é, resistência constante. | É uma simplificação de modelo, não uma propriedade garantida de uma lâmpada real. | Obter uma resposta numérica para a alínea c) a partir dos dados disponíveis. |

**Limitação importante:** o enunciado não afirma que o filamento é óhmico com resistência constante entre os dois regimes. A sebenta, diapositivos 5 e 7, explica a dependência da resistência em relação à temperatura. Sem (Z), falta conhecer a nova tensão ou resistência, ou a característica corrente–tensão. Não se deve assumir que (Z) é um facto fornecido pelo professor. A solução de 15 W impressa é compatível com essa hipótese.

## 4. Fórmulas do formulário e unidades SI

Todas as fórmulas físicas de partida seguintes foram confirmadas no **Formulário.pdf, página 1**. As demais expressões serão deduzidas algebricamente destas.

### Fórmula F1 — Definição da potência

$$P=\frac{\Delta E}{\Delta t}$$

**Justificação:** «60 W» ✅ (1) é uma potência nominal. Permite interpretar a energia transformada por unidade de tempo. Hipótese (X) para a aplicação nominal.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $P$ | Potência | W = J/s |
| $\Delta E$ | Energia transformada durante o intervalo | J |
| $\Delta t$ | Intervalo de tempo | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $P$ | W | W | 60, ✅ (1), no regime nominal |
| $\Delta t$ | s | s | 1, escolha conveniente para interpretar a inscrição |
| $\Delta E$ | J | J | A calcular se se quiser a energia nesse intervalo |

### Fórmula F2 — Potência elétrica

$$P=VI$$

**Justificação:** ✅ (1), (2), (3) fornecem a potência e a tensão nominais; ✅ (4) fornece a corrente no segundo regime. Hipóteses (X), (Y) e, para obter o valor numérico na alínea c), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $P$ | Potência elétrica absorvida/dissipada | W |
| $V$ | Diferença de potencial nos terminais | V |
| $I$ | Intensidade da corrente | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $P_1$ | W | W | 60, ✅ (1), hipótese (X) |
| $V_1$ | V | V | 120, ✅ (3) |
| $I_1$ | A | A | A calcular [1] |
| $P_2$ | W | W | A calcular [5], condicionada a (Z) |
| $V_2$ | V | V | A calcular [4], condicionada a (Z) |
| $I_2$ | A | A | 0,25, ✅ (4) |

### Fórmula F3 — Lei de Ohm / resistência no ponto de funcionamento

$$V=RI$$

**Justificação:** o enunciado pede a resistência do filamento e fornece a tensão no primeiro estado e a corrente no segundo estado. ✅ (3), (4). No ponto de funcionamento usamos a razão $R=V/I$; a mesma resistência em dois estados exige (Z). Consulte a sebenta, p. 2, diapositivos 5–7.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial | V |
| $R$ | Resistência elétrica | $\Omega$ = V/A |
| $I$ | Intensidade da corrente | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_1$ | V | V | 120, ✅ (3) |
| $I_1$ | A | A | A calcular [1] |
| $R_1$ | $\Omega$ | $\Omega$ | A calcular [2] |
| $V_2$ | V | V | A calcular [4] |
| $I_2$ | A | A | 0,25, ✅ (4) |
| $R_2$ | $\Omega$ | $\Omega$ | A determinar [3], sob (Z) |

**Dedução útil para o efeito de Joule:** substituindo $V=RI$ na potência $P=VI$:

$$P=(RI)I=RI^2$$

Não é uma nova fórmula física importada: resulta de F2 e F3, e é também apresentada na sebenta, página 2, diapositivo 8.

## 5. Organização por objeto e estado de funcionamento

### 5.1. Lâmpada — inscrição do fabricante

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potência nominal | $P_n$ | 60 W ✅ (1) | Já em SI | 60 W |
| Tensão nominal | $V_n$ | 120 V ✅ (2) | Já em SI | 120 V |

### 5.2. Filamento a 120 V — alínea b)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Tensão | $V_1$ | 120 V ✅ (3) | Já em SI | 120 V |
| Potência | $P_1$ | ✅ (1), (X) | Igual à potência nominal | 60 W |
| Corrente | $I_1$ | [1] | $P_1/V_1$ | A calcular |
| Resistência | $R_1$ | [2] | $V_1/I_1$ | A calcular |

### 5.3. Mesmo filamento a 0,25 A — alínea c)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Corrente | $I_2$ | 0,25 A ✅ (4) | Já em SI | 0,25 A |
| Resistência | $R_2$ | [3], (Z) | Igualar condicionalmente a $R_1$ | A determinar |
| Tensão | $V_2$ | [4] | $R_2 I_2$ | A calcular |
| Potência | $P_2$ | [5] | $V_2 I_2$ | A calcular |

Não há conversões obrigatórias de unidades: W, V, A e $\Omega$ são unidades SI. Todos os cálculos usam estas unidades.

## 6. Resolução passo a passo

### Alínea a) — Significado dos valores inscritos na lâmpada

**Fórmula original F1 — Formulário.pdf, p. 1:**

$$P=\frac{\Delta E}{\Delta t}$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $P_n$ | 60 | W | ✅ (1) |
| $\Delta t$ | 1 | s | Escolha conveniente para interpretar a unidade W |
| $\Delta E$ | A calcular (interpretação) | J | F1 |

Isolando a energia e substituindo:

$$\Delta E=P_n\Delta t=(60\,\mathrm W)(1\,\mathrm s)=60\,\mathrm J$$

A energia elétrica é transformada principalmente em calor e, numa lâmpada incandescente, também em luz. Os 60 W referem-se à potência elétrica total, não apenas à potência luminosa.

**Resposta a):** 120 V é a tensão nominal de funcionamento; 60 W é a potência elétrica consumida pela lâmpada quando funciona nas condições nominais. Nesse regime transforma 60 J de energia elétrica por segundo.

**Comparação com o professor:** a resposta impressa «(a) 0,50 A; (b) 240 Ω; (c) 15 W» parece ter deslocado as etiquetas: os 0,50 A e os 240 Ω respondem ambos à alínea b). A interpretação solicitada na alínea a) não aparece na lista impressa.

### Alínea b) — Corrente e resistência à tensão de 120 V

#### 🟧 [1] Determinar a intensidade da corrente nominal

**Objetivo:** determinar a corrente que atravessa o filamento quando funciona a 120 V.

**Fórmula original F2 — Formulário.pdf, p. 1:**

$$P=VI$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $P_1$ | 60 | W | ✅ (1), (X) |
| $V_1$ | 120 | V | ✅ (3) |
| $I_1$ | A calcular | A | [1] |

Isolamos $I_1$, dividindo ambos os membros por $V_1\ne0$:

$$I_1=\frac{P_1}{V_1}$$

**Substituição e cálculo:**

$$I_1=\frac{60\,\mathrm W}{120\,\mathrm V}=\frac{60}{120}\,\mathrm A$$

$$\boxed{I_1=0,50\,\mathrm A}\qquad [1]$$

A corrente nominal é de 0,50 A. Usamos esse valor no passo seguinte para determinar a resistência do filamento neste regime.

#### 🟧 [2] Determinar a resistência nominal do filamento

**Fórmula original F3 — Formulário.pdf, p. 1:**

$$V=RI$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $V_1$ | 120 | V | ✅ (3) |
| $I_1$ | 0,50 | A | [1] |
| $R_1$ | A calcular | $\Omega$ | [2] |

Isolamos a resistência:

$$R_1=\frac{V_1}{I_1}$$

**Substituição e cálculo:**

$$R_1=\frac{120\,\mathrm V}{0,50\,\mathrm A}=240\,\mathrm{V/A}$$

$$\boxed{R_1=240\,\Omega}\qquad [2]$$

É a resistência no ponto nominal, não necessariamente a resistência a qualquer temperatura.

**Resposta b):** $\boxed{I_1=0,50\,\mathrm A;\quad R_1=240\,\Omega}$.

**Comparação com o professor:** os dois valores coincidem com os apresentados, apesar das etiquetas deslocadas.

### Alínea c) — Potência e resistência quando a corrente é 0,25 A

A corrente foi reduzida para metade da nominal. Isso, por si só, não demonstra que a resistência se mantém constante. Vamos apresentar a solução escolar sob a hipótese (Z) e, depois, a solução geral sem essa hipótese.

#### 🟧 [3] Determinar a resistência no segundo regime (solução condicionada)

**Fórmula original F3 — Formulário.pdf, p. 1:**

$$V=RI$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R_1$ | 240 | $\Omega$ | [2] |
| $R_2$ | A determinar | $\Omega$ | [3], hipótese (Z) |
| $I_2$ | 0,25 | A | ✅ (4) |
| $V_2$ | A calcular | V | [4] |

O enunciado não fornece $V_2$, pelo que não podemos calcular diretamente $R_2=V_2/I_2$. No modelo de resistência constante (Z), a igualdade é uma hipótese e não uma conclusão da lei de Ohm:

$$R_2=R_1=240\,\Omega$$

$$\boxed{R_2=240\,\Omega\quad\text{se (Z)}}\qquad [3]$$

Já podemos calcular a tensão necessária para que circule a corrente de 0,25 A.

#### 🟧 [4] Determinar a nova tensão nos terminais

**Fórmula original F3 — Formulário.pdf, p. 1:**

$$V=RI$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $V_2$ | A calcular | V | [4] |
| $R_2$ | 240 | $\Omega$ | [3], (Z) |
| $I_2$ | 0,25 | A | ✅ (4) |

**Substituição e cálculo:**

$$V_2=(240\,\Omega)(0,25\,\mathrm A)=60\,\mathrm V$$

$$\boxed{V_2=60\,\mathrm V\quad\text{se (Z)}}\qquad [4]$$

A tensão calculada é metade da nominal apenas no modelo de resistência constante. Esta tensão será usada na potência.

#### 🟧 [5] Determinar a potência dissipada

**Fórmula original F2 — Formulário.pdf, p. 1:**

$$P=VI$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $P_2$ | A calcular | W | [5] |
| $V_2$ | 60 | V | [4], (Z) |
| $I_2$ | 0,25 | A | ✅ (4) |

**Substituição e cálculo:**

$$P_2=(60\,\mathrm V)(0,25\,\mathrm A)=15\,\mathrm W$$

$$\boxed{P_2=15\,\mathrm W\quad\text{se (Z)}}\qquad [5]$$

**Resposta c), no modelo escolar de resistência constante:**

$$\boxed{P_2=15\,\mathrm W;\qquad R_2=240\,\Omega}$$

**Sem a hipótese (Z):** partindo de F2 e F3, obtemos apenas

$$V_2=(0,25\,\mathrm A)R_2$$

$$P_2=(0,25\,\mathrm A)^2 R_2=(0,0625\,\mathrm{A^2})R_2$$

O valor de $R_2$ é desconhecido, logo a potência também. Um filamento metálico real pode arrefecer quando a potência diminui e alterar a sua resistência; a sebenta não fornece uma característica do filamento desta lâmpada que permita calcular essa alteração. Não há resposta numérica única sem uma hipótese adicional.

**Comparação com o professor:** os 15 W coincidem com a resposta impressa sob (Z). A resistência de 240 Ω na alínea c) decorre da mesma hipótese e não foi explicitamente apresentada na solução impressa.

## 7. Verificação e interpretação física

### 7.1. Verificação independente da potência

Partimos novamente de F2 e F3 (Formulário, p. 1):

$$P=VI=(RI)I=RI^2$$

| Símbolo | Unidade | Estado 1 | Estado 2, sob (Z) |
|---|---|---|---|
| $R$ | $\Omega$ | 240 [2] | 240 [3] |
| $I$ | A | 0,50 [1] | 0,25 ✅ (4) |
| $P$ | W | A confirmar | A confirmar |

$$P_1=(240\,\Omega)(0,50\,\mathrm A)^2=240\times0,25\,\mathrm W=60\,\mathrm W$$

$$P_2=(240\,\Omega)(0,25\,\mathrm A)^2=240\times0,0625\,\mathrm W=15\,\mathrm W$$

A potência inicial reproduz a inscrição da lâmpada. A potência final reproduz [5]. Sob (Z), dividindo as duas expressões, a resistência cancela-se:

$$\frac{P_2}{P_1}=\frac{RI_2^2}{RI_1^2}=\left(\frac{0,25}{0,50}\right)^2=\frac14$$

Assim, **reduzir a corrente para metade reduz a potência para um quarto**, se a resistência não mudar. Não confundir com reduzir a potência para metade.

### 7.2. Verificação dimensional e física

| Grandeza | Verificação | Unidade correta |
|---|---|---|
| Corrente | $\mathrm W/\mathrm V$ | A |
| Resistência | $\mathrm V/\mathrm A$ | $\Omega$ |
| Tensão | $\Omega\,\mathrm A$ | V |
| Potência | $\mathrm V\,\mathrm A=\Omega\,\mathrm A^2$ | W |

Todos os resultados de intensidade, resistência e potência são positivos. A energia elétrica absorvida pela lâmpada é transformada, principalmente em calor e também em luz. A verificação matemática é coerente com o esboço e com as hipóteses; não demonstra experimentalmente que a resistência é constante.

## 8. Resumo para o exame

| Pergunta | O que identificar |
|---|---|
| Matéria? | «60 W, 120 V», «corrente», «filamento», «potência ... dissipa»: potência elétrica, lei de Ohm e efeito de Joule. |
| Fórmulas? | $P=\Delta E/\Delta t$ para interpretar watt; $P=VI$ para calcular corrente e potência; $V=RI$ para determinar resistência e tensão. Todas no Formulário.pdf, p. 1. |
| Hipóteses? | (X) regime nominal, (Y) carga resistiva, (Z) resistência constante na alínea c), explicitamente condicionada. |
| Respostas? | a) 60 W a 120 V, ou seja, 60 J/s no regime nominal; b) 0,50 A e 240 Ω; c) 15 W e 240 Ω sob (Z). Sem (Z), c) indeterminada numericamente. |
| O que memorizar? | Valores nominais só se aplicam ao regime nominal. Não manter a potência nem a tensão nominal automaticamente. A potência é proporcional ao quadrado da corrente apenas para resistência constante. Uma lâmpada real pode mudar de resistência com a temperatura. |

**Fontes consultadas:** Formulário.pdf, p. 1; Aula 4_5.pdf, p. 2, diapositivos 5, 6, 7 e 8. O enunciado e a solução impressa foram fornecidos na imagem do exercício.
