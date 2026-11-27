![alt text](image-39.png)
![alt text](image-38.png)

*Figura 1 — Esquema original. Vista no plano $xy$, com $+z$ a sair da folha ($\odot$). Setas não desenhadas à escala. Os números [1] a [10] identificam os passos de cálculo; as forças e acelerações ainda não estão determinadas. A seta dupla da gravidade assinala a ambiguidade de sentido, não dois campos simultâneos.*

## 1. Enunciado e fundamentação literal

**Matéria:** Temática 3 — Campos magnéticos, força magnética e força eletromagnética (Lorentz). Acresce a segunda lei de Newton.

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «uma carga de 5,0 nC» | ✅ (1) $q=+5,0\,\mathrm{nC}$; a carga tem sinal positivo | Multiplica o campo elétrico e o produto vetorial magnético. |
| «uma massa de 0,600 mg» | ✅ (2) $m=0,600\,\mathrm{mg}$ | Permite relacionar força resultante e aceleração pela segunda lei de Newton. |
| «$\vec E=(3\vec e_y+5\vec e_z)\,(Vm^{-1})$» | ✅ (3) $E_x=0$, $E_y=3$, $E_z=5\,\mathrm{V/m}$ | Permite calcular a força elétrica e a sua contribuição para a aceleração. |
| «$\vec B=(6\times10^{-3}\vec e_z)\,(mT)$» | ✅ (4) Campo magnético segundo $+z$, com intensidade $6\times10^{-3}\,\mathrm{mT}$ | Permite calcular a força magnética; é indispensável converter mT em T. |
| «velocidade de $50\times10^{-3}\vec e_x$ m/s» | ✅ (5) $\vec v=50\times10^{-3}\vec e_x\,\mathrm{m/s}$ | A velocidade é perpendicular ao campo magnético; o produto vetorial determina o sentido da força. |
| «determine a força eletromagnética»; «Considere a gravidade desprezável» | a) 🟧 [6] $\vec F_{em}=?$; gravidade excluída | Usar a força de Lorentz, que combina forças elétrica e magnética. |
| «só sob a ação do campo elétrico, o campo magnético é nulo»; «Considere a gravidade desprezável» | ✅ (6) $\vec B_b=\vec0$; gravidade desprezável. b) 🟧 [7] $\vec a_E=?$ | A força resultante é exclusivamente elétrica; usar Newton. |
| «efeito dos três campos, o elétrico, o magnético e o gravítico» | c) 🟧 [10] $\vec a=?$ | Somar as três forças e aplicar Newton. |
| «A gravidade atua segundo $\vec e_x$» | ✅ (7) Eixo $x$; leitura literal: $+\vec e_x$ | Permite definir a contribuição gravítica. Se «segundo» significar apenas direção, o sinal fica indeterminado. |

**Conceitos novos:** um versor é um vetor de comprimento unitário que identifica direção e sentido. Uma força eletromagnética é a soma vetorial das forças elétrica e magnética; a força gravítica não está incluída nessa designação. A aceleração tem a direção e sentido da força resultante para uma massa positiva.

**Constante do formulário, não dada numericamente no enunciado:** (C1) $g=9,81\,\mathrm{m/s^2}$ — Formulário.pdf, p. 2, constantes físicas. Não se substitui por 10 sem indicação.

**Documentos consultados (paginação física dos PDF):**

- `Formulário.pdf`, p. 1: força elétrica, força magnética, Lorentz e segunda lei de Newton; p. 2: aceleração gravítica.
- `aula_6_7.pdf`, p. 2, diapositivos 6–8: produto vetorial, regra da mão direita e força perpendicular à velocidade; p. 3, diapositivo 11: força de Lorentz.
- `2_3_aulas_cargas_campos_potencial.pdf`, p. 9, diapositivo 17: força elétrica $q\vec E$ e aceleração de uma carga.
- `1_aula inicial.pdf`, p. 10, diapositivo 19: prefixos do SI (mili, micro e nano).

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese ou condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Referencial cartesiano destro, com $\vec e_x\times\vec e_y=\vec e_z$ | Convenção matemática habitual; não altera a informação vetorial do enunciado | Determinar sinais do produto vetorial. |
| (Y) | Apenas as forças indicadas em cada alínea atuam; desprezam-se outras interações | O enunciado separa expressamente os campos e exclui a gravidade em a) e b) | Aplicar Newton a cada cenário. |
| (Z) | A alínea c) refere-se ao mesmo ponto e à velocidade instantânea dada em a) | Não é fornecida outra velocidade nem tempo decorrido; as alíneas são cenários de comparação | Reutilizar a força magnética instantânea calculada em a). Se a velocidade já tiver mudado, falta esse dado. |
| (W) | Na leitura literal, $\vec g=+g\vec e_x$; alternativa: $\vec g=-g\vec e_x$ se «segundo» indicar apenas eixo | O enunciado refere $\vec e_x$, sem indicar uma orientação física do eixo relativamente à vertical | Determinar a componente gravítica; não impor que a gravidade seja automaticamente $-\vec e_z$. |

