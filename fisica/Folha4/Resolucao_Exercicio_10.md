![alt text](image-17.png)
![alt text](image-16.png)

O desenho representa o raio incidente, refratado e refletido, as duas normais e as incógnitas. Os ângulos internos ilustram a geometria do caso-limite, não valores fornecidos pelo enunciado.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um raio de luz que se propaga no ar» | ✅ (1) Meio incidente: ar. O formulário estabelece $n_{ar}=1$. | Identifica o primeiro índice na Lei de Snell. |
| «incide num vidro segundo um ângulo de 45°» | ✅ (2) $\theta_A=45^\circ$, medido relativamente à normal vertical, conforme a figura. | Há refração na interface ar–vidro; aplica-se Snell em A. |
| «valor mínimo do índice de refração» | 🟧 [1] $n_{lim}$: a calcular. | Procuramos a fronteira entre transmissão para o ar e reflexão interna total. |
| «totalmente refletido no ponto B» | Reflexão interna total na parede lateral; ângulo interno $\beta$ e ângulo crítico $\theta_c$. | Justifica a fórmula do ângulo crítico e a condição angular. |
| Figura: faces superior e lateral perpendiculares | ✅ (3) Ângulo entre as normais: $90^\circ$. | Permite relacionar os ângulos internos por geometria. |

**Conceitos:** a normal é uma reta perpendicular à interface; a refração é a mudança de direção associada à passagem entre meios; a reflexão interna total ocorre quando não há raio propagante transmitido para o segundo meio e o ângulo incidente ultrapassa o ângulo crítico. O índice de refração é adimensional.

### Referências às sebentas

- `Aulas_8_9.pdf`, página PDF 8, diapositivos 29–30: reflexão, refração e Lei de Snell.
- Página PDF 8, diapositivos 31–32: índice de refração e aproximação/afastamento da normal.
- Página PDF 9, diapositivos 33–35: Lei de Snell, reflexão interna total e ângulo crítico. O diapositivo 35 explicita que no limite o ângulo transmitido é 90° e que a condição pressupõe índice incidente superior ao transmitido.
- `Formulário.pdf`, página 2: todas as fórmulas físicas utilizadas abaixo e $n_{ar}=1$.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | O meio exterior à face lateral em B também é ar. | A figura identifica ar fora do bloco e não indica outro meio. | Fixar o índice transmitido em B. |
| (Y) | Vidro homogéneo e isotrópico, com interfaces planas e modelo de ótica geométrica. | É o modelo representado pela figura; não há dados de variações do índice. | Aplicar Snell e conservar a direção do raio entre A e B. |
| (Z) | Procuramos o limiar crítico, com igualdade angular, distinguindo-o da reflexão interna total estrita. | O enunciado pede o valor mínimo; a igualdade define a fronteira física. | Encontrar o índice-limite e escrever a desigualdade correta. |

Não são necessárias dimensões do vidro nem velocidade ou frequência da luz. A figura estabelece a incidência em B; não se deduz uma dimensão a partir dela. Se o meio lateral não fosse ar, o resultado mudaria.

## 4. Fórmulas do formulário, SI e aplicação

### F1 — Lei de Snell (p. 2)

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

Justificação: ✅ (1), (2), passagem ar–vidro; hipóteses (X), (Y) conforme a interface.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1$ | Índice do meio incidente | 1 (adimensional) |
| $n_2$ | Índice do meio transmitido | 1 |
| $\theta_{incidente}$ | Ângulo com a normal incidente | rad |
| $\theta_{refratado}$ | Ângulo com a normal transmitida | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_1$ | 1 | 1 | 1, ✅ (1), formulário p. 2 |
| $n_2=n$ | 1 | 1 | 🟧 [1] a calcular |
| $\theta_{incidente}=\theta_A$ | rad | ° | 45°, ✅ (2) |
| $\theta_{refratado}=\alpha$ | rad | ° | 🟧 [2] a calcular; eliminado na dedução de [1] |

### F2 — Ângulo crítico (p. 2)

$$\theta_{critico}=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

Justificação: «totalmente refletido no ponto B»; hipóteses (X), (Y), (Z). Exige $n_{incidente}>n_{transmitido}$, conforme a sebenta, p. 9, diapositivo 35.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\theta_c$ | Ângulo crítico | rad |
| $n_{transmitido}$ | Índice do meio exterior em B | 1 |
| $n_{incidente}$ | Índice do vidro em B | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\theta_c$ | rad | ° | 🟧 [4] a calcular; eliminado na dedução de [1] |
| $n_{transmitido}$ | 1 | 1 | 1, (X), formulário p. 2 |
| $n_{incidente}=n$ | 1 | 1 | 🟧 [1] a calcular |

