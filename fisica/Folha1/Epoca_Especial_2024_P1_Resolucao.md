# Época Especial 2024 — P.1 | Eletrostática: campo de um plano infinito e equilíbrio de uma partícula

![Esboço visual](Esquema_Especial_2024_P1.png)

O esquema representa a vista lateral do plano vertical e da partícula suspensa. Os comprimentos das setas e o ângulo são ilustrativos. A tensão mecânica do fio será designada por $T$, não devendo ser confundida com a unidade tesla nem com uma tensão elétrica.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «massa igual a 40 g» | ✅ (1) $m=40\,\mathrm{g}$ | A massa permite calcular o peso a partir da segunda lei de Newton aplicada à gravidade. |
| «carga de 75 nC» | ✅ (2) $q=+75\,\mathrm{nC}$ | A carga positiva sofre uma força elétrica com o mesmo sentido do campo: $\vec F_e=q\vec E$. |
| «pendurada de um fio de 7 cm que está fixo a um plano vertical» | ✅ (3) $L=7\,\mathrm{cm}$; tensão mecânica dirigida ao ponto de suspensão. | A geometria permite decompor a tensão em componentes horizontal e vertical. O comprimento não determina, por si só, o ângulo. |
| «carga superficial constante $\sigma=22\,\mathrm{nC/cm^2}$» | ✅ (4) $\sigma=+22\,\mathrm{nC/cm^2}$ | Trata-se de densidade superficial de carga, não da carga total do plano. |
| «pode ser considerado infinito» | ✅ (5) Plano ideal infinito e uniformemente carregado. | Em conjunto com (4), justifica a expressão $|\vec E|=\sigma/(2\varepsilon_0)$ do formulário, no modelo de lâmina isolada. |
| «Faça um esquema das forças a que a partícula está sujeita» | Alínea a), 8%: identificar forças e sentidos. | Distinguir peso, força elétrica e tensão mecânica do fio. |
| «Calcule o campo elétrico produzido pelo plano vertical» | Alínea b), 11%: $\vec E$ a calcular. | Usar a fórmula de campo do plano infinito, e não a de uma carga pontual. |
| «Calcule o ângulo $\theta$ que o fio faz com o plano vertical» | Alínea c), 11%: $\theta$ a calcular; ângulo com a vertical. | O equilíbrio e a decomposição vetorial permitem relacionar a força elétrica e o peso. |

### Conceitos da matéria confirmados nas sebentas

Fonte: `2_3_aulas_cargas_campos_potencial.pdf` (Aulas 2 e 3, Temática 1). As páginas indicadas são páginas do PDF; cada uma contém dois diapositivos.

| Página / diapositivo | Conceito relevante |
|---|---|
| p. 6, diapositivo 12, «Pêndulo Elétrico» | Equilíbrio por componentes, tensão, peso e força elétrica; divisão das equações para eliminar a tensão. A orientação do diagrama de forças coincide com a deste exame. |
| p. 13, diapositivo 26 | Lei de Gauss aplicada a um plano infinito uniformemente carregado: o campo é normal ao plano e tem módulo $\sigma/(2\varepsilon_0)$. A figura mostra o campo a afastar-se de uma lâmina positiva. |

O **campo elétrico** caracteriza a ação elétrica que uma carga de prova sentiria numa posição. A força efetiva depende da carga da partícula colocada nesse campo. Um plano infinito não é uma carga pontual; por isso não se aplica aqui a expressão com $1/r^2$.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Partícula em equilíbrio estático, $\vec a=\vec 0$. | A figura mostra a posição inclinada e o enunciado pede um único ângulo sem indicar movimento. | Impor a soma vetorial nula das forças. Sem equilíbrio, o ângulo não é determinado unicamente pelos dados. |
| (Y) | Fio ideal, de massa desprezável, esticado e sem carga relevante. | É o modelo habitual de partícula pendurada por um fio. | A tensão atua ao longo do fio em direção ao ponto fixo. |
| (Z) | Plano modelado como uma lâmina isolada, infinitamente extensa, com carga superficial uniforme e meio com permissividade $\varepsilon_0$ (vácuo ou ar aproximado). | O enunciado diz «constante» e «infinito»; é exatamente o modelo do diapositivo 26. | Aplicar o campo com o fator 2 no denominador. Não confundir com o campo imediatamente exterior de uma superfície condutora em equilíbrio, que é outro modelo. |
| (W) | Gravidade terrestre uniforme, sem outras forças relevantes (impulsão, arrasto, polarização do plano, etc.). | A partícula está suspensa num fio perto da superfície terrestre, sem outros efeitos indicados. | Determinar o peso com $g$ do formulário e considerar apenas três forças. |
| (U) | Referencial: $+x$ para a direita, rumo ao plano; $+y$ para cima. | Escolha didática compatível com a figura. | Escrever os sinais das componentes. |

