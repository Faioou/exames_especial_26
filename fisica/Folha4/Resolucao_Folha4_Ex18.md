# Folha 4 — Exercício 18: refração, reflexão e tempo de percurso

![Esboço visual](Esquema_Exercicio.png)

**Fontes:** `Folha_4_2025_26.pdf`, p. 4, exercício 18 e respetiva figura; `Formulário.pdf`, pp. 1–2; `Aulas_8_9.pdf`, p. 8 (diapositivos 29–32).

## Critério 0 — Esboço e identificação do fenómeno

- A: entrada do ar no plástico por refração.
- B: reflexão parcial no plástico e refração de parte da luz para o líquido. Não é reflexão interna total, porque existe um raio transmitido.
- C: saída do plástico para o líquido por refração.
- O percurso em estudo na alínea c) é A → B → C. Os ramos no líquido e no ar não fazem parte do tempo pedido.
- Incógnitas finais: a) 🟧 [3] $n_L$; b) 🟧 [4] $n$; c) 🟧 [9] $t_{ABC}$. O esquema assinala também os ângulos e distâncias intermédios. As letras A, B e C e os símbolos auxiliares são introduzidos nesta resolução.

## Fundamentação a partir do enunciado

| Excerto literal / figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «viaja no ar ($n_{ar}=1$)» | ✅ (1) $n_{ar}=1$ (adimensional) | Meio incidente da primeira refração; usar Snell |
| «segundo um ângulo $\theta_1=45°$» | ✅ (2) $\theta_1=45°$ com a normal em A (figura) | Ângulo incidente em Snell |
| «sofre uma reflexão na parede vertical do bloco» | Reflexão parcial em B | Igualdade dos ângulos de incidência e reflexão |
| «refratando parte do feixe, em que o ângulo $\theta_2=14°$» | ✅ (3) $\theta_2=14°$ com a parede vertical (figura) | Converter para ângulo com a normal antes de usar Snell em B |
| «emerge para o líquido segundo um ângulo $\theta_3=60°$» | ✅ (4) $\theta_3=60°$ com a superfície inferior (figura) | Converter para ângulo com a normal antes de usar Snell em C |
| «Determine o índice de refração, $n_L$, do líquido.» | $n_L$ a calcular | Snell em A e C combinadas com reflexão |
| «Determine o índice de refração, $n$, do plástico.» | $n$ a calcular | Snell em A e B; identidade trigonométrica |
| «$L=50$ cm (ver figura)» | ✅ (5) $L=50$ cm; projeção horizontal de AB | Trigonometria para obter distância real |
| «quanto tempo demora o raio a viajar dentro do plástico?» | $t_{ABC}$ a calcular | Índice de refração → velocidade → comprimento do percurso → tempo |

## Hipóteses e limitações

| Referência | Hipótese/condição | Porque é razoável | Necessária para |
|---|---|---|---|
| (X) | Plástico homogéneo, luz de frequência fixa, descrição por raios retilíneos | Um único índice de refração para o bloco; figura com segmentos retos | Usar o mesmo $n$ e $v$ em AB e BC |
| (Y) | Interfaces estacionárias | Geometria fixa do exercício | Leis de reflexão/refração e frequência conservada |
| (Z) | Faces superior e inferior paralelas e lateral perpendicular | Bloco retangular na figura | Ângulos complementares e igualdade dos ângulos internos em A e C |
| (W) | A e C têm a mesma coordenada horizontal | Linha tracejada vertical da figura passa por A e C | $d_{AB}=d_{BC}$, ambos com projeção horizontal $L$ |

Não se supõe reflexão total, emissão esférica, ausência de reflexão nas outras interfaces ou conservação da intensidade de cada ramo. Não é necessário saber a frequência, a área, a intensidade ou a potência. A geometria é retirada da figura, não de medições da escala do desenho. Sem (W), a distância BC não seria determinada pelos dados numéricos fornecidos; seria preciso conhecer a altura do bloco ou outra distância equivalente.

## Critério 1 — Meios e interfaces

