![alt text](image-23.png)
![alt text](image-22.png)

## 1. Fundamentação literal do enunciado

| Excerto literal | Significado físico, símbolo e dados | Consequência para a fórmula |
|---|---|---|
| «o campo elétrico oscila verticalmente» | Polarização linear vertical; escolhemos y vertical | E tem componente em y; B perpendicular a E e à propagação |
| «polarizada no vazio» | ✅ (1) meio: vazio | Usar c e permeabilidade do vazio; relação entre amplitudes c=E_m/B_m |
| «se propaga na direção do eixo dos x» | ✅ (2) direção x | Equações espaciais em x; sentido positivo adotado em (X) |
| «intensidade média de 20 Wm⁻²» | ✅ (3) I=20 W/m² | Usar intensidade média, não instantânea, para obter amplitudes |
| «frequência rádio de 1 MHz» | ✅ (4) f=1 MHz | Determinar comprimento de onda, frequência angular e número de onda |
| «Escreva as equações que definem os campos elétrico e magnético em qualquer instante» | E(x,t), B(x,t) a calcular | Usar funções sinusoidais do formulário |

A intensidade média é a energia que atravessa uma área unitária por unidade de tempo, em média. A amplitude é o valor máximo do módulo de um campo, não o seu valor em todos os instantes. A frequência angular mede a evolução temporal da fase; o número de onda mede a evolução espacial da fase.

## 2. Hipóteses e limitações

| Ref. | Hipótese | Porque é razoável | Necessária para |
|---|---|---|---|
| (X) | Propagação no sentido +x; eixos cartesianos diretos, y vertical e z tal que x × y = z | O enunciado só identifica a direção; a forma do formulário corresponde a +x | Sinais e orientação dos campos |
| (Y) | Onda plana harmónica, monocromática | Frequência única e modelo de onda da sebenta | Equações sinusoidais e intensidade média |
| (Z) | Fase inicial zero | Não há condição inicial; escolha de origem da fase, não dado | Escrever uma solução particular |

Aulas_8_9.pdf, pág. PDF 5, diapositivos 18–20: campos transversais e perpendiculares, equações harmónicas, relação entre amplitudes e intensidade média. Pág. 6, diapositivo 24: polarização linear. O vetor de Poynting define o sentido de transporte de energia. A fase absoluta e o sentido positivo ou negativo não são determinados pelo enunciado.

## 3. Fórmulas e unidades SI

Todas as fórmulas físicas seguintes estão no Formulário.pdf, pág. 1. As constantes estão na pág. 2.

| Fórmula original | Justificação pelo enunciado | Hipóteses |
|---|---|---|
| $c=\lambda f$ | (1), (4): onda no vazio com frequência conhecida | (Y) |
| $\omega=2\pi f$ | (4): frequência conhecida | (Y) |
| $k=2\pi/\lambda$ | (2), (4): fase espacial da onda | (Y) |
| $I=\frac{1}{2\mu_0}E_m B_m$ | (1), (3): intensidade média no vazio | (Y) |
| $c=E_m/B_m$ | (1): propagação no vazio | (Y) |
| $E=E_m\sin(\omega t-kx)$ | (2), (4): campo em função do espaço e tempo | (X), (Y), (Z) |
| $B=B_m\sin(\omega t-kx)$ | (2), (4): campo magnético da mesma onda | (X), (Y), (Z) |
| $\vec S=\frac{1}{\mu_0}\vec E\times\vec B$ | (2), polarização vertical: orientação dos campos | (X), (Y) |

| Símbolo | Significado | Unidade SI |
|---|---|---|
| c | Velocidade da luz no vazio | m/s |
| f | Frequência | Hz |
| λ | Comprimento de onda | m |
| ω | Frequência angular | rad/s |
| k | Número de onda angular | rad/m (equivalente a m⁻¹) |
| π | Constante matemática | adimensional |
| I | Intensidade média | W/m² |
| μ₀ | Permeabilidade do vazio | N/A² |
| Eₘ, E | Amplitude e componente instantânea elétrica | V/m |
| Bₘ, B | Amplitude e componente instantânea magnética | T |
| x | Coordenada espacial | m |
| t | Instante | s |
| S | Vetor de Poynting | W/m² |

