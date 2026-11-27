![alt text](image-29.png)
![alt text](image-28.png)

**Física Aplicada — Temática 2: circuitos elétricos em corrente contínua.**

O objetivo é determinar a resistência que se deve colocar em série com o LED para limitar a corrente elétrica. O esquema foi reconstruído a partir do texto: a figura do enunciado apresenta a característica do díodo, não a montagem completa.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um LED foi montado no interior de um automóvel como indicador do alarme.» | LED: díodo emissor de luz; componente polarizado. | Identifica a carga elétrica; não justifica, por si só, aplicar-lhe a lei de Ohm. |
| «A bateria do carro fornece 12 V» | ✅ (1) $V_s=12\ \mathrm{V}$, tensão fornecida pela bateria. | Numa malha fechada, a tensão da fonte é repartida pelos componentes; lei das malhas de Kirchhoff. |
| «o LED requer uma corrente máxima de 10 mA para funcionar corretamente» | ✅ (2) $I_{\max}=10\ \mathrm{mA}$, limite da corrente no LED. | Escolher o ponto de dimensionamento $I=I_{\max}$; a mesma corrente atravessa a resistência em série. |
| «o díodo tem uma curva característica i(V) que é representada na figura» | ✅ (3) A figura indica $0,6\ \mathrm V$ na zona de início de condução; não fornece uma escala numérica adequada para ler $V$ a 10 mA. | Utilizar a característica do díodo para estimar a sua queda de tensão, não tratá-lo como uma resistência óhmica. |
| «qual o valor da resistência de proteção necessária do circuito?» | 🟧 [4] $R=?$, resistência de proteção. | Deduzir a tensão na resistência pela lei das malhas e calcular $R$ pela lei de Ohm. |

**Conceitos novos:** a corrente é o fluxo de carga elétrica; a diferença de potencial corresponde à energia transferida por unidade de carga. Um LED conduz preferencialmente quando polarizado diretamente (ânodo a potencial superior ao cátodo); o seu gráfico $i(V)$ é não linear. Uma resistência de proteção em série limita a corrente ao suportar parte da tensão fornecida. Os conceitos específicos de LED e a aproximação de tensão são interpretados a partir do componente e do gráfico do enunciado; não se invoca uma fórmula adicional para díodos.

**Base teórica confirmada nas sebentas:** `Aula 4_5.pdf`, página 2 do PDF, diapositivos 5 (Lei de Ohm) e 6 (Resistência num condutor); página 3, diapositivos 9 (Força eletromotriz), 10 (Leis de Kirchhoff) e 11 (Associação de resistências em série). O diapositivo 5 distingue materiais óhmicos, e o diapositivo 10 estabelece a soma algébrica das variações de potencial numa malha fechada e a conservação da corrente nos nós. As fórmulas físicas usadas abaixo constam da página 1 de `Formulário.pdf`.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Bateria ideal, com tensão de 12 V nos terminais, e fios de resistência desprezável. | É fornecida uma tensão, sem informação sobre resistência interna ou outros elementos. | Atribuir toda a tensão da fonte à resistência e ao LED. |
| (Y) | Resistência de proteção em série com o LED, em condução direta, regime de corrente contínua estacionário. | É a montagem que permite limitar a corrente no LED; não é descrito qualquer transiente. | Usar uma única corrente na malha e as leis de Kirchhoff. |
| (Z) | Aproximar a queda de tensão no LED a 10 mA por $V_{LED}\simeq 0,6\ \mathrm V$. | O gráfico mostra a região de subida rápida junto de 0,6 V, sem graduação quantitativa do eixo da corrente na zona de condução. | Obter o valor numérico esperado do exercício. |
| (W) | Resistência óhmica de valor constante; dimensionar para a corrente máxima permitida. | Procura-se uma resistência de proteção e o enunciado fornece um limite de corrente. | Aplicar a lei de Ohm à resistência e obter o valor de projeto mínimo no modelo adotado. |

**Limitação:** $0,6\ \mathrm V$ é o valor assinalado no gráfico, não uma leitura exata a 10 mA. Sem a curva quantitativa ou a tensão direta especificada nesse ponto, o resultado exato é indeterminado. Não se deve trocar o valor fornecido pelo gráfico por uma tensão típica de outro LED. A hipótese (Z) não é um dado direto sobre o ponto de funcionamento. A resistência calculada é uma solução de exame para a fonte nominal de 12 V; não garante, por si só, proteção num automóvel real com tensão variável e tolerâncias.

## 3. Fórmulas do formulário, símbolos e unidades SI

### 3.1. Primeira lei de Kirchhoff — lei dos nós

**Expressão original — Formulário.pdf, p. 1:**

$$\sum_i I_i=0$$