Há três meios: ar ($n_{ar}=1$), plástico ($n$) e líquido ($n_L$). Existem três pontos de interação relevantes (A, B, C), incluindo duas interfaces plástico–líquido com orientações diferentes. O índice de refração caracteriza a velocidade de propagação num meio. A frequência mantém-se em interfaces estacionárias; a velocidade e o comprimento de onda podem mudar. A frequência não é pedida. No plástico, a velocidade é $v=c/n$, e não automaticamente $c$.

## Critério 2 — Geometria e ângulos

A normal é a reta perpendicular à superfície no ponto de incidência. A Lei de Snell e a lei da reflexão usam ângulos com a normal.

| Local | Ângulo dado | Referência | Ângulo a utilizar |
|---|---|---|---|
| A | 45° ✅ (2) | Normal vertical | 45° diretamente |
| B | 14° ✅ (3) | Parede vertical | 🟧 [1] $\delta_B=90°-14°$, a calcular |
| C | 60° ✅ (4) | Superfície horizontal | 🟧 [2] $\gamma_C=90°-60°$, a calcular |

Definimos $\alpha$ como o ângulo entre AB e a normal vertical em A. Em B, o ângulo de incidência com a normal horizontal é $\beta=90°-\alpha$ (Z). Pela reflexão, o ângulo refletido com a normal horizontal também é $\beta$. Logo, em C, o ângulo incidente dentro do plástico com a normal vertical volta a ser $\alpha$. Esta igualdade é geométrica e decorre da reflexão, não de uma suposição de que o raio atravessa sempre os meios com o mesmo ângulo.

O percurso tem dois segmentos. A figura alinha A e C verticalmente (W), pelo que ambos têm projeção horizontal $L$. Como os ângulos com a vertical são iguais, ambos têm o mesmo comprimento.

## Critério 3 — Áreas

N/A. Não se pede intensidade, potência, área de interceção ou fluxo de energia. A dimensão $L$ é um comprimento, não uma área.

## Critério 4 — Dados e unidades

### Dados diretos e constante do formulário

| Referência | Símbolo | Valor dado | Unidade SI / conversão |
|---|---|---|---|
| ✅ (1) | $n_{ar}$ | 1 | Adimensional |
| ✅ (2) | $\theta_1$ | 45° | rad no SI; usar graus coerentemente |
| ✅ (3) | $\theta_2$ | 14° | rad no SI; usar graus coerentemente |
| ✅ (4) | $\theta_3$ | 60° | rad no SI; usar graus coerentemente |
| ✅ (5) | $L$ | 50 cm | $50\times10^{-2}\ \mathrm{m}=0,50\ \mathrm{m}$ |
| Formulário p. 2 | $c$ | $3,0\times10^8$ m/s | m/s |

Não existem áreas ou volumes a converter. Os ângulos podem permanecer em graus desde que a calculadora esteja no modo DEG. Amplitudes máximas, valores médios e instantâneos: N/A.

## Critério 5 — Incógnitas finais

| Alínea | Símbolo | Unidade | Estado antes dos cálculos |
|---|---|---|---|
| a) | $n_L$ | Adimensional | A calcular [3] |
| b) | $n$ | Adimensional | A calcular [4] |
| c) | $t_{ABC}$ | s | A calcular [9] |

## Critério 6 — Ordem de cálculo

| Ordem | Incógnita | Finalidade |
|---|---|---|
| [1] | $\delta_B$ | Ângulo refratado lateral com a normal |
| [2] | $\gamma_C$ | Ângulo refratado inferior com a normal |
| [3] | $n_L$ | Resposta a) |
| [4] | $n$ | Resposta b) |
| [5] | $\alpha$ | Ângulo interno com a vertical |
| [6] | $v$ | Velocidade dentro do plástico |
| [7] | $d_{AB}=d_{BC}$ | Comprimento de cada segmento |
| [8] | $d_{ABC}$ | Comprimento total |
| [9] | $t_{ABC}$ | Resposta c) |

