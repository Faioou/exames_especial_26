![alt text](image-20.png)
![alt text](image-19.png)
## 1. ESBOÇO VISUAL — O que tenho, onde está e o que procuro?

![Esboço visual — exercício P.5, época normal 2024](P5_Epoca_Normal_2024_Agua_Gelo_Garrafa_Esquema.png)

**A imagem representa as três situações:**

- **a)** `250 g` de água a `25 °C` recebem gelo inicialmente a `−20 °C`. **Pergunta:** massa de gelo `m_gelo = ? [2]` para se atingir `0 °C`.
- **b)** parede da garrafa: **vidro externo (1 mm) → ar (5 mm) → vidro interno (1 mm)**. Na camada de ar, o modelo considera **condução e convecção em simultâneo**. **Pergunta:** `R_total = ? [8]`, para `A = 1 cm²`.
- **c)** exterior a `28 °C`, interior a `0 °C`. **Perguntas:** `(dT/dx)_vidro interno = ? [12]` e `(dT/dx)_vidro externo = ? [13]`. O calor atravessa a parede **do exterior quente para o interior frio**.

---

## 2. FUNDAMENTAÇÃO FÍSICA A PARTIR DO ENUNCIADO

### 2.1. Excertos literais, referências e consequências

| Excerto literal do enunciado | Significado físico, símbolos e dados | Consequência para a fórmula |
|---|---|---|
| «¼ litro de água engarrafada (250 g de massa de água quase pura)» | ✅ **(1)** `m_água = 250 g`. O enunciado fornece diretamente a massa; não é necessário calculá-la pelo volume. | É necessária em `Q = cmΔT`. |
| «que se encontra a 25 °C» | ✅ **(2)** `t_água,inicial = 25 °C`. | Permite obter o arrefecimento da água até à temperatura final. |
| «junta gelo que se encontra à temperatura de −20 °C» | ✅ **(3)** `t_gelo,inicial = −20 °C`. | O gelo precisa primeiro de aquecer até `0 °C` pela fórmula `Q = cmΔT`. |
| «para que a temperatura final seja de 0 °C» | ✅ **(4)** `t_final = 0 °C`. | A água arrefece 25 K e o gelo aquece 20 K antes de fundir. |
| «Calor específico da água: 4190 J/(kg·K)» | ✅ **(5)** `c_água = 4190 J/(kg·K)`. | Permite calcular o calor libertado pela água. |
| «Calor específico do gelo: 2100 J/(kg·K)» | ✅ **(6)** `c_gelo = 2100 J/(kg·K)`. | Permite calcular o calor necessário para aquecer o gelo. |
| «Calor latente do gelo: 3,34×10⁵ J/kg» | ✅ **(7)** `L_f = 3,34×10⁵ J/kg`. | O gelo precisa desta energia adicional por kg para fundir a `0 °C`: `Q = mL_f`. |
| «camada de vidro com 1 mm de espessura [...] camada de ar com 5 mm [...] vidro com 1 mm» | ✅ **(8)** `d_v = 1 mm` em cada placa; ✅ **(9)** `d_ar = 5 mm`. | São as espessuras necessárias em `R = Δx/(kA)`; as camadas atravessadas sucessivamente estão em série. |
| «condutividade térmica do vidro: 0,79 W/(m·K)» | ✅ **(10)** `k_v = 0,79 W/(m·K)`. | Calcula-se a resistência de cada camada de vidro. |
| «condutividade térmica do ar: 0,023 W/(m·K)» | ✅ **(11)** `k_ar = 0,023 W/(m·K)`. | Calcula-se a resistência correspondente à condução no ar. |
| «coeficiente de transferência de calor do ar: 25 W/(m²·K)» | ✅ **(12)** `h = 25 W/(m²·K)`. | Calcula-se a resistência correspondente à convecção no ar. |
| «condução e convecção simultaneamente» | A camada de ar admite dois mecanismos, não apenas um. | **Neste modelo simplificado**, as respetivas taxas somam-se para a mesma diferença de temperatura; os mecanismos equivalem a ramos térmicos em paralelo. |
| «resistência térmica de 1 cm² de área» | ✅ **(13)** `A = 1 cm²`. | É a área usada em todas as resistências da alínea b). Tem de ser convertida para m². |
| «temperatura exterior envolvente [...] 28 °C» | ✅ **(14)** `t_ext = 28 °C`. | Em conjunto com a temperatura interior, permite calcular a taxa de calor na alínea c). |
| «água, já a 0 °C» | ✅ **(15)** `t_int = 0 °C`. | Define a temperatura do lado interior na alínea c). |
| «gradiente de temperatura, dT/dx [...] camada de vidro interna [...] diferente no vidro da camada externa?» | As incógnitas são dois gradientes, com unidade `K/m`. | Utilizamos a expressão diferencial de condução do formulário, verificando o sentido e o sinal. |

