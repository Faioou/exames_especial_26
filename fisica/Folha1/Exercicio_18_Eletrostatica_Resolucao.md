# Exercício 18 — Eletrostática | Sobreposição de campos elétricos

![Esboço visual](Esquema_Exercicio_18_Eletrostatica.png)

## 1. Fundamentação exclusivamente a partir do enunciado

### 1.1. Leitura física

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Três cargas elétricas pontuais, do mesmo módulo» | Três fontes de campo; ✅ (1) $|q_A|=|q_B|=|q_C|=15\,\mu\mathrm C$, da frase seguinte | O campo de cada carga é calculado pela expressão de carga pontual do formulário; os campos somam-se vetorialmente. |
| «ocupam os vértices de um quadrado de lado L, como se representa na figura» | ✅ (2) $L=4\,\mathrm{cm}$, da frase seguinte; geometria quadrada | Duas cargas ficam à distância de um lado e a terceira à distância da diagonal. Usar Pitágoras antes da fórmula do campo. |
| «Considere que L = 4 cm e q = 15μC» | Confirma ✅ (1) e ✅ (2) | Converter comprimento e carga para SI antes da substituição. |
| Figura: $+q$ no vértice superior esquerdo, $-q$ no superior direito e $+q$ no inferior direito | ✅ (3) $q_A=+15\,\mu\mathrm C$; ✅ (4) $q_B=-15\,\mu\mathrm C$; ✅ (5) $q_C=+15\,\mu\mathrm C$ | O sinal determina o sentido dos campos, não um módulo negativo. |
| «Represente, esquematicamente no vértice vazio do quadrado, o campo elétrico produzido por cada carga, e o campo resultante nesse vértice.» | Alínea a): identificar a direção e o sentido dos quatro vetores no ponto $P$ | Campo de carga positiva aponta para fora; campo de carga negativa aponta para a carga. Aplicar sobreposição. |
| «Calcule o campo elétrico total nesse vértice.» | Alínea b): vetor $\vec E_P$ e respetivo módulo, a calcular | Somar componentes segundo $x$ e $y$, não os módulos indiscriminadamente. |
| «Calcule a força total produzida sobre uma carga de -10μC colocada nesse vértice.» | ✅ (6) $q_0=-10\,\mu\mathrm C$ | Aplicar $\vec F=q_0\vec E_P$; como $q_0<0$, a força tem sentido oposto ao campo. |

**Notação introduzida:** $A$ é o vértice superior esquerdo, $B$ o superior direito, $C$ o inferior direito e $P$ o vértice inferior esquerdo (vazio). Estes nomes não constam do enunciado; servem para organizar a resolução.

### 1.2. Conceitos na sebenta

Fonte: `2_3_aulas_cargas_campos_potencial.pdf` (numeração de páginas do PDF e dos diapositivos impressos).

| Página / diapositivo | Conceito confirmado | Aplicação neste exercício |
|---|---|---|
| p. 5, diap. 9 | Atração e repulsão de cargas | Sentidos dos campos, definidos com uma carga de prova positiva. |
| p. 5, diap. 10 | Lei de Coulomb e constante $k_e=8,9875\times10^9\,\mathrm{N\,m^2/C^2}$ | Valor de $k$ utilizado, sem arredondar prematuramente. |
| p. 7, diap. 13–14 | Sobreposição das forças e definição do campo a partir da força sobre carga de prova | Justifica a soma vetorial e a distinção entre campo e força. |
| p. 8, diap. 15–16 | Campo de cargas pontuais e soma vetorial dos campos; sentidos para cargas positivas e negativas | Construção dos vetores e cálculo de $\vec E_P$. |
| p. 9, diap. 17 | Efeito do sinal da carga num campo elétrico | A força numa carga negativa é contrária ao campo. |

O **campo elétrico** descreve a força por unidade de carga de prova positiva. Existe no vértice vazio, mesmo que ainda não se coloque lá a carga de alínea c). A intensidade mede-se em N/C, equivalente a V/m.