A gravidade é desprezada em a) e b) por indicação explícita, não por hipótese arbitrária. O campo magnético é nulo apenas no cenário b). Não se presume que a velocidade permaneça constante durante o movimento: as acelerações são instantâneas.

## 3. Fórmulas originais do formulário e unidades

### 3.1. Força magnética

**Expressão original — Formulário.pdf, p. 1:**

$$
\vec F_m=q\vec v\times\vec B
$$

**Justificação pelo enunciado e hipóteses:** ✅ (1), (4), (5): existe carga em movimento num campo magnético. Hipótese (X). Sebenta aula_6_7.pdf, p. 2, diapositivos 6 e 7.

**Tabela SI**

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $\vec F_m$ | Força magnética | N |
| $q$ | Carga | C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

**Tabela de aplicação (antes de calcular)**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $\vec F_m$ | N | N | 🟧 [4] a calcular |
| $q$ | C | C | ✅ (1); converter [1] |
| $\vec v$ | m/s | m/s | $50\times10^{-3}\vec e_x$ ✅ (5) |
| $\vec B$ | T | T | ✅ (4); converter [3] |

A operação $\times$ é um produto vetorial. O seu módulo, pela definição matemática, é $|q|vB\sin\theta$, em que $\theta$ é o ângulo entre os dois vetores (rad no SI; aqui $90^\circ$). A expressão escalar não informa o sentido. O determinante é uma ferramenta matemática para desenvolver o produto, não uma nova lei física.

### 3.2. Força elétrica

**Expressão original — Formulário.pdf, p. 1:**

$$
\vec F=q\vec E
$$

**Justificação pelo enunciado e hipóteses:** ✅ (1), (3) e (6): existe um campo elétrico atuando sobre a carga. Hipótese (Y) na alínea b). Sebenta 2_3_aulas_cargas_campos_potencial.pdf, p. 9, diapositivo 17.

**Tabela SI**

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $\vec F$ | Força elétrica (designada $ec F_e$ nesta resolução) | N |
| $q$ | Carga | C |
| $\vec E$ | Campo elétrico | N/C ou V/m |

**Tabela de aplicação (antes de calcular)**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $\vec F_e$ | N | N | 🟧 [5] a calcular |
| $q$ | C | C | ✅ (1); converter [1] |
| $\vec E$ | N/C | V/m | $3\vec e_y+5\vec e_z$ ✅ (3) |

As unidades $\mathrm{V/m}$ e $\mathrm{N/C}$ são equivalentes. Como $q>0$, a força elétrica tem a orientação do campo.

### 3.3. Força de Lorentz

**Expressão original — Formulário.pdf, p. 1:**

$$
\vec F_{em}=q\vec E+q\vec v\times\vec B
$$

**Justificação pelo enunciado e hipóteses:** ✅ (1), (3), (4), (5) e pedido a): coexistem os campos elétrico e magnético. Hipóteses (X), (Y). Sebenta aula_6_7.pdf, p. 3, diapositivo 11.

**Tabela SI**

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $\vec F_{em}$ | Força eletromagnética | N |
| $q$ | Carga | C |
| $\vec E$ | Campo elétrico | N/C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