**Porque não utilizamos outras fórmulas?** Na alínea a), há **arrefecimento sem mudança de fase da água** e **aquecimento + fusão do gelo**. Nas alíneas b) e c), há **camadas e mecanismos térmicos**; não se trata de calcular calor específico nem calor latente.

### 2.2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | A mistura da alínea a) está termicamente isolada; despreza-se o calor absorvido pela garrafa. | Trata-se de uma garrafa térmica, sem dados da sua capacidade térmica. | Para igualar a energia libertada pela água à recebida pelo gelo. |
| **(Y)** | A massa procurada é a necessária para o gelo **aquecer até 0 °C e fundir completamente**, deixando a mistura a 0 °C. | Assim obtemos uma massa determinada a partir dos dados. | Para utilizar ambas as parcelas `m c_gelo·20 + mL_f`. **Sem esta condição, poderia sobrar gelo e a massa não seria única.** |
| **(Z)** | Nas alíneas b) e c), considera-se condução unidimensional estacionária através das placas, sem resistências de contacto adicionais. | São dadas espessuras, condutividades e uma área de secção. | Para aplicar as resistências de condução e igualar a taxa total através das camadas em série. |
| **(W)** | No ar, a condução e a convecção são tratadas como contribuições independentes, ambas sob a mesma `ΔT` entre as faces. | O enunciado diz «simultaneamente» e fornece tanto `k_ar` como `h`. | Para combinar as condutâncias em **paralelo**. É uma **idealização**, não uma descrição completa da circulação real do ar. |
| **(V)** | Na alínea c), `28 °C` e `0 °C` são as temperaturas nas faces exteriores do conjunto de camadas, desprezando resistências térmicas superficiais adicionais. | O problema não fornece os coeficientes necessários para as calcular. | Para aplicar `ΔT_total = 28 K` diretamente ao conjunto. |
| **(U)** | Ambas as placas de vidro têm o mesmo `k_v` e a mesma área de passagem de calor. | O enunciado fornece a mesma espessura e uma única condutividade do vidro. | Para justificar a igualdade dos **módulos** dos gradientes nas duas placas. |

**Observação importante:** o regime estacionário não é explicitamente enunciado em b) ou c). É uma hipótese usada para poder falar de uma resistência total e de um perfil de temperatura fixo.

---

## 3. FÓRMULAS DO FORMULÁRIO, UNIDADES SI E MAPA DAS INCÓGNITAS

Todas as expressões físicas originais seguintes constam do **`Formulário.pdf`, página 2**. As igualdades de balanço e associação são **deduções**, identificadas como tal.

### 3.1. Calor sensível — fórmula original

$$
\boxed{Q=cm\Delta T}
$$

**Justificação:** (1), (2), (4), (5) para a água; (3), (4), (6) para o gelo. Sob (X), a água liberta energia e o gelo recebe-a.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `Q` | Energia térmica transferida | `J` |
| `c` | Calor específico | `J/(kg·K)` |
| `m` | Massa | `kg` |
| `ΔT` | Variação `T_final − T_inicial` | `K` |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem / referência |
|---|---|---|---|
| `Q_água` | `J` | `J` | 🟧 **[1]** a calcular; valor negativo com a convenção `final − inicial` |
| `Q_gelo,aquec` | `J` | `J` | Ainda depende de `m_gelo = ? [2]` |
| `c_água` | `J/(kg·K)` | a mesma | ✅ (5) `4190` |
| `c_gelo` | `J/(kg·K)` | a mesma | ✅ (6) `2100` |
| `m_água` | `kg` | `kg` | ✅ (1), convertido de `250 g` |
| `m_gelo` | `kg` | `kg` | 🟧 **[2]** a calcular |
| `ΔT_água` | `K` | `K` | ✅ (2) e (4), `0 − 25 = −25 K` |
| `ΔT_gelo` | `K` | `K` | ✅ (3) e (4), `0 − (−20) = +20 K` |

### 3.2. Calor latente de fusão — fórmula original

$$
\boxed{Q=m\lambda}
$$

