# Exercício 1 — Eletrostática: forças entre protões e estabilidade nuclear

![Esboço visual](Esquema_Exercicio_01_Eletrostatica.png)

**Matéria:** lei de Coulomb, atração e repulsão, gravitação universal e comparação de ordens de grandeza — aulas 2 e 3.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «O núcleo de um átomo de ferro tem um raio de 4,0 fm e possui 26 protões.» | ✅ (1) $R_{\mathrm{nuc}}=4,0\,\mathrm{fm}$; ✅ (2) $Z=26$ protões. | Identifica o contexto nuclear. Não se multiplica a força entre dois protões por 26: pede-se uma interação entre um único par. |
| «Qual seria a intensidade da força repulsiva entre dois protões se estivessem separados da distância de 4,0 fm?» | ✅ (3) $r=4,0\,\mathrm{fm}$; ambos têm carga positiva $+e$ (propriedade física do protão). 🟧 [2] $F_e$ a calcular. | Duas cargas pontuais à distância $r$: lei de Coulomb. Cargas do mesmo sinal repelem-se. |
| «Sabendo que a massa de um protão é de $1,67\times10^{-27}$ kg» | ✅ (4) $m_p=1,67\times10^{-27}\,\mathrm{kg}$, para cada protão. | Duas massas conhecidas e uma distância conhecida: lei da gravitação universal. |
| «será a força gravitacional que os conseguiria manter juntos a essa distância?» | 🟧 [3] $F_g$ a calcular; 🟧 [4] comparação $F_e/F_g$ a calcular. | A atração gravítica teria de compensar a repulsão elétrica para estas duas forças, sozinhas, permitirem equilíbrio estático. |
| «O que pode concluir? Qual o nome da força responsável pela estabilidade de um núcleo atómico?» | 🟧 [5] identificar a interação responsável. | Comparar quantitativamente as forças calculadas e identificar qualitativamente a interação nuclear. |

**Conceitos novos:** um protão é uma partícula de carga positiva e massa não nula. Uma força elétrica entre dois protões é repulsiva; uma força gravítica entre duas massas positivas é atrativa. A intensidade de uma força é o seu módulo, sempre não negativo. Um femtómetro (fm) é uma unidade de comprimento: o prefixo femto significa $10^{-15}$.

**Atenção:** $R_{\mathrm{nuc}}$ é o raio do núcleo; $r$ é a distância entre os dois protões. São grandezas diferentes, embora o enunciado lhes atribua o mesmo valor. O número total de protões não altera a força mútua deste par.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Tratar os dois protões como cargas e massas pontuais, à distância indicada. | O enunciado pede a comparação entre dois protões, sem descrever a sua estrutura. | Aplicar o modelo clássico de Coulomb e de Newton. |
| (Y) | Utilizar a constante de Coulomb do vácuo. | Não é indicado um dielétrico macroscópico; pretende-se estimar a interação elétrica entre protões. | Calcular $F_e$ com a constante do formulário. |
| (Z) | Comparar apenas as duas interações mútuas; as restantes partículas do núcleo não entram nos cálculos a) e b). | O pedido é explicitamente relativo a dois protões. | Não confundir uma força entre um par com a resultante sobre um protão no núcleo inteiro. |
| (W) | Aplicar a gravitação newtoniana como estimativa de ordem de grandeza. | A sebenta apresenta essa lei como comparação com Coulomb. | Calcular a atração gravítica. Não constitui um modelo quântico do núcleo. |

Não se pressupõe que os protões estejam em equilíbrio clássico nem que o núcleo seja formado exclusivamente por protões. O isótopo de ferro e o número de neutrões não são especificados e não são necessários para as contas pedidas.

### Confirmação nas fontes do projeto

- **`Formulário.pdf`, p. 1:** primeira expressão, lei de Coulomb; também contém a segunda lei de Newton, $\sum_i\vec F_i=m\vec a$.
- **`Formulário.pdf`, p. 2, Constantes Físicas:** $k=8,99\times10^9\,\mathrm{N\,m^2/C^2}$, $q_{\mathrm{elementar}}=1,60217653\times10^{-19}\,\mathrm C$, $G=6,67\times10^{-11}\,\mathrm{N\,m^2/kg^2}$ e $m_p=1,673\times10^{-27}\,\mathrm{kg}$. Para a massa usa-se o valor fornecido no enunciado ✅ (4), não o valor alternativo do formulário.
- **`2_3_aulas_cargas_campos_potencial.pdf`, p. 5, diapositivo 9:** cargas do mesmo sinal repelem-se e cargas de sinais contrários atraem-se.
- **Mesma sebenta, p. 5, diapositivo 10:** lei de Coulomb e lei da gravitação universal, apresentadas lado a lado. A expressão gravítica surge para um eletrão e um protão; aplica-se a lei geral a duas massas de protão.

