![alt text](image-11.png)
![alt text](image-10.png)

**Matéria:** Temática 2 — circuitos elétricos, condensadores e circuitos RC.  
**Fontes:** `Formulário.pdf`, p. 1; `Aula 4_5.pdf`, pp. 3, 5 e 6 (páginas do PDF, não números dos diapositivos).  
**Objetivo:** aprender a distinguir a resistência que condiciona a carga da resistência que condiciona a descarga, e utilizar a função exponencial para determinar tempos e resistências.

## 1. Esboço visual — o que temos, onde e o que procuramos?

O esquema acima representa o mesmo circuito em dois estados. A fonte está no ramo esquerdo, $R_2$ liga o nó A ao nó B, $R_1$ liga A à placa superior do condensador e a placa inferior liga-se a B. K liga ou desliga o terminal superior da fonte. Os nós A e B são identificadores acrescentados para facilitar a explicação.

- **K fechado:** a fonte alimenta simultaneamente o ramo de $R_2$ e o ramo constituído por $R_1$ e o condensador. A tensão entre A e B é fixada pela fonte ideal. A corrente que carrega o condensador passa por $R_1$, não por $R_2$.
- **K aberto:** o ramo da fonte fica interrompido. O condensador descarrega através da única malha fechada que contém $R_1$ e $R_2$.

As setas do desenho representam os sentidos convencionais das correntes enquanto existe carga ou descarga; no instante inicial de carga o condensador não tem tensão nem carga. Os sinais das placas representam a polaridade que se estabelece durante a carga. O desenho não está à escala.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «E = 60 V» | ✅ (1) Força eletromotriz da fonte $E=60\,\mathrm{V}$ | Com fonte ideal e carga suficientemente longa, a tensão final no condensador é $V_{\max}=E$. |
| «C = 50 mF» | ✅ (2) Capacidade elétrica $C=50\,\mathrm{mF}$ | A constante de tempo depende da capacidade: $\tau=R_{eq}C$. Converter mF em F antes de calcular resistências. |
| «inicialmente o condensador está completamente descarregado» | ✅ (3) $V_C(0)=0\,\mathrm V$; carga inicial nula | Justifica a expressão exponencial de carga com condição inicial nula. |
| «Liga-se o interruptor K» | ✅ (4) K fechado durante a carga | A fonte mantém a tensão entre A e B; $R_1$ é a resistência do percurso de carga. |
| «após 2 s, a tensão aos terminais do condensador é de 20 V» | ✅ (5) $t_c=2\,\mathrm{s}$; ✅ (6) $V_c(t_c)=20\,\mathrm V$ | Permite isolar a constante de tempo de carga através de um logaritmo natural. |
| «Espera-se tempo suficiente para que o condensador carregue. Calcule o tempo de carga.» | 🟧 [3] Tempo de carga $t_{\mathrm{carga}}$ a calcular | A sebenta define a conclusão prática da carga por $5\tau$; a carga exatamente completa é um limite assintótico. |
| «Uma vez carregado, desliga-se o interruptor K» | ✅ (7) K aberto; tensão inicial da descarga aproximadamente igual à tensão final de carga | A fonte deixa de fornecer corrente. Aplicar a expressão exponencial de descarga e a associação em série de $R_1$ e $R_2$. |
| «após 30 s, a tensão aos terminais do condensador é de 36,5 V» | ✅ (8) $t_d=30\,\mathrm s$; ✅ (9) $V_d(t_d)=36,5\,\mathrm V$ | Permite determinar a constante de tempo de descarga e a resistência equivalente dessa fase. |
| «Calcule o valor de R1 e R2» | 🟧 [4] $R_1$ e 🟧 [7] $R_2$ a calcular | Utilizar separadamente as constantes de tempo dos dois estados do circuito. |
| Figura: $R_2$ entre A e B; $R_1$ entre A e C; fonte com K no ramo esquerdo | ✅ (10) Topologia do circuito (aqui C também identifica o componente, não um novo nó) | Justifica por que motivo $R_{eq}$ muda quando K é aberto. |

### Conceitos novos confirmados nas sebentas

**Condensador:** componente que armazena carga elétrica e energia. A sua capacidade indica a carga armazenada por unidade de diferença de potencial (`Aula 4_5.pdf`, p. 4, diapositivos 14–16).

