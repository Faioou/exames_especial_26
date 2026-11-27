![alt text](image-33.png)
![alt text](image-32.png)

## 1. Leitura do esquema

**Matéria:** Temática 2 — circuitos elétricos em corrente contínua (aulas 4 e 5).

Os pontos $a$ e $b$ são os dois nós comuns aos três ramos. Um **nó** é um ponto onde a corrente pode dividir-se ou reunir-se. Um **ramo**, neste exercício, é um percurso entre esses nós sem nenhuma derivação intermédia. Uma **malha** é um percurso fechado.

O circuito possui cinco resistências e três fontes. A placa maior de cada símbolo de bateria é o terminal positivo. Todas as fontes têm o terminal positivo virado para cima na figura. A numeração das resistências e as setas das correntes foram acrescentadas no esboço para facilitar o cálculo; não são novos dados do enunciado.

**Objetivo:** calcular $V_{ab}=V_a-V_b$ (a diferença de potencial de $a$ relativamente a $b$). O sinal importa: se for positivo, $a$ está a um potencial superior ao de $b$.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado / inscrição na figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Considere o circuito ao lado» | Rede com três ramos entre os mesmos dois nós, conforme a figura | Há divisão de corrente e malhas fechadas: aplicar as duas leis de Kirchhoff. |
| «1.00 Ω» (resistência superior esquerda) | ✅ (1) $R_1=1,00\,\Omega$ | Lei de Ohm; associação em série com $R_2$ porque não há derivação no ramo esquerdo. |
| «1.00 Ω» (resistência inferior esquerda) | ✅ (2) $R_2=1,00\,\Omega$ | Mesma corrente que $R_1$. |
| «4.00 Ω» (resistência central) | ✅ (3) $R_3=4,00\,\Omega$ | Lei de Ohm para a queda de tensão no ramo central. |
| «1.00 Ω» (resistência superior direita) | ✅ (4) $R_4=1,00\,\Omega$ | Associação em série com $R_5$; lei de Ohm. |
| «1.00 Ω» (resistência inferior direita) | ✅ (5) $R_5=1,00\,\Omega$ | Mesma corrente que $R_4$. |
| «2.00 V» (fonte esquerda) | ✅ (6) $\mathcal E_e=2,00\,\mathrm V$, positivo em cima | Variação de potencial com sinal determinado pela polaridade e pelo percurso da malha. |
| «4.00 V» (fonte central) | ✅ (7) $\mathcal E_c=4,00\,\mathrm V$, positivo em cima | A fonte central não pode ser ignorada ao calcular $V_{ab}$. |
| «2.00 V» (fonte direita) | ✅ (8) $\mathcal E_d=2,00\,\mathrm V$, positivo em cima | Aplicar a lei das malhas também à direita. |
| «determine a diferença de potencial entre a e b» | 🟧 [4] $V_{ab}=?$ | Somar algebricamente as variações de potencial ao longo de um caminho entre $b$ e $a$, usando a lei de Ohm e a polaridade das fontes. |

As correntes não são dadas: serão obtidas no passo [3]. Não se pode assumir que todas as resistências estão em série ou em paralelo apenas pela posição em que aparecem no desenho.

### Fundamentação nas sebentas

