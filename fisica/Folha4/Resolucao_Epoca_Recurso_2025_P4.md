![alt text](image-50.png)
![alt text](image-51.png)

## 1. Fundamentação a partir do enunciado

**Matéria:** refração, ondas eletromagnéticas, polarização por reflexão e intensidade média. O painel esquerdo do esquema representa a incidência original; o painel direito representa a nova incidência da alínea b).

| Excerto literal do enunciado ou figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um feixe de luz, não polarizada» | ✅ (1) Luz inicialmente não polarizada | Investigar polarização por reflexão na b), não aplicar Malus sem filtro |
| «comprimento de onda de 560×10⁻⁹ m» | ✅ (2) $\lambda_1=560\times10^{-9}\ \mathrm m$ | Relação ondulatória |
| «propaga-se no meio 1 com uma velocidade de 1,80×10⁸ m/s» | ✅ (3) $v_1=1,80\times10^8\ \mathrm{m/s}$ | Calcular frequência; relacionar índice e velocidade |
| «passa para o meio 2, como se mostra na figura»; marca «48°» | ✅ (4) $\alpha=48^\circ$ com a superfície | Converter para ângulo com normal; Snell |
| Figura: marca «22°» | ✅ (5) $\beta=22^\circ$ com a superfície | Converter para ângulo refratado com normal |
| «Determine a velocidade, a frequência e o comprimento de onda» | a) $v_2,f_2,\lambda_2$ a calcular | Snell e conservação da frequência |
| «qual o ângulo de incidência [...] quando viaje no meio 2, só o faça num eixo de polarização?» | b) $\theta_B$ a calcular na interpretação de Brewster | Reflexão, Snell e geometria; a polarização total do transmitido não é garantida |
| «campo magnético máximo de 10 nT» | ✅ (6) $B_{m2}=10\ \mathrm{nT}$ | Amplitude magnética, não intensidade de radiação |
| «considerando que μₘ ≅ μ₀» | ✅ (7) $\mu_2\simeq\mu_0$ | Usar permeabilidade do vácuo na intensidade; não implica $v_2=c$ |

A **normal** é perpendicular à interface. A lei de Snell usa ângulos relativos à normal. A **polarização** indica a direção de oscilação do campo elétrico, não a direção de propagação. A frequência mantém-se quando a onda atravessa uma interface estacionária.

## 2. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Meios homogéneos e isotrópicos, interface plana e estacionária | Figura e velocidades únicas | Snell e conservação da frequência |
| (Y) | Onda transversal harmónica local e sem perdas significativas | Modelo da sebenta; é dada uma amplitude | Relação entre campos e intensidade |
| (Z) | Interpretar b) como pedido do ângulo de Brewster, numa interface dielétrica comum | Menção de polarização por mudança de meio | Resposta condicional; Brewster não garante polarização total no meio 2 |
| (W) | O máximo magnético representa amplitude harmónica (ou amplitude equivalente com a mesma média quadrática) | O enunciado dá um único máximo | Permite determinar intensidade média |

A permeabilidade aproximadamente igual à do vácuo é **dado**, não hipótese. Não se conhece a polarização absoluta nem a distribuição temporal do campo aleatório. Se 10 nT for apenas um pico de um campo aleatório, não chega para obter a média. Não foi fornecida resolução oficial.

### Confirmação nas sebentas

| Documento | Página PDF / diapositivo | Conteúdo |
|---|---|---|
| Aulas_8_9.pdf | 3 / 9–10 | Onda harmónica, frequência e comprimento de onda |
| Aulas_8_9.pdf | 5 / 18–19 | Campos transversais, equações e relação no vácuo |
| Aulas_8_9.pdf | 5 / 20 | Vetor de Poynting, intensidade média |
| Aulas_8_9.pdf | 6 / 24; 7 / 25–26 | Polarização e Brewster |
| Aulas_8_9.pdf | 8 / 29–31 | Lei de Snell, reflexão, ângulos à normal |
| Aulas_8_9.pdf | 8 / 32 | Índices, velocidades, $v=f\lambda$, frequência igual nos meios |
| aula_6_7.pdf | 6 / 24–25 | Fluxo magnético e Lei de Faraday |