**Circuito RC:** circuito que combina resistência e capacidade. A resistência limita a corrente; a tensão do condensador varia gradualmente. Os gráficos de carga da p. 5, diapositivos 19–20, mostram uma aproximação progressiva à tensão da fonte. Os gráficos da p. 6, diapositivos 22–23, mostram uma diminuição exponencial durante a descarga.

**Constante de tempo:** $\tau$ é o tempo característico da evolução, não o tempo total de carga. Na p. 6, diapositivo 21, o professor indica aproximadamente 63% da carga final após uma constante de tempo e considera a carga praticamente completa após cinco constantes de tempo (erro inferior a 1%).

## 3. Hipóteses implícitas e limitações

| Ref. | Hipótese / convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fonte ideal, sem resistência interna; fios e interruptor ideais | Não são dadas resistências internas nem resistências dos fios | Fixar $V_{AB}=E$ quando K está fechado; identificar os percursos elétricos. |
| (Y) | Resistências óhmicas constantes e condensador ideal de capacidade constante, sem fugas | Modelo RC adotado pelo enunciado e formulário | Aplicar as leis exponenciais com constante de tempo fixa. |
| (Z) | A carga é considerada completa segundo a convenção prática de $5\tau$ | `Aula 4_5.pdf`, p. 6, diapositivo 21 | Determinar um tempo de carga finito na alínea a). |
| (W) | A descarga começa com $V_d(0)\approx60\,\mathrm V$, depois de se aguardar tempo suficiente | O enunciado diz «uma vez carregado» | Aplicar a lei da descarga com tensão inicial de 60 V, no modelo idealizado. |
| (T) | A contagem do tempo recomeça quando K é aberto | Os 30 s referem-se à fase de descarga | Não somar os 2 s nem o tempo de carga aos 30 s. |

**Limitação:** se a expressão «completamente carregado» for interpretada como igualdade matemática exata à tensão da fonte, essa igualdade só ocorre no limite $t\to\infty$. A solução de exame utiliza a convenção prática (Z) e idealiza a tensão inicial da descarga como 60 V (W). Se a abertura ocorresse exatamente após $5\tau$, a tensão inicial seria ligeiramente inferior a 60 V; ver secção 7.

## 4. Fórmulas do formulário, símbolos e unidades

Todas as expressões físicas utilizadas abaixo constam da **página 1 de `Formulário.pdf`**. As transformações algébricas, logaritmos, conversões de unidades e a convenção prática dos cinco tempos característicos são identificadas separadamente. A letra $e$ que aparece nas exponenciais é a base dos logaritmos naturais, não a carga elementar nem a força eletromotriz $E$.

### 4.1. Tensão durante a carga

**Expressão original (formulário, p. 1):**

$$
V(t)=V_{\mathrm{máxima}}\left(1-e^{-t/\tau}\right)
$$

Justificação: ✅ (3), (4), (5), (6) descrevem uma carga a partir de zero. ✅ (1) fornece a tensão limite no modelo (X), (Y). Confirmação na sebenta, p. 5, diapositivos 19–20.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V(t)$ | Tensão no condensador no instante t | V |
| $V_{\mathrm{máxima}}$ | Tensão limite durante a carga | V |
| $t$ | Tempo desde o fecho de K | s |
| $\tau$ | Constante de tempo de carga | s |
| $e$ | Base dos logaritmos naturais | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V(t_c)$ | V | V | 20, ✅ (6) |
| $V_{\mathrm{máxima}}$ | V | V | 60, ✅ (1), (X), demonstrado na secção 5 |
| $t_c$ | s | s | 2, ✅ (5) |
| $\tau_c$ | s | s | 🟧 [2] A calcular |
| $e$ | — | — | Constante matemática; usar ln para inverter a exponencial |

### 4.2. Constante de tempo

**Expressão original (formulário, p. 1):**

$$\tau=R_{eq}C$$

Justificação: ✅ (2), (4), (7), (10) identificam um circuito RC com dois percursos distintos. Hipóteses (X), (Y). A sebenta, p. 6, diapositivo 21, explica o significado físico da constante de tempo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\tau$ | Constante de tempo da fase considerada | s |
| $R_{eq}$ | Resistência equivalente relevante para o condensador | Ω |
| $C$ | Capacidade elétrica | F |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\tau_c$ | s | s | 🟧 [2] A calcular |
| $R_{eq,c}=R_1$ | Ω | Ω | 🟧 [4] A calcular; topologia (10), (X) |
| $\tau_d$ | s | s | 🟧 [5] A calcular |
| $R_{eq,d}$ | Ω | Ω | 🟧 [6] A calcular; topologia (10), (7) |
| $C$ | F | F | ✅ (2), 50 mF; converter em [1] |

