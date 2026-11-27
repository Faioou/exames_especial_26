# Exercício 2 — Eletrostática: força resultante num triângulo equilátero

![Esboço visual](Esquema_Exercicio_02_Eletrostatica.png)

**Matéria:** cargas pontuais, lei de Coulomb e princípio de sobreposição das forças. Aulas 2 e 3.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Em cada um dos vértices de um triangulo equilátero de lado a = 1 m» | ✅ (1) $a=1\,\mathrm{m}$; os três lados são iguais e os ângulos internos são de $60^\circ$. | A distância entre cada par de cargas é $a$; permite determinar $r$ na lei de Coulomb e decompor as forças. |
| «$q_1=-2\times10^{-6}$ C» | ✅ (2) $q_1=-2\times10^{-6}\,\mathrm C$ | A carga sobre a qual calculamos a força é negativa. |
| «$q_2=1\times10^{-6}$ C» | ✅ (3) $q_2=+1\times10^{-6}\,\mathrm C$ | Interação atrativa entre $q_1$ e $q_2$; usar a lei de Coulomb. |
| «$q_3=1\times10^{-6}$ C» | ✅ (4) $q_3=+1\times10^{-6}\,\mathrm C$ | Interação atrativa entre $q_1$ e $q_3$; usar a lei de Coulomb. |
| «Qual a força resultante que atua sobre a carga $q_1$?» | 🟧 [5] $\vec F_R$ a calcular, considerando as duas interações | Aplicar a sobreposição vetorial das forças, e não a soma dos seus módulos. |
| «Considere a carga $q_1$ e $q_3$ posicionadas sobre o eixo dos xx.» | A reta que une $q_1$ e $q_3$ é horizontal no referencial escolhido. | A força entre estas cargas terá apenas componente em $x$; a outra força será oblíqua. |

**O que é a força elétrica?** É a interação entre corpos carregados. A sua direção é a reta que une as cargas. Cargas de sinais opostos atraem-se; cargas de sinais iguais repelem-se. O módulo da força depende dos módulos das cargas e do quadrado da distância entre elas.

**O que é uma força resultante?** É a soma vetorial de todas as forças consideradas sobre a mesma partícula. Neste problema, somamos apenas as duas forças eletrostáticas que atuam em $q_1$. A interação entre $q_2$ e $q_3$ não atua diretamente sobre $q_1$.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Cargas pontuais nas posições indicadas, estudadas num dado instante; apenas forças eletrostáticas. | O enunciado fornece cargas e distâncias, não massas, velocidades ou outros campos. | Aplicar a lei de Coulomb e somar as duas forças. Não se pressupõe equilíbrio. |
| (Y) | Meio equivalente ao vácuo (ou ar com permissividade aproximadamente igual). | O meio não é indicado. A constante de Coulomb do formulário refere-se ao vácuo. | Obter o valor numérico da força. Em outro meio homogéneo, o resultado dependeria da permissividade. |
| (Z) | Escolher $q_1$ na origem, $q_3$ no semieixo positivo de $x$ e $q_2$ acima do eixo $x$. | O enunciado apenas fixa a linha de base; esta escolha é compatível com a resposta impressa. | Determinar sinais das componentes. A orientação não é univocamente determinada pelo texto. |

Com (Z), as posições, em metros, são $q_1:(0,0)$, $q_3:(1,0)$ e $q_2:(1/2,\sqrt3/2)$, pela geometria do triângulo equilátero. Se $q_2$ estiver abaixo do eixo, a componente vertical da resultante muda de sinal. Se $q_3$ estiver à esquerda de $q_1$, muda o sinal da componente horizontal. O módulo permanece igual.

### Confirmação nas sebentas e formulário

- `Formulário.pdf`, p. 1: lei de Coulomb, primeira expressão; p. 2: constante $k=8,99\times10^9\,\mathrm{N\,m^2/C^2}$.
- `2_3_aulas_cargas_campos_potencial.pdf`, p. 5, diapositivo 9: atração/repulsão; diapositivo 10: lei de Coulomb com módulos das cargas.
- A mesma sebenta, p. 7, diapositivo 13: princípio da superposição das forças; a força sobre a partícula 1 é a soma vetorial das forças individuais.