**Justificação:** (7) e a hipótese (Y): o gelo funde a `0 °C`, sem variar de temperatura durante a mudança de fase.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `Q` | Energia de mudança de estado | `J` |
| `m` | Massa do gelo que funde | `kg` |
| `λ = L_f` | Calor latente de fusão | `J/kg` |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem / referência |
|---|---|---|---|
| `Q_fusão` | `J` | `J` | Depende de **[2]** |
| `m` | `kg` | `kg` | 🟧 **[2]** a calcular |
| `λ` | `J/kg` | a mesma | ✅ (7) `3,34×10⁵` |

### 3.3. Condução térmica e resistência — fórmulas originais

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
\qquad
\boxed{R=\frac{\Delta x}{kA}}
$$

**Justificação:** (8)–(11) e (13) fornecem as espessuras, condutividades e área. As camadas estão em série sob (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `q` | Taxa de transferência de calor | `W` |
| `k` | Condutividade térmica | `W/(m·K)` |
| `A` | Área transversal de passagem do calor | `m²` |
| `ΔT` | Diferença de temperatura | `K` |
| `Δx` | Espessura | `m` |
| `R` | Resistência térmica | `K/W` |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem / referência |
|---|---|---|---|
| `q` | `W` | `W` | 🟧 **[10]**, a calcular apenas em c) |
| `k_v` | `W/(m·K)` | a mesma | ✅ (10) `0,79` |
| `k_ar` | `W/(m·K)` | a mesma | ✅ (11) `0,023` |
| `A` | `m²` | `m²` | 🟧 **[3]**, converter ✅ (13) |
| `ΔT` | `K` | `K` | 🟧 **[9]**, calcular em c) |
| `Δx_v` | `m` | `m` | ✅ (8), `1 mm /1000 = 0,001 m` |
| `Δx_ar` | `m` | `m` | ✅ (9), `5 mm /1000 = 0,005 m` |
| `R_v` | `K/W` | `K/W` | 🟧 **[4]**, a calcular por vidro |
| `R_ar,cond` | `K/W` | `K/W` | 🟧 **[5]**, a calcular |

**Relação deduzida:** das duas fórmulas originais, `q = ΔT/R`, para o **módulo** da taxa de calor.

### 3.4. Convecção térmica — fórmulas originais

$$
\boxed{q=hA\Delta T}
\qquad
\boxed{R=\frac{1}{hA}}
$$

**Justificação:** (12), (13) e a indicação de convecção em simultâneo na camada de ar; hipótese (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `q` | Taxa de calor por convecção | `W` |
| `h` | Coeficiente de transferência convectiva | `W/(m²·K)` |
| `A` | Área | `m²` |
| `ΔT` | Diferença de temperatura | `K` |
| `R` | Resistência convectiva | `K/W` |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem / referência |
|---|---|---|---|
| `q_ar,conv` | `W` | `W` | Não pedido separadamente; não é preciso calcular |
| `h` | `W/(m²·K)` | a mesma | ✅ (12) `25` |
| `A` | `m²` | `m²` | 🟧 **[3]** |
| `ΔT_ar` | `K` | `K` | Não é necessário conhecer na alínea b) |
| `R_ar,conv` | `K/W` | `K/W` | 🟧 **[6]**, a calcular |

### 3.5. Gradiente térmico — fórmula original

Na forma diferencial, o formulário apresenta a relação entre a **taxa de condução** e o **gradiente de temperatura**:

$$
\boxed{q=kA\frac{\partial T}{\partial x}}
$$

A relação é aqui aplicada aos **módulos**; o **sinal do gradiente** será determinado pelo sentido do eixo `x` e pela diminuição de temperatura do exterior para o interior.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `q` | Taxa de condução (com sinal conforme a convenção) | `W` |
| `k` | Condutividade | `W/(m·K)` |
| `A` | Área | `m²` |
| `∂T/∂x` | Gradiente térmico na direção `x` | `K/m` |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem / referência |
|---|---|---|---|
| `q` | `W` | `W` | 🟧 **[10]** (módulo da taxa) |
| `k` | `W/(m·K)` | a mesma | ✅ (10) `0,79` |
| `A` | `m²` | `m²` | 🟧 **[3]** |
| `∂T/∂x` | `K/m` | `K/m` | 🟧 **[12]** interior; 🟧 **[13]** exterior |

---

## 4. TABELAS POR OBJETO E CONVERSÕES

