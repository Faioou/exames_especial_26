![alt text](image-11.png)
![alt text](image-10.png)

O desenho mostra a onda a passar do meio 1 para o meio 2. As setas indicam o sentido de propagação dado na figura; a linha tracejada é a normal. Não representa distâncias à escala. As etiquetas laranja identificam as grandezas a calcular.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma onda de frequência 2,0×10⁴ Hz» | ✅ (1) $f_1=2,0\times10^4\,\mathrm{Hz}$ | Frequência necessária para relacionar velocidade e comprimento de onda. |
| «propaga-se no meio 1 com uma velocidade de 1,0×10³ m/s» | ✅ (2) $v_1=1,0\times10^3\,\mathrm{m/s}$ | Velocidade incidente; permite obter a velocidade no meio 2 pela relação de Snell. |
| «passa para o meio 2 como se mostra na figura» | ✅ (3) $\theta_1=40^\circ$ com a normal | Há refração; aplica-se Snell. |
| Figura: «30°» | ✅ (4) $\beta=30^\circ$ com a superfície no meio 2 | É necessário obter o ângulo com a normal antes de aplicar Snell. |
| «Qual a relação entre os índices de refração dos dois meios?» | a) 🟧 [2] $n_2/n_1$ a calcular | Snell permite determinar uma razão sem conhecer os índices absolutos. |
| «Calcule o ângulo crítico para esta onda.» | b) 🟧 [3] $\theta_c$ a calcular | Usar a expressão do ângulo crítico, depois de verificar a ordem dos índices. |
| «Determine o comprimento de onda quando a onda se propaga no meio 2.» | c) 🟧 [5] $\lambda_2$ a calcular | É necessário obter primeiro $v_2$ [4] e utilizar a conservação da frequência. |

**Conceitos:** a normal é a reta perpendicular à interface. Refração é a mudança de direção da onda ao atravessar uma interface, associada à mudança de velocidade. O índice relativo compara os dois meios. O ângulo crítico é o ângulo de incidência para o qual a onda refratada é tangente à interface.

## 2. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Interface plana e meios homogéneos e isotrópicos no modelo de raios | Figura com interface reta e trajetórias retilíneas | Aplicação de Snell e geometria dos ângulos |
| (Y) | Interface estacionária e frequência conservada | Modelo de refração da sebenta, p. 8, diap. 32 | $f_2=f_1$ |
| (Z) | Usa-se o modelo de refração e reflexão total da sebenta para a onda do enunciado | O exercício pede explicitamente índices relativos e ângulo crítico | Aplicação das relações de Snell e do ângulo crítico |

Não se conhece a natureza da onda nem os índices absolutos. Não se deve assumir que é luz ou atribuir-lhe a velocidade da luz no vácuo. A razão dos índices basta. O modelo não determina amplitudes ou energia refletida.

### Confirmação nas fontes do professor

- `Aulas_8_9.pdf`, p. 3, diap. 10: comprimento de onda e frequência.
- `Aulas_8_9.pdf`, p. 8, diap. 29–30: reflexão e refração; relação dos senos com as velocidades.
- `Aulas_8_9.pdf`, p. 8, diap. 31–32: afastamento da normal quando o índice diminui; relação geral $v=f\lambda$ e conservação da frequência.
- `Aulas_8_9.pdf`, p. 9, diap. 33–35: Lei de Snell, ângulo crítico e reflexão interna total.
- `Formulário.pdf`, p. 1: $c=\lambda f$; p. 2: $n=c/v$, Lei de Snell e ângulo crítico.

## 3. Fórmulas, justificação e unidades SI

### F1 — Lei de Snell (Formulário, p. 2)

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

Justificação: ✅ (3), ✅ (4), passagem entre meios; (X), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1,n_2$ | Índices dos meios | 1 (adimensional) |
| $\theta_{incidente},\theta_{refratado}$ | Ângulos com a normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1,n_2$ | 1 | 1 | Individuais indeterminados; razão [2] a calcular |
| $\theta_{incidente}$ | rad | ° | 40°, ✅ (3) |
| $\theta_{refratado}$ | rad | ° | [1] a calcular a partir de ✅ (4) |

### F2 — Ângulo crítico (Formulário, p. 2)

$$\theta_{crítico}=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