O comprimento de 7 cm é um dado real, mas não é necessário para calcular o campo uniforme nem a direção de equilíbrio. A figura não fornece uma medição do ângulo; este tem de ser calculado. O equilíbrio é uma hipótese: a suspensão por si só não exclui oscilações.

## 3. Fórmulas do formulário e unidades SI

### F1 — Campo elétrico de um plano infinito

**Original — `Formulário.pdf`, p. 1, primeira linha:**

$$|\vec E|=\frac{\sigma}{2\varepsilon_0}$$

Justificação: ✅ (4), (5); pedido b); hipótese (Z). Esta expressão já consta do formulário: não é necessário deduzi-la pela lei de Gauss. A sebenta, p. 13, diapositivo 26, confirma a geometria e o sentido.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E$ | Campo elétrico | N/C ou V/m |
| $\sigma$ | Densidade superficial de carga | C/m² |
| $\varepsilon_0$ | Permissividade elétrica do vácuo | C²/(N·m²) ou F/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E=|\vec E|$ | V/m | V/m | a calcular [4] |
| $\sigma$ | C/m² | C/m² | a converter [3], ✅ (4) |
| $\varepsilon_0$ | C²/(N·m²) | C²/(N·m²) | $8{,}85\times10^{-12}$ — formulário, p. 2, constantes físicas |

### F2 — Força elétrica sobre a partícula

**Original — `Formulário.pdf`, p. 1:**

$$\vec F=q\vec E$$

Neste exercício escrevemos $\vec F_e=q\vec E$ para identificar a força elétrica. Justificação: ✅ (2); pedidos a) e c); hipóteses (Z), (U). Como $q>0$, a força aponta no sentido de $\vec E$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $q$ | Carga da partícula | C |
| $\vec E$ | Campo elétrico externo | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_e$ | N | N | a calcular [5] |
| $q$ | C | C | a converter [2], ✅ (2) |
| $\vec E$ | N/C | N/C | a calcular [4], sentido $-x$ de (Z), (U) |

### F3 — Segunda lei de Newton

**Original — `Formulário.pdf`, p. 1:**

$$\sum_i\vec F_i=m\vec a$$

Justificação: ✅ (1), (3); pedidos a) e c); hipóteses (X), (Y), (W), (U).

O peso $\vec P$ é a força gravitacional. Aplicando a segunda lei a uma partícula sujeita exclusivamente à gravidade, cuja aceleração é por definição $\vec g$, deduz-se $\vec P=m\vec g$. Esta é uma relação deduzida, não uma nova fórmula atribuída ao formulário. O formulário fornece $g=9{,}81\,\mathrm{m/s^2}$ na p. 2.

No equilíbrio, $\vec a=\vec 0$ e, portanto, $\vec T+\vec F_e+\vec P=\vec 0$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força que atua na partícula | N |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração resultante | m/s² |
| $\vec P$ | Peso | N |
| $\vec g$ | Aceleração gravitacional | m/s² |
| $\vec T$ | Tensão mecânica do fio | N |
| $\theta$ | Ângulo com a vertical | rad (SI); graus na resposta |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $m$ | kg | kg | a converter [1], ✅ (1) |
| $\vec a$ | m/s² | m/s² | $\vec 0$, (X) |
| $\vec g$ | m/s² | m/s² | $-9{,}81\vec e_y$, p. 2, (W), (U) |
| $\vec P$ | N | N | a calcular [6] |
| $\vec F_e$ | N | N | a calcular [5] |
| $\vec T$ | N | N | incógnita auxiliar, eliminada |
| $\sum_i\vec F_i$ | N | N | $\vec 0$, (X) |
| $\theta$ | rad | graus | a calcular [7], pedido c) |

As relações $T_x=T\sin\theta$ e $T_y=T\cos\theta$ serão obtidas pela geometria do triângulo de componentes. Não são fórmulas físicas adicionais.