### 4.1. Água inicial

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Massa | `m_água` | ✅ (1) `250 g` | `250/1000` | `0,250 kg` |
| Temperatura inicial | `t_ai` | ✅ (2) | Sem conversão | `25 °C` |
| Temperatura final | `t_f` | ✅ (4) | Sem conversão | `0 °C` |
| Variação | `ΔT_água` | ✅ (2) e (4) | `0−25` | `−25 K` |
| Calor específico | `c_água` | ✅ (5) | Sem conversão | `4190 J/(kg·K)` |
| Energia cedida | `Q_água` | — | Fórmula de calor sensível | 🟧 **[1]** a calcular |

### 4.2. Gelo inicial e gelo fundido

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Massa | `m_gelo` | Incógnita | Balanço energético | 🟧 **[2]** a calcular |
| Temperatura inicial | `t_gi` | ✅ (3) | Sem conversão | `−20 °C` |
| Temperatura de fusão | `t_f` | ✅ (4) e hipótese (Y) | — | `0 °C` |
| Variação antes da fusão | `ΔT_gelo` | ✅ (3) e (4) | `0−(−20)` | `+20 K` |
| Calor específico | `c_gelo` | ✅ (6) | — | `2100 J/(kg·K)` |
| Calor latente | `λ` | ✅ (7) | — | `3,34×10⁵ J/kg` |

### 4.3. Vidro exterior — primeira camada

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Espessura | `d_v,ext` | ✅ (8) `1 mm` | `1/1000` | `0,001 m` |
| Condutividade | `k_v` | ✅ (10) | — | `0,79 W/(m·K)` |
| Área | `A` | ✅ (13) `1 cm²` | 🟧 [3] | A calcular |
| Resistência | `R_v,ext` | — | Fórmula do formulário | Usa 🟧 [4] |

### 4.4. Caixa de ar — segunda camada

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Espessura | `d_ar` | ✅ (9) `5 mm` | `5/1000` | `0,005 m` |
| Condutividade | `k_ar` | ✅ (11) | — | `0,023 W/(m·K)` |
| Coeficiente convectivo | `h` | ✅ (12) | — | `25 W/(m²·K)` |
| Resistência por condução | `R_ar,cond` | — | `d_ar/(k_ar A)` | 🟧 [5] |
| Resistência por convecção | `R_ar,conv` | — | `1/(h A)` | 🟧 [6] |
| Resistência equivalente do ar | `R_ar,eq` | — | associação paralela deduzida | 🟧 [7] |

### 4.5. Vidro interior — terceira camada

| Grandeza | Símbolo | Dado e referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Espessura | `d_v,int` | ✅ (8) `1 mm` | `1/1000` | `0,001 m` |
| Condutividade | `k_v` | ✅ (10) | — | `0,79 W/(m·K)` |
| Área | `A` | ✅ (13) | 🟧 [3] | A calcular |
| Resistência | `R_v,int` | — | mesma fórmula/dados da camada externa | Usa 🟧 [4], sob (U) |

---

## 5. RESOLUÇÃO PASSO A PASSO

### ALÍNEA a) — Massa de gelo necessária

### 🟧 [1] Energia libertada pela água ao passar de 25 °C para 0 °C

**Objetivo:** obter a energia disponível para aquecer e fundir o gelo.

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
Q=cm\Delta T
$$

| Símbolo | Valor e origem |
|---|---|
| `Q_água` | 🟧 [1], a calcular, em `J` |
| `c_água` | `4190 J/(kg·K)` — ✅ (5) |
| `m_água` | `0,250 kg` — ✅ (1) convertido |
| `ΔT_água` | `−25 K` — ✅ (2) e (4) |

**Substituição com unidades:**

$$
Q_{\mathrm{água}}=
4190\,\frac{\mathrm J}{\mathrm{kg\cdot K}}
\times0,250\,\mathrm{kg}\times(-25\,\mathrm K)
$$

**Cálculo:**

$$
Q_{\mathrm{água}}=-26\,187,5\;\mathrm J
$$

$$
\boxed{[1]\quad |Q_{\mathrm{água}}|=26\,187,5\;\mathrm J}
$$

O sinal **negativo** indica que a água **perde** energia. Para o balanço seguinte utilizamos o módulo, `26 187,5 J`.

**Próximo passo:** determinar que massa de gelo pode receber essa energia, primeiro para aquecer e depois para fundir.

### 🟧 [2] Massa de gelo necessária para atingir 0 °C