Justificação: pedido da alínea b); ✅ (3), (4) permitem determinar a razão [2]. Hipóteses (X), (Z); só aplicável quando $n_{incidente}>n_{transmitido}$.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\theta_{crítico}$ | Ângulo crítico | rad |
| $n_{transmitido},n_{incidente}$ | Índices dos meios de transmissão e incidência | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\theta_{crítico}$ | rad | ° | [3] a calcular |
| $n_{transmitido},n_{incidente}$ | 1 | 1 | Absolutos indeterminados; razão [2] a calcular |

### F3 — Índice e velocidade (Formulário, p. 2)

$$n=\frac{c}{v}$$

A fórmula do formulário é apresentada para luz. Ao dividir duas expressões com a mesma velocidade de referência, esta cancela-se: $n_2/n_1=v_1/v_2$. Para a onda não especificada, a validade desta relação relativa é confirmada diretamente pela sebenta, p. 8, diap. 30: $\sin\theta_1/\sin\theta_2=v_1/v_2$. Não atribuímos um valor a $c$ para esta onda. Justificação: ✅ (2), (3), (4); (X), (Z).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $n$ | Índice | 1 |
| $c$ | Velocidade de referência na expressão ótica | m/s |
| $v$ | Velocidade no meio | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1,n_2$ | 1 | 1 | Razão [2] a calcular |
| $c$ | m/s | m/s | Cancela-se; não substituído |
| $v_1$ | m/s | m/s | $1,0\times10^3$, ✅ (2) |
| $v_2$ | m/s | m/s | [4] a calcular |

### F4 — Relação ondulatória (Formulário, p. 1)

$$c=\lambda f$$

O formulário apresenta a expressão para luz no vácuo. A sebenta, p. 8, diap. 32, explicita a sua forma geral para qualquer onda: $v=f\lambda$. Esta é a generalização autorizada pelo material do professor, não uma fórmula externa. Justificação: ✅ (1), (2) e pedido c); (Y), (Z).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $c$ | Velocidade da luz no vácuo na expressão original | m/s |
| $v$ | Velocidade da onda no meio | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz = s⁻¹ |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | — | Não usado numericamente |
| $v_2$ | m/s | m/s | [4] a calcular |
| $\lambda_2$ | m | m | [5] a calcular |
| $f_2$ | Hz | Hz | $f_1=2,0\times10^4$, ✅ (1), (Y) |

## 4. Inventário por meio e interface

### Meio 1 — incidente

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência | $f_1$ | ✅ (1) | Já em SI | $2,0\times10^4$ Hz |
| Velocidade | $v_1$ | ✅ (2) | Já em SI | $1,0\times10^3$ m/s |
| Ângulo | $\theta_1$ | ✅ (3) | $40\pi/180$ rad; calculadora DEG | 40° |
| Índice | $n_1$ | Não dado | — | Indeterminado individualmente |

### Meio 2 — transmitido

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência | $f_2$ | ✅ (1), (Y) | $f_2=f_1$ | $2,0\times10^4$ Hz |
| Índice | $n_2$ | Não dado | — | Indeterminado individualmente |
| Ângulo com superfície | $\beta$ | ✅ (4) | $30\pi/180$ rad | 30° |
| Ângulo com normal | $\theta_2$ | ✅ (4) | Geometria [1] | A calcular |
| Velocidade | $v_2$ | ✅ (2), [2] | [4] | A calcular |
| Comprimento de onda | $\lambda_2$ | ✅ (1), [4] | [5] | A calcular |

### Interface e conjunto dos meios

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ângulo reto | $\gamma$ | Definição de normal, (X) | $\pi/2$ rad | 90° |
| Índice relativo | $q=n_2/n_1$ | ✅ (3), (4) | Snell [2] | A calcular |
| Ângulo crítico | $\theta_c$ | [2] | F2 [3] | A calcular |

## 5. Resolução — alínea a)

### 🟧 [1] Determinar o ângulo de refração

**Fórmula:** relação geométrica (não é uma fórmula física adicional):

$$\theta_2+\beta=\gamma\quad\Rightarrow\quad\theta_2=\gamma-\beta$$

A normal forma 90° com a interface (X). O ângulo de 30° está entre a onda refratada e a interface, não a normal.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\theta_2$ | rad | ° | [1] a calcular |
| $\beta$ | rad | ° | 30°, ✅ (4) |
| $\gamma$ | rad | ° | 90°, geometria (X) |

**Substituição e cálculo:**

$$\theta_2=90^\circ-30^\circ=60^\circ$$

**Resultado [1]:** $\boxed{\theta_2=60^\circ}$.

