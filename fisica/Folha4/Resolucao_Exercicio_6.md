![alt text](image-25.png)
![alt text](image-24.png)

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «distância de 431 anos-luz» | ✅ (1) $r=431\,\mathrm{al}$ | Distância radial; permite determinar a área de uma esfera, sob (X). |
| «2,2×10³ vezes superior à do Sol» | ✅ (2) $q=P/P_{Sol}=2,2\times10^3$ | Relação aritmética para obter a potência total. |
| «Psol = 3,90×10²⁶ W» | ✅ (3) $P_{Sol}=3,90\times10^{26}\,\mathrm W$ | Potência de referência. |
| «Desprezando a absorção da atmosfera» | ✅ (4) absorção atmosférica desprezada | Permite usar a intensidade calculada junto à Terra sem correção atmosférica. |
| «determine as amplitudes do campo elétrico e magnético» | $E_m$, $B_m$: a calcular | Intensidade média e relação entre amplitudes no vazio. |
| «deve responder a um campo elétrico ou a um campo magnético?» | escolha do detetor [8] | Interpretar os campos e explicitar limites da comparação. |

Um ano-luz é uma **distância**, não um tempo: corresponde à distância percorrida pela luz no vazio durante um ano. Potência é energia por unidade de tempo; intensidade é potência por unidade de área. A amplitude é o valor máximo do módulo de um campo no modelo harmónico.

## 2. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Emissão isotrópica e potência média constante no modelo | O enunciado fornece potência total e distância, sem distribuição angular | Usar a área esférica; sem isto a intensidade local não é determinada. |
| (Y) | Propagação no vazio, sem perdas interestelares; absorção atmosférica desprezada por ✅ (4) | Modelo simplificado de propagação entre estrela e Terra | Usar $c$, $\mu_0$ e conservação da potência. |
| (Z) | Onda local harmónica aproximadamente plana ou amplitudes harmónicas equivalentes | A distância é enorme; a pergunta pede amplitudes e o formulário usa valores máximos harmónicos | Relacionar intensidade média com $E_m,B_m$. Luz estelar real é policromática e não tem uma amplitude sinusoidal única. |
| (W) | Ano de 365,25 dias, escolha convencional | Conversão de ano-luz | Converter distância; usar 365 dias não altera os resultados relevantes. |

A orientação dos campos no desenho é ilustrativa, não um dado. Não são fornecidas sensibilidades dos instrumentos nem polarização definida.

**Sebentas:** Aulas_8_9.pdf, página PDF 5, diapositivos 18 (campos perpendiculares), 19 (velocidade no vazio), 20 (Poynting e intensidade média); página PDF 6, diapositivo 21 (potência média distribuída pela esfera de área $4\pi r^2$). Na página PDF 6, diapositivo 22, descreve-se a produção de ondas por cargas oscilantes em antenas. A escolha de detetor abaixo é uma interpretação, não uma regra universal retirada da sebenta.

## 3. Fórmulas originais, unidades SI e aplicação

### F1 — Velocidade (Formulário, p. 1)

$$v=\frac{dx}{dt}$$

✅ (1) exige converter ano-luz; (Y), (W). Para velocidade constante, integrar dá $\Delta x=v\Delta t$, com $v=c$ no vazio.

| Símbolo | Significado | SI |
|---|---|---|
| $v$ | velocidade | m/s |
| $x$ | posição ao longo do percurso | m |
| $t$ | tempo | s |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $v=c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $\Delta t$ | s | s | 1 ano convertido em [1] |
| $\Delta x$ | m | m | a calcular [1] |

### F2 — Intensidade (Formulário, p. 1)

$$I=\frac{P}{\text{área}}=\frac{\text{Energia}}{\text{tempo}\times\text{área}}$$

✅ (1), (2), (3), (4) e (X), (Y) justificam a aplicação. Usaremos a primeira igualdade; não precisamos da energia nem do intervalo de emissão.