O diapositivo 26 apresenta uma representação simplificada de polarização e a razão de índices para Brewster. A polarização total do transmitido não é demonstrada por essa relação. A perpendicularidade entre raios não garante que só exista uma componente transmitida.

## 3. Fórmulas originais do formulário e unidades SI

A paginação refere-se ao PDF `Formulário.pdf` (2024/2025). Todas as leis físicas usadas constam do formulário; as relações adicionais são deduções matemáticas e geométricas. Ângulos em radianos no SI, graus na aplicação (calculadora DEG).

### F1 — Lei de Snell e índice de refração (p. 2)

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado},\qquad n=\frac{c}{v}$$

**Justificação:** ✅ (3), (4), (5): passagem de meio e ângulos; (X). Também para b), (Z).

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $n_1,n_2,n$ | Índices de refração | 1 |
| $\theta_{incidente},\theta_{refratado}$ | Ângulos à normal | rad |
| $c$ | Velocidade no vácuo | m/s |
| $v,v_1,v_2$ | Velocidade no meio | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $n_1,n_2$ | 1 | 1 | Auxiliares simbólicos, eliminados |
| $i,r$ | rad | ° | A calcular [1], [2] |
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2; cancela-se |
| $v_1$ | m/s | m/s | $1,80\times10^8$, ✅ (3) |
| $v_2$ | m/s | m/s | A calcular [3] |

### F2 — Relação ondulatória, período e velocidade (p. 1)

$$c=\lambda f,\qquad f=\frac1T,\qquad v=\frac{dx}{dt}$$

**Justificação:** ✅ (2), (3) e pedido a), (X), (Y). Uma crista percorre $\lambda$ durante um período $T$. Logo $v=\lambda/T=\lambda f$; confirmado na sebenta p. 8/32. Não usar $c$ como velocidade material. A frequência conserva-se.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $c,v$ | Velocidades | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz |
| $T,t$ | Período e tempo | s |
| $x$ | Posição | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $c$ | m/s | m/s | Constante do formulário p. 2, não substituída |
| $v_1,v_2$ | m/s | m/s | ✅ (3); a calcular [3] |
| $\lambda_1,\lambda_2$ | m | m | $560\times10^{-9}$ ✅ (2); a calcular [6] |
| $f_1,f_2$ | Hz | Hz | A calcular [4], [5] |
| $T,x,t$ | s, m, s | SI | Auxiliares simbólicos, eliminados |

### F3 — Lei da reflexão (p. 2)

$$\theta_{incidente}=\theta_{refletido}$$

**Justificação:** ✅ (1) e pedido b), (X), (Z). Brewster é discutido na sebenta p. 7/26; a fórmula é deduzida em [7].

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $\theta_{incidente},\theta_{refletido}$ | Ângulos à normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $\theta_B,\theta_R$ | rad | ° | A calcular [7]; $\theta_R=\theta_B$ |
| $r_B$ | rad | ° | Auxiliar a calcular [8] |

### F4 — Campos e intensidade média (p. 1)

$$c=\frac{E_m}{B_m},\qquad \vec S=\frac{1}{\mu_0}\vec E\times\vec B,\qquad I=|\vec S|_{médio}=\frac{E_mB_m}{2\mu_0}$$

**Justificação:** ✅ (6), (7), (Y), (W). A relação das amplitudes no meio material tem de ser deduzida; a intensidade pode usar a permeabilidade do vácuo por ✅ (7).

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $E_m,\vec E$ | Amplitude e campo elétrico | V/m |
| $B_m,\vec B$ | Amplitude e campo magnético | T |
| $c,v$ | Velocidades | m/s |
| $\mu_0$ | Permeabilidade do vácuo | N/A² |
| $\vec S,I$ | Fluxo energético e intensidade | W/m² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $B_{m2}$ | T | T | 10 nT ✅ (6); converter [9] |
| $E_{m2}$ | V/m | V/m | A calcular [10] |
| $v_2$ | m/s | m/s | A calcular [3] |
| $c$ | m/s | m/s | Constante p. 2; não usada como velocidade material |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$, p. 2 e ✅ (7) |
| $\vec E,\vec B,\vec S$ | V/m, T, W/m² | SI | Auxiliares simbólicos |
| $I_2$ | W/m² | W/m² | A calcular [11] |

