# Exercício 15 — Condensador plano com polietileno

![Esboço visual](Esquema_Exercicio_15_Eletrostatica.png)

**Temática 1 — Eletrostática, potencial e energia; ligação à matéria dos condensadores (aulas 4 e 5).**

O desenho representa o condensador ligado à fonte e, simultaneamente, o modelo ideal de um eletrão livre abandonado junto da placa negativa. A polaridade esquerda/direita foi escolhida para a representação, não fornecida no enunciado. As placas são muito maiores do que a espessura do dielétrico; o desenho não está à escala.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um condensador com a capacidade C= 0,5 μF.» | ✅ (1) $C=0,5\,\mu\mathrm F$ — capacidade do conjunto com dielétrico, interpretação (X). | A capacidade relaciona a carga com a tensão e, para placas paralelas, depende da geometria e do material. |
| «polietileno (permissividade relativa de 2,3)» | ✅ (2) $\varepsilon_r=2,3$ — razão adimensional. | Determinar a permissividade absoluta $\varepsilon$ a partir da do vazio. |
| «com uma espessura de 0,2 mm» | ✅ (3) $d=0,2\,\mathrm{mm}$ — separação das placas se o material preencher o intervalo (X). | Permite determinar a área e o módulo do campo uniforme. |
| «uma diferença de potencial de 80 V» | ✅ (4) $V=80\,\mathrm V$ — módulo da tensão nos terminais. | Determinar a carga armazenada, a energia, o campo e o trabalho sobre o eletrão. |
| «Qual deverá ser a área de cada uma das placas?» | $A$ — a calcular. | Inverter a relação geométrica da capacidade. |
| «A energia elétrica que ficou armazenada no condensador.» | $U$ — a calcular; energia de todo o condensador, não de um único eletrão. | Usar a expressão da energia armazenada. |
| «A força que se exerce sobre um eletrão entre as placas.» | Carga do eletrão negativa; módulo da carga é uma constante física, não um dado numérico do enunciado. | Usar a força elétrica num campo uniforme. |
| «um eletrão, que é abandonado numa placa, chega à outra placa» | ✅ (5) $v_i=0\,\mathrm{m/s}$, significado de abandonado; $v_f$ a calcular. | Usar o trabalho elétrico e a conversão de energia potencial em cinética, sob hipóteses (Z) e (W). |

**Conceitos novos:** a permissividade relativa caracteriza a resposta elétrica de um isolador, comparada com o vazio. A permissividade absoluta tem unidade F/m. A capacidade mede a carga por unidade de tensão; não é uma energia. O campo é vetorial e o potencial é escalar.

## 2. Hipóteses e limites

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Condensador plano de placas paralelas, dielétrico homogéneo preenchendo todo o intervalo, $C$ é a capacidade depois da inserção do polietileno. | O problema fornece espessura, permissividade e pergunta a área. A ordem textual admite alguma ambiguidade, mas esta é a leitura convencional de dimensionamento. | Relação entre capacidade e área. |
| (Y) | Desprezar efeitos de borda; campo macroscópico uniforme; tensão de 80 V mantida durante o movimento. | Modelo ideal de placas paralelas, ligadas a uma fonte. | Campo e força constantes. |
| (Z) | Eletrão tratado como carga de prova livre, sem colisões, aprisionamento, interações microscópicas ou perdas no polietileno. | Idealização de exercício de eletrostática. O polietileno é um isolador; a travessia real não decorre automaticamente deste modelo. | Força macroscópica e conservação da energia mecânica. |
| (W) | Eletrão abandonado na placa negativa, gravidade e outras forças desprezáveis; regime clássico. | A força sobre uma carga negativa aponta para o potencial maior. A velocidade inicial é nula. | Chegada à placa positiva e cálculo de velocidade. |

**Escolha de referencial:** eixo $x$ da esquerda para a direita. Placa esquerda positiva, placa direita negativa. Assim $\vec E$ aponta segundo $+x$, e a força elétrica no eletrão segundo $-x$. Nenhum sentido absoluto foi indicado no enunciado.

### Fontes da matéria (páginas físicas dos PDFs)

