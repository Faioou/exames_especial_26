![alt text](image-7.png)
![alt text](image-6.png)

O esquema apresenta a face de entrada, o núcleo, a bainha, o eixo (normal à face de entrada), o cone de aceitação e as incógnitas. As dimensões não são fornecidas; o desenho é ilustrativo. O raio limite representa o modelo geométrico da sebenta, não a distribuição do campo de um modo eletromagnético.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Considere uma fibra ótica monomodo» | Núcleo e bainha; um modo guiado no modelo ondulatório. | A geometria de aceitação da fibra da sebenta permite usar a abertura numérica. Não é necessário calcular modos. |
| «o índice de refração do núcleo é igual a 1,542» | ✅ (1) $n_n=1,542$ (adimensional). | É um dos índices na expressão da abertura numérica. |
| «o valor máximo do ângulo do cone de entrada da luz é de 32°» | ✅ (2) $\Omega=32^\circ$, interpretado como ângulo total do cone (Y). | A abertura numérica usa o semiângulo $\phi$, não o ângulo total. |
| «Qual o índice de refração da bainha desta fibra?» | 🟧 [2] $n_b$ — a calcular. | A expressão da abertura numérica permite isolar $n_b$. |
| «Se o feixe de luz passar para a bainha, qual a sua velocidade neste meio?» | 🟧 [3] $v_b$ — a calcular. | A definição de índice de refração relaciona a velocidade na bainha com a velocidade no vazio. |

**Conceitos novos:** o núcleo é a região central da fibra; a bainha é a região envolvente, com índice inferior no modelo de guiamento apresentado. O cone de aceitação reúne as direções de entrada admissíveis nesse modelo. O semiângulo é medido entre o eixo da fibra e uma geratriz do cone. O ângulo crítico, por sua vez, é medido em relação à normal na interface núcleo–bainha: não é o semiângulo do cone.

**Sebenta:** `Aulas_8_9.pdf`, página PDF 8, diapositivos 29–32 (reflexão, refração, índice e velocidade); página 9, diapositivos 33–36 (ângulo crítico e reflexão interna total); página 10, diapositivos 37–38 (propagação, abertura numérica e tipos de fibra). No diapositivo 37 aparece a expressão da abertura numérica e o desenho do cone com o eixo. A justificação da escolha das fórmulas vem dos excertos acima, e não apenas da sua presença na sebenta.

## 3. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Meio de entrada é o ar, $n_{ar}=1$. | Não especificado; o formulário apresenta a abertura numérica nesta condição, tal como o exemplo da sebenta, diapositivo 37. | Aplicar diretamente $A.N.=\sin\phi$. |
| (Y) | 32° é a abertura angular total do cone, simétrico relativamente ao eixo. | O enunciado diz «ângulo do cone», sem indicar a normal; a leitura como ângulo total é compatível com a resposta fornecida. | Obter $\phi=\Omega/2$. |
| (Z) | Núcleo e bainha homogéneos, com índices constantes e $n_n>n_b$. | Modelo de fibra apresentado na sebenta, diapositivo 37. | Usar a abertura numérica e a definição de índice de refração. |
| (W) | Usa-se o modelo de ótica geométrica e a velocidade $c/n$ do formulário. | É o modelo das fórmulas fornecidas. | Não confundir a velocidade pedida com a velocidade de grupo de um modo, que exigiria informação adicional. |

O ar não é um dado direto. O ângulo total é uma interpretação, não uma certeza independente. Se os 32° forem o semiângulo, os resultados serão diferentes (ver verificação). A passagem para a bainha na alínea b) é uma condição expressamente dada, não uma afirmação de que o raio limite guiado sai necessariamente do núcleo. Não são conhecidos raio, comprimento, comprimento de onda ou dispersão; não são necessários neste modelo.

## 4. Fórmulas do formulário, símbolos SI e aplicação

### F1 — Abertura numérica (Formulário.pdf, página 2)

$$A.N.=\sin\phi=\sqrt{n_{núcleo}^2-n_{bainha}^2}$$

**Justificação:** ✅ (1), ✅ (2) e pedido da alínea a); hipóteses (X), (Y), (Z), (W). Permite determinar o índice desconhecido a partir do ângulo de aceitação e do índice do núcleo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $A.N.$ | Abertura numérica | 1 (adimensional) |
| $\phi$ | Semiângulo de aceitação | rad |
| $n_{núcleo}=n_n$ | Índice do núcleo | 1 |
| $n_{bainha}=n_b$ | Índice da bainha | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A.N.$ | 1 | 1 | Não solicitado separadamente; expressão intermédia eliminada por igualdade |
| $\phi$ | rad | ° | A calcular 🟧 [1], ✅ (2), (Y) |
| $n_n$ | 1 | 1 | 1,542 ✅ (1) |
| $n_b$ | 1 | 1 | A calcular 🟧 [2] |

