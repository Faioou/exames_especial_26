![alt text](image-23.png)
![alt text](image-22.png)

**Física Aplicada — Temática 3: campo magnético e lei de Biot-Savart aplicada ao solenoide.**

## 1. Esboço visual: o que tenho, onde e o que procuro?

A figura representa um corte longitudinal simplificado do solenoide de um equipamento de ressonância magnética (MRI) e um pormenor ampliado do enrolamento. Não está à escala: as voltas desenhadas não correspondem ao seu número real.

O fio supercondutor está enrolado em torno de uma abertura cilíndrica. No interior pretende-se produzir um campo magnético de intensidade $B=1,5\ \mathrm{T}$. O hélio líquido serve para arrefecer o fio. O desenho não pretende reproduzir a disposição real do sistema criogénico.

No modelo do solenoide, o campo no interior é aproximadamente axial, ou seja, paralelo ao eixo longitudinal. O enunciado não indica o sentido da corrente nem a polaridade do campo; por isso, não se atribuiu um sentido arbitrário às linhas azuis.

O pormenor ampliado ilustra a hipótese (X): uma única camada de espiras contíguas, com isolamento desprezável. Distinguem-se o diâmetro do solenoide $D$ e a espessura do fio $d_{\mathrm{fio}}$. São dimensões muito diferentes e não podem ser trocadas.

A única incógnita pedida é a intensidade da corrente $I$ [4]. As incógnitas [1] a [3] são etapas intermédias que permitem chegar à resposta.

## 2. Fundamentação exclusivamente a partir do enunciado

### 2.1. Enunciado

> Os solenóides são utilizados para produzir campos magnéticos intensos em equipamentos de diagnóstico médico conhecidos com MRI (“Magnetic Resonance Imaging”). Nestes equipamentos conseguem-se imagens do interior do corpo humano sem a utilização de raios X. O solenóide do MRI utiliza um fio supercondutor arrefecido com hélio líquido para obter uma elevada corrente e assim um elevado campo magnético. Se o solenóide tiver 2,4 m de comprimento e 95 cm de diâmetro e se a espessura do fio for de 2,0 mm (a espessura do revestimento do isolador é desprezável), qual a corrente necessária para produzir um campo magnético de 1,5 T no interior do solenóide?

Resposta fornecida pelo professor: $i=2,4\ \mathrm{kA}$.

### 2.2. Interpretar literalmente o enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Os solenóides são utilizados para produzir campos magnéticos intensos» | Identifica uma bobina cilíndrica com várias voltas condutoras. | A geometria é a de um solenoide, e não a de um fio reto ou de uma única espira. |
| «um fio supercondutor arrefecido com hélio líquido para obter uma elevada corrente» | Identifica o material e o método de arrefecimento. | A corrente elétrica produz o campo magnético; não se pede a tensão, resistência ou potência dissipada. Não é necessário aplicar a lei de Ohm. |
| «2,4 m de comprimento» | ✅ (1) Comprimento axial $L=2,4\ \mathrm{m}$. | Permite relacionar o número de espiras com a densidade linear de espiras $n=N/L$. |
| «95 cm de diâmetro» | ✅ (2) Diâmetro do solenoide $D=95\ \mathrm{cm}$. | Caracteriza a geometria cilíndrica e permite avaliar a aproximação de solenoide longo; não entra diretamente na fórmula ideal do campo interior. |
| «a espessura do fio for de 2,0 mm» | ✅ (3) $d_{\mathrm{fio}}=2,0\ \mathrm{mm}$. | Com (X), cada volta ocupa aproximadamente essa largura axial, permitindo determinar o número de voltas. |
| «a espessura do revestimento do isolador é desprezável» | ✅ (4) Espessura do isolamento desprezável perante $d_{\mathrm{fio}}$. | Com espiras contíguas e uma camada (X), o passo axial pode ser aproximado pela espessura do próprio fio. |
| «qual a corrente necessária» | 🟧 [4] Intensidade $I=?$ em ampere. | Isolar $I$ na relação entre campo, densidade de espiras e corrente. |
| «produzir um campo magnético de 1,5 T no interior do solenóide» | ✅ (5) Campo interior pretendido $B=1,5\ \mathrm{T}$. | Justifica a fórmula do campo interior do solenoide, $B=\mu_0 n I$, no modelo ideal (Y), (Z). |