- **Formulário.pdf**, p. 1: relações da capacidade, permissividade relativa, energia armazenada, campo uniforme, força elétrica, energia potencial, trabalho e energia cinética. P. 2: constantes $\varepsilon_0$, carga elementar e massa do eletrão.
- **Aula 4_5.pdf**, p. 4, diapositivos 14–16: condensador, placas paralelas, campo uniforme e capacidade; p. 6, diapositivo 24: energia armazenada.
- **2_3_aulas_cargas_campos_potencial.pdf**, p. 3, diapositivos 5–6: carga elementar; p. 4, diapositivo 8: isoladores; p. 7, diapositivo 14: definição de campo; p. 9, diapositivo 17: carga num campo uniforme e sentido do movimento; p. 14, diapositivos 27–28: conservação da energia e potencial elétrico.

## 3. Fórmulas originais, justificação, símbolos e unidades SI

Nas fórmulas, o formulário usa $E$ tanto para energia armazenada como, em outras expressões, para campo elétrico. Aqui escreve-se $U$ para a energia armazenada e $E=|\vec E|$ para o módulo do campo, para evitar confusão. $Q$ é o módulo da carga de uma armadura e $q_e$ é a carga algébrica de um eletrão.

### F1 — Permissividade relativa

**Formulário, p. 1:**

$$
\varepsilon_r=\frac{\varepsilon}{\varepsilon_0}
$$

**Justificação:** ✅ (2); hipótese (X). A constante relativa permite converter a permissividade do vazio na do polietileno.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\varepsilon_r$ | Permissividade relativa | 1 |
| $\varepsilon$ | Permissividade absoluta | F/m |
| $\varepsilon_0$ | Permissividade do vazio | F/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\varepsilon_r$ | 1 | 1 | 2,3 — ✅ (2) |
| $\varepsilon$ | F/m | F/m | a calcular [3] |
| $\varepsilon_0$ | F/m | F/m | $8,85\times10^{-12}$ — formulário p. 2 |

### F2 — Capacidade de placas paralelas

**Formulário, p. 1:**

$$
C=\varepsilon\frac{A}{d}
$$

**Justificação:** ✅ (1), (2), (3); hipóteses (X), (Y). Geometria e material determinam a capacidade.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $C$ | Capacidade | F |
| $\varepsilon$ | Permissividade absoluta | F/m |
| $A$ | Área de uma placa | m² |
| $d$ | Distância entre placas | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $C$ | F | F | ✅ (1), conversão [1] a calcular |
| $\varepsilon$ | F/m | F/m | [3] a calcular |
| $A$ | m² | m² | a calcular [4] |
| $d$ | m | m | ✅ (3), conversão [2] a calcular |

### F3 — Tensão e carga

**Formulário, p. 1:**

$$
V=\frac{Q}{C}
$$

**Justificação:** ✅ (1), (4); hipótese (X). Relaciona a tensão dada com a carga das armaduras.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Tensão | V |
| $Q$ | Módulo da carga de uma armadura | C |
| $C$ | Capacidade | F |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V$ | V | V | 80 — ✅ (4) |
| $Q$ | C | C | a calcular [5] |
| $C$ | F | F | [1] a calcular |

### F4 — Energia armazenada

**Formulário, p. 1:**

$$
E=\frac12 QV
$$

**Justificação:** ✅ (1), (4); hipótese (X). A energia pedida é a armazenada no condensador.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $U$ | Energia armazenada (E no formulário) | J |
| $Q$ | Módulo da carga de uma armadura | C |
| $V$ | Tensão | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $U$ | J | J | a calcular [6] |
| $Q$ | C | C | [5] a calcular |
| $V$ | V | V | 80 — ✅ (4) |

### F5 — Campo uniforme

**Formulário, p. 1:**

$$
|\vec E|=\frac{\Delta V}{d}
$$

**Justificação:** ✅ (3), (4); hipóteses (X), (Y). A diferença de potencial por distância dá o campo uniforme. Aqui usa-se o módulo da tensão.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $|\vec E|$ | Módulo do campo | V/m ou N/C |
| $\Delta V$ | Módulo da diferença de potencial | V |
| $d$ | Distância entre placas | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $|\vec E|$ | V/m ou N/C | V/m | a calcular [7] |
| $\Delta V$ | V | V | 80 — ✅ (4) |
| $d$ | m | m | [2] a calcular |