## 4. Unidades escolhidas, valores e incógnitas

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| c | m/s | m/s | 3,0×10⁸, formulário p. 2 |
| μ₀ | N/A² | N/A² | 4π×10⁻⁷, formulário p. 2 |
| f | Hz | Hz | (4), a converter |
| I | W/m² | W/m² | 20, (3) |
| λ | m | m | a calcular [1] |
| ω | rad/s | rad/s | a calcular [2] |
| k | rad/m | rad/m | a calcular [3] |
| Eₘ | V/m | V/m | a calcular [4] |
| Bₘ | T | T | a calcular [5] |
| E, B | V/m, T | V/m, T | a calcular [6], [7] |
| x, t | m, s | m, s | variáveis livres |
| S | W/m² | W/m² | usado apenas para verificar sentido |
| π | 1 | 1 | constante matemática |

## 5. Tabelas por região e objeto

### Vazio
| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Velocidade | c | (1), formulário p. 2 | nenhuma | 3,0×10⁸ m/s |
| Permeabilidade | μ₀ | formulário p. 2 | nenhuma | 4π×10⁻⁷ N/A² |

### Onda eletromagnética
| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência | f | (4), 1 MHz | 1×10⁶ Hz | 10⁶ Hz |
| Intensidade | I | (3) | nenhuma | 20 W/m² |
| Comprimento de onda | λ | [1] | a calcular | a calcular |
| Frequência angular | ω | [2] | a calcular | a calcular |
| Número de onda | k | [3] | a calcular | a calcular |

### Campo elétrico e campo magnético (conjunto)
| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Amplitude elétrica | Eₘ | [4] | a calcular | a calcular |
| Amplitude magnética | Bₘ | [5] | a calcular | a calcular |
| Campo elétrico | E | [6] | a calcular | a calcular |
| Campo magnético | B | [7] | a calcular | a calcular |

## 6. Resolução passo a passo

### 🟧 [1] — Comprimento de onda

**Objetivo:** Determinar a distância entre dois pontos consecutivos com a mesma fase, necessária para k.

**Fórmula original — formulário, pág. 1:**

$$
c=\lambda f
$$

Justificação: (1), (4), (Y).

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| c | m/s | 3,0×10⁸ (formulário p. 2) |
| f | Hz | 10⁶, conversão (4) |
| λ | m | a calcular [1] |

**Substituição e cálculos:**

$$
\lambda=\frac{c}{f}=\frac{3,0\times10^8\ \mathrm{m/s}}{10^6\ \mathrm{Hz}}=300\ \mathrm m
$$

**Resultado [1]:**

$$
\boxed{\lambda=300\ \mathrm m}
$$

**Próximo passo:** Usar [1] para obter k no passo [3].

### 🟧 [2] — Frequência angular

**Objetivo:** Determinar a rapidez de variação temporal da fase.

**Fórmula original — formulário, pág. 1:**

$$
\omega=2\pi f
$$

Justificação: (4), (Y).

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| ω | rad/s | a calcular [2] |
| π | 1 | constante matemática |
| f | Hz | 10⁶, (4) |

**Substituição e cálculos:**

$$
\omega=2\pi(10^6\ \mathrm{Hz})=6,2831853\times10^6\ \mathrm{rad/s}
$$

**Resultado [2]:**

$$
\boxed{\omega=2\pi\times10^6\ \mathrm{rad/s}}
$$

**Próximo passo:** Guardar [2] para ambas as equações.

### 🟧 [3] — Número de onda

**Objetivo:** Determinar a rapidez de variação espacial da fase.

**Fórmula original — formulário, pág. 1:**

$$
k=\frac{2\pi}{\lambda}
$$

Justificação: (2), (Y).

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| k | rad/m | a calcular [3] |
| π | 1 | constante matemática |
| λ | m | 300, [1] |

**Substituição e cálculos:**