Justificação: ✅ (2) é o limite de corrente do LED e o objetivo é limitá-la com uma resistência. Sob (Y), não há ramificação; a corrente que entra num componente é a mesma que sai. Na soma algébrica, correntes que entram e que saem têm sinais opostos. Assim, $I_R=I_{LED}=I$. Sebenta: p. 3, diap. 10–11.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_i$ | Corrente orientada do ramo de índice $i$ | A |
| $\sum_i I_i$ | Soma algébrica das correntes | A |
| $i$ | Índice de identificação | Adimensional |
| $I_R$, $I_{LED}$, $I$ | Corrente na resistência, no LED e na malha | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_R$, $I_{LED}$, $I$ | A | A | Igual ao limite ✅ (2) por escolha de dimensionamento (W); converter [1] |
| $I_i$ | A | A | $+I$ na entrada e $-I$ na saída de um nó, conforme a convenção |
| $\sum_i I_i$ | A | A | 0 pela lei dos nós |
| $i$ | — | — | Índice, não é uma grandeza a calcular |

### 3.2. Segunda lei de Kirchhoff — lei das malhas

**Expressão original — Formulário.pdf, p. 1:**

$$\sum_i V_i=0$$

Justificação: ✅ (1) fornece a tensão da fonte e ✅ (3) permite estimar a queda no LED. A resistência recebe a parte restante da tensão da fonte. Hipóteses (X), (Y), (Z). Sebenta: p. 3, diap. 10.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica do potencial no elemento $i$ | V |
| $\sum_i V_i$ | Soma algébrica das variações de potencial | V |
| $i$ | Índice | Adimensional |
| $V_s$ | Tensão fornecida pela fonte | V |
| $V_R$ | Módulo da queda de tensão na resistência | V |
| $V_{LED}$ | Queda de tensão no LED em condução direta | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_s$ | V | V | 12, ✅ (1) |
| $V_R$ | V | V | A calcular 🟧 [3] |
| $V_{LED}$ | V | V | A estimar 🟧 [2], a partir de ✅ (3), hipótese (Z) |
| $V_i$ | V | V | $+V_s$, $-V_R$, $-V_{LED}$ no percurso escolhido |
| $\sum_i V_i$ | V | V | 0 pela lei das malhas |
| $i$ | — | — | Índice |

### 3.3. Lei de Ohm

**Expressão original — Formulário.pdf, p. 1:**

$$V=RI$$

Justificação: pretende-se determinar a resistência de proteção, conhecendo a corrente máxima ✅ (2) e dispondo dos dados ✅ (1) e ✅ (3) que permitem obter a tensão nessa resistência. Hipóteses (X), (Y), (Z), (W). Sebenta: p. 2, diap. 5–6. A lei é aplicada **à resistência de proteção**, não ao LED.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial na resistência, aqui $V_R$ | V |
| $R$ | Resistência elétrica | Ω |
| $I$ | Corrente elétrica na resistência | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V=V_R$ | V | V | A calcular 🟧 [3] |
| $R$ | Ω | Ω e kΩ | A calcular 🟧 [4] |
| $I$ | A | A | 10 mA ✅ (2), converter 🟧 [1] |

## 4. Tabelas por objeto e conversões previstas

### 4.1. Bateria

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Tensão | $V_s$ | 12 V ✅ (1) | Já está no SI | 12 V |
| Corrente fornecida | $I$ | Limite ✅ (2), (Y), (W) | Igual à corrente do LED; converter [1] | A calcular |

### 4.2. LED

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Corrente máxima | $I_{\max}$ | 10 mA ✅ (2) | Multiplicar por $10^{-3}$, [1] | A calcular |
| Tensão direta | $V_{LED}$ | Marca 0,6 V ✅ (3) | Estimar pelo gráfico, [2], (Z) | A estimar |
| Polaridade | — | LED, (Y) | Ânodo ligado ao lado positivo por intermédio de $R$ | Condução direta |

### 4.3. Resistência de proteção

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Corrente | $I_R$ | ✅ (2), (Y), (W) | Lei dos nós e conversão [1] | A calcular |
| Queda de tensão | $V_R$ | ✅ (1), [2] | Lei das malhas [3] | A calcular |
| Resistência | $R$ | [1], [3] | Lei de Ohm [4] | A calcular |

### 4.4. Conjunto em série

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Tensão total | $V_s$ | 12 V ✅ (1) | $V_R+V_{LED}$ pela lei das malhas | 12 V |
| Corrente comum | $I$ | 10 mA ✅ (2), (W) | $I_R=I_{LED}=I$ | A calcular [1] |

## 5. Resolução passo a passo

### 🟧 [1] Converter a corrente máxima para ampere e identificar a corrente comum