**Tabela de aplicação (antes de calcular)**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $\vec F_{em}$ | N | N | 🟧 [6] a calcular |
| $q$ | C | C | ✅ (1); converter [1] |
| $\vec E$ | N/C | V/m | $3\vec e_y+5\vec e_z$ ✅ (3) |
| $\vec v$ | m/s | m/s | $50\times10^{-3}\vec e_x$ ✅ (5) |
| $\vec B$ | T | T | ✅ (4); converter [3] |

Identificando as parcelas do formulário, deduz-se $\vec F_{em}=\vec F_e+\vec F_m$. Não se somam módulos; somam-se componentes com os respetivos sinais.

### 3.4. Segunda lei de Newton

**Expressão original — Formulário.pdf, p. 1:**

$$
\sum_i\vec F_i=m\vec a
$$

**Justificação pelo enunciado e hipóteses:** ✅ (2), (6), (7) e pedidos b) e c): pretende-se a aceleração a partir das forças. Hipóteses (Y), (Z), (W).

**Tabela SI**

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $\sum_i\vec F_i$ | Força resultante | N |
| $\vec F_i$ | Cada força | N |
| $i$ | Índice de cada força | Sem unidade |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração | m/s² |

**Tabela de aplicação (antes de calcular)**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $\sum_i\vec F_i$ | N | N | [5] em b); [9] em c); a calcular |
| $\vec F_i$ | N | N | Elétrica, magnética, gravítica; conforme alínea |
| $i$ | — | — | Índice das forças incluídas |
| $m$ | kg | kg | ✅ (2); converter [2] |
| $\vec a$ | m/s² | m/s² | 🟧 [7] ou [10] a calcular |

Isolando a incógnita, $\vec a=\sum_i\vec F_i/m$. Para a gravidade isolada, por definição da aceleração gravítica $\vec a=\vec g$; substituindo na mesma lei, obtém-se $\vec F_g=m\vec g$. Esta relação é **deduzida** de Newton, não apresentada como uma fórmula adicional do formulário.

## 4. Unidades, incógnitas e organização por objeto

### 4.1. Partícula

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Carga | $q$ | 5,0 nC ✅ (1) | nC → C | [1] a calcular |
| Massa | $m$ | 0,600 mg ✅ (2) | mg → kg | [2] a calcular |
| Velocidade | $\vec v$ | $50\times10^{-3}\vec e_x\,\mathrm{m/s}$ ✅ (5) | Já está no SI | Mesmo valor |

### 4.2. Região elétrica

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Campo elétrico | $\vec E$ | $(3\vec e_y+5\vec e_z)\,\mathrm{V/m}$ ✅ (3) | V/m = N/C | Mesmo valor |
| Força elétrica | $\vec F_e$ | [5] | Força elétrica | A calcular |

### 4.3. Região magnética

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Campo magnético (a, c) | $\vec B$ | $6\times10^{-3}\vec e_z\,\mathrm{mT}$ ✅ (4) | mT → T | [3] a calcular |
| Campo magnético (b) | $\vec B_b$ | ✅ (6) | Nenhuma | $\vec0\,\mathrm T$ |
| Força magnética (a, c) | $\vec F_m$ | [4] | Produto vetorial | A calcular |

### 4.4. Região gravítica e conjunto

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Aceleração gravítica | $\vec g$ | (C1), ✅ (7), (W) | Escolha do sentido | $+9,81\vec e_x\,\mathrm{m/s^2}$ (ou negativo) |
| Força gravítica (c) | $\vec F_g$ | [8] | Newton | A calcular |
| Força eletromagnética | $\vec F_{em}$ | [6] | Soma vetorial | A calcular |
| Aceleração só elétrica | $\vec a_E$ | [7] | Newton | A calcular |
| Força resultante dos três campos | $\vec F_{total}$ | [9] | Soma vetorial | A calcular |
| Aceleração dos três campos | $\vec a$ | [10] | Newton | A calcular |

**Ordem de cálculo:** [1] carga → [2] massa → [3] campo magnético SI → [4] força magnética → [5] força elétrica → [6] resposta a) → [7] resposta b) → [8] força gravítica → [9] força total → [10] resposta c).

## 5. Resolução passo a passo

### Preparação: conversões para SI

### 🟧 [1] Converter a carga

**1. Fórmula ou relação de partida — prefixos do SI, relação de conversão (não é lei física)**

$$
1\,\mathrm{nC}=10^{-9}\,\mathrm C
$$

