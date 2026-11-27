![alt text](image-25.png)
![alt text](image-24.png)

## 1. Leitura do esboço visual

O desenho representa a cadeia física **condensador carregado → descarga no tubo com gás → impulso luminoso → exposição fotográfica → deslocamento da bala**. Não representa a montagem experimental exata, que não é fornecida. As dimensões, a posição da maçã e o sentido escolhido para o movimento são ilustrativos; não se utilizam para obter valores numéricos.

As incógnitas estão assinaladas por 🟧 [1] a [6], pela ordem de cálculo. A única resposta pedida é o deslocamento durante a abertura do obturador [6]. Os restantes resultados são intermédios.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «mantendo o obturador aberto durante um intervalo de tempo muito curto» | 🟧 [5] Duração da exposição $\Delta t$, a calcular | É necessário encontrar um intervalo temporal; não se trata de um período de oscilação. |
| «durante o qual um foco de luz iluminava a cena» | Iluminação durante a exposição | Justifica relacionar a duração do impulso com a exposição, mediante a hipótese (Y). |
| «um condensador que liberta a energia acumulada através de uma descarga elétrica» | 🟧 [3] Energia armazenada $U$, a calcular | O formulário apresenta a expressão da energia armazenada num condensador. |
| «A capacidade do condensador era de 200 µF» | ✅ (1) $C=200\,\mu\mathrm F$ | A capacidade relaciona a carga com a tensão; permite usar $V=Q/C$. |
| «e estava à tensão de 300 V» | ✅ (2) $V=300\,\mathrm V$ | Juntamente com ✅ (1), permite determinar $Q$ e depois $U$. |
| «a potência necessária para a perfeita iluminação da cena foi de 30 MW» | ✅ (3) $P=30\,\mathrm{MW}$ | Permite relacionar energia e tempo através de $P=\Delta E/\Delta t$, sob as hipóteses (X) e (Y). |
| «de quanto se movimentou a bala com o obturador aberto?» | 🟧 [6] Distância percorrida $\Delta x$, a calcular | É necessário relacionar velocidade, tempo e deslocamento. |
| «considere a v_bala≅1000m/s» | ✅ (4) $v_{\rm bala}\simeq1000\,\mathrm{m/s}$ | Permite usar a definição de velocidade e, com (Z), deduzir a distância percorrida. |

**Conceitos novos:**

- **Capacidade elétrica $C$:** mede a carga que um condensador armazena por unidade de diferença de potencial. A unidade SI é o farad (F).
- **Energia armazenada $U$:** energia do campo elétrico do condensador, libertável na descarga. Não é a carga elétrica $Q$ nem a tensão $V$.
- **Potência $P$:** energia transferida por unidade de tempo. Um watt corresponde a um joule por segundo.
- **Impulso luminoso:** iluminação de duração curta. No modelo deste exercício, a energia disponibilizada pelo condensador permite determinar a duração útil da iluminação.
- **Deslocamento durante a exposição:** distância que a bala percorre nesse intervalo, supondo movimento retilíneo num único sentido. Não é o comprimento da bala nem a profundidade da penetração na maçã.

### 2.1. Confirmação na documentação do professor

| Documento | Página do PDF / diapositivo | Conceito confirmado |
|---|---|---|
| `Aula 4_5.pdf` | p. 4, diapositivo 14 | Capacidade elétrica e relação entre carga e diferença de potencial. |
| `Aula 4_5.pdf` | p. 2, diapositivo 8 | Potência como taxa de dissipação de energia; $1\,\mathrm W=1\,\mathrm{J/s}$. |
| `Aula 4_5.pdf` | p. 6, diapositivos 22–23 | Descarga do condensador, com diminuição da carga e da tensão. |
| `Aula 4_5.pdf` | p. 6, diapositivo 24 | Energia armazenada no campo elétrico do condensador: $U=\frac12 CV^2$. |
| `Formulário.pdf` | p. 1 | $V=Q/C$, $E=\frac12 QV$, $P=\Delta E/\Delta t$ e $v=dx/dt$. |

