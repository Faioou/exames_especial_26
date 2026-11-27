![alt text](image-21.png)
![alt text](image-20.png)

**Física Aplicada — Temática 3: fluxo magnético, lei de Faraday, lei de Lenz e lei de Ohm.**

## 1. Esboço visual: o que tenho, onde e o que procuro?

A figura original acima representa uma espira metálica circular, vista de frente. A superfície delimitada pelo fio está colorida a azul; é essa área que interessa para o fluxo magnético, e não a secção transversal do próprio fio.

O campo magnético é perpendicular ao plano da espira e aumenta de intensidade. A espira não precisa de se deslocar para existir indução: basta que o fluxo magnético através dela varie.

Os pontos dentro de círculos ($\odot$) representam um campo que sai da folha. **Este sentido foi escolhido apenas para ilustrar o exercício**, porque o enunciado não indica se o campo entra ou sai da folha. A seta da corrente só é válida para essa escolha e para um campo de intensidade crescente. O desenho não está à escala.

A única incógnita pedida pelo enunciado é a intensidade da corrente induzida, 🟧 [4]. Os restantes números identificam os cálculos intermédios necessários.

## 2. Fundamentação exclusivamente a partir do enunciado

### 2.1. Enunciado

> Uma espira circular metálica, de raio 0,1 m, possui uma resistência elétrica de 2,0 Ω. Um campo magnético atua perpendicularmente ao plano da espira aumentando de intensidade à taxa de 0,10 Ts⁻¹. Qual a intensidade da corrente induzida na espira?

Resposta fornecida: $i=1,6\times10^{-3}\ \mathrm{A}$.

### 2.2. Interpretar literalmente o enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma espira» | ✅ (1) $N=1$ volta condutora | O fluxo através de N espiras reduz-se ao fluxo através de uma espira. |
| «circular metálica, de raio 0,1 m» | ✅ (2) $r=0,1\ \mathrm{m}$; o fio é condutor e delimita um círculo | A geometria permite calcular a área do círculo [1]. O caráter condutor permite a circulação de corrente num circuito fechado. |
| «possui uma resistência elétrica de 2,0 Ω» | ✅ (3) $R=2,0\ \Omega$ | A resistência e a tensão induzida permitem determinar a corrente pela lei de Ohm, no modelo resistivo. |
| «Um campo magnético atua perpendicularmente ao plano da espira» | ✅ (4) Ângulo entre campo e plano: $90^\circ$. O ângulo entre o campo e uma normal escolhida no mesmo sentido do campo é $\theta=0^\circ=0\ \mathrm{rad}$. | A expressão do fluxo contém $\cos\theta$, com $\theta$ medido em relação à normal, não ao plano. |
| «aumentando de intensidade à taxa de 0,10 Ts⁻¹» | ✅ (5) $dB/dt=+0,10\ \mathrm{T/s}$; o módulo do campo aumenta | O fluxo varia no tempo; aplica-se a lei de Faraday. A derivada do fluxo [2] não é igual à derivada do campo: é necessário considerar a área. |
| «Qual a intensidade da corrente induzida na espira?» | 🟧 [4] $I=?$ em A | Calcular a f.e.m. induzida [3] e relacioná-la com a resistência (3). |

### 2.3. O que significa cada conceito novo?

- **Campo magnético** $\vec B$: grandeza vetorial medida em tesla (T). Aqui conhecemos a rapidez de variação do seu módulo, não o módulo num determinado instante.
- **Fluxo magnético** $\Phi_m$: mede a contribuição do campo magnético que atravessa uma superfície orientada. A unidade é o weber (Wb). Ver `aula_6_7.pdf`, p. 6, diapositivo 24.
- **Força eletromotriz induzida** $\varepsilon_{\mathrm{induzida}}$: energia por unidade de carga associada à indução; é medida em volts, não em newtons, apesar do nome. A lei de Faraday relaciona-a com a taxa de variação do fluxo. Ver `aula_6_7.pdf`, p. 6, diapositivo 25.
- **Corrente induzida**: circulação de cargas no condutor provocada pela indução. A lei de Lenz permite determinar o sentido em que a corrente se opõe à variação de fluxo que a origina. Ver `aula_6_7.pdf`, p. 7, diapositivo 27.