**Objetivo:** utilizar unidades SI e determinar a corrente de dimensionamento da resistência.

**Relação de conversão:** $1\ \mathrm{mA}=10^{-3}\ \mathrm A$. Para a igualdade das correntes, fórmula original do formulário, p. 1: $\sum_i I_i=0$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_{\max}$ (dado) | A | mA | 10, ✅ (2) |
| $I_{\max}$ (convertido) | A | A | A calcular [1] |
| $I_R$, $I_{LED}$, $I$ | A | A | A calcular [1], (Y), (W) |
| $I_i$ | A | A | Corrente que entra ou sai do nó |
| $\sum_i I_i$ | A | A | 0 pela conservação da corrente |
| $i$ | — | — | Índice |

**Substituição e cálculos:**

$$I_{\max}=10\times10^{-3}\ \mathrm A=0,010\ \mathrm A.$$

Num ponto de ligação entre a resistência e o LED, escolhendo corrente que entra positiva e a que sai negativa:

$$I_R-I_{LED}=0\ \mathrm A\quad\Longrightarrow\quad I_R=I_{LED}.$$

No ponto de dimensionamento escolhido, (W), $I_{LED}=I_{\max}$.

**Resultado [1]:**

$$\boxed{I=I_R=I_{LED}=0,010\ \mathrm A=10\ \mathrm{mA}}$$

Esta é a corrente pretendida no limite, não a corrente que circularia num LED sem resistência. Vamos agora identificar a tensão direta do díodo.

### 🟧 [2] Estimar a tensão direta do LED

**Objetivo:** obter a queda de tensão no LED para poder calcular a tensão na resistência.

**Relação utilizada:** leitura gráfica, não uma fórmula física adicional. O gráfico dado tem $V$ no eixo horizontal e $i$ no vertical. A marca de 0,6 V identifica a região de início da subida acentuada da corrente. A pequena corrente de fuga assinalada não é a corrente de funcionamento do LED.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_{LED}$ | A | A | 0,010 [1] |
| $V$ na região de subida | V | V | Marca 0,6, ✅ (3) |
| $V_{LED}$ | V | V | A estimar [2], (Z) |

**Aplicação:** idealizamos a parte de condução como uma queda aproximadamente constante, tomando o valor marcado.

**Resultado [2]:**

$$\boxed{V_{LED}\simeq 0,6\ \mathrm V}$$

O valor exato correspondente a 0,010 A não é legível. A aproximação é mantida expressamente em todos os resultados que dela dependem. A seguir, vamos calcular a tensão que resta para a resistência.

### 🟧 [3] Determinar a diferença de potencial na resistência

**Objetivo:** saber que parte dos 12 V está efetivamente aplicada à resistência de proteção.

**Fórmula original — Formulário.pdf, p. 1:**

$$\sum_i V_i=0.$$

Percorremos a malha no sentido convencional da corrente: atravessar a bateria do terminal negativo para o positivo aumenta o potencial; atravessar a resistência e o LED no sentido da corrente diminui-o.

| Elemento percorrido | Variação de potencial | Motivo |
|---|---|---|
| Bateria | $+V_s$ | Do terminal − para o + |
| Resistência | $-V_R$ | Queda no sentido da corrente |
| LED | $-V_{LED}$ | Queda em condução direta |

Da lei das malhas, sob (X), (Y):

$$V_s-V_R-V_{LED}=0\quad\Longrightarrow\quad V_R=V_s-V_{LED}.$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_s$ | V | V | 12, ✅ (1) |
| $V_{LED}$ | V | V | Aproximadamente 0,6 [2], (Z) |
| $V_R$ | V | V | A calcular [3] |
| $V_i$ | V | V | $+V_s,-V_R,-V_{LED}$ |
| $\sum_i V_i$ | V | V | 0 pela lei das malhas |
| $i$ | — | — | Índice |

**Substituição e cálculos:**

$$V_R\simeq 12\ \mathrm V-0,6\ \mathrm V=11,4\ \mathrm V.$$

**Resultado [3]:**

$$\boxed{V_R\simeq 11,4\ \mathrm V}$$

Não se deve usar diretamente 12 V na lei de Ohm da resistência: uma parte da tensão está aplicada ao LED. Já temos a tensão e a corrente da resistência.

### 🟧 [4] Calcular a resistência de proteção

**Objetivo:** determinar a incógnita pedida pelo enunciado.

**Fórmula original — Formulário.pdf, p. 1:**

$$V=RI.$$

Aplicada à resistência de proteção (W), $V_R=RI_R$. Como $I_R$ não é nula, dividimos ambos os membros por $I_R$:

$$R=\frac{V_R}{I_R}.$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R$ | Ω | Ω, depois kΩ | A calcular [4] |
| $V=V_R$ | V | V | Aproximadamente 11,4 [3] |
| $I=I_R$ | A | A | 0,010 [1] |