### F6 — Força elétrica

**Formulário, p. 1:**

$$
\vec F=q\vec E
$$

**Justificação:** ✅ (3), (4) e «eletrão»; hipóteses (Y), (Z). A força depende do sinal da carga de prova.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga algébrica do eletrão | C |
| $\vec E$ | Campo elétrico | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F$ | N | N | a calcular [8] |
| $q$ | C | C | $-1,60217653\times10^{-19}$ — formulário p. 2, carga elementar; sinal negativo |
| $\vec E$ | N/C | N/C | [7] a calcular |

### F7 — Trabalho elétrico

**Formulário, p. 1:**

$$
W_{A\to B}=q(V_A-V_B)
$$

**Justificação:** ✅ (4), (5); hipóteses (Y), (Z), (W). A e B são genericamente os pontos inicial e final na fórmula; no cálculo usam-se i e f.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W$ | Trabalho da força elétrica | J |
| $q$ | Carga algébrica | C |
| $V_A$ | Potencial inicial | V |
| $V_B$ | Potencial final | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $W$ | J | J | a calcular [9] |
| $q$ | C | C | constante do formulário p. 2, negativa |
| $V_A$ | V | V | 0, escolha de referência na placa negativa |
| $V_B$ | V | V | 80 — ✅ (4), relativo à placa negativa |

### F8 — Energia potencial e cinética

**Formulário, p. 1:**

$$
E_p=qV\qquad;\qquad\Delta E_C=-\Delta E_P
$$

**Justificação:** ✅ (4), (5); hipóteses (Z), (W). A conservação da energia mecânica implica que a perda de energia potencial é igual ao ganho de energia cinética.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_p$ | Energia potencial elétrica | J |
| $q$ | Carga algébrica | C |
| $V$ | Potencial | V |
| $\Delta E_C$ | Variação da energia cinética | J |
| $\Delta E_P$ | Variação da energia potencial | J |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E_p$ | J | J | depende de V; variação a calcular |
| $q$ | C | C | constante do formulário p. 2 |
| $V$ | V | V | 0 ou 80 segundo a referência escolhida |
| $\Delta E_C$ | J | J | a calcular [10] |
| $\Delta E_P$ | J | J | oposta ao trabalho [9], a calcular |

### F9 — Energia cinética

**Formulário, p. 1:**

$$
E_C=\frac12 mv^2
$$

**Justificação:** ✅ (5), e «velocidade»; hipóteses (Z), (W). A energia cinética adquirida permite calcular a rapidez final.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_C$ | Energia cinética | J |
| $m$ | Massa do eletrão | kg |
| $v$ | Rapidez | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E_C$ | J | J | [10] a calcular; inicial nula |
| $m$ | kg | kg | $9,109\times10^{-31}$ — formulário p. 2 |
| $v$ | m/s | m/s | inicial 0 — ✅ (5); final a calcular [11] |

## 4. Tabelas por objeto e conversões

### Condensador e armaduras

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C$ | ✅ (1) 0,5 µF | multiplicar por $10^{-6}$ | a calcular [1] |
| Separação | $d$ | ✅ (3) 0,2 mm | multiplicar por $10^{-3}$ | a calcular [2] |
| Área de cada placa | $A$ | incógnita | F2 | a calcular [4] |
| Carga de cada placa (módulo) | $Q$ | incógnita | F3 | a calcular [5] |
| Energia armazenada | $U$ | incógnita | F4 | a calcular [6] |
| Tensão | $V$ | ✅ (4) 80 V | já SI | 80 V |

### Dielétrico e região entre placas

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Permissividade relativa | $\varepsilon_r$ | ✅ (2) 2,3 | adimensional | 2,3 |
| Permissividade do vazio | $\varepsilon_0$ | formulário p. 2 | $\mathrm{C^2/(N\,m^2)}=\mathrm{F/m}$ | $8,85\times10^{-12}\,\mathrm{F/m}$ |
| Permissividade absoluta | $\varepsilon$ | incógnita | F1 | a calcular [3] |
| Campo | $\vec E$ | incógnita | F5 | a calcular [7] |