## 4. Dados e conversões — tabelas por objeto

### Partícula

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Massa | $m$ | 40 g, ✅ (1) | $40\times10^{-3}$ kg | [1] $0{,}040$ kg |
| Carga | $q$ | +75 nC, ✅ (2) | $75\times10^{-9}$ C | [2] $+7{,}5\times10^{-8}$ C |
| Aceleração | $\vec a$ | (X) | Equilíbrio estático | $\vec 0$ |
| Força elétrica | $\vec F_e$ | pedido a) | F2 | a calcular [5] |
| Peso | $\vec P$ | ✅ (1), (W) | F3 deduzida | a calcular [6] |

### Plano carregado e meio

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Densidade superficial | $\sigma$ | 22 nC/cm², ✅ (4) | $22\times10^{-9}/10^{-4}$ C/m² | [3] $2{,}2\times10^{-4}$ C/m² |
| Permissividade | $\varepsilon_0$ | Formulário p. 2, (Z) | Já em SI | $8{,}85\times10^{-12}$ C²/(N·m²) |
| Campo elétrico | $\vec E$ | ✅ (4), (5); pedido b) | F1 | a calcular [4] |

**Atenção à conversão de área:** $1\,\mathrm{cm}=10^{-2}\,\mathrm m$; logo $1\,\mathrm{cm^2}=(10^{-2}\,\mathrm m)^2=10^{-4}\,\mathrm{m^2}$. Como a área está no denominador, divide-se por $10^{-4}$.

### Fio e gravidade

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Comprimento do fio | $L$ | 7 cm, ✅ (3) | $7\times10^{-2}$ m | 0,07 m (não necessário às contas) |
| Tensão mecânica | $\vec T$ | ✅ (3), (Y) | Equilíbrio vetorial | incógnita auxiliar a eliminar |
| Aceleração da gravidade | $\vec g$ | Formulário p. 2, (W), (U) | Orientar para baixo | $-9{,}81\vec e_y\,\mathrm{m/s^2}$ |
| Ângulo com a vertical | $\theta$ | pedido c) | Geometria e F3 | a calcular [7] |

## 5. Resolução sequencial

### Conversões iniciais 🟧 [1] → [3]

Os três primeiros passos são conversões de unidades, não fórmulas físicas novas. Repetimo-los explicitamente para evidenciar a origem dos valores.

#### 🟧 [1] Massa em SI

**Objetivo:** obter a massa em kg para calcular o peso. **Conversão:** $1\,\mathrm g=10^{-3}\,\mathrm{kg}$.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $m$ | kg | 40 g, ✅ (1); valor SI a calcular |

$$m=40\times10^{-3}\,\mathrm{kg}=0{,}040\,\mathrm{kg}.$$

**Resultado [1]:** $m=0{,}040\,\mathrm{kg}$. Será usado em [6].

#### 🟧 [2] Carga em SI

**Objetivo:** obter a carga em C para calcular a força elétrica. **Conversão:** $1\,\mathrm{nC}=10^{-9}\,\mathrm C$.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $q$ | C | +75 nC, ✅ (2); valor SI a calcular |

$$q=+75\times10^{-9}\,\mathrm C=+7{,}5\times10^{-8}\,\mathrm C.$$

**Resultado [2]:** $q=+7{,}5\times10^{-8}\,\mathrm C$. Será usado em [5]; o sinal determina o sentido da força.

#### 🟧 [3] Densidade superficial em SI

**Objetivo:** converter a carga por unidade de área. **Conversões:** $1\,\mathrm{nC}=10^{-9}\,\mathrm C$ e $1\,\mathrm{cm^2}=10^{-4}\,\mathrm{m^2}$.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\sigma$ | C/m² | +22 nC/cm², ✅ (4); valor SI a calcular |

**Substituição e cálculo:**

$$\sigma=\frac{22\times10^{-9}\,\mathrm C}{(10^{-2}\,\mathrm m)^2}=\frac{22\times10^{-9}}{10^{-4}}\,\mathrm{C/m^2}=2{,}2\times10^{-4}\,\mathrm{C/m^2}.$$

**Resultado [3]:** $\sigma=+2{,}2\times10^{-4}\,\mathrm{C/m^2}$. Será usado em [4].

### Alínea a) — Diagrama das forças (8%)

