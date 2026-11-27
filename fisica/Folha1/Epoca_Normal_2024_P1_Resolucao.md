# Época Normal 2024 — P.1 | Eletrostática

![Esboço visual](Esquema_Normal_2024_P1.png)

> Partícula carregada entre duas placas paralelas — identificação da partícula, campo elétrico, aceleração e conservação da energia.
>
> Cotação: a) 5%; b) 8%; c) 8%; d) 9%. Total: 30%.

O esquema representa a mesma partícula em três instantes, não três partículas diferentes. Escolhemos o eixo $x$ horizontal, positivo da placa 1 para a placa 2, e o ponto M a meio da separação. Os comprimentos das setas são ilustrativos. A seta da velocidade indica o movimento para a direita; as setas do campo e da força apontam no sentido que será demonstrado.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «uma partícula carregada, move-se para a direita entre duas placas paralelas carregadas» | Velocidade com componente $v_x>0$ enquanto avança; há um campo elétrico entre placas. | A relação $\vec F=q\vec E$ permite relacionar a força e o sinal da carga. A geometria das placas permite modelar o campo como uniforme no interior (X). |
| «separadas por uma distância d = 2,00 mm» | ✅ (1) $d=2,00\,\mathrm{mm}$. | A separação entre as placas e os potenciais permitem aplicar $\lvert\vec E\rvert=\Delta V/d$ (com $\Delta V$ em módulo). |
| «V₁ = - 70,0 V e V₂ = - 50,0 V» | ✅ (2) $V_1=-70,0\,\mathrm V$; ✅ (3) $V_2=-50,0\,\mathrm V$. | A diferença de potencial tem de ser calculada com os sinais. O campo aponta para o potencial menor; o trabalho pode ser calculado com $W_{A\to B}=q(V_A-V_B)$. |
| «lançada da placa da esquerda (V₁), com uma velocidade inicial de 90 km/s» | ✅ (4) $v_0=90\,\mathrm{km/s}$; sentido $+x$. | A energia cinética inicial é obtida por $E_C=mv^2/2$; não parte do repouso. |
| «e a sua velocidade foi diminuindo» | ✅ (5) O módulo da velocidade diminui no movimento para a direita. Não é dado o valor da aceleração. | A aceleração longitudinal é negativa; pela segunda lei de Newton e pela força elétrica podemos identificar o sinal de $q$, sob (Y). |
| «se a partícula é um eletrão ou um protão» | Alternativas restringem a identidade da partícula. | Após identificar o sinal, escolhe-se a carga e a massa na página 2 do formulário. |
| «campo elétrico no ponto intermédio entre as placas» | M fica a $d/2$ de cada placa. | No modelo uniforme, o campo em M é o mesmo que no resto do interior. Usa-se a separação inteira com a diferença de potencial inteira. |
| «vetor aceleração da partícula quando esta passa no ponto intermédio» | Incógnita vetorial $\vec a$. | Combinar $\vec F=q\vec E$ e $\sum_i\vec F_i=m\vec a$. |
| «velocidade ... ao chegar à placa 2» | Incógnita $\vec v_2$; estado final no potencial $V_2$. | Usar $E_P=qV$, $\Delta E_C=-\Delta E_P$ e $E_C=mv^2/2$. Verificar se a chegada é possível. |

**Conceitos novos:** o potencial elétrico é uma grandeza escalar, em volts, que representa energia potencial por unidade de carga; o campo elétrico é vetorial e determina a força por unidade de carga positiva. Uma velocidade positiva não implica uma aceleração positiva. Uma partícula pode avançar e, ao mesmo tempo, perder rapidez.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Placas paralelas, campo eletrostático uniforme no interior, efeitos de bordo desprezáveis. | O enunciado e a figura apresentam duas placas paralelas e pedem o campo no ponto intermédio. A sebenta Aula 4_5, p. 4, diapositivos 15–16, adota precisamente este modelo. | Determinar o campo com a diferença de potencial e a separação total. |
| (Y) | A força elétrica é a única força relevante; não há colisões, resistência do meio, campo magnético ou outras forças longitudinais significativas. | A única interação indicada é a elétrica; a figura mostra movimento longitudinal. | Identificar a partícula pela desaceleração, obter a aceleração e aplicar a conservação da energia elétrica e cinética. |
| (Z) | Movimento clássico, massa e carga constantes; partícula inicialmente dirigida segundo $+x$. | A velocidade inicial é muito inferior à velocidade da luz e a figura mostra lançamento horizontal. | Usar a segunda lei de Newton e $E_C=mv^2/2$. |
| (H) | A partícula é uma das duas espécies propostas: eletrão ou protão. | A alínea a) impõe essa alternativa. | Associar o sinal da carga à identidade e selecionar as constantes físicas. |