Raciocínio de trás para a frente: para obter $t_{ABC}$ preciso de $d_{ABC}$ e $v$; para obter a distância preciso de $L$ e $\alpha$; para obter $v$ e $\alpha$ preciso de $n$; para obter $n$ preciso de $n_L$ e das leis nas interfaces.

## Critério 7 — Associação física dos símbolos

As três aplicações de Snell referem-se a interfaces distintas. Não se devem misturar os ângulos ou os índices sem justificar a relação física.

$$
\begin{aligned}
A:\quad n_{ar}\sin\theta_1&=n\sin\alpha,\\
B:\quad n\sin\beta&=n_L\sin\delta_B,\\
C:\quad n\sin\alpha&=n_L\sin\gamma_C.
\end{aligned}
$$

Em B, $\beta=90°-\alpha$, logo $\sin\beta=\cos\alpha$. Todas as equações referem-se à onda e aos meios indicados. O mesmo índice $n$ aparece em A, B e C por (X); o mesmo ângulo $\alpha$ em A e C por (Z) e reflexão.

## Critério 8 — Fórmulas do formulário e condições de utilização

### F1 — Lei de Snell (Formulário p. 2)

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}$$

Justificação: ✅ (1)–(4) e passagens entre meios em A, B, C. Condições (X), (Y); ângulos medidos com a normal (Z). Sebenta Aulas 8 e 9, p. 8, diapositivos 29–32.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $n_1$ | Índice do meio incidente | 1 |
| $n_2$ | Índice do meio refratado | 1 |
| $\theta_{incidente}$ | Ângulo incidente com a normal | rad |
| $\theta_{refractado}$ | Ângulo refratado com a normal | rad |

| Interface | $n_1$ (SI 1) | $n_2$ (SI 1) | $\theta_i$ (graus) | $\theta_t$ (graus) |
|---|---|---|---|---|
| A | 1 ✅ (1) | $n$ [4] a calcular | 45° ✅ (2) | $\alpha$ [5] a calcular |
| B | $n$ [4] a calcular | $n_L$ [3] a calcular | $\beta=90°-\alpha$ | $\delta_B$ [1] a calcular |
| C | $n$ [4] a calcular | $n_L$ [3] a calcular | $\alpha$ [5] a calcular | $\gamma_C$ [2] a calcular |

### F2 — Lei da reflexão (Formulário p. 2)

$$\theta_{incidente}=\theta_{reflectido}$$

Justificação: «sofre uma reflexão na parede vertical»; condição (Z).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\theta_i$ | Ângulo incidente em B | rad |
| $\theta_r$ | Ângulo refletido em B | rad |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\theta_i$ | rad | ° | $\beta=90°-\alpha$, a calcular se necessário |
| $\theta_r$ | rad | ° | $\beta$, igual ao incidente pela lei da reflexão |

### F3 — Índice de refração (Formulário p. 2)

$$n=\frac{c}{v}$$

Justificação: alíneas b) e c); o feixe viaja no plástico. Condição (X).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $n$ | Índice do plástico | 1 |
| $c$ | Velocidade no vácuo | m/s |
| $v$ | Velocidade no plástico | m/s |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n$ | 1 | 1 | [4] a calcular |
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $v$ | m/s | m/s | [6] a calcular |

### F4 — Definição de velocidade (Formulário p. 1)

$$v=\frac{dx}{dt}$$

Para a rapidez constante no plástico (X), aplicar a definição a cada segmento: $v=d/\Delta t$. Somando os tempos no mesmo meio, $t_{ABC}=(d_{AB}+d_{BC})/v$.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $v$ | Rapidez no plástico | m/s |
| $dx$ | Elemento de deslocamento ao longo do segmento | m |
| $dt$ | Elemento de tempo | s |
| $d$ | Comprimento do percurso | m |
| $\Delta t$ | Tempo decorrido | s |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $v$ | m/s | m/s | [6] a calcular |
| $d$ | m | m | [8] a calcular para ABC |
| $\Delta t$ | s | s | [9] a calcular |

### Relações geométricas (não são fórmulas físicas novas)