### Eletrão

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_e$ | formulário p. 2; carga negativa | sinal negativo da carga elementar | $-1,60217653\times10^{-19}\,\mathrm C$ |
| Massa | $m_e$ | formulário p. 2 | já SI | $9,109\times10^{-31}\,\mathrm{kg}$ |
| Rapidez inicial | $v_i$ | ✅ (5) abandonado | nenhuma | 0 m/s |
| Força | $\vec F_e$ | incógnita | F6 | a calcular [8] |
| Trabalho | $W$ | incógnita | F7 | a calcular [9] |
| Variação da energia cinética | $\Delta E_C$ | incógnita | F8 | a calcular [10] |
| Rapidez final | $v_f$ | incógnita | F9 | a calcular [11] |

### Fonte

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Tensão nos terminais | $V$ | ✅ (4) 80 V | nenhuma | 80 V |
| Polaridade | — | não especificada | escolha do referencial | esquerda positiva, direita negativa |

## 5. Resolução sequencial

### Alínea a) — Área de cada uma das placas

#### 🟧 [1] Converter a capacidade para farad

**Relação de conversão (prefixo SI):** $1\,\mu\mathrm F=10^{-6}\,\mathrm F$.

| Símbolo | Valor e origem |
|---|---|
| $C$ em µF | 0,5 — ✅ (1) |
| $C$ em F | a calcular |

$$C=0,5\times10^{-6}\,\mathrm F=5,0\times10^{-7}\,\mathrm F$$

**Resultado [1]:** $C=5,0\times10^{-7}\,\mathrm F$. Será utilizado na área e na carga.

#### 🟧 [2] Converter a espessura para metro

**Relação de conversão:** $1\,\mathrm{mm}=10^{-3}\,\mathrm m$.

| Símbolo | Valor e origem |
|---|---|
| $d$ em mm | 0,2 — ✅ (3), hipótese (X) |
| $d$ em m | a calcular |

$$d=0,2\times10^{-3}\,\mathrm m=2,0\times10^{-4}\,\mathrm m$$

**Resultado [2]:** $d=2,0\times10^{-4}\,\mathrm m$. Necessário na capacidade e no campo.

#### 🟧 [3] Determinar a permissividade absoluta

**F1 — Formulário, p. 1:**

$$\varepsilon_r=\frac{\varepsilon}{\varepsilon_0}$$

✅ (2), hipótese (X). Isolar $\varepsilon$: $\varepsilon=\varepsilon_r\varepsilon_0$.

| Símbolo | Valor e origem |
|---|---|
| $\varepsilon_r$ | 2,3 — ✅ (2), sem unidade |
| $\varepsilon_0$ | $8,85\times10^{-12}\,\mathrm{F/m}$ — formulário p. 2 |
| $\varepsilon$ | a calcular, F/m |

$$\varepsilon=2,3(8,85\times10^{-12}\,\mathrm{F/m})=2,0355\times10^{-11}\,\mathrm{F/m}$$

**Resultado [3]:** $\varepsilon=2,0355\times10^{-11}\,\mathrm{F/m}$. A seguir, calcular a área.

#### 🟧 [4] Determinar a área

**F2 — Formulário, p. 1:**

$$C=\varepsilon\frac{A}{d}$$

✅ (1), (2), (3), hipóteses (X), (Y). Multiplicar por $d$ e dividir por $\varepsilon$:

$$Cd=\varepsilon A\quad\Rightarrow\quad A=\frac{Cd}{\varepsilon}$$

| Símbolo | Valor e origem |
|---|---|
| $C$ | $5,0\times10^{-7}\,\mathrm F$ — [1] |
| $d$ | $2,0\times10^{-4}\,\mathrm m$ — [2] |
| $\varepsilon$ | $2,0355\times10^{-11}\,\mathrm{F/m}$ — [3] |
| $A$ | a calcular, m² |

$$A=\frac{(5,0\times10^{-7}\,\mathrm F)(2,0\times10^{-4}\,\mathrm m)}{2,0355\times10^{-11}\,\mathrm{F/m}}$$