**Limitação relativa à regra do formulário:** a expressão da lei da gravitação universal não consta explicitamente do formulário, apesar de a constante $G$ estar na p. 2. Não pode ser deduzida apenas da lei de Coulomb ou da segunda lei de Newton. Para resolver b) sem inventar uma fórmula nem omitir a conta, recorre-se expressamente à lei apresentada na sebenta autorizada, p. 5, diapositivo 10. É a única lei física adicional usada no cálculo. A explicação qualitativa da força nuclear forte em c) constitui conhecimento complementar de física nuclear; não foi encontrada uma exposição dessa interação nas sebentas disponíveis e não se lhe atribui uma página fictícia.

## 3. Fórmulas, símbolos e unidades SI

### 3.1 Lei de Coulomb — Formulário, p. 1

Expressão original impressa:

$$
|\vec F|=k\frac{q_1q_2}{r^2}
$$

Como os dois protões são positivos, o produto é positivo. Em geral, para calcular o módulo usa-se $|q_1q_2|$, como mostra a sebenta, p. 5, diapositivo 10. A direção e o sentido são determinados separadamente.

Justificação: ✅ (3) e pedido da força repulsiva entre dois protões; hipóteses (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_e=|\vec F|$ | Intensidade da força elétrica | N |
| $k$ | Constante de Coulomb | $\mathrm{N\,m^2/C^2}$ |
| $q_1,q_2$ | Cargas dos dois protões | C |
| $r$ | Distância entre os centros | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $F_e$ | N | N | a calcular 🟧 [2] |
| $k$ | $\mathrm{N\,m^2/C^2}$ | igual ao SI | $8,99\times10^9$, formulário p. 2 |
| $q_1,q_2$ | C | C | $+1,60217653\times10^{-19}$ cada, carga elementar do formulário p. 2 e natureza positiva dos protões |
| $r$ | m | m | $4,0\,\mathrm{fm}$ ✅ (3); conversão a calcular 🟧 [1] |

### 3.2 Lei da gravitação universal — sebenta das aulas 2 e 3, p. 5, diapositivo 10

Expressão apresentada no diapositivo para um eletrão e um protão:

$$F_g=G\frac{m_e m_p}{r^2}.$$

A lei geral tem a mesma forma para quaisquer duas massas $m_1$ e $m_2$. Neste exercício, ambas são massas de protão:

$$F_g=G\frac{m_1m_2}{r^2}=G\frac{m_p^2}{r^2}.$$

**Não confundir** $G$ (constante de gravitação universal) com $g$ (aceleração da gravidade). Não usamos $mg$ com o valor terrestre de $g$, pois aqui interessa a atração gravitacional entre dois protões, não o peso de um protão na Terra.

Justificação: ✅ (3), ✅ (4) e pedido da força gravitacional; hipóteses (X), (Z), (W). Exceção ao formulário explicitada na secção 2.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_g$ | Intensidade da força gravítica | N |
| $G$ | Constante de gravitação universal | $\mathrm{N\,m^2/kg^2}$ |
| $m_1,m_2,m_p$ | Massas dos dois protões; massa de um protão | kg |
| $r$ | Distância entre os centros | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $F_g$ | N | N | a calcular 🟧 [3] |
| $G$ | $\mathrm{N\,m^2/kg^2}$ | igual ao SI | $6,67\times10^{-11}$, formulário p. 2 |
| $m_1,m_2,m_p$ | kg | kg | $1,67\times10^{-27}$ cada ✅ (4) |
| $r$ | m | m | a calcular 🟧 [1], a partir de ✅ (3) |

### 3.3 Comparação das intensidades — operação matemática

$$\mathcal R=\frac{F_e}{F_g}.$$

Não se trata de uma nova lei física. O quociente indica quantas vezes a força elétrica é maior do que a gravítica. Justificação: a pergunta b) exige comparar as forças de sentidos opostos. Se forem as únicas forças sobre um protão e se pretender equilíbrio, a segunda lei de Newton (formulário p. 1) exige $\sum_i\vec F_i=m\vec a=\vec 0$ para $\vec a=\vec 0$; portanto, teriam de possuir módulos iguais.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\mathcal R$ | Razão entre intensidades | 1 (adimensional) |
| $F_e,F_g$ | Intensidades elétrica e gravítica | N |
| $\vec F_i$ | Forças individuais na segunda lei de Newton | N |
| $m$ | Massa do protão sobre o qual se somam forças | kg |
| $\vec a$ | Aceleração | $\mathrm{m/s^2}$ |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\mathcal R$ | 1 | 1 | a calcular 🟧 [4] |
| $F_e$ | N | N | a calcular 🟧 [2] |
| $F_g$ | N | N | a calcular 🟧 [3] |
| $\vec F_i$ | N | N | forças elétrica e gravítica, a calcular [2], [3] |
| $m$ | kg | kg | $1,67\times10^{-27}$ ✅ (4) |
| $\vec a$ | $\mathrm{m/s^2}$ | $\mathrm{m/s^2}$ | $\vec 0$ apenas na condição hipotética de equilíbrio; não é dado do movimento real |

