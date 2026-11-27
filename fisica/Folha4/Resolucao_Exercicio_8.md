![alt text](image-21.png)
![alt text](image-20.png)

> Objetivo: determinar a fração da intensidade inicial que emerge do sistema. O desenho apresenta os eixos de transmissão vistos de frente, num plano perpendicular à propagação. Não está à escala.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado / figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «o campo elétrico oscila verticalmente» | A polarização descreve a orientação da oscilação de E | O eixo de transmissão determina a componente que passa |
| «uma polarização aleatória»; figura (b) | ✅ (1) Luz inicial não polarizada, intensidade $I_0$ em W/m², valor numérico não fornecido | É necessário calcular a média angular da Lei de Malus no primeiro filtro |
| «3 polarizadores dispostos perpendicularmente à direção de propagação da luz neles incidente» | ✅ (2) Três filtros em sequência, planos transversais ao raio | A saída de cada filtro é a entrada do seguinte; aplicar Malus sucessivamente |
| Figura (c): seta vertical | ✅ (3) Eixo de P1: vertical, $\gamma_1=90^\circ$ em relação a x | A luz que sai de P1 fica verticalmente polarizada |
| Figura (d): «60°» | ✅ (4) Eixo de P2 a $60^\circ$ da vertical | Determina o ângulo entre E que sai de P1 e o eixo P2 |
| Figura (e): seta horizontal | ✅ (5) Eixo de P3: horizontal, $\gamma_3=0^\circ$ relativamente a x | O ângulo entre P2 e P3 é complementar do ângulo entre P1 e P2 |
| «Qual a fração de luz inicial $I_0$ que emerge do sistema?» | 🟧 [6] $F=I_3/I_0$, a calcular | Dividir a intensidade final pela inicial; não é necessário conhecer $I_0$ numericamente |

### Conceitos novos e confirmação na sebenta

- **Polarização:** orientação da oscilação do campo elétrico, e não orientação do percurso da luz. `Aulas_8_9.pdf`, página PDF 6, diapositivo 24.
- **Polarizador:** transmite a componente do campo elétrico paralela ao seu eixo. `Aulas_8_9.pdf`, página PDF 7, diapositivo 25.
- **Intensidade transmitida:** a página PDF 7, diapositivo 27, distingue a regra da metade (luz não polarizada) da Lei de Malus (luz polarizada). A regra da metade será deduzida da fórmula do formulário, não usada como fórmula física independente.
- Não confundir intensidade (W/m²) com amplitude do campo elétrico (V/m). A intensidade depende do quadrado da projeção do campo, conforme a Lei de Malus.

## 3. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Polarizadores ideais, sem perdas adicionais na componente transmitida | Não são fornecidos coeficientes de absorção, transmissão ou reflexão | Aplicação ideal da Lei de Malus |
| (Y) | Luz inicial não polarizada, com distribuição uniforme de orientações no plano transversal | Texto sobre polarização aleatória e figura (b) | Média angular no primeiro polarizador |
| (Z) | Não existem elementos entre filtros que alterem a polarização ou a intensidade | A figura mostra apenas três polarizadores consecutivos | Igualar intensidade de saída à intensidade incidente seguinte |
| (W) | O feixe inicial tem intensidade positiva, $I_0>0$ | O enunciado refere luz incidente | Permitir a divisão por $I_0$ |

A leitura dos eixos é feita no plano transversal, não através da inclinação aparente dos discos em perspetiva. Os eixos são retas sem sentido privilegiado: uma orientação e a sua oposta descrevem a mesma polarização linear. O desenho original foi simplificado para evidenciar isto.

## 4. Fórmula física original do formulário e unidades

### 4.1 Lei de Malus — Formulário.pdf, página 2

$$I_{\mathrm{transmitido}}=I_{\mathrm{incidente}}\cos^2\theta$$