### F2 — Índice de refração (Formulário.pdf, página 2)

$$n=\frac{c}{v}$$

**Justificação:** a alínea b) pede a velocidade da luz na bainha, cujo índice será obtido na alínea a). Hipóteses (Z), (W). A constante $c=3,0\times10^8\,\mathrm{m/s}$ está na lista de constantes da página 2 do formulário, não no enunciado.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n$ | Índice do meio | 1 |
| $c$ | Velocidade da luz no vazio | m/s |
| $v$ | Velocidade da luz no meio | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n=n_b$ | 1 | 1 | A calcular 🟧 [2] |
| $c$ | m/s | m/s | $3,0\times10^8$, constante do formulário, pág. 2 |
| $v=v_b$ | m/s | m/s | A calcular 🟧 [3] |

### G1 — Geometria do cone (não é fórmula física adicional)

$$\Omega=2\phi$$

Justificação: ✅ (2), hipótese (Y); o eixo divide a abertura total em duas metades iguais.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\Omega$ | Ângulo total do cone | rad |
| $\phi$ | Semiângulo do cone | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\Omega$ | rad | ° | 32° ✅ (2), (Y) |
| $\phi$ | rad | ° | A calcular 🟧 [1] |

**Unidades:** o radiano é a unidade SI do ângulo plano. Usaremos graus por conveniência, com a calculadora em modo DEG. A conversão é $1^\circ=\pi/180\,\mathrm{rad}$. Os índices e a abertura numérica não têm unidade física.

## 5. Tabelas por objeto ou região

### Meio exterior (ar)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_{ar}$ | (X), formulário pág. 2 | Nenhuma | 1 (condicionado) |

### Núcleo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_n$ | ✅ (1) | Nenhuma | 1,542 |

### Bainha

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_b$ | Alínea a) | F1, a aplicar | A calcular [2] |
| Velocidade | $v_b$ | Alínea b) | F2, a aplicar | A calcular [3] |

### Cone de entrada e conjunto

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ângulo total | $\Omega$ | ✅ (2), (Y) | $32\pi/180$ rad | $32^\circ$ (0,558505 rad) |
| Semiângulo | $\phi$ | ✅ (2), (Y) | G1, a aplicar | A calcular [1] |
| Velocidade no vazio | $c$ | Formulário, pág. 2 | Nenhuma | $3,0\times10^8$ m/s |

## 6. Resolução — alínea a)

### 🟧 [1] Determinar o semiângulo de entrada

**Objetivo:** identificar o ângulo correto da abertura numérica.

**Fórmula primeiro (G1, geometria):**

$$\Omega=2\phi\quad\Rightarrow\quad\phi=\frac{\Omega}{2}$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $\Omega$ | ° | 32°, ✅ (2), (Y) |
| $\phi$ | ° | A calcular [1] |

**Substituição e cálculo:**

$$\phi=\frac{32^\circ}{2}=16^\circ$$

Em SI, $16\pi/180=0,279253\,\mathrm{rad}$.

**Resultado [1]:** $\boxed{\phi=16^\circ}$.

**Próximo passo:** utilizar este semiângulo na fórmula F1. Não colocar diretamente 32° no seno sem esclarecer a interpretação.

### 🟧 [2] Determinar o índice de refração da bainha

**Objetivo:** encontrar $n_b$.

**Fórmula original (F1, formulário pág. 2):**

$$A.N.=\sin\phi=\sqrt{n_n^2-n_b^2}$$

Isolamos a incógnita. Como o seno e a raiz são não negativos neste intervalo, elevar ao quadrado é válido:

$$\sin^2\phi=n_n^2-n_b^2$$

$$n_b^2=n_n^2-\sin^2\phi$$

$$n_b=\sqrt{n_n^2-\sin^2\phi}$$

Escolhemos a raiz positiva porque o modelo da sebenta considera índices positivos. Não se trata de uma fórmula física nova: é a F1 reorganizada.

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $A.N.$ | 1 | Eliminada por igualdade das duas expressões de F1 |
| $\phi$ | rad / ° | 16°, [1] |
| $n_n$ | 1 | 1,542 ✅ (1) |
| $n_b$ | 1 | A calcular [2] |

**Substituição:**

$$n_b=\sqrt{(1,542)^2-[\sin(16^\circ)]^2}$$

**Cálculos:**

$$\begin{aligned} (1,542)^2&=2,377764\\ \sin(16^\circ)&\approx0,275637356\\ \sin^2(16^\circ)&\approx0,075975952\\ n_b&=\sqrt{2,377764-0,075975952}\\ &=\sqrt{2,301788048}\\ &\approx1,517164476\end{aligned}$$

Os valores apresentados são arredondados para leitura; conserva-se a precisão interna para a alínea b).

**Resultado [2] — resposta da alínea a):**

$$\boxed{n_b\approx1,517}$$

Índice adimensional, inferior ao do núcleo. Coincide com a resposta do professor (1,517), sob (X)–(Y).