O formulário imprime a lei de Coulomb como $|\vec F|=kq_1q_2/r^2$, sem módulos no numerador. Como o membro esquerdo é um módulo, a leitura rigorosa é $k|q_1q_2|/r^2$, em conformidade com o diapositivo 10. O sinal da carga determina o sentido da força, não um módulo negativo.

## 3. Fórmulas, símbolos e unidades

### 3.1 Lei de Coulomb — Formulário, p. 1

Expressão original impressa:

$$
|\vec F|=k\frac{q_1q_2}{r^2}
$$

Na aplicação ao módulo, usar $|q_1q_2|$, como explicado acima. Justificação: ✅ (1)–(4), hipóteses (X) e (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica entre duas cargas | N |
| $q_1,q_j$ | Cargas das duas partículas ($j=2,3$) | C |
| $r$ | Distância entre as cargas | m |
| $k$ | Constante de Coulomb | $\mathrm{N\,m^2/C^2}$ |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q_1$ | C | C | $-2\times10^{-6}$ ✅ (2) |
| $q_2$ | C | C | $+1\times10^{-6}$ ✅ (3) |
| $q_3$ | C | C | $+1\times10^{-6}$ ✅ (4) |
| $r_{12},r_{13}$ | m | m | $a=1$ ✅ (1), triângulo equilátero |
| $k$ | $\mathrm{N\,m^2/C^2}$ | $\mathrm{N\,m^2/C^2}$ | $8,99\times10^9$, Formulário p. 2, (Y) |
| $|\vec F_{12}|$ | N | N | a calcular 🟧 [1] |
| $|\vec F_{13}|$ | N | N | a calcular 🟧 [2] |

### 3.2 Sobreposição vetorial — dedução da soma de forças

O formulário, p. 1, apresenta a segunda lei de Newton na forma $\sum_i\vec F_i=m\vec a$. O diapositivo 13 (p. 7 da sebenta) confirma explicitamente a sobreposição das forças eletrostáticas. Neste caso, a soma tem dois termos:

$$\vec F_R=\vec F_{12}+\vec F_{13}.$$

Não precisamos de massa nem de aceleração, porque só se pede a força resultante. Justificação: pedido de força resultante sobre $q_1$ e ✅ (2)–(4); (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{12}$ | Força exercida por $q_2$ sobre $q_1$ | N |
| $\vec F_{13}$ | Força exercida por $q_3$ sobre $q_1$ | N |
| $\vec F_R$ | Força resultante em $q_1$ | N |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_{12}$ | N | N | a calcular 🟧 [3] |
| $\vec F_{13}$ | N | N | a calcular 🟧 [4] |
| $\vec F_R$ | N | N | a calcular 🟧 [5] |

### 3.3 Geometria e operações vetoriais (não são novas leis físicas)

Para um vetor de módulo $F$ que faz um ângulo $\theta$ com o semieixo positivo $x$, a trigonometria de um triângulo retângulo dá $F_x=F\cos\theta$ e $F_y=F\sin\theta$. Logo $\vec F=F_x\vec e_x+F_y\vec e_y$. Pelo teorema de Pitágoras, $F=\sqrt{F_x^2+F_y^2}$; no primeiro quadrante, $\alpha=\arctan(F_y/F_x)$.

Estas relações são justificadas pelo triângulo equilátero ✅ (1), o eixo $xx$ e (Z). Os versores $\vec e_x$ e $\vec e_y$ são vetores unitários adimensionais que indicam os sentidos positivos dos eixos.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F,F_x,F_y$ | Módulo e componentes da força | N |
| $\theta,\alpha$ | Ângulo da força com $+x$ | rad |
| $\vec e_x,\vec e_y$ | Versores dos eixos | 1 (adimensional) |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\theta_{12}$ | rad | ° | $60^\circ=\pi/3$ rad; ✅ (1), (Z) |
| $\theta_{13}$ | rad | ° | $0^\circ$; eixo $xx$, (Z) |
| $F_x,F_y$ | N | N | a calcular 🟧 [3]–[5] |
| $|\vec F_R|$ | N | N | a calcular 🟧 [6] |
| $\alpha$ | rad | ° | a calcular 🟧 [7] |
| $\vec e_x,\vec e_y$ | 1 | 1 | versores do referencial (Z) |

## 4. Cadeia de incógnitas

| Referência | Grandeza | Estado antes dos cálculos |
|---|---|---|
| 🟧 [1] | $|\vec F_{12}|$ | a calcular |
| 🟧 [2] | $|\vec F_{13}|$ | a calcular |
| 🟧 [3] | $\vec F_{12}$ | a calcular |
| 🟧 [4] | $\vec F_{13}$ | a calcular |
| 🟧 [5] | $\vec F_R$ | a calcular — vetor pedido |
| 🟧 [6] | $|\vec F_R|$ | a calcular — complemento |
| 🟧 [7] | $\alpha$ | a calcular — caracterização final |

## 5. Tabelas por objeto e conversões

### Carga $q_1$ (carga em estudo)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_1$ | ✅ (2) $-2\times10^{-6}$ C | Já em SI | $-2\times10^{-6}$ C |
| Módulo | $|q_1|$ | ✅ (2) | $|-2\times10^{-6}|$ | $2\times10^{-6}$ C |
| Posição | $(x_1,y_1)$ | (Z) | Escolher origem | $(0,0)$ m |
| Força resultante | $\vec F_R$ | 🟧 [5] | a calcular | a calcular |

### Carga $q_2$

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_2$ | ✅ (3) | Já em SI | $+1\times10^{-6}$ C |
| Distância a $q_1$ | $r_{12}$ | ✅ (1) | Igual ao lado do triângulo | $1$ m |
| Ângulo da força sobre $q_1$ | $\theta_{12}$ | ✅ (1), (Z) | $180^\circ/3$ | $60^\circ$ |
| Força sobre $q_1$ | $\vec F_{12}$ | 🟧 [1], [3] | a calcular | a calcular |

### Carga $q_3$

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_3$ | ✅ (4) | Já em SI | $+1\times10^{-6}$ C |
| Distância a $q_1$ | $r_{13}$ | ✅ (1) | Igual ao lado do triângulo | $1$ m |
| Ângulo da força sobre $q_1$ | $\theta_{13}$ | Eixo $xx$, (Z) | Direção horizontal positiva | $0^\circ$ |
| Força sobre $q_1$ | $\vec F_{13}$ | 🟧 [2], [4] | a calcular | a calcular |

### Região e conjunto

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Constante de Coulomb | $k$ | Formulário p. 2, (Y) | Já em SI | $8,99\times10^9\,\mathrm{N\,m^2/C^2}$ |
| Lado | $a$ | ✅ (1) | Já em SI | $1$ m |
| Módulo resultante | $F_R$ | 🟧 [6] | a calcular | a calcular |
| Ângulo resultante | $\alpha$ | 🟧 [7] | a calcular | a calcular |

## 6. Resolução passo a passo

### Passo [1] — Calcular a intensidade da força de $q_2$ sobre $q_1$

**Fórmula primeiro:** lei de Coulomb, Formulário p. 1 (com a interpretação do módulo confirmada na sebenta p. 5, diapositivo 10):

$$F_{12}=k\frac{|q_1q_2|}{r_{12}^2}.$$

Justificação: ✅ (1), (2), (3); (X), (Y).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $F_{12}$ | N | a calcular 🟧 [1] |
| $k$ | $\mathrm{N\,m^2/C^2}$ | $8,99\times10^9$, formulário p. 2 |
| $q_1$ | C | $-2\times10^{-6}$ ✅ (2) |
| $q_2$ | C | $+1\times10^{-6}$ ✅ (3) |
| $r_{12}$ | m | $1$ ✅ (1) |

**Substituição e cálculo:**

$$
F_{12}=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})|(-2\times10^{-6}\,\mathrm C)(1\times10^{-6}\,\mathrm C)|}{(1\,\mathrm m)^2}
$$