### 4.3. Tensão durante a descarga

**Expressão original (formulário, p. 1):**

$$V(t)=V_{\mathrm{máxima}}e^{-t/\tau}$$

Na descarga, o símbolo $V_{\mathrm{máxima}}$ representa a tensão inicial $V_d(0)$, não uma tensão que continua a ser fornecida pela fonte.

Justificação: ✅ (7), (8), (9) descrevem a descarga. Hipóteses (X), (Y), (W), (T). Sebenta, p. 6, diapositivos 22–23.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V(t)$ | Tensão durante a descarga | V |
| $V_{\mathrm{máxima}}$ | Tensão inicial da descarga | V |
| $t$ | Tempo desde a abertura de K | s |
| $\tau$ | Constante de tempo da descarga | s |
| $e$ | Base dos logaritmos naturais | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_d(t_d)$ | V | V | 36,5, ✅ (9) |
| $V_d(0)$ | V | V | 60, ✅ (1), (W) |
| $t_d$ | s | s | 30, ✅ (8), (T) |
| $\tau_d$ | s | s | 🟧 [5] A calcular |
| $e$ | — | — | Constante matemática |

### 4.4. Resistências em série

**Expressão original (formulário, p. 1):**

$$R_{eq}=\sum_i R_i$$

Justificação: ✅ (7), (10). Com K aberto, o nó A não oferece um caminho fechado adicional pela fonte. A mesma corrente de descarga passa sucessivamente por $R_1$ e $R_2$. Hipóteses (X), (Y). Sebenta, p. 3, diapositivo 11.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente do percurso | Ω |
| $R_i$ | Cada resistência integrante da associação | Ω |
| $i$ | Índice dos componentes da associação | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_{eq,d}$ | Ω | Ω | 🟧 [6] A calcular |
| $R_1$ | Ω | Ω | 🟧 [4] A calcular |
| $R_2$ | Ω | Ω | 🟧 [7] A calcular |
| $i$ | — | — | 1 e 2; figura ✅ (10) |

### 4.5. Lei de Ohm e lei das malhas — fundamentação dos percursos

**Expressões originais (formulário, p. 1):**

$$V=RI \qquad\qquad \sum_i V_i=0$$

Justificação: ✅ (1), (4), (7), (10), hipóteses (X), (Y). Estas relações permitem compreender que $R_2$ não determina a constante de carga e confirmar a associação de descarga. Sebenta, p. 2, diapositivo 6 (lei de Ohm); p. 3, diapositivo 10 (leis de Kirchhoff).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial no resistor | V |
| $R$ | Resistência do componente | Ω |
| $I$ | Intensidade da corrente no componente | A |
| $V_i$ | Variação algébrica de potencial de cada elemento da malha | V |
| $i$ | Índice dos elementos da malha | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_{AB}=E$ (K fechado) | V | V | 60, ✅ (1), (X) |
| $V_C$ | V | V | 0 inicialmente, ✅ (3); 20 em 2 s, ✅ (5), (6); 36,5 após 30 s de descarga, ✅ (8), (9) |
| $R_1$, $R_2$ | Ω | Ω | 🟧 [4], [7] A calcular |
| $I_c$, $I_d$ | A | A | Variáveis durante as fases; não são pedidas numericamente |
| $V_i$ | V | V | Fonte, quedas nos resistores e tensão do condensador; sinais definidos pela malha |
| $i$ | — | — | Índice dos elementos percorridos |

### 4.6. Convenção de tempo de carga — não é uma nova lei física

A sebenta `Aula 4_5.pdf`, p. 6, diapositivo 21, indica que a carga está completa para $t=5\tau$ (a menos de 1%). Também se pode verificar esta convenção diretamente na expressão de carga do formulário:

$$\frac{V(5\tau)}{V_{\mathrm{máxima}}}=1-e^{-5}\approx0,993262$$

Logo, falta aproximadamente 0,674% da tensão limite. Por isso, adotamos (Z):