**Objetivo:** responder à alínea a).

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
Q=cm\Delta T
\qquad\text{e}\qquad
Q=m\lambda
$$

**Justificação antes da igualdade:** sob **(X)**, a energia perdida pela água é recebida pelo gelo; sob **(Y)**, esta energia é usada para **aquecer de −20 °C a 0 °C** e **fundir completamente o gelo**.

**Relação de balanço deduzida:**

$$
|Q_{\mathrm{água}}|=
Q_{\mathrm{gelo,aquec}}+Q_{\mathrm{gelo,fusão}}
$$

Aplicando as duas fórmulas originais:

$$
26\,187,5=
m_{\mathrm{gelo}}c_{\mathrm{gelo}}\Delta T_{\mathrm{gelo}}
+m_{\mathrm{gelo}}\lambda
$$

| Símbolo | Valor e origem |
|---|---|
| `m_gelo` | 🟧 [2] — a calcular, em `kg` |
| `|Q_água|` | `26 187,5 J` — 🟧 [1] |
| `c_gelo` | `2100 J/(kg·K)` — ✅ (6) |
| `ΔT_gelo` | `+20 K` — ✅ (3) e (4) |
| `λ` | `3,34×10⁵ J/kg` — ✅ (7) |

**Substituição:**

$$
26\,187,5=m_{\mathrm{gelo}}(2100\times20)
+m_{\mathrm{gelo}}(3,34\times10^5)
$$

**Cálculos — colocar a massa em evidência:**

$$
26\,187,5=m_{\mathrm{gelo}}(42\,000+334\,000)
$$

$$
26\,187,5=m_{\mathrm{gelo}}\times376\,000
$$

$$
m_{\mathrm{gelo}}=\frac{26\,187,5}{376\,000}
=0,0696476\;\mathrm{kg}
$$

Convertendo para gramas:

$$
0,0696476\times1000=69,6476\;\mathrm g
$$

$$
\boxed{[2]\quad m_{\mathrm{gelo}}\approx69,6\;\mathrm g}
$$

**Resposta da alínea a):** aproximadamente **69,6 g de gelo a −20 °C**, sob as hipóteses **(X)** e **(Y)**.

---

### ALÍNEA b) — Resistência térmica para 1 cm²

### 🟧 [3] Converter a área de 1 cm² para m²

**Objetivo:** usar a mesma área coerente em todas as resistências.

**Relação de unidades:**

$$
1\;\mathrm{cm}=10^{-2}\;\mathrm m
$$

**Valores e origem:** `A = 1 cm²`, ✅ **(13)**.

**Conversão correta de área (é necessário elevar o fator ao quadrado):**

$$
A=1\;\mathrm{cm}^2=(10^{-2}\;\mathrm m)^2
$$

$$
\boxed{[3]\quad A=10^{-4}\;\mathrm{m}^2}
$$

**Próximo passo:** calcular a resistência de cada vidro, da condução no ar e da convecção no ar.

### 🟧 [4] Resistência térmica de uma placa de vidro

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
$$

| Símbolo | Valor e origem |
|---|---|
| `R_v` | 🟧 [4] — a calcular, em `K/W` |
| `Δx_v` | `0,001 m` — ✅ (8) convertido |
| `k_v` | `0,79 W/(m·K)` — ✅ (10) |
| `A` | `10⁻⁴ m²` — 🟧 [3] |

**Substituição e cálculo:**

$$
R_v=\frac{0,001}{0,79\times10^{-4}}
=\frac{0,001}{0,000079}
$$

$$
\boxed{[4]\quad R_v=12,6582\;\mathrm{K/W}}
$$

Este valor aplica-se às duas placas, por **(U)**: `R_v,ext = R_v,int = R_v`.

### 🟧 [5] Resistência da condução na camada de ar

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
$$

| Símbolo | Valor e origem |
|---|---|
| `R_ar,cond` | 🟧 [5] — a calcular |
| `Δx_ar` | `0,005 m` — ✅ (9) convertido |
| `k_ar` | `0,023 W/(m·K)` — ✅ (11) |
| `A` | `10⁻⁴ m²` — 🟧 [3] |

**Substituição:**

$$
R_{\mathrm{ar,cond}}=\frac{0,005}{0,023\times10^{-4}}
$$

**Cálculo:**

$$
\boxed{[5]\quad R_{\mathrm{ar,cond}}=2173,9130\;\mathrm{K/W}}
$$

