![alt text](image-19.png)
![alt text](image-18.png)

## 1. Esboço visual e leitura inicial

A figura representa uma espira quadrada ligada a uma lâmpada e a deslocar-se para a direita, entrando numa região de campo magnético dirigido para dentro da folha (símbolo ×). A parte azul mais escura representa a área da espira já imersa no campo. O desenho não está à escala.

**O que temos?** Um circuito fechado, constituído por um fio de resistência desprezável e uma lâmpada, que atravessa a fronteira de uma região magnética.

**Onde ocorre a indução?** Durante a entrada parcial da espira, porque a área atravessada pelo campo magnético aumenta. Não é necessário que o próprio campo varie com o tempo.

**O que procuramos?** A velocidade $v$ que permite obter a tensão necessária de 3 V na lâmpada.

> **Atenção:** a resistência desprezável refere-se ao fio da espira, e não à lâmpada. Não foi fornecida a resistência elétrica da lâmpada.

---

## 2. Fundamentação exclusivamente a partir do enunciado

### 2.1. Enunciado

> Qual a velocidade com que a espira quadrada (de resistência desprezável) de lado igual a 25,0 cm tem de se mover, para que a lâmpada de 3 V acenda? O campo magnético tem uma intensidade de 1,2 T e é perpendicular ao plano da espira.

Resposta fornecida: $v=10\ \mathrm{m/s}$.

### 2.2. Identificação literal dos dados e escolha da matéria

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «espira quadrada» | Uma única espira; $N=1$ por identificação geométrica. | A área imersa é retangular durante a entrada. O comprimento ativo corresponde ao lado do quadrado. |
| «de resistência desprezável» | ✅ (2) $R_{\mathrm{fio}}\approx0\ \Omega$; não é a resistência da lâmpada. | A queda de tensão no fio pode ser desprezada; a tensão induzida fica disponível na lâmpada. |
| «de lado igual a 25,0 cm» | ✅ (1) $l=25,0\ \mathrm{cm}$. | Fornece o comprimento do lado condutor perpendicular à velocidade, necessário na expressão da f.e.m. de movimento. |
| «tem de se mover» | A espira tem velocidade $v$; a figura mostra que entra no campo, para a direita. | A área atravessada pelo campo muda; existe indução e é aplicável a expressão $\varepsilon_{\mathrm{induzida}}=vBl$, nas condições da figura. |
| «lâmpada de 3 V acenda» | ✅ (3) $V_L=3\ \mathrm V$, tensão nominal da lâmpada. | Adotamos 3 V como tensão de funcionamento pretendida. É necessário relacioná-la com a f.e.m. induzida. |
| «intensidade de 1,2 T» | ✅ (4) $B=1,2\ \mathrm T$. | Fornece a intensidade do campo magnético que intervém na indução. |
| «perpendicular ao plano da espira» | ✅ (5) Campo perpendicular ao plano; na figura, as cruzes indicam que entra na folha. | O campo é paralelo ou antiparalelo à normal da área; com a normal escolhida para dentro, $\theta=0^\circ$. A velocidade representada está no plano, logo é perpendicular ao campo. |
| Figura: espira parcialmente dentro da região com cruzes; seta $v$ para a direita | ✅ (6) Geometria e sentido conhecidos, sem valor numérico para $v$. | Existe um único lado transversal dentro do campo e o fluxo aumenta em módulo durante a entrada. Não se trata de translação de uma espira totalmente imersa num campo uniforme. |
| «Qual a velocidade» | 🟧 [3] $v=?$ | Incógnita final, em m/s, obtida por isolamento algébrico da f.e.m. de movimento. |

### 2.3. Conceitos novos — confirmação nas sebentas

**Fluxo magnético:** representa a passagem do campo magnético através da superfície escolhida. A sua unidade SI é o weber (Wb). Na sebenta `aula_6_7.pdf`, página 6 do PDF, diapositivo 24, o fluxo é apresentado como produto escalar do campo pelo vetor área (ou pela sua integração sobre a superfície).

**Lei de Faraday:** a variação temporal do fluxo magnético gera uma força eletromotriz induzida (f.e.m.). Ver `aula_6_7.pdf`, página 6, diapositivo 25. A f.e.m. mede energia transferida por unidade de carga e é expressa em volts; apesar do nome, não é uma força medida em newtons.