$$t_{\mathrm{carga}}\approx5\tau_c$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $t_{\mathrm{carga}}$ | Tempo de carga praticamente completa | s |
| $\tau_c$ | Constante de tempo de carga | s |
| 5 | Número de constantes de tempo adotado pela sebenta | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $t_{\mathrm{carga}}$ | s | s | 🟧 [3] A calcular |
| $\tau_c$ | s | s | 🟧 [2] A calcular |
| 5 | — | — | Convenção (Z), sebenta p. 6, diap. 21 |

## 5. Organização dos dados por objeto e identificação dos percursos

### 5.1. Fonte e interruptor K

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Força eletromotriz | $E$ | ✅ (1) 60 V | Já está no SI | 60 V |
| Tensão entre A e B durante a carga | $V_{AB}$ | ✅ (1), (4), (X) | Igual à tensão da fonte ideal | 60 V |
| Estado do interruptor na carga | K | ✅ (4) | Fechado | Fonte ligada |
| Estado do interruptor na descarga | K | ✅ (7) | Aberto | Ramo da fonte interrompido |

### 5.2. Condensador

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C$ | ✅ (2) 50 mF | Multiplicar por $10^{-3}$ | 🟧 [1] A calcular |
| Tensão inicial da carga | $V_c(0)$ | ✅ (3) | Nenhuma | 0 V |
| Tensão limite da carga | $V_{\max}$ | ✅ (1), (X), (Y) | Igual a E no limite | 60 V |
| Tensão medida na carga | $V_c(2)$ | ✅ (6) | Nenhuma | 20 V |
| Tensão inicial da descarga | $V_d(0)$ | ✅ (7), (W) | Aproximar pela tensão limite | 60 V (modelo) |
| Tensão medida na descarga | $V_d(30)$ | ✅ (9) | Nenhuma | 36,5 V |

### 5.3. Resistência R1

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_1$ | Desconhecida | Constante de tempo de carga dividida pela capacidade | 🟧 [4] A calcular |
| Posição | — | ✅ (10) | Em série com C no ramo direito quando K fechado | Percorrida na carga e na descarga |

### 5.4. Resistência R2

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_2$ | Desconhecida | Resistência de descarga menos $R_1$ | 🟧 [7] A calcular |
| Posição | — | ✅ (10) | Entre A e B; ramo independente da carga quando K fechado | Percorrida pela corrente de descarga quando K aberto |

### 5.5. Conjuntos e tempos

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Tempo medido durante a carga | $t_c$ | ✅ (5) | Nenhuma | 2 s |
| Constante de tempo da carga | $\tau_c$ | ✅ (5), (6) | Inverter a exponencial de carga | 🟧 [2] A calcular |
| Tempo de carga prática | $t_{\mathrm{carga}}$ | (Z) | Cinco constantes de tempo | 🟧 [3] A calcular |
| Tempo medido durante a descarga | $t_d$ | ✅ (8) | Nenhuma | 30 s |
| Constante de tempo da descarga | $\tau_d$ | ✅ (8), (9) | Inverter a exponencial de descarga | 🟧 [5] A calcular |
| Resistência equivalente de descarga | $R_{eq,d}$ | ✅ (7), (10) | Dividir a constante de tempo pela capacidade | 🟧 [6] A calcular |

### Por que não usamos R1 + R2 na carga?

Com K fechado, temos dois caminhos entre os nós A e B: diretamente através de $R_2$, e através de $R_1$ e C. A fonte ideal mantém a diferença de potencial em 60 V, independentemente da corrente que percorre o ramo de $R_2$. Aplicando a lei das malhas e a lei de Ohm apenas ao percurso fonte–$R_1$–C:

$$E-R_1 I_c-V_C=0$$

| Símbolo | Valor / origem | Unidade |
|---|---|---|
| $E$ | 60, ✅ (1) | V |
| $R_1$ | A calcular [4] | Ω |
| $I_c$ | Corrente de carga, variável e não pedida | A |
| $V_C$ | Tensão variável no condensador, ✅ (3), (6) | V |

Daqui resulta $R_1 I_c=E-V_C$. A resistência $R_2$ não aparece na equação do ramo de carga. Quando $V_C$ se aproxima de E, $I_c$ aproxima-se de zero, mesmo que $R_2$ continue a ser percorrida por corrente da fonte.

**Conclusão topológica:** $R_{eq,c}=R_1$. Não se trata da resistência equivalente vista pela fonte, mas da resistência que determina a evolução da tensão do condensador.