**2. Valores e origem**

| Símbolo | Significado | Valor e unidade | Origem |
| --- | --- | --- | --- |
| $q$ | Carga original | +5,0 nC | ✅ (1) |
| $q$ | Carga em SI | A calcular (C) | [1] |

**3. Substituição e 4. Cálculos**

$$
q=+5,0\,\mathrm{nC}\times\frac{10^{-9}\,\mathrm C}{1\,\mathrm{nC}}
$$

**5. Resultado**

$$
\boxed{q=+5,0\times10^{-9}\,\mathrm C}
$$

**6. Ligação ao próximo passo:** Utilizar a carga com sinal nas duas forças.

### 🟧 [2] Converter a massa

**1. Fórmula ou relação de partida — prefixos do SI**

$$
1\,\mathrm{mg}=10^{-3}\,\mathrm g=10^{-6}\,\mathrm{kg}
$$

**2. Valores e origem**

| Símbolo | Significado | Valor e unidade | Origem |
| --- | --- | --- | --- |
| $m$ | Massa original | 0,600 mg | ✅ (2) |
| $m$ | Massa em SI | A calcular (kg) | [2] |

**3. Substituição e 4. Cálculos**

$$
m=0,600\times10^{-3}\,\mathrm g=0,600\times10^{-6}\,\mathrm{kg}
$$

**5. Resultado**

$$
\boxed{m=6,00\times10^{-7}\,\mathrm{kg}}
$$

**6. Ligação ao próximo passo:** A massa será o denominador da aceleração.

### 🟧 [3] Converter o campo magnético

**1. Fórmula ou relação de partida — prefixos do SI**

$$
1\,\mathrm{mT}=10^{-3}\,\mathrm T
$$

**2. Valores e origem**

| Símbolo | Significado | Valor e unidade | Origem |
| --- | --- | --- | --- |
| $\vec B$ | Campo original | $6\times10^{-3}\vec e_z\,\mathrm{mT}$ | ✅ (4) |
| $\vec B$ | Campo em SI | A calcular (T) | [3] |

**3. Substituição e 4. Cálculos**

$$
\vec B=(6\times10^{-3})\times10^{-3}\vec e_z\,\mathrm T
$$

A potência $10^{-3}$ do valor original não substitui a conversão de militesla. Somam-se os expoentes: $-3-3=-6$.

**5. Resultado**

$$
\boxed{\vec B=6\times10^{-6}\vec e_z\,\mathrm T}
$$

**6. Ligação ao próximo passo:** Usar este valor, e não $6	imes10^{-3}\,\mathrm T$, na força magnética.

## 6. Alínea a) — Força eletromagnética (10%)

### 🟧 [4] Calcular a força magnética

**1. Fórmula ou relação de partida — Formulário.pdf, p. 1**

$$
\vec F_m=q\vec v\times\vec B
$$

**2. Valores e origem**

| Símbolo | Significado | Valor e unidade | Origem |
| --- | --- | --- | --- |
| $\vec F_m$ | Força magnética | A calcular (N) | [4] |
| $q$ | Carga | $+5,0\times10^{-9}\,\mathrm C$ | [1] |
| $\vec v$ | Velocidade | $0,050\vec e_x\,\mathrm{m/s}$ | ✅ (5) |
| $\vec B$ | Campo magnético | $6\times10^{-6}\vec e_z\,\mathrm T$ | [3] |

**3. Substituição e 4. Cálculos**

Em (X), o produto vetorial é anticomutativo. Assim, $\vec e_x\times\vec e_z=-\vec e_y$. O mesmo resultado surge pelo determinante (com unidades dos fatores fora da matriz):

$$
\vec F_m=(5,0\times10^{-9}\,\mathrm C)\begin{vmatrix}
\vec e_x&\vec e_y&\vec e_z\\
0,050&0&0\\
0&0&6\times10^{-6}
\end{vmatrix}(\mathrm{m/s})\,\mathrm T
$$

Desenvolvimento pela primeira linha, com sinais $+,-,+$:

$$
\vec v\times\vec B=[(0\cdot6\times10^{-6}-0\cdot0)\vec e_x
-(0,050\cdot6\times10^{-6}-0\cdot0)\vec e_y
+(0,050\cdot0-0\cdot0)\vec e_z]\,\mathrm{T\,m/s}
$$

