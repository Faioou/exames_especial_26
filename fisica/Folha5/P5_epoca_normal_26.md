# P.5 — Caixa térmica de plástico e esferovite

## 1. Esboço visual

![Esboço visual](epoca_normal_26.png)

Cinco faces em contacto com o ar; base sobre cimento. O corte representa uma parede: as taxas das cinco faces somam-se. O calor atravessa sucessivamente plástico e esferovite, do exterior quente para o interior frio. Os cálculos são feitos diretamente para a área conjunta das cinco faces.

## 2. Fundamentação a partir do enunciado

| Excerto literal | Significado físico, símbolo e dado | Consequência para a fórmula |
|---|---|---|
| «com os lados todos iguais» | Caixa cúbica, seis faces iguais | Geometria: cada face tem um sexto da área total. |
| «área superficial total de 2,50 m²» | ✅ (1) $A_{total}=2,50\,\mathrm{m^2}$ | Calcular a área exposta para a resistência. |
| «pousada numa superfície de cimento»; «através das faces expostas ao ar» | Uma face de base excluída em a) | Somar apenas cinco percursos paralelos. |
| «plástico com uma espessura de 7 mm» | ✅ (2) $\Delta x_P=7\,\mathrm{mm}$ | Espessura de condução, $R=\Delta x/(kA)$. |
| «esferovite [...] com uma espessura de 3 cm» | ✅ (3) $\Delta x_E=3\,\mathrm{cm}$ | Segunda camada em série. |
| «gelo, água e latas de refrigerante, mantidas a 0 °C» | ✅ (4) $T_{conteúdo}=0\,{}^\circ\mathrm C$ | Temperatura fria de referência, sob (W). |
| «calor de fusão do gelo é de 3,34×10⁵ J/kg» | ✅ (5) $\lambda_g=3,34\times10^5\,\mathrm{J/kg}$ | Calor de mudança de estado $Q=m\lambda$. |
| «condutividade térmica do plástico é de 0,17 W/(m·K)» | ✅ (6) $k_P=0,17\,\mathrm{W/(m\cdot K)}$ | Resistência por condução do plástico. |
| «condutividade térmica da esferovite é de 0,04 W/(m·K)» | ✅ (7) $k_E=0,04\,\mathrm{W/(m\cdot K)}$ | Resistência por condução da esferovite. |
| «temperatura exterior se encontra a 308 K» | ✅ (8) $T_{ext}=308\,\mathrm K$ | Diferença de temperatura para a condução, sob (Z). |
| «temperatura na zona de interface esferovite / plástico» | Incógnita $T_{P-E}$ | Obter a queda de temperatura no plástico a partir de $q$ e $R_P$. |
| «coloca 3,0 Kg de gelo»; «durante quanto tempo (em horas)» | ✅ (9) $m_g=3,0\,\mathrm{kg}$; incógnita $\Delta t$ | Calor latente e relação $q=\Delta Q/\Delta t$. |

A expressão «fluxo de calor» neste contexto é interpretada como **taxa total de transferência de calor** em W, de acordo com a corrente térmica $q$ do formulário. Se se pedisse fluxo por unidade de área, a unidade seria W/m².

## 3. Hipóteses e limitações

| Ref. | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Regime estacionário nas paredes, sem geração interna de calor. | Modelo de resistência térmica com temperaturas de fronteira fixas. Não está expressamente indicado. | Mesma taxa em camadas sucessivas; perfil estável. |
| (Y) | Condução unidimensional perpendicular a cada face, área transversal comum às duas camadas, condutividades constantes e contacto ideal. Desprezam-se arestas e cantos. | Paredes relativamente finas; exercício fornece área exterior e espessuras. | Usar resistências planas; cinco faces idênticas em paralelo. |
| (Z) | Superfície exterior do plástico a 308 K; despreza-se resistência superficial exterior. | Não há coeficiente de convecção nem emissividade. | Aplicar a temperatura exterior diretamente à parede. |
| (W) | Superfície interior da esferovite a 0 °C; despreza-se resistência superficial interior. | Conteúdo mantido a 0 °C; sem dados da troca superficial. | Fixar a fronteira fria da parede. |
| (V) | Gelo inicialmente a 0 °C; toda a energia recebida é usada na sua fusão; pressão atmosférica normal e condições de fronteira mantidas. | Conteúdo inclui gelo e água a 0 °C. | $Q_{fusão}=m_g\lambda_g$, sem calor sensível adicional. |
| (U) | Despreza-se o calor pela base de cimento na alínea c) e outras entradas. | A alínea a) pede apenas as faces expostas; não há dados térmicos da base. | Igualar o calor recebido pelo gelo ao calor das cinco faces. |