Não é necessário conhecer a área das placas, a carga total de cada placa, a permissividade do meio ou a distância ao solo. Os potenciais e a distância são suficientes no modelo uniforme. Não se pode deduzir o sinal da carga absoluta de cada placa apenas por ambos os potenciais serem negativos: o que interessa é a diferença entre eles. Se outras forças longitudinais fossem significativas, a identificação pela desaceleração não seria única.

### Confirmação nas sebentas do projeto

| Documento | Localização | Conceito confirmado |
|---|---|---|
| `2_3_aulas_cargas_campos_potencial.pdf` | p. 9, diapositivo 17 — Carga pontual num campo elétrico constante | Campo uniforme implica aceleração constante; relação $F_e=qE=ma$. |
| Mesmo documento | p. 14, diapositivo 27 — Energia potencial elétrica | Força elétrica conservativa; $\Delta U=-W$ e conservação de energia mecânica. |
| Mesmo documento | p. 14, diapositivo 28 — Potencial elétrico | Potencial como energia por unidade de carga; diferença de potencial e sinal do trabalho. |
| `Aula 4_5.pdf` | p. 4, diapositivos 15–16 — Condensadores | Campo uniforme desprezando bordos; $\Delta V=\lvert\vec E\rvertd$. |

As páginas indicadas são as páginas dos PDF; os diapositivos são a numeração impressa. A escolha das fórmulas é fundamentada pelos excertos do enunciado, não pela mera existência de um exemplo na sebenta.

## 3. Fórmulas físicas do formulário e unidades SI

Todas as expressões físicas usadas abaixo constam da página 1 de `Formulário.pdf`; as relações adicionais são deduções algébricas destas expressões. A página 2 fornece as constantes. As tabelas de aplicação aparecem imediatamente depois de cada fórmula nesta secção e são retomadas durante os cálculos.

### F1 — Campo elétrico uniforme

$$\lvert\vec E\rvert=\frac{\Delta V}{d}$$