### F5 — Dedução da relação entre campos no material (p. 1)

$$\varepsilon_{induzida}=-\frac{d\Phi}{dt},\qquad \Phi_m=\int\vec B\cdot d\vec A$$
$$\vec F=q\vec E,\qquad W=\vec F\cdot\vec d,\qquad \mathcal E=\frac{E_{transformada}}{Q}$$
$$E=E_m\sin(\omega t-kx),\qquad B=B_m\sin(\omega t-kx),\qquad \omega=2\pi f,\qquad k=\frac{2\pi}{\lambda}$$

**Justificação:** ✅ (3)–(6), (Y). Faraday e fluxo confirmados na sebenta aula_6_7.pdf p. 6/24–25.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $\varepsilon,\mathcal E$ | Força eletromotriz | V |
| $\Phi,\Phi_m$ | Fluxo magnético | Wb |
| $d\vec A$ | Elemento de área | m² |
| $\vec F$ | Força elétrica | N |
| $q,Q$ | Carga | C |
| $W,E_{transformada}$ | Trabalho/energia | J |
| $\vec d,x$ | Deslocamento/posição | m |
| $E,E_m$ | Campo elétrico/amplitude | V/m |
| $B,B_m$ | Campo magnético/amplitude | T |
| $\omega,k$ | Frequência angular/número de onda | rad/s, rad/m |
| $f,\lambda,t$ | Frequência, comprimento de onda, tempo | Hz, m, s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $\varepsilon,\mathcal E,\Phi,\Phi_m,d\vec A$ | V, Wb, m² | SI | Auxiliares eliminados |
| $\vec F,q,Q,W,E_{transformada},\vec d$ | N, C, J, m | SI | Auxiliares eliminados |
| $E,E_m,B,B_m$ | V/m, T | SI | Campos harmónicos, [10] e ✅ (6) |
| $\omega,k,f,\lambda$ | rad/s, rad/m, Hz, m | SI | Auxiliares; [5], [6] |
| $x,t$ | m, s | SI | Variáveis |

## 4. Tabelas por meio e interface — valores antes dos cálculos

### Meio 1

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Comprimento de onda | $\lambda_1$ | ✅ (2) | Já em SI | $560\times10^{-9}$ m |
| Velocidade | $v_1$ | ✅ (3) | Já em SI | $1,80\times10^8$ m/s |
| Frequência | $f_1$ | [4] | A calcular | A calcular |
| Polarização | — | ✅ (1) | — | Não polarizada |

### Interface

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ângulo com superfície incidente | $\alpha$ | ✅ (4) | Sem conversão | 48° |
| Ângulo com superfície refratada | $\beta$ | ✅ (5) | Sem conversão | 22° |
| Incidência à normal | $i$ | [1] | Complemento | A calcular |
| Refração à normal | $r$ | [2] | Complemento | A calcular |
| Novo ângulo de Brewster | $\theta_B$ | [7] | Snell e reflexão | A calcular |
| Refração na nova incidência | $r_B$ | [8] | Complemento | A calcular |

### Meio 2

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Velocidade | $v_2$ | [3] | Snell | A calcular |
| Frequência | $f_2$ | [5] | Conservação | A calcular |
| Comprimento de onda | $\lambda_2$ | [6] | Relação ondulatória | A calcular |
| Campo magnético máximo | $B_{m2}$ | ✅ (6) | 10 nT → T [9] | A calcular |
| Permeabilidade | $\mu_2$ | ✅ (7) | Aproximar à constante | $4\pi\times10^{-7}$ N/A² |
| Campo elétrico máximo | $E_{m2}$ | [10] | Dedução F5 | A calcular |
| Intensidade média | $I_2$ | [11] | F4 | A calcular |

## 5. Resolução sequencial

### Alínea a) — Velocidade, frequência e comprimento de onda (11%)

#### 🟧 [1] — Ângulo incidente

**Fórmula e fundamento:** Geometria: $i=90^\circ-\alpha$.

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $i$ | A calcular (°) | [1] |
| $\alpha$ | 48° | ✅ (4) |
| 90° | 90° | Normal perpendicular |

**Substituição e cálculos:**