### 2.3. Conceitos novos confirmados nas sebentas

- **Espira:** uma volta do fio condutor. Uma bobina é constituída por várias espiras.
- **Solenoide:** enrolamento de várias espiras dispostas aproximadamente sobre uma superfície cilíndrica. O diapositivo 19 de `aula_6_7.pdf` (página 5 do PDF) mostra as linhas de campo e a relação $B_{\mathrm{solenoide}}=\mu_0(N/\ell)I=\mu_0 n I$.
- **Número de espiras $N$:** quantidade total de voltas. Não tem unidade física; podemos dizer “espiras” para indicar o que estamos a contar.
- **Densidade linear de espiras $n$:** número de espiras por unidade de comprimento axial, em $\mathrm{m^{-1}}$. Não é o número total $N$. A relação $n=N/L$ está explicitada pela igualdade acima no diapositivo 19 (aqui $L=\ell$).
- **Campo magnético $\vec B$:** grandeza vetorial. A sua unidade SI é o tesla (T), conforme `aula_6_7.pdf`, p. 2, diapositivo 6. Neste exercício pede-se apenas a intensidade da corrente que produz um dado módulo do campo.
- **Permeabilidade magnética do vácuo $\mu_0$:** constante que aparece na expressão do campo magnético da sebenta e do formulário. A sua unidade é apresentada no diapositivo 13, p. 3 da mesma sebenta, e na página 2 do formulário.

### 2.4. Constante fornecida pelo formulário

| Referência | Constante | Símbolo | Valor e origem |
|---|---|---|---|
| (C1) | Permeabilidade magnética do vácuo | $\mu_0$ | $4\pi\times10^{-7}\ \mathrm{N/A^2}$ — `Formulário.pdf`, p. 2, «Constantes Físicas» |

A constante não é um dado direto do enunciado; é um valor de referência retirado do formulário. A sua utilização depende da hipótese (Z).

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Enrolamento regular de uma única camada, com espiras encostadas e passo axial igual à espessura do fio. | São fornecidos o comprimento axial, a espessura do fio e a indicação de que o isolador tem espessura desprezável. | Determinar $N$ a partir da geometria e, consequentemente, $n$. |
| (Y) | Aproximação de solenoide longo, campo interior aproximadamente uniforme, sem correções de extremidade, no modelo da sebenta. | O enunciado pede o campo no interior sem indicar a posição exata; o formulário fornece uma expressão ideal para solenoides. | Aplicar diretamente $B=\mu_0 nI$. |
| (Z) | Região interior não ferromagnética, com permeabilidade aproximadamente igual à do vácuo. | Não é indicado qualquer núcleo ferromagnético; o formulário fornece $\mu_0$. | Usar a constante (C1) na expressão do campo. |
| (W) | Corrente mantida no valor de funcionamento; desprezam-se transitórios e contribuições de outros enrolamentos ou campos externos. | Pretende-se produzir um determinado campo, sem dados temporais ou de outras fontes. | Interpretar a expressão do campo como relação entre corrente e campo produzido pelo solenoide. |

**Limitações importantes:** o enunciado não afirma explicitamente que existe uma única camada nem que as voltas estão encostadas. A espessura desprezável do isolador, por si só, não garante essas condições. Sem conhecer o enrolamento efetivo, o número de espiras e a corrente não são unicamente determinados. A hipótese (X) é a interpretação didática que permite resolver o exercício.

O solenoide tem comprimento aproximadamente 2,5 vezes o diâmetro (comparando 2,4 m com 0,95 m). Não é rigorosamente infinito. O resultado é, portanto, uma aproximação de acordo com o modelo do formulário, não uma previsão exata para todas as posições de um MRI real. O diâmetro seria relevante num cálculo que considerasse a geometria finita. Não se introduz aqui uma fórmula física adicional fora do formulário.