Original: formulário, p. 1, primeira linha. Aqui o numerador da fórmula do módulo é entendido como diferença de potencial positiva (módulo). Justificação: ✅ (1), (2), (3); hipótese (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\lvert\vec E\rvert$ | Intensidade do campo elétrico | V/m = N/C |
| $\Delta V$ | Módulo da diferença de potencial nesta fórmula | V |
| $d$ | Separação entre placas | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\lvert\vec E\rvert$ | V/m | V/m | A calcular [3] |
| $\Delta V$ | V | V | A calcular [1] a partir de ✅ (2), (3) |
| $d$ | m | m | ✅ (1): 2,00 mm, a converter |

### F2 — Força elétrica

$$\vec F=q\vec E$$

Original: formulário, p. 1, primeira linha. Justificação: ✅ (5) e partícula carregada; (X), (Y), (H). Permite determinar o sinal de $q$ e calcular a força.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec E$ | Campo elétrico | N/C = V/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F$ | N | N | Sentido a identificar [2]; vetor a calcular [5] |
| $q$ | C | C | Sinal a identificar [2]; valor [4] |
| $\vec E$ | N/C | N/C | Vetor a calcular [3] |

### F3 — Segunda lei de Newton

$$\sum_i\vec F_i=m\vec a$$

Original: formulário, p. 1, linha que contém a frequência e a velocidade angular. Justificação: ✅ (5), e pedido do vetor aceleração; (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\sum_i\vec F_i$ | Resultante de todas as forças | N |
| $m$ | Massa da partícula | kg |
| $\vec a$ | Aceleração | m/s² |
| $i$ | Índice das forças somadas | Sem unidade |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\sum_i\vec F_i$ | N | N | A calcular [5] (apenas força elétrica, Y) |
| $m$ | kg | kg | A selecionar [4], formulário p. 2 |
| $\vec a$ | m/s² | m/s² | A calcular [6] |
| $i$ | — | — | Apenas uma força relevante (Y) |

### F4 — Energia cinética

$$E_C=\frac12 mv^2$$

Original: formulário, p. 1, segunda linha. Justificação: ✅ (4) e velocidade final solicitada; (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_C$ | Energia cinética | J |
| $m$ | Massa | kg |
| $v$ | Módulo da velocidade | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E_C$ | J | J | A calcular [8] inicial e [9] final |
| $m$ | kg | kg | A selecionar [4] |
| $v$ | m/s | m/s | ✅ (4), a converter [7]; $v_2$ a calcular [10] |

### F5 — Energia potencial elétrica

$$E_P=qV$$

Original: formulário, p. 1, segunda linha. Justificação: ✅ (2), (3) e partícula carregada; (X), (Z). Subtraindo os estados, obtém-se $\Delta E_P=q(V_2-V_1)$ para carga constante.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_P$ | Energia potencial elétrica | J |
| $q$ | Carga com sinal | C |
| $V$ | Potencial elétrico no ponto ocupado | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E_P$ | J | J | Variação a calcular [9] |
| $q$ | C | C | A selecionar [4] |
| $V$ | V | V | $V_1=-70,0$ ✅ (2); $V_2=-50,0$ ✅ (3) |

### F6 — Conservação da energia

$$\Delta E_C=-\Delta E_P$$

Original: formulário, p. 1, segunda linha. Justificação: ✅ (4), (5) e potenciais ✅ (2), (3); hipótese (Y), força elétrica conservativa (sebenta p. 14, diapositivo 27).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\Delta E_C$ | Energia cinética final menos inicial | J |
| $\Delta E_P$ | Energia potencial final menos inicial | J |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\Delta E_C$ | J | J | A calcular [9] |
| $\Delta E_P$ | J | J | A calcular [9] com F5 |

### F7 — Trabalho elétrico (verificação e justificação do sentido do campo)

$$W_{A\to B}=q(V_A-V_B),\qquad W=\vec F\cdot\vec d$$

Originais: formulário, p. 1, segunda linha. Justificação: ✅ (1), (2), (3), movimento entre placas; (X), (Y), (Z). A segunda expressão é adequada à força constante. Com F2, permitem deduzir o sentido do campo sem memorizar uma regra isolada.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W_{A\to B}$, $W$ | Trabalho da força elétrica | J |
| $q$ | Carga com sinal | C |
| $V_A,V_B$ | Potenciais inicial e final | V |
| $\vec F$ | Força constante | N |
| $\vec d$ | Vetor deslocamento entre as placas | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $W$ | J | J | A calcular na verificação |
| $q$ | C | C | A selecionar [4]; não nula |
| $V_A,V_B$ | V | V | Placas 1 e 2: ✅ (2), (3) |
| $\vec F$ | N | N | A calcular [5] |
| $\vec d$ | m | m | ✅ (1), no sentido $+x$ |

## 4. Inventário das incógnitas e sequência de cálculo

| Referência | Alínea | Grandeza | Unidade SI | Estado antes de calcular |
|---|---|---|---|---|
| 🟧 [1] | a) | $\Delta V_{1\to2}$ | V | A calcular |
| 🟧 [2] | a) | Sinal de $q$ e identidade da partícula | — | A identificar |
| 🟧 [3] | b) | $\vec E$ | V/m | A calcular (inclui conversão de $d$) |
| 🟧 [4] | c) | $q,m$ | C, kg | A selecionar do formulário |
| 🟧 [5] | c) | $\vec F$ | N | A calcular |
| 🟧 [6] | c) | $\vec a$ | m/s² | A calcular |
| 🟧 [7] | d) | $v_0$ em SI | m/s | A converter |
| 🟧 [8] | d) | $E_{C,1}$ | J | A calcular |
| 🟧 [9] | d) | $\Delta E_P,\Delta E_C,E_{C,2}$ | J | A calcular |
| 🟧 [10] | d) | $\vec v_2$ | m/s | A calcular |

## 5. Tabelas por objeto, região e estado

Os valores derivados permanecem «a calcular» até à respetiva operação na secção 6.

### Placa 1 — esquerda

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potencial | $V_1$ | ✅ (2) −70,0 V | Já em SI | −70,0 V |
| Coordenada horizontal | $x_1$ | Escolha de origem | $x_1=0$ | 0 m |

### Placa 2 — direita

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potencial | $V_2$ | ✅ (3) −50,0 V | Já em SI | −50,0 V |
| Coordenada horizontal | $x_2$ | ✅ (1) | $x_2=d$, conversão [3] | A calcular |