**Cuidado:** $B$ tem unidade T, $dB/dt$ tem unidade T/s e $d\Phi_m/dt$ tem unidade Wb/s. São grandezas diferentes. Não podemos substituir $B$ por $0,10\ \mathrm{T}$.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou escolha | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | O campo externo é espacialmente uniforme sobre a área delimitada pela espira, com a taxa dada aplicada a toda a área. | O enunciado fornece uma única taxa de variação e uma única orientação para o campo. | Aplicar diretamente $\Phi_m=NBA\cos\theta$. |
| (Y) | A espira é fixa, sem deformação ou rotação; área e orientação constantes durante a variação. | Apenas se indica uma variação da intensidade do campo, sem movimentos ou deformações. | Retirar $N$, $A$ e $\cos\theta$ da derivada temporal. |
| (Z) | Circuito fechado, comportamento óhmico, resistência constante e autoindução desprezável (ou regime em que o seu efeito transitório já não é relevante). | Uma espira metálica com resistência especificada, sem indutância nem condições iniciais, sugere o modelo resistivo simples usado nos exercícios. | Igualar o módulo da f.e.m. externa induzida à queda de tensão resistiva, calculando a corrente pela lei de Ohm. |
| (W) | Escolhe-se a normal da superfície no mesmo sentido do campo magnético externo, admitindo que esse sentido se mantém no intervalo considerado. | A orientação do plano é dada, mas o sentido absoluto de $\vec B$ não é indicado. Trata-se de uma escolha de referência, não de um novo dado experimental. | Usar $\theta=0^\circ$ e interpretar coerentemente os sinais de Faraday e Lenz. |

**Factos e dados indeterminados:** não sabemos o valor absoluto de $B$, o instante inicial, o sentido absoluto do campo, nem a autoindutância da espira. O valor de $B$ não é necessário para calcular a taxa do fluxo sob (X), (Y) e (W). Se a autoindução tiver um efeito relevante, os dados não bastam para calcular a corrente instantânea sem informações adicionais. Não se deve inferir a ausência de um transitório apenas porque o enunciado não menciona o tempo.

## 4. Fórmulas do formulário, símbolos e SI

Usaremos exclusivamente as expressões físicas que constam do `Formulário.pdf`, p. 1. As relações de geometria, as propriedades de derivação e as manipulações algébricas são ferramentas matemáticas, não novas fórmulas físicas.

### 4.1. Fluxo magnético

**Expressão original do formulário, p. 1:**

$$
\Phi_m=NBA\cos\theta
$$

Justificação: «Uma espira» ✅ (1), «circular ... raio 0,1 m» ✅ (2) e «perpendicularmente ao plano» ✅ (4). Hipóteses (X), (Y) e escolha (W). A expressão corresponde ao caso de campo uniforme; a forma integral geral também está na p. 1 do formulário. A sebenta `aula_6_7.pdf`, p. 6, diapositivo 24, apresenta o produto escalar entre campo e vetor de área. É esse produto escalar que fixa o ângulo relativamente à normal da superfície.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\Phi_m$ | Fluxo magnético (fluxo ligado, quando há N voltas) | Wb |
| $N$ | Número de espiras | Adimensional |
| $B$ | Módulo do campo magnético | T |
| $A$ | Área delimitada pela espira | m² |
| $\theta$ | Ângulo entre campo e normal da superfície | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\Phi_m$ | Wb | Wb | Valor absoluto indeterminado; interessa a derivada [2] |
| $N$ | — | — | 1, ✅ (1) |
| $B$ | T | T | Não fornecido; taxa conhecida ✅ (5) |
| $A$ | m² | m² | 🟧 [1] A calcular pela geometria |
| $\theta$ | rad | ° | $0^\circ$ pela perpendicularidade ✅ (4) e escolha (W) |

**Importante:** o ângulo entre o campo e o plano é $90^\circ$, mas o ângulo da fórmula é $0^\circ$ para a normal escolhida. Logo, $\cos0^\circ=1$, não zero.

### 4.2. Lei de Faraday