$$
\vec v\times\vec B=-3,0\times10^{-7}\vec e_y\,\mathrm{T\,m/s}
$$

$$
\vec F_m=(5,0\times10^{-9})(-3,0\times10^{-7})\vec e_y\,\mathrm N
$$

$$
\vec F_m=-15\times10^{-16}\vec e_y\,\mathrm N
$$

**Confirmação do sentido:** a velocidade aponta para a direita ($+x$) e o campo magnético sai da folha ($+z$). A regra da mão direita para $\vec v\times\vec B$ aponta para baixo ($-y$). A carga é positiva, pelo que não se inverte o sentido. O módulo é positivo: $1,5\times10^{-15}\,\mathrm N$.

**5. Resultado**

$$
\boxed{\vec F_m=-1,5\times10^{-15}\vec e_y\,\mathrm N}
$$

**6. Ligação ao próximo passo:** Falta a contribuição elétrica.

### 🟧 [5] Calcular a força elétrica

**1. Fórmula ou relação de partida — Formulário.pdf, p. 1**

$$
\vec F=q\vec E
$$

**2. Valores e origem**

| Símbolo | Significado | Valor e unidade | Origem |
| --- | --- | --- | --- |
| $\vec F_e$ | Força elétrica | A calcular (N) | [5] |
| $q$ | Carga | $+5,0\times10^{-9}\,\mathrm C$ | [1] |
| $\vec E$ | Campo elétrico | $(3\vec e_y+5\vec e_z)\,\mathrm{N/C}$ | ✅ (3) |

**3. Substituição e 4. Cálculos**

$$
\vec F_e=(5,0\times10^{-9}\,\mathrm C)(3\vec e_y+5\vec e_z)\,\mathrm{N/C}
$$

$$
\vec F_e=(15\times10^{-9}\vec e_y+25\times10^{-9}\vec e_z)\,\mathrm N
$$

A força elétrica tem componentes positivas em $y$ e $z$ porque a carga é positiva.

**5. Resultado**

$$
\boxed{\vec F_e=(1,5\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N}
$$

**6. Ligação ao próximo passo:** Somar vetorialmente as forças em [6].

### 🟧 [6] Calcular a força eletromagnética

**1. Fórmula ou relação de partida — Formulário.pdf, p. 1**

$$
\vec F_{em}=q\vec E+q\vec v\times\vec B
$$

**2. Valores e origem**

| Símbolo | Significado | Valor e unidade | Origem |
| --- | --- | --- | --- |
| $\vec F_{em}$ | Força eletromagnética | A calcular (N) | [6] |
| $q$ | Carga | $5,0\times10^{-9}\,\mathrm C$ | [1] |
| $\vec E$ | Campo elétrico | $(3\vec e_y+5\vec e_z)\,\mathrm{N/C}$ | ✅ (3) |
| $\vec v$ | Velocidade | $0,050\vec e_x\,\mathrm{m/s}$ | ✅ (5) |
| $\vec B$ | Campo magnético | $6\times10^{-6}\vec e_z\,\mathrm T$ | [3] |
| $\vec F_e$ | Parcela elétrica | $(1,5\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N$ | [5] |
| $\vec F_m$ | Parcela magnética | $-1,5\times10^{-15}\vec e_y\,\mathrm N$ | [4] |

**3. Substituição e 4. Cálculos**

Pela identificação das parcelas da fórmula original:

$$
\vec F_{em}=\vec F_e+\vec F_m
$$

$$
\vec F_{em}=(1,5\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z-1,5\times10^{-15}\vec e_y)\,\mathrm N
$$

$$
F_{em,y}=1,5\times10^{-8}-1,5\times10^{-15}=1,49999985\times10^{-8}\,\mathrm N
$$

A componente $z$ mantém-se $2,5\times10^{-8}\,\mathrm N$ e a componente $x$ é nula. Os algarismos adicionais são apenas de cálculo, não precisão experimental.

**5. Resultado**

$$
\boxed{\vec F_{em}=(1,49999985\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N}
$$

**6. Ligação ao próximo passo:** Conservar este valor para c); em b) usar apenas a força elétrica.

**Resposta final a):**

