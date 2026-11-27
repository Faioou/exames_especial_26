![alt text](image-9.png)
![alt text](image-8.png)

O desenho separa a entrada do laser na substância (alíneas a e b) da tentativa de saída (alínea c). Os ângulos de entrada não são fornecidos; as direções desenhadas nessa situação são ilustrativas. Na segunda situação, o raio tangente tracejado representa exclusivamente o caso limite.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «O comprimento de onda da luz vermelha, de um laser helium-neon, é de 633 nm no ar» | ✅ (1) $\lambda_{ar}=633\,\mathrm{nm}$ | Comprimento de onda conhecido; permite calcular a frequência no ar pela relação $c=\lambda f$, considerando (X). |
| «quando passa para uma substância aquosa é de 474 nm» | ✅ (2) $\lambda_s=474\,\mathrm{nm}$ | A mudança de meio altera o comprimento de onda. Como a frequência se conserva, podemos relacionar os índices com os comprimentos de onda. |
| «considere $n_{ar}=1$» | ✅ (3) $n_{ar}=1$, adimensional | A definição $n=c/v$ implica $v_{ar}=c$ no modelo do exercício. |
| «O índice de refração da substância aquosa» | 🟧 [1] $n_s$ — a calcular | Combinar as relações de propagação e índice. |
| «A frequência deste feixe na substância aquosa» | 🟧 [2] $f_s$ — a calcular | Usar a conservação da frequência na passagem entre meios. |
| «Suponha que o feixe viaja na substância aquosa, qual o limite angular para que este não passe novamente para o ar» | 🟧 [3] $\theta_c$ — a calcular | Avaliar a condição para reflexão interna total, da substância para o ar; exige $n_s>n_{ar}$. |

### Conceitos novos e confirmação nas sebentas

- **Comprimento de onda** ($\lambda$): distância entre dois pontos sucessivos em igual fase, por exemplo, duas cristas. Aulas_8_9.pdf, página 3, diapositivo 10.
- **Frequência** ($f$): número de ciclos por segundo. Unidade Hz. Aulas_8_9.pdf, página 3, diapositivo 10.
- **Índice de refração** ($n$): razão entre a velocidade da luz no vazio e no meio. Não tem unidade. Aulas_8_9.pdf, página 8, diapositivo 32.
- **Refração**: mudança de velocidade quando a onda atravessa a interface; pode implicar desvio do raio. Aulas_8_9.pdf, página 8, diapositivos 29–32.
- **Conservação da frequência**: o diapositivo 32, página 8, afirma que a frequência é a mesma nos dois meios e apresenta a relação $\lambda_1 n_1=\lambda_2 n_2$.
- **Normal**: reta perpendicular à superfície no ponto de incidência. É a referência para medir os ângulos da Lei de Snell.
- **Ângulo crítico**: ângulo de incidência para o qual o ângulo de transmissão é 90°. Aulas_8_9.pdf, página 9, diapositivos 34–35. A reflexão interna total ocorre acima desse limite, quando a luz tenta passar de um índice maior para um menor.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Usar $v_{ar}=c$ | O enunciado fixa $n_{ar}=1$; decorre do formulário, não é um novo dado arbitrário. | Frequência no ar. |
| (Y) | Interface estacionária, meios homogéneos e feixe com a mesma frequência nos dois meios | Modelo de refração da sebenta, diapositivo 32; não há indicação de interface em movimento ou conversão de frequência. | Alíneas a e b. |
| (Z) | Interface substância–ar ideal, ângulos medidos em relação à normal e modelo de reflexão interna total | É o fenómeno solicitado na alínea c); o modelo está nos diapositivos 34–35. | Alínea c. |

Não se conhece a composição da substância aquosa, nem os ângulos reais na entrada. Não é necessário inventá-los. O índice calculado corresponde à radiação vermelha indicada; não se assume que seja igual para todas as frequências.

## 4. Fórmulas originais do formulário, símbolos SI e aplicação

### F1 — Relação entre comprimento de onda e frequência

Formulário.pdf, página 1:

$$c=\lambda f$$

Justificação: ✅ (1) e ✅ (3), condição (X). A expressão usa $c$ no vazio ou no ar aproximado do exercício. Para um meio material, a sebenta, página 8, diapositivo 32, esclarece que a velocidade de propagação nessa mesma relação é a velocidade do meio: $v=\lambda f$. Não se confunde $c$ com $v_s$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade da luz no vazio | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz |
| $v$ | Velocidade no meio (generalização da sebenta) | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$ — constantes do formulário, p. 2 |
| $\lambda_{ar}$ | m | m | ✅ (1), $633\times10^{-9}$ após conversão |
| $\lambda_s$ | m | m | ✅ (2), $474\times10^{-9}$ após conversão |
| $f_{ar},f_s$ | Hz | Hz | a calcular [2], iguais por (Y) |
| $v_s$ | m/s | m/s | indeterminado nesta fase; cancela na dedução |