**Objetivo:** identificar as forças que atuam na partícula e os respetivos sentidos, antes de calcular os módulos.

Fórmula original (formulário p. 1): $\vec F=q\vec E$; para o conjunto de forças, $\sum_i\vec F_i=m\vec a$.

| Força / símbolo | Unidade SI | Origem | Valor / sentido |
|---|---|---|---|
| $\vec F_e$ | N | Plano positivo ✅ (4), partícula positiva ✅ (2), F2 | módulo a calcular [5]; horizontal, para a esquerda, afastando-se do plano |
| $\vec P$ | N | Massa ✅ (1), gravidade (W) | módulo a calcular [6]; vertical, para baixo |
| $\vec T$ | N | Fio ✅ (3), (Y) | módulo desconhecido; oblíquo, para cima e para a direita, na direção do ponto de suspensão |
| $q$ | C | [2] | positivo |
| $\vec E$ | N/C | (Z), (U) | módulo a calcular [4]; para a esquerda |
| $m$ | kg | [1] | 0,040 kg |
| $\vec a$ | m/s² | (X) | $\vec 0$ |
| $\vec g$ | m/s² | Formulário p. 2, (W), (U) | $-9{,}81\vec e_y$ |
| $\sum_i\vec F_i$ | N | F3, (X) | $\vec 0$ |

O plano tem carga positiva. O campo sai do plano perpendicularmente à sua superfície. A partícula está à esquerda e tem carga positiva, logo é repelida para a esquerda. O peso aponta para baixo. A tensão do fio puxa a partícula para o ponto fixo: não a empurra para longe deste.

Em equilíbrio:

$$\vec F_e+\vec P+\vec T=\vec 0.$$

**Resposta da alínea a):** as três forças estão desenhadas no PNG inicial: força elétrica horizontal para a esquerda, peso vertical para baixo e tensão oblíqua para cima e para a direita. Não foi fornecida uma solução oficial deste exame; o diagrama foi verificado através do equilíbrio e do diapositivo 12 da sebenta. O campo elétrico, embora também representado a azul, não é uma quarta força.

---

### Alínea b) — 🟧 [4] Campo elétrico produzido pelo plano (11%)

**Objetivo:** determinar intensidade, direção e sentido de $\vec E$ na posição da partícula.

**Fórmula original (F1, formulário p. 1):**

$$|\vec E|=\frac{\sigma}{2\varepsilon_0}$$

Aplicável pelos dados ✅ (4), (5); pedido b), no modelo (Z). O fator 2 é essencial: o diapositivo 26 considera uma lâmina que produz campo nos dois lados.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $E$ | N/C = V/m | a calcular [4] |
| $\sigma$ | C/m² | $2{,}2\times10^{-4}$, [3] |
| $\varepsilon_0$ | C²/(N·m²) | $8{,}85\times10^{-12}$, formulário p. 2 |

**Substituição e cálculo:**

$$E=\frac{2{,}2\times10^{-4}\,\mathrm{C/m^2}}{2(8{,}85\times10^{-12}\,\mathrm{C^2/(N\cdot m^2)})}$$

$$E=\frac{2{,}2\times10^{-4}}{1{,}77\times10^{-11}}\,\mathrm{N/C}=1{,}242937853\times10^7\,\mathrm{N/C}.$$

**Resultado [4]:**

$$\boxed{\vec E=-1{,}242937853\times10^7\,\vec e_x\ \mathrm{V/m}}$$

A direção é horizontal, normal ao plano. O sentido é para a esquerda, para longe do plano positivo. $E$ é o módulo positivo; o sinal negativo pertence à componente $x$ do vetor.

**Resposta da alínea b):** $E\approx12{,}43\times10^6\,\mathrm{V/m}$. Não foi fornecida uma solução oficial para este exame. Como comparação complementar, o exercício 19 de eletrostática, com os mesmos dados e geometria, indica $12{,}42\times10^6\,\mathrm{V/m}$, valor muito próximo (diferença de cerca de 0,075%, compatível com constantes ou arredondamentos diferentes). Conservamos o valor não arredondado para a próxima alínea.

---

### Alínea c) — Ângulo de equilíbrio (11%)

#### 🟧 [5] Força elétrica sobre a partícula

**Objetivo:** obter a componente horizontal da força que a tensão do fio deve equilibrar.