### Por que usamos R1 + R2 na descarga?

Com K aberto, a corrente não pode passar pela fonte. O percurso fechado é da placa superior de C através de $R_1$, depois $R_2$, e de volta à placa inferior. A mesma corrente $I_d$ atravessa as duas resistências. Pela lei das malhas e de Ohm:

$$V_C-R_1 I_d-R_2 I_d=0$$

| Símbolo | Valor / origem | Unidade |
|---|---|---|
| $V_C$ | Tensão de descarga variável, ✅ (7), (9) | V |
| $R_1$ | A calcular [4] | Ω |
| $R_2$ | A calcular [7] | Ω |
| $I_d$ | Corrente de descarga, variável e não pedida | A |

Reagrupando: $V_C=(R_1+R_2)I_d$. É precisamente a associação em série definida no formulário. Assim, $R_{eq,d}=R_1+R_2$.

## 6. Resolução — fórmula → valores → substituição → cálculos → resultado

# Alínea a) Tempo de carga

### 🟧 [1] Converter a capacidade para farad

**Objetivo:** garantir unidades SI para as constantes de tempo e resistências.

**Relação de conversão:** $1\,\mathrm{mF}=10^{-3}\,\mathrm F$ (prefixo mili, não micro).

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $C$ original | 50 | mF | ✅ (2) |
| $C$ convertido | A calcular | F | 🟧 [1] |

**Substituição e cálculo:**

$$C=50\times10^{-3}\,\mathrm F=0,050\,\mathrm F$$

**Resultado [1]:** $\boxed{C=0,050\,\mathrm F}$.

**Próximo passo:** a medição de tensão permite determinar a constante de tempo de carga; a capacidade será utilizada quando procurarmos as resistências.

### 🟧 [2] Determinar a constante de tempo de carga

**Objetivo:** obter $\tau_c$ a partir da tensão medida após 2 s.

**Fórmula original (formulário, p. 1):**

$$V(t)=V_{\mathrm{máxima}}(1-e^{-t/\tau})$$

Aplicam-se ✅ (1), (3)–(6), (X), (Y).

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $V(t_c)$ | 20 | V | ✅ (6) |
| $V_{\mathrm{máxima}}$ | 60 | V | ✅ (1), (X); secção 5 |
| $t_c$ | 2 | s | ✅ (5) |
| $\tau_c$ | A calcular | s | 🟧 [2] |
| $e$ | Base dos logaritmos naturais | — | Constante matemática |

**Substituição:**

$$20\,\mathrm V=60\,\mathrm V\left(1-e^{-2\,\mathrm s/\tau_c}\right)$$

**Cálculos — isolar a incógnita:**

1. Dividir ambos os membros pela tensão máxima (as unidades V cancelam):

$$\frac{20}{60}=1-e^{-2\,\mathrm s/\tau_c}$$

2. Isolar a exponencial:

$$e^{-2\,\mathrm s/\tau_c}=1-\frac{20}{60}=\frac{2}{3}$$

3. Aplicar o logaritmo natural a ambos os membros. O logaritmo é a operação inversa da exponencial: $\ln(e^x)=x$.

$$-\frac{2\,\mathrm s}{\tau_c}=\ln\left(\frac23\right)$$

4. Isolar a constante de tempo:

$$\tau_c=-\frac{2\,\mathrm s}{\ln(2/3)}$$

$$\tau_c=\frac{-2\,\mathrm s}{-0,4054651081081644}=4,93260692475\,\mathrm s$$

**Resultado [2]:**

$$\boxed{\tau_c=4,93260692475\,\mathrm s}$$

O resultado é positivo porque o logaritmo de um número entre zero e um é negativo. Conservamos a precisão para evitar erros de arredondamento nas resistências.

**Próximo passo:** distinguir $\tau_c$ do tempo de carga prática.

### 🟧 [3] Determinar o tempo de carga

**Objetivo:** calcular o tempo necessário para atingir aproximadamente 99,3% da tensão limite.

**Fórmula original (formulário, p. 1):**

$$V(t)=V_{\mathrm{máxima}}(1-e^{-t/\tau})$$