Também não se conhece o material supercondutor específico, a temperatura do hélio nem a corrente crítica do fio. A viabilidade de engenharia não pode ser comprovada apenas com os dados deste exercício. O facto de o fio ser supercondutor não é o que determina $n$; ajuda a explicar o interesse de utilizar correntes elevadas com reduzidas perdas resistivas.

## 4. Fórmulas do formulário, símbolos e SI

### 4.1. Campo magnético no interior de um solenoide

**Expressão original do `Formulário.pdf`, p. 1:**

$$
\boxed{B=\mu_0 n I\quad(\text{solenoide})}
$$

**Fundamentação:** o enunciado identifica um solenoide, pede a corrente que produz o campo magnético interior ✅ (5) e fornece dados geométricos ✅ (1), (3), (4) que permitem calcular $n$, mediante (X). Esta combinação de condições justifica a fórmula, e não apenas o facto de o equipamento ser um MRI.

**Hipóteses:** (Y), (Z), (W); o cálculo de $n$ a partir dos dados requer também (X).

**Confirmação na sebenta:** `aula_6_7.pdf`, p. 5, diapositivo 19 — «Lei de Biot-Savart para um solenoide»; a fórmula aparece junto dos desenhos das linhas de campo do solenoide.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $B$ | Intensidade do campo magnético interior | T |
| $\mu_0$ | Permeabilidade magnética do vácuo | N/A² (equivalente a T·m/A) |
| $n$ | Densidade linear de espiras | m⁻¹ |
| $I$ | Intensidade da corrente que percorre o fio (a mesma em cada volta de um enrolamento único) | A |

Tabela de aplicação, antes de calcular:

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $B$ | T | T | $1,5$ — ✅ (5) |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$ — (C1), (Z) |
| $n$ | m⁻¹ | m⁻¹ | 🟧 [3] A calcular |
| $I$ | A | A (kA só no resultado) | 🟧 [4] A calcular |

## 5. Relações matemáticas, unidades e incógnitas

Não se acrescentam leis físicas ao formulário. Usam-se apenas conversões SI, a definição de densidade linear apresentada na sebenta e a geometria do enrolamento sob (X).

### 5.1. Conversão da espessura do fio

$$
1\ \mathrm{mm}=10^{-3}\ \mathrm{m}
$$

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $d_{\mathrm{fio}}$ | Espessura do fio | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $d_{\mathrm{fio}}$ | m | mm (original), m (cálculo) | $2,0\ \mathrm{mm}$ ✅ (3); [1] a converter |

Fonte da conversão: `1_aula inicial.pdf`, p. 10, diapositivo 19 — prefixos das unidades (mili = $10^{-3}$, quilo = $10^3$).

### 5.2. Número de espiras — relação geométrica

O passo axial $p$ é a distância ao longo do eixo entre voltas consecutivas. Se uma única camada ocupar todo o comprimento e as voltas estiverem juntas, a largura de cada volta é aproximadamente o passo $p$.

Sob (X) e ✅ (4):

$$
p\simeq d_{\mathrm{fio}}\,,\qquad L\simeq Np
$$

Logo:

$$
N\simeq\frac{L}{p}=\frac{L}{d_{\mathrm{fio}}}
$$

A igualdade com $d_{\mathrm{fio}}$ é entendida dentro do modelo geométrico. A divisão conta as larguras de fio que cabem no comprimento axial; não calcula o comprimento total do fio nem a área da sua secção transversal.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $L$ | Comprimento axial do solenoide | m |
| $p$ | Passo axial do enrolamento | m |
| $d_{\mathrm{fio}}$ | Espessura do fio | m |
| $N$ | Número total de espiras | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $L$ | m | m | $2,4$ — ✅ (1) |
| $p$ | m | m | Igual à espessura convertida [1], sob (X) |
| $d_{\mathrm{fio}}$ | m | m | 🟧 [1] A calcular |
| $N$ | — | espiras (contagem) | 🟧 [2] A calcular |

### 5.3. Densidade linear de espiras — definição da sebenta

No diapositivo 19 de `aula_6_7.pdf`, p. 5, o professor escreve o campo como $\mu_0(N/\ell)I=\mu_0 n I$. Assim, identificamos diretamente:

$$
n=\frac{N}{L}
$$

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $n$ | Número de espiras por unidade de comprimento | m⁻¹ |
| $N$ | Número total de espiras | Adimensional |
| $L$ | Comprimento axial ($\ell$ na sebenta) | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n$ | m⁻¹ | m⁻¹ | 🟧 [3] A calcular |
| $N$ | — | espiras | 🟧 [2] A calcular |
| $L$ | m | m | $2,4$ — ✅ (1) |

## 6. Organização por objeto e região

### 6.1. Fio supercondutor

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura do fio | $d_{\mathrm{fio}}$ | $2,0\ \mathrm{mm}$ ✅ (3) | Multiplicar por $10^{-3}\ \mathrm{m/mm}$ | [1] A calcular |
| Espessura do isolamento | — | Desprezável ✅ (4) | Usar no modelo (X) | Desprezada |
| Corrente | $I$ | Incógnita [4] | Isolar na fórmula do campo | A calcular |

### 6.2. Enrolamento do solenoide

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Comprimento axial | $L$ | $2,4\ \mathrm{m}$ ✅ (1) | Nenhuma | $2,4\ \mathrm{m}$ |
| Diâmetro | $D$ | $95\ \mathrm{cm}$ ✅ (2) | Não necessário no cálculo principal | $95\ \mathrm{cm}$ (dado original) |
| Passo axial | $p$ | Espessura do fio, (X), ✅ (4) | Usar [1] | A determinar em [1] |
| Número de espiras | $N$ | Incógnita [2] | Dividir $L$ por $p$ | A calcular |
| Densidade linear | $n$ | Incógnita [3] | Dividir $N$ por $L$ | A calcular |

### 6.3. Região interior do solenoide

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campo magnético desejado | $B$ | $1,5\ \mathrm{T}$ ✅ (5) | Nenhuma | $1,5\ \mathrm{T}$ |
| Permeabilidade | $\mu_0$ | (C1), (Z) | Nenhuma | $4\pi\times10^{-7}\ \mathrm{N/A^2}$ |
| Orientação do campo | $\vec B$ | Geometria do solenoide, (Y) | Identificação axial | Sentido absoluto indeterminado |

**Ordem de cálculo:** 🟧 [1] espessura em metros → 🟧 [2] número total de espiras → 🟧 [3] espiras por metro → 🟧 [4] corrente necessária.

## 7. Resolução passo a passo — corrente necessária

### 🟧 [1] Converter a espessura do fio para metros

**Objetivo:** expressar a espessura do fio na mesma unidade em que se encontra o comprimento do solenoide. Assim poderemos dividir comprimentos coerentes.

**1. Relação de conversão:**

$$
1\ \mathrm{mm}=10^{-3}\ \mathrm{m}
$$

**2. Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $d_{\mathrm{fio}}$ original | $2,0$ | mm | ✅ (3) |
| Fator de conversão | $10^{-3}$ | m/mm | Prefixo mili, aula inicial, p. 10, diapositivo 19 |
| $d_{\mathrm{fio}}$ convertido | A calcular | m | [1] |

**3. Substituição:**

$$
d_{\mathrm{fio}}=2,0\ \mathrm{mm}\times\frac{10^{-3}\ \mathrm{m}}{1\ \mathrm{mm}}
$$

**4. Cálculo:** os mm cancelam-se:

$$
d_{\mathrm{fio}}=2,0\times10^{-3}\ \mathrm{m}
$$

**5. Resultado [1]:**

$$
\boxed{d_{\mathrm{fio}}=0,0020\ \mathrm{m}}
$$

No modelo (X), $p\simeq d_{\mathrm{fio}}=0,0020\ \mathrm{m}$. O passo é uma dimensão axial, não o comprimento de fio de uma volta completa.

**6. Próximo passo:** calcular quantas larguras de fio cabem no comprimento $L$.

### 🟧 [2] Determinar o número total de espiras

**Objetivo:** descobrir quantas voltas constituem o solenoide no modelo adotado.

**1. Relação geométrica (não é uma nova lei física):**

$$
L\simeq Np\quad\Longrightarrow\quad N\simeq\frac{L}{p}
$$