$$F_{12}=8,99\times10^9\times2\times10^{-12}\,\mathrm N=17,98\times10^{-3}\,\mathrm N.$$

**Resultado 🟧 [1]:** $F_{12}=0,01798\,\mathrm N$. É uma força de atração, dirigida de $q_1$ para $q_2$ (para cima e para a direita, em (Z)). Segue-se o cálculo da segunda força.

### Passo [2] — Calcular a intensidade da força de $q_3$ sobre $q_1$

**Fórmula primeiro:** lei de Coulomb, Formulário p. 1:

$$F_{13}=k\frac{|q_1q_3|}{r_{13}^2}.$$

Justificação: ✅ (1), (2), (4); (X), (Y).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $F_{13}$ | N | a calcular 🟧 [2] |
| $k$ | $\mathrm{N\,m^2/C^2}$ | $8,99\times10^9$, formulário p. 2 |
| $q_1$ | C | $-2\times10^{-6}$ ✅ (2) |
| $q_3$ | C | $+1\times10^{-6}$ ✅ (4) |
| $r_{13}$ | m | $1$ ✅ (1) |

$$
F_{13}=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})|(-2\times10^{-6}\,\mathrm C)(1\times10^{-6}\,\mathrm C)|}{(1\,\mathrm m)^2}
=17,98\times10^{-3}\,\mathrm N.
$$

