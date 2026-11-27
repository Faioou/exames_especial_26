![alt text](image-42.png)
![alt text](image-41.png)

**Matéria:** Temática 2 — resistência de um condutor, resistividade, lei de Ohm e efeito de Joule.

Nas alíneas a) e b) estudamos o fio original; na alínea c) dimensionamos outro fio de cobre. A área relevante é a secção transversal circular, não a área lateral do cilindro. O comprimento total não é fornecido: são pedidas grandezas por metro.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um determinado fio de cobre tem um diâmetro de 0,362 cm» | ✅ (1) $d=0,362\ \mathrm{cm}$; secção circular. | A geometria permite calcular a área necessária na resistência de um condutor. |
| «A resistividade do fio é $1,72\times10^{-8}\ \Omega\ \mathrm m$» | ✅ (2) $\rho=1,72\times10^{-8}\ \Omega\cdot\mathrm m$. | Usar a relação entre resistência, resistividade, comprimento e área. |
| «à temperatura de 20 °C» | ✅ (3) $T=20\ ^\circ\mathrm C$. | Identifica a temperatura a que a resistividade é válida. |
| «Qual a resistência elétrica por metro de fio» | 🟧 [3] $R/l=?$ | Dividir a resistência do segmento pelo comprimento. |
| «a potência elétrica que este fio dissipa tiver de ser inferior a 3,0 W m⁻¹» | ✅ (4) $p_{lim}=3,0\ \mathrm{W/m}$; $P/l<p_{lim}$. | Combinar potência elétrica e lei de Ohm; dividir pelo comprimento. |
| «qual a intensidade máxima da corrente que pode suportar?» | 🟧 [4] $I_{lim}=?$ | Isolar a corrente na relação anterior. |
| «diâmetro mínimo do fio de cobre que pode suportar uma corrente de 100 A» | ✅ (5) $I_c=100\ \mathrm A$; 🟧 [6] $d_{min}=?$. | Dimensionar a área através da potência dissipada e depois obter o diâmetro pela geometria. |
| «com uma dissipação de 3,0 W m⁻¹» | ✅ (6) $p_c=3,0\ \mathrm{W/m}$. | A igualdade estabelece a secção mínima para não ultrapassar o limite. |

### Conceitos novos — sebenta Aula 4_5.pdf

- **Resistência elétrica:** oposição à passagem da corrente num condutor; depende da geometria e do material. Unidade: ohm. Página 2, diapositivo 6.
- **Resistividade:** propriedade elétrica do material, dependente da temperatura. Não é a resistência de um fio específico. Página 2, diapositivo 7.
- **Efeito de Joule:** transformação de energia elétrica em energia térmica num elemento resistivo. Página 2, diapositivo 8.
- **Potência:** energia transformada por unidade de tempo. Potência por metro é dissipação por unidade de comprimento; não é energia nem potência total.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fio homogéneo, de secção circular uniforme. | É dado um único diâmetro e um material. | Calcular a área e a resistência pela geometria. |
| (Y) | Resistividade constante, igual à fornecida a 20 °C, também em c). | Não há dados térmicos adicionais; o material é o mesmo. | Calcular resistência e dissipação sem correção de temperatura. |
| (Z) | Condutor óhmico, corrente constante (ou eficaz no modelo puramente resistivo). | Exercício de efeito de Joule; não se especificam efeitos adicionais. | Combinar lei de Ohm e potência elétrica. |
| (W) | Na alínea c), a dissipação indicada é o limite máximo de dimensionamento. | Pede-se um diâmetro mínimo. | Usar a igualdade para determinar o limiar. |

**Escolha conveniente (L):** $l=1\ \mathrm m$. Não é o comprimento total do fio: é apenas um segmento de referência escolhido porque se pedem resultados por metro. A escolha não altera o resultado por unidade de comprimento.

**Limitações:** a ausência de tempo não prova equilíbrio térmico. Um fio real pode aquecer, alterando a resistividade. Não foram dadas condições de arrefecimento, isolamento ou segurança; os resultados não constituem uma certificação de ampacidade de uma instalação real.

## 4. Fórmulas originais do formulário, símbolos e SI

Fontes verificadas: **Formulário.pdf, página 1**, e **Aula 4_5.pdf, página 2, diapositivos 5 a 8**. Todas as fórmulas físicas utilizadas provêm do formulário; as restantes expressões são deduções algébricas, definições por unidade de comprimento ou geometria.

### 4.1. Resistência de um condutor

