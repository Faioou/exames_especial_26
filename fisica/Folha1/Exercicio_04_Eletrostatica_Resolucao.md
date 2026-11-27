# Exercício 4 — Eletrostática: pêndulo elétrico e equilíbrio de forças

![Esboço visual](Esquema_Exercicio_04_Eletrostatica.png)

> **Objetivo:** obter uma expressão para o módulo da carga de cada partícula, em função da massa, do comprimento dos fios e das distâncias entre os apoios e entre as partículas. O exercício é literal: não são fornecidos valores numéricos para estas grandezas.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou da figura | Significado físico, símbolos e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Duas partículas de igual massa $m$» | ✅ (1) Cada partícula tem massa $m$ (kg). | Ambas têm o mesmo peso no mesmo campo gravítico. A massa entra na segunda lei de Newton. |
| «estão suspensas por uma corda de comprimento $l$» | ✅ (2) Comprimento de cada fio: $l$ (m), como se interpreta na figura. | A tensão atua segundo o fio. O comprimento permite construir um triângulo retângulo para decompor essa tensão. |
| «em pontos separados, de uma distância $d$» | ✅ (3) Distância entre os pontos de suspensão: $d$ (m). | Permite relacionar a separação dos apoios com o deslocamento horizontal das partículas. |
| «considerando a distância que as separa, em equilíbrio, de $r$» | ✅ (4) Distância entre as cargas: $r$ (m). A palavra «equilíbrio» implica aceleração nula no estado estático mostrado. | $r$ é a distância que entra na lei de Coulomb. A segunda lei de Newton permite impor resultante nula. |
| Figura: $q$ à esquerda e $-q$ à direita | ✅ (5) Cargas de sinais opostos e de mesmo módulo: $q_1=+q$, $q_2=-q$, com $q>0$ (C), a calcular. | A lei de Coulomb dá o módulo da interação; os sinais determinam que a força é de atração. |
| Figura: apoios à mesma altura e fios inclinados para dentro | ✅ (6) Configuração simétrica, partículas à mesma altura, conforme a representação. | A força elétrica é horizontal e os desvios horizontais são iguais, pelo que é possível usar a geometria de um dos fios. |
| «Calcule a magnitude de cada carga» | Pretende-se $|q_1|=|q_2|=q$ em C, 🟧 [6]. | É necessário isolar o módulo da carga na expressão da força elétrica, depois de a obter pelo equilíbrio. |

**Atenção:** $d$ e $r$ não são a mesma distância. $d$ separa os apoios; $r$ separa os centros das partículas carregadas. Na lei de Coulomb usa-se $r$, nunca $d$.

### Conceitos novos

- **Peso:** força exercida pelo campo gravítico sobre a partícula, vertical e para baixo.
- **Tensão do fio:** força exercida pelo fio sobre a partícula, dirigida ao respetivo apoio.
- **Força eletrostática:** interação entre as cargas; sinais contrários implicam atração.
- **Equilíbrio estático:** as partículas permanecem em repouso e a soma vetorial das forças sobre cada uma é nula. Isto não significa que cada força seja nula.
- **Magnitude:** módulo de uma grandeza, sempre não negativo. A carga da direita continua a ser negativa, embora o seu módulo seja $q$.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Equilíbrio estático; fios ideais, esticados, de massa desprezável e comprimento $l$. | O texto refere equilíbrio e mostra partículas suspensas por fios retos. | Usar aceleração nula e tensão ao longo de cada fio. |
| (Y) | Cargas pontuais, sem outros campos elétricos relevantes; meio equivalente ao vácuo. | A figura representa cargas localizadas; não especifica o meio. | Aplicar a lei de Coulomb com $k=1/(4\pi\varepsilon_0)$. |
| (Z) | Gravidade uniforme, vertical para baixo; despreza-se a atração gravítica mútua entre as partículas e outras forças, como impulsão. | Modelo habitual de pêndulo elétrico da sebenta. | Considerar apenas peso, tensão e força eletrostática. |
| (W) | Configuração simétrica representada, com partículas à mesma altura e entre os apoios. | Massas e comprimentos iguais, cargas de igual módulo e desenho simétrico. | Obter $d=r+2s$ e uma força elétrica horizontal. |