| Símbolo | Significado | SI |
|---|---|---|
| $I$ | intensidade média | W/m² |
| $P$ | potência média | W |
| $A$ | área | m² |
| Energia | energia emitida | J |
| tempo | intervalo de emissão | s |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I$ | W/m² | W/m² | a calcular [5] |
| $P$ | W | W | a calcular [3] |
| $A$ | m² | m² | a calcular [4] |
| Energia | J | J | não fornecida, não necessária |
| tempo | s | s | não fornecido, não necessário |

### F3 — Intensidade média e campos (Formulário, p. 1)

$$I=|\vec S|_{\mathrm{médio}}=\frac{1}{2\mu_0}E_m B_m$$

✅ (2), (3), (4) e pedido das amplitudes; (X), (Y), (Z).

| Símbolo | Significado | SI |
|---|---|---|
| $I, \lvert\vec S\rvert_{\mathrm{médio}}$ | intensidade média | W/m² |
| $\mu_0$ | permeabilidade do vazio | T·m/A |
| $E_m$ | amplitude elétrica | V/m |
| $B_m$ | amplitude magnética | T |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I$ | W/m² | W/m² | a calcular [5] |
| $\mu_0$ | T·m/A | T·m/A | $4\pi\times10^{-7}$, formulário p. 2 |
| $E_m$ | V/m | V/m | a calcular [6] |
| $B_m$ | T | T | a calcular [7] |

### F4 — Relação entre amplitudes (Formulário, p. 1)

$$c=\frac{E_m}{B_m}$$

Pedido de ambos os campos e (Y), (Z).

| Símbolo | Significado | SI |
|---|---|---|
| $c$ | velocidade da luz no vazio | m/s |
| $E_m$ | amplitude elétrica | V/m |
| $B_m$ | amplitude magnética | T |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $E_m$ | V/m | V/m | a calcular [6] |
| $B_m$ | T | T | a calcular [7] |

## 4. Tabelas por objeto e região — antes dos cálculos

### Sol e Estrela Polar

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potência solar | $P_{Sol}$ | ✅ (3) | já em SI | $3,90\times10^{26}$ W |
| Razão de potências | $q$ | ✅ (2) | já adimensional | $2,2\times10^3$ |
| Potência da estrela | $P$ | [3] | multiplicar | a calcular |

### Região de propagação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ano-luz | $d_{al}$ | (W), F1 | converter ano em segundos e multiplicar por $c$ | a calcular [1] |
| Distância | $r$ | ✅ (1) | multiplicar por $d_{al}$ | a calcular [2] |
| Área | $A$ | (X) | geometria esférica | a calcular [4] |

### Terra

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Intensidade média | $I$ | ✅ (4), (X), (Y) | F2 | a calcular [5] |
| Campo elétrico | $E_m$ | pedido | F3 e F4 | a calcular [6] |
| Campo magnético | $B_m$ | pedido | F4 | a calcular [7] |
| Detetor | — | pedido | interpretação | a determinar [8] |

## 5. Resolução sequencial

### 🟧 [1] Converter um ano-luz em metros

**Fórmula original:** F1, formulário p. 1, $v=dx/dt$. Integrando a velocidade constante (Y), $d_{al}=c\Delta t$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $d_{al}$ | m | a calcular |
| $c$ | m/s | $3,0\times10^8$, formulário p. 2 |
| $\Delta t$ | s | 1 ano, (W) |

Conversão:

$$\Delta t=365,25\times24\times60\times60\,\mathrm s=31\,557\,600\,\mathrm s$$

$$d_{al}=(3,0\times10^8\,\mathrm{m/s})(31\,557\,600\,\mathrm s)$$

**Resultado [1]:** $d_{al}=9,46728\times10^{15}\,\mathrm m$ por ano-luz. Próximo passo: converter a distância à estrela.

### 🟧 [2] Distância à Terra

**Relação de conversão:** $r=N_{al}d_{al}$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $r$ | m | a calcular |
| $N_{al}$ | número de anos-luz | 431, ✅ (1) |
| $d_{al}$ | m por ano-luz | $9,46728\times10^{15}$, [1] |

$$r=431\times9,46728\times10^{15}\,\mathrm m$$