## 2. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Cargas pontuais fixas nas posições desenhadas; não há outras fontes de campo relevantes. | O enunciado identifica três cargas pontuais e posições definidas. | Aplicar o campo de cada carga e a sobreposição. |
| (Y) | Meio com permissividade do vazio (ou ar aproximado pelo vazio). | Não é referido um dielétrico; é a convenção do modelo da sebenta. | Usar a constante de Coulomb do diap. 10. |
| (Z) | Referencial cartesiano com origem em $P$, $+x$ para a direita e $+y$ para cima. | Escolha didática de coordenadas; a figura não contém eixos. | Exprimir componentes e sinais sem ambiguidade. |
| (W) | A carga de prova não altera as posições nem os valores das três fontes. | O enunciado pede a força ao colocá-la no vértice; não descreve rearranjos. | Reutilizar o campo de b) em c). Excluir a contribuição da própria carga para a força sobre si mesma. |

A ausência de informação sobre o meio não demonstra que seja vácuo: o resultado numérico é condicionado a (Y). A orientação absoluta dos eixos é escolhida, mas a orientação física dos vetores em relação ao quadrado não depende dessa escolha.

## 3. Fórmulas do formulário, símbolos e unidades SI

### F1 — Campo elétrico de uma carga pontual

**Original do Formulário.pdf, p. 1:**

$$|\vec E|=k\frac{q}{r^2}$$

No membro direito, para calcular um **módulo**, interpretar $q$ como $|q|$ (a expressão impressa não explicita as barras). O sinal é usado separadamente para a orientação do vetor, conforme os diap. 15–16 da sebenta.

**Justificação:** ✅ (1)–(5), cargas pontuais e posições geométricas; hipóteses (X), (Y), (Z).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\vec E$ | Campo elétrico vetorial | N/C |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga fonte (módulo no cálculo escalar) | C |
| $r$ | Distância da carga fonte ao ponto de observação | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | $8,9875\times10^9$, sebenta p. 5, diap. 10 |
| $q$ | C | C | ✅ (1), conversão [2] a calcular |
| $r$ | m | m | ✅ (2), [1] e [3] a calcular |
| $|\vec E|$ | N/C | N/C | [4] e [5] a calcular |

### F2 — Força elétrica

**Original do Formulário.pdf, p. 1:**

$$\vec F=q\vec E$$

**Justificação:** ✅ (6) e pedido da força sobre a carga colocada em $P$; hipóteses (X), (Y), (Z), (W).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga que sofre a força, com sinal | C |
| $\vec E$ | Campo externo no ponto onde se encontra a carga | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q$ | C | C | ✅ (6), [9] a calcular |
| $\vec E$ | N/C | N/C | [7] a calcular |
| $\vec F$ | N | N | [10] a calcular |

### Relações deduzidas e ferramentas matemáticas

A sobreposição é confirmada na sebenta (p. 7–8, diap. 13, 15 e 16). Pode também deduzir-se a expressão do campo total a partir de F2: para uma carga de prova não nula, a soma das forças individuais satisfaz

$$q_0\vec E_P=\sum_i q_0\vec E_i=q_0\sum_i\vec E_i\quad\Rightarrow\quad \vec E_P=\vec E_A+\vec E_B+\vec E_C.$$

A carga de prova cancela-se; não é necessário conhecer o seu valor para a alínea b). A soma vetorial é aplicada a campos no **mesmo ponto**.

Pitágoras, seno e cosseno, adição de componentes e conversões de unidades são relações matemáticas, não fórmulas físicas adicionais. Usaremos $\vec e_x$ e $\vec e_y$ como versores (sem unidade, módulo 1).

## 4. Cadeia de incógnitas

| Referência | Grandeza | Unidade escolhida | Estado inicial |
|---|---|---|---|
| 🟧 [1] | $L$ | m | a calcular |
| 🟧 [2] | $|q|$ | C | a calcular |
| 🟧 [3] | $r_B$ | m | a calcular |
| 🟧 [4] | $|\vec E_A|=|\vec E_C|$ | N/C | a calcular |
| 🟧 [5] | $|\vec E_B|$ | N/C | a calcular |
| 🟧 [6] | $E_{Bx},E_{By}$ | N/C | a calcular |
| 🟧 [7] | $\vec E_P$ | N/C | a calcular |
| 🟧 [8] | $|\vec E_P|$ | N/C | a calcular |
| 🟧 [9] | $q_0$ | C | a calcular |
| 🟧 [10] | $\vec F_P$ | N | a calcular |