A igualdade de temperaturas entre o conteúdo e a face interior é uma aproximação de resistência de contacto desprezável; não significa equilíbrio térmico global. Sem (U), o tempo de c) não fica determinado, pois a base pode trocar calor.

## 4. Fórmulas, SI e incógnitas

**Fontes verificadas:** `Formulário.pdf`, página 2 (todas as quatro fórmulas físicas abaixo); `Aula_10_11_12.pdf`, página 4, slides 14–16 (calor latente e transferência); página 5, slides 17–19 (condução); página 7 (resistências térmicas).

### 4.1 Resistência de condução — original, p. 2

$$R=\frac{\Delta x}{kA}$$

Justificação: ✅ (1), (2), (3), (6), (7) e (Y). As duas camadas são sucessivas.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $R$ | Resistência térmica | K/W |
| $\Delta x$ | Espessura | m |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área transversal | m² |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A$ | m² | m² | 🟧 [1], a calcular de (1) |
| $\Delta x_P$ | m | m | 7 mm, ✅ (2), a converter |
| $\Delta x_E$ | m | m | 3 cm, ✅ (3), a converter |
| $k_P$ | W/(m·K) | mesma | 0,17, ✅ (6) |
| $k_E$ | W/(m·K) | mesma | 0,04, ✅ (7) |
| $R_P$ | K/W | K/W | 🟧 [2], a calcular |
| $R_E$ | K/W | K/W | 🟧 [3], a calcular |

### 4.2 Taxa por condução — original, p. 2

$$q=kA\frac{\Delta T}{\Delta x}$$

Justificação: ✅ (2), (3), (4), (6), (7), (8), e (X), (Y), (Z), (W). Usamos a diferença quente menos frio para calcular o módulo de $q$.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q$ | Taxa de transferência de calor | W |
| $k$ | Condutividade | W/(m·K) |
| $A$ | Área transversal | m² |
| $\Delta T$ | Diferença de temperatura | K |
| $\Delta x$ | Espessura | m |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q$ | W | W | 🟧 [5], a calcular |
| $k$ | W/(m·K) | mesma | ✅ (6) ou (7), conforme camada |
| $A$ | m² | m² | 🟧 [1] |
| $\Delta x$ | m | m | ✅ (2) ou (3), convertido |
| $\Delta T$ | K | K | Diferença total a obter de (4), (8); queda no plástico 🟧 [6] |

**Relações deduzidas** (não são expressões independentes do formulário):

$$q=\frac{|\Delta T|}{\Delta x/(kA)}=\frac{|\Delta T|}{R}\quad\Longrightarrow\quad |\Delta T|=qR.$$

Em série, sob (X), a mesma taxa atravessa ambas as camadas. Assim,

$$|\Delta T_{total}|=qR_P+qR_E=q(R_P+R_E)$$

$$R_{5}=R_P+R_E.$$

Aqui $R_P$ e $R_E$ são as resistências calculadas usando a área conjunta das cinco faces. Para uma face isolada, $R_{face}=5R_5$. A soma das cinco taxas equivale a usar diretamente a área total; não multiplicar novamente por cinco.

### 4.3 Calor latente — original, p. 2

$$Q=m\lambda$$

Justificação: ✅ (5), (9); hipótese (V), gelo a 0 °C funde sem variar de temperatura.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $Q$ | Calor de mudança de estado | J |
| $m$ | Massa que funde | kg |
| $\lambda$ | Calor latente específico de fusão | J/kg |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $Q_g$ | J | J | 🟧 [8], a calcular |
| $m_g$ | kg | kg | 3,0, ✅ (9) |
| $\lambda_g$ | J/kg | J/kg | $3,34\times10^5$, ✅ (5) |

### 4.4 Taxa média de transferência — original, p. 2

$$q=\frac{\Delta Q}{\Delta t}$$