**Resultado 🟧 [2]:** $F_{13}=0,01798\,\mathrm N$. A força aponta de $q_1$ para $q_3$, horizontalmente para a direita em (Z). Os módulos [1] e [2] são iguais porque $q_2=q_3$ e as distâncias são iguais. Agora precisamos das componentes, pois os vetores não são paralelos.

### Passo [3] — Decompor a força oblíqua $\vec F_{12}$

**Relações geométricas:**

$$F_{12,x}=F_{12}\cos\theta_{12},\qquad F_{12,y}=F_{12}\sin\theta_{12}$$

$$\vec F_{12}=F_{12,x}\vec e_x+F_{12,y}\vec e_y.$$

Justificação: a força segue o lado do triângulo e este faz $60^\circ$ com a base ✅ (1), (Z). O ângulo é medido a partir de $+x$: o cateto horizontal é adjacente (cosseno), e o vertical é oposto (seno). Ambos os sinais são positivos.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $F_{12}$ | N | $0,01798$ [1] |
| $\theta_{12}$ | rad / ° | $60^\circ$ ✅ (1), (Z) |
| $\vec e_x,\vec e_y$ | 1 | Versores (Z) |
| $F_{12,x}, F_{12,y},\vec F_{12}$ | N | a calcular 🟧 [3] |

$$F_{12,x}=(0,01798\,\mathrm N)\cos60^\circ=0,01798\times\frac12\,\mathrm N=0,00899\,\mathrm N$$

$$F_{12,y}=(0,01798\,\mathrm N)\sin60^\circ=0,01798\times\frac{\sqrt3}{2}\,\mathrm N=0,01557113676\ldots\,\mathrm N$$

**Resultado 🟧 [3]:**

$$\vec F_{12}=(8,99\times10^{-3}\vec e_x+15,57113676\ldots\times10^{-3}\vec e_y)\,\mathrm N.$$

A seguir, decompor a força horizontal.

### Passo [4] — Escrever a força horizontal $\vec F_{13}$

**Relações geométricas:**

$$F_{13,x}=F_{13}\cos\theta_{13},\qquad F_{13,y}=F_{13}\sin\theta_{13}$$

$$\vec F_{13}=F_{13,x}\vec e_x+F_{13,y}\vec e_y.$$