$$A=\frac{1,0\times10^{-10}}{2,0355\times10^{-11}}\,\mathrm{m^2}=4,912797838\,\mathrm{m^2}$$

**Resultado [4] e resposta a):** $\boxed{A\approx4,91\,\mathrm{m^2}}$ por placa. Coincide com o professor. Não multiplicar por dois: $A$ é a área de sobreposição de uma armadura. Na próxima alínea, a capacidade já conhecida permite calcular a carga.

### Alínea b) — Energia elétrica armazenada

#### 🟧 [5] Calcular a carga das armaduras

**F3 — Formulário, p. 1:**

$$V=\frac{Q}{C}\quad\Rightarrow\quad Q=CV$$

✅ (1), (4), hipótese (X).

| Símbolo | Valor e origem |
|---|---|
| $C$ | $5,0\times10^{-7}\,\mathrm F$ — [1] |
| $V$ | 80 V — ✅ (4) |
| $Q$ | a calcular, C |

$$Q=(5,0\times10^{-7}\,\mathrm F)(80\,\mathrm V)=4,0\times10^{-5}\,\mathrm C$$

**Resultado [5]:** $Q=40\,\mu\mathrm C$. As placas possuem cargas opostas $+Q$ e $-Q$ no modelo ideal. A carga líquida do conjunto é nula; isso não impede que armazene energia. Utilizar o módulo $Q$ na fórmula seguinte.

#### 🟧 [6] Calcular a energia armazenada

**F4 — Formulário, p. 1:**

$$E=\frac12 QV$$

Escrevemos $U$ em lugar de $E$ para designar a energia armazenada. ✅ (1), (4), hipótese (X).

| Símbolo | Valor e origem |
|---|---|
| $Q$ | $4,0\times10^{-5}\,\mathrm C$ — [5] |
| $V$ | 80 V — ✅ (4) |
| $U$ | a calcular, J |

$$U=\frac12(4,0\times10^{-5}\,\mathrm C)(80\,\mathrm V)=1,6\times10^{-3}\,\mathrm J$$

**Resultado [6] e resposta b):** $\boxed{U=1,6\times10^{-3}\,\mathrm J}$, ou 1,6 mJ. Coincide com o professor. Na alínea seguinte interessa o campo, não a energia total do condensador.

### Alínea c) — Força elétrica sobre um eletrão

#### 🟧 [7] Calcular o campo elétrico

**F5 — Formulário, p. 1:**

$$|\vec E|=\frac{\Delta V}{d}$$

✅ (3), (4); hipóteses (X), (Y). A tensão é a do condensador com o dielétrico já colocado. Não se divide novamente por $\varepsilon_r$: isso alteraria a tensão fixada pela fonte.

| Símbolo | Valor e origem |
|---|---|
| $\Delta V$ | 80 V em módulo — ✅ (4) |
| $d$ | $2,0\times10^{-4}\,\mathrm m$ — [2] |
| $|\vec E|$ | a calcular, V/m |

$$|\vec E|=\frac{80\,\mathrm V}{2,0\times10^{-4}\,\mathrm m}=4,0\times10^5\,\mathrm{V/m}$$

**Resultado [7]:** $\vec E=4,0\times10^5\vec e_x\,\mathrm{N/C}$, da placa positiva para a negativa no referencial escolhido. Aplicar a força a um eletrão.

#### 🟧 [8] Determinar a força elétrica

**F6 — Formulário, p. 1:**

$$\vec F=q\vec E$$

✅ (3), (4), «eletrão»; hipóteses (Y), (Z). Usar o sinal negativo da carga.

| Símbolo | Valor e origem |
|---|---|
| $q=q_e$ | $-1,60217653\times10^{-19}\,\mathrm C$ — formulário p. 2, com sinal do eletrão |
| $\vec E$ | $4,0\times10^5\vec e_x\,\mathrm{N/C}$ — [7] |
| $\vec F_e$ | a calcular, N |

$$\vec F_e=(-1,60217653\times10^{-19}\,\mathrm C)(4,0\times10^5\vec e_x\,\mathrm{N/C})$$

$$\vec F_e=-6,40870612\times10^{-14}\vec e_x\,\mathrm N$$