### Relações matemáticas auxiliares (não são novas fórmulas físicas)

Pela perpendicularidade das normais, ✅ (3), e pelo percurso retilíneo em (Y):

$$\alpha+\beta=90^\circ$$

$$\sin\beta=\cos\alpha,\qquad \sin^2\alpha+\cos^2\alpha=1$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\alpha$ | Ângulo refratado em A com a vertical | rad |
| $\beta$ | Ângulo incidente em B com a horizontal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\alpha$ | rad | ° | 🟧 [2] a calcular |
| $\beta$ | rad | ° | 🟧 [3] a calcular |
| Ângulo reto | rad | ° | 90°, ✅ (3) |

Usamos graus porque o enunciado os utiliza; a calculadora deve estar em DEG. A conversão SI seria $45\pi/180=\pi/4$ rad e $90\pi/180=\pi/2$ rad. Não se misturam graus e radianos.

## 5. Tabelas por meio e interface

### Ar

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Índice | $n_{ar}$ | ✅ (1), formulário p. 2 | Nenhuma | 1 |
| Incidência em A | $\theta_A$ | ✅ (2) | $45\pi/180$ rad; escolhemos graus | 45° |
| Índice exterior em B | $n_{ext}$ | (X) | Mesmo meio: ar | 1 |

### Vidro

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Índice-limite | $n_{lim}$ | 🟧 [1] | Dedução de F1 e F2 | a calcular |
| Refração em A | $\alpha$ | 🟧 [2] | F1 | a calcular |
| Incidência em B | $\beta$ | 🟧 [3] | Geometria | a calcular |
| Ângulo crítico | $\theta_c$ | 🟧 [4] | F2 | a calcular |

### Conjunto de interfaces A e B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Ângulo entre normais | — | ✅ (3) | $90\pi/180$ rad | 90° |
| Condição-limite | $\beta=\theta_c$ | (Z) | Igualdade no limiar | Simbólica |

## 6. Resolução passo a passo

### Alínea única — 🟧 [1] Calcular o índice-limite do vidro

**Objetivo:** encontrar o menor índice que delimita o regime de reflexão interna total em B. Primeiro resolvemos simbolicamente, pois os ângulos internos não são fornecidos.

**Fórmulas originais:** F1 e F2, formulário p. 2.

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

$$\theta_c=\sin^{-1}(n_{transmitido}/n_{incidente})$$

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_1=n_{ar}$ em A | 1 | 1, ✅ (1) |
| $n_2=n$ em A | 1 | a calcular [1] |
| $\theta_{incidente}=\theta_A$ | ° | 45°, ✅ (2) |
| $\theta_{refratado}=\alpha$ | ° | a calcular [2], eliminado |
| $n_{transmitido}$ em B | 1 | 1, (X) |
| $n_{incidente}$ em B | 1 | $n$, a calcular [1] |
| $\theta_c$ | ° | a calcular [4], eliminado |
| $\beta$ | ° | a calcular [3], eliminado |

**Substituição e cálculos**

Em A, a luz entra do ar no vidro:

$$1\sin45^\circ=n\sin\alpha$$

$$\sin\alpha=\frac{\sin45^\circ}{n}$$

Em B, o vidro é o meio incidente e o ar o transmitido. No caso-limite, (Z), $\beta=\theta_c$:

$$\sin\beta=\sin\theta_c=\frac{1}{n}$$

Mas, por geometria, ✅ (3):

$$\beta=90^\circ-\alpha$$

$$\sin\beta=\cos\alpha$$

Logo:

$$\cos\alpha=\frac{1}{n}$$

Agora usamos a identidade trigonométrica (não uma fórmula física adicional):

$$\sin^2\alpha+\cos^2\alpha=1$$

Substituindo as duas relações obtidas:

$$\left(\frac{\sin45^\circ}{n}\right)^2+\left(\frac{1}{n}\right)^2=1$$

$$\frac{\sin^245^\circ+1}{n^2}=1$$

$$n^2=\sin^245^\circ+1$$

$$n^2=0,5+1=1,5$$

Como um índice positivo é o que corresponde ao modelo de vidro utilizado:

$$n_{lim}=\sqrt{1,5}=1,224744871391589\ldots$$

**Resultado [1]:** $n_{lim}\approx1,22$ (adimensional). É o limiar, e não um valor arredondado que garanta sozinho a reflexão interna total.

**Condição física:** para reflexão interna total estrita, $\beta>\theta_c$. Como os ângulos estão entre 0° e 90° no modelo considerado, isso equivale a $\sin\beta>1/n$. Usando $\sin\beta=\cos\alpha$ e a relação de Snell em A:

$$1-\frac{\sin^245^\circ}{n^2}>\frac{1}{n^2}$$