$$
k=\frac{2\pi}{300\ \mathrm m}=\frac{2\pi}{3}\times10^{-2}\ \mathrm{m^{-1}}
$$

**Resultado [3]:**

$$
\boxed{k=0,020943951\ldots\ \mathrm{rad/m}}
$$

**Próximo passo:** Guardar [3] para ambas as equações.

### 🟧 [4] — Amplitude elétrica

**Objetivo:** Eliminar Bₘ para encontrar Eₘ a partir da intensidade média.

**Fórmula original — formulário, pág. 1:**

$$
I=\frac{E_m B_m}{2\mu_0},\qquad c=\frac{E_m}{B_m}
$$

Justificação: (1), (3), (Y).

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| I | W/m² | 20, (3) |
| μ₀ | N/A² | 4π×10⁻⁷, formulário p. 2 |
| c | m/s | 3,0×10⁸, formulário p. 2 |
| Eₘ | V/m | a calcular [4] |
| Bₘ | T | a calcular [5]; eliminado nesta conta |

**Substituição e cálculos:**

$$
B_m=\frac{E_m}{c}\Rightarrow I=\frac{E_m^2}{2\mu_0 c}\Rightarrow E_m=\sqrt{2\mu_0 c I}
$$

$$
E_m=\sqrt{2(4\pi\times10^{-7}\ \mathrm{N/A^2})(3,0\times10^8\ \mathrm{m/s})(20\ \mathrm{W/m^2})}=\sqrt{4800\pi}\ \mathrm{V/m}
$$

**Resultado [4]:**

$$
\boxed{E_m=122,79920495\ldots\ \mathrm{V/m}}
$$

**Próximo passo:** Usar [4] sem arredondamento para calcular Bₘ.

### 🟧 [5] — Amplitude magnética

**Objetivo:** Determinar Bₘ pela relação entre campos no vazio.

**Fórmula original — formulário, pág. 1:**

$$
c=\frac{E_m}{B_m}
$$

Justificação: (1), (Y).

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| c | m/s | 3,0×10⁸, formulário p. 2 |
| Eₘ | V/m | 122,79920495…, [4] |
| Bₘ | T | a calcular [5] |

**Substituição e cálculos:**

$$
B_m=\frac{E_m}{c}=\frac{122,79920495\ldots\ \mathrm{V/m}}{3,0\times10^8\ \mathrm{m/s}}
$$

**Resultado [5]:**

$$
\boxed{B_m=4,09330683\ldots\times10^{-7}\ \mathrm T}
$$

**Próximo passo:** Substituir [2], [3], [4], [5] nas equações.

### 🟧 [6] — Equação do campo elétrico

**Objetivo:** escrever a componente instantânea em qualquer posição x e instante t.

**Fórmula original (formulário, p. 1):**

$$
E=E_m\sin(\omega t-kx)
$$

Justificação: (2), (4), (X), (Y), (Z).

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| E | V/m | a calcular [6] |
| Eₘ | V/m | $122,79920495$, [4] |
| ω | rad/s | 2π×10⁶, [2] |
| k | rad/m | 2π/300, [3] |
| t | s | variável livre |
| x | m | variável livre |

**Substituição e resultado [6]:**

$$
\boxed{\vec E(x,t)=122,79920495\sin\left(2\pi\times10^6t-\frac{2\pi}{300}x\right)\hat{\mathbf y}\quad (\mathrm{V/m})}
$$

O vetor unitário indica o eixo de oscilação; o seno pode ser positivo ou negativo. Segue-se o campo magnético.

### 🟧 [7] — Equação do campo magnético

**Objetivo:** escrever a componente instantânea em qualquer posição x e instante t.

**Fórmula original (formulário, p. 1):**

$$
B=B_m\sin(\omega t-kx)
$$

Justificação: (2), (4), (X), (Y), (Z).

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| B | T | a calcular [7] |
| Bₘ | T | $4,09330683\times10^{-7}$, [5] |
| ω | rad/s | 2π×10⁶, [2] |
| k | rad/m | 2π/300, [3] |
| t | s | variável livre |
| x | m | variável livre |