O desenho estabelece a configuração que se pretende estudar, não demonstra que todos os equilíbrios possíveis sejam estáveis. Para a configuração inclinada para dentro, assume-se $m>0$, $l>0$, $0<r<d$ e $0< (d-r)/2<l$. Não existem dados para calcular um valor numérico de $q$ nem para analisar a estabilidade do equilíbrio.

### Consulta das sebentas e do formulário

- **Formulário.pdf, p. 1:** lei de Coulomb (primeira linha) e segunda lei de Newton (bloco de mecânica, junto às relações de movimento circular).
- **Formulário.pdf, p. 2:** constantes $k=8,99\times10^9\ \mathrm{N\,m^2/C^2}$, $\varepsilon_0=8,85\times10^{-12}\ \mathrm{C^2/(N\,m^2)}$ e $g=9,81\ \mathrm{m/s^2}$. Mantêm-se $g$ e $\varepsilon_0$ simbólicos neste exercício.
- **2_3_aulas_cargas_campos_potencial.pdf, p. 5, diapositivos 9 e 10:** atração/repulsão, lei de Coulomb e definição $k_e=1/(4\pi\varepsilon_0)$.
- **Mesma sebenta, p. 6, diapositivos 11 e 12:** direção da interação entre cargas e exemplo de pêndulo elétrico, com decomposição da tensão e equilíbrio horizontal e vertical. O exemplo do diapositivo 12 tem cargas que se repelem; neste exercício as cargas atraem-se. Por isso, os sentidos horizontais da força elétrica e da tensão são diferentes, mas as igualdades entre módulos das componentes mantêm-se.

## 3. Fórmulas do formulário, símbolos e unidades SI

### F1 — Segunda lei de Newton (Formulário, p. 1)

$$\sum_i\vec F_i=m\vec a$$

**Justificação:** ✅ (1), ✅ (2), ✅ (4) e ✅ (5) indicam partículas com massa, suspensas, carregadas e em equilíbrio. Hipóteses (X), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força que atua na partícula | N |
| $\sum_i\vec F_i$ | Força resultante | N |
| $m$ | Massa de cada partícula | kg |
| $\vec a$ | Aceleração da partícula | m/s² |
| $i$ | Índice de cada força | Sem unidade |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_i$ | N | N | Peso [3], força elétrica [4], tensão [5], a calcular |
| $\sum_i\vec F_i$ | N | N | $\vec 0$, por equilíbrio (X) |
| $m$ | kg | kg | $m$, ✅ (1) |
| $\vec a$ | m/s² | m/s² | $\vec 0$, ✅ (4), (X) |
| $i$ | — | — | Três forças no modelo (Z) |

**Dedução do peso:** a aceleração que a gravidade, atuando sozinha, produziria é $\vec g$. Aplicando F1 à ação exclusiva da gravidade, resulta $\vec P=m\vec g$. No referencial escolhido, $\vec g=-g\vec e_y$. A presença da tensão e da força elétrica não elimina o peso; apenas faz com que a aceleração resultante seja nula.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec P$, $P$ | Peso vetorial e respetivo módulo | N |
| $\vec g$, $g$ | Aceleração da gravidade e respetivo módulo | m/s² |
| $m$ | Massa | kg |
| $\vec e_y$ | Versor vertical para cima | Sem unidade |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec P$, $P$ | N | N | A calcular [3] |
| $\vec g$, $g$ | m/s² | m/s² | $-g\vec e_y$, (Z); $g$ simbólico (valor de referência na p. 2) |
| $m$ | kg | kg | $m$, ✅ (1) |
| $\vec e_y$ | — | — | Vertical para cima, escolha de referencial |

### F2 — Lei de Coulomb (Formulário, p. 1)

A expressão aparece no formulário como:

$$|\vec F|=k\frac{q_1q_2}{r^2}$$

Para uma **magnitude**, é necessário tomar o módulo do produto das cargas. A sebenta, p. 5, diapositivo 10, explicita os módulos de ambas as cargas:

$$F_e=|\vec F_e|=k\frac{|q_1q_2|}{r^2}$$

Não se deve obter uma intensidade negativa ao substituir uma carga negativa. O sinal informa se a interação é atrativa ou repulsiva.