Pela convenção (Z) da sebenta, p. 6, diapositivo 21, o tempo de carga prática é $t_{\mathrm{carga}}=5\tau_c$. Esta é uma escolha de tolerância, não uma igualdade exata entre a tensão e o seu limite.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $t_{\mathrm{carga}}$ | A calcular | s | 🟧 [3] |
| $\tau_c$ | 4,93260692475 | s | 🟧 [2] |
| 5 | 5 | — | (Z), sebenta p. 6, diap. 21 |
| $V_{\mathrm{máxima}}$ | 60 | V | ✅ (1), (X) |
| $V(t)$ | Aproxima-se de 60; razão $1-e^{-5}$ | V | Convenção (Z), fórmula original |
| $e$ | Base dos logaritmos naturais | — | Constante matemática |

**Substituição e cálculos:**

$$t_{\mathrm{carga}}=5\times4,93260692475\,\mathrm s=24,6630346238\,\mathrm s$$

**Resultado [3] — resposta da alínea a):**

$$\boxed{t_{\mathrm{carga}}\approx24,7\,\mathrm s}$$

**Comparação com o professor:** coincide com os 24,7 s da solução impressa. O tempo conta desde o fecho de K; não são 24,7 s adicionais aos 2 s já decorridos. A carga matematicamente exata exige um tempo infinito, mas não é essa a convenção de exame.

---

# Alínea b) Determinar R1 e R2

### 🟧 [4] Calcular R1 através da fase de carga

**Objetivo:** obter a resistência do ramo que carrega o condensador.

**Fórmula original (formulário, p. 1):**

$$\tau=R_{eq}C$$

Pela análise da secção 5, $R_{eq,c}=R_1$ (X), (Y), ✅ (4), (10). Logo:

$$\tau_c=R_1C\quad\Longrightarrow\quad R_1=\frac{\tau_c}{C}$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R_{eq,c}=R_1$ | A calcular | Ω | 🟧 [4] |
| $\tau_c$ | 4,93260692475 | s | 🟧 [2] |
| $C$ | 0,050 | F | 🟧 [1] |

**Substituição:**

$$R_1=\frac{4,93260692475\,\mathrm s}{0,050\,\mathrm F}$$

**Cálculos:**

$$R_1=98,6521384951\,\Omega$$

**Resultado [4]:** $\boxed{R_1\approx98,65\,\Omega}$.

**Próximo passo:** obter a constante de tempo de descarga usando os 30 s e os 36,5 V. Não podemos usar $\tau_c$ porque o percurso mudou.

### 🟧 [5] Calcular a constante de tempo de descarga

**Objetivo:** determinar $\tau_d$ pela tensão medida após a abertura de K.

**Fórmula original (formulário, p. 1):**

$$V(t)=V_{\mathrm{máxima}}e^{-t/\tau}$$

Aplicam-se ✅ (7), (8), (9), (X), (Y), (W), (T).

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $V_d(t_d)$ | 36,5 | V | ✅ (9) |
| $V_{\mathrm{máxima}}=V_d(0)$ | 60 | V | ✅ (1), (W) |
| $t_d$ | 30 | s | ✅ (8), (T) |
| $\tau_d$ | A calcular | s | 🟧 [5] |
| $e$ | Base dos logaritmos naturais | — | Constante matemática |

**Substituição:**

$$36,5\,\mathrm V=60\,\mathrm V\,e^{-30\,\mathrm s/\tau_d}$$

**Cálculos:**

$$\frac{36,5}{60}=e^{-30\,\mathrm s/\tau_d}$$

$$\ln\left(\frac{36,5}{60}\right)=-\frac{30\,\mathrm s}{\tau_d}$$

$$\tau_d=-\frac{30\,\mathrm s}{\ln(36,5/60)}=60,3582501608\,\mathrm s$$

**Resultado [5]:**

$$\boxed{\tau_d\approx60,35825\,\mathrm s}$$

**Próximo passo:** utilizar esta constante para determinar a soma das duas resistências.

### 🟧 [6] Calcular a resistência equivalente durante a descarga

**Objetivo:** obter a resistência total percorrida pela corrente de descarga.

**Fórmula original (formulário, p. 1):**

$$\tau=R_{eq}C$$

A resistência equivalente é a do percurso identificado na secção 5: $R_{eq,d}=R_1+R_2$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R_{eq,d}$ | A calcular | Ω | 🟧 [6] |
| $\tau_d$ | 60,3582501608 | s | 🟧 [5] |
| $C$ | 0,050 | F | 🟧 [1] |

