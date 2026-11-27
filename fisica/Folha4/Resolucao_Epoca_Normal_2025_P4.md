![alt text](image-46.png)
![alt text](image-47.png)

A é a interface ar–solução; B é a interface solução–vidro. As linhas tracejadas são as normais, isto é, as retas perpendiculares às superfícies. O raio vermelho segue o sentido de propagação indicado no enunciado. Os ângulos do desenho são ilustrativos, não dados numéricos. A área azul representa a solução, não o vidro. As incógnitas estão assinaladas a laranja, com a ordem de cálculo.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um feixe laser incide numa solução aquosa tal como se mostra na figura.» | Passagem do ar para uma solução e, depois, incidência na parede de vidro. | Há refração nas interfaces; a frequência conserva-se numa interface estacionária. |
| «O comprimento de onda do feixe laser no ar é de 660 nm» | ✅ (1) $\lambda_{ar}=660\ \mathrm{nm}$. | A relação entre velocidade, frequência e comprimento de onda permite calcular a frequência no ar. |
| «quando passa para a solução aquosa é de 465 nm» | ✅ (2) $\lambda_s=465\ \mathrm{nm}$. | Com a mesma frequência, permite calcular a velocidade na solução. |
| «($n_{ar}=1$)» | ✅ (3) $n_{ar}=1$ (adimensional). | A velocidade no ar é igual a $c$ no modelo do enunciado. |
| «A velocidade de propagação do feixe laser na solução aquosa e o índice de refração que a solução aquosa tem.» | Alínea a), 10%: $v_s$ e $n_s$, a calcular. | Usar a relação ondulatória e a definição do índice de refração. |
| «o índice de refração do vidro denso que contém a solução aquosa é de $n_v=1,554$» | ✅ (4) $n_v=1,554$ (adimensional). | Comparar os índices do meio incidente (solução) e transmitido (vidro). |
| «qual o ângulo mínimo de incidência do feixe na solução aquosa, tal como se mostra na figura, de forma que o feixe não se propague no interior do vidro.» | Alínea b), 10%: ângulo mínimo para impedir a transmissão na parede lateral B. | Testar primeiro se a condição de reflexão interna total é possível; não aplicar mecanicamente o arco-seno. |
| «A intensidade do feixe laser quando viaja na solução aquosa é de 0,26 W/m²» | ✅ (5) $I_s=0,26\ \mathrm{W/m^2}$. | A intensidade média está relacionada com as amplitudes dos campos. |
| «qual a intensidade do campo elétrico e do campo magnético, nesta solução?» | Alínea c), 10%: interpretamos «intensidade» dos campos como módulos máximos $E_m$ e $B_m$, não como intensidade da radiação nem valores instantâneos. | Usar a relação entre as amplitudes e a intensidade média; adaptar a relação entre campos à velocidade no meio. |

**Matéria:** refração, propagação de ondas eletromagnéticas e reflexão interna total. Não são necessários dados de potência, dimensões do recipiente ou tempo de viagem.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Meios estacionários, homogéneos, transparentes e isotrópicos; refração convencional. | O exercício descreve um laser que atravessa ar, solução e vidro, sem referir absorção, movimento ou anisotropia. | Conservação da frequência; velocidade constante em cada meio; Lei de Snell. |
| (Y) | A alínea b) refere-se à interface interna solução–vidro, no ponto B, com a incidência medida da normal horizontal. | A figura mostra a incidência na parede e o texto pretende impedir propagação no interior do vidro. | Identificar os índices na ordem correta. |
| (Z) | O laser na solução é modelado localmente como onda plana harmónica, com campos transversais em fase. | O formulário e as aulas tratam este modelo; um laser é aproximadamente monocromático. | Interpretar os módulos máximos e relacionar a intensidade média com os campos. |
| (W) | $\mu_s\simeq\mu_0$ (solução aquosa aproximadamente não magnética). | É uma aproximação usual para soluções aquosas comuns, mas a composição magnética não é indicada. | Obter valores numéricos na alínea c) com a expressão de intensidade do formulário. |