**Resultado [2]:** $r=4,08039768\times10^{18}\,\mathrm m$. Próximo passo: potência da estrela.

### 🟧 [3] Potência emitida pela Estrela Polar

**Relação aritmética do enunciado:** $P=qP_{Sol}$, ✅ (2), (3).

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $P$ | W | a calcular |
| $q$ | adimensional | $2,2\times10^3$, ✅ (2) |
| $P_{Sol}$ | W | $3,90\times10^{26}$, ✅ (3) |

$$P=(2,2\times10^3)(3,90\times10^{26}\,\mathrm W)=8,58\times10^{29}\,\mathrm W$$

**Resultado [3]:** $P=8,58\times10^{29}\,\mathrm W$. Próximo passo: área de distribuição da potência.

### 🟧 [4] Área da esfera à distância da Terra

**Relação geométrica:** $A=4\pi r^2$, confirmada na sebenta, página 6, diapositivo 21. Hipótese (X). Não se trata da área da Terra nem da secção circular $\pi r^2$.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $A$ | m² | a calcular |
| $r$ | m | $4,08039768\times10^{18}$, [2] |
| $\pi$ | adimensional | constante matemática |

$$A=4\pi(4,08039768\times10^{18}\,\mathrm m)^2$$

$$A=4\pi\times(4,08039768)^2\times10^{36}\,\mathrm{m^2}$$

**Resultado [4]:** $A\approx2,092256125\times10^{38}\,\mathrm{m^2}$. Próximo passo: intensidade média.

### 🟧 [5] Intensidade média junto à Terra

**Fórmula original:** F2, formulário p. 1, $I=P/\text{área}$. Hipóteses (X), (Y) e ✅ (4).

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $I$ | W/m² | a calcular |
| $P$ | W | $8,58\times10^{29}$, [3] |
| $A$ | m² | $2,092256125\times10^{38}$, [4] |

$$I=\frac{8,58\times10^{29}\,\mathrm W}{2,092256125\times10^{38}\,\mathrm{m^2}}$$

$$I=\frac{8,58}{2,092256125}\times10^{-9}\,\mathrm{W/m^2}$$

**Resultado [5]:** $I\approx4,100836364\times10^{-9}\,\mathrm{W/m^2}$. Próximo passo: amplitudes dos campos.

### 🟧 [6] Amplitude do campo elétrico

**Fórmulas originais:** F3 e F4, formulário p. 1:

$$I=\frac{E_mB_m}{2\mu_0},\qquad c=\frac{E_m}{B_m}$$

Hipóteses (Y), (Z). Isolamos $B_m=E_m/c$ e substituímos:

$$I=\frac{E_m(E_m/c)}{2\mu_0}=\frac{E_m^2}{2\mu_0 c}$$

$$E_m^2=2\mu_0 cI\quad\Longrightarrow\quad E_m=\sqrt{2\mu_0 cI}$$

Escolhemos a raiz positiva porque é uma amplitude.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $I$ | W/m² | $4,100836364\times10^{-9}$, [5] |
| $\mu_0$ | T·m/A | $4\pi\times10^{-7}$, formulário p. 2 |
| $c$ | m/s | $3,0\times10^8$, formulário p. 2 |
| $E_m$ | V/m | a calcular |
| $B_m$ | T | a calcular [7]; eliminado por substituição |

$$E_m=\sqrt{2(4\pi\times10^{-7}\,\mathrm{T\,m/A})(3,0\times10^8\,\mathrm{m/s})(4,100836364\times10^{-9}\,\mathrm{W/m^2})}$$

$$E_m=\sqrt{3,092\ldots\times10^{-6}\,\mathrm{V^2/m^2}}$$

**Resultado [6]:** $E_m\approx1,758396364\times10^{-3}\,\mathrm{V/m}$.

Próximo passo: obter a amplitude magnética com F4.

### 🟧 [7] Amplitude do campo magnético

**Fórmula original:** F4, formulário p. 1, $c=E_m/B_m$. Isolando $B_m=E_m/c$ (Y), (Z).

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $B_m$ | T | a calcular |
| $E_m$ | V/m | $1,758396364\times10^{-3}$, [6] |
| $c$ | m/s | $3,0\times10^8$, formulário p. 2 |