**Isolamento e substituição:**

$$R_{eq,d}=\frac{\tau_d}{C}=\frac{60,3582501608\,\mathrm s}{0,050\,\mathrm F}$$

**Cálculo e resultado [6]:**

$$\boxed{R_{eq,d}=1207,16500322\,\Omega}$$

**Próximo passo:** a resistência total inclui $R_1$ e $R_2$, pelo que devemos retirar a contribuição de $R_1$.

### 🟧 [7] Calcular R2

**Objetivo:** determinar a segunda resistência física do circuito.

**Fórmula original (formulário, p. 1):**

$$R_{eq}=\sum_i R_i$$

A associação em série na descarga foi demonstrada na secção 5, com ✅ (7), (10), (X), (Y).

$$R_{eq,d}=R_1+R_2$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R_{eq,d}$ | 1207,16500322 | Ω | 🟧 [6] |
| $R_1$ | 98,6521384951 | Ω | 🟧 [4] |
| $R_2$ | A calcular | Ω | 🟧 [7] |
| $i$ | 1, 2 | — | Componentes do percurso de descarga ✅ (10) |

**Isolamento e substituição:**

$$R_2=R_{eq,d}-R_1$$

$$R_2=1207,1650032159\,\Omega-98,6521384951\,\Omega$$

**Cálculo e resultado [7]:**

$$\boxed{R_2=1108,51286472\,\Omega}$$

### Resposta final da alínea b)

Apresentando os resultados com uma casa decimal, para comparação com o professor:

$$\boxed{R_1\approx98,7\,\Omega\qquad R_2\approx1108,5\,\Omega}$$

| Grandeza | Resultado com precisão conservada | Professor | Diferença (calculado menos professor) |
|---|---:|---:|---:|
| $R_1$ | 98,6521 Ω | 98,8 Ω | −0,1479 Ω |
| $R_2$ | 1108,5129 Ω | 1108,4 Ω | +0,1129 Ω |

São diferenças inferiores a 0,15 Ω. A solução impressa é compatível com pequenas aproximações intermédias: por exemplo, usar $\tau_c=4,94\,\mathrm s$ daria 98,8 Ω e usar $R_{eq,d}=1207,2\,\Omega$ com esse valor daria 1108,4 Ω. Isto exemplifica uma possível origem, não confirma o método usado pelo professor. O arredondamento normal de $4,9326069$ a duas casas decimais seria 4,93, e não 4,94. Não alteramos os cálculos para forçar a coincidência.

## 7. Verificação e interpretação física

### 7.1. Unidades

Da lei de Ohm, $\Omega=\mathrm V/\mathrm A$. Da relação original $V=Q/C$ (formulário p. 1), $\mathrm F=\mathrm C/\mathrm V$, e da definição de corrente $I=\Delta Q/\Delta t$ (formulário p. 1), $\mathrm A=\mathrm C/\mathrm s$. Assim:

$$\Omega\cdot\mathrm F=\frac{\mathrm V}{\mathrm A}\frac{\mathrm C}{\mathrm V}=\frac{\mathrm C}{\mathrm A}=\mathrm s$$

Portanto $\tau$ tem unidade segundo e $\tau/C$ tem unidade ohm. Os expoentes $-t/\tau$ e os argumentos dos logaritmos são adimensionais.

### 7.2. Substituir as resistências calculadas nas fórmulas originais

**Carga** — fórmula original $\tau=R_{eq}C$ e $V(t)=V_{\mathrm{máxima}}(1-e^{-t/\tau})$, formulário p. 1:

| Símbolo | Valor / origem | Unidade |
|---|---|---|
| $R_{eq,c}=R_1$ | 98,6521384951 [4] | Ω |
| $C$ | 0,050 [1] | F |
| $\tau_c$ | A verificar; [2] | s |
| $V_{\max}$ | 60 ✅ (1), (X) | V |
| $t_c$ | 2 ✅ (5) | s |
| $V(t_c)$ | A verificar; ✅ (6) | V |
| $e$ | Constante matemática | — |

$$\tau_c=(98,6521384951\,\Omega)(0,050\,\mathrm F)=4,93260692475\,\mathrm s$$

$$V(2\,\mathrm s)=60\,\mathrm V\left(1-e^{-2/4,93260692475}\right)=20,0\,\mathrm V$$