## 4. Tabelas por objeto e conversões

### 4.1 Núcleo de ferro (contexto)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Número de protões | $Z$ | 26 ✅ (2) | Nenhuma | 26 |
| Raio nuclear | $R_{\mathrm{nuc}}$ | 4,0 fm ✅ (1) | Não necessário para a conta | 4,0 fm |

### 4.2 Protão 1

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_1$ | carga elementar, formulário p. 2 | Sinal positivo | $+1,60217653\times10^{-19}\,\mathrm C$ |
| Massa | $m_1$ | ✅ (4) | Já em SI | $1,67\times10^{-27}\,\mathrm{kg}$ |

### 4.3 Protão 2

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_2$ | carga elementar, formulário p. 2 | Sinal positivo | $+1,60217653\times10^{-19}\,\mathrm C$ |
| Massa | $m_2$ | ✅ (4) | Já em SI | $1,67\times10^{-27}\,\mathrm{kg}$ |

### 4.4 Conjunto dos dois protões

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Distância | $r$ | 4,0 fm ✅ (3) | Multiplicar por $10^{-15}\,\mathrm{m/fm}$ | a calcular [1] |
| Força elétrica | $F_e$ | Cargas, distância e $k$ | Lei de Coulomb | a calcular [2] |
| Força gravítica | $F_g$ | Massas, distância e $G$ | Lei da gravitação universal | a calcular [3] |
| Razão entre forças | $\mathcal R$ | [2], [3] | Divisão | a calcular [4] |

## 5. Resolução detalhada

### Alínea a) — Intensidade da força repulsiva

#### 🟧 [1] Converter a distância para metros

**Objetivo:** utilizar a distância entre os protões em unidades SI.

**Relação de conversão** (definição de prefixo SI, não é uma lei física):

$$1\,\mathrm{fm}=10^{-15}\,\mathrm m.$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $r$ | m | 4,0 fm ✅ (3), a converter |
| fator de conversão | m/fm | $10^{-15}$, prefixo femto |

**Substituição e cálculo:**

$$r=4,0\,\mathrm{fm}\times\frac{10^{-15}\,\mathrm m}{1\,\mathrm{fm}}=4,0\times10^{-15}\,\mathrm m.$$

**Resultado [1]:** $\boxed{r=4,0\times10^{-15}\,\mathrm m}$. Esta distância será usada nas duas leis de força.

#### 🟧 [2] Calcular a intensidade da força elétrica

**Objetivo:** calcular a força repulsiva exercida por um protão sobre o outro.

**Fórmula original — formulário p. 1:**

$$F_e=k\frac{q_1q_2}{r^2}.$$

Justificação: ✅ (3), dois protões com cargas positivas e hipóteses (X), (Y), (Z). Como $q_1=q_2=e$, o numerador é $e^2$.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $F_e$ | N | a calcular [2] |
| $k$ | $\mathrm{N\,m^2/C^2}$ | $8,99\times10^9$, formulário p. 2 |
| $q_1$ | C | $+1,60217653\times10^{-19}$, formulário p. 2 |
| $q_2$ | C | $+1,60217653\times10^{-19}$, formulário p. 2 |
| $r$ | m | $4,0\times10^{-15}$ [1] |

**Substituição:**

$$F_e=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(1,60217653\times10^{-19}\,\mathrm C)^2}{(4,0\times10^{-15}\,\mathrm m)^2}.$$

**Cálculos:**

$$q_1q_2=(1,60217653)^2\times10^{-38}\,\mathrm C^2\approx2,5669696\times10^{-38}\,\mathrm C^2,$$