A expressão $U=\frac12 CV^2$ será **deduzida das expressões do formulário**, não introduzida como uma fórmula física adicional. A sebenta confirma a interpretação física. A definição de velocidade é tomada diretamente do formulário.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Condensador ideal, inicialmente a 300 V; a energia armazenada é totalmente disponibilizada no processo útil, sem energia residual nem perdas adicionais relevantes. | O enunciado associa o impulso à libertação da energia acumulada e não fornece rendimento ou tensão final. | Identificar a energia transferida útil $\Delta E$ com a energia inicialmente armazenada $U$. |
| (Y) | Os 30 MW representam a potência média útil durante o impulso e a abertura do obturador coincide com esse intervalo. | O texto associa a iluminação à abertura muito curta do obturador. | Utilizar $P=\Delta E/\Delta t$ para determinar o tempo de exposição. |
| (Z) | A velocidade de aproximadamente 1000 m/s mantém-se constante durante a exposição e o movimento é retilíneo. | O enunciado pede que se considere essa velocidade; não indica aceleração nem variação da velocidade. | Integrar a definição de velocidade e obter a distância percorrida. |

**Limitação:** não é fornecida a resistência do tubo, a forma temporal do impulso, o rendimento de conversão elétrica em luz nem o tempo mecânico real de abertura do obturador. A potência dada pode representar potência elétrica requerida ou potência luminosa útil: na interpretação escolar adotada a energia relevante é a mesma. Se apenas uma fração $\eta$ da energia for útil e os 30 MW forem a potência luminosa média, o tempo útil e a distância durante esse impulso serão menores; a duração mecânica de abertura não pode ser determinada independentemente sem o sincronismo (Y). O resultado oficial é portanto condicionado ao modelo ideal, não uma medição da experiência real.

Não se assume uma descarga RC exponencial: não há resistência indicada e o tubo com gás não é necessariamente um resistor óhmico constante. O problema fornece energia e potência, suficientes para o modelo energético.

## 4. Fórmulas originais do formulário, símbolos e aplicação

### 4.1. Fórmula F1 — Carga e tensão do condensador

**Formulário.pdf, p. 1 (linha dos condensadores):**

$$V=\frac{Q}{C}$$

Justificação: ✅ (1) fornece a capacidade e ✅ (2) a tensão inicial. O condensador está carregado (X). A relação permite obter a carga [2].

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial entre as placas | V |
| $Q$ | Módulo da carga de uma das placas | C (coulomb) |
| $C$ | Capacidade elétrica | F |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V$ | V | V | 300, ✅ (2) |
| $Q$ | C | C | 🟧 [2] A calcular |
| $C$ | F | F | 200 µF, ✅ (1), conversão [1] a calcular |

A letra $C$ em itálico designa a capacidade; na coluna de unidades, C (coulomb) designa a unidade de carga. São coisas diferentes.

### 4.2. Fórmula F2 — Energia armazenada

**Formulário.pdf, p. 1:**

$$E=\frac12 QV$$

Aqui a energia do condensador é denotada por $U$ para a distinguir de outras energias. É a mesma grandeza $E$ da fórmula original.

Justificação: «liberta a energia acumulada» e ✅ (1), ✅ (2). A hipótese (X) é necessária para relacionar a energia armazenada com a energia útil libertada, não para calcular a energia inicial de um condensador ideal.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E$ ou $U$ | Energia armazenada | J |
| $Q$ | Módulo da carga de uma placa | C |
| $V$ | Tensão inicial do condensador | V |
| $1/2$ | Fator numérico | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $U$ | J | J | 🟧 [3] A calcular |
| $Q$ | C | C | 🟧 [2] A calcular |
| $V$ | V | V | 300, ✅ (2) |
| $1/2$ | — | — | Fator presente no formulário |

O fator $1/2$ não pode ser omitido: a energia armazenada não é simplesmente $QV$. A sebenta `Aula 4_5.pdf`, p. 6, diapositivo 24, apresenta a energia do campo elétrico e o gráfico carga–tensão associado.

### 4.3. Fórmula F3 — Potência média

**Formulário.pdf, p. 1:**

$$P=\frac{\Delta E}{\Delta t}$$