**Expressão original (Formulário, p. 1):**

$$R=\rho\frac{l}{A}$$

Justificação: diâmetro ✅ (1), resistividade ✅ (2) e pedido de resistência por metro. Hipóteses (X), (Y). Sebenta: p. 2, diapositivos 6–7.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R$ | Resistência de um segmento | $\Omega$ |
| $\rho$ | Resistividade | $\Omega\cdot\mathrm m$ |
| $l$ | Comprimento | m |
| $A$ | Área da secção transversal | $\mathrm{m^2}$ |

Dividindo ambos os membros por $l>0$, definimos a resistência linear $r_l$:

$$r_l\equiv\frac Rl=\frac\rho A$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R$ | $\Omega$ | $\Omega$ | A calcular para o segmento de 1 m |
| $\rho$ | $\Omega\cdot\mathrm m$ | $\Omega\cdot\mathrm m$ | $1,72\times10^{-8}$ ✅ (2), temperatura ✅ (3) |
| $l$ | m | m | 1 (L); cancela-se |
| $A$ | $\mathrm{m^2}$ | $\mathrm{m^2}$ | A calcular [2] ou [5] |
| $r_l$ | $\Omega/\mathrm m$ | $\Omega/\mathrm m$ | A calcular [3] |

### 4.2. Lei de Ohm

**Expressão original (Formulário, p. 1):**

$$V=RI$$

Justificação: fio de cobre e corrente elétrica nas alíneas b) e c), ✅ (2), (4), (5), (6); hipótese (Z). Sebenta: p. 2, diapositivos 5–6.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Queda de tensão no segmento | V |
| $R$ | Resistência do segmento | $\Omega$ |
| $I$ | Intensidade da corrente | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V$ | V | V | Desconhecida; será eliminada por substituição |
| $R$ | $\Omega$ | $\Omega$ | Obtida pela expressão da resistência |
| $I$ | A | A | A calcular [4] em b); 100 ✅ (5) em c) |

### 4.3. Potência elétrica e efeito de Joule

**Expressões originais (Formulário, p. 1):**

$$P=\frac{\Delta E}{\Delta t}\qquad P=VI$$

Justificação: «potência elétrica que este fio dissipa» ✅ (4) e «dissipação de 3,0 W m⁻¹» ✅ (6). Hipótese (Z). Sebenta: p. 2, diapositivo 8.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $P$ | Potência dissipada no segmento | W |
| $\Delta E$ | Energia transformada | J |
| $\Delta t$ | Intervalo de tempo | s |
| $V$ | Queda de tensão | V |
| $I$ | Intensidade da corrente | A |

Substituindo a lei de Ohm $V=RI$ em $P=VI$, deduzimos $P=(RI)I=RI^2$. Definimos a potência linear $p_l\equiv P/l$ e dividimos por $l$:

$$p_l=\frac{RI^2}{l}=r_lI^2=\frac{\rho I^2}{A}$$

Não é preciso memorizar esta última relação como uma nova fórmula física.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P$ | W | W | Limiar de 3,0 W para o segmento de 1 m (L), a partir de ✅ (4) ou (6) |
| $\Delta E$ | J | J | Não fornecida; não é necessária separadamente |
| $\Delta t$ | s | s | Não fornecido; não é necessário separadamente |
| $V$ | V | V | Eliminada pela lei de Ohm |
| $I$ | A | A | A calcular [4] em b); 100 ✅ (5) em c) |
| $R$ | $\Omega$ | $\Omega$ | Obtida de $R=\rho l/A$ |
| $l$ | m | m | 1 (L); cancela-se |
| $r_l$ | $\Omega/\mathrm m$ | $\Omega/\mathrm m$ | A calcular [3] |
| $p_l$ | W/m | W/m | Limiar 3,0 ✅ (4) ou (6) |
| $\rho$ | $\Omega\cdot\mathrm m$ | $\Omega\cdot\mathrm m$ | $1,72\times10^{-8}$ ✅ (2) |
| $A$ | $\mathrm{m^2}$ | $\mathrm{m^2}$ | A calcular [2] ou [5] |

### 4.4. Geometria da secção circular

Não é uma fórmula física adicional: é uma relação geométrica. Justificação: diâmetro ✅ (1), hipótese (X).