### Região entre as placas

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Separação | $d$ | ✅ (1) 2,00 mm | $1\,\mathrm{mm}=10^{-3}\,\mathrm m$; [3] | A converter |
| Variação de potencial | $\Delta V_{1\to2}$ | ✅ (2), (3) | Final menos inicial [1] | A calcular |
| Campo uniforme | $\vec E$ | (X), ✅ (1)–(3) | F1 e sentido [3] | A calcular |

### Partícula — entrada, ponto intermédio e saída

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Sinal e espécie | $q$ | ✅ (5), (H) | F2 e F3 [2] | A identificar |
| Massa e carga | $m,q$ | Formulário p. 2, espécie [2] | Seleção [4] | A selecionar |
| Velocidade inicial | $v_0$ | ✅ (4) 90 km/s | $1\,\mathrm{km}=10^3\,\mathrm m$ [7] | A converter |
| Força em M | $\vec F$ | F2, (Y) | [5] | A calcular |
| Aceleração em M | $\vec a$ | F3, (Y) | [6] | A calcular |
| Energia cinética inicial | $E_{C,1}$ | F4 | [8] | A calcular |
| Variação de energia potencial e energia final | $\Delta E_P,E_{C,2}$ | F5, F6 | [9] | A calcular |
| Velocidade final | $\vec v_2$ | F4, F6 | [10] | A calcular |

---

## 6. Resolução detalhada

### Alínea a) — Identificar a partícula (5%)

#### 🟧 [1] Calcular a variação de potencial e determinar o sentido do campo

**Objetivo:** identificar qual das placas tem maior potencial. O facto de ambos os potenciais serem negativos não significa que o campo seja nulo.

**Fórmulas originais:** formulário p. 1, F7 e F2:

$$W_{A\to B}=q(V_A-V_B),\qquad W=\vec F\cdot\vec d,\qquad\vec F=q\vec E$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $V_A=V_1$ | V / V | −70,0, ✅ (2) |
| $V_B=V_2$ | V / V | −50,0, ✅ (3) |
| $q$ | C / C | Não nula; valor a identificar [2], [4] |
| $W$ | J / J | Cancela ao igualar as expressões do trabalho; verificação posterior |
| $\vec F$ | N / N | Substituída por $q\vec E$ |
| $\vec E$ | V/m / V/m | A calcular [3]; sentido a deduzir |
| $\vec d$ | m / m | $d\vec e_x$, com $d>0$, ✅ (1) |
| $\Delta V_{1\to2}$ | V / V | A calcular [1] |

**Substituição e cálculo da variação (final − inicial):**

$$\Delta V_{1\to2}=V_2-V_1=(-50,0\,\mathrm V)-(-70,0\,\mathrm V)=+20,0\,\mathrm V$$

$$V_1-V_2=-20,0\,\mathrm V$$

O potencial aumenta para a direita. Para deduzir o sentido do campo a partir do formulário, igualamos os dois trabalhos no campo constante:

$$q(V_1-V_2)=q\vec E\cdot(d\vec e_x)=qE_xd$$

Como a carga é não nula, cancelamos $q$ dos dois membros. Como $d>0$:

$$E_x=\frac{V_1-V_2}{d}<0$$

**Resultado [1]:** $\boxed{\Delta V_{1\to2}=+20,0\,\mathrm V}$. O campo tem sentido para a esquerda, da placa 2 (maior potencial) para a placa 1 (menor potencial). Esta conclusão é válida sob (X) e é independente do sinal da partícula.

**Ligação:** comparar o sentido do campo com a aceleração inferida da diminuição da rapidez.

#### 🟧 [2] Identificar o sinal da carga

**Objetivo:** distinguir eletrão de protão usando o movimento, sem recorrer à massa ou à velocidade final.

**Fórmulas originais:** formulário p. 1, F2 e F3:

$$\vec F=q\vec E,\qquad\sum_i\vec F_i=m\vec a$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\vec F$ | N / N | Força elétrica; sentido a identificar |
| $q$ | C / C | Sinal a identificar [2] |
| $\vec E$ | N/C / N/C | Para a esquerda [1]; intensidade a calcular [3] |
| $\sum_i\vec F_i$ | N / N | Igual a $\vec F$ por (Y) |
| $m$ | kg / kg | Positiva; valor a selecionar [4] |
| $\vec a$ | m/s² / m/s² | Componente $a_x<0$ devido a ✅ (5) |
| $i$ | — | Uma força relevante (Y) |

**Substituição e raciocínio:** a partícula avança para a direita, $v_x>0$, mas a rapidez diminui. Assim, durante esse avanço, $a_x<0$. Como $m>0$, a componente da força resultante também é negativa:

$$F_x=ma_x<0$$

Da força elétrica resulta

$$F_x=qE_x$$

O campo tem $E_x<0$ [1]. Para o produto também ser negativo, $q$ deve ser positiva. Em símbolos:

$$q=\frac{F_x}{E_x}>0$$

Se fosse um eletrão, $q<0$ e a força elétrica apontaria para a direita; a rapidez aumentaria, ao contrário de ✅ (5).

**Resposta da alínea a) [2]:** $\boxed{\text{Protão }(q>0)}$. A força elétrica e a aceleração têm sentido contrário ao movimento, sob (Y), (H).

Não foi fornecida resposta oficial para comparação. A identidade foi inferida diretamente dos sinais do campo e da aceleração.

### Alínea b) — Campo elétrico no ponto intermédio (8%)

#### 🟧 [3] Calcular a intensidade, direção e sentido do campo

**Objetivo:** obter o vetor campo elétrico em M. No modelo (X), não é necessário usar metade da distância: a diferença de potencial fornecida é a diferença entre as duas placas e corresponde à separação completa.

**Fórmula original:** formulário p. 1, F1:

$$\lvert\vec E\rvert=\frac{\Delta V}{d}$$

Na fórmula do módulo, $\Delta V$ é positivo, isto é, $\lvert V_2-V_1\rvert$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\lvert\vec E\rvert$ | V/m | V/m | A calcular [3] |
| $\Delta V$ | V | V | $\lvert+20,0\rvert=20,0$ [1] |
| $d$ | m | m | ✅ (1), 2,00 mm; a converter |

**Conversão:**

$$d=2,00\,\mathrm{mm}\times\frac{10^{-3}\,\mathrm m}{1\,\mathrm{mm}}=2,00\times10^{-3}\,\mathrm m$$

**Substituição e cálculo:**

$$\lvert\vec E\rvert=\frac{20,0\,\mathrm V}{2,00\times10^{-3}\,\mathrm m}=1,00\times10^4\,\mathrm{V/m}$$

Como já se demonstrou em [1], o sentido é $-x$.

**Resposta da alínea b) [3]:**

$$\boxed{\vec E=-1,00\times10^4\,\vec e_x\ \mathrm{V/m}}$$

Intensidade: $1,00\times10^4\,\mathrm{V/m}$ (ou N/C). Direção: horizontal, perpendicular às placas. Sentido: da placa 2 para a placa 1 (direita para esquerda).

Não existe solução oficial fornecida. O resultado satisfaz a relação entre campo uniforme, potencial e separação.

**Ligação:** o campo e a identificação do protão permitem calcular a força e a aceleração.

### Alínea c) — Vetor aceleração no ponto intermédio (8%)

#### 🟧 [4] Selecionar as constantes físicas do protão

**Objetivo:** escolher os valores corretos para substituir em F2 e F3. Não são valores dados pelo enunciado, nem calculados através de uma fórmula.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $e=q_{\mathrm{elementar}}$ | C | C | $1,60217653\times10^{-19}$, formulário p. 2 |
| $m_p$ | kg | kg | $1,673\times10^{-27}$, formulário p. 2 |
| $q$ | C | C | Protão [2], logo $q=+e$ |
| $m$ | kg | kg | Protão [2], logo $m=m_p$ |

**Resultado [4]:**

$$q=+1,60217653\times10^{-19}\,\mathrm C,\qquad m=1,673\times10^{-27}\,\mathrm{kg}$$

Conservamos a precisão indicada no formulário até ao fim. Não usar a massa do eletrão.

#### 🟧 [5] Calcular o vetor força elétrica

**Objetivo:** obter a resultante das forças para calcular a aceleração.

**Fórmula original:** formulário p. 1, F2:

$$\vec F=q\vec E$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F$ | N | N | A calcular [5] |
| $q$ | C | C | $+1,60217653\times10^{-19}$ [4] |
| $\vec E$ | N/C | N/C | $-1,00\times10^4\vec e_x$ [3] |

**Substituição:**

$$\vec F=(+1,60217653\times10^{-19}\,\mathrm C)(-1,00\times10^4\,\mathrm{N/C})\vec e_x$$

**Cálculo:** multiplicamos coeficientes e somamos expoentes: $-19+4=-15$. A unidade C cancela.

$$\boxed{\vec F=-1,60217653\times10^{-15}\,\vec e_x\ \mathrm N}\quad [5]$$