### F2 — Índice de refração

Formulário.pdf, página 2:

$$n=\frac{c}{v}$$

Justificação: ✅ (3) e pedido a); os comprimentos de onda ✅ (1) e ✅ (2) permitem usar F1 juntamente com (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n$ | Índice de refração | 1 (adimensional) |
| $c$ | Velocidade no vazio | m/s |
| $v$ | Velocidade no meio | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_{ar}$ | 1 | 1 | 1, ✅ (3) |
| $n_s$ | 1 | 1 | a calcular [1] |
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $v_{ar}$ | m/s | m/s | $c$, por (X) |
| $v_s$ | m/s | m/s | não conhecido; eliminado na dedução |

### F3 — Lei de Snell

Formulário.pdf, página 2:

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

Justificação: na alínea c) a luz tenta atravessar a interface substância–ar. Condição (Z). No limite, o raio transmitido é tangente à superfície.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1$ | Índice do meio incidente | 1 |
| $n_2$ | Índice do meio transmitido | 1 |
| $\theta_{incidente}$ | Ângulo de incidência com a normal | rad |
| $\theta_{refratado}$ | Ângulo de refração com a normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_1=n_s$ | 1 | 1 | a calcular [1] |
| $n_2=n_{ar}$ | 1 | 1 | 1, ✅ (3) |
| $\theta_{incidente}=\theta_c$ | rad | graus | a calcular [3] |
| $\theta_{refratado}$ | rad | graus | 90°, caso limite, sebenta p. 9, diap. 35 |

### F4 — Ângulo crítico

Formulário.pdf, página 2:

$$\theta_{crítico}=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

Justificação: pedido c), ✅ (3), resultado [1] e condição (Z). A fórmula só é aplicável ao caso de reflexão interna total se o índice incidente for maior do que o transmitido. A calculadora deverá estar em modo DEG para obter graus.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\theta_c$ | Ângulo crítico | rad |
| $n_{transmitido}$ | Índice do meio para o qual a luz tenta sair | 1 |
| $n_{incidente}$ | Índice do meio em que a luz viaja | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\theta_c$ | rad | graus | a calcular [3] |
| $n_{transmitido}$ | 1 | 1 | $n_{ar}=1$, ✅ (3) |
| $n_{incidente}$ | 1 | 1 | $n_s$, a calcular [1] |

## 5. Tabelas por meio físico e conversões

### Meio 1 — Ar

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Comprimento de onda | $\lambda_{ar}$ | 633 nm, ✅ (1) | $633\times10^{-9}\,\mathrm m$ | $6,33\times10^{-7}\,\mathrm m$ |
| Índice | $n_{ar}$ | 1, ✅ (3) | Sem conversão | 1 |
| Velocidade | $v_{ar}$ | (X), F2 | $c/1=c$ | $3,0\times10^8\,\mathrm{m/s}$ |
| Frequência | $f_{ar}$ | (Y) | F1, passo [2] | a calcular |

### Meio 2 — Substância aquosa

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Comprimento de onda | $\lambda_s$ | 474 nm, ✅ (2) | $474\times10^{-9}\,\mathrm m$ | $4,74\times10^{-7}\,\mathrm m$ |
| Índice | $n_s$ | Pedido a) | F1 e F2, passo [1] | a calcular |
| Frequência | $f_s$ | Pedido b) | (Y), passo [2] | a calcular |
| Velocidade | $v_s$ | Não fornecida | F2; elimina-se na dedução | não necessária como resultado |

### Interface substância–ar

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice incidente | $n_s$ | [1] | a calcular | a calcular |
| Índice transmitido | $n_{ar}$ | ✅ (3) | Sem conversão | 1 |
| Ângulo crítico | $\theta_c$ | Pedido c) | F4, passo [3] | a calcular |
| Ângulo transmitido limite | $\theta_t$ | (Z), sebenta diap. 35 | $90^\circ=\pi/2\,\mathrm{rad}$ | 90° |

O prefixo nano significa $10^{-9}$ (1_aula inicial.pdf, p. 10, diap. 19). Não é obrigatório converter os comprimentos para metros quando se usa a razão entre dois comprimentos na mesma unidade, mas para calcular a frequência em Hz devemos usar metros e m/s.

