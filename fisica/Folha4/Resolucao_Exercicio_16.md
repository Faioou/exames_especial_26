![alt text](image-5.png)
![alt text](image-4.png)

A esfera azul é uma superfície imaginária centrada na lâmpada, não uma parede material. As setas radiais indicam a propagação da energia. No ponto Q, os campos ilustrados são perpendiculares entre si e à propagação; a polarização real não foi fornecida.

## 2. Fundamentação exclusivamente a partir do enunciado

> Uma determina lâmpada emite ondas eletromagnéticas esféricas uniformemente em todas as direções. Admitindo que a lâmpada emite 50 W de radiação eletromagnética. Determine:
>
> a) A intensidade da radiação.
>
> b) Os módulos dos campos elétrico e magnético a uma distância de 3 m da lâmpada.
>
> R: a) 0,442 W/m²; b) 18,2 V/m, 6,08×10⁻⁸ T

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «ondas eletromagnéticas esféricas» | Superfícies de propagação esféricas, centradas na fonte | A área relevante é a superfície completa da esfera, não a área de um círculo. |
| «uniformemente em todas as direções» | Distribuição isotrópica da potência | A intensidade é igual em todos os pontos à mesma distância; permite usar a potência total dividida pela área da esfera. |
| «50 W de radiação eletromagnética» | ✅ (1) $P=50\,\mathrm W$, potência radiada | Permite aplicar a definição de intensidade. Não é potência elétrica consumida. |
| «A intensidade da radiação» | 🟧 [2] $I$, a calcular | Justifica a definição de intensidade como potência por unidade de área. |
| «a uma distância de 3 m da lâmpada» | ✅ (2) $r=3\,\mathrm m$ | Permite determinar a área da esfera [1]. A distância é o raio e não o diâmetro. |
| «Os módulos dos campos elétrico e magnético» | 🟧 [3] $E_m$ e 🟧 [4] $B_m$, a calcular | Justifica usar a relação entre intensidade média e amplitudes dos campos e a relação entre as amplitudes. A interpretação como máximos requer (Z). |

### 2.1. Conceitos fundamentais confirmados na sebenta

Fonte: **Aulas_8_9.pdf**, temática 4, páginas do PDF (não números dos diapositivos).

| Página PDF | Diapositivo | Conceito aplicado |
|---|---:|---|
| 5 | 18 | Os campos elétrico e magnético são perpendiculares entre si e à direção de propagação. |
| 5 | 19 | A velocidade da luz no vazio relaciona os valores máximos dos campos. |
| 5 | 20 | O vetor de Poynting representa o transporte de energia; a intensidade é o seu valor médio em magnitude. |
| 6 | 21 | A intensidade de uma fonte esférica é a potência média repartida pela área da esfera centrada na fonte. |

**Potência:** energia emitida por unidade de tempo, em W (J/s). **Intensidade:** potência que atravessa uma unidade de área perpendicular à propagação, em W/m². **Amplitude:** valor máximo do módulo de um campo oscilante. O campo instantâneo não é necessariamente igual à amplitude.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Sem absorção nem perdas de potência entre a fonte e Q; potência média constante | O enunciado apresenta emissão esférica uniforme e não fornece dados de absorção | Identificar a potência que atravessa a esfera com os 50 W emitidos |
| (Y) | Propagação no vazio ou no ar aproximado ao vazio; modelo de onda radiativa localmente plana em Q | O meio não é especificado e o formulário fornece as constantes do vazio. Não há dados sobre efeitos de campo próximo | Usar $c$, $\mu_0$ e as relações entre campos do formulário |
| (Z) | Modelo de onda harmónica e pedido de amplitudes máximas | A expressão de intensidade do formulário usa $E_m,B_m$. O enunciado não fornece frequência, fase ou instante; a correção é compatível com amplitudes | Determinar os módulos máximos, não valores instantâneos |
| (W) | A distância de 3 m aplica-se também à alínea a) | É a única distância indicada e a alínea b) depende da intensidade nesse ponto | Obter um valor numérico para a intensidade; sem esta interpretação seria uma função de r |

A emissão esférica e a uniformidade são dados explícitos, não hipóteses. A idealização isotrópica não descreve necessariamente uma lâmpada real. Sem (Y) e (Z), os módulos instantâneos não são determinados pelo enunciado.

## 4. Fórmulas do formulário e unidades SI

### F1 — Intensidade (Formulário.pdf, p. 1)

$$I=\frac{P}{\text{área}}=\frac{\text{Energia}}{\text{tempo}\times\text{área}}$$