**Limitações:** não sabemos os ângulos iniciais em A ou B, a permeabilidade magnética da solução, nem a solução oficial do professor. O resultado de b) não depende do valor do ângulo inicialmente desenhado. Sem (W), c) tem apenas resposta paramétrica. Os sentidos dos campos individuais não são solicitados nem determinados pela polarização no enunciado.

## 4. Fórmulas originais do formulário, símbolos e unidades SI

As páginas referem-se à numeração das páginas do PDF. As constantes são da página 2: $c=3,0\times10^8\ \mathrm{m/s}$ e $\mu_0=4\pi\times10^{-7}\ \mathrm{N/A^2}$. Não são dados diretos do enunciado.

### F1 — Definição de índice de refração (Formulário, p. 2)

$$n=\frac{c}{v}$$

Justificação: (1)–(3) e pedido de índice e velocidade em a); hipótese (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n$ | Índice de refração do meio | 1 (adimensional) |
| $c$ | Velocidade da luz no vácuo | m/s |
| $v$ | Velocidade de propagação no meio | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_{ar}$ | 1 | 1 | 1, ✅ (3) |
| $v_{ar}$ | m/s | m/s | igual a $c$, por F1 e (3) |
| $c$ | m/s | m/s | $3,0\times10^8$, constante do formulário |
| $v_s$ | m/s | m/s | a calcular [2] |
| $n_s$ | 1 | 1 | a calcular [3] |

### F2 — Relação ondulatória (Formulário, p. 1)

$$c=\lambda f,\qquad f=\frac1T,\qquad v=\frac{dx}{dt}$$

Justificação: (1), (2), (3); pretende-se determinar velocidade na solução. Hipótese (X). Para uma onda que avança um comprimento de onda durante um período, a última expressão integrada para velocidade constante dá $v=\lambda/T$. Como $f=1/T$, resulta $v=\lambda f$. Esta dedução é confirmada em Aulas_8_9.pdf, p. 8, diapositivo 32. A mesma página afirma que a frequência é a mesma nos dois meios.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c,v$ | Velocidades no vácuo e no meio | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz = s⁻¹ |
| $T$ | Período | s |
| $x$ | Coordenada na direção de propagação | m |
| $t$ | Tempo | s |
| $dx,dt$ | Diferenciais de posição e tempo | m, s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $\lambda_{ar}$ | m | m | $660\times10^{-9}$, (1), conversão na secção 5 |
| $\lambda_s$ | m | m | $465\times10^{-9}$, (2), conversão na secção 5 |
| $f_{ar}=f_s$ | Hz | Hz | a calcular [1] |
| $v_s$ | m/s | m/s | a calcular [2] |
| $T,x,t,dx,dt$ | s, m, s, m, s | SI | auxiliares da dedução; não exigem valores numéricos |

### F3 — Lei de Snell (Formulário, p. 2)

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

Justificação: (4), geometria da interface na figura, pedido de não transmissão em b); hipóteses (X), (Y). Os ângulos medem-se relativamente à normal, não à parede.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1,n_2$ | Índices dos meios incidente e transmitido | 1 |
| $\theta_{incidente},\theta_{refratado}$ | Ângulos com a normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_1=n_s$ | 1 | 1 | a calcular [3] |
| $n_2=n_v$ | 1 | 1 | 1,554, ✅ (4) |
| $\theta_{incidente}=i_B$ | rad | ° | variável, ângulo não dado |
| $\theta_{refratado}=r_B$ | rad | ° | variável, 90° apenas na situação crítica, se existir |

### F4 — Ângulo crítico (Formulário, p. 2)

$$\theta_{critico}=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

Justificação: pedido de impedir a propagação no vidro, (4), (X), (Y). A condição de validade é expressamente dada na sebenta, p. 9, diapositivo 35: $n_{incidente}>n_{transmitido}$. O arco-seno é a função inversa do seno, não o inverso multiplicativo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\theta_c$ | Ângulo crítico | rad |
| $n_{incidente},n_{transmitido}$ | Índices de refração na ordem de propagação | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\theta_c$ | rad | ° | existência a verificar [4] |
| $n_{incidente}$ | 1 | 1 | $n_s$, a calcular [3] |
| $n_{transmitido}$ | 1 | 1 | $n_v=1,554$, (4) |