$$B_m=\frac{1,758396364\times10^{-3}\,\mathrm{V/m}}{3,0\times10^8\,\mathrm{m/s}}$$

**Resultado [7]:** $B_m\approx5,861321215\times10^{-12}\,\mathrm T$.

**Resposta ao pedido das amplitudes** (duas cifras significativas, de acordo com os dados):

$$\boxed{E_m\approx1,8\times10^{-3}\,\mathrm{V/m}}$$

$$\boxed{B_m\approx5,9\times10^{-12}\,\mathrm T}$$

### 🟧 [8] Escolha do instrumento

**Relação original:** F4, $c=E_m/B_m$, formulário p. 1. Os campos pertencem à mesma onda; a sebenta (p. 5, diapositivos 18–20) descreve essa relação. 

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $E_m$ | V/m | [6] |
| $B_m$ | T | [7] |
| $c$ | m/s | formulário p. 2 |
| Sensibilidade do detetor | depende do instrumento | não fornecida |

$$\frac{E_m}{B_m}=3,0\times10^8\,\mathrm{m/s}$$

Não se pode concluir que um campo é fisicamente mais intenso do que o outro comparando os seus números: têm unidades diferentes. Para luz visível, é razoável preferir um detetor sensível à interação elétrica da luz com a matéria (por exemplo, fotodetetor). Um instrumento sensível ao campo magnético não está excluído em princípio. Sem características de sensibilidade e resposta espectral, não é possível demonstrar qual instrumento é superior. Esta é uma interpretação física, não uma nova fórmula.

## 6. Verificação e comparação com o professor

| Grandeza | Calculado | Professor | Avaliação |
|---|---|---|---|
| $E_m$ | $1,7584\times10^{-3}$ V/m | $1,2\times10^{-3}$ V/m | divergência significativa |
| $B_m$ | $5,8613\times10^{-12}$ T | $5,8\times10^{-12}$ T | próximo; compatível com truncatura |

Os valores do professor não satisfazem simultaneamente F4: $1,2\times10^{-3}/(5,8\times10^{-12})\approx2,07\times10^8\,\mathrm{m/s}$, diferente de $c$. O valor elétrico é próximo do valor eficaz de uma sinusoide (amplitude dividida por $\sqrt2$), mas não podemos saber se foi essa a origem da divergência. O enunciado pede amplitudes, e F3 contém o fator 1/2. Não devemos misturar valor eficaz com amplitude.

Verificação dimensional de F2: W/m². Em F4, (V/m)/(m/s) = V·s/m² = T. Em F3 combinada com F4, $\mu_0 c$ tem unidade V/A; multiplicando por W/m² resulta V²/m². A raiz dá V/m. A potência distribui-se por uma área que cresce com o quadrado da distância; a intensidade é muito pequena. O resultado é condicionado às hipóteses (X)–(Z).

## 7. Resumo para o exame

| Questão | Resposta |
|---|---|
| Matéria? | «energia luminosa», «amplitudes do campo elétrico e magnético» — ondas eletromagnéticas. |
| Fórmulas? | F1 para conversão de distância, F2 para intensidade, F3 e F4 para amplitudes (formulário p. 1). |
| Hipóteses? | Emissão isotrópica, propagação sem perdas, modelo harmónico local, ano convencional. |
| Respostas? | $E_m\approx1,8\times10^{-3}$ V/m; $B_m\approx5,9\times10^{-12}$ T; preferir detetor óptico sensível à interação elétrica, sem alegar superioridade universal. |
| O que memorizar? | Ano-luz é distância; área esférica $4\pi r^2$; intensidade média não é amplitude; verificar $E_m/B_m=c$. |

## 8. Entrega e visualização

Manter `Esquema_Exercicio_6.png` e `Resolucao_Exercicio_6.md` na mesma pasta. Abrir o Markdown no VS Code e premir `Ctrl + Shift + V`. As equações usam delimitadores LaTeX `$` e `$$`.