## 6. Resolução detalhada

### Alínea a) — Índice de refração da substância aquosa

#### 🟧 [1] Objetivo: determinar $n_s$

**Fórmulas originais** (Formulário, p. 1 e p. 2):

$$c=\lambda f\qquad n=\frac{c}{v}$$

**Dedução:** pela sebenta p. 8, diap. 32, a relação de propagação num meio é $v=\lambda f$. Isolando a velocidade na segunda fórmula:

$$v=\frac{c}{n}$$

Igualando as duas expressões para a velocidade em cada meio:

$$\frac{c}{n_{ar}}=\lambda_{ar}f_{ar}$$

$$\frac{c}{n_s}=\lambda_s f_s$$

Por (Y), $f_{ar}=f_s=f$. Multiplicando cada igualdade pelo respetivo índice:

$$c=n_{ar}\lambda_{ar}f=n_s\lambda_sf$$

Como $f\ne 0$, cancela-se a frequência comum:

$$n_{ar}\lambda_{ar}=n_s\lambda_s$$

Isolando a incógnita:

$$n_s=\frac{n_{ar}\lambda_{ar}}{\lambda_s}$$

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_s$ | 1 | 1 | a calcular [1] |
| $n_{ar}$ | 1 | 1 | 1, ✅ (3) |
| $\lambda_{ar}$ | m | m | $633\times10^{-9}$, ✅ (1) |
| $\lambda_s$ | m | m | $474\times10^{-9}$, ✅ (2) |
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2; eliminado |
| $v_{ar}$ | m/s | m/s | $c$, (X); eliminado |
| $v_s$ | m/s | m/s | desconhecido; eliminado |
| $f$ | Hz | Hz | a calcular [2]; cancelado por (Y) |

**Substituição e cálculos**

$$n_s=\frac{1\times633\times10^{-9}\,\mathrm m}{474\times10^{-9}\,\mathrm m}$$

$$n_s=\frac{633}{474}=1,33544303797468$$

**Resultado [1]:** $n_s=1,33544303797468$ (adimensional). O comprimento de onda diminui e o índice aumenta, coerentemente com a refração para um meio mais refringente.

**Ligação ao próximo passo:** guardar o índice sem arredondar para a alínea c). Para b), a frequência pode ser encontrada diretamente no ar e é igual na substância.

**Resposta a)**

$$\boxed{n_s\approx1,34}$$

Professor: 1,34. Coincide.

### Alínea b) — Frequência do feixe na substância aquosa

#### 🟧 [2] Objetivo: determinar $f_s$

**Fórmula original** (Formulário, p. 1):

$$c=\lambda f$$

Usamos o comprimento de onda no ar, porque nesse meio a velocidade é $c$ por (X). Isolando $f$ e usando (Y):

$$f_s=f_{ar}=\frac{c}{\lambda_{ar}}$$

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $f_s$ | Hz | Hz | a calcular [2] |
| $f_{ar}$ | Hz | Hz | a calcular [2], igual a $f_s$ por (Y) |
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $\lambda_{ar}$ | m | m | $6,33\times10^{-7}$, ✅ (1) |

**Substituição e cálculos**

$$f_s=\frac{3,0\times10^8\,\mathrm{m/s}}{6,33\times10^{-7}\,\mathrm m}$$

$$f_s=\frac{3,0}{6,33}\times10^{8-(-7)}\,\mathrm{s^{-1}}$$

$$f_s=0,4739336493\times10^{15}\,\mathrm{Hz}=4,739336493\times10^{14}\,\mathrm{Hz}$$

**Resultado [2]:** a frequência não muda na refração; apenas o comprimento de onda e a velocidade mudam.

**Ligação:** na alínea c) precisamos de [1], não de [2].

**Resposta b)**

$$\boxed{f_s\approx4,74\times10^{14}\,\mathrm{Hz}}$$

Professor: $4,74\times10^{14}\,\mathrm{Hz}$. Coincide.

### Alínea c) — Limite angular para reflexão interna total

#### 🟧 [3] Objetivo: determinar o ângulo crítico e a condição sobre o ângulo incidente

Antes de aplicar a fórmula, identificamos os meios pelo sentido de propagação: agora o meio incidente é a substância aquosa, e o meio transmitido é o ar. Como $n_s>n_{ar}$, a reflexão interna total é possível.

**Fórmulas originais** (Formulário, p. 2):

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

$$\theta_{crítico}=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