A força aponta para a esquerda. Sob (Y), coincide com a força resultante. O sinal negativo é uma componente vetorial, não uma intensidade negativa.

**Ligação:** dividir a força resultante pela massa, não pela carga.

#### 🟧 [6] Calcular o vetor aceleração

**Objetivo:** responder à alínea c).

**Fórmula original:** formulário p. 1, F3:

$$\sum_i\vec F_i=m\vec a$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\sum_i\vec F_i$ | N | N | $-1,60217653\times10^{-15}\vec e_x$ [5], (Y) |
| $m$ | kg | kg | $1,673\times10^{-27}$ [4] |
| $\vec a$ | m/s² | m/s² | A calcular [6] |
| $i$ | — | — | Apenas uma força relevante (Y) |

**Isolar a incógnita e substituir:**

$$\vec a=\frac{\sum_i\vec F_i}{m}=\frac{-1,60217653\times10^{-15}\,\vec e_x\,\mathrm N}{1,673\times10^{-27}\,\mathrm{kg}}$$

**Cálculo:**

$$\vec a=-\frac{1,60217653}{1,673}\times10^{-15-(-27)}\vec e_x\ \mathrm{m/s^2}=-9,5766678422\times10^{11}\vec e_x\ \mathrm{m/s^2}$$

**Resposta da alínea c) [6]:**

$$\boxed{\vec a\simeq-9,58\times10^{11}\,\vec e_x\ \mathrm{m/s^2}}$$

A aceleração é constante no interior (X), (Y). No ponto intermédio, tem a mesma intensidade e sentido que nos restantes pontos do campo uniforme. A rapidez diminui enquanto a velocidade aponta para a direita. Não foram fornecidas respostas oficiais; o sentido coincide com a observação do enunciado.

### Alínea d) — Velocidade ao chegar à placa 2 (9%)

#### 🟧 [7] Converter a velocidade inicial para SI

**Objetivo:** preparar as unidades para a energia cinética. Trata-se de uma conversão, não de uma fórmula física adicional.

$$1\,\mathrm{km}=10^3\,\mathrm m$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $v_0$ | m/s | km/s antes, m/s depois | 90 km/s, ✅ (4) |

$$v_0=90\,\frac{\mathrm{km}}{\mathrm s}\times\frac{10^3\,\mathrm m}{1\,\mathrm{km}}=9,0\times10^4\,\mathrm{m/s}$$

**Resultado [7]:** $\vec v_0=+9,0\times10^4\vec e_x\,\mathrm{m/s}$.

#### 🟧 [8] Calcular a energia cinética inicial

**Objetivo:** saber quanta energia está disponível para vencer a desaceleração elétrica.

**Fórmula original:** formulário p. 1, F4:

$$E_C=\frac12mv^2$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{C,1}$ | J | J | A calcular [8] |
| $m$ | kg | kg | $1,673\times10^{-27}$ [4] |
| $v=v_0$ | m/s | m/s | $9,0\times10^4$ [7] |

**Substituição e cálculo:**

$$E_{C,1}=\frac12(1,673\times10^{-27}\,\mathrm{kg})(9,0\times10^4\,\mathrm{m/s})^2$$

$$=\frac12(1,673\times10^{-27})(8,1\times10^9)\,\mathrm J=6,77565\times10^{-18}\,\mathrm J$$

**Resultado [8]:** $\boxed{E_{C,1}=6,77565\times10^{-18}\,\mathrm J}$ (valor de cálculo sem arredondamento intermédio).

**Ligação:** calcular a energia potencial ganha pelo protão ao passar para um potencial mais elevado.

#### 🟧 [9] Calcular a variação da energia potencial e a energia cinética final

**Objetivo:** obter a energia restante na placa 2 e verificar que a partícula chega efetivamente a essa placa.

**Fórmulas originais:** formulário p. 1, F5 e F6:

$$E_P=qV,\qquad \Delta E_C=-\Delta E_P$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_P$ | J | J | Variação a calcular [9] |
| $q$ | C | C | $+1,60217653\times10^{-19}$ [4] |
| $V$ | V | V | $V_1=-70,0$ ✅ (2); $V_2=-50,0$ ✅ (3) |
| $\Delta E_P$ | J | J | A calcular [9] |
| $\Delta E_C$ | J | J | A calcular [9] |
| $E_{C,1}$ | J | J | $6,77565\times10^{-18}$ [8] |
| $E_{C,2}$ | J | J | A calcular [9] |