## 5. Tabelas por objeto (antes dos cálculos)

### Carga A — superior esquerda

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_A$ | ✅ (3), $+15\,\mu\mathrm C$ | [2], conservar sinal + | a calcular |
| Distância a P | $r_A$ | ✅ (2), um lado | $r_A=L$, [1] | a calcular |
| Campo | $\vec E_A$ | F1, (X)–(Z) | Módulo [4], orientação em a) | a calcular |

### Carga B — superior direita

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_B$ | ✅ (4), $-15\,\mu\mathrm C$ | [2], conservar sinal − | a calcular |
| Distância a P | $r_B$ | Diagonal do quadrado, ✅ (2) | Pitágoras [3] | a calcular |
| Campo | $\vec E_B$ | F1, (X)–(Z) | Módulo [5], componentes [6] | a calcular |

### Carga C — inferior direita

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_C$ | ✅ (5), $+15\,\mu\mathrm C$ | [2], conservar sinal + | a calcular |
| Distância a P | $r_C$ | ✅ (2), um lado | $r_C=L$, [1] | a calcular |
| Campo | $\vec E_C$ | F1, (X)–(Z) | Módulo [4], orientação em a) | a calcular |

### Vértice P / carga de prova (apenas c)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campo externo | $\vec E_P$ | Três fontes | Soma [7], módulo [8] | a calcular |
| Carga de prova | $q_0$ | ✅ (6), $-10\,\mu\mathrm C$ | [9] | a calcular |
| Força | $\vec F_P$ | F2, (W) | Multiplicação escalar [10] | a calcular |

## 6. Resolução

### Alínea a) — Representação e sentido dos campos

O esquema inicial representa os três vetores com origem em $P$, porque é aí que se pretende conhecer o campo.

1. **Carga A positiva:** uma carga de prova positiva em $P$ seria repelida pela carga A situada por cima. Logo, $\vec E_A$ aponta verticalmente para baixo, segundo $-\vec e_y$.
2. **Carga B negativa:** uma carga de prova positiva em $P$ seria atraída para B. Logo, $\vec E_B$ aponta ao longo da diagonal, para cima e para a direita; forma $45^\circ$ com $+x$.
3. **Carga C positiva:** uma carga de prova positiva em $P$ seria repelida por C, à direita. Logo, $\vec E_C$ aponta horizontalmente para a esquerda, segundo $-\vec e_x$.

A e C estão à mesma distância de P e têm cargas de igual módulo. B está mais longe: a diagonal vale $\sqrt2$ vezes o lado. Pela fórmula F1, o seu campo tem metade do módulo do campo de A ou C, pois a distância entra ao quadrado. Consequentemente, nenhuma das componentes positivas de B consegue anular as componentes negativas de A e C. Por simetria, as componentes da resultante são iguais.

**Resposta a):** o campo resultante aponta para baixo e para a esquerda, na diagonal que passa por P (sentido oposto a P → B). O esquema no início do ficheiro constitui a representação pedida. O módulo e as componentes serão calculados em b). A resposta impressa do professor não apresenta um esquema; a direção é compatível com as suas componentes negativas de campo.

### Alínea b) — Campo elétrico total

#### 🟧 [1] Converter o lado do quadrado

**Relação de conversão:** $1\,\mathrm{cm}=10^{-2}\,\mathrm m$ (não é fórmula física).

| Símbolo | Valor | Origem |
|---|---|---|
| $L$ em cm | 4 cm | ✅ (2) |
| $L$ em m | a calcular | [1] |

$$L=4\times10^{-2}\,\mathrm m=0,04\,\mathrm m.$$

**Resultado [1]:** $L=r_A=r_C=0,04\,\mathrm m$. Usaremos esta distância para as cargas dos vértices adjacentes a P.

#### 🟧 [2] Converter o módulo das cargas fonte

**Relação de conversão:** $1\,\mu\mathrm C=10^{-6}\,\mathrm C$.