### F5 — Intensidade média e relação entre campos no vácuo (Formulário, p. 1)

$$I=|\vec S|_{médio}=\frac{1}{2\mu_0}E_mB_m,\qquad c=\frac{E_m}{B_m}$$

Justificação: (5) e pedido de módulos dos campos, hipóteses (Z), (W). A segunda expressão é para o vácuo, não para a solução: a relação material será deduzida de F6, em vez de substituir $v_s$ por $c$ sem justificação. A primeira expressão usa $\mu_0$, pelo que o cálculo numérico da intensidade no material fica condicionado a (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I,|\vec S|_{médio}$ | Intensidade média ou fluxo médio de energia por unidade de área | W/m² |
| $E_m$ | Amplitude (módulo máximo) do campo elétrico | V/m = N/C |
| $B_m$ | Amplitude do campo magnético | T |
| $\mu_0,\mu_s$ | Permeabilidade magnética do vácuo e da solução | N/A² |
| $c,v_s$ | Velocidade da luz no vácuo e na solução | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I_s$ | W/m² | W/m² | 0,26, (5) |
| $E_m$ | V/m | V/m | a calcular [5] |
| $B_m$ | T | T | a calcular [6] |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$, formulário p. 2 |
| $\mu_s$ | N/A² | N/A² | desconhecida; aproximada por $\mu_0$ em (W) |
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $v_s$ | m/s | m/s | a calcular [2] |

### F6 — Fundamento da relação entre campos no meio (Formulário, p. 1)

$$E=E_m\sin(\omega t-kx),\qquad B=B_m\sin(\omega t-kx)$$
$$\omega=2\pi f,\qquad k=\frac{2\pi}{\lambda}$$
$$\Phi_m=\int\vec B\cdot d\vec A,\qquad \varepsilon_{induzida}=-\frac{d\Phi_m}{dt}$$
$$\vec F=q\vec E,\qquad W=\vec F\cdot\vec d,\qquad \varepsilon=\frac{E_{transformada}}{Q}$$

Justificação: (5), pedido dos campos na solução (não no vácuo), (X), (Z). Com estas relações do formulário e a definição de f.e.m. como trabalho por carga, deduzimos $E_m=v_s B_m$ na secção 6. Não é introduzida como nova fórmula física sem demonstração.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E,B$ | Campos instantâneos | V/m, T |
| $E_m,B_m$ | Amplitudes dos campos | V/m, T |
| $\omega,k$ | Frequência angular, número de onda | rad/s, rad/m |
| $t,x$ | Tempo e coordenada de propagação | s, m |
| $f,\lambda$ | Frequência, comprimento de onda | Hz, m |
| $\Phi_m$ | Fluxo magnético | Wb |
| $\vec B,d\vec A$ | Campo magnético e elemento de área orientado | T, m² |
| $\varepsilon_{induzida},\varepsilon$ | Força eletromotriz | V |
| $\vec F,q$ | Força elétrica e carga de prova | N, C |
| $W,\vec d$ | Trabalho e deslocamento | J, m |
| $E_{transformada},Q$ | Energia transferida e carga | J, C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E_m,B_m$ | V/m, T | SI | a calcular [5], [6] |
| $\lambda$ | m | m | $\lambda_s=465\times10^{-9}$, (2) |
| $f$ | Hz | Hz | a calcular [1] |
| $E,B,\omega,k,t,x$ | V/m, T, rad/s, rad/m, s, m | SI | variáveis ou parâmetros auxiliares, sem cálculo numérico necessário |
| $\Phi_m,\vec B,d\vec A,\varepsilon_{induzida},\varepsilon$ | Wb, T, m², V, V | SI | auxiliares da dedução, eliminados |
| $\vec F,q,W,\vec d,E_{transformada},Q$ | N, C, J, m, J, C | SI | auxiliares da dedução de trabalho por carga, eliminados |

### Confirmação nas sebentas

| Documento | Página PDF | Diapositivo | Informação utilizada |
|---|---|---|---|
| Aulas_8_9.pdf | 3 | 9–10 | Onda harmónica, período, frequência e comprimento de onda |
| Aulas_8_9.pdf | 5 | 18–20 | Campos perpendiculares, equações harmónicas, intensidade média |
| Aulas_8_9.pdf | 8 | 29–31 | Refração, ângulos com as normais, aproximação à normal quando o índice aumenta |
| Aulas_8_9.pdf | 8 | 32 | $v=\lambda f$, $n=c/v$, frequência conservada e relação entre índices e comprimentos de onda |
| Aulas_8_9.pdf | 9 | 33–35 | Lei de Snell; reflexão interna total; condição explícita $n_1>n_2$ |
| aula_6_7.pdf | 6 | 24–25 | Fluxo magnético e Lei de Faraday |
| Aula 4_5.pdf | 3 | 9 | Definição de força eletromotriz como trabalho por carga |

## 5. Tabelas por meio, conversões e incógnitas

### Ar (incidente em A)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Índice | $n_{ar}$ | (3) 1 | Nenhuma | 1 |
| Comprimento de onda | $\lambda_{ar}$ | (1) 660 nm | $660\times10^{-9}\ \mathrm m$ | $6,60\times10^{-7}\ \mathrm m$ |
| Velocidade | $v_{ar}$ | (3), F1 | $c/1$ | $3,0\times10^8\ \mathrm{m/s}$ |
| Frequência | $f_{ar}$ | Não fornecida | F2 | a calcular [1] |

### Solução aquosa

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Comprimento de onda | $\lambda_s$ | (2) 465 nm | $465\times10^{-9}\ \mathrm m$ | $4,65\times10^{-7}\ \mathrm m$ |
| Frequência | $f_s$ | Conservação, (X) | Igual a $f_{ar}$ | a calcular [1] |
| Velocidade | $v_s$ | (2), [1] | F2 | a calcular [2] |
| Índice | $n_s$ | [2] | F1 | a calcular [3] |
| Intensidade média | $I_s$ | (5) | Já SI | $0,26\ \mathrm{W/m^2}$ |
| Permeabilidade | $\mu_s$ | Não fornecida | Hipótese (W) | $\simeq\mu_0$ |
| Amplitude elétrica | $E_m$ | Não dada | F5–F6 | a calcular [5] |
| Amplitude magnética | $B_m$ | Não dada | F5–F6 | a calcular [6] |

### Vidro denso e interface lateral B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Índice do vidro | $n_v$ | (4) 1,554 | Nenhuma | 1,554 |
| Índice incidente | $n_s$ | [3] | F1 | a calcular [3] |
| Incidência mínima para RIT | $\theta_c$ | Pedido b) | Testar validade de F4 | a verificar [4] |