**Resultado [8] e resposta c):** $\boxed{|\vec F_e|\approx6,4\times10^{-14}\,\mathrm N}$. Direção perpendicular às placas; sentido da placa negativa para a positiva (oposto ao campo). Coincide com o professor. Esta força é o modelo macroscópico para uma carga de prova livre; não determina as forças microscópicas no sólido.

### Alínea d) — Rapidez ao chegar à outra placa

#### 🟧 [9] Determinar o trabalho da força elétrica

**F7 — Formulário, p. 1:**

$$W_{A\to B}=q(V_A-V_B)$$

✅ (4), (5), hipóteses (Y), (Z), (W). O eletrão parte do repouso da placa negativa. Escolher potencial zero nessa placa não significa que ela não tenha carga. A placa positiva está 80 V acima. Assim $V_i-V_f=-80\,\mathrm V$.

| Símbolo | Valor e origem |
|---|---|
| $q_e$ | $-1,60217653\times10^{-19}\,\mathrm C$ — formulário p. 2, sinal do eletrão |
| $V_i$ | 0 V — referência conveniente |
| $V_f$ | 80 V — ✅ (4), relativamente a $V_i$ |
| $W_{i\to f}$ | a calcular, J |

$$W_{i\to f}=(-1,60217653\times10^{-19}\,\mathrm C)(0-80)\,\mathrm V$$

$$W_{i\to f}=1,281741224\times10^{-17}\,\mathrm J$$

**Resultado [9]:** trabalho positivo; a força e o deslocamento têm o mesmo sentido. A energia cinética aumenta.

#### 🟧 [10] Determinar o ganho de energia cinética

**F8 — Formulário, p. 1:**

$$E_p=qV\qquad;\qquad\Delta E_C=-\Delta E_P$$

✅ (4), (5); hipóteses (Z), (W). Da primeira expressão, $\Delta E_P=q(V_f-V_i)=-W_{i\to f}$, usando F7. Da segunda, $\Delta E_C=W_{i\to f}$.

| Símbolo | Valor e origem |
|---|---|
| $q_e$ | $-1,60217653\times10^{-19}\,\mathrm C$ — formulário p. 2 |
| $V_i,V_f$ | 0 V (referência), 80 V — ✅ (4) |
| $W_{i\to f}$ | $1,281741224\times10^{-17}\,\mathrm J$ — [9] |
| $\Delta E_P$ | a calcular, J |
| $\Delta E_C$ | a calcular, J |

$$\Delta E_P=(-1,60217653\times10^{-19})(80-0)\,\mathrm{C\,V}=-1,281741224\times10^{-17}\,\mathrm J$$

$$\Delta E_C=-(-1,281741224\times10^{-17}\,\mathrm J)=1,281741224\times10^{-17}\,\mathrm J$$

**Resultado [10]:** energia cinética ganha $1,281741224\times10^{-17}\,\mathrm J$. Como parte do repouso, a energia cinética final é igual a este ganho.

#### 🟧 [11] Calcular a rapidez final

**F9 — Formulário, p. 1:**

$$E_C=\frac12 mv^2$$

✅ (5), hipóteses (Z), (W). Aplicar ao instante inicial e final, sem confundir a variação de energia com a velocidade:

$$\Delta E_C=E_{C,f}-E_{C,i}=\frac12 m_ev_f^2-\frac12 m_ev_i^2$$

Como $v_i=0$, resulta $v_f=\sqrt{2\Delta E_C/m_e}$ (raiz positiva, porque se pede rapidez).

| Símbolo | Valor e origem |
|---|---|
| $m_e$ | $9,109\times10^{-31}\,\mathrm{kg}$ — formulário p. 2 |
| $v_i$ | 0 m/s — ✅ (5) |
| $E_{C,i}$ | 0 J — consequência de $v_i=0$ |
| $\Delta E_C=E_{C,f}$ | $1,281741224\times10^{-17}\,\mathrm J$ — [10] |
| $v_f$ | a calcular, m/s |

$$v_f=\sqrt{\frac{2(1,281741224\times10^{-17}\,\mathrm J)}{9,109\times10^{-31}\,\mathrm{kg}}}$$