$$A=\pi r^2=\pi\left(\frac d2\right)^2=\frac{\pi d^2}{4}$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $A$ | Área da secção transversal | $\mathrm{m^2}$ |
| $r$ | Raio geométrico do fio | m |
| $d$ | Diâmetro | m |
| $\pi$ | Constante matemática | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A$ | $\mathrm{m^2}$ | $\mathrm{m^2}$ | A calcular [2] ou [5] |
| $r$ | m | m | $d/2$, relação geométrica |
| $d$ | m | m; resultado em mm | 0,362 cm ✅ (1), converter [1]; a calcular [6] no novo fio |
| $\pi$ | — | — | Constante matemática |

## 5. Tabelas por objeto

### Fio original — a) e b)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Diâmetro | $d$ | 0,362 cm ✅ (1) | Multiplicar por $10^{-2}$ | A calcular [1] |
| Resistividade | $\rho$ | $1,72\times10^{-8}\ \Omega\cdot\mathrm m$ ✅ (2) | Já em SI | Igual ao dado |
| Temperatura | $T$ | 20 °C ✅ (3) | Mantida (Y); não entra numericamente no cálculo | 20 °C |
| Comprimento de referência | $l$ | Escolha (L) | Nenhuma | 1 m |
| Área transversal | $A$ | [1], (X) | $\pi d^2/4$ | A calcular [2] |
| Resistência por metro | $r_l$ | ✅ (2), [2] | $\rho/A$ | A calcular [3] |
| Potência linear limite | $p_{lim}$ | 3,0 W/m ✅ (4) | Já em SI | 3,0 W/m |
| Corrente-limite | $I_{lim}$ | [3], ✅ (4) | Isolar $I$ | A calcular [4] |

### Novo fio — c)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistividade | $\rho$ | ✅ (2), (Y) | Mesmo material e temperatura | $1,72\times10^{-8}\ \Omega\cdot\mathrm m$ |
| Corrente | $I_c$ | 100 A ✅ (5) | Já em SI | 100 A |
| Potência por metro | $p_c$ | 3,0 W/m ✅ (6) | Já em SI | 3,0 W/m |
| Área mínima | $A_{min}$ | ✅ (2), (5), (6) | Isolar $A$ | A calcular [5] |
| Diâmetro mínimo | $d_{min}$ | [5], (X) | Isolar $d$; converter para mm | A calcular [6] |

**Sequência:** [1] → [2] → [3] (a); [4] (b); [5] → [6] (c). A alínea c) não reutiliza a área original: é precisamente a nova área que queremos determinar.

---

## 6. Resolução

### Alínea a) — Resistência elétrica por metro

#### 🟧 [1] Converter o diâmetro para metros

**Relação de conversão:** $1\ \mathrm{cm}=10^{-2}\ \mathrm m$.

| Símbolo | Unidade SI | Unidade usada | Valor e origem |
|---|---|---|---|
| $d$ original | m | cm | 0,362 ✅ (1) |
| $d$ convertido | m | m | A calcular [1] |

**Substituição e cálculo:**

$$d=0,362\ \mathrm{cm}\times\frac{10^{-2}\ \mathrm m}{1\ \mathrm{cm}}=3,62\times10^{-3}\ \mathrm m$$

**Resultado [1]:**

$$\boxed{d=0,00362\ \mathrm m=3,62\ \mathrm{mm}}$$

Próximo passo: calcular a área transversal.

#### 🟧 [2] Calcular a área do fio

**Relação geométrica:** $A=\pi r^2$, $r=d/2$. Diâmetro ✅ (1), hipótese (X).

| Símbolo | Unidade SI | Unidade usada | Valor e origem |
|---|---|---|---|
| $A$ | $\mathrm{m^2}$ | $\mathrm{m^2}$ | A calcular [2] |
| $r$ | m | m | Metade do diâmetro; a calcular nesta conta |
| $d$ | m | m | $3,62\times10^{-3}$ [1] |
| $\pi$ | — | — | Constante matemática |

**Substituição:**

$$A=\pi\left(\frac{3,62\times10^{-3}\ \mathrm m}{2}\right)^2$$

**Cálculos:**

$$r=1,81\times10^{-3}\ \mathrm m$$

$$A=\pi(1,81\times10^{-3})^2\ \mathrm{m^2}=\pi\times3,2761\times10^{-6}\ \mathrm{m^2}$$

**Resultado [2]:**

$$\boxed{A=1,029217169\ldots\times10^{-5}\ \mathrm{m^2}}$$

Elevamos também a unidade ao quadrado. Conservamos a precisão da calculadora. Próximo passo: introduzir a área na expressão da resistência.

#### 🟧 [3] Determinar a resistência por metro

**Fórmula original — Formulário, p. 1:**