**Expressão original do formulário, p. 1:**

$$
\varepsilon_{\mathrm{induzida}}=-\frac{d\Phi}{dt}
$$

A notação $\Phi$ nesta expressão refere-se ao fluxo magnético $\Phi_m$ anterior. A expressão é escolhida devido a «aumentando de intensidade à taxa de 0,10 Ts⁻¹» ✅ (5), em conjunto com (1), (2) e (4). Com (X), (Y) e (W), a variação de fluxo resulta apenas da variação da intensidade de $B$. Na sebenta `aula_6_7.pdf`, p. 6, diapositivo 25, a mesma lei é aplicada à derivada do produto $BA\cos\theta$. O sinal negativo é interpretado pela lei de Lenz (p. 7, diapositivo 27).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\varepsilon_{\mathrm{induzida}}$ | Força eletromotriz induzida, com sinal segundo a orientação escolhida | V |
| $\Phi$ | Fluxo magnético | Wb |
| $t$ | Tempo | s |
| $d\Phi/dt$ | Taxa instantânea de variação do fluxo | Wb/s = V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\varepsilon_{\mathrm{induzida}}$ | V | V | 🟧 [3] A calcular |
| $\Phi$ | Wb | Wb | Indeterminado em valor absoluto |
| $t$ | s | s | Não fornecido nem necessário isoladamente |
| $d\Phi/dt$ | Wb/s | Wb/s | 🟧 [2] A calcular a partir de ✅ (5) |

Não usamos a outra expressão $\varepsilon_{\mathrm{induzida}}=vBl$ do formulário: o enunciado não fornece movimento de um condutor. O mecanismo aqui é a variação do campo magnético no tempo.

### 4.3. Lei de Ohm

**Expressão original do formulário, p. 1:**

$$
V=RI
$$

Justificação: «resistência elétrica de 2,0 Ω» ✅ (3) e pedido da intensidade da corrente. A f.e.m. induzida é a origem da circulação de cargas. Hipótese (Z). Na sebenta `Aula 4_5.pdf`, p. 2, diapositivos 5 e 6, a lei de Ohm relaciona a diferença de potencial, a resistência e a corrente; o diapositivo 8 utiliza explicitamente $V=RI$.

No modelo de circuito fechado puramente resistivo, a queda resistiva em módulo iguala o módulo da f.e.m. induzida. Esta é também a condição de balanço das tensões na malha, coerente com $\sum_i V_i=0$ do formulário (p. 1) e com a lei das malhas na sebenta `Aula 4_5.pdf`, p. 3, diapositivo 10. Não se identifica a f.e.m. com uma diferença de potencial eletrostática global em torno de toda a espira: trata-se do balanço do circuito equivalente.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Módulo da queda de tensão resistiva | V |
| $R$ | Resistência elétrica da espira inteira | Ω |
| $I$ | Intensidade (módulo) da corrente induzida | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V$ | V | V | Módulo de $\varepsilon_{\mathrm{induzida}}$, 🟧 [3] a calcular |
| $R$ | Ω | Ω | 2,0, ✅ (3) |
| $I$ | A | A | 🟧 [4] A calcular |

## 5. Organização das grandezas por objeto e região

### 5.1. Espira metálica circular

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Número de voltas | $N$ | ✅ (1) uma espira | Identificação direta | 1 |
| Raio | $r$ | ✅ (2) 0,1 m | Já está em SI | 0,1 m |
| Resistência elétrica | $R$ | ✅ (3) 2,0 Ω | Já está em SI | 2,0 Ω |
| Área delimitada | $A$ | 🟧 [1] | Geometria circular | A calcular |

**Atenção:** o raio geométrico $r$ não é a resistência elétrica $R$. O comprimento do fio e a sua secção transversal não são necessários, porque já conhecemos a resistência da espira.