**Dedução:** a carga é constante (Z). Subtraímos a energia potencial inicial à final:

$$\Delta E_P=E_{P,2}-E_{P,1}=qV_2-qV_1=q(V_2-V_1)$$

**Substituição:**

$$\Delta E_P=(+1,60217653\times10^{-19}\,\mathrm C)[(-50,0)-(-70,0)]\,\mathrm V$$

$$\Delta E_P=(1,60217653\times10^{-19})(20,0)\,\mathrm J=+3,20435306\times10^{-18}\,\mathrm J$$

O protão ganha energia potencial elétrica. Embora ambos os potenciais sejam negativos, a variação é positiva. Por conservação da energia sob (Y):

$$\Delta E_C=E_{C,2}-E_{C,1}=-\Delta E_P$$

$$E_{C,2}=E_{C,1}-\Delta E_P$$

$$E_{C,2}=6,77565\times10^{-18}\,\mathrm J-3,20435306\times10^{-18}\,\mathrm J=3,57129694\times10^{-18}\,\mathrm J$$

**Resultado [9]:**

$$\boxed{\Delta E_P=+3,20435306\times10^{-18}\,\mathrm J,\quad \Delta E_C=-3,20435306\times10^{-18}\,\mathrm J}$$

$$\boxed{E_{C,2}=3,57129694\times10^{-18}\,\mathrm J>0}$$

**Interpretação:** a energia cinética final é positiva. Como o potencial cresce uniformemente ao longo do percurso, a energia cinética diminui continuamente; não se anula antes da placa 2. Logo, a partícula chega à placa e continua a avançar para a direita. Se a energia calculada fosse negativa, a chegada seria impossível no modelo; não faria sentido extrair uma raiz quadrada real.

**Ligação:** inverter a expressão da energia cinética para calcular a rapidez final.

#### 🟧 [10] Calcular a velocidade final

**Objetivo:** calcular a rapidez e identificar o sentido da velocidade na chegada.

**Fórmula original:** formulário p. 1, F4:

$$E_C=\frac12mv^2$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{C,2}$ | J | J | $3,57129694\times10^{-18}$ [9] |
| $m$ | kg | kg | $1,673\times10^{-27}$ [4] |
| $v_2$ | m/s | m/s | A calcular [10] |

**Isolar a incógnita:**

$$2E_{C,2}=mv_2^2\Rightarrow v_2^2=\frac{2E_{C,2}}{m}\Rightarrow v_2=\sqrt{\frac{2E_{C,2}}{m}}$$

A raiz positiva dá o módulo da velocidade.

**Substituição e cálculo:**

$$v_2=\sqrt{\frac{2(3,57129694\times10^{-18}\,\mathrm J)}{1,673\times10^{-27}\,\mathrm{kg}}}$$

$$=\sqrt{4,2693328631\times10^9\,\mathrm{m^2/s^2}}\simeq65340,13\,\mathrm{m/s}$$

**Resposta da alínea d) [10]:**

$$\boxed{\vec v_2\simeq+6,53\times10^4\,\vec e_x\ \mathrm{m/s}}$$

Ou aproximadamente $65,3\,\mathrm{km/s}$, para a direita. Se se atribuírem apenas dois algarismos significativos ao dado 90 km/s, pode apresentar-se $6,5\times10^4\,\mathrm{m/s}$. A velocidade final é menor que os 90 km/s iniciais, como exige o enunciado. Não foram fornecidas respostas oficiais.

---

## 7. Verificação independente e interpretação física

### 7.1. Trabalho da força elétrica — método alternativo

**Fórmulas originais:** formulário p. 1, F7, e F6:

$$W_{A\to B}=q(V_A-V_B),\qquad W=\vec F\cdot\vec d,\qquad \Delta E_C=-\Delta E_P$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $W$ | J / J | A verificar |
| $q$ | C / C | $1,60217653\times10^{-19}$ [4] |
| $V_A=V_1$ | V / V | −70,0 ✅ (2) |
| $V_B=V_2$ | V / V | −50,0 ✅ (3) |
| $\vec F$ | N / N | $-1,60217653\times10^{-15}\vec e_x$ [5] |
| $\vec d$ | m / m | $+2,00\times10^{-3}\vec e_x$ [3] |
| $\Delta E_C$ | J / J | $-3,20435306\times10^{-18}$ [9] |
| $\Delta E_P$ | J / J | $+3,20435306\times10^{-18}$ [9] |