$$n^2>1,5\quad\Rightarrow\quad n>\sqrt{1,5}$$

Na igualdade, o raio transmitido está no limite rasante à interface, a 90° da normal (sebenta p. 9, diapositivo 35). O professor usa o valor-limite como resposta ao pedido de mínimo. Não há mínimo atingido para a desigualdade estrita: existe um ínfimo.

**Resposta da alínea:** $\boxed{n_{lim}=1,224744871\ldots\approx1,22}$, com $n>1,224744871\ldots$ para reflexão interna total estrita. Coincide com a resposta fornecida (1,22). Se o índice for escolhido em incrementos de 0,01, 1,23 é o primeiro que satisfaz a desigualdade, mas o problema não exige essa discretização.

**Ligação:** verificamos o resultado através dos ângulos internos no caso-limite, sem os arredondar antecipadamente.

## 7. Verificação e interpretação

### 🟧 [2] Calcular o ângulo refratado em A

**Fórmula original:** F1, formulário p. 2.

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_1$ | 1 | 1, ✅ (1) |
| $n_2$ | 1 | $\sqrt{1,5}$, [1] |
| $\theta_{incidente}$ | ° | 45°, ✅ (2) |
| $\alpha$ | ° | a calcular [2] |

$$\alpha=\sin^{-1}\left(\frac{1\sin45^\circ}{\sqrt{1,5}}\right)$$

$$\alpha=\sin^{-1}(0,577350269\ldots)=35,264389683\ldots^\circ$$

**Resultado [2]:** $\alpha\approx35,26^\circ$. O raio aproxima-se da normal ao entrar no meio de índice maior, de acordo com a sebenta p. 8, diapositivo 31.

**Ligação:** calcular a incidência na face lateral.

### 🟧 [3] Calcular o ângulo incidente em B

**Relação geométrica:** $\alpha+\beta=90^\circ$, ✅ (3), (Y).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\alpha$ | ° | 35,264389683…°, [2] |
| $\beta$ | ° | a calcular [3] |
| Ângulo reto | ° | 90°, ✅ (3) |

$$\beta=90^\circ-35,264389683\ldots^\circ$$

$$\beta=54,735610317\ldots^\circ$$

**Resultado [3]:** $\beta\approx54,74^\circ$.

**Ligação:** comparar com o ângulo crítico.

### 🟧 [4] Calcular o ângulo crítico em B

**Fórmula original:** F2, formulário p. 2.

$$\theta_c=\sin^{-1}(n_{transmitido}/n_{incidente})$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_{transmitido}$ | 1 | 1, (X) |
| $n_{incidente}$ | 1 | $\sqrt{1,5}$, [1] |
| $\theta_c$ | ° | a calcular [4] |

$$\theta_c=\sin^{-1}\left(\frac{1}{\sqrt{1,5}}\right)$$

$$\theta_c=\sin^{-1}(0,816496581\ldots)=54,735610317\ldots^\circ$$

**Resultado [4]:** $\theta_c\approx54,74^\circ$.

**Verificação:** [3] = [4], exatamente no limiar. Índices e razões trigonométricas são adimensionais; os argumentos do arco-seno pertencem a [0,1]. O sentido refletido desenhado mantém a componente vertical descendente e inverte a componente horizontal, conforme a lei da reflexão (formulário p. 2), porque a normal lateral é horizontal. O vidro deve ter índice superior ao do ar, condição satisfeita no limiar.

### Limitação se o exterior lateral não for ar

Se o índice exterior fosse $n_{ext}$, a mesma dedução daria $n_{lim}^2=n_{ar}^2\sin^245^\circ+n_{ext}^2$. Trata-se de uma dedução das mesmas fórmulas, não de uma fórmula física nova. Sem o valor de $n_{ext}$ não existiria uma resposta numérica única. Com (X), recuperamos o resultado calculado.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «incide num vidro», «totalmente refletido»: refração e reflexão interna total. |
| Fórmulas? | Snell para a passagem em A; ângulo crítico para a condição em B, ambas p. 2 do formulário. |
| Hipóteses? | Ar nas duas faces, vidro homogéneo, interfaces planas e cálculo do limiar. |
| Resposta? | $n_{lim}=\sqrt{1,5}\approx1,22$; condição estrita $n>\sqrt{1,5}$. |
| O que memorizar? | Medir os ângulos relativamente à normal local, relacionar as normais por geometria, não confundir o ângulo incidente em A com o de B e distinguir limiar de desigualdade. |

## 9. Entrega e visualização

O Markdown e o PNG estão na mesma pasta dentro do ZIP. Extrair ambos, abrir este ficheiro no VS Code e premir `Ctrl + Shift + V`. O caminho da imagem é relativo. A pré-visualização na instalação local do VS Code não foi testada.