| Símbolo | Valor | Origem |
|---|---|---|
| $|q|$ | $15\,\mu\mathrm C$ | ✅ (1) |
| $|q|$ em C | a calcular | [2] |

$$|q|=15\times10^{-6}\,\mathrm C=1,5\times10^{-5}\,\mathrm C.$$

**Resultado [2]:** $|q|=1,5\times10^{-5}\,\mathrm C$. Assim $q_A=q_C=+1,5\times10^{-5}\,\mathrm C$ e $q_B=-1,5\times10^{-5}\,\mathrm C$. Segue-se a determinação da distância à carga B.

#### 🟧 [3] Distância da carga B a P

**Relação geométrica de Pitágoras:** $r_B^2=L^2+L^2$.

| Símbolo | Valor | Origem |
|---|---|---|
| $L$ | $0,04\,\mathrm m$ | [1] |
| $r_B$ | a calcular, m | [3] |

$$r_B=\sqrt{(0,04\,\mathrm m)^2+(0,04\,\mathrm m)^2}=\sqrt{0,0032\,\mathrm{m^2}}=0,04\sqrt2\,\mathrm m.$$

**Resultado [3]:** $r_B\approx0,05656854\,\mathrm m$, com $r_B^2=0,0032\,\mathrm{m^2}$ exatamente a partir dos dados escritos. Usar o quadrado exato evita erros de arredondamento.

#### 🟧 [4] Módulos dos campos de A e C

**Fórmula original F1, Formulário.pdf p. 1:** $|\vec E|=kq/r^2$ (módulo de $q$).

Justificação: ✅ (1)–(3), ✅ (5); hipóteses (X), (Y), (Z). A e C possuem o mesmo módulo de carga e a mesma distância ao ponto de observação, pelo que os seus campos têm módulos iguais (não necessariamente vetores iguais).

| Símbolo | Valor (SI) | Origem |
|---|---|---|
| $k$ | $8,9875\times10^9\,\mathrm{N\,m^2/C^2}$ | Sebenta p. 5, diap. 10 |
| $|q_A|=|q_C|$ | $15\times10^{-6}\,\mathrm C$ | [2] |
| $r_A=r_C$ | $0,04\,\mathrm m$ | [1] |
| $|\vec E_A|=|\vec E_C|$ | a calcular, N/C | [4] |

$$|\vec E_A|=|\vec E_C|=\frac{(8,9875\times10^9\,\mathrm{N\,m^2/C^2})(15\times10^{-6}\,\mathrm C)}{(0,04\,\mathrm m)^2}$$

$$=\frac{134812,5}{0,0016}\,\mathrm{N/C}=84257812,5\,\mathrm{N/C}.$$

**Resultado [4]:** $E_A=E_C=8,42578125\times10^7\,\mathrm{N/C}$, em módulo. Incorporando os sentidos demonstrados em a):

$$\vec E_A=-84257812,5\,\vec e_y\,\mathrm{N/C},\qquad \vec E_C=-84257812,5\,\vec e_x\,\mathrm{N/C}.$$

Precisamos agora do campo da carga diagonal B.

#### 🟧 [5] Módulo do campo de B

**Fórmula original F1, Formulário.pdf p. 1:** $|\vec E|=kq/r^2$, interpretando $q$ como módulo.

Justificação: ✅ (1), (2), (4), hipóteses (X)–(Z). O sinal negativo da carga B indica atração da carga de prova positiva, não um módulo negativo.

| Símbolo | Valor (SI) | Origem |
|---|---|---|
| $k$ | $8,9875\times10^9\,\mathrm{N\,m^2/C^2}$ | Sebenta p. 5, diap. 10 |
| $|q_B|$ | $15\times10^{-6}\,\mathrm C$ | [2] |
| $r_B$ | $0,04\sqrt2\,\mathrm m$ | [3] |
| $|\vec E_B|$ | a calcular, N/C | [5] |

$$|\vec E_B|=\frac{(8,9875\times10^9)(15\times10^{-6})}{(0,04\sqrt2)^2}\,\mathrm{N/C}=\frac{134812,5}{0,0032}\,\mathrm{N/C}.$$