$$r^2=16,0\times10^{-30}\,\mathrm m^2=1,60\times10^{-29}\,\mathrm m^2.$$

$$F_e=\frac{8,99\times2,5669696}{1,60}\times10^{9-38+29}\,\mathrm N\approx14,42316\,\mathrm N.$$

As duas forças elétricas são colineares com a reta que une os protões e têm sentidos opostos, afastando cada protão do outro. Não se somam entre si: atuam em corpos diferentes.

**Resposta a):** $\boxed{F_e\approx14\,\mathrm N}$ (dois algarismos significativos). **Coincide com o professor: 14 N.**

Conservamos o valor não arredondado de [2] para a comparação posterior.

### Alínea b) — Força gravitacional e comparação

#### 🟧 [3] Calcular a intensidade da força gravítica

**Objetivo:** verificar o módulo da atração gravítica entre os mesmos protões.

**Fórmula de origem — sebenta p. 5, diapositivo 10:**

$$F_g=G\frac{m_e m_p}{r^2}\quad\Longrightarrow\quad F_g=G\frac{m_1m_2}{r^2}.$$

A primeira expressão representa um par eletrão–protão na sebenta; a segunda aplica a mesma lei ao par protão–protão do enunciado. Justificação: ✅ (3), ✅ (4); (X), (Z), (W).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $F_g$ | N | a calcular [3] |
| $G$ | $\mathrm{N\,m^2/kg^2}$ | $6,67\times10^{-11}$, formulário p. 2 |
| $m_1$ | kg | $1,67\times10^{-27}$ ✅ (4) |
| $m_2$ | kg | $1,67\times10^{-27}$ ✅ (4) |
| $r$ | m | $4,0\times10^{-15}$ [1] |

**Substituição:**

$$F_g=\frac{(6,67\times10^{-11}\,\mathrm{N\,m^2/kg^2})(1,67\times10^{-27}\,\mathrm{kg})^2}{(4,0\times10^{-15}\,\mathrm m)^2}.$$

**Cálculos:**

$$m_1m_2=(1,67)^2\times10^{-54}\,\mathrm{kg^2}=2,7889\times10^{-54}\,\mathrm{kg^2}.$$

$$F_g=\frac{6,67\times2,7889}{1,60}\times10^{-11-54+29}\,\mathrm N$$

$$F_g=11,626226875\times10^{-36}\,\mathrm N=1,1626226875\times10^{-35}\,\mathrm N.$$

**Resultado [3]:** $\boxed{F_g\approx1,2\times10^{-35}\,\mathrm N}$. Coincide com o professor após arredondamento. A força é atrativa: cada protão é puxado em direção ao outro.

#### 🟧 [4] Comparar as duas forças

**Objetivo:** perceber se a atração gravítica pode compensar a repulsão elétrica.

**Relação matemática:**

$$\mathcal R=\frac{F_e}{F_g}.$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $\mathcal R$ | 1 | a calcular [4] |
| $F_e$ | N | $14,423160627\ldots$ [2], sem arredondamento final |
| $F_g$ | N | $1,1626226875\times10^{-35}$ [3] |

**Substituição e cálculo:**

$$\mathcal R=\frac{14,423160627\ldots\,\mathrm N}{1,1626226875\times10^{-35}\,\mathrm N}\approx1,24057\times10^{36}.$$

A unidade N cancela-se. A repulsão elétrica é cerca de $10^{36}$ vezes mais intensa do que a atração gravítica.

Pela segunda lei de Newton (formulário p. 1), se considerarmos apenas estas duas forças em um mesmo protão, a sua soma não pode ser nula: têm sentidos contrários mas módulos muito diferentes. O sentido da resultante destas duas contribuições é o da repulsão elétrica. Não é preciso calcular a resultante de todo o núcleo.

**Resposta b):** $\boxed{F_g\approx1,2\times10^{-35}\,\mathrm N;\quad \mathcal R\approx1,24\times10^{36}}$. **Não**, a gravidade entre os dois protões é manifestamente insuficiente para os manter juntos contra a repulsão elétrica. A intensidade coincide com a solução impressa.

### Alínea c) — Estabilidade do núcleo

#### 🟧 [5] Identificar a interação responsável

**Objetivo:** interpretar os resultados [2]–[4]. Não é necessária outra fórmula física nem existem dados suficientes para calcular numericamente uma força nuclear.

| Informação | Origem | Interpretação |
|---|---|---|
| Repulsão elétrica | [2] | Muito maior do que a atração gravítica. |
| Atração gravítica | [3] | Desprezável nesta comparação. |
| Razão entre forças | [4] | Ordem de grandeza $10^{36}$. |