**Fórmula original (F2, formulário p. 1):**

$$\vec F=q\vec E$$

Aplicável por ✅ (2), pedido c) e hipóteses (Z), (U).

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\vec F_e$ | N | a calcular [5] |
| $q$ | C | $+7{,}5\times10^{-8}$, [2] |
| $\vec E$ | N/C | $-1{,}242937853\times10^7\vec e_x$, [4] |

**Substituição:**

$$\vec F_e=(7{,}5\times10^{-8}\,\mathrm C)(-1{,}242937853\times10^7\vec e_x\,\mathrm{N/C})$$

$$\vec F_e=-0{,}9322033898\vec e_x\,\mathrm N.$$

**Resultado [5]:** $\boxed{F_e=0{,}9322033898\,\mathrm N}$, horizontal para a esquerda. Segue-se o cálculo da força vertical.

### 🟧 [6] Peso da partícula

**Objetivo:** obter a força vertical que a tensão deve equilibrar.

**Fórmula original (F3, formulário p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Para a força gravitacional isolada, a aceleração é $\vec g$, logo $\vec P=m\vec g$ (dedução descrita em F3). Aplicável por ✅ (1), (W), (U).

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\vec P$ | N | a calcular [6] |
| $m$ | kg | 0,040, [1] |
| $\vec g$ | m/s² | $-9{,}81\vec e_y$, formulário p. 2 |
| $\vec a$ (no caso de gravidade isolada) | m/s² | $\vec g$, na dedução; a aceleração real do corpo suspenso é nula |

**Substituição e cálculo:**

$$\vec P=(0{,}040\,\mathrm{kg})(-9{,}81\vec e_y\,\mathrm{m/s^2})=-0{,}3924\vec e_y\,\mathrm N.$$

**Resultado [6]:** $\boxed{P=0{,}3924\,\mathrm N}$, para baixo. Já temos os dois módulos necessários para determinar o ângulo.

### 🟧 [7] Ângulo que o fio faz com a vertical

**Objetivo:** usar o equilíbrio para eliminar a tensão mecânica desconhecida e determinar $\theta$.

**Fórmula original (F3, formulário p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Justificação: ✅ (3), pedido c) e hipóteses (X), (Y), (U). Em equilíbrio, a aceleração é zero. Portanto:

$$\vec T+\vec F_e+\vec P=\vec 0.$$

**Geometria:** o ângulo pedido é com a vertical, não com a horizontal. A tensão $T$ é a hipotenusa do triângulo formado pelas suas componentes; a componente vertical é o cateto adjacente e a horizontal é o cateto oposto. Logo $T_x=T\sin\theta$ e $T_y=T\cos\theta$.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $\theta$ | rad / graus | a calcular [7] |
| $T$ | N | a calcular se necessário; incógnita auxiliar, eliminada |
| $T_x,T_y$ | N | componentes a obter por equilíbrio |
| $\vec F_e$ | N | $-0{,}9322033898\vec e_x$, [5] |
| $\vec P$ | N | $-0{,}3924\vec e_y$, [6] |
| $m$ | kg | 0,040, [1] |
| $\vec a$ | m/s² | $\vec 0$, (X) |
| $\sum_i\vec F_i$ | N | $\vec 0$, (X) |

**Substituição na equação vetorial:**

$$T\sin\theta\,\vec e_x+T\cos\theta\,\vec e_y-0{,}9322033898\vec e_x-0{,}3924\vec e_y=\vec 0\quad(\mathrm N).$$

**Separação por eixos:**

| Eixo | Equação de equilíbrio | Isolamento |
|---|---|---|
| $x$ | $T\sin\theta-F_e=0$ | $T\sin\theta=F_e$ |
| $y$ | $T\cos\theta-P=0$ | $T\cos\theta=P$ |

Dividimos a equação horizontal pela vertical, porque a tensão $T$ aparece em ambas. É assim que se elimina essa incógnita sem precisar do seu módulo.

$$\frac{T\sin\theta}{T\cos\theta}=\frac{F_e}{P}$$

$$\frac{\sin\theta}{\cos\theta}=\frac{F_e}{P}\quad\Rightarrow\quad\tan\theta=\frac{F_e}{P}.$$

Esta última relação é **deduzida** da segunda lei de Newton e da trigonometria; não é uma fórmula física adicional do formulário.

$$\tan\theta=\frac{0{,}9322033898\,\mathrm N}{0{,}3924\,\mathrm N}=2{,}375645743\ \text{(aprox.)}$$

$$\theta=\arctan\!\left(\frac{0{,}9322033898}{0{,}3924}\right)=67{,}17191606^\circ.$$

Na calculadora, usar o modo DEG para obter graus. A função $\arctan$ (ou $\tan^{-1}$ na tecla) é a função inversa da tangente, não o recíproco desta.

**Resultado [7] e resposta da alínea c):**