A onda afasta-se da normal ao passar para o meio 2. Vamos quantificar a relação dos índices.

### 🟧 [2] Determinar a relação entre os índices

**Fórmula original — F1, Formulário p. 2:**

$$n_1\sin\theta_1=n_2\sin\theta_2$$

Justificação: ✅ (3), (4), [1]; (X), (Z). Dividimos ambos os membros por $n_1\sin\theta_2$:

$$\frac{n_2}{n_1}=\frac{\sin\theta_1}{\sin\theta_2}$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1,n_2$ | 1 | 1 | Desconhecidos individualmente |
| $n_2/n_1$ | 1 | 1 | [2] a calcular |
| $\theta_1$ | rad | ° | 40°, ✅ (3) |
| $\theta_2$ | rad | ° | 60°, [1] |

**Substituição e cálculo (modo DEG):**

$$\frac{n_2}{n_1}=\frac{\sin40^\circ}{\sin60^\circ}=\frac{0,6427876097}{0,8660254038}=0,74222719897$$

**Resultado [2] e resposta a):**

$$\boxed{\frac{n_2}{n_1}\approx0,74}$$

A razão inversa, se pedida, é $n_1/n_2\approx1,3473$. Como a razão [2] é inferior a 1, $n_2<n_1$. A resposta do professor (0,74) coincide. Esta ordem dos índices permite calcular o ângulo crítico para incidência do meio 1 para o meio 2.

## 6. Resolução — alínea b)

### 🟧 [3] Calcular o ângulo crítico

**Fórmula original — F2, Formulário p. 2:**

$$\theta_c=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

Justificação: alínea b), [2], (X), (Z). A condição $n_1>n_2$ foi confirmada no passo anterior. Na situação crítica, $\theta_2=90^\circ$. A partir de F1, $n_1\sin\theta_c=n_2\sin90^\circ=n_2$, logo a expressão anterior. Não confundir o ângulo crítico com o ângulo refratado de 60° da situação inicial.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_{incidente}$ | 1 | 1 | $n_1$, absoluto indeterminado |
| $n_{transmitido}$ | 1 | 1 | $n_2$, absoluto indeterminado |
| $n_2/n_1$ | 1 | 1 | 0,74222719897, [2] |
| $\theta_c$ | rad | ° | [3] a calcular |
| $\theta_2$ na situação crítica | rad | ° | 90°, definição da situação limite |

**Substituição e cálculo:**

$$\theta_c=\sin^{-1}(0,74222719897)=47,92148593^\circ$$

**Resultado [3] e resposta b):**

$$\boxed{\theta_c\approx48^\circ}$$

Coincide com o professor. Se $\theta_i>\theta_c$, ocorre reflexão interna total no modelo adotado. Na figura, $40^\circ<\theta_c$, pelo que existe onda refratada. O ângulo crítico não é necessário numericamente na alínea c); reutilizaremos [2].

## 7. Resolução — alínea c)

### 🟧 [4] Calcular a velocidade no meio 2

**Fórmula original — F3, Formulário p. 2:** $n=c/v$; relação relativa confirmada na sebenta p. 8, diap. 30.

Dividindo as expressões dos índices, com a mesma referência:

$$\frac{n_2}{n_1}=\frac{c/v_2}{c/v_1}=\frac{v_1}{v_2}\quad\Rightarrow\quad v_2=\frac{v_1}{n_2/n_1}$$

Para esta onda genérica, a sebenta confirma diretamente $v_1/v_2=\sin\theta_1/\sin\theta_2$, pelo que não é necessário pressupor luz. Justificação: ✅ (2), [2], (X), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1,n_2$ | 1 | 1 | Absolutos indeterminados |
| $n_2/n_1$ | 1 | 1 | 0,74222719897, [2] |
| $c$ | m/s | — | Referência cancelada, sem valor atribuído |
| $v_1$ | m/s | m/s | $1,0\times10^3$, ✅ (2) |
| $v_2$ | m/s | m/s | [4] a calcular |

**Substituição e cálculo:**

$$v_2=\frac{1,0\times10^3\,\mathrm{m/s}}{0,74222719897}=1347,29635533\,\mathrm{m/s}$$

**Resultado [4]:** $\boxed{v_2\approx1,347296\times10^3\,\mathrm{m/s}}$.

A onda é mais rápida no meio 2, em concordância com o afastamento da normal. Vamos obter o comprimento de onda.

### 🟧 [5] Calcular o comprimento de onda no meio 2