**Substituição e cálculos:**

$$R\simeq\frac{11,4\ \mathrm V}{0,010\ \mathrm A}$$

$$R\simeq\frac{11,4}{10\times10^{-3}}\ \Omega=1140\ \Omega.$$

Conversão: $1\ \mathrm{k\Omega}=10^3\ \Omega$.

$$R\simeq\frac{1140}{1000}\ \mathrm{k\Omega}=1,14\ \mathrm{k\Omega}.$$

**Resultado final [4] — resposta ao exercício:**

$$\boxed{R\simeq 1,14\ \mathrm{k\Omega}}$$

Este é o valor mínimo nominal no modelo de tensão fixa de 0,6 V: com uma resistência maior, a corrente seria menor. A corrente máxima não constitui uma obrigação de que todos os valores menores funcionem adequadamente; não foi indicada uma corrente mínima de funcionamento. Em termos exatos, sem (Z), a expressão deduzida é $R=(12\ \mathrm V-V_{LED}(10\ \mathrm{mA}))/(0,010\ \mathrm A)$. O resultado numérico coincide com o professor (1,14 kΩ), sob a aproximação indicada. O passo seguinte verifica a coerência física.

## 6. Verificação e interpretação

### 6.1. Unidade e substituição inversa

A lei de Ohm permite identificar $\mathrm V/\mathrm A=\Omega$. A unidade está correta.

Voltamos à fórmula original $V=RI$ (Formulário.pdf, p. 1), isolando a corrente. Usando [3] e [4]:

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $I$ | A | A confirmar |
| $V_R$ | V | 11,4 [3] |
| $R$ | Ω | 1140 [4] |

$$I=\frac{V_R}{R}\simeq\frac{11,4\ \mathrm V}{1140\ \Omega}=0,010\ \mathrm A=10\ \mathrm{mA}.$$

A corrente coincide com o limite ✅ (2), no modelo adotado. A malha também fecha: pela fórmula original $\sum_i V_i=0$ (p. 1), com $V_s=12\ \mathrm V$ ✅ (1), $V_R\simeq11,4\ \mathrm V$ [3], $V_{LED}\simeq0,6\ \mathrm V$ [2], $i$ índice e soma em V:

$$12-11,4-0,6=0\ \mathrm V.$$

### 6.2. Coerência física e limites

- A resistência tem um valor positivo, pois a tensão disponível para ela e a corrente de projeto são positivas.
- A resistência está em série: a mesma corrente percorre todos os elementos, como exige a conservação de carga.
- O gráfico é não linear, pelo que não se atribuiu ao LED uma resistência óhmica constante.
- O modelo é aproximado. Se a tensão direta real a 10 mA for diferente de 0,6 V, a resistência calculada também será diferente. A montagem real requer confirmação da tensão da bateria em funcionamento, da curva do LED e das tolerâncias dos componentes; estes dados não são fornecidos.

## 7. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «bateria», «corrente máxima», «curva característica i(V)», «resistência de proteção»: circuito de corrente contínua com díodo. |
| Fórmulas? | Lei dos nós $\sum_i I_i=0$ (corrente comum em série); lei das malhas $\sum_i V_i=0$ (repartição de tensão); lei de Ohm $V=RI$ (resistência de proteção). Todas no formulário, p. 1. |
| Hipóteses? | Fonte e fios ideais (X); montagem em série e polarização direta (Y); queda no díodo estimada pelo gráfico (Z); resistência óhmica e corrente de dimensionamento máxima (W). |
| Resposta? | [4] $R\simeq1,14\ \mathrm{k\Omega}$, coincidente com o professor no modelo adotado. |
| O que memorizar? | Primeiro obter a queda no LED a partir da sua curva; depois subtrair essa tensão à tensão da fonte; só depois aplicar a lei de Ohm à resistência. Converter mA para A e Ω para kΩ. |

**Fontes consultadas:** `Formulário.pdf`, p. 1; `Aula 4_5.pdf`, pp. 2–3, diapositivos 5, 6, 9, 10 e 11. As páginas referem-se à numeração física do PDF. A curva do LED e o valor de comparação são os do enunciado fornecido.

## 8. Pré-visualização no VS Code

Extrair o ZIP mantendo este Markdown e o PNG na mesma pasta. Abrir o Markdown e pressionar `Ctrl + Shift + V`. As equações usam delimitadores `$...$` e `$$...$$` (ativar suporte de matemática na pré-visualização, caso necessário). A versão JPEG do esquema é uma alternativa de abertura direta. O caminho relativo e os ficheiros foram verificados; não foi testada a aplicação VS Code do utilizador.