Com (X) e ✅ (4), $p=d_{\mathrm{fio}}$ no modelo. Logo:

$$
N=\frac{L}{d_{\mathrm{fio}}}
$$

**2. Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $N$ | A calcular | Adimensional | 🟧 [2] |
| $L$ | $2,4$ | m | ✅ (1) |
| $p=d_{\mathrm{fio}}$ | $2,0\times10^{-3}$ | m | [1], (X), ✅ (4) |

**3. Substituição:**

$$
N=\frac{2,4\ \mathrm{m}}{2,0\times10^{-3}\ \mathrm{m}}
$$

**4. Cálculos:**

$$
N=\frac{2,4}{2,0}\times10^3=1,2\times10^3
$$

Os metros cancelam-se; estamos a contar voltas, não a calcular um comprimento.

**5. Resultado [2]:**

$$
\boxed{N=1200\ \text{espiras}}
$$

Este é o número de espiras estimado sob (X), não um dado diretamente fornecido.

**6. Próximo passo:** a fórmula do formulário exige $n$, isto é, o número de espiras por metro, e não $N$.

### 🟧 [3] Determinar a densidade linear de espiras

**Objetivo:** determinar o valor de $n$ necessário à fórmula do campo magnético.

**1. Definição confirmada na sebenta:** `aula_6_7.pdf`, p. 5, diapositivo 19:

$$
B=\mu_0\frac{N}{L}I=\mu_0 nI\quad\Longrightarrow\quad n=\frac{N}{L}
$$

**2. Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $n$ | A calcular | m⁻¹ | 🟧 [3] |
| $N$ | $1200$ | Adimensional | [2], (X) |
| $L$ | $2,4$ | m | ✅ (1) |

**3. Substituição:**

$$
n=\frac{1200}{2,4\ \mathrm{m}}
$$

**4. Cálculo:**

$$
n=500\ \mathrm{m^{-1}}
$$

**5. Resultado [3]:**

$$
\boxed{n=500\ \mathrm{m^{-1}}}
$$

Significa que em cada metro de comprimento axial existem, no modelo, 500 voltas de fio.

**6. Próximo passo:** aplicar a expressão do campo magnético do solenoide para determinar $I$.

### 🟧 [4] Determinar a intensidade da corrente necessária

**Objetivo:** calcular a corrente que produz um campo interior de $1,5\ \mathrm{T}$, sob (X), (Y), (Z), (W).

**1. Fórmula original do `Formulário.pdf`, p. 1:**

$$
B=\mu_0 nI
$$

Pretendemos encontrar $I$. Dividimos ambos os membros por $\mu_0 n$, que é diferente de zero:

$$
\frac{B}{\mu_0 n}=\frac{\mu_0 nI}{\mu_0 n}
$$

Cancelando $\mu_0 n$ no segundo membro:

$$
\boxed{I=\frac{B}{\mu_0 n}}
$$

Esta expressão é apenas o isolamento algébrico da incógnita na fórmula original, não uma nova fórmula física.

**2. Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I$ | A calcular | A | 🟧 [4] |
| $B$ | $1,5$ | T | ✅ (5) |
| $\mu_0$ | $4\pi\times10^{-7}$ | N/A² | (C1), formulário p. 2, (Z) |
| $n$ | $500$ | m⁻¹ | [3], (X) |
| $\pi$ | Constante matemática | Adimensional | Parte da expressão (C1) |

**3. Substituição:**

$$
I=\frac{1,5\ \mathrm{T}}{\left(4\pi\times10^{-7}\ \mathrm{N/A^2}\right)\left(500\ \mathrm{m^{-1}}\right)}
$$

**4. Cálculos:**

Começamos por calcular o denominador numérico:

$$
4\pi\times10^{-7}\times500
=4\pi\times10^{-7}\times5\times10^2
$$

$$
=20\pi\times10^{-5}=2\pi\times10^{-4}
$$

Logo, conservando a precisão de $\pi$:

$$
I=\frac{1,5}{2\pi\times10^{-4}}\ \mathrm{A}
$$

$$
I=\frac{1,5}{2\pi}\times10^4\ \mathrm{A}
=2387,324146\ldots\ \mathrm{A}
$$