Justificação: «durante quanto tempo»; (X), (V), (U). O calor que entra pelas cinco faces é o calor recebido pelo gelo durante o intervalo até fundir.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q$ | Taxa de transferência | W = J/s |
| $\Delta Q$ | Calor transferido durante o intervalo | J |
| $\Delta t$ | Duração | s |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q$ | W | W | 🟧 [5], a calcular em a) |
| $\Delta Q$ | J | J | 🟧 [8], a calcular em c) |
| $\Delta t$ | s | s, depois h | 🟧 [9], a calcular |

## 5. Tabelas por objeto e conversões

### Plástico exterior

| Grandeza | Símbolo | Dado | Operação | Valor |
|---|---|---|---|---|
| Espessura | $\Delta x_P$ | ✅ (2) 7 mm | $7/1000$ | 0,007 m |
| Condutividade | $k_P$ | ✅ (6) | — | 0,17 W/(m·K) |
| Área | $A$ | ✅ (1), cinco faces | 🟧 [1] | A calcular |
| Resistência | $R_P$ | — | 🟧 [2] | A calcular |

### Esferovite interior

| Grandeza | Símbolo | Dado | Operação | Valor |
|---|---|---|---|---|
| Espessura | $\Delta x_E$ | ✅ (3) 3 cm | $3/100$ | 0,03 m |
| Condutividade | $k_E$ | ✅ (7) | — | 0,04 W/(m·K) |
| Área | $A$ | (Y), igual à do plástico | 🟧 [1] | A calcular |
| Resistência | $R_E$ | — | 🟧 [3] | A calcular |

### Conjunto das paredes e gelo

| Grandeza | Símbolo | Dado | Operação | Valor |
|---|---|---|---|---|
| Temperatura exterior | $T_{ext}$ | ✅ (8), (Z) | — | 308 K |
| Temperatura interior | $T_{int}$ | ✅ (4), (W) | $0+273,15$ | 273,15 K |
| Diferença em módulo | $|\Delta T|$ | (4), (8) | $308-273,15$ | 34,85 K |
| Massa de gelo | $m_g$ | ✅ (9) | — | 3,0 kg |
| Calor latente | $\lambda_g$ | ✅ (5) | — | 334000 J/kg |

## 6. Resolução

### Alínea a) — Taxa de calor pelas cinco faces

#### 🟧 [1] Área transversal total exposta

Relação geométrica: $A=5A_{face}=5A_{total}/6$.

| Símbolo | Valor e origem |
|---|---|
| $A$ | A calcular, m² |
| $A_{face}$ | A calcular a partir de (1), seis faces iguais |
| $A_{total}$ | 2,50 m², ✅ (1) |
| Número de faces | 5 expostas de 6, geometria e base sobre cimento |

$$A_{face}=\frac{2,50}{6}=0,4166667\,\mathrm{m^2}$$

$$\boxed{A=\frac{5}{6}(2,50\,\mathrm{m^2})=2,0833333\,\mathrm{m^2}}$$

Usamos esta área em ambas as camadas, sob (Y).

#### 🟧 [2] Resistência do plástico

Fórmula original, p. 2: $R=\Delta x/(kA)$.

| Símbolo | Valor e origem |
|---|---|
| $R_P$ | A calcular, K/W |
| $\Delta x_P$ | 0,007 m, ✅ (2) |
| $k_P$ | 0,17 W/(m·K), ✅ (6) |
| $A$ | 2,0833333 m², 🟧 [1] |

$$R_P=\frac{0,007\,\mathrm m}{0,17\,\mathrm{W/(m\cdot K)}\times2,0833333\,\mathrm{m^2}}$$

$$\boxed{R_P=0,01976470588\,\mathrm{K/W}}$$

#### 🟧 [3] Resistência da esferovite

Fórmula original, p. 2: $R=\Delta x/(kA)$.

| Símbolo | Valor e origem |
|---|---|
| $R_E$ | A calcular, K/W |
| $\Delta x_E$ | 0,03 m, ✅ (3) |
| $k_E$ | 0,04 W/(m·K), ✅ (7) |
| $A$ | 2,0833333 m², 🟧 [1] |

$$R_E=\frac{0,03\,\mathrm m}{0,04\,\mathrm{W/(m\cdot K)}\times2,0833333\,\mathrm{m^2}}$$