Justificação: ✅ (2) filtros sucessivos; ✅ (3), (4), (5) orientações dos eixos. A fórmula relaciona a intensidade incidente polarizada e a transmitida com o ângulo entre o campo elétrico incidente e o eixo de transmissão. Hipóteses (X), (Z). Para o primeiro filtro é preciso calcular a média sobre as orientações, com (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_{\mathrm{transmitido}}$ | Intensidade após o filtro | W/m² |
| $I_{\mathrm{incidente}}$ | Intensidade que chega ao filtro | W/m² |
| $\theta$ | Ângulo entre E incidente e eixo de transmissão | rad |

### 4.2 Aplicação da fórmula a cada filtro (antes de calcular)

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I_{inc}$ em P1 | W/m² | W/m² | $I_0$, ✅ (1), numérico indeterminado |
| $\theta$ em P1 | rad | rad | Variável aleatória em $[0,\pi)$, (Y) |
| $I_{trans}$ em P1 | W/m² | W/m² | $I_1$, 🟧 [1], a calcular |
| $I_{inc}$ em P2 | W/m² | W/m² | $I_1$, [1], a calcular |
| $\theta$ em P2 | rad | ° | $\Delta\theta_{12}$, 🟧 [2], a identificar por ✅ (3), (4) |
| $I_{trans}$ em P2 | W/m² | W/m² | $I_2$, 🟧 [3], a calcular |
| $I_{inc}$ em P3 | W/m² | W/m² | $I_2$, [3], a calcular |
| $\theta$ em P3 | rad | ° | $\Delta\theta_{23}$, 🟧 [4], a calcular |
| $I_{trans}$ em P3 | W/m² | W/m² | $I_3$, 🟧 [5], a calcular |

Os graus são utilizados nas contas trigonométricas por conveniência, com a calculadora em DEG; $180^\circ=\pi$ rad. A média angular analítica será feita em radianos. A fração $F$ é adimensional (unidades de intensidade cancelam-se).

## 5. Tabelas por objeto e região (estado inicial)

### Luz incidente

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Intensidade | $I_0$ | ✅ (1) | Manter simbólico | $I_0$ W/m² (se $I_0$ for expresso numericamente em SI) |
| Orientação de E | $\theta$ | ✅ (1), (Y) | Considerar todas as orientações | Aleatória |

### Polarizador P1

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Eixo | $\gamma_1$ | ✅ (3), vertical | $90^\circ\times\pi/180^\circ$ | $\pi/2$ rad |
| Intensidade de saída | $I_1$ | [1] | Média de Malus | A calcular |

### Polarizador P2

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Inclinação à vertical | $\delta$ | ✅ (4), 60° | $60^\circ\times\pi/180^\circ$ | $\pi/3$ rad |
| Ângulo entre eixos | $\Delta\theta_{12}$ | [2] | Leitura da figura | A identificar |
| Intensidade de entrada | $I_1$ | [1], (Z) | Reutilizar saída de P1 | A calcular |
| Intensidade de saída | $I_2$ | [3] | Malus | A calcular |

### Polarizador P3

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Eixo | $\gamma_3$ | ✅ (5), horizontal | $0^\circ\times\pi/180^\circ$ | 0 rad |
| Ângulo entre eixos | $\Delta\theta_{23}$ | [4] | Complementar de 60° | A calcular |
| Intensidade de entrada | $I_2$ | [3], (Z) | Reutilizar saída de P2 | A calcular |
| Intensidade de saída | $I_3$ | [5] | Malus | A calcular |

### Sistema completo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Fração transmitida | $F$ | [6] | $I_3/I_0$ | A calcular |

## 6. Resolução — fórmula primeiro em cada conta

### 🟧 [1] Intensidade após o primeiro polarizador

**Objetivo:** obter $I_1$, sabendo que a luz inicial não é polarizada.

**Fórmula original — Formulário.pdf, p. 2:**

$$I_{\mathrm{transmitido}}=I_{\mathrm{incidente}}\cos^2\theta$$

Justificação: ✅ (1), (2), (3); hipóteses (X), (Y). A luz não polarizada não tem um único ângulo fixo. É incorreto escolher simplesmente $\theta=0^\circ$ ou $90^\circ$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_{incidente}$ | W/m² | W/m² | $I_0$ ✅ (1), simbólico |
| $\theta$ | rad | rad | Variável em $[0,\pi)$, (Y) |
| $I_{transmitido}$ | W/m² | W/m² | Para cada orientação: $I_0\cos^2\theta$, antes da média |
| $I_1$ | W/m² | W/m² | [1], a calcular |

**Substituição e dedução matemática da média:**

$$I_1=I_0\left\langle\cos^2\theta\right\rangle$$

A média é feita sobre todas as orientações igualmente prováveis. A identidade trigonométrica $\cos^2\theta=(1+\cos 2\theta)/2$ permite calcular essa média:

$$\left\langle\cos^2\theta\right\rangle=\frac1\pi\int_0^\pi\cos^2\theta\,d\theta$$

$$=\frac1\pi\left[\frac\theta2+\frac{\sin 2\theta}{4}\right]_0^\pi=\frac12$$

Logo:

$$\boxed{I_1=\frac{I_0}{2}=0{,}5I_0}\qquad\text{[1]}$$

Esta é precisamente a regra da metade confirmada na sebenta, p. 7, diapositivo 27. A derivação usa apenas Malus e uma média matemática. Intuitivamente, as componentes horizontal e vertical da luz aleatória têm, em média, intensidades iguais.

**Próximo passo:** a luz que sai de P1 tem E vertical (diapositivo 25); é agora luz linearmente polarizada.

### 🟧 [2] Ângulo entre P1 e P2

**Objetivo:** identificar o ângulo correto para Malus no segundo filtro.

**Relação geométrica:** $\Delta\theta_{12}=\delta$, pois P1 é vertical e a figura mede $\delta$ a partir da vertical. Não se trata de nova fórmula física.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\delta$ | rad | ° | 60°, ✅ (4) |
| $\Delta\theta_{12}$ | rad | ° | [2], a identificar |

**Substituição e resultado:**

$$\boxed{\Delta\theta_{12}=60^\circ=\pi/3\ \mathrm{rad}}\qquad\text{[2]}$$

**Próximo passo:** usar [1] e [2] na Lei de Malus para P2.

### 🟧 [3] Intensidade após o segundo polarizador

**Fórmula original — Formulário.pdf, p. 2:**

$$I_{\mathrm{transmitido}}=I_{\mathrm{incidente}}\cos^2\theta$$

Justificação: ✅ (2), (3), (4), [1], [2]; hipóteses (X), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_{incidente}=I_1$ | W/m² | W/m² | $0{,}5I_0$, [1] |
| $\theta=\Delta\theta_{12}$ | rad | ° | 60°, [2] |
| $I_{transmitido}=I_2$ | W/m² | W/m² | [3], a calcular |

**Substituição e cálculos:**

$$I_2=I_1\cos^2(60^\circ)$$

$$I_2=0{,}5I_0\times(0{,}5)^2$$

$$I_2=0{,}5I_0\times0{,}25$$

$$\boxed{I_2=0{,}125I_0=\frac{I_0}{8}}\qquad\text{[3]}$$

P2 transmite 25% da luz que recebe, ou 12,5% da luz inicial. A luz fica polarizada segundo o eixo de P2.

**Próximo passo:** determinar o ângulo entre o eixo P2 e o eixo horizontal P3.

### 🟧 [4] Ângulo entre P2 e P3

**Relação geométrica:**

$$\Delta\theta_{23}=90^\circ-\Delta\theta_{12}$$

Justificação: ✅ (3), (4), (5); os eixos vertical e horizontal são perpendiculares e o eixo de P2 situa-se, como reta, a 60° da vertical.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| Ângulo reto | rad | ° | 90°, geometria dos eixos (3), (5) |
| $\Delta\theta_{12}$ | rad | ° | 60°, [2] |
| $\Delta\theta_{23}$ | rad | ° | [4], a calcular |

**Substituição e resultado:**

$$\boxed{\Delta\theta_{23}=90^\circ-60^\circ=30^\circ=\pi/6\ \mathrm{rad}}\qquad\text{[4]}$$

**Próximo passo:** aplicar Malus com 30°, não com 60° nem 90°.

### 🟧 [5] Intensidade após o terceiro polarizador

**Fórmula original — Formulário.pdf, p. 2:**

$$I_{\mathrm{transmitido}}=I_{\mathrm{incidente}}\cos^2\theta$$

Justificação: ✅ (2), (4), (5), [3], [4]; hipóteses (X), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_{incidente}=I_2$ | W/m² | W/m² | $0{,}125I_0$, [3] |
| $\theta=\Delta\theta_{23}$ | rad | ° | 30°, [4] |
| $I_{transmitido}=I_3$ | W/m² | W/m² | [5], a calcular |

**Substituição e cálculos:**

$$I_3=I_2\cos^2(30^\circ)$$

$$I_3=0{,}125I_0\left(\frac{\sqrt3}{2}\right)^2$$

$$I_3=0{,}125I_0\times\frac34$$

$$\boxed{I_3=0{,}09375I_0=\frac3{32}I_0}\qquad\text{[5]}$$

A luz final está horizontalmente polarizada. A intensidade continua expressa em função de $I_0$ porque não existe um valor numérico inicial.

**Próximo passo:** dividir pela intensidade inicial para obter a fração pedida.

### 🟧 [6] Fração da luz inicial que emerge

**Relação matemática (definição de fração):**

$$F=\frac{I_3}{I_0}$$

Justificação: «Qual a fração de luz inicial $I_0$ que emerge do sistema?»; hipótese (W).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_3$ | W/m² | W/m² | $0{,}09375I_0$, [5] |
| $I_0$ | W/m² | W/m² | ✅ (1), simbólico e positivo (W) |
| $F$ | 1 (adimensional) | 1 ou % | [6], a calcular |

**Substituição e cálculos:**

$$F=\frac{0{,}09375I_0}{I_0}=0{,}09375$$

$$0{,}09375\times100\%=9{,}375\%$$

**Resposta final do exercício:**

$$\boxed{F=0{,}09375\approx0{,}094=9{,}375\%\text{ (antes de arredondar)}}$$

$$\boxed{I_3\approx0{,}094I_0}$$

A resposta do professor, $0{,}094I_0$, é a intensidade final expressa em função da inicial. A fração propriamente dita é $0{,}09375$, adimensional. Ambas são consistentes.

## 7. Verificação e interpretação física

| Local | Intensidade relativa à inicial | Percentagem inicial | Polarização |
|---|---|---|---|
| Entrada | $I_0$ | 100% | Aleatória |
| Saída P1 [1] | $0{,}5I_0$ | 50% | Vertical |
| Saída P2 [3] | $0{,}125I_0$ | 12,5% | Eixo inclinado |
| Saída P3 [5] | $0{,}09375I_0$ | 9,375% | Horizontal |

- **Unidades:** os fatores trigonométricos não têm dimensão; a intensidade mantém W/m². Na fração, W/m² cancela com W/m².
- **Sinais e conservação:** $I_0\ge I_1\ge I_2\ge I_3\ge0$. A energia não transmitida sai do feixe útil (por absorção ou reflexão, conforme o filtro). Nenhum filtro amplifica a luz.
- **Coerência angular:** os eixos sucessivos fazem 60° e 30°. Não se utiliza 90° diretamente para P3 porque a polarização foi alterada por P2.
- **Teste conceptual:** se retirássemos P2, P1 e P3 seriam cruzados e Malus daria $I_3=(I_0/2)\cos^2 90^\circ=0$. A presença do filtro intermédio permite alguma transmissão; não cria energia.
- **Modelo versus realidade:** os polarizadores reais podem ter perdas adicionais e transmissão residual. Não há dados para quantificar esses efeitos.

## 8. Resumo para o exame

**Matéria?** Polarização e intensidade transmitida; expressões «polarização aleatória», «3 polarizadores» e «fração de luz inicial».

**Fórmulas?** Lei de Malus (Formulário.pdf, p. 2). Para luz não polarizada, deduzir ou reconhecer a média $1/2$, confirmada na sebenta p. 7, diapositivo 27.

**Hipóteses?** Filtros ideais, luz inicial aleatória uniforme, sem elementos adicionais, intensidade inicial positiva.

**Resposta?** $I_3=0{,}09375I_0\approx0{,}094I_0$; fração 0,09375 (9,375%).

**O que memorizar?** O ângulo de Malus é sempre entre a polarização que chega ao filtro e o eixo desse filtro. A cada passagem a polarização passa a seguir o novo eixo. Usar os ângulos sucessivos, não todos relativamente ao primeiro eixo.

## 9. Entrega para VS Code

O PNG e o Markdown devem permanecer na mesma pasta. Abrir o Markdown e premir `Ctrl + Shift + V`. A imagem utiliza caminho relativo e as equações usam delimitadores LaTeX `$...$` e `$$...$$`.