**Justificação da condição:** no limite, $\theta_t=90^\circ$, por (Z), logo $\sin90^\circ=1$. A Lei de Snell fornece $n_s\sin\theta_c=n_{ar}$. Para ângulos superiores ao crítico, a equação exigiria um seno do ângulo transmitido maior que 1, impossível para um ângulo real; ocorre reflexão interna total.

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\theta_c$ | rad | graus | a calcular [3] |
| $\theta_i$ | rad | graus | não fornecido; pretende-se a condição de reflexão |
| $\theta_t$ | rad | graus | 90°, apenas no limite (Z) |
| $n_{transmitido}=n_{ar}$ | 1 | 1 | 1, ✅ (3) |
| $n_{incidente}=n_s$ | 1 | 1 | $633/474$, resultado [1] sem arredondar |

**Substituição e cálculos**

$$\theta_c=\sin^{-1}\left(\frac{1}{633/474}\right)$$

$$\theta_c=\sin^{-1}\left(\frac{474}{633}\right)=\sin^{-1}(0,7488151659)$$

$$\theta_c=48,48784788^\circ$$

A função $\sin^{-1}$ significa arco seno (ASIN), não o inverso multiplicativo do seno.

**Resultado [3]:** $\theta_c\approx48,49^\circ$. Para reflexão interna total, o ângulo de incidência tem de superar o valor crítico. No limite exato, o raio transmitido é tangente à interface.

**Resposta c)**

$$\boxed{\theta_i>\sin^{-1}(474/633)\approx48,49^\circ}$$

A condição rigorosa é $\theta_i>\theta_c$, com $\theta_c=48,48784788\ldots^\circ$. A uma casa decimal, o ângulo crítico é 48,5°.

**Comparação com o professor:** o enunciado apresenta $\theta_i>48,6^\circ$. A diferença é de aproximadamente 0,11°. Não é o arredondamento convencional do resultado obtido com os dados fornecidos. Mesmo usar 1,34 na fórmula daria cerca de 48,27°, e não 48,6°. A origem exata da divergência não é conhecida. Mantemos o resultado fundamentado, sem modificar dados.

## 7. Verificação e interpretação

| Verificação | Análise |
|---|---|
| Unidades do índice | m/m, portanto adimensional. |
| Unidades da frequência | (m/s)/m = $\mathrm{s^{-1}}$ = Hz. |
| Consistência do índice | $n_s>n_{ar}$ e $\lambda_s<\lambda_{ar}$. |
| Consistência da frequência | Igual nos dois meios segundo a sebenta. |
| Consistência do ângulo crítico | A razão $474/633$ está entre 0 e 1, pelo que o arco seno existe. |
| Sentido físico | Entrada do ar para substância em a e b; sentido inverso em c. |

A condição de reflexão interna total não significa que o raio incida a 90°: o ângulo de 90° é o ângulo refratado no caso limite. O ângulo incidente crítico é aproximadamente 48,49°. Acima dele não existe raio refratado propagante no ar, segundo o modelo ideal da sebenta.

## 8. Resumo para o exame

**Matéria?** «comprimento de onda», «índice de refração», «frequência» e «não passe novamente para o ar»: ondas eletromagnéticas, refração e reflexão interna total.

**Fórmulas?** $c=\lambda f$ (p. 1), $n=c/v$, Lei de Snell e ângulo crítico (p. 2). A relação $n_{ar}\lambda_{ar}=n_s\lambda_s$ foi deduzida; a sebenta p. 8, diap. 32, confirma-a.

**Hipóteses?** (X) ar com índice unitário; (Y) frequência conservada, modelo de meios estacionários; (Z) interface ideal e ângulos medidos à normal.

| Alínea | Resposta | Professor |
|---|---|---|
| a) [1] | 1,34 | 1,34 |
| b) [2] | $4,74\times10^{14}\,\mathrm{Hz}$ | igual |
| c) [3] | $\theta_i>\theta_c$, $\theta_c\approx48,49^\circ$ | $>48,6^\circ$ (pequena divergência) |

**O que memorizar?** A frequência mantém-se quando a luz muda de meio; o comprimento de onda não. Identificar sempre o meio incidente antes de escrever a razão dos índices. O ângulo crítico é medido relativamente à normal, e a reflexão interna total exige um ângulo incidente superior ao crítico. Guardar os valores não arredondados até ao fim.

## 9. Pré-visualização no VS Code

Extrair o ZIP mantendo este ficheiro e `Esquema_Exercicio_14.png` na mesma pasta. Abrir o Markdown e premir `Ctrl + Shift + V`. As equações usam delimitadores LaTeX `$...$` e `$$...$$`.