$$\boxed{R_E=0,36\,\mathrm{K/W}}$$

#### 🟧 [4] Resistência equivalente das cinco paredes

Fórmulas originais, p. 2: $R=\Delta x/(kA)$ e $q=kA\Delta T/\Delta x$; dedução em 4.2: $R_5=R_P+R_E$, sob (X), (Y).

| Símbolo | Valor e origem |
|---|---|
| $R_5$ | A calcular, K/W |
| $R_P$ | 0,01976470588 K/W, 🟧 [2] |
| $R_E$ | 0,36 K/W, 🟧 [3] |

$$R_5=0,01976470588+0,36$$

$$\boxed{R_5=0,37976470588\,\mathrm{K/W}}$$

#### 🟧 [5] Taxa total de calor

Fórmulas originais, p. 2: $q=kA\Delta T/\Delta x$ e $R=\Delta x/(kA)$. Relação deduzida: $q_5=|\Delta T|/R_5$.

| Símbolo | Valor e origem |
|---|---|
| $q_5$ | A calcular, W |
| $|\Delta T|$ | 34,85 K, ✅ (4), (8), hipóteses (Z), (W) |
| $R_5$ | 0,37976470588 K/W, 🟧 [4] |

$$q_5=\frac{34,85\,\mathrm K}{0,37976470588\,\mathrm{K/W}}$$

$$\boxed{q_5=91,7673482\,\mathrm W\approx91,77\,\mathrm W}$$

**Resposta a): 91,77 W entram pelas cinco faces expostas ao ar.** Não multiplicar novamente por cinco. Se se entendesse fluxo como densidade de fluxo, seria $q_5/A=44,0483271\,\mathrm{W/m^2}$, usando a área [1].

### Alínea b) — Temperatura na interface

#### 🟧 [6] Queda de temperatura no plástico

Fórmulas originais, p. 2: $q=kA\Delta T/\Delta x$ e $R=\Delta x/(kA)$. Relação deduzida: $|\Delta T_P|=q_5R_P$. Em série atravessa a mesma taxa a camada equivalente de plástico e a de esferovite.

| Símbolo | Valor e origem |
|---|---|
| $|\Delta T_P|$ | A calcular, K |
| $q_5$ | 91,7673482 W, 🟧 [5] |
| $R_P$ | 0,01976470588 K/W, 🟧 [2] |

$$|\Delta T_P|=91,7673482\,\mathrm W\times0,01976470588\,\mathrm{K/W}$$

$$\boxed{|\Delta T_P|=1,81375465\,\mathrm K}$$

#### 🟧 [7] Temperatura plástico–esferovite

Relação de diferença: ao seguir o calor, subtrai-se a queda positiva. $T_{P-E}=T_{ext}-|\Delta T_P|$.

| Símbolo | Valor e origem |
|---|---|
| $T_{P-E}$ | A calcular, K e °C |
| $T_{ext}$ | 308 K, ✅ (8), (Z) |
| $|\Delta T_P|$ | 1,81375465 K, 🟧 [6] |

$$T_{P-E}=308\,\mathrm K-1,81375465\,\mathrm K$$

$$T_{P-E}=306,18624535\,\mathrm K$$

$$T_{P-E}[{}^\circ\mathrm C]=306,18624535-273,15=33,03624535$$

**Resposta b):** $\boxed{T_{P-E}\approx306,19\,\mathrm K=33,04\,{}^\circ\mathrm C}$.

O cálculo da interface usa a queda no plástico, pois este é o primeiro material ao seguir o calor do exterior para o interior. A esferovite, com maior resistência, apresenta maior queda de temperatura.

### Alínea c) — Tempo durante o qual o gelo mantém a temperatura

#### 🟧 [8] Calor necessário para fundir 3 kg de gelo

Fórmula original, p. 2: $Q=m\lambda$. A temperatura inicial do gelo é assumida 0 °C (V); não se calcula aquecimento prévio. A fusão ocorre sem variação de temperatura.

| Símbolo | Valor e origem |
|---|---|
| $Q_{fusão,g}$ | A calcular, J |
| $m_g$ | 3,0 kg, ✅ (9) |
| $\lambda_g$ | $3,34\times10^5$ J/kg, ✅ (5) |