$$R=\rho\frac lA$$

O enunciado pede resistência por metro. Dividimos por $l$:

$$r_l=\frac Rl=\frac\rho A$$

Justificação: ✅ (1), (2), pedido de a); hipóteses (X), (Y).

| Símbolo | Unidade SI | Unidade usada | Valor e origem |
|---|---|---|---|
| $R$ | $\Omega$ | $\Omega$ | A calcular para o segmento |
| $\rho$ | $\Omega\cdot\mathrm m$ | $\Omega\cdot\mathrm m$ | $1,72\times10^{-8}$ ✅ (2) |
| $l$ | m | m | 1 (L); cancela-se |
| $A$ | $\mathrm{m^2}$ | $\mathrm{m^2}$ | $1,029217169\ldots\times10^{-5}$ [2] |
| $r_l$ | $\Omega/\mathrm m$ | $\Omega/\mathrm m$ | A calcular [3] |

**Substituição:**

$$r_l=\frac{1,72\times10^{-8}\ \Omega\cdot\mathrm m}{1,029217169\ldots\times10^{-5}\ \mathrm{m^2}}$$

**Cálculos:**

$$r_l=\frac{1,72}{1,029217169\ldots}\times10^{-8-(-5)}\ \Omega/\mathrm m$$

$$r_l=1,671173054\ldots\times10^{-3}\ \Omega/\mathrm m$$

Para 1 m, $R=r_ll=1,671173054\ldots\times10^{-3}\ \Omega$. O número é igual ao da resistência linear, mas a unidade é diferente.

**Resposta final a) — [3]:**

$$\boxed{\frac Rl\approx1,67\times10^{-3}\ \Omega\,\mathrm m^{-1}}$$

**Professor:** coincide. Próximo passo: reutilizar [3] sem arredondar para calcular a corrente-limite.

---

### Alínea b) — Intensidade máxima da corrente

#### 🟧 [4] Determinar a corrente-limite

**Fórmulas originais — Formulário, p. 1:**

$$P=VI\qquad V=RI\qquad R=\rho\frac lA$$

Justificação: potência dissipada inferior a 3,0 W/m ✅ (4), resistência [3]; hipóteses (X), (Y), (Z).

Substituindo $V=RI$ em $P=VI$ e dividindo por $l$:

$$\frac Pl=\frac{RI^2}{l}=r_lI^2$$

A igualdade define o limiar. Isolamos a intensidade, que é não negativa:

$$p_{lim}=r_lI_{lim}^2\quad\Rightarrow\quad I_{lim}=\sqrt{\frac{p_{lim}}{r_l}}$$

| Símbolo | Unidade SI | Unidade usada | Valor e origem |
|---|---|---|---|
| $P$ | W | W | 3,0 para 1 m no limiar, ✅ (4), (L) |
| $V$ | V | V | Desconhecida; eliminada |
| $R$ | $\Omega$ | $\Omega$ | $1,671173054\ldots\times10^{-3}$ para 1 m [3], (L) |
| $l$ | m | m | 1 (L); cancela-se |
| $\rho$ | $\Omega\cdot\mathrm m$ | $\Omega\cdot\mathrm m$ | $1,72\times10^{-8}$ ✅ (2); incorporada em [3] |
| $A$ | $\mathrm{m^2}$ | $\mathrm{m^2}$ | [2]; incorporada em [3] |
| $r_l$ | $\Omega/\mathrm m$ | $\Omega/\mathrm m$ | $1,671173054\ldots\times10^{-3}$ [3] |
| $p_{lim}$ | W/m | W/m | 3,0 ✅ (4) |
| $I_{lim}$ | A | A | A calcular [4] |

**Substituição:**

$$I_{lim}=\sqrt{\frac{3,0\ \mathrm{W/m}}{1,671173054\ldots\times10^{-3}\ \Omega/\mathrm m}}$$

**Cálculos:**

$$I_{lim}=\sqrt{1795,146225\ldots\ \mathrm{A^2}}=42,369165975\ldots\ \mathrm A$$

A unidade dentro da raiz é $\mathrm W/\Omega=\mathrm{A^2}$ porque $\mathrm W=\mathrm V\cdot\mathrm A$ e $\Omega=\mathrm V/\mathrm A$.

Como o enunciado exige potência **inferior** a 3,0 W/m, a condição rigorosa é:

$$0\le I<42,369165975\ldots\ \mathrm A$$