A conclusão quantitativa anterior é sustentada pelas fórmulas do formulário e da sebenta. A identificação seguinte é uma explicação qualitativa complementar de física nuclear: a **força nuclear forte (interação nuclear forte residual entre nucleões)** é responsável pela ligação de protões e neutrões no núcleo atómico. É uma interação de curto alcance, com uma componente atrativa nas separações nucleares adequadas. Não é uma simples força de atração constante a todas as distâncias. A estabilidade depende da estrutura quântica do núcleo e da competição entre as interações; nem todos os núcleos são estáveis. Não se pretende afirmar que a interação forte necessariamente domina a 4,0 fm para um par isolado.

**Resposta c):** a gravidade não explica a coesão nuclear. A interação responsável pela ligação dos nucleões é a **força nuclear forte** [5]. O professor não apresenta uma resposta explícita para esta alínea na imagem, pelo que não há valor ou texto oficial para comparar.

## 6. Verificação e interpretação física

### 6.1 Unidades

Para a lei de Coulomb:

$$[kq_1q_2/r^2]=\frac{\mathrm{N\,m^2}}{\mathrm C^2}\frac{\mathrm C^2}{\mathrm m^2}=\mathrm N.$$

Para a gravitação universal:

$$[Gm_1m_2/r^2]=\frac{\mathrm{N\,m^2}}{\mathrm{kg}^2}\frac{\mathrm{kg}^2}{\mathrm m^2}=\mathrm N.$$

### 6.2 Verificação independente da razão

Dividindo diretamente as duas leis já utilizadas, a distância é cancelada:

$$\frac{F_e}{F_g}=\frac{k e^2/r^2}{Gm_p^2/r^2}=\frac{k e^2}{Gm_p^2}.$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $k$ | $8,99\times10^9\,\mathrm{N\,m^2/C^2}$ | Formulário p. 2 |
| $e$ | $1,60217653\times10^{-19}\,\mathrm C$ | Formulário p. 2 |
| $G$ | $6,67\times10^{-11}\,\mathrm{N\,m^2/kg^2}$ | Formulário p. 2 |
| $m_p$ | $1,67\times10^{-27}\,\mathrm{kg}$ | ✅ (4) |
| $r$ | $4,0\times10^{-15}\,\mathrm m$ | [1], cancelado |
| $F_e/F_g$ | adimensional | [4], a verificar |

$$\frac{(8,99\times10^9)(1,60217653\times10^{-19})^2}{(6,67\times10^{-11})(1,67\times10^{-27})^2}\approx1,24057\times10^{36}.$$

Coincide com [4]. Ambas as leis variam com o inverso do quadrado da distância, pelo que, neste modelo clássico, a razão não depende da distância entre os dois protões.

### 6.3 Sinais e limites

As forças são positivas quando apresentadas em módulo. Os sentidos são distintos: repulsão para fora e atração para dentro. O esquema representa as duas interações separadamente e sem escala física dos comprimentos das setas. A comparação não demonstra que uma força nuclear tem módulo igual a 14 N; o exercício não fornece um modelo para calcular essa força. As leis clássicas usadas são estimativas de interações entre um par de partículas e não descrevem integralmente a dinâmica quântica nuclear.

## 7. Resumo para o exame

| Pergunta | O que recordar |
|---|---|
| **Matéria?** | «dois protões», «força repulsiva», «força gravitacional»: eletrostática e gravitação universal. |
| **Fórmulas?** | Coulomb, formulário p. 1; gravitação universal, sebenta p. 5, diapositivo 10 (exceção explícita); constantes, formulário p. 2. |
| **Hipóteses?** | Partículas pontuais, vácuo, comparação isolada de um par, modelo clássico. |
| **Resposta a)** | $F_e=14\,\mathrm N$ (repulsiva). |
| **Resposta b)** | $F_g=1,2\times10^{-35}\,\mathrm N$ (atrativa); não consegue compensar a repulsão. |
| **Resposta c)** | Força nuclear forte, responsável pela ligação dos nucleões. |
| **O que memorizar?** | Femto = $10^{-15}$; um protão tem carga $+e$; cargas iguais repelem-se; a gravitação entre massas é atrativa; comparar módulos antes de concluir sobre equilíbrio. |

**Para visualizar no VS Code:** manter o PNG na mesma pasta do Markdown e premir `Ctrl + Shift + V`. O ZIP inclui o Markdown, o PNG e uma alternativa JPEG.