Justificação: ✅ (1), pedido a), emissão esférica uniforme, (X), (W). Como a área é a da esfera de raio ✅ (2), deduzimos por geometria $A=4\pi r^2$ e então $I=P/(4\pi r^2)$. A sebenta p. 6, diapositivo 21, confirma esta aplicação. A área é uma relação geométrica, não uma fórmula física externa.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I$ | Intensidade média | W/m² |
| $P$ | Potência média | W |
| $A$ | Área da superfície | m² |
| Energia | Energia transportada | J |
| tempo | Intervalo de tempo | s |
| $r$ | Raio da esfera | m |
| $\pi$ | Constante matemática | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I$ | W/m² | W/m² | A calcular [2] |
| $P$ | W | W | 50, ✅ (1), (X) |
| $A$ | m² | m² | A calcular [1] |
| Energia | J | J | Não fornecida, não necessária porque P é conhecido |
| tempo | s | s | Não fornecido, não necessário porque P é conhecido |
| $r$ | m | m | 3, ✅ (2), (W) |
| $\pi$ | 1 | 1 | Constante matemática |

### F2 — Intensidade média e campos (Formulário.pdf, p. 1)

$$I=|\vec S|_{\text{médio}}=\frac{1}{2\mu_0}E_mB_m$$

Justificação: o pedido b) refere os campos da onda eletromagnética; a intensidade [2] será conhecida. Hipóteses (Y), (Z). O fator 2 deve ser mantido porque a intensidade é média, não instantânea. Sebenta p. 5, diapositivo 20.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I$ | Intensidade média | W/m² |
| $\vec S$ | Vetor de Poynting | W/m² |
| $|\vec S|_{\text{médio}}$ | Média temporal do módulo | W/m² |
| $\mu_0$ | Permeabilidade magnética do vazio | N/A² |
| $E_m$ | Amplitude elétrica | V/m |
| $B_m$ | Amplitude magnética | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I$, $|\vec S|_{\text{médio}}$ | W/m² | W/m² | A calcular [2] |
| $\vec S$ | W/m² | W/m² | Radial para fora; módulo instantâneo não pedido |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$, constantes do formulário p. 2 |
| $E_m$ | V/m | V/m | A calcular [3] |
| $B_m$ | T | T | A calcular [4] |

### F3 — Relação entre amplitudes (Formulário.pdf, p. 1)

$$c=\frac{E_m}{B_m}$$

Justificação: pede-se ambos os campos da mesma onda, no mesmo ponto. F2 contém duas incógnitas; F3 fornece uma segunda relação independente. Hipótese (Y), (Z); sebenta p. 5, diapositivo 19.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade da luz no vazio | m/s |
| $E_m$ | Amplitude elétrica | V/m |
| $B_m$ | Amplitude magnética | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $E_m$ | V/m | V/m | A calcular [3] |
| $B_m$ | T | T | A calcular [4] |

## 5. Tabelas por objeto e conversões

### Lâmpada (fonte)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potência radiada | $P$ | ✅ (1) 50 W | Já no SI | 50 W |
| Distribuição | — | Uniforme em todas as direções | Sem conversão | Isotrópica |

### Superfície esférica imaginária

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Raio | $r$ | ✅ (2) 3 m | Já no SI | 3 m |
| Área | $A$ | [1] | Geometria da esfera | A calcular |
| Intensidade | $I$ | [2] | F1 | A calcular |

### Meio de propagação e ponto Q

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Velocidade | $c$ | Formulário p. 2; (Y) | Já no SI | $3,0\times10^8\,\mathrm{m/s}$ |
| Permeabilidade | $\mu_0$ | Formulário p. 2; (Y) | Já no SI | $4\pi\times10^{-7}\,\mathrm{N/A^2}$ |
| Campo elétrico máximo | $E_m$ | [3] | F2 e F3 | A calcular |
| Campo magnético máximo | $B_m$ | [4] | F3 | A calcular |

Não é necessário converter W, m, V/m ou T para outras unidades. Não se deve inventar energia, tempo, frequência ou comprimento de onda.

## 6. Resolução — fórmula primeiro em cada conta

## Alínea a) — Intensidade da radiação

### 🟧 [1] Calcular a área da esfera

**Objetivo:** determinar a superfície total por onde a potência se distribui a 3 m da lâmpada.

**Fórmula:** relação geométrica da esfera, confirmada na sebenta p. 6, diapositivo 21:

$$A=4\pi r^2$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $A$ | A calcular [1] | m² | Superfície esférica |
| $r$ | 3 | m | ✅ (2), (W) |
| $\pi$ | $\pi$ | 1 | Constante matemática |

**Substituição e cálculos:**

$$A=4\pi(3\,\mathrm m)^2$$
$$A=4\pi\times9\,\mathrm{m^2}=36\pi\,\mathrm{m^2}$$

**Resultado [1]:**

$$\boxed{A=113,097335529\,\mathrm{m^2}}$$

Não utilizamos $\pi r^2$, pois isso seria a área de um disco e a luz propaga-se em três dimensões.

**Próximo passo:** dividir a potência emitida pela área [1].

### 🟧 [2] Calcular a intensidade

**Objetivo:** determinar a potência recebida por unidade de área da esfera.

**Fórmula original F1 — formulário p. 1:**

$$I=\frac{P}{\text{área}}=\frac{\text{Energia}}{\text{tempo}\times\text{área}}$$

Aplicamos a primeira igualdade porque P já é dado. Hipóteses (X), (W).

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I$ | A calcular [2] | W/m² | Pedido a) |
| $P$ | 50 | W | ✅ (1), (X) |
| $A$ | $36\pi$ | m² | [1] |
| Energia | Não fornecida | J | Não necessária |
| tempo | Não fornecido | s | Não necessário |

**Substituição e cálculos:**

$$I=\frac{50\,\mathrm W}{36\pi\,\mathrm{m^2}}=\frac{25}{18\pi}\,\mathrm{W/m^2}$$
$$I=0,442097064144\,\mathrm{W/m^2}$$

**Resultado [2] — resposta a):**

$$\boxed{I\approx0,442\,\mathrm{W/m^2}}$$

Coincide com o professor (0,442 W/m²). A 3 m, cada metro quadrado da superfície recebe aproximadamente 0,442 W no modelo ideal.

**Próximo passo:** usar a intensidade sem arredondar para calcular as amplitudes.

## Alínea b) — Módulos dos campos elétrico e magnético

### 🟧 [3] Calcular a amplitude elétrica

**Objetivo:** determinar $E_m$ eliminando a incógnita $B_m$ da primeira expressão.

**Fórmulas originais F2 e F3 — formulário p. 1:**

$$I=|\vec S|_{\text{médio}}=\frac{1}{2\mu_0}E_mB_m$$
$$c=\frac{E_m}{B_m}$$

Justificação: intensidade [2], pedido b), hipóteses (Y), (Z). Não podemos calcular o campo com apenas F2, porque há duas incógnitas.

**Dedução algébrica:**

$$cB_m=E_m\quad\Rightarrow\quad B_m=\frac{E_m}{c}$$

Substituímos na F2:

$$I=\frac{1}{2\mu_0}E_m\frac{E_m}{c}=\frac{E_m^2}{2\mu_0c}$$
$$E_m^2=2\mu_0cI$$
$$E_m=\sqrt{2\mu_0cI}$$

Escolhemos a raiz positiva porque procuramos uma amplitude (módulo). Esta expressão é deduzida, não uma fórmula física nova.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $E_m$ | A calcular [3] | V/m | Pedido b) |
| $B_m$ | A calcular [4]; eliminado nesta conta | T | F3 |
| $I$, $|\vec S|_{\text{médio}}$ | $25/(18\pi)$ | W/m² | [2] |
| $\vec S$ | Radial; valor instantâneo indeterminado | W/m² | Modelo esférico |
| $\mu_0$ | $4\pi\times10^{-7}$ | N/A² | Formulário p. 2 |
| $c$ | $3,0\times10^8$ | m/s | Formulário p. 2 |

**Substituição e cálculos:**

$$E_m=\sqrt{2(4\pi\times10^{-7}\,\mathrm{N/A^2})(3,0\times10^8\,\mathrm{m/s})\left(\frac{25}{18\pi}\,\mathrm{W/m^2}\right)}$$

Agrupando os fatores numéricos (as unidades do radicando são V²/m²):

$$2\times4\times3\times10^{-7+8}\times\frac{25}{18}=\frac{6000}{18}=333,333333333$$

O fator $\pi$ cancela; a potência de dez é $10^1=10$.

$$E_m=\sqrt{333,333333333}\,\mathrm{V/m}$$

**Resultado [3]:**

$$\boxed{E_m=18,257418584\,\mathrm{V/m}\approx18,3\,\mathrm{V/m}}$$

**Próximo passo:** usar este valor sem arredondar para determinar $B_m$.