**Descarga** — fórmula original $\tau=R_{eq}C$, $R_{eq}=\sum_i R_i$ e $V(t)=V_{\mathrm{máxima}}e^{-t/\tau}$, formulário p. 1:

| Símbolo | Valor / origem | Unidade |
|---|---|---|
| $R_1$ | 98,6521384951 [4] | Ω |
| $R_2$ | 1108,51286472 [7] | Ω |
| $R_{eq,d}$ | A verificar; [6] | Ω |
| $C$ | 0,050 [1] | F |
| $\tau_d$ | A verificar; [5] | s |
| $V_{\max}$ | 60 ✅ (1), (W) | V |
| $t_d$ | 30 ✅ (8) | s |
| $V(t_d)$ | A verificar; ✅ (9) | V |
| $i$ | 1, 2 | — |
| $e$ | Constante matemática | — |

$$\tau_d=(98,6521384951+1108,51286472)\,\Omega\times0,050\,\mathrm F=60,3582501608\,\mathrm s$$

$$V(30\,\mathrm s)=60\,\mathrm V\,e^{-30/60,3582501608}=36,5\,\mathrm V$$

Ambas as medições são reproduzidas pelos resultados calculados. A descarga é mais lenta porque o percurso apresenta uma resistência maior.

### 7.3. E se K fosse aberto exatamente após cinco constantes de tempo?

Esta é uma análise de sensibilidade, não uma condição adicional do enunciado. Pela fórmula de carga do formulário, com os valores de ✅ (1) e [2] e a convenção (Z):

$$V_c(5\tau_c)=60(1-e^{-5})\,\mathrm V\approx59,5957\,\mathrm V$$

Nesse caso, a tensão inicial efetiva da descarga seria 59,5957 V e não exatamente 60 V. A mesma dedução de [5] daria $\tau_d=-30/\ln(36,5/59,5957)\,\mathrm s$, e [6] e [7] produziriam resistências ligeiramente diferentes. O enunciado diz que se espera tempo suficiente para que o condensador carregue; não fixa o instante exato de abertura em $5\tau_c$. Por isso, adotamos a aproximação de condensador plenamente carregado (W) para a resposta principal. Em termos estritos, sem a duração exata da carga ou uma tensão inicial de descarga medida, os resultados de [5]–[7] são condicionados a essa tensão inicial.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | Circuitos RC, carga/descarga de condensadores, associação de resistências, lei de Ohm e lei das malhas. |
| Como reconhecer? | «Inicialmente descarregado», «liga-se K», «após 2 s», «uma vez carregado, desliga-se K» e «após 30 s». |
| Fórmulas? | $V(t)=V_{\max}(1-e^{-t/\tau})$ na carga; $V(t)=V_{\max}e^{-t/\tau}$ na descarga; $\tau=R_{eq}C$; $R_{eq}=\sum_iR_i$ em série. Todas no formulário p. 1. |
| Hipóteses? | Fonte, interruptor, fios e condensador ideais; carga prática a $5\tau$; descarga a partir de aproximadamente 60 V. |
| Resposta a) | 24,7 s — coincide com o professor. |
| Resposta b) | $R_1\approx98,7\,\Omega$, $R_2\approx1108,5\,\Omega$ — pequenas diferenças face a 98,8 Ω e 1108,4 Ω da solução impressa. |

**O que memorizar:**

1. Identificar o percurso de corrente em cada estado do interruptor. Não usar automaticamente a mesma resistência equivalente nas duas fases.
2. A constante de tempo não é o tempo total de carga; a sebenta usa cinco constantes de tempo para carga praticamente completa.
3. Converter mF em F: o prefixo mili significa $10^{-3}$.
4. Isolar a exponencial antes de aplicar ln. Não confundir a expressão de carga com a expressão de descarga.
5. Conservar os valores intermédios com precisão; arredondar apenas na apresentação da resposta.
6. Na descarga, a tensão máxima da expressão corresponde à tensão no condensador no instante em que se abre o interruptor, e não a uma fonte ainda ligada.

## 9. Utilização no VS Code

Extrair o ZIP para uma pasta, manter o Markdown e `Esquema_Exercicio_19.png` no mesmo diretório e abrir este ficheiro. Pressionar `Ctrl + Shift + V` para pré-visualizar as tabelas, imagem e equações. A versão JPEG é incluída como alternativa de visualização. A referência à imagem é relativa para que funcione fora do ChatGPT.