**Exemplo particularmente relevante:** `aula_6_7.pdf`, página 7, diapositivo 26. O professor considera um condutor móvel num campo perpendicular e mostra que a área varia em $dA=L v\,dt$. A aplicação de Faraday conduz a uma f.e.m. cujo módulo é $BLv$. A geometria do presente exercício é diferente (move-se a espira inteira), mas durante a entrada parcial a área dentro do campo varia da mesma forma.

**Lei de Lenz:** o efeito magnético da corrente induzida opõe-se à variação do fluxo que a origina. Ver `aula_6_7.pdf`, página 7, diapositivo 27.

**Lei das malhas e lei de Ohm:** `Aula 4_5.pdf`, página 3, diapositivo 10, e página 2, diapositivos 5–6, respetivamente. Servem para justificar que, desprezando a queda de tensão no fio, a tensão disponível fica aplicada à lâmpada.

---

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese / condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Campo uniforme, constante no tempo e desprezável fora da região indicada, com fronteira fixa e reta. | A figura distingue uma zona com cruzes e outra sem cruzes; fornece um único valor de $B$. | Para que apenas a área imersa varie e seja aplicável a fórmula de movimento do formulário. |
| (Y) | A espira é rígida e translada para a direita, sem rodar; o lado da frente está dentro do campo e o lado de trás ainda está fora. | Geometria da figura e seta de velocidade. | Para que o comprimento ativo seja precisamente $l$ e a área imersa aumente. |
| (Z) | A condição de funcionamento pretendida é uma tensão de 3 V nos terminais da lâmpada. | É a única especificação elétrica fornecida para a lâmpada. | Para estabelecer a tensão induzida necessária. Não significa que uma lâmpada real apenas comece a emitir luz exatamente aos 3 V. |
| (W) | Modelo de circuito ideal: queda de tensão no fio desprezável, autoindução e outros efeitos transitórios desprezados. | A resistência do fio é explicitamente desprezável; não são fornecidos dados de indutância. | Para igualar o módulo da f.e.m. à tensão da lâmpada. |
| (K) | Escolhe-se a normal da superfície para dentro da folha, no sentido de $\vec B$. | Convenção matemática, não um novo dado físico. | Para interpretar o sinal de Faraday e o sentido da corrente, caso se pretenda verificá-lo. |

**Dados indeterminados:** resistência da lâmpada, corrente efetiva, largura da região magnética, tempo durante o qual a lâmpada permanece acesa e eventuais perdas adicionais. Nenhum deles é necessário para a velocidade no modelo ideal solicitado. A velocidade obtida aplica-se à fase de entrada parcial, e não garante iluminação durante todo o movimento.

---

## 4. Fórmulas do formulário, símbolos e unidades

Todas as expressões físicas utilizadas nesta resolução constam do `Formulário.pdf`, página 1. As relações de conversão, geometria e isolamento algébrico são deduzidas separadamente.

### 4.1. Fórmula principal — f.e.m. induzida pelo movimento

**Original (Formulário.pdf, p. 1):**

$$
\varepsilon_{\mathrm{induzida}}=vBl
$$

Nesta expressão, os fatores são intensidades positivas: interpretamos o resultado como o **módulo** da f.e.m. O sinal depende da orientação escolhida para o circuito, como se confirma pela lei de Faraday.

**Justificação pelo enunciado:** ✅ (1), ✅ (4), ✅ (5) e ✅ (6) identificam o comprimento ativo, o campo perpendicular e a entrada parcial em movimento. Hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\varepsilon_{\mathrm{induzida}}$ | Força eletromotriz induzida (módulo na expressão acima) | V |
| $v$ | Intensidade da velocidade da espira | m/s |
| $B$ | Intensidade do campo magnético | T |
| $l$ | Comprimento do lado condutor transversal ativo | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\lvert\varepsilon_{\mathrm{induzida}}\rvert$ | V | V | 🟧 [2] A calcular a partir da condição de funcionamento |
| $v$ | m/s | m/s | 🟧 [3] A calcular |
| $B$ | T | T | $1,2$ ✅ (4) |
| $l$ | m | m | $25,0\ \mathrm{cm}$ ✅ (1); conversão [1] a calcular |

### 4.2. Lei das malhas — ligação entre a f.e.m. e a tensão da lâmpada

**Original (Formulário.pdf, p. 1):**

$$
\sum_i V_i=0
$$