O prefixo nano significa $10^{-9}$. Não é necessário converter os ângulos para radianos no cálculo com a calculadora em modo DEG; a unidade SI é o radiano. Os cálculos mantêm precisão até ao fim.

## 6. Resolução sequencial

### Alínea a) (10%) — Velocidade e índice de refração da solução

#### 🟧 [1] Calcular a frequência da luz

**Objetivo:** obter a frequência comum aos meios para calcular a velocidade dentro da solução.

**Fórmula original:** F1 (p. 2), $n=c/v$, e F2 (p. 1), $c=\lambda f$.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $n_{ar}$ | 1 | 1, (3) |
| $v_{ar}$ | m/s | $c/n_{ar}=c$, F1 |
| $c$ | m/s | $3,0\times10^8$, formulário |
| $\lambda_{ar}$ | m | $660\times10^{-9}$, (1) |
| $f_{ar},f_s$ | Hz | a calcular [1] |

**Substituição e cálculo:** como $v_{ar}=c$ e $f_s=f_{ar}$ (X),

$$f_{ar}=\frac{c}{\lambda_{ar}}=\frac{3,0\times10^8\ \mathrm{m/s}}{660\times10^{-9}\ \mathrm m}$$
$$f_{ar}=\frac{3,0}{660}\times10^{17}\ \mathrm{s^{-1}}$$

**Resultado [1]:**

$$\boxed{f_s=f_{ar}=4,545454545\ldots\times10^{14}\ \mathrm{Hz}}$$