### 5.2. Região do campo magnético

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Intensidade do campo | $B$ | Não indicada | Nenhuma | Indeterminada |
| Taxa de variação do módulo de B | $dB/dt$ | ✅ (5) 0,10 T/s; crescente | Já está em SI; sinal positivo | $+0,10\ \mathrm{T/s}$ |
| Ângulo com a normal | $\theta$ | ✅ (4), (W) | Perpendicular ao plano → paralelo à normal escolhida | $0^\circ=0\ \mathrm{rad}$ |
| Fator angular | $\cos\theta$ | ✅ (4), (W) | $\cos0^\circ=1$ | 1 |
| Fluxo absoluto | $\Phi_m$ | Depende de B desconhecido | Não calculável numericamente | Indeterminado |
| Taxa de fluxo | $d\Phi_m/dt$ | 🟧 [2] | Derivar a expressão do fluxo | A calcular |

### 5.3. Circuito equivalente da espira

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| F.e.m. induzida | $\varepsilon_{\mathrm{induzida}}$ | 🟧 [3] | Lei de Faraday | A calcular |
| Tensão resistiva | $V$ | 🟧 [3], (Z) | Módulo da f.e.m. | A calcular |
| Corrente induzida | $I$ | 🟧 [4] | Lei de Ohm | A calcular |

### 5.4. Ordem da cadeia de cálculos

🟧 [1] Área → 🟧 [2] taxa de variação do fluxo → 🟧 [3] f.e.m. induzida → 🟧 [4] intensidade da corrente (resposta final).

## 6. Resolução completa — única alínea

### 🟧 [1] Calcular a área delimitada pela espira

**Objetivo:** conhecer a área atravessada pelo campo magnético.

**1. Relação geométrica (não é uma fórmula física):**

$$
A=\pi r^2
$$

Justificada por «espira circular ... raio 0,1 m», ✅ (2).

**2. Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A$ | m² | m² | 🟧 [1] A calcular |
| $r$ | m | m | 0,1, ✅ (2) |
| $\pi$ | — | — | Constante matemática |

**3. Substituição:**

$$
A=\pi(0,1\ \mathrm m)^2
$$

**4. Cálculos:**

$$
\begin{aligned}
A&=\pi(10^{-1})^2\ \mathrm{m^2}\\
&=\pi\times10^{-2}\ \mathrm{m^2}\\
&=0,0314159265359\ldots\ \mathrm{m^2}
\end{aligned}
$$

**5. Resultado [1]:**

$$
\boxed{A=\pi\times10^{-2}\ \mathrm{m^2}\approx3,14159\times10^{-2}\ \mathrm{m^2}}
$$

A unidade é m² porque elevámos uma medida de comprimento ao quadrado. Conservaremos $\pi$ na expressão exata para não acumular erros de arredondamento.

**6. Ligação:** a área é necessária para calcular a rapidez de variação do fluxo magnético [2].

### 🟧 [2] Calcular a taxa de variação do fluxo magnético

**Objetivo:** transformar a taxa de variação do campo, dada em T/s, na taxa de variação do fluxo, dada em Wb/s.

**1. Fórmula original do formulário, p. 1:**

$$
\Phi_m=NBA\cos\theta
$$

Justificação: ✅ (1), (2), (4), (5); hipóteses (X), (Y) e escolha (W). A lei de Faraday exige a derivada do fluxo, pelo que derivamos a expressão em ordem ao tempo. Como $N$, $A$ e $\theta$ são constantes, a única parcela que varia é $B(t)$:

$$
\frac{d\Phi_m}{dt}=\frac{d}{dt}\big(NAB(t)\cos\theta\big)
$$

$$
\frac{d\Phi_m}{dt}=NA\cos\theta\frac{dB}{dt}
$$

Esta relação foi deduzida da fórmula original por uma propriedade matemática da derivada (derivada de uma constante vezes uma função).

**2. Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $d\Phi_m/dt$ | Wb/s | Wb/s | 🟧 [2] A calcular |
| $\Phi_m$ | Wb | Wb | Valor absoluto desconhecido, não necessário |
| $t$ | s | s | Variável temporal, sem valor numérico necessário |
| $N$ | — | — | 1, ✅ (1) |
| $A$ | m² | m² | $\pi\times10^{-2}$, 🟧 [1] |
| $\theta$ | rad | ° | 0, ✅ (4), (W) |
| $\cos\theta$ | — | — | 1, geometria de ✅ (4), (W) |
| $B$ | T | T | Valor absoluto indeterminado |
| $dB/dt$ | T/s | T/s | $+0,10$, ✅ (5), crescente |