$$v_f=\sqrt{2,81423\times10^{13}\,\mathrm{m^2/s^2}}\approx5,30493\times10^6\,\mathrm{m/s}$$

**Resultado [11] e resposta d):** $\boxed{v_f\approx5,3\times10^6\,\mathrm{m/s}}$. Coincide com o professor. No referencial escolhido, $\vec v_f=-v_f\vec e_x$. Esta resposta é condicionada ao modelo ideal de eletrão livre.

## 6. Verificação e interpretação

- **Área:** pelas unidades, $\mathrm{F\,m/(F/m)}=\mathrm{m^2}$. Substituindo [4] em F2 recupera-se $5,0\times10^{-7}\,\mathrm F$.
- **Energia do condensador:** substituindo $Q=CV$ (F3) em F4, $U=CV^2/2$; com [1] e ✅ (4) obtêm-se novamente $1,6\times10^{-3}\,\mathrm J$. As unidades $\mathrm{F\,V^2=C\,V=J}$ confirmam a expressão.
- **Força:** a carga é negativa e o produto $q\vec E$ deve apontar no sentido oposto a $\vec E$. As unidades C·N/C dão N.
- **Trabalho por método alternativo:** formulário p. 1, $W=\vec F\cdot\vec d$. Com (Y), (Z), (W), $\vec F=-6,40870612\times10^{-14}\vec e_x\,\mathrm N$ [8] e $\vec d=-2,0\times10^{-4}\vec e_x\,\mathrm m$ [2], então $W=+1,281741224\times10^{-17}\,\mathrm J$, igual a [9]. O sinal positivo é obrigatório para o ganho de rapidez.
- **Regime clássico:** o formulário p. 2 indica $c=3,0\times10^8\,\mathrm{m/s}$. A rapidez [11] é aproximadamente 1,77% de $c$, pelo que o modelo clássico é adequado para a precisão deste exercício.
- **Limitação física:** no polietileno real, não se pode garantir que um eletrão abandonado numa armadura atravesse todo o isolador sem colisões ou aprisionamento. O enunciado não fornece dados sobre esse transporte. As respostas c) e d) descrevem a idealização macroscópica, não uma previsão experimental de transporte no sólido.
- **Ambiguidade de C:** se os 0,5 µF se referissem à capacidade *antes* de inserir o dielétrico, com a mesma separação, F2 daria outra área, calculável com $\varepsilon_0$ em lugar de $\varepsilon$; a capacidade depois da inserção seria multiplicada por 2,3. A leitura (X) é a que conduz às respostas publicadas; sem fixar a interpretação, a área e a energia não seriam únicas. A força e a rapidez ideais dependem da tensão final e da separação dadas, e não da capacidade inicial.

## 7. Resumo para o exame

| Pergunta | O essencial |
|---|---|
| Matéria? | «condensador», «permissividade relativa», «diferença de potencial», «eletrão abandonado». |
| Fórmulas? | F1–F9, todas da p. 1 do formulário. Constantes na p. 2. |
| Hipóteses? | (X) placas paralelas e dielétrico completo; (Y) campo uniforme e tensão fixa; (Z) eletrão livre sem perdas; (W) repouso na placa negativa e apenas força elétrica relevante. |
| a) | $4,91\,\mathrm{m^2}$ por placa [4]. |
| b) | $1,6\times10^{-3}\,\mathrm J$ [6]. |
| c) | $6,4\times10^{-14}\,\mathrm N$, para a placa positiva [8]. |
| d) | $5,3\times10^6\,\mathrm{m/s}$ [11]. |
| O que memorizar? | Distinguir C (capacidade, F) de C (unidade de carga, coulomb); converter µF e mm para SI; usar $\varepsilon=\varepsilon_r\varepsilon_0$; distinguir carga da placa e carga do eletrão; usar sinais de potencial e carga no trabalho. |

**Comparação final:** todos os valores numéricos coincidem com os do professor, ao arredondar como na solução impressa. Os dados têm precisão limitada; os dígitos adicionais intermédios servem apenas para evitar erros de arredondamento. Não confundir a precisão indicada pelo professor com a precisão física das medições.