**Substituição e resultado [7]:**

$$
\boxed{\vec B(x,t)=4,09330683\times10^{-7}\sin\left(2\pi\times10^6t-\frac{2\pi}{300}x\right)\hat{\mathbf z}\quad (\mathrm{T})}
$$

O vetor unitário indica o eixo de oscilação; o seno pode ser positivo ou negativo. Segue-se a verificação do sentido de propagação.

## 7. Resposta final e comparação com o professor

Para x em metros e t em segundos, arredondando as amplitudes:

$$
\boxed{\vec E(x,t)=123\sin(2\pi\times10^6t-0,02094395x)\hat{\mathbf y}\ \mathrm{V/m}}
$$

$$
\boxed{\vec B(x,t)=4,09\times10^{-7}\sin(2\pi\times10^6t-0,02094395x)\hat{\mathbf z}\ \mathrm T}
$$

| Grandeza | Calculado | Professor | Verificação |
|---|---|---|---|
| ω | 2π×10⁶ rad/s | 2π×10⁶ rad/s | coincide |
| k | (2π/3)×10⁻² m⁻¹ | 2/3 π×10⁻² m⁻¹ | coincide |
| Eₘ | 123 V/m | 123 V/m | coincide |
| Bₘ | 4,09×10⁻⁷ T | 4,15×10⁻⁷ T | divergência de cerca de 1,4% |

O valor do professor para Bₘ não é explicado pelo arredondamento normal: 123/(3,0×10⁸)=4,10×10⁻⁷ T. Não se força a coincidência. Com fase inicial desconhecida, pode adicionar-se a mesma constante de fase às duas funções; para propagação em −x usa-se +kx e inverte-se o eixo do campo magnético.

## 8. Verificação física e dimensional

**Fórmula original (pág. 1):**

$$
\vec S=\frac{1}{\mu_0}\vec E\times\vec B
$$

| Símbolo | SI / escolhida | Origem |
|---|---|---|
| S | W/m² | sentido a verificar |
| μ₀ | N/A² | formulário p. 2 |
| E | V/m | [6] |
| B | T | [7] |

Como y × z = x num referencial direto, o produto vetorial aponta para +x (ou é nulo nos nós instantâneos). As componentes oscilam em fase: quando ambas invertem o sinal, o produto mantém o sentido. O esquema usa amplitudes normalizadas, porque os campos têm unidades diferentes.

A fase ωt−kx é adimensional. Mantendo-a constante, x aumenta com t, confirmando +x. A razão Eₘ/Bₘ é 3,0×10⁸ m/s. Reintroduzindo as amplitudes não arredondadas na fórmula de intensidade média da pág. 1, obtém-se 20 W/m², como exigido por (3). Na relação de amplitude elétrica, N/A² × m/s × W/m² tem unidade (V/m)²; na relação magnética, (V/m)/(m/s)=V·s/m²=T.

## 9. Resumo para o exame

| Questão | Resposta |
|---|---|
| Matéria? | «polarizada no vazio», «intensidade média», «frequência rádio» |
| Fórmulas? | c=λf; ω=2πf; k=2π/λ; I=EₘBₘ/(2μ₀); c=Eₘ/Bₘ; funções sinusoidais, todas na pág. 1 |
| Hipóteses? | (X) +x e referencial direto; (Y) onda plana harmónica; (Z) fase zero |
| Respostas? | λ=300 m; ω=2π×10⁶ rad/s; k=2π/300 rad/m; Eₘ≈123 V/m; Bₘ≈4,09×10⁻⁷ T; equações [6] e [7] |
| O que memorizar? | Converter MHz em Hz; usar intensidade média (fator 2); E e B perpendiculares entre si e à propagação; verificar E×B; não confundir frequência angular com frequência. |

## 10. Entrega

Extrair o ZIP, manter o PNG e o Markdown na mesma pasta e abrir a pré-visualização do VS Code com Ctrl+Shift+V. A fase escolhida e a divergência magnética estão explicitadas acima.