$$Q_{fusão,g}=3,0\,\mathrm{kg}\times3,34\times10^5\,\mathrm{J/kg}$$

$$\boxed{Q_{fusão,g}=1\,002\,000\,\mathrm J}$$

O sinal é positivo: o gelo recebe energia. Sob (V), (U), o calor que entra pelas cinco faces durante o intervalo é o calor absorvido pelo gelo: $\Delta Q_{recebido,g}=\Delta Q_{5}=Q_{fusão,g}$. A igualdade não decorre apenas da temperatura constante: é um balanço energético condicionado às hipóteses.

#### 🟧 [9] Intervalo de tempo

Fórmula original, p. 2: $q=\Delta Q/\Delta t$.

Relação deduzida: $\Delta t=\Delta Q/q$.

| Símbolo | Valor e origem |
|---|---|
| $\Delta t$ | A calcular, s e h |
| $\Delta Q$ | 1 002 000 J, 🟧 [8], sob (V), (U) |
| $q$ | 91,7673482 W = J/s, 🟧 [5] |

$$\Delta t=\frac{1\,002\,000\,\mathrm J}{91,7673482\,\mathrm{J/s}}$$

$$\Delta t=10918,91636\,\mathrm s$$

Conversão: $1\,\mathrm h=3600\,\mathrm s$.

$$\Delta t=\frac{10918,91636}{3600}\,\mathrm h=3,03303232\,\mathrm h$$

**Resposta c):** $\boxed{\Delta t\approx3,03\,\mathrm h}$, aproximadamente 3 horas e 2 minutos, desprezando a transferência pela base.

Sem essa hipótese, se existir entrada adicional pela base com taxa constante $q_{base}$, o tempo será $\Delta t=Q_{fusão,g}/(q_5+q_{base})$; não há dados suficientes para obter esse valor. Uma entrada positiva pela base diminui o tempo.

## 7. Verificação e interpretação

- Unidades: $[R]=\mathrm{m}/[(\mathrm{W/(m\cdot K)})\mathrm{m^2}]=\mathrm{K/W}$; $[q]=\mathrm{K}/(\mathrm{K/W})=\mathrm W$; $[\Delta t]=\mathrm J/(\mathrm{J/s})=\mathrm s$.
- Sentido do calor: 308 K → 306,186 K → 273,15 K. A interface tem temperatura entre as duas fronteiras.
- A esferovite apresenta queda $q_5R_E=91,7673482\times0,36=33,03624535\,\mathrm K$. Soma: $1,81375465+33,03624535=34,85\,\mathrm K$.
- A maior parte da resistência é da esferovite; por isso a interface está próxima da temperatura exterior.
- Balanço da fusão: $91,7673482\times10918,91636\approx1\,002\,000\,\mathrm J$.
- Temperatura constante do conteúdo durante a fusão não significa ausência de calor recebido: a energia modifica a fase do gelo.
- Não existe resposta oficial do professor no enunciado fornecido para comparar. Todos os resultados são calculados no modelo explicitado.

## 8. Resumo para o exame

| Questão | Síntese |
|---|---|
| Matéria? | Condução em camadas, resistências térmicas em série e paralelo, calor latente. |
| Fórmulas? | $R=\Delta x/(kA)$, $q=kA\Delta T/\Delta x$, $Q=m\lambda$, $q=\Delta Q/\Delta t$ — Formulário p. 2. |
| Hipóteses? | (X) estacionário, (Y) faces planas, (Z) e (W) temperaturas superficiais, (V) fusão, (U) base desprezada. |
| a) | $q_5=91,77\,\mathrm W$ |
| b) | $T_{P-E}=306,19\,\mathrm K=33,04\,{}^\circ\mathrm C$ |
| c) | $\Delta t=3,03\,\mathrm h$ sob (U) |
| O que memorizar? | Cinco faces iguais: somar áreas uma única vez. Plástico e esferovite: série. Interface: subtrair a queda ao seguir o calor. Fusão: temperatura constante, mas calor recebido. |

No VS Code, abrir este ficheiro com o PNG na mesma pasta e usar Ctrl+Shift+V; as equações utilizam delimitadores LaTeX Markdown ($...$ e $$...$$).