Conversão para quiloampere (prefixo quilo, aula inicial, p. 10, diapositivo 19):

$$
1\ \mathrm{kA}=10^3\ \mathrm{A}
$$

$$
I=2387,324146\ldots\ \mathrm{A}\times\frac{1\ \mathrm{kA}}{10^3\ \mathrm{A}}
=2,387324146\ldots\ \mathrm{kA}
$$

**5. Resultado [4] — resposta final:**

$$
\boxed{I\simeq2,4\times10^3\ \mathrm{A}=2,4\ \mathrm{kA}}
$$

O resultado está arredondado a dois algarismos significativos, coerentemente com a precisão do campo e da espessura do fio. O enunciado não pede um sentido da corrente e não fornece a polaridade desejada do campo, pelo que não atribuímos um sinal arbitrário.

**Comparação com o professor:** a resposta fornecida é $i=2,4\ \mathrm{kA}$. Coincide com o resultado obtido sob as hipóteses explicitadas. Os símbolos $i$ e $I$ representam aqui o mesmo valor de corrente no enrolamento.

**6. Próximo passo:** verificar se o resultado reproduz o campo magnético pedido e se as unidades são coerentes.

## 8. Verificação e interpretação física

### 8.1. Verificação dimensional

Da fórmula do campo e das unidades do formulário e da sebenta (p. 2, diapositivo 6; p. 3, diapositivo 13), temos $1\ \mathrm{T}=1\ \mathrm{N/(A\,m)}$.

$$
[I]=\frac{\mathrm{T}}{(\mathrm{N/A^2})(\mathrm{m^{-1}})}
=\frac{\mathrm{N/(A\,m)}}{\mathrm{N/(A^2\,m)}}=\mathrm{A}
$$

A unidade final é corretamente ampere. O número total de espiras é adimensional e a densidade linear é expressa em $\mathrm{m^{-1}}$.

### 8.2. Verificação por substituição na fórmula original

**Fórmula:** `Formulário.pdf`, p. 1, $B=\mu_0 nI$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $B$ | A confirmar | T | ✅ (5) |
| $\mu_0$ | $4\pi\times10^{-7}$ | N/A² | (C1) |
| $n$ | $500$ | m⁻¹ | [3] |
| $I$ | $1,5/(2\pi\times10^{-4})$ | A | [4], valor sem arredondar |

Substituindo:

$$
B=(4\pi\times10^{-7})(500)\left(\frac{1,5}{2\pi\times10^{-4}}\right)\ \mathrm{T}
$$

$$
B=(2\pi\times10^{-4})\frac{1,5}{2\pi\times10^{-4}}\ \mathrm{T}=1,5\ \mathrm{T}
$$

O campo obtido coincide com o pretendido ✅ (5). O valor arredondado de 2,4 kA produziria aproximadamente 1,508 T neste modelo, também compatível com o arredondamento a dois algarismos significativos.

### 8.3. Método alternativo mais rápido para o exame

**Fórmula original:** `Formulário.pdf`, p. 1:

$$
B=\mu_0 nI
$$

Com a definição $n=N/L$ da sebenta e a geometria $N=L/d_{\mathrm{fio}}$ sob (X):

$$
n=\frac{L/d_{\mathrm{fio}}}{L}=\frac{1}{d_{\mathrm{fio}}}
$$

O comprimento $L$ cancela-se porque, num enrolamento de camada única e passo fixo, aumentar o comprimento aumenta proporcionalmente o número total de espiras, mas não o número de espiras por metro.

Substituímos esta relação na fórmula original:

$$
B=\mu_0\frac{I}{d_{\mathrm{fio}}}\quad\Longrightarrow\quad I=\frac{B d_{\mathrm{fio}}}{\mu_0}
$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I$ | A confirmar | A | [4] |
| $B$ | $1,5$ | T | ✅ (5) |
| $d_{\mathrm{fio}}$ | $2,0\times10^{-3}$ | m | [1] |
| $\mu_0$ | $4\pi\times10^{-7}$ | N/A² | (C1) |
| $L$ | $2,4$ | m | ✅ (1); cancela-se na dedução |
| $N$ | $1200$ | Adimensional | [2]; substituído na dedução |

