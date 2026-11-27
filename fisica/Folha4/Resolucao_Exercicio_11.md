![alt text](image-15.png)
![alt text](image-14.png)

O esquema representa uma secção longitudinal reta idealizada da fibra. A luz entra em A, refrata-se no núcleo e atinge a interface núcleo–bainha em B. A normal em A é paralela ao eixo; em B é perpendicular ao eixo. A trajetória é ilustrativa e corresponde ao limite de aceitação. Não se conhecem as dimensões nem o raio de curvatura da fibra original.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «vários raios de luz que se propagam no ar» | ✅ (1) meio incidente: ar; $n_{ar}=1$ segundo o formulário, p. 2 | A expressão da abertura numérica do formulário aplica-se à entrada a partir do ar. |
| «O índice de refração do núcleo é igual a 1,58» | ✅ (2) $n_n=1,58$, adimensional | É um dos índices necessários à abertura numérica. |
| «a bainha que reveste o núcleo possui um índice de refração igual a 1,53» | ✅ (3) $n_b=1,53$, adimensional | Permite calcular a abertura numérica e verificar se a reflexão interna total é possível. |
| «Para que o raio de luz se possa propagar na fibra» | Propagação guiada por reflexão interna total na interface núcleo–bainha | Aulas 8–9, p. 10, diapositivo 37: a propagação na fibra ocorre por reflexão interna total. |
| «qual o valor máximo do ângulo com que o raio de luz pode ser transmitido na fibra?» | 🟧 [2] $\phi_{max}$ = a calcular; interpretação: ângulo de aceitação exterior | É o ângulo cuja função seno corresponde à abertura numérica, 🟧 [1]. |

**Conceitos:** o núcleo é a região central por onde se pretende guiar a luz; a bainha é o revestimento ótico. O índice de refração é adimensional. A normal é perpendicular à superfície. O ângulo de aceitação é medido entre o raio incidente no ar e o eixo da fibra (normal à face de entrada plana). Não é o ângulo de incidência na parede lateral.

### Apoio nas sebentas do professor

| Documento | Página PDF | Conteúdo |
|---|---:|---|
| Aulas_8_9.pdf | 8 (diapositivos 29–32) | Reflexão, refração, Lei de Snell e relação com os índices. |
| Aulas_8_9.pdf | 9 | Lei de Snell, ângulo crítico e reflexão interna total. |
| Aulas_8_9.pdf | 10 (diapositivo 37) | Propagação na fibra ótica por reflexão interna total; abertura numérica. |

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Interpretar o ângulo pedido como semiângulo de aceitação no ar, relativamente ao eixo. | O enunciado descreve raios incidentes no ar e pede um limite de transmissão. | Identificar a incógnita correta. |
| (Y) | Usar o modelo ideal de fibra reta, face de entrada perpendicular ao eixo, raio meridional. | É a geometria habitual da abertura numérica apresentada na sebenta. | Aplicar a fórmula do formulário. |
| (Z) | Núcleo e bainha homogéneos, índices constantes, sem perdas de curvatura consideradas. | Apenas os índices são fornecidos; faltam geometria da curva e dados de perdas. | Interpretar o resultado como limite ideal de aceitação, não garantia de propagação numa curva arbitrária. |

O ar é um facto do enunciado, não uma hipótese. A curvatura desenhada não permite calcular perdas reais. Se a pergunta fosse sobre o ângulo interno com o eixo, tratar-se-ia de outra grandeza (ver verificação).

## 4. Fórmula do formulário, símbolos e unidades SI

### Fórmula F1 — Abertura numérica

Original do **Formulário.pdf, página 2**:

$$
A.N.=\sin\phi=\sqrt{n_{núcleo}^2-n_{bainha}^2}
$$