$$i=90^\circ-48^\circ=42^\circ$$

**Resultado [1]:** $i=42^\circ$ com a normal.

**Ligação:** Usar em Snell.

#### 🟧 [2] — Ângulo refratado

**Fórmula e fundamento:** Geometria: $r=90^\circ-\beta$.

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $r$ | A calcular (°) | [2] |
| $\beta$ | 22° | ✅ (5) |
| 90° | 90° | Normal perpendicular |

**Substituição e cálculos:**

$$r=90^\circ-22^\circ=68^\circ$$

**Resultado [2]:** $r=68^\circ$.

**Ligação:** Usar em Snell.

#### 🟧 [3] — Velocidade no meio 2

**Fórmula e fundamento:** F1, p. 2, (X): $n_1\sin i=n_2\sin r$, $n=c/v$.

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $n_1,n_2$ | Auxiliares adimensionais | F1 |
| $c$ | $3,0\times10^8$ m/s; cancela-se | Formulário p. 2 |
| $v_1$ | $1,80\times10^8$ m/s | ✅ (3) |
| $v_2$ | A calcular (m/s) | [3] |
| $i$ | 42° | [1] |
| $r$ | 68° | [2] |

**Substituição e cálculos:**

$$\frac{c}{v_1}\sin i=\frac{c}{v_2}\sin r$$
$$\frac{\sin i}{v_1}=\frac{\sin r}{v_2}\Rightarrow v_2=v_1\frac{\sin r}{\sin i}$$
$$v_2=(1,80\times10^8\ \mathrm{m/s})\frac{\sin68^\circ}{\sin42^\circ}$$
$$v_2=(1,80\times10^8\ \mathrm{m/s})\frac{0,9271838546\ldots}{0,6691306064\ldots}$$
$$\boxed{v_2=2,4941781505\ldots\times10^8\ \mathrm{m/s}}$$

**Resultado [3]:** A luz é mais rápida no meio 2.

**Ligação:** Guardar precisão para [6], [7], [10].

#### 🟧 [4] — Frequência no meio 1

**Fórmula e fundamento:** F2, p. 1: $c=\lambda f$, $f=1/T$, $v=dx/dt$. Dedução $v_1=\lambda_1/T=\lambda_1 f_1$, sebenta p. 8/32, (X), (Y).

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $v_1$ | $1,80\times10^8$ m/s | ✅ (3) |
| $\lambda_1$ | $560\times10^{-9}$ m | ✅ (2) |
| $f_1$ | A calcular (Hz) | [4] |
| $T,x,t$ | Auxiliares simbólicos (s,m,s) | F2 |
| $c$ | Constante do vácuo; não substituída | p. 2 |

**Substituição e cálculos:**

$$f_1=\frac{v_1}{\lambda_1}=\frac{1,80\times10^8\ \mathrm{m/s}}{560\times10^{-9}\ \mathrm m}$$
$$f_1=\frac{1,80}{560}\times10^{17}\ \mathrm{s^{-1}}$$
$$\boxed{f_1=3,2142857143\ldots\times10^{14}\ \mathrm{Hz}}$$

**Resultado [4]:** Frequência da onda incidente.

**Ligação:** Conservar a frequência na interface.

#### 🟧 [5] — Frequência no meio 2

**Fórmula e fundamento:** Sebenta p. 8/32: $f_2=f_1$. A interface estacionária (X) conserva a periodicidade temporal.

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $f_1$ | $3,2142857143\ldots\times10^{14}$ Hz | [4] |
| $f_2$ | A calcular (Hz) | [5] |

**Substituição e cálculos:**

$$f_2=f_1=3,2142857143\ldots\times10^{14}\ \mathrm{Hz}$$

**Resultado [5]:** Mesma frequência.

**Ligação:** Utilizar em [6].

#### 🟧 [6] — Comprimento de onda no meio 2

**Fórmula e fundamento:** F2, p. 1: $c=\lambda f$, $f=1/T$, $v=dx/dt$. Dedução [4]: $v_2=\lambda_2f_2$. (X), (Y).

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $v_2$ | $2,4941781505\ldots\times10^8$ m/s | [3] |
| $f_2$ | $3,2142857143\ldots\times10^{14}$ Hz | [5] |
| $\lambda_2$ | A calcular (m) | [6] |
| $T,x,t$ | Auxiliares simbólicos (s,m,s) | F2 |
| $c$ | Constante do vácuo; não substituída | p. 2 |