### 🟧 [4] Calcular a amplitude magnética

**Objetivo:** obter $B_m$ no mesmo ponto Q.

**Fórmula original F3 — formulário p. 1:**

$$c=\frac{E_m}{B_m}$$

Hipóteses (Y), (Z). Isolamos o campo magnético:

$$B_m=\frac{E_m}{c}$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $B_m$ | A calcular [4] | T | Pedido b) |
| $E_m$ | 18,257418584 | V/m | [3], precisão conservada |
| $c$ | $3,0\times10^8$ | m/s | Formulário p. 2 |

**Substituição e cálculos:**

$$B_m=\frac{18,257418584\,\mathrm{V/m}}{3,0\times10^8\,\mathrm{m/s}}$$
$$B_m=6,085806195\times10^{-8}\,\mathrm T$$

**Resultado [4] — resposta b):**

$$\boxed{E_m\approx18,3\,\mathrm{V/m}\qquad B_m\approx6,09\times10^{-8}\,\mathrm T}$$

O professor indica 18,2 V/m e $6,08\times10^{-8}$ T. Os valores são muito próximos, mas não coincidem exatamente com o arredondamento habitual a três algarismos significativos. Os valores do professor são compatíveis com truncatura; não sabemos qual foi o procedimento efetivo. Não alteramos constantes nem arredondamos prematuramente para forçar a coincidência. A dois algarismos significativos, os resultados são 18 V/m e $6,1\times10^{-8}$ T.

## 7. Verificação e interpretação

### Verificação dimensional

- Área [1]: $[r^2]=\mathrm{m^2}$.
- Intensidade [2]: $[P/A]=\mathrm{W/m^2}$.
- Campo elétrico [3]: $[\mu_0cI]=(\mathrm{N/A^2})(\mathrm{m/s})(\mathrm{W/m^2})=\mathrm{V^2/m^2}$, pois W = V·A e N·m/s = W. A raiz tem unidade V/m.
- Campo magnético [4]: $[E_m/c]=\mathrm{V\,s/m^2}=\mathrm T$.

### Verificação física

A potência recuperada pela multiplicação da intensidade [2] pela área [1] é 50 W, como exige a hipótese de ausência de perdas. Os campos satisfazem a razão $E_m/B_m=3,0\times10^8\,\mathrm{m/s}$. Todos os módulos são positivos. A energia propaga-se radialmente para fora; os campos não são radiais no modelo de onda transversal. A intensidade diminui com o quadrado da distância, por dedução de F1 e da área da esfera.

Os valores máximos não são valores instantâneos: sem fase e instante de observação, estes últimos não podem ser calculados. A intensidade média também não determina isoladamente os picos de uma onda arbitrária não harmónica; usamos (Z).

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «ondas eletromagnéticas esféricas», «uniformemente em todas as direções» e «módulos dos campos» |
| Fórmulas? | F1 para potência por área; F2 para intensidade média e amplitudes; F3 para relacionar os campos. Todas na p. 1 do formulário |
| Hipóteses? | (X) sem perdas, (Y) aproximação ao vazio e onda radiativa, (Z) modelo harmónico, (W) distância comum às duas alíneas |
| O que memorizar? | Área da esfera, não do disco; distinguir potência de intensidade; manter o fator 2; eliminar uma incógnita por substituição; conservar precisão até ao fim |

| Alínea | Resultado sem arredondamento intermédio | Resposta arredondada | Professor |
|---|---|---|---|
| a) [2] | 0,442097064144 W/m² | 0,442 W/m² | 0,442 W/m² |
| b) [3] | 18,257418584 V/m | 18,3 V/m | 18,2 V/m |
| b) [4] | $6,085806195\times10^{-8}$ T | $6,09\times10^{-8}$ T | $6,08\times10^{-8}$ T |

**Cadeia de resolução:** área [1] → intensidade [2] → campo elétrico [3] → campo magnético [4].

## 9. Entrega e visualização no VS Code

Manter `Resolucao_Exercicio_16.md` e `Esquema_Exercicio_16.png` na mesma pasta. Extrair o ZIP, abrir o Markdown e usar `Ctrl + Shift + V`. As equações usam delimitadores Markdown/LaTeX `$...$` e `$$...$$`.

Fontes exclusivas: Formulário.pdf, pp. 1–2; Aulas_8_9.pdf, pp. 5–6 (diapositivos 18–21); enunciado fornecido. As restantes relações são deduções algébricas, geométricas e dimensionais.