Pelos potenciais:

$$W_{1\to2}=(1,60217653\times10^{-19}\,\mathrm C)[-70,0-(-50,0)]\,\mathrm V=-3,20435306\times10^{-18}\,\mathrm J$$

Pela força constante e pelo deslocamento, que são antiparalelos:

$$W=(-1,60217653\times10^{-15}\vec e_x\,\mathrm N)\cdot(+2,00\times10^{-3}\vec e_x\,\mathrm m)=-3,20435306\times10^{-18}\,\mathrm J$$

Os dois métodos confirmam $W=-\Delta E_P=\Delta E_C$, em concordância com a sebenta p. 14, diapositivo 27. O trabalho é negativo, como seria de esperar de uma força contrária ao movimento.

### 7.2. Coerência dimensional, sinais e hipóteses

| Verificação | Conclusão |
|---|---|
| Campo | V/m = N/C, porque V = J/C e J = N·m. |
| Força | C × N/C = N. |
| Aceleração | N/kg = m/s². |
| Energia | C × V = J; kg·m²/s² = J. |
| Velocidade final | Raiz de J/kg = m/s. |
| Sinais | $E_x<0$, $F_x<0$, $a_x<0$ e $v_x>0$ enquanto avança. |
| Energia | $\Delta E_P>0$, $\Delta E_C<0$ e $E_{C,2}>0$; chegada possível. |
| Gravidade | A aceleração elétrica tem módulo cerca de $9,58\times10^{11}\,\mathrm{m/s^2}$, muito superior a $g=9,81\,\mathrm{m/s^2}$ (formulário p. 2). Desprezá-la é coerente para as grandezas pedidas. |
| Modelo clássico | $v_0=9,0\times10^4\,\mathrm{m/s}$ é muito inferior a $c=3,0\times10^8\,\mathrm{m/s}$ (formulário p. 2). |

Não se assume uma diferença de potencial de 120 V por somar os módulos de −70 V e −50 V. Não se atribui ao campo o sentido da velocidade. O campo em M é determinado pela diferença de potencial inteira e pela distância inteira, não pela diferença inteira dividida por $d/2$.

## 8. Resumo para o exame

**Matéria?** Eletrostática: «duas placas paralelas carregadas», «potenciais», «velocidade foi diminuindo», «vetor aceleração» e «velocidade ... ao chegar à placa 2».

**Fórmulas?** Todas da página 1 do formulário: $\lvert\vec E\rvert=\Delta V/d$ (campo uniforme); $\vec F=q\vec E$ (sinal da carga); $\sum_i\vec F_i=m\vec a$ (aceleração); $E_C=mv^2/2$, $E_P=qV$, $\Delta E_C=-\Delta E_P$ (velocidade final). As constantes da partícula estão na p. 2.

**Hipóteses?** (X) campo uniforme; (Y) apenas força elétrica relevante; (Z) movimento clássico com massa e carga constantes; (H) partícula eletrão ou protão.

| Alínea | Resposta final | Referência |
|---|---|---|
| a) | Protão: carga positiva, força contrária ao movimento | [2] |
| b) | $\vec E=-1,00\times10^4\vec e_x\,\mathrm{V/m}$; horizontal, da placa 2 para a placa 1 | [3] |
| c) | $\vec a=-9,58\times10^{11}\vec e_x\,\mathrm{m/s^2}$ | [6] |
| d) | $\vec v_2=+6,53\times10^4\vec e_x\,\mathrm{m/s}$ (aprox. 65,3 km/s) | [10] |

**O que memorizar?** O campo aponta para o potencial menor; a força sobre uma carga positiva tem o sentido do campo, sobre uma negativa tem o sentido oposto. Velocidade e aceleração não são a mesma grandeza. A energia cinética não pode ser negativa: testar se a partícula chega ao destino antes de calcular a velocidade. Usar sempre a diferença de potencial com os sinais e converter mm e km/s para SI antes de substituir.

**Fontes consultadas:** `Formulário.pdf`, pp. 1–2; `2_3_aulas_cargas_campos_potencial.pdf`, pp. 9 e 14; `Aula 4_5.pdf`, p. 4. Nenhuma solução oficial acompanha o enunciado.

**Pré-visualização:** extrair todos os ficheiros do ZIP na mesma pasta, abrir este Markdown no VS Code e premir Ctrl + Shift + V. A imagem está em caminho relativo; as equações usam delimitadores LaTeX inline e em bloco.