**Substituição e cálculos:**

$$\lambda_2=\frac{v_2}{f_2}=\frac{2,4941781505\ldots\times10^8\ \mathrm{m/s}}{3,2142857143\ldots\times10^{14}\ \mathrm{s^{-1}}}$$
$$\lambda_2=7,7596653572\ldots\times10^{-7}\ \mathrm m$$
$$\lambda_2=775,9665\ldots\ \mathrm{nm}$$

**Resultado [6]:** O comprimento de onda aumenta.

**Ligação:** Concluir a) e passar à nova incidência.

**Resposta da alínea a) (11%):**
$$\boxed{v_2\approx2,49\times10^8\ \mathrm{m/s},\quad f_2\approx3,21\times10^{14}\ \mathrm{Hz}}$$
$$\boxed{\lambda_2\approx7,76\times10^{-7}\ \mathrm m\approx776\ \mathrm{nm}}$$
Sem resposta oficial fornecida.

### Alínea b) — Ângulo de Brewster (9%)

#### 🟧 [7] — Novo ângulo de incidência

**Fórmula e fundamento:** F1 e F3, p. 2: $n_1\sin\theta_B=n_2\sin r_B$, $n=c/v$, $\theta_R=\theta_B$. Sebenta p. 7/26; (X), (Z).

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $\theta_B$ | A calcular (°) | [7] |
| $\theta_R$ | Igual a $\theta_B$ (°) | F3 |
| $r_B$ | Auxiliar a calcular [8] | Geometria |
| $n_1,n_2$ | Adimensionais, eliminados | F1 |
| $c$ | $3,0\times10^8$ m/s, cancela-se | p. 2 |
| $v_1$ | $1,80\times10^8$ m/s | ✅ (3) |
| $v_2$ | $2,4941781505\ldots\times10^8$ m/s | [3] |
| 90°, 180° | Ângulos reto e raso | Geometria |

**Substituição e cálculos:**

Na condição de Brewster os raios refletido e refratado são perpendiculares. Pela reflexão, o ângulo refletido é igual ao incidente. Assim:
$$\theta_B+90^\circ+r_B=180^\circ\Rightarrow r_B=90^\circ-\theta_B$$
$$n_1\sin\theta_B=n_2\sin(90^\circ-\theta_B)=n_2\cos\theta_B$$
$$\tan\theta_B=\frac{\sin\theta_B}{\cos\theta_B}=\frac{n_2}{n_1}=\frac{c/v_2}{c/v_1}=\frac{v_1}{v_2}$$
$$\theta_B=\arctan\left(\frac{1,80\times10^8\ \mathrm{m/s}}{2,4941781505\ldots\times10^8\ \mathrm{m/s}}\right)$$
$$\boxed{\theta_B=35,8172532557\ldots^\circ}$$

**Resultado [7]:** Novo ângulo relativamente à normal.

**Ligação:** Verificar a refração [8].

#### 🟧 [8] — Refração na condição de Brewster

**Fórmula e fundamento:** Geometria deduzida em [7]: $r_B=90^\circ-\theta_B$.

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $r_B$ | A calcular (°) | [8] |
| $\theta_B$ | $35,8172532557\ldots^\circ$ | [7] |
| 90° | Ângulo reto | Geometria |

**Substituição e cálculos:**

$$r_B=90^\circ-35,8172532557\ldots^\circ=54,1827467443\ldots^\circ$$

**Resultado [8]:** $r_B\approx54,18^\circ$; a soma é 90°.

**Ligação:** Concluir b) e distinguir os raios.

**Resposta da alínea b) (9%):**
$$\boxed{\theta_B\approx35,8^\circ\quad\text{(com a normal)}}$$
O equivalente com a superfície é 54,2°. **Ressalva:** Brewster produz polarização total do raio refletido, perpendicular ao plano de incidência. O refratado permanece geralmente parcialmente polarizado: o desaparecimento de uma componente na reflexão não demonstra que desapareça a outra componente na transmissão. O diapositivo 26 esquematiza a polarização mas não demonstra que o transmitido seja totalmente polarizado. Interpretada literalmente, a condição pedida não é garantida pelos dados para a interface comum; seria necessário um mecanismo adicional (por exemplo, um filtro, diapositivo 25). Não há resolução oficial fornecida.