$\theta_{normal}=90°-\theta_{superfície}$; $\sin^2\alpha+\cos^2\alpha=1$; $\sin\alpha=L/d_{AB}$; $d_{ABC}=d_{AB}+d_{BC}$. Justificação: figura, (Z), (W), ✅ (5). Reflexão interna total, Brewster, filtros, fibra ótica, radiação esférica e equações de onda: N/A.

### Tabelas por meio e percurso (antes da resolução)

| Objeto: ar | Símbolo | Dado/origem | Operação | Valor |
|---|---|---|---|---|
| Índice | $n_{ar}$ | ✅ (1) | Nenhuma | 1 |
| Ângulo incidente em A | $\theta_1$ | ✅ (2) | Já é normal | 45° |

| Objeto: líquido | Símbolo | Dado/origem | Operação | Valor |
|---|---|---|---|---|
| Ângulo lateral dado | $\theta_2$ | ✅ (3) | Nenhuma | 14° |
| Ângulo inferior dado | $\theta_3$ | ✅ (4) | Nenhuma | 60° |
| Ângulo normal em B | $\delta_B$ | ✅ (3) | Complemento | A calcular [1] |
| Ângulo normal em C | $\gamma_C$ | ✅ (4) | Complemento | A calcular [2] |
| Índice | $n_L$ | Snell A e C | Eliminar termo comum | A calcular [3] |

| Objeto: plástico | Símbolo | Dado/origem | Operação | Valor |
|---|---|---|---|---|
| Índice | $n$ | Snell A e B | Identidade trigonométrica | A calcular [4] |
| Ângulo interno | $\alpha$ | Snell A | Arco-seno | A calcular [5] |
| Rapidez | $v$ | F3 | $c/n$ | A calcular [6] |

| Percurso | Símbolo | Dado/origem | Operação | Valor |
|---|---|---|---|---|
| Projeção horizontal AB e BC | $L$ | ✅ (5), (W) | $50\times10^{-2}$ m | 0,50 m |
| Segmentos AB, BC | $d_{AB},d_{BC}$ | (Z), (W) | $L/\sin\alpha$ | A calcular [7] |
| Distância total | $d_{ABC}$ | AB + BC | Soma | A calcular [8] |
| Tempo total | $t_{ABC}$ | F4 | $d_{ABC}/v$ | A calcular [9] |

## Critério 9 — Resolução com integridade matemática

### Alínea a) — Índice de refração do líquido

#### 🟧 [1] Ângulo refratado na parede lateral, com a normal

Relação geométrica: $\delta_B=90°-\theta_2$ (Z).

| Símbolo | Valor e origem |
|---|---|
| $\delta_B$ | A calcular [1], ° |
| $90°$ | Perpendicularidade normal/superfície |
| $\theta_2$ | 14° ✅ (3) |

$$\delta_B=90°-14°=\boxed{76°}$$

[1] é necessário na alínea b).

#### 🟧 [2] Ângulo refratado inferior, com a normal

Relação geométrica: $\gamma_C=90°-\theta_3$ (Z).

| Símbolo | Valor e origem |
|---|---|
| $\gamma_C$ | A calcular [2], ° |
| $90°$ | Perpendicularidade normal/superfície |
| $\theta_3$ | 60° ✅ (4) |

$$\gamma_C=90°-60°=\boxed{30°}$$

[2] permite usar Snell em C.

#### 🟧 [3] Índice do líquido $n_L$

Fórmula original F1, Formulário p. 2: $n_1\sin\theta_i=n_2\sin\theta_t$. F2, p. 2, garante a igualdade dos ângulos de reflexão. Pelas condições (X), (Y), (Z), a incidência interna em C faz o mesmo ângulo $\alpha$ com a normal vertical que a refração em A.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_{ar}$ | 1 | 1 ✅ (1) |
| $\theta_1$ | ° | 45° ✅ (2) |
| $n$ | 1 | A calcular [4]; termo a eliminar |
| $\alpha$ | ° | A calcular [5]; termo a eliminar |
| $\gamma_C$ | ° | 30° [2] |
| $n_L$ | 1 | A calcular [3] |

Snell em A e C:

$$\begin{aligned}1\sin45° &= n\sin\alpha,\\ n\sin\alpha&=n_L\sin30°.\end{aligned}$$

O termo $n\sin\alpha$ é rigorosamente o mesmo nas duas equações. Igualando:

$$n_L=\frac{1\sin45°}{\sin30°}=\frac{0,7071067812}{0,5}=1,4142135624.$$

**Resposta a):** $\boxed{n_L\approx1,41}$ (adimensional). Coincide com a resposta do professor. O índice do plástico ainda não foi calculado e não foi necessário para a alínea a).

### Alínea b) — Índice de refração do plástico

#### 🟧 [4] Determinar $n$

Fórmula original F1, Formulário p. 2: $n_1\sin\theta_i=n_2\sin\theta_t$. Usar A e B, (X), (Y), (Z), e a identidade geométrica $\sin^2\alpha+\cos^2\alpha=1$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_{ar}$ | 1 | 1 ✅ (1) |
| $\theta_1$ | ° | 45° ✅ (2) |
| $n_L$ | 1 | 1,4142135624 [3] |
| $\delta_B$ | ° | 76° [1] |
| $\beta$ | ° | $90°-\alpha$ (Z) |
| $\alpha$ | ° | A calcular [5]; eliminado nesta conta |
| $n$ | 1 | A calcular [4] |

Snell em A: $n\sin\alpha=1\sin45°$.

Snell em B: $n\sin\beta=n_L\sin76°$. Como $\beta=90°-\alpha$, então $n\cos\alpha=n_L\sin76°$.

Não sabemos $\alpha$, nem precisamos de o determinar agora. Elevamos as duas equações ao quadrado e somamos:

$$\begin{aligned}n^2\sin^2\alpha+n^2\cos^2\alpha&=(1\sin45°)^2+(n_L\sin76°)^2\\ n^2(\sin^2\alpha+\cos^2\alpha)&=(\sin45°)^2+(n_L\sin76°)^2\\ n^2&=(\sin45°)^2+(n_L\sin76°)^2.\end{aligned}$$

Substituição:

$$n=\sqrt{(1\sin45°)^2+(1,4142135624\sin76°)^2}$$

$$n=\sqrt{0,5000000000+1,8829475929}\approx1,5436798868.$$

Todos os termos são adimensionais. Escolhemos a raiz positiva para este plástico transparente convencional.

**Resposta b):** $\boxed{n\approx1,54}$ (adimensional). Coincide com o professor. Este resultado permite determinar o ângulo interno e a velocidade na alínea c).

### Alínea c) — Tempo dentro do plástico

#### 🟧 [5] Ângulo interno $\alpha$

Fórmula original F1, p. 2. Usar Snell em A, (X), (Y).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_{ar}$ | 1 | 1 ✅ (1) |
| $\theta_1$ | ° | 45° ✅ (2) |
| $n$ | 1 | 1,5436798868 [4] |
| $\alpha$ | ° | A calcular [5] |

$$n_{ar}\sin\theta_1=n\sin\alpha$$

$$\alpha=\arcsin\left(\frac{1\sin45°}{1,5436798868}\right)=\boxed{27,26235981°}$$

Este ângulo mede-se com a vertical. Necessário na conta da distância.

#### 🟧 [6] Velocidade da luz no plástico

Fórmula original F3, Formulário p. 2: $n=c/v$. Isolar $v=c/n$, condição (X).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n$ | 1 | 1,5436798868 [4] |
| $c$ | m/s | $3,0\times10^8\ \mathrm{m/s}$, formulário p. 2 |
| $v$ | m/s | A calcular [6] |

$$v=\frac{3,0\times10^8\ \mathrm{m/s}}{1,5436798868}=\boxed{1,9434081027\times10^8\ \mathrm{m/s}}$$

É a velocidade em ambos os segmentos.

#### 🟧 [7] Distância de cada segmento