$$
\boxed{\vec F_{em}\simeq(1,5\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N}
$$

O vetor situa-se no plano $yz$, com componentes positivas. A força magnética diminui ligeiramente a componente elétrica em $y$, mas é muito pequena face a esta. Não foi fornecida resposta oficial do professor.

## 7. Alínea b) — Aceleração exclusivamente elétrica (10%)

### 🟧 [7] Determinar a aceleração elétrica

**1. Fórmula ou relação de partida — Formulário.pdf, p. 1**

$$
\sum_i\vec F_i=m\vec a
$$

**2. Valores e origem**

| Símbolo | Significado | Valor e unidade | Origem |
| --- | --- | --- | --- |
| $\sum_i\vec F_i$ | Resultante | $\vec F_e$ (N) | ✅ (6), (Y) |
| $\vec F_e$ | Força elétrica | $(1,5\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N$ | [5] |
| $\vec F_m$ | Força magnética | $\vec0\,\mathrm N$ | ✅ (6) |
| $\vec F_g$ | Força gravítica | Desprezável | Enunciado b) |
| $m$ | Massa | $6,00\times10^{-7}\,\mathrm{kg}$ | [2] |
| $\vec a_E$ | Aceleração | A calcular (m/s²) | [7] |

**3. Substituição e 4. Cálculos**

Como só atua a força elétrica, $\vec F_e=m\vec a_E$. Isolando:

$$
\vec a_E=\frac{\vec F_e}{m}
$$

$$
\vec a_E=\frac{(1,5\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N}{6,00\times10^{-7}\,\mathrm{kg}}
$$

$$
a_{E,y}=\frac{1,5}{6,00}\times10^{-1}=0,025\,\mathrm{m/s^2}
$$

$$
a_{E,z}=\frac{2,5}{6,00}\times10^{-1}=0,0416666667\ldots\,\mathrm{m/s^2}
$$

**5. Resultado**

$$
\boxed{\vec a_E=(0,025\vec e_y+0,0416666667\ldots\vec e_z)\,\mathrm{m/s^2}}
$$

**6. Ligação ao próximo passo:** Em c), reintroduzir o campo magnético e a gravidade.

**Resposta final b):**

$$
\boxed{\vec a_E\simeq(2,5\times10^{-2}\vec e_y+4,2\times10^{-2}\vec e_z)\,\mathrm{m/s^2}}
$$

A aceleração tem o sentido da força elétrica. Não foi fornecida resposta oficial do professor.

## 8. Alínea c) — Aceleração sob os três campos (10%)

### 🟧 [8] Determinar a força gravítica

**1. Fórmula ou relação de partida — Formulário.pdf, p. 1 (Newton); p. 2 (g)**

$$
\sum_i\vec F_i=m\vec a
$$

**2. Valores e origem**

| Símbolo | Significado | Valor e unidade | Origem |
| --- | --- | --- | --- |
| $\vec F_g$ | Força gravítica | A calcular (N) | [8] |
| $m$ | Massa | $6,00\times10^{-7}\,\mathrm{kg}$ | [2] |
| $\vec g$ | Aceleração gravítica | $+9,81\vec e_x\,\mathrm{m/s^2}$ | (C1), ✅ (7), (W) |

**3. Substituição e 4. Cálculos**

Considerando isoladamente a gravidade, por definição de $\vec g$ a aceleração correspondente é $\vec g$. Da fórmula original deduz-se:

$$
\vec F_g=m\vec g
$$

$$
\vec F_g=(6,00\times10^{-7}\,\mathrm{kg})(+9,81\vec e_x\,\mathrm{m/s^2})
$$

$$
\vec F_g=58,86\times10^{-7}\vec e_x\,\mathrm N
$$

Se o sentido for $-x$, inverte-se apenas o sinal desta força.

**5. Resultado**

$$
\boxed{\vec F_g=+5,886\times10^{-6}\vec e_x\,\mathrm N}
$$

**6. Ligação ao próximo passo:** Somar a força gravítica à força eletromagnética.

### 🟧 [9] Determinar a força resultante dos três campos

**1. Fórmula ou relação de partida — Formulário.pdf, p. 1, soma de forças de Newton e Lorentz**

$$
\sum_i\vec F_i=m\vec a
$$