### Alínea c) — Intensidade média no meio 2 (10%)

#### 🟧 [9] — Conversão do campo magnético

**Fórmula e fundamento:** Prefixo SI nano = $10^{-9}$.

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $B_{m2}$ | 10 nT | ✅ (6) |
| Fator | $10^{-9}$ T/nT | Conversão SI |
| $B_{m2}$ em SI | A calcular (T) | [9] |

**Substituição e cálculos:**

$$B_{m2}=10\ \mathrm{nT}\times10^{-9}\ \mathrm{T/nT}=1,0\times10^{-8}\ \mathrm T$$

**Resultado [9]:** Amplitude em tesla.

**Ligação:** Calcular a amplitude elétrica.

#### 🟧 [10] — Amplitude do campo elétrico no meio 2

**Fórmula e fundamento:** F4 e F5, p. 1, (Y). A fórmula $c=E_m/B_m$ é para o vácuo. As fórmulas de Faraday, fluxo, força, trabalho, f.e.m. e ondas de F5 permitem deduzir a relação material.

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $E_{m2}$ | A calcular (V/m) | [10] |
| $B_{m2}$ | $1,0\times10^{-8}$ T | [9] |
| $v_2$ | $2,4941781505\ldots\times10^8$ m/s | [3] |
| $c$ | Constante do vácuo, não aplicada | p. 2 |
| $\varepsilon,\mathcal E,\Phi,d\vec A$ | V, Wb, m²; auxiliares | F5 |
| $\vec F,q,Q,W,E_{transformada},\vec d$ | N,C,J,m; auxiliares | F5 |
| $\ell,\delta x,x,t$ | m,s; auxiliares | Geometria/limite |
| $E,B,\omega,k,f,\lambda$ | V/m,T,rad/s,rad/m,Hz,m; auxiliares | F5 e [4]–[6] |

**Substituição e cálculos:**

**Dedução antes da substituição:** escolher localmente propagação $+x$, campo elétrico em $y$, magnético em $z$. Considerar um retângulo matemático fixo no plano $xy$, de comprimento infinitesimal $\delta x$ e altura $\ell$, orientado com normal $+z$.

Da força $\vec F=q\vec E$, trabalho $W=\vec F\cdot\vec d$ e f.e.m. como energia por carga, o trabalho elétrico por unidade de carga ao longo do contorno é $\ell[E(x+\delta x,t)-E(x,t)]$. Os lados horizontais não contribuem porque o campo é perpendicular ao deslocamento. Do fluxo $\Phi_m=\int\vec B\cdot d\vec A$, vem $\Phi_m\simeq B(x,t)\ell\delta x$. Aplicando Faraday $\varepsilon_{induzida}=-d\Phi/dt$, dividindo por $\ell\delta x$ e passando ao limite:
$$\frac{\partial E}{\partial x}=-\frac{\partial B}{\partial t}$$
Usamos as expressões originais $E=E_m\sin(\omega t-kx)$, $B=B_m\sin(\omega t-kx)$:
$$-kE_m\cos(\omega t-kx)=-\omega B_m\cos(\omega t-kx)$$
A igualdade para todas as fases exige $kE_m=\omega B_m$. Com $\omega=2\pi f$, $k=2\pi/\lambda$ e a relação [4]:
$$\frac{E_m}{B_m}=\frac{\omega}{k}=\lambda f=v$$
**Substituição numérica:**
$$E_{m2}=v_2B_{m2}=(2,4941781505\ldots\times10^8\ \mathrm{m/s})(1,0\times10^{-8}\ \mathrm T)$$
$$\boxed{E_{m2}=2,4941781505\ldots\ \mathrm{V/m}}$$

**Resultado [10]:** Amplitude elétrica de aproximadamente 2,49 V/m.

**Ligação:** Aplicar intensidade média [11].

#### 🟧 [11] — Intensidade média