Relação geométrica: $\sin\alpha=L/d_{AB}$ (cateto horizontal oposto ao ângulo com a vertical dividido pela hipotenusa), (Z), (W).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $L$ | m | $0,50\ \mathrm m$, ✅ (5) convertida |
| $\alpha$ | ° | 27,26235981° [5] |
| $d_{AB}$ | m | A calcular [7] |
| $d_{BC}$ | m | Igual a $d_{AB}$ por (Z), (W) |

$$d_{AB}=\frac{0,50\ \mathrm m}{\sin27,26235981°}=1,091546516\ \mathrm m$$

$$\boxed{d_{AB}=d_{BC}=1,091546516\ \mathrm m}$$

O valor de 50 cm não era a distância que o raio percorre; era apenas a projeção horizontal.

#### 🟧 [8] Distância total percorrida no plástico

Relação geométrica: $d_{ABC}=d_{AB}+d_{BC}$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $d_{AB}$ | m | 1,091546516 m [7] |
| $d_{BC}$ | m | 1,091546516 m [7] |
| $d_{ABC}$ | m | A calcular [8] |

$$d_{ABC}=1,091546516\ \mathrm m+1,091546516\ \mathrm m=\boxed{2,183093032\ \mathrm m}$$

#### 🟧 [9] Tempo total de propagação

Fórmula original F4, Formulário p. 1: $v=dx/dt$. Rapidez constante em cada segmento (X); somando os tempos, $t_{ABC}=d_{ABC}/v$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $d_{ABC}$ | m | 2,183093032 m [8] |
| $v$ | m/s | $1,9434081027\times10^8$ m/s [6] |
| $t_{ABC}$ | s | A calcular [9] |

$$t_{ABC}=\frac{2,183093032\ \mathrm m}{1,9434081027\times10^8\ \mathrm{m/s}}$$

$$t_{ABC}=1,123332268\times10^{-8}\ \mathrm s\approx11,23\ \mathrm{ns}.$$

**Resposta c):** $\boxed{t_{ABC}\approx1,1\times10^{-8}\ \mathrm s}$, coincidente com o professor.

## Critério 10 — Verificação física e matemática

| Verificação | Resultado |
|---|---|
| Índices | $n>n_L>n_{ar}$; compatível com os materiais convencionais |
| Entrada A | 45° → 27,26°: aproximação à normal ao passar para maior índice |
| B | Incidência $90°-27,26°=62,74°$; refração a 76°: afastamento da normal |
| C | 27,26° → 30°: afastamento da normal ao passar para menor índice |
| Reflexão parcial em B | Compatível com refração observada: ângulo crítico $\arcsin(n_L/n)\approx66,37°$, maior que 62,74° (Fórmula p. 2) |
| Velocidade | $1,9434\times10^8\ \mathrm{m/s}<c$ |
| Distância | Cada segmento é maior do que sua projeção horizontal de 0,50 m |
| Tempo | Positivo e de ordem de nanossegundos |
| Unidades | Índices sem unidade; m/(m/s) = s |
| Resultados do professor | Os três coincidem ao arredondar |

## Resumo para o exame

- Matéria: refração em várias interfaces, reflexão parcial, índice de refração, percurso e tempo.
- Fórmulas: Snell e reflexão (formulário p. 2), índice (p. 2), definição da velocidade (p. 1).
- Hipóteses: meio homogéneo, interfaces fixas, faces perpendiculares/paralelas, alinhamento A–C indicado na figura.
- Respostas: a) $n_L=1,41$; b) $n=1,54$; c) $t=1,1\times10^{-8}$ s.
- Memorizar: ângulos com a normal; identificar meios e interfaces; não confundir projeção horizontal com percurso; não usar $c$ dentro do plástico; usar reflexão para relacionar ângulos; combinar Snell e trigonometria quando existem duas incógnitas.
- Aplicação aos exames: P4 recurso 2024 e normal 2026 (blocos retangulares, índices e tempos); P4 normal 2024 (meios sucessivos e geometria do percurso).

**Checklist:** critérios 0–10 revistos. Critério 3 e condições não pertinentes no critério 8 foram assinalados N/A. A validação numérica e os caminhos relativos dos ficheiros foram verificados; não foi possível abrir diretamente a interface do VS Code neste ambiente.