Justificação: $q_1$ e $q_3$ estão sobre $xx$; (Z), [2].

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $F_{13}$ | N | $0,01798$ [2] |
| $\theta_{13}$ | rad / ° | $0^\circ$, (Z) |
| $\vec e_x,\vec e_y$ | 1 | Versores (Z) |
| $F_{13,x},F_{13,y},\vec F_{13}$ | N | a calcular 🟧 [4] |

$$F_{13,x}=(0,01798\,\mathrm N)\cos0^\circ=0,01798\,\mathrm N$$

$$F_{13,y}=(0,01798\,\mathrm N)\sin0^\circ=0\,\mathrm N$$

**Resultado 🟧 [4]:** $\vec F_{13}=(17,98\times10^{-3}\vec e_x+0\vec e_y)\,\mathrm N$.

Temos os dois vetores no mesmo referencial; podemos somá-los componente a componente.

### Passo [5] — Calcular a força resultante

**Fórmula primeiro:** soma de forças do formulário, p. 1, particularizada a duas forças eletrostáticas pelo princípio de sobreposição (sebenta, p. 7, diapositivo 13):

$$\vec F_R=\vec F_{12}+\vec F_{13}.$$

Justificação: força resultante pedida; ✅ (2)–(4), (X), (Z).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_{12}$ | N | $(0,00899\vec e_x+0,01798\sqrt3/2\vec e_y)$ [3] |
| $\vec F_{13}$ | N | $0,01798\vec e_x$ [4] |
| $\vec F_R$ | N | a calcular 🟧 [5] |
| $F_{R,x}, F_{R,y}$ | N | a calcular 🟧 [5] |
| $\vec e_x,\vec e_y$ | 1 | Versores (Z) |

**Substituição:**

$$\vec F_R=(0,00899\vec e_x+0,01798\frac{\sqrt3}{2}\vec e_y)\,\mathrm N+(0,01798\vec e_x+0\vec e_y)\,\mathrm N.$$

**Cálculo:**

$$F_{R,x}=0,00899\,\mathrm N+0,01798\,\mathrm N=0,02697\,\mathrm N$$

$$F_{R,y}=0,01798\frac{\sqrt3}{2}\,\mathrm N+0\,\mathrm N=0,01557113676\ldots\,\mathrm N$$

**Resultado 🟧 [5] — resposta vetorial pedida:**

$$\boxed{\vec F_R=(26,97\vec e_x+15,5711\ldots\vec e_y)\times10^{-3}\,\mathrm N}$$

A força aponta para cima e para a direita. A seguir caracterizamos completamente o vetor com o seu módulo e ângulo (complemento).

### Passo [6] — Calcular o módulo da resultante

**Relação geométrica:** teorema de Pitágoras para componentes perpendiculares.

$$F_R=\sqrt{F_{R,x}^2+F_{R,y}^2}.$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $F_{R,x}$ | N | $0,02697$ [5] |
| $F_{R,y}$ | N | $0,01798\sqrt3/2$ [5] |
| $F_R$ | N | a calcular 🟧 [6] |

$$F_R=\sqrt{(0,02697\,\mathrm N)^2+(0,01798\frac{\sqrt3}{2}\,\mathrm N)^2}$$

$$F_R=0,01798\sqrt{\frac94+\frac34}\,\mathrm N=0,01798\sqrt3\,\mathrm N$$

**Resultado 🟧 [6]:** $F_R=0,03114227352\ldots\,\mathrm N\approx3,11\times10^{-2}\,\mathrm N$. Segue-se a direção.

### Passo [7] — Calcular o ângulo da resultante com o eixo $+x$

**Relação geométrica:** tangente do ângulo no primeiro quadrante, pois as duas componentes [5] são positivas.

$$\tan\alpha=\frac{F_{R,y}}{F_{R,x}}\quad\Longrightarrow\quad\alpha=\arctan\left(\frac{F_{R,y}}{F_{R,x}}\right).$$

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $F_{R,y}$ | N | $0,01798\sqrt3/2$ [5] |
| $F_{R,x}$ | N | $0,02697$ [5] |
| $\alpha$ | rad / ° | a calcular 🟧 [7] |