**Resultado [5]:** $|\vec E_B|=42128906,25\,\mathrm{N/C}$, exatamente metade de [4]. O vetor aponta para B, mas ainda temos de o decompor pelos eixos.

#### 🟧 [6] Componentes do campo de B

**Relações trigonométricas:** $E_{Bx}=E_B\cos\theta$, $E_{By}=E_B\sin\theta$. Aqui $E_B=|\vec E_B|$ e $\theta$ é medido desde $+x$.

| Símbolo | Valor | Origem |
|---|---|---|
| $E_B$ | $42128906,25\,\mathrm{N/C}$ | [5] |
| $\theta$ | $45^\circ=\pi/4\,\mathrm{rad}$ | Diagonal de um quadrado, ✅ (2), (Z) |
| $E_{Bx},E_{By}$ | a calcular, N/C | [6] |

O triângulo formado pela diagonal possui dois catetos iguais; logo $\cos45^\circ=\sin45^\circ=1/\sqrt2$. Ambas as componentes são positivas porque a seta aponta para cima e para a direita.

$$E_{Bx}=42128906,25\frac{1}{\sqrt2}\,\mathrm{N/C}=29789635,2933\ldots\,\mathrm{N/C}$$

$$E_{By}=42128906,25\frac{1}{\sqrt2}\,\mathrm{N/C}=29789635,2933\ldots\,\mathrm{N/C}.$$

**Resultado [6]:** $\vec E_B\approx(29,7896353\times10^6\vec e_x+29,7896353\times10^6\vec e_y)\,\mathrm{N/C}$. Agora já conhecemos todas as componentes dos três campos.

#### 🟧 [7] Campo elétrico total — soma vetorial

**Relação deduzida de F2 (Formulário.pdf, p. 1) e confirmada na sebenta p. 8, diap. 15–16:**

$$\vec E_P=\vec E_A+\vec E_B+\vec E_C.$$

| Símbolo | Componente x (N/C) | Componente y (N/C) | Origem |
|---|---:|---:|---|
| $\vec E_A$ | 0 | −84257812,5 | [4] e a) |
| $\vec E_B$ | +29789635,2933… | +29789635,2933… | [6] |
| $\vec E_C$ | −84257812,5 | 0 | [4] e a) |
| $\vec E_P$ | a calcular | a calcular | [7] |

Substituição em N/C, segundo os versores:

$$\vec E_P=\left(0+\frac{42128906,25}{\sqrt2}-84257812,5\right)\vec e_x+\left(-84257812,5+\frac{42128906,25}{\sqrt2}+0\right)\vec e_y.$$

$$E_{Px}=E_{Py}=\left(\frac{42128906,25}{\sqrt2}-84257812,5\right)\,\mathrm{N/C}=-54468177,20665\ldots\,\mathrm{N/C}.$$

**Resultado [7]:**

$$\boxed{\vec E_P\approx(-54,4682\times10^6\vec e_x-54,4682\times10^6\vec e_y)\,\mathrm{N/C}}.$$

O campo aponta para baixo e para a esquerda. A direção é a diagonal; o sentido faz $225^\circ$ com $+x$ (ou $-135^\circ$). As componentes são necessariamente iguais, por simetria. Falta calcular o módulo pedido.

#### 🟧 [8] Módulo do campo elétrico total

**Relação matemática (norma euclidiana):** $|\vec E_P|=\sqrt{E_{Px}^2+E_{Py}^2}$.

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $E_{Px}$ | $-54468177,20665\ldots\,\mathrm{N/C}$ | [7] |
| $E_{Py}$ | $-54468177,20665\ldots\,\mathrm{N/C}$ | [7] |
| $|\vec E_P|$ | a calcular, N/C | [8] |

$$|\vec E_P|=\sqrt{(-54468177,20665\ldots)^2+(-54468177,20665\ldots)^2}\,\mathrm{N/C}$$

$$=\sqrt2\,(54468177,20665\ldots)\,\mathrm{N/C}=77029634,92339\ldots\,\mathrm{N/C}.$$

**Resposta b) [7]–[8]:**

$$\boxed{\vec E_P\approx-5,45\times10^7\vec e_x-5,45\times10^7\vec e_y\quad(\mathrm{N/C})}$$