Não há um máximo atingível numa desigualdade estrita: o valor calculado é o limite superior. Se se admitir igualdade na potência, o limite pode ser atingido.

**Resposta final b) — [4]:**

$$\boxed{I_{lim}\approx42,4\ \mathrm A\quad\text{(valor-limite arredondado)}}$$

**Professor:** coincide com 42,4 A. Se for necessário escolher uma corrente a uma casa decimal que cumpra estritamente o limite, 42,3 A é admissível; 42,4 A ultrapassa ligeiramente o limite matemático. Próximo passo: dimensionar outro fio de cobre para 100 A.

---

### Alínea c) — Diâmetro mínimo para 100 A

#### 🟧 [5] Determinar a secção transversal mínima

**Fórmulas originais — Formulário, p. 1:**

$$P=VI\qquad V=RI\qquad R=\rho\frac lA$$

Justificação: mesmo material ✅ (2), corrente de 100 A ✅ (5), dissipação de 3,0 W/m ✅ (6). Hipóteses (X), (Y), (Z), (W).

Substituindo e dividindo pelo comprimento:

$$p_l=\frac{\rho I^2}{A}$$

Para corrente e resistividade fixas, quanto maior a área, menor a dissipação. A área mínima resulta da igualdade no limite:

$$p_c=\frac{\rho I_c^2}{A_{min}}\quad\Rightarrow\quad A_{min}=\frac{\rho I_c^2}{p_c}$$

| Símbolo | Unidade SI | Unidade usada | Valor e origem |
|---|---|---|---|
| $P$ | W | W | 3,0 para 1 m ✅ (6), (L) |
| $V$ | V | V | Desconhecida; eliminada |
| $R$ | $\Omega$ | $\Omega$ | Desconhecida; substituída por $\rho l/A$ |
| $l$ | m | m | 1 (L); cancela-se |
| $\rho$ | $\Omega\cdot\mathrm m$ | $\Omega\cdot\mathrm m$ | $1,72\times10^{-8}$ ✅ (2), (Y) |
| $I_c$ | A | A | 100 ✅ (5) |
| $p_c$ | W/m | W/m | 3,0 ✅ (6) |
| $A_{min}$ | $\mathrm{m^2}$ | $\mathrm{m^2}$ | A calcular [5] |

**Substituição:**

$$A_{min}=\frac{(1,72\times10^{-8}\ \Omega\cdot\mathrm m)(100\ \mathrm A)^2}{3,0\ \mathrm{W/m}}$$

**Cálculos:**

$$A_{min}=\frac{1,72\times10^{-8}\times10^4}{3,0}\ \mathrm{m^2}$$

**Resultado [5]:**

$$\boxed{A_{min}=5,733333333\ldots\times10^{-5}\ \mathrm{m^2}}$$

A área é superior à do fio original [2], como seria de esperar para transportar uma corrente maior com a mesma dissipação limite. Próximo passo: obter o diâmetro a partir desta área.

#### 🟧 [6] Determinar o diâmetro mínimo

**Relação geométrica:** $A=\pi r^2=\pi d^2/4$ (X). Isolando o diâmetro positivo:

$$4A_{min}=\pi d_{min}^2\quad\Rightarrow\quad d_{min}=\sqrt{\frac{4A_{min}}{\pi}}$$

| Símbolo | Unidade SI | Unidade usada | Valor e origem |
|---|---|---|---|
| $A_{min}$ | $\mathrm{m^2}$ | $\mathrm{m^2}$ | $5,733333333\ldots\times10^{-5}$ [5] |
| $d_{min}$ | m | m e mm | A calcular [6] |
| $r$ | m | m | $d_{min}/2$; substituído algebricamente |
| $\pi$ | — | — | Constante matemática |

**Substituição:**

$$d_{min}=\sqrt{\frac{4\times5,733333333\ldots\times10^{-5}\ \mathrm{m^2}}{\pi}}$$

**Cálculos:**

$$d_{min}=8,543949159\ldots\times10^{-3}\ \mathrm m$$

Conversão: $1\ \mathrm m=10^3\ \mathrm{mm}$.

$$d_{min}=8,543949159\ldots\times10^{-3}\times10^3\ \mathrm{mm}=8,543949159\ldots\ \mathrm{mm}$$

**Resposta final c) — [6]:**

$$\boxed{d_{min}\approx8,5\ \mathrm{mm}\quad\text{(resultado arredondado de exame)}}$$