Justificação: ✅ (1) entrada a partir do ar, ✅ (2) índice do núcleo, ✅ (3) índice da bainha e pedido de ângulo máximo de propagação. Hipóteses (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $A.N.$ | Abertura numérica | 1 (adimensional) |
| $\phi$ | Semiângulo máximo de aceitação | rad |
| $n_n$ | Índice de refração do núcleo | 1 |
| $n_b$ | Índice de refração da bainha | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $A.N.$ | 1 | 1 | a calcular 🟧 [1] |
| $\phi$ | rad | grau (°) | a calcular 🟧 [2] |
| $n_n$ | 1 | 1 | 1,58 ✅ (2) |
| $n_b$ | 1 | 1 | 1,53 ✅ (3) |

Usamos graus porque a resposta é angular em graus. Configurar a calculadora em DEG. A função seno devolve um número adimensional. A função inversa $\sin^{-1}$ significa arco-seno, não o inverso multiplicativo do seno.

## 5. Tabelas por meio físico

### Ar (exterior)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_{ar}$ | ✅ (1), formulário p. 2 | nenhuma | 1 |
| Ângulo de aceitação | $\phi_{max}$ | 🟧 [2] | arco-seno de [1] | a calcular |

### Núcleo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_n$ | ✅ (2) | nenhuma | 1,58 |

### Bainha

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_b$ | ✅ (3) | nenhuma | 1,53 |

### Conjunto da fibra

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Abertura numérica | $A.N.$ | 🟧 [1] | raiz da diferença dos quadrados | a calcular |

Não há conversões de comprimentos ou velocidades, pois não são necessários para a fórmula. Os índices não possuem unidade.

## 6. Resolução — alínea única

### Passo 🟧 [1] — Calcular a abertura numérica

**Objetivo:** obter o valor do seno do ângulo máximo de aceitação.

**Fórmula original (Formulário, p. 2):**

$$A.N.=\sin\phi=\sqrt{n_n^2-n_b^2}$$

Aplicável pelos dados ✅ (1), (2), (3) e hipóteses (X), (Y), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A.N.$ | 1 | 1 | a calcular [1] |
| $\phi$ | rad | ° | a calcular [2] |
| $n_n$ | 1 | 1 | 1,58 ✅ (2) |
| $n_b$ | 1 | 1 | 1,53 ✅ (3) |

**Substituição:**

$$A.N.=\sqrt{(1,58)^2-(1,53)^2}$$

**Cálculos:**

$$A.N.=\sqrt{2,4964-2,3409}$$

$$A.N.=\sqrt{0,1555}$$

**Resultado [1]:**

$$\boxed{A.N.=0,394334883\ldots}$$

A abertura numérica é adimensional e quantifica a aceitação angular da fibra no modelo adotado. Não é um ângulo.

**Próximo passo:** usar [1] para determinar o ângulo através do arco-seno.

### Passo 🟧 [2] — Calcular o ângulo máximo de aceitação

**Objetivo:** responder à pergunta do enunciado.

**Fórmula original (Formulário, p. 2):**

$$A.N.=\sin\phi=\sqrt{n_n^2-n_b^2}$$

Isolamos $\phi$ aplicando o arco-seno aos dois membros da igualdade $A.N.=\sin\phi$ (no intervalo físico de 0° a 90°):

$$\phi=\sin^{-1}(A.N.)$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A.N.$ | 1 | 1 | 0,394334883… [1] |
| $\phi$ | rad | ° | a calcular [2] |
| $n_n$ | 1 | 1 | 1,58 ✅ (2), já incorporado em [1] |
| $n_b$ | 1 | 1 | 1,53 ✅ (3), já incorporado em [1] |

**Substituição e cálculo (DEG):**

$$\phi=\sin^{-1}(0,394334883\ldots)$$

$$\phi=23,224498879\ldots^\circ$$

**Resultado [2] — resposta final:**

$$\boxed{\phi_{max}\approx23,22^\circ}$$

O raio deve entrar com um ângulo em módulo não superior a este limite ideal. O cone de aceitação tem abertura total de aproximadamente 46,45° (não é o valor pedido). No limite exato, a incidência lateral é crítica; para reflexão interna total estrita, o ângulo exterior deve ser inferior ao limite.

**Comparação com o professor:** 23,20°. A diferença é de cerca de 0,0245°. À décima de grau ambos dão 23,2°. Não é possível saber se o professor arredondou à décima e apresentou um zero adicional; não alteramos os cálculos.

## 7. Verificação e interpretação física

- $n_n>n_b$: condição necessária para reflexão interna total do núcleo para a bainha, satisfeita.
- A raiz tem radicando positivo e $0<A.N.<1$, pelo que o arco-seno é definido.
- O seno do ângulo encontrado recupera [1].
- A resposta é um semiângulo exterior, não o ângulo crítico na parede.

**Distinção conceptual (verificação simbólica, não é uma nova incógnita da pergunta):** o formulário, p. 2, fornece $\theta_c=\sin^{-1}(n_{transmitido}/n_{incidente})$. Aqui o meio incidente lateral é o núcleo e o transmitido é a bainha, logo $\theta_c=\sin^{-1}(n_b/n_n)$. O ângulo interno máximo com o eixo é o complementar de $\theta_c$, pela perpendicularidade entre eixo e normal lateral. Assim, o ângulo pedido não deve ser confundido com nenhum destes dois ângulos internos. A abertura numérica já incorpora esta geometria e a refração na entrada.

**Limitação:** a resposta pressupõe (X), (Y), (Z). A figura curva não fornece o raio de curvatura; não se pode assegurar que todos os raios aceites permaneçam guiados numa fibra real arbitrariamente curvada.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «fibra ótica», «índice de refração», «valor máximo do ângulo»: abertura numérica e reflexão interna total. |
| Fórmula? | $A.N.=\sin\phi=\sqrt{n_n^2-n_b^2}$, formulário p. 2, justificada pelos dois índices e entrada no ar. |
| Hipóteses? | Ângulo exterior, fibra reta ideal, raio meridional, meios homogéneos. |
| Resposta? | 🟧 [2] $\phi_{max}\approx23,22^\circ$ (23,2° à décima). |
| O que memorizar? | A abertura numérica é um número, não um ângulo; usar arco-seno para obter o ângulo. Medir os ângulos relativamente à normal correta. |

## 9. Utilização no VS Code

Manter este Markdown e `Esquema_Exercicio_11.png` na mesma pasta. Abrir o Markdown e premir `Ctrl + Shift + V`. As equações usam delimitadores LaTeX `$` e `$$`.