- **Aula 4_5.pdf, p. 2, diapositivo 6:** apresenta a relação entre diferença de potencial, resistência e corrente; fundamenta a aplicação da lei de Ohm aos resistores.
- **Aula 4_5.pdf, p. 3, diapositivo 9:** distingue força eletromotriz e tensão nos terminais de uma bateria com resistência interna. A igualdade entre ambas neste exercício depende da hipótese de fonte ideal.
- **Aula 4_5.pdf, p. 3, diapositivo 10:** os esquemas da lei dos nós e da lei das malhas mostram, respetivamente, a conservação das correntes nos nós e a soma algébrica nula das variações de potencial em percursos fechados.
- **Aula 4_5.pdf, p. 3, diapositivo 11:** representa resistências em série, com a mesma corrente e resistência equivalente igual à soma das resistências.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fontes ideais: resistência interna desprezável | A figura fornece tensões das fontes, sem resistências internas | Usar diretamente as tensões indicadas como diferenças de potencial nos terminais. |
| (Y) | Fios ideais e resistências óhmicas constantes | Modelo habitual do circuito representado | Não acrescentar quedas de tensão nos fios; aplicar $V=RI$. |
| (Z) | Regime estacionário de corrente contínua | Fontes contínuas e circuito apenas resistivo, sem elementos de armazenamento nem comutação indicada | Aplicar as leis de Kirchhoff ao circuito representado. |
| (W) | Sentidos de referência: $I_e$ e $I_d$ de $a$ para $b$; $I_c$ de $b$ para $a$ | Escolha didática; não constitui uma previsão dos sentidos reais | Formular as equações com sinais coerentes. Um resultado negativo significaria sentido inverso. |

Os valores fornecidos são suficientes no modelo ideal. Se existissem resistências internas desconhecidas nas fontes, a solução poderia alterar-se.

## 4. Fórmulas do formulário, símbolos SI e unidades de aplicação

Todas as expressões físicas de partida seguintes constam do **Formulário.pdf, p. 1**. As restantes igualdades serão deduzidas a partir delas ou são definições matemáticas de diferenças de potencial.

### 4.1. Resistências em série

Expressão original:

$$R_{eq}=\sum_i R_i$$

Justificação: ✅ (1), (2), (4), (5) e a topologia sem derivações intermédias de cada ramo exterior. Hipóteses (Y), (Z). O facto de existir uma fonte ideal entre os resistores não altera a igualdade das correntes; somamos apenas as resistências, conservando a fonte separadamente.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente da parte resistiva do ramo | $\Omega$ |
| $R_i$ | Resistência individual | $\Omega$ |
| $i$ | Índice de cada resistência | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_{eq}$ | $\Omega$ | $\Omega$ | [1] e [2], a calcular |
| $R_i$ | $\Omega$ | $\Omega$ | 1,00 para cada resistência exterior, ✅ (1), (2), (4), (5) |
| $i$ | — | — | Dois resistores por ramo exterior |

### 4.2. Lei de Ohm

Expressão original:

$$V=RI$$

Justificação: resistências ✅ (1) a (5) e pedido de diferença de potencial. Hipóteses (Y), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Queda de tensão algébrica no sentido de referência da corrente | V |
| $R$ | Resistência | $\Omega$ |
| $I$ | Corrente elétrica algébrica | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V$ | V | V | A calcular por $RI$ em cada ramo |
| $R$ | $\Omega$ | $\Omega$ | $R_e$ [1], $R_d$ [2], a calcular; $R_3=4,00$ ✅ (3) |
| $I$ | A | A | $I_e,I_d,I_c$ [3], a calcular |

### 4.3. Primeira lei de Kirchhoff — lei dos nós

Expressão original:

$$\sum_i I_i=0$$

Justificação: a figura mostra três ramos ligados ao nó $a$. Hipóteses (Y), (Z), (W). Adotamos sinal positivo para correntes que entram e negativo para correntes que saem.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_i$ | Corrente algébrica associada a um ramo | A |
| $i$ | Índice dos ramos | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_i$ | A | A | $+I_c,-I_e,-I_d$: [3], a calcular |
| $i$ | — | — | Três ramos ligados ao nó $a$ |

### 4.4. Segunda lei de Kirchhoff — lei das malhas

Expressão original:

$$\sum_i V_i=0$$

Justificação: a figura tem duas malhas independentes e fontes ✅ (6), (7), (8), além dos resistores ✅ (1) a (5). Hipóteses (X), (Y), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de potencial ao atravessar um componente | V |
| $i$ | Índice dos componentes percorridos | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_i$ (fontes) | V | V | $\pm2,00$, $\pm4,00$, $\pm2,00$, ✅ (6), (7), (8), sinal conforme percurso |
| $V_i$ (resistências) | V | V | $\pm R_eI_e,\pm R_dI_d,\pm R_3I_c$, a calcular; [1]–[3], ✅ (3) |
| $i$ | — | — | Componentes de cada malha |