Justificação: «potência necessária ... 30 MW» ✅ (3), descarga da energia armazenada [3] e intervalo curto de exposição [5]. Aplicam-se (X) e (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $P$ | Potência média útil | W |
| $\Delta E$ | Energia transferida no intervalo, considerada positiva | J |
| $\Delta t$ | Duração do impulso/exposição | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $P$ | W | W | 30 MW, ✅ (3), conversão [4] a calcular |
| $\Delta E$ | J | J | A calcular [3]; igual a $U$ por (X) |
| $\Delta t$ | s | s | 🟧 [5] A calcular |

A energia transferida para o tubo/luz é positiva; a variação de energia do condensador, final menos inicial, é negativa durante a descarga. Não se confundem estas duas grandezas.

### 4.4. Fórmula F4 — Definição de velocidade

**Formulário.pdf, p. 1:**

$$v=\frac{dx}{dt}$$

Justificação: ✅ (4) fornece a velocidade e o enunciado pede quanto a bala se move durante o tempo [5]. Aplicam-se (Y) e (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $v$ | Velocidade na direção do movimento | m/s |
| $x$ | Coordenada de posição ao longo do movimento | m |
| $t$ | Instante temporal | s |
| $dx$ | Diferencial da posição | m |
| $dt$ | Diferencial do tempo | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $v$ | m/s | m/s | Aproximadamente 1000, ✅ (4) e (Z) |
| $x_i$ | m | m | Não fornecido; origem conveniente $x_i=0$ |
| $x_f$ | m | m | A calcular relativamente a $x_i$ [6] |
| $t_i$ | s | s | Origem temporal conveniente $t_i=0$ no início do impulso |
| $t_f$ | s | s | A calcular [5] |
| $\Delta x=x_f-x_i$ | m | m, depois mm | 🟧 [6] A calcular |
| $\Delta t=t_f-t_i$ | s | s | 🟧 [5] A calcular |

Os valores absolutos da posição e do tempo não são necessários; apenas as suas diferenças. A escolha das origens não representa informação nova fornecida pelo enunciado.

## 5. Tabelas por objeto, região e conjunto

As conversões e cálculos indicados como pendentes são efetuados na secção 6 pela ordem [1]–[6].

### 5.1. Condensador

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Capacidade | $C$ | 200 µF ✅ (1) | Multiplicar por $10^{-6}\,\mathrm{F/\mu F}$ | 🟧 [1] A calcular |
| Tensão inicial | $V$ | 300 V ✅ (2) | Já em SI | 300 V |
| Carga inicial | $Q$ | Não fornecida | F1 | 🟧 [2] A calcular |
| Energia inicial | $U$ | Não fornecida | F2 | 🟧 [3] A calcular |
| Energia residual | $U_f$ | Hipótese (X) | Modelo de descarga total | 0 J no modelo |

### 5.2. Tubo de descarga, impulso luminoso e obturador

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Potência | $P$ | 30 MW ✅ (3) | Multiplicar por $10^6\,\mathrm{W/MW}$ | 🟧 [4] A calcular |
| Energia útil | $\Delta E$ | (X) | Igualar à energia armazenada [3] | A calcular [3] |
| Duração do impulso e da exposição | $\Delta t$ | (Y) | F3 | 🟧 [5] A calcular |

### 5.3. Bala durante a exposição

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Velocidade | $v$ | Aproximadamente 1000 m/s ✅ (4) | Já em SI | 1000 m/s, aproximadamente |
| Intervalo de tempo | $\Delta t$ | (Y), [5] | Reutilizar duração do impulso | A calcular [5] |
| Deslocamento | $\Delta x$ | Pergunta do enunciado | F4 integrada, (Z) | 🟧 [6] A calcular |

## 6. Resolução — fórmula → valores e origem → substituição → cálculo → resultado → próximo passo

### 🟧 [1] Converter a capacidade para farads

**Objetivo:** usar a unidade SI nas expressões da carga e da energia.

**Relação de conversão (não é uma fórmula física):**

$$1\,\mu\mathrm F=10^{-6}\,\mathrm F$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $C$ original | µF | 200, ✅ (1) |
| Fator de conversão | F/µF | $10^{-6}$, prefixo micro |
| $C$ em SI | F | A calcular [1] |

**Substituição e cálculo:**

$$C=200\,\mu\mathrm F\times\frac{10^{-6}\,\mathrm F}{1\,\mu\mathrm F}=200\times10^{-6}\,\mathrm F$$

$$\boxed{C=2,00\times10^{-4}\,\mathrm F}$$

**Resultado [1]:** $0,000200\,\mathrm F$. O valor representa a mesma capacidade, apenas noutra unidade. Utilizá-lo em [2].

### 🟧 [2] Calcular a carga armazenada no condensador

**Objetivo:** determinar $Q$, que será necessário na expressão original de energia.

**Fórmula original F1 — Formulário.pdf, p. 1:**

$$V=\frac QC\quad\Longleftrightarrow\quad Q=CV$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $Q$ | C | A calcular [2] |
| $C$ | F | $2,00\times10^{-4}$, [1] |
| $V$ | V | 300, ✅ (2) |

**Substituição:**

$$Q=(2,00\times10^{-4}\,\mathrm F)(300\,\mathrm V)$$

**Cálculo:**

$$Q=2,00\times3,00\times10^{-4+2}\,\mathrm C=6,00\times10^{-2}\,\mathrm C$$

$$\boxed{Q=0,0600\,\mathrm C}$$

**Resultado [2]:** 60 mC em módulo numa placa; a outra tem carga oposta no modelo ideal. Não se deve duplicar a carga ao calcular a energia. Próximo passo: calcular [3].

### 🟧 [3] Calcular a energia armazenada no condensador

**Objetivo:** determinar a energia disponível para o impulso luminoso.

**Fórmula original F2 — Formulário.pdf, p. 1:**

$$E=\frac12 QV$$

Usando a notação $U$ para a energia armazenada:

$$U=\frac12 QV$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $U$ | J | A calcular [3] |
| $Q$ | C | 0,0600, [2] |
| $V$ | V | 300, ✅ (2) |
| $1/2$ | — | Fator do formulário |

**Substituição:**

$$U=\frac12(0,0600\,\mathrm C)(300\,\mathrm V)$$

**Cálculo:**

$$U=\frac12\times18\,\mathrm J=9,0\,\mathrm J$$

$$\boxed{U=9,0\,\mathrm J}$$

**Resultado [3]:** inicialmente estão armazenados 9 J de energia no campo elétrico do condensador.

Pela hipótese (X), a descarga útil transfere essa energia: $\Delta E=U-U_f=9,0-0=9,0\,\mathrm J$. Já a variação de energia do próprio condensador é $U_f-U=-9,0\,\mathrm J$. Na fórmula da potência de iluminação utiliza-se a energia transferida positiva.

**Ligação:** falta converter a potência [4] para calcular o intervalo [5].

### 🟧 [4] Converter a potência para watts

**Objetivo:** obter unidades coerentes com joules e segundos.

**Relação de conversão:**

$$1\,\mathrm{MW}=10^6\,\mathrm W$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $P$ original | MW | 30, ✅ (3) |
| Fator de conversão | W/MW | $10^6$, prefixo mega |
| $P$ em SI | W | A calcular [4] |

**Substituição e cálculo:**

$$P=30\,\mathrm{MW}\times\frac{10^6\,\mathrm W}{1\,\mathrm{MW}}=30\times10^6\,\mathrm W$$

$$\boxed{P=3,0\times10^7\,\mathrm W}$$

**Resultado [4]:** 30 000 000 W. Uma potência elevada não implica necessariamente uma grande energia, porque o impulso pode durar muito pouco. Próximo passo: calcular [5].

### 🟧 [5] Determinar a duração do impulso luminoso e da exposição

**Objetivo:** obter o tempo de abertura do obturador no modelo (X) e (Y).

**Fórmula original F3 — Formulário.pdf, p. 1:**

$$P=\frac{\Delta E}{\Delta t}$$

Multiplicando ambos os membros por $\Delta t$ e dividindo por $P$ (não nula):

$$P\Delta t=\Delta E\quad\Longleftrightarrow\quad\Delta t=\frac{\Delta E}{P}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\Delta t$ | s | A calcular [5] |
| $\Delta E$ | J | 9,0, [3] e (X) |
| $P$ | W | $3,0\times10^7$, [4] e (Y) |

**Substituição:**

$$\Delta t=\frac{9,0\,\mathrm J}{3,0\times10^7\,\mathrm W}$$

**Cálculo:**

$$\Delta t=\frac{9,0}{3,0}\times10^{-7}\frac{\mathrm J}{\mathrm{J/s}}=3,0\times10^{-7}\,\mathrm s$$

Convertendo para microssegundos:

$$\Delta t=3,0\times10^{-7}\,\mathrm s\times\frac{1\,\mu\mathrm s}{10^{-6}\,\mathrm s}=0,30\,\mu\mathrm s$$

$$\boxed{\Delta t=3,0\times10^{-7}\,\mathrm s=0,30\,\mu\mathrm s}$$

**Resultado [5]:** duração extremamente curta. Por (Y), é também a duração de exposição considerada. Próximo passo: determinar [6].

### 🟧 [6] Calcular quanto se movimenta a bala durante a exposição

**Objetivo:** responder à pergunta final do enunciado.

**Fórmula original F4 — Formulário.pdf, p. 1:**

$$v=\frac{dx}{dt}$$

**Dedução:** como $v$ é constante pela hipótese (Z), podemos separar os diferenciais e integrar entre os instantes inicial e final:

$$dx=v\,dt$$

$$\int_{x_i}^{x_f}dx=\int_{t_i}^{t_f}v\,dt=v(t_f-t_i)$$

$$x_f-x_i=v(t_f-t_i)$$

$$\boxed{\Delta x=v\Delta t}$$

Esta relação é deduzida da definição presente no formulário. Não se usa uma fórmula física exterior.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $v$ | m/s | Aproximadamente 1000, ✅ (4), hipótese (Z) |
| $x_i$ | m | 0, origem conveniente no início da exposição |
| $x_f$ | m | A calcular relativamente a $x_i$, [6] |
| $t_i$ | s | 0, origem temporal conveniente |
| $t_f$ | s | $3,0\times10^{-7}$, [5] |
| $\Delta t$ | s | $3,0\times10^{-7}$, [5] |
| $\Delta x$ | m | A calcular [6] |

**Substituição:**

$$\Delta x=(1000\,\mathrm{m/s})(3,0\times10^{-7}\,\mathrm s)$$

**Cálculo:**

$$\Delta x=10^3\times3,0\times10^{-7}\,\mathrm m=3,0\times10^{-4}\,\mathrm m$$

O enunciado pede quanto se movimentou; apresentamos a distância em milímetros, como na solução do professor. Como $1\,\mathrm{mm}=10^{-3}\,\mathrm m$:

$$\Delta x=3,0\times10^{-4}\,\mathrm m\times\frac{1\,\mathrm{mm}}{10^{-3}\,\mathrm m}=3,0\times10^{-1}\,\mathrm{mm}$$

**Resultado [6] — resposta final:**

$$\boxed{\Delta x\simeq0,30\,\mathrm{mm}}$$

A bala percorre aproximadamente três décimos de milímetro durante a exposição idealizada. A coordenada foi escolhida positiva no sentido do movimento; o módulo do deslocamento é a distância percorrida neste modelo.

**Comparação com o professor:** a resposta impressa é 0,3 mm. Coincide com o resultado obtido (0,30 mm), respeitando o arredondamento.

## 7. Verificação e interpretação física

### 7.1. Verificação dimensional

| Grandeza | Expressão | Verificação |
|---|---|---|
| Carga | $Q=CV$ | $\mathrm F\cdot\mathrm V=(\mathrm C/\mathrm V)\cdot\mathrm V=\mathrm C$ |
| Energia | $U=QV/2$ | $\mathrm C\cdot\mathrm V=\mathrm J$ |
| Tempo | $\Delta t=\Delta E/P$ | $\mathrm J/(\mathrm{J/s})=\mathrm s$ |
| Deslocamento | $\Delta x=v\Delta t$ | $(\mathrm{m/s})\cdot\mathrm s=\mathrm m$ |

### 7.2. Verificação por uma segunda cadeia algébrica

A partir das fórmulas originais F1 e F2 (p. 1):

$$V=\frac QC,\qquad E=\frac12 QV$$

Isolando $Q=CV$ e substituindo em $E$:

$$U=\frac12 CV^2$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $U$ | J | A confirmar [3] |
| $C$ | F | $2,00\times10^{-4}$, [1] |
| $V$ | V | 300, ✅ (2) |
| $1/2$ | — | Fator do formulário |

$$U=\frac12(2,00\times10^{-4}\,\mathrm F)(300\,\mathrm V)^2=9,0\,\mathrm J$$

A expressão deduzida coincide com a apresentada na sebenta `Aula 4_5.pdf`, p. 6, diapositivo 24. Confirma [3].

Agora, das fórmulas F3 e F4, sob (X), (Y) e (Z), resulta $\Delta x=v\Delta E/P=vCV^2/(2P)$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\Delta x$ | m | A confirmar [6] |
| $v$ | m/s | 1000, ✅ (4) |
| $C$ | F | $2,00\times10^{-4}$, [1] |
| $V$ | V | 300, ✅ (2) |
| $P$ | W | $3,0\times10^7$, [4] |

$$\Delta x=\frac{(1000\,\mathrm{m/s})(2,00\times10^{-4}\,\mathrm F)(300\,\mathrm V)^2}{2(3,0\times10^7\,\mathrm W)}=3,0\times10^{-4}\,\mathrm m$$

A cadeia compacta confirma a resposta. Não é necessário memorizar esta expressão composta: resulta das quatro fórmulas do formulário.

### 7.3. Coerência física e limites

- A potência muito elevada de 30 MW, combinada com apenas 9 J, exige um tempo muito reduzido. Por isso, uma velocidade elevada é compatível com uma distância pequena durante a exposição.
- A curta exposição reduz o arrastamento visual da imagem; não significa que a bala esteja parada.
- A energia do condensador diminui; no modelo ideal essa energia é transferida para o impulso útil. Não se está a calcular energia cinética da bala, pois a descarga não é a causa do seu movimento.
- Se existir uma fração útil $0<\eta\leq1$ e a potência indicada for luminosa, pode deduzir-se $\Delta E=\eta U$ pela definição matemática de fração. Consequentemente, mantendo (Y) e (Z), $\Delta x=\eta\,0,30\,\mathrm{mm}$. Sem o valor dessa fração não se obtém um valor real único. Se o obturador estiver aberto mais tempo do que o impulso, a distância durante a abertura mecânica também não é determinada pelo enunciado.

## 8. Resumo para o exame

### Matéria?

Circuitos elétricos, condensadores, energia armazenada, potência e definição de velocidade. As expressões-chave são «condensador que liberta a energia acumulada», «capacidade», «tensão», «potência» e «velocidade».

### Fórmulas e quando usar?

| Expressão original — Formulário.pdf, p. 1 | Palavra-chave que a justifica | Objetivo |
|---|---|---|
| $V=Q/C$ | Capacidade e tensão | Obter carga |
| $E=\frac12 QV$ | Energia acumulada | Obter energia disponível |
| $P=\Delta E/\Delta t$ | Potência de iluminação | Obter duração |
| $v=dx/dt$ | Velocidade e distância durante exposição | Deduzir $\Delta x=v\Delta t$ para velocidade constante |

### Hipóteses?

(X) Energia armazenada integralmente disponível para o processo útil; (Y) potência média e sincronismo entre impulso e exposição; (Z) velocidade constante no intervalo. Sem essas condições o resultado não é necessariamente a distância real.

### Resultados pela ordem de cálculo

| Referência | Resultado |
|---|---|
| [1] Capacidade em SI | $2,00\times10^{-4}\,\mathrm F$ |
| [2] Carga | $0,0600\,\mathrm C$ |
| [3] Energia | $9,0\,\mathrm J$ |
| [4] Potência em SI | $3,0\times10^7\,\mathrm W$ |
| [5] Duração | $3,0\times10^{-7}\,\mathrm s$ |
| **[6] Resposta final** | **$0,30\,\mathrm{mm}$** |

### O que memorizar?

- Micro significa $10^{-6}$; mega significa $10^6$; mili significa $10^{-3}$.
- Carga, energia e potência são grandezas distintas, medidas em coulomb, joule e watt.
- O fator $1/2$ na energia de um condensador é indispensável.
- Quando a potência média e a energia transferida são conhecidas, isolar o tempo.
- Usar a definição de velocidade, e só a simplificar para um produto velocidade–tempo quando a velocidade é constante.
- Não inventar uma resistência ou uma constante de tempo num exercício que pode ser resolvido com energia e potência.

**Resposta do professor confirmada:** 0,3 mm, sob as hipóteses indicadas.

---

## 9. Visualização no VS Code

Extrair o ZIP mantendo os ficheiros na mesma pasta. Abrir este Markdown e usar `Ctrl + Shift + V`. A imagem inicial usa um caminho relativo para o PNG; o JPEG é disponibilizado como alternativa. As equações utilizam delimitadores `$...$` e `$$...$$`.