**3. Substituição:**

$$
\frac{d\Phi_m}{dt}=1\,(\pi\times10^{-2}\ \mathrm{m^2})\cos0^\circ\,(+0,10\ \mathrm{T/s})
$$

**4. Cálculos:**

$$
\begin{aligned}
\frac{d\Phi_m}{dt}&=1\times\pi\times10^{-2}\times1\times10^{-1}\ \mathrm{T\,m^2/s}\\
&=+\pi\times10^{-3}\ \mathrm{Wb/s}
\end{aligned}
$$

Usámos a identidade de unidades $1\ \mathrm{Wb}=1\ \mathrm{T\,m^2}$, indicada na sebenta `aula_6_7.pdf`, p. 6, diapositivo 24.

**5. Resultado [2]:**

$$
\boxed{\frac{d\Phi_m}{dt}=+\pi\times10^{-3}\ \mathrm{Wb/s}\approx+3,14159\times10^{-3}\ \mathrm{Wb/s}}
$$

O sinal positivo indica que o fluxo externo orientado pela normal escolhida está a aumentar. Se escolhêssemos a normal oposta, o fluxo e a sua derivada teriam o sinal contrário, mas os módulos manter-se-iam.

**6. Ligação:** podemos agora aplicar diretamente a lei de Faraday para determinar a f.e.m. induzida [3].

### 🟧 [3] Calcular a força eletromotriz induzida

**Objetivo:** determinar a tensão induzida pela variação do fluxo.

**1. Fórmula original do formulário, p. 1:**

$$
\varepsilon_{\mathrm{induzida}}=-\frac{d\Phi}{dt}
$$

Justificação: campo crescente ✅ (5), taxa de fluxo determinada em [2]. Hipóteses (X), (Y), (W).

**2. Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\varepsilon_{\mathrm{induzida}}$ | V | V | 🟧 [3] A calcular |
| $\Phi$ | Wb | Wb | Valor absoluto indeterminado |
| $t$ | s | s | Variável da derivada |
| $d\Phi/dt$ | Wb/s | Wb/s | $+\pi\times10^{-3}$, 🟧 [2] |

**3. Substituição:**

$$
\varepsilon_{\mathrm{induzida}}=-(+\pi\times10^{-3}\ \mathrm{Wb/s})
$$

**4. Cálculos:**

$$
\varepsilon_{\mathrm{induzida}}=-\pi\times10^{-3}\ \mathrm V
$$

**5. Resultado [3]:**

$$
\boxed{\varepsilon_{\mathrm{induzida}}\approx-3,14159\times10^{-3}\ \mathrm V}
$$

O sinal negativo não significa que a intensidade seja negativa: é o sinal da f.e.m. orientada, segundo a convenção escolhida (W). Pelo sentido de circulação positivo associado à normal pela mão direita, a lei de Lenz indica que a corrente induzida cria um campo que contraria o aumento do fluxo externo.

Para utilizar a lei de Ohm com intensidades, tomamos o módulo:

$$
\boxed{V=\lvert\varepsilon_{\mathrm{induzida}}\rvert=\pi\times10^{-3}\ \mathrm V\approx3,14159\ \mathrm{mV}}
$$

Esta igualdade entre o módulo da f.e.m. e a queda de tensão resistiva depende da hipótese (Z). A conversão usa $1\ \mathrm{mV}=10^{-3}\ \mathrm V$.

**6. Ligação:** já conhecemos a tensão que impulsiona a corrente e a resistência do circuito; falta determinar [4].

### 🟧 [4] Calcular a intensidade da corrente induzida — resposta da alínea

**Objetivo:** calcular a grandeza efetivamente pedida pelo enunciado.

**1. Fórmula original do formulário, p. 1:**

$$
V=RI
$$

Justificação: «resistência elétrica de 2,0 Ω» ✅ (3), f.e.m. induzida [3] e hipótese (Z).

Isolamos a incógnita. Como $R=2,0\ \Omega\ne0$, podemos dividir ambos os membros por R:

$$
\frac{V}{R}=\frac{RI}{R}
$$

$$
I=\frac{V}{R}=\frac{\lvert\varepsilon_{\mathrm{induzida}}\rvert}{R}
$$

**2. Valores e origem:**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I$ | A | A | 🟧 [4] A calcular |
| $V$ | V | V | $\pi\times10^{-3}$, módulo da f.e.m. 🟧 [3], (Z) |
| $R$ | Ω | Ω | 2,0, ✅ (3) |

**3. Substituição:**

$$
I=\frac{\pi\times10^{-3}\ \mathrm V}{2,0\ \Omega}
$$

**4. Cálculos:**

$$
\begin{aligned}
I&=\frac{\pi}{2,0}\times10^{-3}\ \mathrm A\\
&=1,57079632679\ldots\times10^{-3}\ \mathrm A
\end{aligned}
$$

**5. Resultado [4] e resposta final:**

$$
\boxed{I\approx1,6\times10^{-3}\ \mathrm A=1,6\ \mathrm{mA}}
$$

A corrente é aproximadamente 1,6 miliampères ($1\ \mathrm{mA}=10^{-3}\ \mathrm A$).

**Comparação com o professor:** $1,6\times10^{-3}\ \mathrm A$. O resultado coincide com a resposta fornecida, após arredondamento. O enunciado apresenta o raio como 0,1 m (um algarismo significativo); se se aplicar estritamente essa precisão a todo o resultado, obtém-se $2\times10^{-3}\ \mathrm A$ a um algarismo significativo. Mantemos também o resultado a dois algarismos significativos usado pelo professor, sem alterar nenhum dado de entrada.

**6. Ligação:** verificar a coerência dos cálculos, os sinais e a interpretação física.

## 7. Verificação e interpretação

### 7.1. Verificação algébrica independente da sequência numérica

Podemos encadear as expressões originais do formulário, p. 1, sem arredondar os resultados intermédios:

$$
\Phi_m=NBA\cos\theta,\qquad
\varepsilon_{\mathrm{induzida}}=-\frac{d\Phi_m}{dt},\qquad V=RI
$$

Com (X), (Y), (Z) e (W), obtemos por substituição:

$$
I=\frac{\lvert NA\cos\theta\,dB/dt\rvert}{R}
$$

A relação geométrica $A=\pi r^2$ permite ainda escrever:

$$
I=\frac{\lvert N\pi r^2\cos\theta\,dB/dt\rvert}{R}
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $I$ | A | 🟧 [4] A confirmar |
| $N$ | — | 1, ✅ (1) |
| $\pi$ | — | Constante matemática |
| $r$ | m | 0,1, ✅ (2) |
| $\theta$ | rad ou ° | $0^\circ$, ✅ (4), (W) |
| $dB/dt$ | T/s | $+0,10$, ✅ (5) |
| $R$ | Ω | 2,0, ✅ (3) |

$$
I=\frac{1\times\pi(0,1\ \mathrm m)^2\times1\times0,10\ \mathrm{T/s}}{2,0\ \Omega}
=1,57079632679\ldots\times10^{-3}\ \mathrm A
$$

Confirma [4]. Não se trata de uma nova fórmula física: é uma dedução das três expressões originais, válida nas condições especificadas.

### 7.2. Verificação dimensional

| Etapa | Operação com unidades | Resultado esperado |
|---|---|---|
| Área [1] | m × m | m² |
| Taxa de fluxo [2] | m² × T/s | Wb/s |
| F.e.m. [3] | Wb/s | V |
| Corrente [4] | V/Ω | A |

### 7.3. Lei de Lenz: direção e sentido da corrente

O enunciado não pede o sentido, apenas a intensidade. Contudo, a lei de Lenz (sebenta `aula_6_7.pdf`, p. 7, diapositivo 27) permite verificar o significado do sinal negativo da lei de Faraday.

| Situação ilustrativa (vista frontal) | Variação do campo externo | Campo que a corrente induzida tende a criar | Sentido da corrente convencional |
|---|---|---|---|
| $\vec B$ sai da folha ($\odot$) | Intensidade aumenta | Entra na folha ($\otimes$) | Horário, como no esquema |
| $\vec B$ entra na folha ($\otimes$) | Intensidade aumenta | Sai da folha ($\odot$) | Anti-horário |