**Justificação:** ✅ (4), ✅ (5); hipótese (Y), com geometria (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$, $F_e$ | Força elétrica e seu módulo | N |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q_1,q_2$ | Cargas elétricas com sinal | C |
| $q$ | Módulo comum das cargas | C |
| $r$ | Distância entre as cargas | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_e$, $F_e$ | N | N | A calcular [4]; horizontal, para a outra carga, (W) |
| $k$ | N·m²/C² | N·m²/C² | $1/(4\pi\varepsilon_0)$, sebenta p. 5, diap. 10; valor na p. 2 do formulário |
| $q_1$ | C | C | $+q$, ✅ (5), magnitude a calcular [6] |
| $q_2$ | C | C | $-q$, ✅ (5), magnitude a calcular [6] |
| $q$ | C | C | A calcular [6] |
| $r$ | m | m | $r$, ✅ (4) |

A definição de $k$ usada na resposta é a que consta da sebenta (p. 5, diapositivo 10). Não é uma nova lei física introduzida para este exercício; é a expressão da constante da lei de Coulomb no vácuo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $k$ | Constante de Coulomb | N·m²/C² |
| $\varepsilon_0$ | Permissividade elétrica do vácuo | C²/(N·m²), equivalente a F/m |
| $\pi$ | Constante matemática | Sem unidade |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | $1/(4\pi\varepsilon_0)$ |
| $\varepsilon_0$ | C²/(N·m²) | C²/(N·m²) | Simbólica; valor de referência $8,85\times10^{-12}$, formulário p. 2 |
| $\pi$ | — | — | Constante matemática |

## 4. Unidades escolhidas e cadeia de incógnitas

Todas as grandezas serão tratadas em SI; não há conversões numéricas porque o exercício fornece dados literais.

| Referência | Grandeza | Unidade escolhida | Estado antes da resolução |
|---|---|---|---|
| 🟧 [1] | Desvio horizontal de cada partícula, $s$ | m | A calcular |
| 🟧 [2] | Distância vertical do apoio à partícula, $h$ | m | A calcular |
| 🟧 [3] | Peso de cada partícula, $P$ | N | A calcular |
| 🟧 [4] | Intensidade da força elétrica, $F_e$ | N | A calcular |
| 🟧 [5] | Intensidade da tensão em cada fio, $T$ | N | A calcular |
| 🟧 [6] | Magnitude de cada carga, $q$ | C | A calcular — resposta final |

O ângulo $\theta$ com a vertical é um auxiliar geométrico: não é pedido numericamente, e será eliminado por trigonometria. Os versores $\vec e_x$ e $\vec e_y$ apontam para a direita e para cima, respetivamente (escolha didática).

## 5. Tabelas por objeto e região

### Partícula esquerda

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Massa | $m_1$ | ✅ (1) | SI simbólico | $m$ kg |
| Carga | $q_1$ | ✅ (5) | Sinal positivo | $+q$, módulo a calcular [6] |
| Peso | $P_1$ | (Z) | Segunda lei de Newton | A calcular [3] |
| Força elétrica | $F_{e1}$ | ✅ (5), (W) | Atração para a direita | A calcular [4] |
| Tensão do fio | $T_1$ | (X) | Ao longo do fio, para cima e esquerda | A calcular [5] |

### Partícula direita

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Massa | $m_2$ | ✅ (1) | SI simbólico | $m$ kg |
| Carga | $q_2$ | ✅ (5) | Sinal negativo | $-q$, módulo a calcular [6] |
| Peso | $P_2$ | (Z) | Segunda lei de Newton | A calcular [3] |
| Força elétrica | $F_{e2}$ | ✅ (5), (W) | Atração para a esquerda | A calcular [4] |
| Tensão do fio | $T_2$ | (X) | Ao longo do fio, para cima e direita | A calcular [5] |

### Fio esquerdo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Comprimento | $l$ | ✅ (2) | SI simbólico | $l$ m |
| Desvio horizontal | $s$ | ✅ (3), ✅ (4), (W) | Geometria | A calcular [1] |
| Altura vertical | $h$ | ✅ (2), (W) | Pitágoras | A calcular [2] |
| Tensão | $T$ | (X) | Equilíbrio | A calcular [5] |

### Fio direito

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Comprimento | $l$ | ✅ (2) | Igual ao do outro fio | $l$ m |
| Desvio horizontal | $s$ | (W) | Mesmo módulo por simetria | A calcular [1] |
| Altura vertical | $h$ | (W) | Mesma altura por simetria | A calcular [2] |
| Tensão | $T$ | (X), (W) | Equilíbrio simétrico | A calcular [5] |

### Conjunto e meio envolvente

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Separação dos apoios | $d$ | ✅ (3) | SI simbólico | $d$ m |
| Separação das cargas | $r$ | ✅ (4) | SI simbólico | $r$ m |
| Permissividade | $\varepsilon_0$ | (Y), formulário p. 2 | Manter simbólica | $\varepsilon_0$ |
| Gravidade | $g$ | (Z), formulário p. 2 | Manter simbólica | $g$ |

## 6. Resolução — fórmula primeiro em cada conta

### 🟧 [1] Desvio horizontal $s$ de cada partícula

**Objetivo:** determinar quanto cada partícula se aproxima da outra relativamente à vertical do seu apoio.

**Relação geométrica (não é uma nova fórmula física):** por (W), a distância entre apoios é a soma dos dois desvios horizontais e da distância entre partículas:

$$d=s+r+s$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $d$ | m | m | $d$, ✅ (3) |
| $r$ | m | m | $r$, ✅ (4) |
| $s$ | m | m | A calcular, mesmo valor para ambos os fios (W) |

**Substituição e cálculo literal** (todas as distâncias em metros):

$$d=2s+r$$
$$d-r=2s$$

**Resultado [1]:**

$$\boxed{s=\frac{d-r}{2}}\quad(\mathrm m)$$

A divisão por dois é indispensável: a diminuição total da separação corresponde à soma dos deslocamentos das duas partículas, e não ao deslocamento de apenas uma.

**Próximo passo:** determinar o cateto vertical do triângulo de cada fio.

### 🟧 [2] Distância vertical $h$ e relações trigonométricas

**Objetivo:** obter a geometria necessária para decompor a tensão. O fio é a hipotenusa; $s$ é o cateto oposto ao ângulo com a vertical; $h$ é o cateto adjacente.

**Relações geométricas:** teorema de Pitágoras e definições trigonométricas, sob (W).

$$l^2=s^2+h^2$$
$$\sin\theta=\frac{s}{l},\qquad \cos\theta=\frac{h}{l},\qquad \tan\theta=\frac{s}{h}$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $l$ | m | m | $l$, ✅ (2) |
| $s$ | m | m | $(d-r)/2$, [1] |
| $h$ | m | m | A calcular [2] |
| $\theta$ | rad | rad (simbólico) | Ângulo auxiliar com a vertical; não pedido |
| $\sin\theta,\cos\theta,\tan\theta$ | — | — | A determinar simbolicamente neste passo |

**Substituição e cálculo:**

$$l^2=\left(\frac{d-r}{2}\right)^2+h^2$$
$$h^2=l^2-\left(\frac{d-r}{2}\right)^2$$

Como $h$ é uma distância vertical positiva, escolhemos a raiz positiva.

**Resultado [2]:**

$$\boxed{h=\sqrt{l^2-\left(\frac{d-r}{2}\right)^2}}\quad(\mathrm m)$$

Das definições geométricas, o ângulo pode ser eliminado sem calcular o seu valor:

$$\tan\theta=\frac{\dfrac{d-r}{2}}{\sqrt{l^2-\left(\dfrac{d-r}{2}\right)^2}}$$

**Próximo passo:** usar a segunda lei de Newton para analisar as forças.

### 🟧 [3] Peso de cada partícula

**Objetivo:** determinar a força vertical para baixo.

**Fórmula original (F1, formulário, p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Para a força gravítica isolada, a aceleração correspondente seria $\vec g$, pelo que se deduz $\vec P=m\vec g$ (hipótese Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec P$, $P$ | N | N | A calcular [3] |
| $m$ | kg | kg | $m$, ✅ (1) |
| $\vec g$, $g$ | m/s² | m/s² | $-g\vec e_y$, (Z) |
| $\vec e_y$ | — | — | Vertical para cima (referencial escolhido) |

**Substituição:**

$$\vec P=m(-g\vec e_y)=-mg\vec e_y$$

O produto de kg por m/s² tem unidade N.

**Resultado [3]:**

$$\boxed{P=mg}\quad(\mathrm N)$$

Ambas as partículas têm o mesmo peso. Este aponta verticalmente para baixo, independentemente do sinal da carga.

**Próximo passo:** equilibrar o peso e a força de atração com as componentes da tensão.

### 🟧 [4] Força elétrica de atração a partir do equilíbrio

**Objetivo:** determinar a intensidade da força elétrica sem conhecer ainda a carga.

**Fórmula original (F1, formulário, p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Em equilíbrio estático, $\vec a=\vec 0$ (X). Para cada partícula, sob (Y), (Z) e (W), temos:

$$\vec T+\vec F_e+\vec P=\vec 0$$

#### Direção e sentido — antes de calcular

| Força | Partícula esquerda | Partícula direita |
|---|---|---|
| Peso | Vertical para baixo | Vertical para baixo |
| Força elétrica | Horizontal para a direita (atração) | Horizontal para a esquerda (atração) |
| Tensão | Ao longo do fio, para cima e esquerda | Ao longo do fio, para cima e direita |

A tensão faz o ângulo $\theta$ com a **vertical**. Assim, a sua componente vertical tem módulo $T\cos\theta$ (cateto adjacente) e a horizontal tem módulo $T\sin\theta$ (cateto oposto).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec T$, $T$ | N | N | Tensão a calcular [5]; direção do fio (X) |
| $\vec F_e$, $F_e$ | N | N | A calcular [4], atração, ✅ (5), (W) |
| $\vec P$, $P$ | N | N | $-mg\vec e_y$, módulo $mg$, [3] |
| $m$ | kg | kg | $m$, ✅ (1) |
| $\vec a$ | m/s² | m/s² | $\vec 0$, ✅ (4), (X) |
| $\theta$ | rad | rad | Ângulo auxiliar definido em [2] |
| $\vec e_x,\vec e_y$ | — | — | Direita, cima |
| $s,h$ | m | m | [1], [2] |
| $l$ | m | m | $l$, ✅ (2) |

**Substituição — partícula esquerda:**

$$\vec T=-T\sin\theta\,\vec e_x+T\cos\theta\,\vec e_y$$
$$\vec F_e=F_e\vec e_x,\qquad\vec P=-mg\vec e_y$$

$$(-T\sin\theta+F_e)\vec e_x+(T\cos\theta-mg)\vec e_y=\vec 0$$

Como os versores são independentes, ambas as componentes têm de ser nulas:

$$\begin{cases}-T\sin\theta+F_e=0\\ T\cos\theta-mg=0\end{cases}$$

ou seja:

$$\begin{cases}T\sin\theta=F_e\\ T\cos\theta=mg\end{cases}$$

Na partícula direita, a equação horizontal é $T\sin\theta-F_e=0$ e a vertical é a mesma. Portanto, os módulos são iguais para as duas partículas.

**Cálculo:** dividimos a equação horizontal pela vertical para eliminar a tensão desconhecida (é não nula pois $mg>0$, e $\cos\theta>0$ na configuração considerada):

$$\frac{T\sin\theta}{T\cos\theta}=\frac{F_e}{mg}$$
$$\tan\theta=\frac{F_e}{mg}$$
$$F_e=mg\tan\theta$$

Esta expressão não foi tomada como uma fórmula nova: foi deduzida de F1. É o mesmo raciocínio do diapositivo 12 da sebenta, com os sentidos adaptados à atração.

Agora substituímos a razão trigonométrica obtida em [2]:

$$F_e=mg\frac{s}{h}=mg\frac{\dfrac{d-r}{2}}{\sqrt{l^2-\left(\dfrac{d-r}{2}\right)^2}}$$

**Resultado [4]:**

$$\boxed{F_e=\frac{mg(d-r)}{2\sqrt{l^2-\left(\frac{d-r}{2}\right)^2}}}\quad(\mathrm N)$$

É uma força de atração horizontal. A fração geométrica é adimensional, pelo que o resultado tem unidade N.

**Próximo passo:** obter a tensão para completar a análise do diagrama; depois usar Coulomb para encontrar $q$.

### 🟧 [5] Tensão de cada fio — grandeza auxiliar

**Objetivo:** completar e verificar o equilíbrio de cada partícula. Não é necessário conhecer $T$ para a resposta final, porque foi eliminada no passo anterior, mas é útil para interpretar o esquema.

**Fórmula original (F1, formulário, p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Da projeção vertical já deduzida em [4] e da geometria [2]:

$$T\cos\theta=mg,\qquad \cos\theta=\frac{h}{l}$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $T$ | N | N | A calcular [5] |
| $m$ | kg | kg | $m$, ✅ (1) |
| $g$ | m/s² | m/s² | $g$, (Z) |
| $\theta$ | rad | rad | Ângulo auxiliar [2] |
| $h$ | m | m | $\sqrt{l^2-((d-r)/2)^2}$, [2] |
| $l$ | m | m | $l$, ✅ (2) |
| $\vec a$ | m/s² | m/s² | $\vec 0$, (X) |
| $P,F_e$ | N | N | [3], [4]; a força elétrica não tem componente vertical |

**Substituição e cálculo:**

$$T\frac{\sqrt{l^2-\left(\frac{d-r}{2}\right)^2}}{l}=mg$$

**Resultado [5]:**

$$\boxed{T=\frac{mgl}{\sqrt{l^2-\left(\frac{d-r}{2}\right)^2}}}\quad(\mathrm N)$$

A tensão tem sentido para o apoio e não para a outra partícula. É superior ao peso quando os fios estão inclinados, pois apenas a sua componente vertical equilibra o peso.

**Próximo passo:** relacionar a intensidade elétrica [4] com a carga desconhecida.

### 🟧 [6] Magnitude de cada carga elétrica — resposta pedida

**Objetivo:** isolar $q$ usando a intensidade de atração já determinada.

**Fórmula original (F2, formulário, p. 1):**

$$|\vec F|=k\frac{q_1q_2}{r^2}$$

Para o módulo, usamos $F_e=k|q_1q_2|/r^2$, como explicitado na sebenta p. 5, diapositivo 10. Usamos ainda a definição de $k$ nessa página, sob (Y).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_e$ | N | N | $mg(d-r)/(2h)$, [4] |
| $q_1$ | C | C | $+q$, ✅ (5), módulo a calcular |
| $q_2$ | C | C | $-q$, ✅ (5), módulo a calcular |
| $q$ | C | C | A calcular [6] |
| $k$ | N·m²/C² | N·m²/C² | $1/(4\pi\varepsilon_0)$, sebenta p. 5 |
| $r$ | m | m | $r$, ✅ (4) |
| $\varepsilon_0$ | C²/(N·m²) | C²/(N·m²) | Simbólica, formulário p. 2, (Y) |
| $m$ | kg | kg | $m$, ✅ (1) |
| $g$ | m/s² | m/s² | $g$, (Z) |
| $d$ | m | m | $d$, ✅ (3) |
| $l$ | m | m | $l$, ✅ (2) |
| $s,h$ | m | m | [1], [2] |
| $\pi$ | — | — | Constante matemática |

**Substituição:**

$$F_e=k\frac{|(+q)(-q)|}{r^2}$$

Como $|(+q)(-q)|=|-q^2|=q^2$:

$$F_e=k\frac{q^2}{r^2}$$

**Cálculo algébrico, sem saltos:**

$$F_er^2=kq^2$$
$$q^2=\frac{F_er^2}{k}$$
$$q=\sqrt{\frac{F_er^2}{k}}$$

A raiz positiva é a pretendida, porque se pede a magnitude de cada carga. Substituindo [4]:

$$q=\sqrt{\frac{mgr^2}{k}\frac{s}{h}}$$

Substituindo a definição de $k$:

$$q=\sqrt{4\pi\varepsilon_0mgr^2\frac{s}{h}}$$

Por fim, substituímos o desvio horizontal [1] e a altura vertical [2]:

$$q=\sqrt{\frac{4\pi\varepsilon_0mgr^2\left(\frac{d-r}{2}\right)}{\sqrt{l^2-\left(\frac{d-r}{2}\right)^2}}}$$

### Resposta final 🟧 [6]

$$\boxed{q=\sqrt{\frac{4\pi\varepsilon_0mgr^2\left[\dfrac{d-r}{2}\right]}{\left\{l^2-\left[\dfrac{d-r}{2}\right]^2\right\}^{1/2}}}}\quad\mathrm C$$

A partícula esquerda tem carga $+q$ e a da direita tem carga $-q$. As magnitudes são iguais.

**Comparação com o professor:** a expressão obtida é exatamente a expressão impressa no enunciado, pois elevar a $1/2$ equivale a extrair a raiz quadrada. Não foi necessário atribuir valores a $m$, $l$, $d$ ou $r$.

## 7. Verificação e interpretação física

### 7.1 Unidades

Usando $q^2=4\pi\varepsilon_0mgr^2(s/h)$:

$$[q^2]=\frac{\mathrm C^2}{\mathrm N\,\mathrm m^2}\cdot\mathrm N\cdot\mathrm m^2\cdot\frac{\mathrm m}{\mathrm m}=\mathrm C^2$$

A raiz quadrada tem unidade C, como exigido.

### 7.2 Equilíbrio por substituição direta

A partir de [5], $T=mgl/h$. Usando a trigonometria de [2], obtemos:

$$T\cos\theta=\frac{mgl}{h}\frac{h}{l}=mg$$
$$T\sin\theta=\frac{mgl}{h}\frac{s}{l}=mg\frac{s}{h}=F_e$$

Logo, a tensão cancela o peso na vertical e a força de atração na horizontal. Isto confirma as duas componentes da resultante nula para cada partícula. Substituindo [6] em Coulomb recupera-se igualmente a expressão [4].

### 7.3 Coerência geométrica e limites

- Se $r$ tende para $d$ com $d>0$, o desvio $s$ tende para zero. Os fios tornam-se verticais e a carga calculada tende para zero, como seria de esperar sem atração elétrica.
- Se $s$ tende para $l$ por valores inferiores, $h$ tende para zero. A tensão e a força horizontal necessárias crescem sem limite no modelo, porque a tensão quase horizontal dificilmente consegue equilibrar o peso. Não se pode substituir $h=0$ na fórmula.
- A condição $r>0$ é indispensável: cargas pontuais coincidentes tornam a lei de Coulomb singular. Não se deve interpretar a expressão no ponto $r=0$.
- A expressão caracteriza um equilíbrio possível na geometria desenhada. Não garante estabilidade nem contempla o contacto das partículas reais, a rigidez dos fios ou a existência de outros campos.
- A resposta pressupõe meio equivalente ao vácuo. Se o meio tiver permissividade diferente, a constante de interação teria de ser alterada; o enunciado não fornece essa informação.

## 8. Resumo para o exame

| Pergunta | O que recordar |
|---|---|
| Matéria? | «partículas de igual massa», «equilíbrio», cargas opostas: eletrostática e equilíbrio de um pêndulo elétrico. |
| Fórmulas? | Lei de Coulomb e segunda lei de Newton (formulário, p. 1). A definição de $k$ consta da sebenta p. 5. Geometria e trigonometria permitem eliminar a inclinação. |
| Hipóteses? | Fios ideais, equilíbrio estático simétrico, cargas pontuais, meio equivalente ao vácuo, peso vertical e ausência de outras forças relevantes. |
| Resposta? | [6]: $q=\sqrt{4\pi\varepsilon_0mgr^2\,s/h}$, com $s=(d-r)/2$ e $h=\sqrt{l^2-s^2}$. |
| O que memorizar? | Identificar as três forças; projetar nos eixos; usar o ângulo com a vertical; dividir as duas equações de equilíbrio; usar $r$ (separação entre cargas) em Coulomb; extrair a raiz positiva para a magnitude. |

**Método a repetir no exame:** desenho → geometria → equilíbrio → intensidade da força elétrica → lei de Coulomb → isolamento de $q$ → verificação das unidades.

---

## 9. Ficheiros para VS Code

O PNG encontra-se na mesma pasta que este Markdown. Extraia o ZIP completo, abra este ficheiro `.md` no VS Code e utilize `Ctrl + Shift + V`. A versão JPEG é uma alternativa de visualização do esquema. As equações usam os delimitadores `$...$` e `$$...$$`.