$$\boxed{\theta\approx67{,}17^\circ\ \text{com a vertical}}$$

Coincide com a resposta impressa do exercício 19 de eletrostática, que possui os mesmos dados. Não é uma solução oficial fornecida para este exame. O ângulo com a horizontal seria o complementar, não o ângulo solicitado.

## 6. Verificação e interpretação física

- **Unidades:** $\sigma/\varepsilon_0$ tem unidade $(\mathrm{C/m^2})/(\mathrm{C^2/(N\cdot m^2)})=\mathrm{N/C}=\mathrm{V/m}$. $qE$ e $mg$ têm unidade N. A tangente é adimensional.
- **Sentidos:** a força elétrica é para a esquerda, o peso para baixo e a tensão tem as duas componentes positivas. Assim, a soma pode ser nula.
- **Coerência do ângulo:** a força elétrica é maior do que o peso; por isso $\tan\theta>1$ e o ângulo com a vertical deve ser superior a 45°. O resultado satisfaz esta condição.
- **Verificação vetorial independente:** das equações de equilíbrio, a tensão deve ter componentes $(F_e,P)$. Pela geometria, a sua direção faz com a vertical um ângulo cujo cosseno é $P/\sqrt{F_e^2+P^2}$. Substituindo os mesmos módulos, obtém-se novamente aproximadamente $67{,}17^\circ$. Não se introduz uma fórmula física nova: trata-se do teorema de Pitágoras e da definição de cosseno.
- **Comprimento do fio:** o campo de um plano infinito não depende da distância ao plano; por isso os 7 cm não entram nas equações de equilíbrio. Num plano finito, os efeitos de borda poderiam alterar o campo.
- **Limitação:** sem a hipótese de equilíbrio estático não se poderia determinar um ângulo único. O modelo de lâmina com carga fixa não descreve necessariamente uma parede metálica real com redistribuição de carga.
- **Precisão:** mantivemos os algarismos durante as contas. Os dados têm precisão limitada, mas apresentamos mais casas para facilitar a verificação dos cálculos. Com $g=10\,\mathrm{m/s^2}$, a aproximação alternativa daria $66{,}78^\circ$; a resposta principal usa $g=9{,}81\,\mathrm{m/s^2}$ do formulário.

## 7. Resumo para o exame

| Pergunta | O que recordar |
|---|---|
| Matéria? | «carga superficial constante» e «plano infinito» → eletrostática e lei de Gauss; «pendurada de um fio» → forças e equilíbrio. |
| Fórmulas? | Formulário p. 1: $E=\sigma/(2\varepsilon_0)$, $\vec F=q\vec E$, $\sum_i\vec F_i=m\vec a$. Constantes $g$ e $\varepsilon_0$ na p. 2. |
| Hipóteses? | (X) equilíbrio, (Y) fio ideal, (Z) plano infinito isolado uniformemente carregado, (W) gravidade e ausência de outras forças, (U) eixos escolhidos. |
| Resposta a) | Força elétrica para a esquerda, peso para baixo, tensão para o ponto de suspensão. |
| Resposta b) | $E\approx12{,}43\times10^6\,\mathrm{V/m}$, horizontal para fora do plano.  |
| Resposta c) | $\theta\approx67{,}17^\circ$ com a vertical. |
| O que memorizar? | Converter áreas ao quadrado, identificar o tipo de distribuição de carga, desenhar as forças, decompor a tensão a partir do ângulo correto e impor equilíbrio por eixos. A relação $\tan\theta=F_e/P$ é deduzida, não decorada como fórmula geral. |

**Ficheiros:** este Markdown e o PNG devem estar na mesma pasta. No VS Code, abrir o Markdown e usar `Ctrl + Shift + V` para a pré-visualização. A versão JPEG é alternativa de abertura do esquema. A pré-visualização na instalação do utilizador não foi testada diretamente.