**Ligação:** a frequência conservada é necessária no cálculo da velocidade [2].

#### 🟧 [2] Calcular a velocidade de propagação na solução

**Fórmula original:** F2 (p. 1), $v=dx/dt$, $f=1/T$; a relação $v=\lambda f$ deduzida na secção 4 também é indicada na sebenta p. 8, diap. 32.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $v_s$ | m/s | a calcular [2] |
| $\lambda_s$ | m | $465\times10^{-9}$, (2) |
| $f_s$ | Hz | $4,545454545\ldots\times10^{14}$, [1] |
| $T,x,t,dx,dt$ | s, m, s, m, s | auxiliares da dedução de F2; eliminados |

**Substituição:**

$$v_s=\lambda_s f_s=(465\times10^{-9}\ \mathrm m)\left(\frac{3,0\times10^8}{660\times10^{-9}}\ \mathrm{Hz}\right)$$

**Cálculo:**

$$v_s=\frac{465}{660}\times3,0\times10^8\ \mathrm{m/s}$$

**Resultado [2]:**

$$\boxed{v_s=2,1136363636\ldots\times10^8\ \mathrm{m/s}}$$

A velocidade é inferior à do ar, como esperado pela diminuição do comprimento de onda à frequência constante. **Ligação:** utilizar [2] na definição de índice.

#### 🟧 [3] Calcular o índice de refração

**Fórmula original:** F1 (Formulário, p. 2).

$$n=\frac{c}{v}$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $n_s$ | 1 | a calcular [3] |
| $c$ | m/s | $3,0\times10^8$, formulário p. 2 |
| $v_s$ | m/s | $2,1136363636\ldots\times10^8$, [2] |

**Substituição e cálculo:**

$$n_s=\frac{3,0\times10^8\ \mathrm{m/s}}{2,1136363636\ldots\times10^8\ \mathrm{m/s}}=\frac{660}{465}=\frac{44}{31}$$

**Resultado [3]:**

$$\boxed{n_s=1,4193548387\ldots}$$

O índice é adimensional, pois é uma razão entre velocidades. Como verificação, a relação da sebenta p. 8, diap. 32, $n_{ar}\lambda_{ar}=n_s\lambda_s$, conduz ao mesmo valor.

**Respostas da alínea a):**

$$\boxed{v_s\approx2,11\times10^8\ \mathrm{m/s}\quad;\quad n_s\approx1,42}$$

Não foi fornecida resposta oficial. **Ligação:** o índice [3] é indispensável para decidir se existe reflexão interna total em b).

### Alínea b) (10%) — Ângulo mínimo para impedir a propagação no vidro

#### 🟧 [4] Verificar se existe ângulo crítico na interface solução–vidro

**Fórmulas originais:** F3 e F4 (Formulário, p. 2).

$$n_1\sin\theta_i=n_2\sin\theta_r$$
$$\theta_c=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

**Condição de aplicação (sebenta p. 9, diap. 35):** a reflexão interna total só ocorre do meio de maior índice para o de menor índice, isto é, $n_{incidente}>n_{transmitido}$, com incidência superior ao ângulo crítico.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_{incidente}=n_s$ | 1 | 1 | $44/31=1,4193548\ldots$, [3] |
| $n_{transmitido}=n_v$ | 1 | 1 | 1,554, (4) |
| $\theta_c$ | rad | ° | existência a verificar [4] |
| $i_B$ | rad | ° | variável; não dado |
| $r_B$ | rad | ° | variável; teria de ser 90° no limiar crítico |

**Substituição (teste de validade):**

$$n_s=1,4193548\ldots < 1,554=n_v$$

A condição necessária falha. Para demonstrar matematicamente, admitimos por instantes que exista um ângulo crítico, correspondente a um raio refratado tangente à interface ($r_B=90^\circ$). Pela Lei de Snell:

$$n_s\sin\theta_c=n_v\sin90^\circ$$
$$\sin\theta_c=\frac{n_v}{n_s}=\frac{1,554}{44/31}=1,094863636\ldots$$