$$\boxed{|\vec E_P|\approx7,70\times10^7\,\mathrm{N/C}}$$

Comparação: o professor indica $77,0\times10^6\,\mathrm{N/C}$, que coincide após arredondamento. As componentes impressas, $-54,41\times10^6$ e $-54,5\times10^6\,\mathrm{N/C}$, apresentam pequena diferença entre si; na geometria fornecida devem ser exatamente iguais. A diferença pode resultar de arredondamentos ou de uma gralha. Não se alteram os dados para a reproduzir. A precisão exibida serve para estudo e comparação; os dados iniciais são aproximados.

### Alínea c) — Força elétrica sobre a carga negativa

#### 🟧 [9] Converter a carga de prova com o sinal

**Conversão:** $1\,\mu\mathrm C=10^{-6}\,\mathrm C$.

| Símbolo | Valor | Origem |
|---|---|---|
| $q_0$ | $-10\,\mu\mathrm C$ | ✅ (6) |
| $q_0$ em C | a calcular | [9] |

$$q_0=-10\times10^{-6}\,\mathrm C=-1,0\times10^{-5}\,\mathrm C.$$

**Resultado [9]:** $q_0=-1,0\times10^{-5}\,\mathrm C$. Neste passo o sinal é indispensável: não estamos a calcular um módulo de carga, mas a força vetorial.

#### 🟧 [10] Força elétrica total

**Fórmula original F2, Formulário.pdf, p. 1:**

$$\vec F=q\vec E.$$

Justificação: ✅ (6) e pedido da força total sobre uma carga colocada em P; hipóteses (X), (Y), (Z), (W).

| Símbolo | Valor (SI) | Origem |
|---|---|---|
| $q$ | $-1,0\times10^{-5}\,\mathrm C$ | [9] |
| $\vec E$ | $(-54468177,20665\ldots\vec e_x-54468177,20665\ldots\vec e_y)\,\mathrm{N/C}$ | [7] |
| $\vec F$ | a calcular, N | [10] |

$$\vec F_P=(-1,0\times10^{-5}\,\mathrm C)(-54468177,20665\ldots\vec e_x-54468177,20665\ldots\vec e_y)\,\mathrm{N/C}$$

Distribuímos o escalar negativo pelas duas componentes:

$$F_x=(-1,0\times10^{-5})(-54468177,20665\ldots)\,\mathrm N=+544,6817720665\ldots\,\mathrm N$$

$$F_y=(-1,0\times10^{-5})(-54468177,20665\ldots)\,\mathrm N=+544,6817720665\ldots\,\mathrm N.$$

**Resposta c) [10]:**

$$\boxed{\vec F_P\approx(+544,7\vec e_x+544,7\vec e_y)\,\mathrm N}$$

Direção: diagonal a $45^\circ$ de $+x$. Sentido: para cima e para a direita (em direção ao interior do quadrado). Módulo, pela norma do vetor, aproximadamente $770,3\,\mathrm N$.

**Atenção à solução do professor:** apresenta $(-544,8\vec e_x-544,8\vec e_y)\,\mathrm N$. Os módulos das componentes são próximos dos nossos (por exemplo, usando $k=8,99\times10^9$ obtém-se cerca de $544,8\,\mathrm N$ por componente). No entanto, os sinais negativos contradizem $\vec F=q_0\vec E_P$ para $q_0<0$ e o campo de componentes negativas impresso na própria solução. No referencial adotado, os sinais da força são positivos. Mesmo que se escolhessem outros eixos, campo e força teriam sempre sentidos opostos. Trata-se de uma provável gralha de sinal, não de uma diferença de arredondamento.

## 7. Verificação e interpretação física

### 7.1. Verificação das unidades

$$[kq/r^2]=\frac{\mathrm{N\,m^2/C^2}\,\mathrm C}{\mathrm{m^2}}=\mathrm{N/C}$$

$$[qE]=\mathrm C\cdot\mathrm{N/C}=\mathrm N.$$

### 7.2. Verificação independente do campo por simetria