**Justificação:** ✅ (2), ✅ (3) e figura ✅ (6). Existe uma malha fechada com uma f.e.m. e uma lâmpada. Hipóteses (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de tensão em cada elemento da malha | V |
| $i$ | Índice dos elementos da malha | Adimensional |
| $\sum_i V_i$ | Soma algébrica das variações de tensão | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\varepsilon$ | V | V | 🟧 [2] A calcular, f.e.m. em módulo |
| $V_L$ | V | V | $3$ ✅ (3), condição (Z) |
| $V_{\mathrm{fio}}$ | V | V | Aproximadamente zero, a justificar pela lei de Ohm |
| $\sum_i V_i$ | V | V | $0$ (lei das malhas) |
| $i$ | — | — | Índice, não corrente nesta expressão |

### 4.3. Lei de Ohm — queda de tensão no fio

**Original (Formulário.pdf, p. 1):**

$$
V=RI
$$

**Justificação:** ✅ (2) fornece uma resistência desprezável. Hipótese (W): corrente finita e queda de tensão desprezável no fio. Não aplicamos esta fórmula para determinar uma corrente numérica na lâmpada, pois a sua resistência é desconhecida.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Tensão nos terminais de um elemento resistivo | V |
| $R$ | Resistência elétrica | $\Omega$ |
| $I$ | Intensidade da corrente elétrica | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_{\mathrm{fio}}$ | V | V | Aproximadamente zero, a justificar no passo [2] |
| $R_{\mathrm{fio}}$ | $\Omega$ | $\Omega$ | $\approx0$ ✅ (2) |
| $I$ | A | A | Indeterminado, finito; não é necessário conhecer o valor |

### 4.4. Fórmulas de verificação — fluxo e lei de Faraday

**Originais (Formulário.pdf, p. 1):**

$$
\Phi_m=\int\vec B\cdot d\vec A
$$

$$
\Phi_m=NBA\cos\theta
$$

$$
\varepsilon_{\mathrm{induzida}}=-\frac{d\Phi}{dt}
$$

Usaremos $\Phi=\Phi_m$ para a grandeza que aparece na lei de Faraday. A primeira expressão permite compreender que a parte da superfície fora do campo não contribui para o fluxo. A segunda é a forma simplificada para campo uniforme sobre a área considerada. Aqui $A$ representa apenas a área imersa, uma vez que o campo exterior é desprezável (X).

**Justificação:** ✅ (1), ✅ (4), ✅ (5), ✅ (6); hipóteses (X), (Y), (K). A normal da superfície, e não o plano da espira, é a referência do ângulo $\theta$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\Phi_m$, $\Phi$ | Fluxo magnético (uma única espira neste exercício) | Wb |
| $\vec B$, $B$ | Campo magnético e respetivo módulo | T |
| $d\vec A$ | Elemento vetorial de área, normal à superfície | $\mathrm{m^2}$ |
| $N$ | Número de espiras | Adimensional |
| $A$ | Área imersa no campo | $\mathrm{m^2}$ |
| $\theta$ | Ângulo entre o campo e a normal | rad |
| $\varepsilon_{\mathrm{induzida}}$ | F.e.m. induzida algébrica | V |
| $t$ | Tempo | s |
| $d\Phi/dt$ | Taxa de variação do fluxo magnético | Wb/s = V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\Phi_m$, $\Phi$ | Wb | Wb | Variável no tempo; não é pedido um valor numérico |
| $\vec B$, $B$ | T | T | $B=1,2$ ✅ (4); entra na folha ✅ (5)–(6) |
| $d\vec A$ | $\mathrm{m^2}$ | $\mathrm{m^2}$ | Elemento normal; escolha (K) |
| $N$ | — | — | $1$, uma espira quadrada |
| $A$ | $\mathrm{m^2}$ | $\mathrm{m^2}$ | Variável, área imersa; sem valor inicial fornecido |
| $\theta$ | rad | graus | $0^\circ$, ✅ (5) e (K) |
| $t$ | s | s | Variável independente, sem instante numérico necessário |
| $d\Phi/dt$ | Wb/s | Wb/s | Deduzir simbolicamente na verificação |
| $\varepsilon_{\mathrm{induzida}}$ | V | V | 🟧 [2] A calcular; sinal depende da orientação |

### 4.5. Velocidade na direção do movimento — relação de verificação

**Original (Formulário.pdf, p. 1):**

$$
v=\frac{dx}{dt}
$$

**Justificação:** ✅ (6), movimento horizontal de entrada, hipóteses (X), (Y). Usaremos $x$ como comprimento horizontal da área já imersa, medido a partir da fronteira fixa. Durante a entrada parcial, o crescimento de $x$ corresponde ao deslocamento da espira.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $v$ | Velocidade horizontal | m/s |
| $x$ | Posição / comprimento horizontal imerso | m |
| $t$ | Tempo | s |
| $dx/dt$ | Derivada da posição em relação ao tempo | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $v$ | m/s | m/s | 🟧 [3] A calcular |
| $x$ | m | m | Variável entre $0$ e $l$ durante a entrada; valor não fornecido |
| $t$ | s | s | Variável independente |
| $dx/dt$ | m/s | m/s | Igual a $v$, a confirmar pela relação original |

---

## 5. Organização por objeto, região e incógnita

### 5.1. Espira quadrada

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Número de espiras | $N$ | Uma espira | Identificação geométrica | 1 |
| Lado | $l$ | $25,0\ \mathrm{cm}$ ✅ (1) | Converter cm em m | 🟧 [1] A calcular |
| Resistência do fio | $R_{\mathrm{fio}}$ | Desprezável ✅ (2) | Modelo ideal | $\approx0\ \Omega$ |
| Velocidade | $v$ | Pedida | Isolar da f.e.m. de movimento | 🟧 [3] A calcular |

### 5.2. Lâmpada

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Tensão de funcionamento pretendida | $V_L$ | 3 V ✅ (3) | Nenhuma | $3\ \mathrm V$ |
| Resistência | $R_L$ | Não fornecida | Não é necessária | Indeterminada |
| Corrente | $I$ | Não fornecida | Não é pedida | Indeterminada |

### 5.3. Região de campo magnético

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Intensidade do campo | $B$ | $1,2\ \mathrm T$ ✅ (4) | Nenhuma | $1,2\ \mathrm T$ |
| Orientação | $\vec B$ | Perpendicular ao plano ✅ (5) | Ler as cruzes da figura ✅ (6) | Entra na folha |
| Área imersa | $A$ | Entrada parcial ✅ (6) | Geometria: lado × comprimento imerso | Variável, sem valor numérico |

### 5.4. Circuito completo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| F.e.m. necessária | $\lvert\varepsilon\rvert$ | Tensão de 3 V e fio ideal ✅ (2)–(3) | Lei de Ohm e lei das malhas | 🟧 [2] A calcular |
| Velocidade necessária | $v$ | Resultado pretendido | F.e.m. de movimento | 🟧 [3] A calcular |

**Ordem de cálculo:** 🟧 [1] comprimento em SI → 🟧 [2] f.e.m. necessária → 🟧 [3] velocidade (resposta final).

---

## 6. Resolução passo a passo

### 🟧 [1] Converter o lado da espira para metros

**Objetivo:** obter o comprimento ativo $l$ em unidades SI para aplicar a fórmula principal.

**Relação de conversão (não é uma fórmula física):**

$$
1\ \mathrm{cm}=10^{-2}\ \mathrm m
$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $l$ (original) | m | cm | $25,0\ \mathrm{cm}$ ✅ (1) |
| $l$ (convertido) | m | m | 🟧 [1] A calcular |

**Substituição:**

$$
l=25,0\ \mathrm{cm}\times\frac{10^{-2}\ \mathrm m}{1\ \mathrm{cm}}
$$

**Cálculo:**

$$
l=25,0\times10^{-2}\ \mathrm m=0,250\ \mathrm m
$$

**Resultado [1]:**

$$
\boxed{l=0,250\ \mathrm m}
$$

**Ligação ao próximo passo:** já temos o comprimento ativo, mas ainda precisamos de justificar qual é a f.e.m. induzida necessária para obter 3 V na lâmpada.

### 🟧 [2] Determinar a f.e.m. necessária

**Objetivo:** relacionar a f.e.m. induzida com a tensão de funcionamento da lâmpada. A indicação de 3 V é uma tensão nos terminais da lâmpada, não uma f.e.m. dada diretamente.

**Fórmulas originais (Formulário.pdf, p. 1):**

$$
V=RI
$$

$$
\sum_i V_i=0
$$

**Justificação:** ✅ (2), ✅ (3), hipóteses (Z) e (W).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_{\mathrm{fio}}$ | $\Omega$ | $\Omega$ | Aproximadamente 0 ✅ (2) |
| $I$ | A | A | Desconhecida, finita; não é necessária numericamente |
| $V_{\mathrm{fio}}$ | V | V | A determinar pela lei de Ohm |
| $V_L$ | V | V | $3$ ✅ (3), condição (Z) |
| $\lvert\varepsilon_{\mathrm{induzida}}\rvert$ | V | V | 🟧 [2] A calcular |
| $\sum_i V_i$ | V | V | $0$, lei das malhas |
| $i$ | — | — | Índice dos elementos da malha |

**Substituição e cálculos:** pela lei de Ohm aplicada apenas à resistência do fio,

$$
V_{\mathrm{fio}}=R_{\mathrm{fio}}I\approx (0\ \Omega)I=0\ \mathrm V
$$

A corrente não é necessariamente zero. É a resistência do fio que é desprezável. Escolhendo o percurso da malha no sentido da corrente convencional (a determinar apenas se necessário), a f.e.m. é uma subida de tensão e as restantes são quedas:

$$
\lvert\varepsilon_{\mathrm{induzida}}\rvert-V_L-V_{\mathrm{fio}}=0
$$

Isolando a incógnita:

$$
\lvert\varepsilon_{\mathrm{induzida}}\rvert=V_L+V_{\mathrm{fio}}
$$

$$
\lvert\varepsilon_{\mathrm{induzida}}\rvert\approx3\ \mathrm V+0\ \mathrm V=3\ \mathrm V
$$

**Resultado [2], no modelo ideal:**

$$
\boxed{\lvert\varepsilon_{\mathrm{induzida}}\rvert=3\ \mathrm V}
$$

**Ligação ao próximo passo:** agora conhecemos a f.e.m., o comprimento ativo e o campo. Resta isolar a velocidade na fórmula do formulário.

### 🟧 [3] Calcular a velocidade necessária

**Objetivo:** calcular a intensidade da velocidade que produz a f.e.m. necessária de 3 V enquanto a espira entra no campo.

**Fórmula original (Formulário.pdf, p. 1):**

$$
\varepsilon_{\mathrm{induzida}}=vBl
$$

Usamo-la em módulo, $\lvert\varepsilon_{\mathrm{induzida}}\rvert=vBl$. A figura garante que o lado ativo é perpendicular à velocidade e que ambos pertencem ao plano da espira, perpendicular a $\vec B$. Aplicam-se ✅ (1), ✅ (4), ✅ (5), ✅ (6), (X), (Y).

**Isolamento algébrico:** dividimos ambos os membros por $Bl$, que é diferente de zero:

$$
\frac{\lvert\varepsilon_{\mathrm{induzida}}\rvert}{Bl}=\frac{vBl}{Bl}
$$

$$
\boxed{v=\frac{\lvert\varepsilon_{\mathrm{induzida}}\rvert}{Bl}}
$$

Esta expressão não é uma fórmula física nova: foi deduzida da fórmula original do formulário.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $v$ | m/s | m/s | 🟧 [3] A calcular |
| $\lvert\varepsilon_{\mathrm{induzida}}\rvert$ | V | V | $3$ 🟧 [2] |
| $B$ | T | T | $1,2$ ✅ (4) |
| $l$ | m | m | $0,250$ 🟧 [1] |

**Substituição:**

$$
v=\frac{3\ \mathrm V}{(1,2\ \mathrm T)(0,250\ \mathrm m)}
$$

**Cálculos:**

$$
v=\frac{3}{1,2\times0,250}\frac{\mathrm V}{\mathrm T\cdot\mathrm m}
$$

$$
v=\frac{3}{0,300}\frac{\mathrm V}{\mathrm T\cdot\mathrm m}
$$

Como $1\ \mathrm T=1\ \mathrm{Wb/m^2}$ e $1\ \mathrm V=1\ \mathrm{Wb/s}$ (relações de unidades obtidas das expressões do fluxo e de Faraday), temos:

$$
\frac{\mathrm V}{\mathrm T\cdot\mathrm m}
=\frac{\mathrm{Wb/s}}{(\mathrm{Wb/m^2})\mathrm m}
=\mathrm{m/s}
$$

Logo:

$$
v=10\ \mathrm{m/s}
$$

### Resposta final do exercício — 🟧 [3]

$$
\boxed{v=10\ \mathrm{m/s}}
$$

**Direção e sentido:** horizontal, para a direita, de acordo com a figura. A velocidade tem esta intensidade durante a entrada parcial no campo para produzir a tensão nominal da lâmpada no modelo ideal.

**Comparação com o professor:** coincide com a resposta indicada no enunciado: $v=10\ \mathrm{m/s}$.

---

## 7. Verificação e interpretação física

### 7.1. Substituição inversa na fórmula principal

**Fórmula original (Formulário.pdf, p. 1):**

$$
\varepsilon_{\mathrm{induzida}}=vBl
$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $\lvert\varepsilon_{\mathrm{induzida}}\rvert$ | V | A confirmar [2] |
| $v$ | m/s | $10$ 🟧 [3] |
| $B$ | T | $1,2$ ✅ (4) |
| $l$ | m | $0,250$ 🟧 [1] |

$$
\lvert\varepsilon_{\mathrm{induzida}}\rvert=(10\ \mathrm{m/s})(1,2\ \mathrm T)(0,250\ \mathrm m)=3\ \mathrm V
$$

O valor coincide com [2] e com a condição de funcionamento da lâmpada ✅ (3).

### 7.2. Verificação pela lei de Faraday — de onde vem a fórmula $vBl$?

Esta secção serve para compreender a física, não para introduzir outra fórmula a memorizar. A demonstração segue a estratégia do diapositivo 26 das aulas 6 e 7, adaptada à área imersa da espira.

**Fórmulas originais (Formulário.pdf, p. 1):**

$$
\Phi_m=NBA\cos\theta
$$

$$
\varepsilon_{\mathrm{induzida}}=-\frac{d\Phi}{dt}
$$

$$
v=\frac{dx}{dt}
$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $N$ | — | 1, uma espira |
| $B$ | T | $1,2$ ✅ (4), constante por (X) |
| $A$ | $\mathrm{m^2}$ | Área imersa, a expressar geometricamente |
| $\theta$ | rad | $0\ \mathrm{rad}$, ✅ (5) e escolha (K) |
| $l$ | m | $0,250$ 🟧 [1] |
| $x$ | m | Comprimento horizontal imerso, variável |
| $t$ | s | Tempo, variável |
| $\Phi$, $\Phi_m$ | Wb | Expressão variável a deduzir |
| $d\Phi/dt$ | Wb/s | Taxa a deduzir |
| $dx/dt$, $v$ | m/s | $10$ 🟧 [3], movimento para a direita |
| $\varepsilon_{\mathrm{induzida}}$ | V | Sinal e módulo a confirmar [2] |

**Geometria:** durante a entrada parcial, a área imersa é um retângulo de lados $l$ e $x(t)$. Logo, por geometria, $A(t)=l\,x(t)$.

**Substituição no fluxo:** com $N=1$ e $\cos0^\circ=1$,

$$
\Phi_m(t)=1\times B\times l\,x(t)\times1=Bl\,x(t)
$$

**Aplicação de Faraday:** como $B$ e $l$ são constantes (X), (Y), podemos retirá-los da derivada:

$$
\varepsilon_{\mathrm{induzida}}=-\frac{d(Bl\,x(t))}{dt}=-Bl\frac{dx}{dt}
$$

Usando a fórmula original da velocidade:

$$
\varepsilon_{\mathrm{induzida}}=-Blv
$$

**Cálculo de confirmação:**

$$
\varepsilon_{\mathrm{induzida}}=-(1,2\ \mathrm T)(0,250\ \mathrm m)(10\ \mathrm{m/s})=-3\ \mathrm V
$$

$$
\boxed{\lvert\varepsilon_{\mathrm{induzida}}\rvert=3\ \mathrm V}
$$

A dedução confirma a expressão principal em módulo. O sinal negativo resulta da orientação escolhida (K): indica que a f.e.m. tem sentido contrário ao sentido positivo de circulação associado à normal para dentro da folha. Não significa que a intensidade da tensão ou a velocidade sejam negativas.

### 7.3. Sentido da corrente — verificação pela lei de Lenz

A figura mostra a espira a entrar num campo para dentro da folha. O fluxo para dentro aumenta. Pela lei de Lenz (sebenta `aula_6_7.pdf`, p. 7, diapositivo 27), o campo criado pela corrente induzida deve contrariar esse aumento, apontando para fora da folha. Pela regra da mão direita, a corrente convencional tem **sentido anti-horário**, vista de frente. No lado direito da espira sobe, no lado superior desloca-se para a esquerda e no inferior para a direita. Esta orientação é uma conclusão física, não um dado inicial.

Não se calcula a intensidade da corrente porque a resistência da lâmpada não foi indicada.

### 7.4. Quando a espira deixa de estar parcialmente imersa

| Situação | Comportamento do fluxo | Consequência no modelo ideal |
|---|---|---|
| Totalmente fora do campo | Nulo e constante | F.e.m. nula |
| A entrar | Área imersa aumenta | F.e.m. de movimento; lâmpada recebe 3 V à velocidade calculada |
| Totalmente dentro de um campo uniforme | Área imersa constante | F.e.m. total nula, mesmo com a espira em movimento |
| A sair da região, se existir uma segunda fronteira | Área imersa diminui | F.e.m. de sentido contrário; mesmo módulo se as condições geométricas e velocidade forem iguais |

A expressão $vBl$ não deve ser aplicada indiscriminadamente a uma espira totalmente mergulhada num campo uniforme: os efeitos dos dois lados transversais cancelam-se. É a alteração do fluxo magnético total que permite a indução.

### 7.5. Coerência física e conservação de energia

A velocidade é positiva porque estamos a calcular uma intensidade. O sentido vem da seta do enunciado. Um campo mais intenso ou um lado ativo maior permitem obter a mesma tensão a menor velocidade, o que é coerente com a expressão do formulário.

A energia elétrica fornecida à lâmpada resulta do trabalho mecânico necessário para manter a espira em movimento contra o efeito magnético da corrente induzida. Não se cria energia a partir do nada. Sem informação sobre a corrente ou a resistência da lâmpada, não é possível determinar essa potência numericamente.

---

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| **Matéria?** | Indução eletromagnética, f.e.m. de movimento, lei de Faraday e lei de Lenz. Identificadas pelas expressões «tem de se mover» e «campo magnético [...] perpendicular ao plano da espira», juntamente com a figura de entrada parcial. |
| **Fórmula principal?** | $\varepsilon_{\mathrm{induzida}}=vBl$ (Formulário, p. 1), em módulo, porque o lado ativo atravessa o campo perpendicular e altera o fluxo. |
| **Fórmulas auxiliares?** | $V=RI$ e $\sum_i V_i=0$ para justificar a tensão na lâmpada; fluxo magnético, Faraday e $v=dx/dt$ para verificação. Todas na p. 1 do formulário. |
| **Hipóteses?** | (X) campo uniforme e fronteira fixa; (Y) entrada parcial e movimento sem rotação; (Z) tensão pretendida de 3 V; (W) fio ideal e efeitos transitórios desprezáveis; (K) orientação da normal. |
| **Resposta?** | 🟧 [3] $v=10\ \mathrm{m/s}$, para a direita durante a entrada parcial. Coincide com o professor. |
| **O que memorizar?** | Converter comprimentos em metros; distinguir campo de fluxo; identificar o lado ativo; igualar f.e.m. e tensão na carga apenas quando as restantes quedas forem desprezáveis; verificar se a área imersa está realmente a variar. |

### Referências consultadas

- `Formulário.pdf`, p. 1 — f.e.m. de movimento, fluxo magnético, Faraday, lei das malhas, lei de Ohm e velocidade.
- `aula_6_7.pdf`, p. 6 (diapositivos 24 e 25) e p. 7 (diapositivos 26 e 27) — fluxo, Faraday, exemplo de indução por movimento e Lenz. Para a regra da mão direita aplicada ao campo de uma corrente, p. 4, diapositivo 16.
- `Aula 4_5.pdf`, p. 2 (diapositivos 5 e 6) e p. 3 (diapositivo 10) — lei de Ohm e lei das malhas.

As páginas indicadas são as páginas físicas dos PDFs, contadas a partir de 1; os números de diapositivos são os impressos nas sebentas.

## 9. Visualização no VS Code

Manter este Markdown e `Esquema_Exercicio_07.png` na mesma pasta (como se encontram no ZIP). Abrir o Markdown e pressionar `Ctrl + Shift + V` para pré-visualizar. As equações utilizam delimitadores LaTeX `$...$` e `$$...$$`. O PNG foi criado em RGB e verificado; a pré-visualização na instalação do utilizador não foi testada diretamente.