**Regras dos sinais (deduzidas da definição de diferença de potencial e de $V=RI$):**

| Componente | Sentido em que o percorremos | Variação de potencial (final menos inicial) |
|---|---|---|
| Fonte ideal | De $-$ para $+$ | $+\mathcal E$ |
| Fonte ideal | De $+$ para $-$ | $-\mathcal E$ |
| Resistência | No sentido de referência de $I$ | $-RI$ |
| Resistência | Contra o sentido de referência de $I$ | $+RI$ |

Estas regras permitem trabalhar com correntes negativas sem trocar arbitrariamente os sinais das fontes.

## 5. Tabelas por objeto, unidades e incógnitas

Não há conversões numéricas a realizar: todas as resistências e tensões são dadas em unidades SI. As correntes serão calculadas em amperes.

### Ramo esquerdo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência superior | $R_1$ | ✅ (1) 1,00 Ω | Já SI | 1,00 Ω |
| Resistência inferior | $R_2$ | ✅ (2) 1,00 Ω | Já SI | 1,00 Ω |
| Fonte | $\mathcal E_e$ | ✅ (6) 2,00 V | Já SI | 2,00 V |
| Resistência equivalente | $R_e$ | [1] | Soma dos dois resistores | A calcular |
| Corrente | $I_e$ | [3] | Kirchhoff | A calcular |

### Ramo central

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência | $R_3$ | ✅ (3) 4,00 Ω | Já SI | 4,00 Ω |
| Fonte | $\mathcal E_c$ | ✅ (7) 4,00 V | Já SI | 4,00 V |
| Corrente | $I_c$ | [3] | Kirchhoff | A calcular |

### Ramo direito

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência superior | $R_4$ | ✅ (4) 1,00 Ω | Já SI | 1,00 Ω |
| Resistência inferior | $R_5$ | ✅ (5) 1,00 Ω | Já SI | 1,00 Ω |
| Fonte | $\mathcal E_d$ | ✅ (8) 2,00 V | Já SI | 2,00 V |
| Resistência equivalente | $R_d$ | [2] | Soma dos dois resistores | A calcular |
| Corrente | $I_d$ | [3] | Kirchhoff | A calcular |

### Conjunto — terminais a e b

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Diferença de potencial | $V_{ab}$ | [4] | Soma algébrica de variações de potencial de $b$ para $a$ | A calcular |

Ordem de cálculo: 🟧 [1] $R_e$ → [2] $R_d$ → [3] sistema das correntes → [4] $V_{ab}$.

## 6. Resolução passo a passo

### 🟧 [1] Determinar a resistência equivalente do ramo esquerdo

**Objetivo:** reduzir a parte resistiva do ramo esquerdo sem eliminar a fonte.

**Fórmula original — Formulário.pdf, p. 1:**

$$R_{eq}=\sum_i R_i$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R_{eq}=R_e$ | $\Omega$ | A calcular [1] |
| $R_1$ | $\Omega$ | 1,00 ✅ (1) |
| $R_2$ | $\Omega$ | 1,00 ✅ (2) |
| $i$ | — | 1 e 2, resistores em série |

**Substituição e cálculo** (Y), (Z):

$$R_e=R_1+R_2=1,00\,\Omega+1,00\,\Omega$$

**Resultado [1]:**

$$\boxed{R_e=2,00\,\Omega}$$

O ramo esquerdo mantém a sua fonte de 2,00 V. Usaremos $R_e$ no sistema de equações.

### 🟧 [2] Determinar a resistência equivalente do ramo direito

**Objetivo:** reduzir a parte resistiva do ramo direito.

**Fórmula original — Formulário.pdf, p. 1:**

$$R_{eq}=\sum_i R_i$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R_{eq}=R_d$ | $\Omega$ | A calcular [2] |
| $R_4$ | $\Omega$ | 1,00 ✅ (4) |
| $R_5$ | $\Omega$ | 1,00 ✅ (5) |
| $i$ | — | 4 e 5, resistores em série |