**Professor:** coincide. Para dimensionar respeitando o limite sem o ultrapassar, o diâmetro deve ser igual ou superior ao limiar não arredondado (aproximadamente 8,544 mm). Se for necessário escolher a uma casa decimal, 8,6 mm respeita o limite no modelo; 8,5 mm é apenas o arredondamento convencional.

---

## 7. Verificação e interpretação

### Unidades

| Grandeza | Operação dimensional | Unidade final |
|---|---|---|
| Área | $\mathrm m\times\mathrm m$ | $\mathrm{m^2}$ |
| Resistência linear | $(\Omega\cdot\mathrm m)/\mathrm{m^2}$ | $\Omega/\mathrm m$ |
| Potência linear | $(\Omega/\mathrm m)\mathrm{A^2}$ | W/m |
| Corrente-limite | $\sqrt{(\mathrm{W/m})/(\Omega/\mathrm m)}$ | A |
| Área mínima | $(\Omega\cdot\mathrm m)\mathrm{A^2}/(\mathrm{W/m})$ | $\mathrm{m^2}$ |
| Diâmetro | $\sqrt{\mathrm{m^2}}$ | m |

### Substituição nas fórmulas originais

Em a), $R=\rho l/A$ com $l=1\ \mathrm m$, $\rho$ ✅ (2) e $A$ [2] confirma $R=0,001671173054\ldots\ \Omega$. Dividir por 1 m confirma [3].

Em b), $P=VI$, $V=RI$ (formulário p. 1), com $I$ [4], $R$ [3] para 1 m e $l$ (L):

$$\frac Pl=\frac{(RI)I}{l}=1,671173054\ldots\times10^{-3}(42,369165975\ldots)^2\ \mathrm{W/m}=3,0\ \mathrm{W/m}$$

Em c), usando [5] e ✅ (2), a resistência por metro deduzida de $R=\rho l/A$ é:

$$\frac Rl=\frac{1,72\times10^{-8}}{5,733333333\ldots\times10^{-5}}=3,0\times10^{-4}\ \Omega/\mathrm m$$

Com $P=VI$ e $V=RI$, $I_c=100\ \mathrm A$ ✅ (5):

$$\frac Pl=\frac Rl I_c^2=(3,0\times10^{-4})(100)^2\ \mathrm{W/m}=3,0\ \mathrm{W/m}$$

Se usássemos literalmente 8,5 mm, a dissipação seria cerca de 3,03 W/m. Daí a necessidade de não arredondar para baixo um mínimo de dimensionamento.

### Coerência física

A resistência diminui quando a área aumenta. A potência cresce com o quadrado da corrente, para resistência constante. Logo, para transportar maior corrente com a mesma potência por metro, é necessário aumentar o diâmetro. Os resultados não dependem do sentido da corrente, nem do comprimento escolhido para a normalização. A temperatura constante é uma hipótese do modelo, não uma conclusão experimental.

## 8. Resumo para o exame

| Questão | Resposta |
|---|---|
| Matéria? | «Resistividade», «diâmetro», «resistência por metro», «potência dissipada»: resistência de um condutor e efeito de Joule. |
| Fórmulas? | $R=\rho l/A$, $V=RI$ e $P=VI$ (formulário p. 1); deduzir $R/l=\rho/A$ e $P/l=\rho I^2/A$. |
| Hipóteses? | Secção circular uniforme, resistividade a 20 °C constante, condutor óhmico. |
| a) [3] | $1,67\times10^{-3}\ \Omega/\mathrm m$. |
| b) [4] | $I_{lim}\approx42,4\ \mathrm A$; condição estrita $I<42,369165975\ldots\ \mathrm A$. |
| c) [6] | $d_{min}\approx8,5\ \mathrm{mm}$; limiar não arredondado $8,543949159\ldots\ \mathrm{mm}$. |
| O que memorizar? | Converter o diâmetro antes de elevar ao quadrado; não confundir raio e diâmetro; distinguir resistividade de resistência, W de W/m; combinar lei de Ohm e potência. |

**Estratégia de exame:** identificar as unidades pedidas, procurar as fórmulas no formulário, deduzir as relações por metro, substituir em SI e arredondar só no fim. Quando houver um limite estrito ou um mínimo de dimensionamento, indicar a desigualdade.

## 9. Ficheiros e visualização

O ZIP inclui este Markdown e os esquemas PNG e JPEG. Extrair tudo para a mesma pasta; abrir o Markdown no VS Code e pressionar **Ctrl + Shift + V**. O caminho da imagem é relativo. O visualizador na instalação do utilizador não é diretamente testável neste ambiente.