**Fórmula original — F4, Formulário p. 1:** $c=\lambda f$. Generalização explícita da sebenta, p. 8, diap. 32: $v=f\lambda$. No meio 2:

$$v_2=f_2\lambda_2\quad\Rightarrow\quad\lambda_2=\frac{v_2}{f_2}$$

Justificação: ✅ (1), [4], (Y), (Z). A frequência não se altera ao passar pela interface, pelo que $f_2=f_1$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | — | Símbolo da fórmula ótica original; não usado numericamente |
| $v_2$ | m/s | m/s | 1347,29635533, [4] |
| $f_2$ | Hz | Hz | $2,0\times10^4$, ✅ (1), (Y) |
| $\lambda_2$ | m | m | [5] a calcular |

**Substituição e cálculo:**

$$\lambda_2=\frac{1347,29635533\,\mathrm{m/s}}{2,0\times10^4\,\mathrm{s^{-1}}}$$

$$\lambda_2=0,06736481777\,\mathrm m=6,736481777\times10^{-2}\,\mathrm m$$

**Resultado [5] e resposta c):**

$$\boxed{\lambda_2\approx6,74\times10^{-2}\,\mathrm m}$$

Com dois algarismos significativos (dados do enunciado), $\lambda_2\approx6,7\times10^{-2}\,\mathrm m$. Apresentamos também três algarismos para comparar com o professor.

O professor apresenta $6,75\times10^{-2}$ m. Se arredondarmos primeiro [2] para 0,74, obtemos $v_2=1000/0,74=1351,351\,\mathrm{m/s}$ e $\lambda_2=0,0675676\,\mathrm m$; se arredondarmos a velocidade para 1350 m/s (também obtida arredondando [4]), então $1350/20000=0,0675\,\mathrm m$. Esta é uma explicação possível da diferença, não uma confirmação da metodologia do professor. Mantivemos a precisão até ao final.

## 8. Verificação física e dimensional

- Snell: índices e senos são adimensionais; $n_2/n_1$ não tem unidade.
- Ângulos: usar DEG para os valores em graus; o SI utiliza radianos.
- Ângulo crítico: a razão 0,7422 pertence ao domínio do arco seno e é inferior a 1; $40^\circ<47,9215^\circ<90^\circ$.
- Velocidade: dividir m/s por um número adimensional mantém m/s.
- Comprimento de onda: $(\mathrm{m/s})/(\mathrm{s^{-1}})=\mathrm m$.
- A frequência é conservada. A velocidade aumenta no meio 2 e, portanto, o comprimento de onda aumenta também (comparando $v_1/f_1$ com [5]).
- Não determinámos índices absolutos nem a natureza da onda porque não são fornecidos. A representação geométrica e as relações são as do modelo da sebenta.

| Alínea | Resultado | Professor | Comparação |
|---|---|---|---|
| a) | 0,74 | 0,74 | Coincide |
| b) | 48° | 48° | Coincide |
| c) | $6,74\times10^{-2}$ m | $6,75\times10^{-2}$ m | Pequena diferença compatível com arredondamento intermédio |

## 9. Resumo para o exame

**Matéria?** «passa para o meio 2» → refração; «ângulo crítico» → reflexão interna total; «frequência», «velocidade» e «comprimento de onda» → propagação ondulatória.

**Fórmulas?** Snell e ângulo crítico (Formulário p. 2); índice e velocidade (p. 2), usados apenas na relação relativa confirmada na sebenta; relação ondulatória (p. 1), na forma geral da sebenta p. 8, diap. 32.

**Hipóteses?** (X) geometria de raios em meios homogéneos, (Y) interface estacionária e frequência conservada, (Z) modelo de refração da sebenta.

**Respostas por alínea?** a) $n_2/n_1=0,74$; b) $\theta_c\approx48^\circ$; c) $\lambda_2\approx6,74\times10^{-2}\,\mathrm m$.

**O que memorizar?** Os ângulos de Snell são medidos com a normal; um ângulo indicado com a superfície exige complemento. A frequência mantém-se na refração. O ângulo crítico só existe na passagem de maior para menor índice. Conservar a precisão durante os cálculos e arredondar no final.

## 10. Entrega e visualização

O ZIP contém este Markdown e `Esquema_Exercicio_13.png`. Extrair ambos para a mesma pasta e abrir o Markdown no VS Code (`Ctrl + Shift + V`). Ativar a renderização de matemática na pré-visualização se necessário.