**Substituição e cálculo** (Y), (Z):

$$R_d=R_4+R_5=1,00\,\Omega+1,00\,\Omega$$

**Resultado [2]:**

$$\boxed{R_d=2,00\,\Omega}$$

O ramo direito mantém a sua fonte de 2,00 V. Temos agora três ramos com resistências de 2, 4 e 2 Ω, cada um com a respetiva fonte.

### 🟧 [3] Determinar as correntes dos três ramos

**Objetivo:** obter as correntes necessárias para determinar a queda de tensão nos resistores. São três incógnitas simultâneas, pelo que precisamos de três equações independentes.

**Fórmulas originais — Formulário.pdf, p. 1:**

$$\sum_i I_i=0\qquad \sum_i V_i=0\qquad V=RI$$

**Valores e origem (X), (Y), (Z), (W):**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $I_i$ | A | $I_c,I_e,I_d$ a calcular [3] |
| $V_i$ (fontes) | V | $\pm\mathcal E_e,\pm\mathcal E_c,\pm\mathcal E_d$, conforme percurso |
| $V_i$ (resistores) | V | A calcular por $\pm RI$ |
| $i$ | — | Índice de ramo ou componente, conforme a lei |
| $V$ | V | Queda de tensão algébrica $RI$, a calcular |
| $R$ | $\Omega$ | $R_e=2,00$ [1], $R_d=2,00$ [2], $R_3=4,00$ ✅ (3) |
| $I$ | A | $I_e,I_d,I_c$, a calcular [3] |
| $\mathcal E_e$ | V | 2,00 ✅ (6) |
| $\mathcal E_c$ | V | 4,00 ✅ (7) |
| $\mathcal E_d$ | V | 2,00 ✅ (8) |

#### 3.1. Equação do nó a

Pelo desenho escolhido, $I_c$ entra em $a$ e $I_e$ e $I_d$ saem de $a$.

| Corrente | Sinal | Valor nesta fase |
|---|---|---|
| $I_c$ | $+$ | A calcular [3] |
| $I_e$ | $-$ | A calcular [3] |
| $I_d$ | $-$ | A calcular [3] |

Substituindo na lei dos nós:

$$I_c-I_e-I_d=0$$

$$\boxed{I_c=I_e+I_d}\tag{N}$$

#### 3.2. Equação da malha esquerda

Percurso escolhido: $b\rightarrow a$ pelo ramo central, depois $a\rightarrow b$ pelo ramo esquerdo. Em cada percurso, percorremos os resistores no sentido das respetivas correntes de referência.

| Componente, pela ordem do percurso | Variação de potencial | Substituição |
|---|---|---|
| Fonte central: de − para + | $+\mathcal E_c$ | $+4,00\,\mathrm V$ |
| Resistência central: no sentido de $I_c$ | $-R_3I_c$ | $-(4,00\,\Omega)I_c$ |
| Resistência superior esquerda | $-R_1I_e$ | $-(1,00\,\Omega)I_e$ |
| Fonte esquerda: de + para − | $-\mathcal E_e$ | $-2,00\,\mathrm V$ |
| Resistência inferior esquerda | $-R_2I_e$ | $-(1,00\,\Omega)I_e$ |

Aplicando $\sum_i V_i=0$ e agrupando os resistores exteriores:

$$\mathcal E_c-R_3I_c-\mathcal E_e-R_eI_e=0$$

$$4,00\,\mathrm V-(4,00\,\Omega)I_c-2,00\,\mathrm V-(2,00\,\Omega)I_e=0$$

$$\boxed{(4,00\,\Omega)I_c+(2,00\,\Omega)I_e=2,00\,\mathrm V}\tag{L}$$

#### 3.3. Equação da malha direita

Percurso escolhido: $b\rightarrow a$ pelo ramo central e $a\rightarrow b$ pelo ramo direito.