**Próximo passo:** usar $n_b$ sem arredondamento intermédio para determinar a velocidade na bainha.

## 7. Resolução — alínea b)

### 🟧 [3] Determinar a velocidade da luz na bainha

**Objetivo:** calcular $v_b$ no meio onde o enunciado supõe que o feixe passou.

**Fórmula original (F2, formulário pág. 2):**

$$n=\frac{c}{v}$$

Para a bainha, $n_b=c/v_b$. Multiplicando por $v_b$ e dividindo por $n_b$:

$$n_bv_b=c\quad\Rightarrow\quad v_b=\frac{c}{n_b}$$

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $n=n_b$ | 1 | 1,517164476… [2] |
| $c$ | m/s | $3,0\times10^8$, formulário pág. 2 |
| $v=v_b$ | m/s | A calcular [3] |

**Substituição:**

$$v_b=\frac{3,0\times10^8\,\mathrm{m/s}}{1,517164476\ldots}$$

**Cálculo:**

$$v_b\approx197\,737\,295,26\,\mathrm{m/s}=1,9773729526\times10^8\,\mathrm{m/s}$$

**Resultado [3] — resposta da alínea b):**

$$\boxed{v_b\approx1,98\times10^8\,\mathrm{m/s}}$$

Coincide com a resposta do professor, usando três algarismos significativos como na correção. Se se impuserem estritamente dois algarismos significativos pela constante $c$ do formulário, escrever-se-á $2,0\times10^8\,\mathrm{m/s}$.

**Próximo passo:** verificar a coerência das respostas.

## 8. Verificação e interpretação

- **Unidades:** F1 contém apenas índices e funções trigonométricas, todos adimensionais. Em F2, $\mathrm{m/s}/1=\mathrm{m/s}$.
- **Índices:** $1<n_b<n_n$, coerente com a condição de reflexão interna total da sebenta, página 9, diapositivo 35.
- **Velocidade:** $v_b<c$ porque $n_b>1$. Como $n_b<n_n$, F2 implica que a luz se propaga mais rapidamente na bainha do que no núcleo.
- **Sentido físico:** a velocidade pedida é o módulo, não um vetor; o enunciado não determina o sentido de um raio transmitido na bainha.
- **Limite de aceitação:** no modelo geométrico, o raio limite incide no ângulo crítico na interface núcleo–bainha; nesse limite, o raio refratado seria tangencial à interface (sebenta, diapositivo 35). A alínea b) considera a passagem para a bainha independentemente dessa condição limite.

### E se 32° fosse o semiângulo?

Usando a mesma F1 (pág. 2), com $n_n=1,542$ ✅ (1), $\phi=32^\circ$ (interpretação alternativa de ✅ (2)), $A.N.$ eliminada e $n_b$ a calcular:

$$n_b=\sqrt{1,542^2-\sin^2(32^\circ)}\approx1,448085$$

Depois, pela F2 (pág. 2), com $c=3,0\times10^8\,\mathrm{m/s}$ do formulário, $n_b=1,448085\ldots$ e $v_b$ a calcular:

$$v_b=\frac{3,0\times10^8\,\mathrm{m/s}}{1,448085\ldots}\approx2,07\times10^8\,\mathrm{m/s}$$

Estas respostas são válidas sob essa interpretação e (X), mas não coincidem com a correção. A resposta principal assume o ângulo total; não se escolheu uma fórmula diferente para forçar a coincidência. Sem especificação do meio exterior, a expressão de abertura numérica do formulário não pode ser aplicada diretamente a um meio arbitrário.

## 9. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «fibra ótica monomodo», «ângulo do cone de entrada», «índice de refração», «velocidade neste meio». |
| Fórmulas? | Abertura numérica para a alínea a); índice de refração para a b). Ambas na pág. 2 do formulário. |
| Hipóteses? | (X) ar; (Y) ângulo total; (Z) meios homogéneos; (W) modelo geométrico do curso. |
| Resposta a) | $n_b=1,517$ (adimensional). |
| Resposta b) | $v_b=1,98\times10^8\,\mathrm{m/s}$. |
| O que memorizar? | Distinguir abertura total, semiângulo e ângulo crítico. Identificar o meio onde se pede a velocidade. Usar DEG e conservar precisão. |

**Cadeia:** 🟧 [1] semiângulo → 🟧 [2] índice da bainha (a) → 🟧 [3] velocidade na bainha (b).

**Fontes exclusivas:** `Formulário.pdf`, pág. 2; `Aulas_8_9.pdf`, págs. 8–10. As relações de geometria, conversão de ângulos e isolamento algébrico não acrescentam leis físicas externas.

**VS Code:** manter este Markdown e `Esquema_Exercicio_15.png` na mesma pasta. Abrir o Markdown e premir Ctrl + Shift + V. Usar pré-visualização com suporte de matemática Markdown.