**Fórmula e fundamento:** F4, p. 1: $I=|\vec S|_{médio}=E_mB_m/(2\mu_0)$. A média de $\sin^2$ num período é $1/2$; ✅ (7), (Y), (W).

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
| --- | --- | --- |
| $I_2$ | A calcular (W/m²) | [11] |
| $E_{m2}$ | $2,4941781505\ldots$ V/m | [10] |
| $B_{m2}$ | $1,0\times10^{-8}$ T | [9] |
| $\mu_0$ | $4\pi\times10^{-7}$ N/A² | Formulário p. 2, ✅ (7) |
| $\vec S$ | Auxiliar instantâneo (W/m²) | F4 |

**Substituição e cálculos:**

$$I_2=\frac{(2,4941781505\ldots\ \mathrm{V/m})(1,0\times10^{-8}\ \mathrm T)}{2(4\pi\times10^{-7}\ \mathrm{N/A^2})}$$
$$I_2=\frac{2,4941781505\ldots}{8\pi}\times10^{-1}\ \mathrm{W/m^2}$$
$$I_2=0,00992401954015\ldots\ \mathrm{W/m^2}$$

**Resultado [11]:** $I_2\approx9,92\times10^{-3}\ \mathrm{W/m^2}$.

**Ligação:** Concluir c) e verificar.

**Resposta da alínea c) (10%):**
$$\boxed{I_2\approx9,92\times10^{-3}\ \mathrm{W/m^2}}$$
Sob o modelo harmónico (Y), (W). Se 10 nT fosse apenas um máximo aleatório, seria necessária informação sobre a média quadrática. A permeabilidade igual à do vácuo não implica velocidade igual à do vácuo. Não foi fornecida resolução oficial.

## 6. Verificação e interpretação

- Refração: $68^\circ>42^\circ$; o raio afasta-se da normal. $v_2>v_1$ e $v_2<c$, coerente com o desenho.
- A frequência conserva-se; $\lambda_2>\lambda_1$ acompanha o aumento de velocidade.
- Brewster: $35,8173^\circ+54,1827^\circ=90^\circ$. Não confundir polarização total refletida com transmitida.
- Dimensões: $(\mathrm{m/s})/\mathrm{Hz}=\mathrm m$; $(\mathrm{m/s})(\mathrm{V\,s/m^2})=\mathrm{V/m}$; $EB/\mu_0=(\mathrm{V/m})(\mathrm{N/(A\,m)})/(\mathrm{N/A^2})=\mathrm{W/m^2}$.
- A intensidade é positiva. Usar $c$ em vez de $v_2$ daria cerca de $1,19\times10^{-2}$ W/m² e não é coerente com a propagação no meio 2.
- Foram mantidos valores sem arredondamento intermédio. Apresentam-se três algarismos significativos para estudo; a precisão de «10 nT» não é inequívoca. Com dois algarismos significativos, $I_2\approx9,9\times10^{-3}$ W/m².

## 7. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «passa para o meio 2», «eixo de polarização», «campo magnético máximo», «intensidade média» → refração, Brewster e Poynting |
| Fórmulas? | Snell e $n=c/v$ (p. 2); relação ondulatória e intensidade (p. 1); Faraday para deduzir $E_m=vB_m$ |
| Hipóteses? | (X) meios homogéneos; (Y) onda harmónica; (Z) interpretação Brewster; (W) amplitude representativa |
| a) 11% | $v_2\approx2,49\times10^8$ m/s; $f_2\approx3,21\times10^{14}$ Hz; $\lambda_2\approx776$ nm |
| b) 9% | $\theta_B\approx35,8^\circ$ à normal, interpretação de Brewster; não garante polarização total no meio 2 |
| c) 10% | $I_2\approx9,92\times10^{-3}$ W/m² sob (Y), (W) |
| O que memorizar? | Identificar normal; conservar frequência; distinguir $v$ de $c$; distinguir polarização de propagação; converter nT em T |

## 8. Visualização no VS Code

Extrair o ZIP mantendo o `.md` e o `.png` na mesma pasta. Abrir o Markdown e premir **Ctrl + Shift + V**. A imagem usa caminho relativo e as equações usam `$...$` e `$$...$$`. A pré-visualização depende do suporte de matemática Markdown do VS Code.