### 🟧 [6] Resistência da convecção na camada de ar

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
R=\frac{1}{hA}
$$

| Símbolo | Valor e origem |
|---|---|
| `R_ar,conv` | 🟧 [6] — a calcular |
| `h` | `25 W/(m²·K)` — ✅ (12) |
| `A` | `10⁻⁴ m²` — 🟧 [3] |

**Substituição:**

$$
R_{\mathrm{ar,conv}}=\frac{1}{25\times10^{-4}}
$$

**Cálculo:**

$$
\boxed{[6]\quad R_{\mathrm{ar,conv}}=400\;\mathrm{K/W}}
$$

### 🟧 [7] Resistência equivalente da camada de ar

**Objetivo:** combinar condução e convecção simultâneas sob **(W)**.

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad\text{e}\qquad q=hA\Delta T
$$

Para a **mesma diferença de temperatura** entre as faces da caixa de ar:

$$
q_{\mathrm{ar}}=q_{\mathrm{cond}}+q_{\mathrm{conv}}
$$

Da substituição das duas fórmulas:

$$
q_{\mathrm{ar}}=\left(\frac{k_{\mathrm{ar}}A}{d_{\mathrm{ar}}}+hA\right)\Delta T_{\mathrm{ar}}
$$

Ao escrever `q_ar = ΔT_ar/R_ar,eq`, **deduzimos**, sem introduzir outra lei:

$$
\frac{1}{R_{\mathrm{ar,eq}}}=
\frac{1}{R_{\mathrm{ar,cond}}}+
\frac{1}{R_{\mathrm{ar,conv}}}
$$

| Símbolo | Valor e origem |
|---|---|
| `R_ar,eq` | 🟧 [7] — a calcular |
| `R_ar,cond` | `2173,9130 K/W` — 🟧 [5] |
| `R_ar,conv` | `400 K/W` — 🟧 [6] |

**Substituição e cálculo, usando valores não arredondados:**

$$
\frac{1}{R_{\mathrm{ar,eq}}}=
\frac{1}{2173,9130}+\frac{1}{400}
$$

$$
\frac{1}{R_{\mathrm{ar,eq}}}=0,00046+0,00250=0,00296\;\mathrm{W/K}
$$

$$
\boxed{[7]\quad R_{\mathrm{ar,eq}}=\frac{1}{0,00296}=337,8378\;\mathrm{K/W}}
$$

### 🟧 [8] Resistência equivalente de toda a parede

**Objetivo:** responder à alínea b).

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA},\qquad
q=kA\frac{\Delta T}{\Delta x},\qquad
q=hA\Delta T
$$

Sob **(Z)**, as **duas placas de vidro e a camada de ar equivalente** estão em série. Para a mesma taxa de calor, as diferenças de temperatura somam-se; daí:

$$
R_{\mathrm{total}}=R_{v,\mathrm{ext}}+R_{\mathrm{ar,eq}}+R_{v,\mathrm{int}}
$$

| Símbolo | Valor e origem |
|---|---|
| `R_total` | 🟧 [8] — a calcular |
| `R_v,ext` | `12,6582 K/W` — 🟧 [4] |
| `R_ar,eq` | `337,8378 K/W` — 🟧 [7] |
| `R_v,int` | `12,6582 K/W` — 🟧 [4] |

**Substituição:**

$$
R_{\mathrm{total}}=12,6582+337,8378+12,6582
$$

**Cálculo com precisão interna conservada:**

$$
\boxed{[8]\quad R_{\mathrm{total}}=363,1543\;\mathrm{K/W}}
$$

**Resposta da alínea b):**

$$
\boxed{R_{\mathrm{total}}\approx363,15\;\mathrm{K/W}\quad\text{(para }1\;\mathrm{cm}^2\text{)}}
$$

A resistência tem unidade **K/W**, não `W/(m·K)` (esta última pertence à condutividade).

---

### ALÍNEA c) — Gradientes de temperatura nas duas placas de vidro

Definimos o **eixo `x` do exterior para o interior**. O exterior está mais quente (`28 °C`) do que o interior (`0 °C`). Portanto, ao avançar segundo `+x`, a temperatura **diminui** e o gradiente é **negativo**.

### 🟧 [9] Diferença total de temperatura