$$\alpha=\arctan\left(\frac{(0,01798\sqrt3/2)\,\mathrm N}{0,02697\,\mathrm N}\right)=\arctan\left(\frac{\sqrt3}{3}\right)=30^\circ=\frac\pi6\,\mathrm{rad}.$$

**Resultado 🟧 [7]:** $\alpha=30^\circ$ acima do semieixo positivo de $x$ (Z). A força resultante encontra-se na bissetriz do ângulo de $60^\circ$ entre as forças iguais.

### Resposta final e comparação com o professor

$$\boxed{\vec F_R\approx(27\times10^{-3}\vec e_x+16\times10^{-3}\vec e_y)\,\mathrm N}$$

Módulo: $3,11\times10^{-2}\,\mathrm N$; direção: reta que faz $30^\circ$ com $+x$; sentido: para cima e para a direita, sob (Z).

Resposta impressa: $(27\times10^{-3}\vec e_x+16\times10^{-3}\vec e_y)\,\mathrm N$. Coincide com as componentes calculadas, quando arredondadas a dois algarismos significativos. A orientação foi assumida explicitamente; o módulo não depende dessa escolha.

## 7. Verificação e interpretação

**Unidades:** na lei de Coulomb, $(\mathrm{N\,m^2/C^2})\mathrm C^2/\mathrm m^2=\mathrm N$. As componentes também são dadas em newtons. As funções trigonométricas são adimensionais.

**Verificação geométrica independente:** os dois vetores de igual módulo $F=0,01798\,\mathrm N$ fazem um ângulo de $60^\circ$. Por simetria, a sua soma aponta na bissetriz; projetando ambos nessa direção, obtém-se $2F\cos30^\circ=F\sqrt3=0,03114227\ldots\,\mathrm N$, igual a [6]. As componentes perpendiculares à bissetriz cancelam-se. Trata-se de uma operação geométrica, não de uma nova lei física.

**Coerência:** a intensidade resultante é superior à de cada força individual, mas inferior à soma dos módulos $0,03596\,\mathrm N$. A componente horizontal é maior do que a vertical e ambas são positivas no referencial escolhido. Não se pode concluir que o sistema esteja em equilíbrio: a força resultante em $q_1$ é diferente de zero.

**Limitações:** o meio não está especificado e o enunciado não indica qual o lado positivo do eixo ocupado por $q_3$ nem a posição de $q_2$ acima ou abaixo. A resposta numérica vetorial é condicionada às hipóteses (Y) e (Z). No mesmo meio, a magnitude é invariável perante reflexões do triângulo.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «cargas», «triangulo equilátero», «força resultante»: eletrostática, lei de Coulomb e soma vetorial. |
| Fórmulas? | Lei de Coulomb, Formulário p. 1; sobreposição, sebenta p. 7, diapositivo 13; trigonometria para as componentes. |
| Hipóteses? | (X) forças eletrostáticas de cargas pontuais; (Y) vácuo aproximado; (Z) orientação escolhida. |
| Resposta? | [5] $(27\vec e_x+16\vec e_y)\times10^{-3}\,\mathrm N$ (arredondado); [6] módulo $3,11\times10^{-2}\,\mathrm N$; [7] $30^\circ$ com $+x$. |
| O que memorizar? | Sinais opostos atraem-se. Distância é sempre positiva. Usar módulos na lei de Coulomb. Desenhar as forças na carga em estudo. Decompor e somar componentes, nunca somar módulos sem verificar as direções. |

**No VS Code:** extrair o ZIP, manter o Markdown e o PNG na mesma pasta, abrir este ficheiro e usar `Ctrl + Shift + V`. As expressões usam delimitadores `$...$` e `$$...$$`; ativar a renderização matemática da pré-visualização se necessário.