| Componente, pela ordem do percurso | Variação de potencial | Substituição |
|---|---|---|
| Fonte central: de − para + | $+\mathcal E_c$ | $+4,00\,\mathrm V$ |
| Resistência central | $-R_3I_c$ | $-(4,00\,\Omega)I_c$ |
| Resistência superior direita | $-R_4I_d$ | $-(1,00\,\Omega)I_d$ |
| Fonte direita: de + para − | $-\mathcal E_d$ | $-2,00\,\mathrm V$ |
| Resistência inferior direita | $-R_5I_d$ | $-(1,00\,\Omega)I_d$ |

$$\mathcal E_c-R_3I_c-\mathcal E_d-R_dI_d=0$$

$$4,00\,\mathrm V-(4,00\,\Omega)I_c-2,00\,\mathrm V-(2,00\,\Omega)I_d=0$$

$$\boxed{(4,00\,\Omega)I_c+(2,00\,\Omega)I_d=2,00\,\mathrm V}\tag{D}$$

#### 3.4. Resolver o sistema de três equações

Dividindo (L) e (D) por $1\,\Omega$, e usando $\mathrm V/\Omega=\mathrm A$, temos:

$$\begin{cases}I_c=I_e+I_d\\4I_c+2I_e=2\,\mathrm A\\4I_c+2I_d=2\,\mathrm A\end{cases}$$

Subtraindo a terceira equação da segunda:

$$2I_e-2I_d=0\quad\Longrightarrow\quad I_e=I_d$$

A igualdade das correntes resulta das equações, e não apenas da aparência simétrica do desenho. Substituindo na primeira equação:

$$I_c=2I_e$$

Substituindo na segunda:

$$4(2I_e)+2I_e=2\,\mathrm A$$

$$10I_e=2\,\mathrm A$$

$$I_e=\frac{2}{10}\,\mathrm A=0,200\,\mathrm A$$

$$I_d=I_e=0,200\,\mathrm A$$

$$I_c=2(0,200\,\mathrm A)=0,400\,\mathrm A$$

**Resultado [3]:**

$$\boxed{I_e=I_d=0,200\,\mathrm A\qquad I_c=0,400\,\mathrm A}$$

Os três sinais são positivos: os sentidos reais são os escolhidos no esquema. Nos ramos exteriores a corrente vai de $a$ para $b$; no central, de $b$ para $a$. As duas resistências de cada ramo exterior são atravessadas pela respetiva corrente de ramo.

### 🟧 [4] Determinar a diferença de potencial entre a e b

**Objetivo:** encontrar $V_{ab}=V_a-V_b$. É mais simples percorrer o ramo central, que tem apenas uma resistência e uma fonte.

**Fórmulas originais — Formulário.pdf, p. 1:**

$$V=RI\qquad \sum_i V_i=0$$

A diferença $V_{ab}$ é a variação de potencial no percurso de $b$ até $a$; equivalentemente, podemos fechar esse percurso contabilizando o regresso com variação $-V_{ab}$. Pela lei das malhas e pela lei de Ohm, no ramo central (X), (Y), (Z), (W):

$$\mathcal E_c-R_3I_c-V_{ab}=0$$

$$V_{ab}=\mathcal E_c-R_3I_c$$

**Valores e origem:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $V_{ab}$ | V | A calcular [4] |
| $V_i$ | V | $+\mathcal E_c,-R_3I_c,-V_{ab}$, sinais do percurso |
| $i$ | — | Índice das três parcelas |
| $V$ | V | $R_3I_c$, a determinar na substituição |
| $R=R_3$ | $\Omega$ | 4,00 ✅ (3) |
| $I=I_c$ | A | 0,400 [3] |
| $\mathcal E_c$ | V | 4,00 ✅ (7) |
| $V_a,V_b$ | V | Potenciais absolutos não fixados; só a diferença é necessária |

**Substituição:**

$$V_{ab}=4,00\,\mathrm V-(4,00\,\Omega)(0,400\,\mathrm A)$$

Como $\Omega\cdot\mathrm A=\mathrm V$:

$$V_{ab}=4,00\,\mathrm V-1,60\,\mathrm V=2,40\,\mathrm V$$

**Resultado [4] — resposta final:**

$$\boxed{V_{ab}=+2,40\,\mathrm V=\frac{12}{5}\,\mathrm V}$$

O ponto $a$ está 2,40 V acima do potencial do ponto $b$. Se a pergunta fosse $V_{ba}$, a resposta seria $-2,40\,\mathrm V$.

**Comparação com o professor:** a resposta impressa é $V_{a,b}=12/5\,\mathrm V$. Coincide exatamente com o resultado deduzido.

## 7. Verificação e interpretação física

### 7.1. Lei dos nós

Com os valores de [3], a expressão original $\sum_i I_i=0$ dá:

$$0,400\,\mathrm A-0,200\,\mathrm A-0,200\,\mathrm A=0$$

A corrente que entra em $a$ coincide com a soma das correntes que saem.

### 7.2. Confirmar a diferença de potencial por outros caminhos

**Fórmulas de partida (formulário, p. 1):** $V=RI$ e $\sum_i V_i=0$.

Percorremos agora os ramos exteriores de $b$ para $a$, isto é, contra o sentido das correntes exteriores. Subimos de − para + nas fontes. Portanto, tanto a subida de potencial na fonte como as variações nos resistores são positivas neste percurso.

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $V_{ab}$ | A confirmar [4] | V |
| $R_e,R_d$ | 2,00 [1], [2] | Ω |
| $I_e,I_d$ | 0,200 [3] | A |
| $\mathcal E_e,\mathcal E_d$ | 2,00 ✅ (6), (8) | V |

Ramo esquerdo:

$$V_{ab}=\mathcal E_e+R_eI_e=2,00\,\mathrm V+(2,00\,\Omega)(0,200\,\mathrm A)=2,40\,\mathrm V$$

Ramo direito:

$$V_{ab}=\mathcal E_d+R_dI_d=2,00\,\mathrm V+(2,00\,\Omega)(0,200\,\mathrm A)=2,40\,\mathrm V$$

Os três caminhos conduzem ao mesmo valor: a diferença de potencial entre dois nós não depende do caminho escolhido. As unidades e os sinais são coerentes.

### 7.3. Interpretação

A fonte central de 4 V faz circular corrente para os ramos exteriores com fontes de 2 V. Não se deve confundir a tensão de uma fonte com a tensão entre $a$ e $b$: existem resistores em cada ramo, nos quais também ocorre variação de potencial. Tampouco se pode reduzir diretamente todas as resistências a uma resistência equivalente passiva entre $a$ e $b$ e ignorar as três fontes ativas.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «Circuito» com três ramos e pedido de «diferença de potencial» — circuitos resistivos de corrente contínua, lei de Ohm e Kirchhoff. |
| Fórmulas? | $R_{eq}=\sum_i R_i$ para resistências sem derivações; $V=RI$ para os resistores; $\sum_i I_i=0$ para os nós; $\sum_i V_i=0$ para as malhas. Todas no formulário, p. 1. |
| Hipóteses? | Fontes ideais (X), fios e resistências ideais/óhmicas (Y), regime estacionário (Z), sentidos de referência escolhidos (W). |
| Resposta? | $V_{ab}=+2,40\,\mathrm V=12/5\,\mathrm V$. |
| O que memorizar? | Identificar nós e polaridades antes de escrever equações; escolher sentidos de referência; fonte de − para + aumenta o potencial; resistência no sentido da corrente diminui-o; uma corrente negativa indica sentido inverso; $V_{ab}$ significa $V_a-V_b$. |

## 9. Ficheiros e visualização

A imagem PNG deve ficar na mesma pasta que este Markdown. No VS Code, abrir este ficheiro e pressionar **Ctrl + Shift + V**. As equações usam delimitadores `$...$` e `$$...$$`. A versão JPEG do esquema é uma alternativa de visualização. Não é necessário alterar os caminhos relativos após extrair o ZIP.