$$
I=\frac{(1,5\ \mathrm{T})(2,0\times10^{-3}\ \mathrm{m})}{4\pi\times10^{-7}\ \mathrm{N/A^2}}
=\frac{3}{4\pi}\times10^4\ \mathrm{A}
$$

$$
\boxed{I=2387,324146\ldots\ \mathrm{A}\simeq2,4\ \mathrm{kA}}
$$

O atalho só é válido sob as mesmas hipóteses. Não deve ser memorizado como fórmula universal para qualquer solenoide.

### 8.4. Porque não utilizámos o diâmetro de 95 cm?

A fórmula ideal do solenoide contém $\mu_0$, $n$ e $I$. Não contém o diâmetro $D$. Na geometria utilizada para contar espiras, interessa a espessura axial ocupada por cada volta, não o seu perímetro. Assim, o diâmetro não é necessário no cálculo principal, embora ajude a avaliar a limitação (Y). No equipamento real, a geometria e as extremidades podem alterar a distribuição do campo.

### 8.5. O que aconteceria se existissem mais camadas de espiras?

Se houvesse várias camadas, com o mesmo passo e todas ligadas de forma a reforçar o campo, haveria mais espiras por unidade de comprimento. A fórmula do formulário mostra que, para o mesmo $B$ e $\mu_0$, um $n$ maior implica uma corrente menor no modelo ideal. Sem conhecer as camadas ou o número efetivo de espiras, não se pode atribuir um valor único à corrente de um enrolamento genérico.

## 9. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «Solenoide» e «campo magnético ... no interior» → campo magnético produzido por uma corrente num solenoide. |
| Fórmula? | $B=\mu_0 nI$, formulário p. 1; isolar $I$. |
| Que informação geométrica interessa? | Comprimento axial e espessura do fio para obter o número de espiras sob (X). |
| Hipóteses? | Uma camada de espiras contíguas, solenoide ideal longo, permeabilidade do vácuo e corrente mantida; ver (X)–(W). |
| Resultado pedido? | $I\simeq2,4\ \mathrm{kA}$, igual ao do professor no modelo adotado. |

### Cadeia dos resultados

| Referência | Grandeza | Resultado |
|---|---|---|
| [1] | Espessura do fio em SI | $2,0\times10^{-3}\ \mathrm{m}$ |
| [2] | Número total de espiras | $1200$ |
| [3] | Densidade linear de espiras | $500\ \mathrm{m^{-1}}$ |
| [4] | Corrente necessária | $2,4\ \mathrm{kA}$ (arredondada) |

### O que memorizar?

- $N$ conta as espiras; $n$ conta as espiras por metro. Nunca substituir um pelo outro.
- Reconhecer a fórmula do campo de um solenoide no formulário e saber isolar a corrente.
- Com espiras contíguas numa única camada, o passo axial é aproximadamente a espessura do fio. Converter essa espessura para metros.
- A fórmula ideal não depende diretamente do diâmetro; não introduzir a dimensão à força numa expressão onde ela não aparece.
- A intensidade é positiva por definição; o sentido depende do enrolamento e da polaridade, que aqui não foram indicados.
- Conservar precisão até à última conta e distinguir as hipóteses dos dados fornecidos.

### Referências consultadas

| Ficheiro | Página do PDF | Conteúdo |
|---|---|---|
| `Formulário.pdf` | 1 | $B=\mu_0 nI$ (solenoide) |
| `Formulário.pdf` | 2 | Constante $\mu_0$ |
| `aula_6_7.pdf` | 5, diapositivo 19 | Campo do solenoide e relação $n=N/\ell$ |
| `aula_6_7.pdf` | 2, diapositivo 6; 3, diapositivo 13 | Unidade tesla e permeabilidade magnética do vácuo |
| `1_aula inicial.pdf` | 10, diapositivo 19 | Prefixos mili e quilo |

**Visualização:** mantenha este Markdown e `Esquema_Exercicio_05.png` na mesma pasta. No VS Code, abra o Markdown e pressione `Ctrl + Shift + V` para visualizar a imagem e as equações.