**Cálculo e interpretação:** o seno de um ângulo real nunca pode ultrapassar 1. Portanto, não existe ângulo real cujo seno seja 1,09486. Uma calculadora em modo DEG indicará erro de domínio se tentarmos calcular o arco-seno desse valor. Não é uma falha da calculadora.

**Verificação para qualquer incidência:**

$$\sin r_B=\frac{n_s}{n_v}\sin i_B$$

Como $0\leq\sin i_B\leq1$ e $n_s/n_v<1$, o raio refratado nunca atinge 90°. Em incidência não rasante existe transmissão no vidro, podendo coexistir reflexão parcial. Uma incidência exatamente rasante não é um feixe que atravessa a interface e não constitui reflexão interna total.

**Resposta da alínea b), [4]:**

$$\boxed{\text{Não existe ângulo crítico real na interface solução–vidro.}}$$

Logo, **não existe o ângulo mínimo pedido** com os dados do enunciado. A luz passa de um meio de menor índice para outro de maior índice. A resposta não muda se o professor pretendia o ângulo de entrada na superfície ar–solução: nenhum ajuste de entrada produz reflexão interna total na interface solução–vidro. A reflexão numa eventual interface posterior vidro–ar é um fenómeno diferente e não impede que a luz já se tenha propagado no vidro.

Não foi fornecida resposta oficial. Não se inverteu o quociente dos índices nem se alterou o valor 1,554 para forçar um resultado numérico. **Ligação:** a alínea c) é independente da existência de reflexão interna total; utiliza [2] e (5).

### Alínea c) (10%) — Amplitudes dos campos elétrico e magnético

#### Preparação de [5] — Deduzir a relação entre campos dentro da solução

A expressão original $c=E_m/B_m$ de F5 é válida para uma onda no vácuo. Aqui [2] fornece outra velocidade. Precisamos de uma dedução, não de usar a velocidade errada.

**Fórmulas originais:** F6 (p. 1), $\varepsilon_{induzida}=-d\Phi_m/dt$, $\Phi_m=\int\vec B\cdot d\vec A$, equações harmónicas, $\omega=2\pi f$, $k=2\pi/\lambda$. Para interpretar a f.e.m. como trabalho por carga utilizamos ainda $\vec F=q\vec E$, $W=\vec F\cdot\vec d$ e $\varepsilon=E_{transformada}/Q$ (p. 1); sebenta Aula 4_5, p. 3, diap. 9. Hipóteses (X), (Z).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $E_m,B_m$ | V/m, T | a calcular [5], [6] |
| $E(x,t),B(x,t)$ | V/m, T | funções harmónicas de F6 |
| $\omega,k$ | rad/s, rad/m | parâmetros de F6, eliminados |
| $\lambda_s,f_s$ | m, Hz | (2), [1] |
| $v_s$ | m/s | [2] |
| $t,x,dx,h,u$ | s, m, m, m, m | variáveis geométricas auxiliares, sem valor fixo |
| $\Phi_m,d\vec A$ | Wb, m² | fluxo e elemento de área, eliminados |
| $\varepsilon_{induzida},\varepsilon$ | V | f.e.m., eliminada |
| $\vec F,q,W,\vec d,E_{transformada},Q$ | N, C, J, m, J, C | trabalho por carga; eliminados |

**Demonstração (para compreender; no exame pode ser abreviada se a relação material tiver sido autorizada):**

1. Escolhemos um referencial local em que a onda avança em $+x$, o campo elétrico oscila segundo $y$ e o magnético segundo $z$, sem impor esta direção ao desenho real. Os campos são $E(x,t)=E_m\sin(\omega t-kx)$ e $B(x,t)=B_m\sin(\omega t-kx)$.
2. Consideramos um pequeno retângulo no plano $xy$, de lados $dx$ e $h$. A circulação do campo elétrico, ou trabalho elétrico por carga ao percorrer o contorno, é a f.e.m. induzida. Os lados paralelos a $x$ não contribuem; os outros dois dão $h[E(x+dx,t)-E(x,t)]$.
3. O fluxo magnético através do retângulo é $h\int_x^{x+dx} B(u,t)\,du$. Pela Lei de Faraday:

$$h[E(x+dx,t)-E(x,t)]=-\frac{\partial}{\partial t}\left(h\int_x^{x+dx}B(u,t)\,du\right)$$

Dividindo por $h\,dx$ e tomando o limite quando $dx$ tende a zero:

$$\frac{\partial E}{\partial x}=-\frac{\partial B}{\partial t}$$

4. Substituindo as expressões harmónicas e derivando:

$$-k E_m\cos(\omega t-kx)=-\omega B_m\cos(\omega t-kx)$$

A igualdade vale para qualquer fase; para as fases de cosseno não nulo podemos cancelar esse fator. Logo:

$$k E_m=\omega B_m$$
$$\frac{E_m}{B_m}=\frac{\omega}{k}=\frac{2\pi f_s}{2\pi/\lambda_s}=\lambda_s f_s=v_s$$

**Relação deduzida a utilizar em [5] e [6]:**

$$E_m=v_sB_m$$

Não foi usada uma fórmula externa de amplitude: deduzimos a relação local das leis do formulário. No vácuo, $v_s$ seria substituído por $c$, recuperando a expressão original F5.

#### 🟧 [5] Calcular a amplitude do campo elétrico

**Objetivo:** usar a intensidade média e eliminar a amplitude magnética desconhecida.

**Fórmula original:** F5, p. 1.

$$I=\frac{E_mB_m}{2\mu_0}$$

Por (W), a permeabilidade da solução é aproximadamente $\mu_0$; por (Z), utilizamos a média harmónica. Da dedução anterior, $B_m=E_m/v_s$.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $I_s$ | W/m² | 0,26, (5) |
| $E_m$ | V/m | a calcular [5] |
| $B_m$ | T | a calcular [6]; eliminado nesta conta |
| $\mu_0$ | N/A² | $4\pi\times10^{-7}$, formulário p. 2, hipótese (W) |
| $v_s$ | m/s | $2,1136363636\ldots\times10^8$, [2] |

**Substituição algébrica:**

$$I_s=\frac{E_m(E_m/v_s)}{2\mu_0}=\frac{E_m^2}{2\mu_0v_s}$$
$$E_m^2=2\mu_0v_sI_s$$
$$E_m=\sqrt{2\mu_0v_sI_s}$$

Escolhemos a raiz positiva, pois a amplitude é um módulo máximo.

**Substituição numérica com unidades:**

$$E_m=\sqrt{2(4\pi\times10^{-7}\ \mathrm{N/A^2})(2,1136363636\ldots\times10^8\ \mathrm{m/s})(0,26\ \mathrm{W/m^2})}$$

**Cálculo:**

$$E_m^2\approx138,1158377\ \mathrm{(V/m)^2}$$

**Resultado [5], condicionado a (W):**

$$\boxed{E_m\approx11,75226944\ \mathrm{V/m}}$$

**Ligação:** utilizamos a amplitude elétrica sem arredondamentos intermédios para obter a amplitude magnética.

#### 🟧 [6] Calcular a amplitude do campo magnético

**Fórmula original:** F5 (p. 1), $c=E_m/B_m$ no vácuo. No material, deduzimos acima de F6 a relação $v_s=E_m/B_m$.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $B_m$ | T | a calcular [6] |
| $E_m$ | V/m | $11,75226944\ldots$, [5] |
| $v_s$ | m/s | $2,1136363636\ldots\times10^8$, [2] |

**Substituição e cálculo:**

$$B_m=\frac{E_m}{v_s}=\frac{11,75226944\ldots\ \mathrm{V/m}}{2,1136363636\ldots\times10^8\ \mathrm{m/s}}$$

**Resultado [6], condicionado a (W):**

$$\boxed{B_m\approx5,56021350\times10^{-8}\ \mathrm T}$$

**Respostas da alínea c):**

$$\boxed{E_m\approx11,8\ \mathrm{V/m}\quad;\quad B_m\approx5,56\times10^{-8}\ \mathrm T}$$

A dois algarismos significativos, atendendo a $I_s=0,26$, os resultados são aproximadamente $12\ \mathrm{V/m}$ e $5,6\times10^{-8}\ \mathrm T$. As amplitudes não são intensidades energéticas e têm unidades diferentes. Não foi fornecida resposta oficial.