**Fórmula física de referência — `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

A diferença de temperatura que faz atravessar o calor pela parede é o valor **quente − frio**:

| Símbolo | Valor e origem |
|---|---|
| `ΔT_total` | 🟧 [9] — a calcular |
| `t_ext` | `28 °C` — ✅ (14) |
| `t_int` | `0 °C` — ✅ (15) |

**Substituição:**

$$
\Delta T_{\mathrm{total}}=28-0
$$

$$
\boxed{[9]\quad\Delta T_{\mathrm{total}}=28\;\mathrm K}
$$

### 🟧 [10] Taxa de calor através da secção de 1 cm²

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad\text{e}\qquad
R=\frac{\Delta x}{kA}
$$

Destas resulta `q = ΔT/R`, para o módulo da taxa de calor.

| Símbolo | Valor e origem |
|---|---|
| `q_total` | 🟧 [10] — a calcular |
| `ΔT_total` | `28 K` — 🟧 [9] |
| `R_total` | `363,1543 K/W` — 🟧 [8] |

**Substituição:**

$$
q_{\mathrm{total}}=\frac{28\;\mathrm K}{363,1543\;\mathrm{K/W}}
$$

**Cálculo:**

$$
\boxed{[10]\quad q_{\mathrm{total}}\approx0,0771022\;\mathrm W}
$$

Este é o **módulo** da taxa de calor que atravessa **cada placa de vidro** em regime estacionário, sob **(Z)**. A taxa por unidade de área é:

$$
\frac{q}{A}=\frac{0,0771022}{10^{-4}}
\approx771,02\;\mathrm{W/m^2}
$$

### 🟧 [11] Queda de temperatura numa das placas de vidro

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Relação deduzida (módulos): `ΔT_vidro = q R_vidro`.

| Símbolo | Valor e origem |
|---|---|
| `ΔT_vidro` | 🟧 [11] — a calcular |
| `q` | `0,0771022 W` — 🟧 [10] |
| `R_vidro` | `12,6582 K/W` — 🟧 [4] |

**Substituição e cálculo:**

$$
\Delta T_{\mathrm{vidro}}=0,0771022\times12,6582
$$

$$
\boxed{[11]\quad|\Delta T_{\mathrm{vidro}}|\approx0,97598\;\mathrm K}
$$

Como as duas placas são iguais e têm a mesma taxa de calor, a queda de temperatura tem o **mesmo módulo** nas duas.

### 🟧 [12] Gradiente da camada de vidro INTERNA

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\partial T}{\partial x}
$$

Usamo-la para o **módulo** e determinamos o sinal pelo sentido do eixo. Com o eixo `+x` do exterior para o interior, a temperatura diminui, logo o gradiente é negativo.

| Símbolo | Valor e origem |
|---|---|
| `(dT/dx)_int` | 🟧 [12] — a calcular, em `K/m` |
| `|ΔT_vidro|` | `0,97598 K` — 🟧 [11] |
| `Δx_vidro` | `0,001 m` — ✅ (8) convertido |
| `q` | `0,0771022 W` — 🟧 [10] |
| `k_v` | `0,79 W/(m·K)` — ✅ (10) |
| `A` | `10⁻⁴ m²` — 🟧 [3] |

**Substituição**, pela definição do gradiente e pela condução do formulário:

$$
\left|\frac{dT}{dx}\right|_{\mathrm{vidro,int}}
=\frac{q}{k_vA}
=\frac{0,0771022}{0,79\times10^{-4}}
$$

**Cálculo:**

$$
\left|\frac{dT}{dx}\right|=975,977\;\mathrm{K/m}
$$

**Sinal:** como a temperatura **desce** quando `x` aumenta:

$$
\boxed{[12]\quad\left(\frac{dT}{dx}\right)_{\mathrm{vidro,int}}
\approx-975,98\;\mathrm{K/m}}
$$

### 🟧 [13] Gradiente da camada de vidro EXTERNA

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\partial T}{\partial x}
$$

| Símbolo | Valor e origem |
|---|---|
| `(dT/dx)_ext` | 🟧 [13] — a calcular, em `K/m` |
| `q` | `0,0771022 W` — 🟧 [10] |
| `k_v` | `0,79 W/(m·K)` — ✅ (10) |
| `A` | `10⁻⁴ m²` — 🟧 [3] |
| `Δx_vidro` | `0,001 m` — ✅ (8) |

**Substituição:**

$$
\left|\frac{dT}{dx}\right|_{\mathrm{vidro,ext}}
=\frac{0,0771022}{0,79\times10^{-4}}
$$

**Cálculo e sinal (mesmo eixo):**

$$
\boxed{[13]\quad\left(\frac{dT}{dx}\right)_{\mathrm{vidro,ext}}
\approx-975,98\;\mathrm{K/m}}
$$

**Resposta da alínea c):** os gradientes nas duas placas de vidro são **iguais**:

$$
\boxed{\left(\frac{dT}{dx}\right)_{\mathrm{int}}
=\left(\frac{dT}{dx}\right)_{\mathrm{ext}}
\approx-9,76\times10^2\;\mathrm{K/m}}
$$

O sinal **negativo** depende da escolha do eixo: adotámos `+x` do exterior para o interior. Se escolhermos o eixo inverso, ambos os gradientes mudam de sinal, mas mantêm **igual módulo**.

**Justificação:** as duas placas têm a mesma condutividade `k_v` e a mesma área `A`; em regime estacionário, o módulo da taxa que atravessa cada uma é o mesmo. Pela expressão de condução do formulário, `|dT/dx| = q/(k_v A)` tem, por isso, o mesmo valor nos dois vidros.

---

## 6. VERIFICAÇÃO E INTERPRETAÇÃO

### 6.1. Verificar a energia da alínea a)

Com a massa obtida:

$$
Q_{\mathrm{aquecer\ gelo}}=0,0696476\times2100\times20
\approx2925,2\;\mathrm J
$$

$$
Q_{\mathrm{fundir\ gelo}}=0,0696476\times334000
\approx23262,3\;\mathrm J
$$

$$
2925,2+23262,3=26\,187,5\;\mathrm J
$$

É exatamente a energia cedida pela água **[1]**. A hipótese (Y) fica coerente com o balanço.

### 6.2. Verificar a resistência e as unidades da alínea b)

$$
[R]=\frac{\mathrm m}{[\mathrm{W/(m\cdot K)}]\,\mathrm{m^2}}
=\mathrm{K/W}
$$

Na camada de ar, a condutância combinada é `0,00296 W/K`, pelo que a resistência equivalente `337,84 K/W` é **menor** do que qualquer uma das duas resistências isoladas (`2173,91` e `400 K/W`), como se espera num modelo de dois mecanismos simultâneos.

### 6.3. Verificar as diferenças de temperatura da alínea c)

- Queda na placa externa: aproximadamente `0,97598 K`.
- Queda na camada de ar: `q × R_ar,eq ≈ 26,04805 K`.
- Queda na placa interna: aproximadamente `0,97598 K`.

Soma:

$$
0,97598+26,04805+0,97598\approx28,000\;\mathrm K
$$

Isto coincide com **[9]**, a diferença total entre exterior e interior. As duas quedas no vidro são iguais e justificam os dois gradientes iguais.

**Limitação:** na realidade, a convecção numa caixa de ar depende da orientação da parede, do movimento do ar e das condições de fronteira. A soma das taxas de condução e convecção com os coeficientes fornecidos é a idealização adotada para o exercício, **não uma garantia de que um coeficiente convectivo medido representa uma contribuição independente da condução**.

---

## 7. RESUMO PARA O EXAME

| Pergunta | Resposta |
|---|---|
| **Matéria?** | Arrefecimento da água, aquecimento e fusão do gelo; condução e convecção; resistências térmicas em série e mecanismos simultâneos no ar. |
| **Fórmulas?** | Do formulário: `Q = cmΔT`, `Q = mλ`, `q = kAΔT/Δx`, `q = hAΔT`, `R = Δx/(kA)`, `R = 1/(hA)` e fórmula diferencial da condução. |
| **Hipóteses?** | (X) mistura isolada; (Y) gelo funde totalmente; (Z) condução estacionária unidimensional; (W) mecanismos simultâneos no ar tratados em paralelo; (V) temperaturas das faces; (U) vidros iguais. |
| **Alínea a)?** | **[2]** `m_gelo ≈ 69,6 g`. |
| **Alínea b)?** | **[8]** `R_total ≈ 363,15 K/W` para `1 cm²`. |
| **Alínea c)?** | **[12] = [13]** `dT/dx ≈ −975,98 K/m`, com `x` do exterior para o interior. Os gradientes são iguais. |
| **O que memorizar?** | Num balanço água-gelo, identificar separadamente calor sensível e latente; numa parede, calcular cada resistência, combinar os mecanismos conforme as hipóteses e só depois obter o gradiente com o sentido de `x` explicitado. |

**Regra final:** nunca apresentar um número antes da operação que lhe dá origem, nem tratar uma hipótese como dado do enunciado.