**2. Valores e origem**

| Símbolo | Significado | Valor e unidade | Origem |
| --- | --- | --- | --- |
| $\vec F_{total}$ | Resultante | A calcular (N) | [9] |
| $\vec F_{em}$ | Força eletromagnética | $(1,49999985\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N$ | [6], (Z) |
| $\vec F_g$ | Força gravítica | $+5,886\times10^{-6}\vec e_x\,\mathrm N$ | [8], (W) |

**3. Substituição e 4. Cálculos**

Como atuam as três forças, a soma indicada na segunda lei é:

$$
\vec F_{total}=\vec F_e+\vec F_m+\vec F_g=\vec F_{em}+\vec F_g
$$

$$
\begin{aligned}
\vec F_{total}={}&(1,49999985\times10^{-8}\vec e_y\\
&+2,5\times10^{-8}\vec e_z+5,886\times10^{-6}\vec e_x)\,\mathrm N
\end{aligned}
$$

**5. Resultado**

$$
\boxed{\vec F_{total}=(5,886\times10^{-6}\vec e_x+1,49999985\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N}
$$

**6. Ligação ao próximo passo:** Dividir a resultante pela massa.

### 🟧 [10] Determinar a aceleração resultante

**1. Fórmula ou relação de partida — Formulário.pdf, p. 1**

$$
\sum_i\vec F_i=m\vec a
$$

**2. Valores e origem**

| Símbolo | Significado | Valor e unidade | Origem |
| --- | --- | --- | --- |
| $\vec F_{total}$ | Resultante | $(5,886\times10^{-6}\vec e_x+1,49999985\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N$ | [9] |
| $m$ | Massa | $6,00\times10^{-7}\,\mathrm{kg}$ | [2] |
| $\vec a$ | Aceleração total | A calcular (m/s²) | [10] |

**3. Substituição e 4. Cálculos**

$$
\vec a=\frac{\vec F_{total}}m
$$

$$
\vec a=\frac{(5,886\times10^{-6}\vec e_x+1,49999985\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N}{6,00\times10^{-7}\,\mathrm{kg}}
$$

Calculando cada componente:

$$
a_x=\frac{5,886\times10^{-6}}{6,00\times10^{-7}}=9,81\,\mathrm{m/s^2}
$$

$$
a_y=\frac{1,49999985\times10^{-8}}{6,00\times10^{-7}}=0,0249999975\,\mathrm{m/s^2}
$$

$$
a_z=\frac{2,5\times10^{-8}}{6,00\times10^{-7}}=0,0416666667\ldots\,\mathrm{m/s^2}
$$

**5. Resultado**

$$
\boxed{\vec a=(9,81\vec e_x+0,0249999975\vec e_y+0,0416666667\ldots\vec e_z)\,\mathrm{m/s^2}}
$$

**6. Ligação ao próximo passo:** Verificar a interpretação do sentido da gravidade e a coerência das componentes.

**Resposta final c) — leitura literal de $\vec e_x$:**

$$
\boxed{\vec a\simeq(9,81\vec e_x+2,5\times10^{-2}\vec e_y+4,2\times10^{-2}\vec e_z)\,\mathrm{m/s^2}}
$$

**Alternativa condicionada:** se «segundo $\vec e_x$» designar apenas a direção do eixo e a gravidade apontar no sentido negativo, então a única alteração é $a_x=-9,81\,\mathrm{m/s^2}$:

$$
\boxed{\vec a\simeq(-9,81\vec e_x+2,5\times10^{-2}\vec e_y+4,2\times10^{-2}\vec e_z)\,\mathrm{m/s^2}}
$$

O primeiro resultado é a leitura preferencial porque o enunciado apresenta o versor $\vec e_x$ sem sinal negativo. O segundo não é uma resposta simultânea, mas uma interpretação alternativa. Se c) se referir a um instante posterior com velocidade diferente da de a), não é possível determinar toda a aceleração sem conhecer essa velocidade. Não foi fornecida resposta oficial do professor.

## 9. Verificação e interpretação

| Verificação | Desenvolvimento | Conclusão |
|---|---|---|
| Unidade da força magnética | $\mathrm{C\,m\,s^{-1}\,T}=\mathrm N$ (definição do tesla, sebenta aulas 6–7, diap. 6) | Correta |
| Unidade da força elétrica | $\mathrm{C\,(N/C)}=\mathrm N$ | Correta |
| Unidade da aceleração | $\mathrm{N/kg}=\mathrm{m/s^2}$ | Correta |
| Sentido magnético | $+x\times+z=-y$; carga positiva | Coerente com regra da mão direita |
| Perpendicularidade | $\vec F_m$ segundo $-y$, $\vec v$ segundo $+x$, $\vec B$ segundo $+z$ | Força perpendicular aos dois vetores |
| Ordem de grandeza | $1,5\times10^{-15}/(1,5\times10^{-8})=10^{-7}$ | Força magnética é dez milhões de vezes menor que a componente elétrica em y |
| Gravidade | $F_{g,x}/m=+9,81\,\mathrm{m/s^2}$ (ou negativo) | Coerente com o eixo escolhido |

**Confirmação independente de c):** retomando Newton, isolando a aceleração e substituindo a decomposição de Lorentz e a relação gravítica deduzida:

$$
\vec a=\frac{q\vec E+q\vec v\times\vec B+m\vec g}{m}
=\frac{q}{m}(\vec E+\vec v\times\vec B)+\vec g
$$

Com os valores [1], [2], [3], ✅ (3), ✅ (5) e (C1):

$$
\vec a=\frac{5,0\times10^{-9}}{6,00\times10^{-7}}[(3-3\times10^{-7})\vec e_y+5\vec e_z]+9,81\vec e_x
$$

Em unidades SI, resulta exatamente a mesma aceleração de [10]. Em particular, $a_y-a_{E,y}=-2,5\times10^{-9}\,\mathrm{m/s^2}$, a contribuição magnética. Esta diferença pode desaparecer ao arredondar, mas não é zero.

**Limitação:** não se pode concluir que a trajetória é circular, que a velocidade é constante ou que a aceleração total é constante durante todo o movimento. A força magnética depende da velocidade instantânea e a força elétrica pode alterar a energia cinética.

## 10. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «campo elétrico», «campo magnético», «força eletromagnética», «aceleração» → Lorentz e Newton. |
| Fórmulas? | $\vec F_m=q\vec v\times\vec B$, $\vec F=q\vec E$, $\vec F_{em}=q\vec E+q\vec v\times\vec B$, $\sum_i\vec F_i=m\vec a$ — Formulário, p. 1. |
| Hipóteses? | (X) referencial destro; (Y) forças indicadas; (Z) mesma velocidade instantânea em c); (W) sentido gravítico explicitado. |
| a) | $\vec F_{em}\simeq(1,5\times10^{-8}\vec e_y+2,5\times10^{-8}\vec e_z)\,\mathrm N$. |
| b) | $\vec a_E\simeq(0,025\vec e_y+0,042\vec e_z)\,\mathrm{m/s^2}$. |
| c) | $\vec a\simeq(9,81\vec e_x+0,025\vec e_y+0,042\vec e_z)\,\mathrm{m/s^2}$, para gravidade segundo $+x$. |

**O que memorizar:**

- Nano = $10^{-9}$; mili = $10^{-3}$; 1 mg = $10^{-6}$ kg. Nunca confundir o expoente escrito no valor com o prefixo da unidade.
- Produto vetorial: $\vec e_x\times\vec e_y=\vec e_z$, $\vec e_y\times\vec e_z=\vec e_x$, $\vec e_z\times\vec e_x=\vec e_y$; invertendo a ordem, muda o sinal.
- Carga positiva: a força magnética segue o produto vetorial; carga negativa: inverte o sentido.
- Lorentz combina apenas as forças elétrica e magnética; Newton inclui todas as forças relevantes.
- Conservar os algarismos intermédios até ao resultado final e identificar as hipóteses de orientação.

---

**Para visualizar no VS Code:** extrair o ZIP com os ficheiros na mesma pasta, abrir este `.md` e pressionar `Ctrl + Shift + V`. Se as equações não renderizarem, confirmar que a definição `markdown.math.enabled` está ativa. O PNG é referenciado por caminho relativo; o JPEG é uma alternativa de visualização. A pré-visualização da aplicação do utilizador não foi testada diretamente.