O sentido da corrente é confirmado pela regra da mão direita apresentada para o campo criado por correntes na sebenta `aula_6_7.pdf`, p. 4, diapositivo 16, aplicada aqui à circulação na espira (também ver p. 5, diapositivo 18, campo no centro de uma espira).

O campo induzido contraria **a variação do fluxo externo**, e não obrigatoriamente o próprio campo em todas as situações. Se o campo estivesse a diminuir, os sentidos da corrente seriam invertidos em relação aos indicados na tabela.

### 7.4. Verificação física e limites

- Um campo constante, mantendo a área e a orientação fixas, produziria taxa de fluxo nula e, neste modelo, corrente induzida nula.
- Uma área maior ou uma taxa de variação do campo maior produziria uma f.e.m. maior.
- Uma resistência maior, para a mesma f.e.m., produziria uma corrente menor.
- Não é necessário conhecer a intensidade absoluta de B, nem inventar um intervalo de tempo de 1 segundo: já é dada a taxa de variação por segundo.
- A energia que se dissipa na resistência vem do agente externo responsável por variar o campo magnético. A lei de Lenz traduz a oposição à variação que origina a indução; não há criação de energia do nada.
- Se a autoindução não for desprezável, ou a espira se mover/deformar, a corrente poderá depender de outros dados. O resultado apresentado está condicionado ao modelo resistivo, fixo e uniforme identificado nas hipóteses.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| **Matéria?** | «Campo magnético ... aumentando de intensidade» → fluxo magnético variável, Faraday e Lenz; «resistência elétrica» → lei de Ohm. |
| **Fórmulas?** | Fluxo: $\Phi_m=NBA\cos\theta$; Faraday: $\varepsilon_{\mathrm{induzida}}=-d\Phi/dt$; Ohm: $V=RI$. Todas na p. 1 do formulário. |
| **Geometria?** | Área delimitada pela espira: $A=\pi r^2$. O ângulo da fórmula do fluxo é com a normal, não com o plano. |
| **Hipóteses?** | (X) Campo uniforme, (Y) espira fixa, (Z) modelo resistivo e (W) normal de referência escolhida. |
| **Resposta?** | 🟧 [4] $I\approx1,6\times10^{-3}\ \mathrm A=1,6\ \mathrm{mA}$, coincidente com o professor após arredondamento. |
| **O que memorizar?** | Primeiro calcular a área, depois a derivada do fluxo, a f.e.m. e por fim a corrente. Não confundir B com dB/dt, nem a f.e.m. com a força mecânica. O sinal de Faraday indica a oposição à variação do fluxo. |

### Referências exatas dos materiais utilizados

| Ficheiro | Página PDF / diapositivo | Conteúdo consultado |
|---|---|---|
| `Formulário.pdf` | p. 1 | Fluxo magnético, lei de Faraday, lei de Ohm e lei das malhas. |
| `aula_6_7.pdf` | p. 4 / diap. 16 | Regra da mão direita. |
| `aula_6_7.pdf` | p. 5 / diap. 18 | Campo magnético no centro de uma espira. |
| `aula_6_7.pdf` | p. 6 / diap. 24–25 | Fluxo magnético, unidade Wb e lei de Faraday. |
| `aula_6_7.pdf` | p. 7 / diap. 27 | Lei de Lenz. |
| `Aula 4_5.pdf` | p. 2 / diap. 5, 6 e 8 | Lei de Ohm, resistência e expressão V = RI. |
| `Aula 4_5.pdf` | p. 3 / diap. 10 | Lei das malhas. |
| `1_aula inicial.pdf` | p. 10 / diap. 19 | Prefixos do SI (mili = 10⁻³). |

---

## 9. Visualização no VS Code

Mantenha `Exercicio_06_Resolucao.md` e `Esquema_Exercicio_06.png` na mesma pasta. Abra o Markdown e pressione `Ctrl + Shift + V` para a pré-visualização. O caminho da imagem é relativo. As equações usam `$...$` e `$$...$$`.