**Se não for permitida a hipótese (W):** a permeabilidade da solução não é fornecida. Para o modelo harmónico isotrópico e sem perdas, a expressão do fluxo médio deve usar a permeabilidade do meio, em vez da do vácuo; esta é uma extensão material da expressão F5, não uma fórmula adicional impressa no formulário. Nesse caso, a resposta fica condicionada a $\mu_s$: os valores acima são multiplicados por $\sqrt{\mu_s/\mu_0}$. Não existe uma resposta numérica única sem conhecer essa propriedade ou aceitar (W).

## 7. Verificação e interpretação

| Verificação | Operação ou argumento | Conclusão |
|---|---|---|
| Velocidade | $v_s/c=465/660<1$ | Luz mais lenta na solução |
| Índice | $n_s=44/31>1$ | Coerente com velocidade menor que $c$ |
| Frequência | $v_s/\lambda_s=f_{ar}$ | Conservação entre meios |
| Reflexão interna total | $n_v/n_s=1,09486\ldots>1$ | Não existe ângulo crítico real para solução–vidro |
| Relação entre campos | $E_m/B_m\approx2,113636\times10^8\ \mathrm{m/s}$ | Recupera a velocidade na solução, não $c$ |
| Intensidade média | $E_mB_m/(2\mu_0)\approx0,26\ \mathrm{W/m^2}$ | Recupera (5), com (W) |

Verificação dimensional de [5]: $\mu_0 v_s I_s$ tem unidades $\mathrm{(N/A^2)(m/s)(W/m^2)}=\mathrm{(V/m)^2}$, pois $\mathrm{N=A\,V\,s/m}$ e $\mathrm{W=A\,V}$. A raiz quadrada dá V/m. Em [6], $(\mathrm{V/m})/(\mathrm{m/s})=\mathrm{V\,s/m^2}=\mathrm T$.

**Modelo versus realidade:** solução transparente, homogénea, feixe harmónico e aproximação não magnética. A polarização e as fases não são dadas, pelo que não se determinam vetores instantâneos. A figura não permite inferir ângulos numéricos. A presença da parede exterior vidro–ar não torna possível a reflexão interna total na interface anterior solução–vidro.

## 8. Resumo para o exame

| Alínea | Resultado | Observação |
|---|---|---|
| a) (10%) | $v_s\approx2,11\times10^8\ \mathrm{m/s}$; $n_s\approx1,42$ | Frequência conservada: $f\approx4,55\times10^{14}\ \mathrm{Hz}$. |
| b) (10%) | Não existe ângulo mínimo de RIT solução–vidro | $n_s<n_v$; arco-seno de 1,09486 não existe nos reais. |
| c) (10%) | $E_m\approx11,8\ \mathrm{V/m}$; $B_m\approx5,56\times10^{-8}\ \mathrm T$ | Condicionado a solução aproximadamente não magnética e modelo harmónico. |

**Matéria?** «comprimento de onda ... no ar ... solução aquosa» → refração e ondas; «não se propague no interior do vidro» → reflexão interna total; «intensidade do feixe laser» → intensidade média e campos.

**Fórmulas?** F1 e F2 para a velocidade e índice; F3–F4 para verificar a possibilidade de reflexão interna total; F5–F6 para as amplitudes no meio material.

**Hipóteses?** (X) meios homogéneos e estacionários, (Y) interface solução–vidro, (Z) modelo harmónico e (W) permeabilidade aproximadamente igual à do vácuo.

**O que memorizar?** Frequência conserva-se na refração; o comprimento de onda altera-se com a velocidade. Medir ângulos da normal. Antes de calcular o ângulo crítico, verificar se o índice incidente é maior. Não inverter os índices para obter um arco-seno válido. Não aplicar a relação de amplitude do vácuo a um meio material sem justificação. Distinguir amplitude de campo e intensidade média da radiação.

**Entrega:** o PNG e este Markdown devem permanecer na mesma pasta. No VS Code, abrir este ficheiro e premir `Ctrl + Shift + V`. O caminho da imagem é relativo. A pré-visualização local no VS Code do aluno não foi testada.