Definindo $E_s=|\vec E_A|=|\vec E_C|$ [4], a soma dos dois campos de cargas positivas tem módulo $\sqrt2 E_s$ e aponta para baixo e para a esquerda. O campo de B tem módulo $E_s/2$ e aponta exatamente no sentido contrário. Assim, subtraímos os módulos **apenas porque estes dois vetores já são colineares**:

$$|\vec E_P|=\sqrt2 E_s-E_s/2=84257812,5(\sqrt2-1/2)\,\mathrm{N/C}=77029634,92339\ldots\,\mathrm{N/C}.$$

Coincide com [8]. Não seria correto subtrair diretamente o módulo de B da soma escalar dos módulos de A e C.

### 7.3. Verificação independente da força pela lei de Coulomb

**Fórmula original, Formulário.pdf, p. 1:** $|\vec F|=kq_1q_2/r^2$ (usar módulos das cargas, conforme sebenta p. 5, diap. 10).

Justificação: ✅ (1)–(6), hipóteses (X), (Y), (W). A força entre a carga de prova negativa e A ou C positivas é atrativa; a força entre B negativa e a carga de prova negativa é repulsiva.

| Símbolo | Significado / unidade SI | Valor e origem |
|---|---|---|
| $k$ | Constante, N·m²/C² | $8,9875\times10^9$, sebenta diap. 10 |
| $q_1$ | Módulo da carga fonte, C | $15\times10^{-6}$ [2] |
| $q_2$ | Módulo da carga de prova, C | $10\times10^{-6}$ [9] |
| $r$ | Distância, m | [1] para A e C, [3] para B |
| $|\vec F|$ | Módulo da força individual, N | a calcular (verificação) |

$$|\vec F_A|=|\vec F_C|=\frac{(8,9875\times10^9)(15\times10^{-6})(10\times10^{-6})}{0,04^2}\,\mathrm N=842,578125\,\mathrm N.$$

$$|\vec F_B|=\frac{(8,9875\times10^9)(15\times10^{-6})(10\times10^{-6})}{0,0032}\,\mathrm N=421,2890625\,\mathrm N.$$

A atrai para cima, C atrai para a direita, B repele para baixo e para a esquerda. Logo, em cada eixo, $842,578125-421,2890625/\sqrt2=544,681772\ldots\,\mathrm N$, positivo. Confirma [10] por cálculo individual das forças e pelas regras de atração/repulsão.

## 8. Resumo para o exame

| Questão | Resposta / o que memorizar |
|---|---|
| Matéria? | «cargas elétricas pontuais», «campo elétrico total», «força total»: eletrostática e sobreposição de campos. |
| Fórmulas? | Formulário p. 1: módulo do campo de uma carga pontual e força elétrica $\vec F=q\vec E$. Soma vetorial deduzida e confirmada na sebenta p. 8. |
| Hipóteses? | (X) fontes fixas; (Y) meio aproximado pelo vazio; (Z) referencial escolhido; (W) carga de prova não altera as fontes. |
| a) | A para baixo; B diagonal para cima e direita; C para a esquerda; resultante diagonal para baixo e esquerda. |
| b) | $\vec E_P\approx(-54,47\vec e_x-54,47\vec e_y)\times10^6\,\mathrm{N/C}$; módulo $77,0\times10^6\,\mathrm{N/C}$. |
| c) | $\vec F_P\approx(+544,7\vec e_x+544,7\vec e_y)\,\mathrm N$; força oposta ao campo. |
| O que memorizar? | Converter unidades; identificar as distâncias de cada fonte; desenhar os sentidos no ponto de observação; decompor diagonais; somar componentes; só depois multiplicar o campo total pela carga de prova com sinal. |

**Regra de exame:** o módulo de um campo nunca é negativo. Uma carga fonte negativa determina o sentido do campo que cria; uma carga de prova negativa inverte o sentido da força que sofre. São duas utilizações distintas do sinal da carga.

## 9. Entrega e visualização

Extrair o ZIP para uma pasta, mantendo a imagem PNG e este Markdown juntos. Abrir o `.md` no VS Code e pressionar `Ctrl + Shift + V`. A imagem usa um caminho relativo; as equações utilizam delimitadores `$...$` e `$$...$$`. O JPEG é uma alternativa de visualização. A renderização na instalação local do VS Code não foi testada.
