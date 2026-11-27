![alt text](image-48.png)
![alt text](image-47.png)

## 1. Leitura do esquema e enunciado

> Uma pilha é ligada a duas lâmpadas dispostas em serie (igual resistência) e posteriormente ligadas em paralelo (a resistência de uma é o dobro da outra). Sabendo que a pilha tem 6 J de energia e fornece 3,0 C de carga a cada um dos circuitos determine a força eletromotriz da pilha assim como a tensão nos terminais de cada uma das lâmpadas.
>
> R: 2,0 V; 1,0 V; 2,0 V.

Temos duas montagens **alternativas**, não simultâneas. O enunciado não apresenta alíneas formais; para estudar, vamos separar a resolução em a) força eletromotriz, b) tensões em série e c) tensões em paralelo. No desenho, L₁ e L₂ são identificadores didáticos; M é a ligação intermédia da série e A e B são os nós comuns do paralelo. As tensões pedidas são os módulos das diferenças de potencial nos terminais das lâmpadas.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma pilha é ligada a duas lâmpadas» | Fonte elétrica; existem duas lâmpadas, ✅ (1) $N=2$ (adimensional). | A pilha transforma energia e disponibiliza uma diferença de potencial. Identificar a pilha não permite, por si só, conhecer a sua tensão. |
| «dispostas em serie (igual resistência)» | ✅ (2) $R_{1s}=R_{2s}=R$ (Ω), valor numérico não indicado. Existe um percurso único. | Lei dos nós, lei de Ohm e lei das malhas: corrente comum e soma das quedas de tensão. |
| «posteriormente ligadas em paralelo (a resistência de uma é o dobro da outra)» | ✅ (3) $R_{1p}=R'$, $R_{2p}=2R'$ (Ω); razão 2, sem valor absoluto. | As lâmpadas partilham dois nós; pela lei das malhas, têm a mesma tensão. As correntes podem ser diferentes. |
| «a pilha tem 6 J de energia» | ✅ (4) $E=6\,\mathrm J$. Energia disponível; a energia transformada será identificada com este valor sob (X). | A definição de f.e.m. relaciona energia transformada e carga. |
| «fornece 3,0 C de carga a cada um dos circuitos» | ✅ (5) $Q=3,0\,\mathrm C$ por montagem; não por lâmpada. | Com (4), permite aplicar a definição de f.e.m. Não permite calcular corrente sem saber o intervalo de tempo. |
| «determine a força eletromotriz da pilha» | 🟧 [1] $\mathcal E$ = a calcular (V). | Definição de f.e.m. |
| «a tensão nos terminais de cada uma das lâmpadas» | 🟧 [2], [3] $V_{1s},V_{2s}$ = a calcular; 🟧 [4], [5] $V_{1p},V_{2p}$ = a calcular (V). | Lei de Ohm, leis de Kirchhoff e identificação dos nós. |

### Conceitos da sebenta

Fonte: `Aula 4_5.pdf`, página 3 (página do PDF), diapositivos 9–12: f.e.m. e tensão terminal (9), leis dos nós e das malhas (10), associação em série (11) e em paralelo (12). A lei de Ohm é desenvolvida na página 2, diapositivo 6.

- **Força eletromotriz (f.e.m.):** energia que a fonte transforma por unidade de carga transportada. Apesar do nome, não é uma força mecânica; mede-se em volts.
- **Tensão:** diferença de potencial entre dois pontos. Um volt corresponde a um joule por coulomb.
- **Série:** componentes atravessados pela mesma corrente, sem ramificação entre eles.
- **Paralelo:** componentes ligados aos mesmos dois nós; a tensão entre os terminais é comum, mas a corrente divide-se.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Os 6 J são a energia transformada pela pilha para fornecer os 3,0 C em cada montagem. | O enunciado associa energia e carga e pede a f.e.m.; não dá outra energia. | Calcular [1]. Se os 6 J forem apenas uma reserva e nem toda for transformada, a f.e.m. não fica determinada. |
| (Y) | Pilha ideal (resistência interna desprezável), com f.e.m. constante. | Não é indicada resistência interna. É o modelo elementar coerente com a pergunta sobre tensões. | Igualar a tensão terminal da pilha à f.e.m. em cada circuito. A f.e.m. [1] não depende desta hipótese. |
| (Z) | Fios ideais e regime de corrente contínua estacionário em cada montagem. | Uma pilha ligada a lâmpadas, sem elementos de armazenamento indicados; estudamos o funcionamento estabelecido. | Identificar nós equipotenciais e aplicar as leis de Kirchhoff. |
| (W) | Usar as resistências efetivas positivas nas condições de funcionamento descritas; em série são iguais e em paralelo uma é dupla da outra. | São relações expressamente indicadas; não se pressupõe que a resistência se mantenha inalterada entre montagens. | Aplicar a lei de Ohm nos pontos de funcionamento e deduzir a divisão da tensão. |

**Atenção:** as duas relações de resistência não podem verificar-se simultaneamente para as mesmas resistências constantes e não nulas. Interpretam-se como condições de funcionamento distintas, tal como o enunciado especifica. Não é necessário inventar valores de resistência, de corrente ou de tempo. Se a pilha for real, a tensão nos terminais sob carga pode ser inferior à f.e.m. (sebenta, p. 3, diap. 9), e faltam dados para determinar numericamente as tensões das lâmpadas.

## 4. Fórmulas originais, símbolos e unidades SI

Todas as expressões físicas de partida abaixo constam do `Formulário.pdf`, página 1. As restantes igualdades usadas na resolução são deduções algébricas ou relações topológicas justificadas.

### F1 — Força eletromotriz

$$\mathcal E=\frac{E_{\mathrm{transformada}}}{Q}$$

Justificação: ✅ (4) e (5), hipótese (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\mathcal E$ | Força eletromotriz | V |
| $E_{\mathrm{transformada}}$ | Energia transformada | J |
| $Q$ | Carga transportada pela fonte | C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\mathcal E$ | V | V | 🟧 [1] A calcular |
| $E_{\mathrm{transformada}}$ | J | J | 6, ✅ (4), (X) |
| $Q$ | C | C | 3,0, ✅ (5) |

### F2 — Lei de Ohm

$$V=RI$$

Justificação: ✅ (2) e (3), lâmpadas caracterizadas pelas respetivas resistências; hipótese (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Tensão no componente | V |
| $R$ | Resistência elétrica | Ω |
| $I$ | Intensidade da corrente no componente | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V$ | V | V | 🟧 [2–5] A calcular |
| $R$ | Ω | Ω | $R$ nas duas lâmpadas em série; $R'$ e $2R'$ em paralelo, ✅ (2), (3); valores absolutos indeterminados |
| $I$ | A | A | Comum em série; repartida em paralelo. Valores numéricos indeterminados; em série cancela-se no raciocínio. |

### F3 — Lei dos nós (primeira lei de Kirchhoff)

$$\sum_i I_i=0$$

Justificação: ✅ (2) e (3), ligações em série ou com ramificação, hipótese (Z). A soma é algébrica: adota-se sinal positivo para correntes que entram e negativo para as que saem.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_i$ | Corrente algébrica de cada ramo incidente no nó | A |
| $i$ | Índice do ramo | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_i$ | A | A | Indeterminado numericamente; ligações ✅ (2), (3) |
| $i$ | — | — | Ramos incidentes no nó analisado |

### F4 — Lei das malhas (segunda lei de Kirchhoff)

$$\sum_i V_i=0$$

Justificação: ✅ (1–3), existência de percursos fechados com fonte e lâmpadas; hipóteses (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de potencial ao atravessar cada componente | V |
| $i$ | Índice do componente na malha | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_i$ (fonte) | V | V | 🟧 [1] A calcular; positivo ao ir do polo negativo para o positivo, (Y) |
| $V_i$ (lâmpada) | V | V | 🟧 [2–5] A calcular; negativo ao atravessar no sentido da corrente |
| $i$ | — | — | Componentes do percurso escolhido |

## 5. Organização das grandezas por objeto

Todos os dados já estão em unidades SI. Não são necessárias conversões numéricas.

### 5.1. Pilha (em cada montagem)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Energia | $E_{\mathrm{transformada}}$ | ✅ (4), (X) | Nenhuma | 6 J |
| Carga fornecida | $Q$ | ✅ (5) | Nenhuma | 3,0 C |
| F.e.m. | $\mathcal E$ | 🟧 [1] | F1 | A calcular |
| Tensão terminal | $V_{\mathrm{pilha}}$ | (Y) | Igual à f.e.m. | A calcular [1] |

### 5.2. Lâmpada L₁ em série

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_{1s}$ | ✅ (2) | Nenhuma | $R$ Ω, indeterminado |
| Corrente | $I_s$ | ✅ (2), (Z) | F3 | Indeterminada |
| Tensão | $V_{1s}$ | 🟧 [2] | F2, F4 | A calcular |

### 5.3. Lâmpada L₂ em série

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_{2s}$ | ✅ (2) | Igual a $R_{1s}$ | $R$ Ω, indeterminado |
| Corrente | $I_s$ | ✅ (2), (Z) | F3 | Indeterminada |
| Tensão | $V_{2s}$ | 🟧 [3] | F2, F4 | A calcular |

### 5.4. Lâmpada L₁ em paralelo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_{1p}$ | ✅ (3) | Nenhuma | $R'$ Ω, indeterminado |
| Corrente | $I_{1p}$ | ✅ (3), (W) | F2 | Indeterminada |
| Tensão | $V_{1p}$ | 🟧 [4] | F4 | A calcular |

### 5.5. Lâmpada L₂ em paralelo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_{2p}$ | ✅ (3) | Dobro de $R_{1p}$ | $2R'$ Ω, indeterminado |
| Corrente | $I_{2p}$ | ✅ (3), (W) | F2 | Indeterminada |
| Tensão | $V_{2p}$ | 🟧 [5] | F4 | A calcular |

### 5.6. Conjuntos

| Conjunto | Grandeza | Dado e referência | Operação | Valor final |
|---|---|---|---|---|
| Série | Tensão total | (Y), (Z) | F4 | A calcular [1]; reparte-se pelas duas lâmpadas |
| Paralelo | Tensão comum | (Y), (Z) | F4 | A calcular [1]; aplica-se a cada ramo |

## 6. Resolução passo a passo

### a) Força eletromotriz da pilha

#### 🟧 [1] Calcular a força eletromotriz

**Objetivo:** determinar a energia que a pilha transforma por coulomb fornecido ao circuito.

**Fórmula original F1 — Formulário, p. 1:**

$$\mathcal E=\frac{E_{\mathrm{transformada}}}{Q}$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\mathcal E$ | A calcular | V | 🟧 [1] |
| $E_{\mathrm{transformada}}$ | 6 | J | ✅ (4), hipótese (X) |
| $Q$ | 3,0 | C | ✅ (5) |

**Substituição:**

$$\mathcal E=\frac{6\,\mathrm J}{3,0\,\mathrm C}$$

**Cálculo:**

$$\mathcal E=2,0\,\mathrm{J/C}=2,0\,\mathrm V$$

**Resultado [1]:**

$$\boxed{\mathcal E=2,0\,\mathrm V}$$

Isto significa que a pilha transforma 2 J de energia por cada coulomb transportado. Sob (Y), a tensão entre os terminais da pilha é também 2,0 V, em cada montagem. A fonte não tem uma tensão de 6 V: os 6 J representam energia, não tensão.

**Resposta da parte a):** 2,0 V. Coincide com o primeiro resultado impresso.

### b) Lâmpadas em série — resistências iguais

#### 🟧 [2] Calcular a tensão na primeira lâmpada

**Objetivo:** descobrir como se reparte a tensão da pilha entre duas lâmpadas de resistências iguais.

**Fórmulas originais F2, F3 e F4 — Formulário, p. 1:**

$$V=RI,\qquad \sum_i I_i=0,\qquad \sum_i V_i=0$$

Dados ✅ (2), hipóteses (Y), (Z), (W).

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\mathcal E$ | 2,0 | V | [1] |
| $R_{1s}$ | $R$ (não indicado) | Ω | ✅ (2) |
| $R_{2s}$ | $R$ (não indicado) | Ω | ✅ (2) |
| $I_{1s},I_{2s}$ | Indeterminados numericamente | A | Mesmo percurso; F3 |
| $V_{1s}$ | A calcular | V | 🟧 [2] |
| $V_{2s}$ | A calcular | V | 🟧 [3] |
| $i$ | Índice de componente ou ramo | — | Nó M ou malha única |

**Dedução antes de substituir:**

No nó M entre as duas lâmpadas só existe uma corrente a entrar e outra a sair. Pela lei dos nós:

$$I_{1s}-I_{2s}=0\quad\Rightarrow\quad I_{1s}=I_{2s}=I_s$$

Aplicando a lei de Ohm às duas lâmpadas:

$$V_{1s}=R I_s,\qquad V_{2s}=R I_s$$

Logo, $V_{1s}=V_{2s}$. Não precisamos de determinar $R$ nem $I_s$ separadamente. A igualdade das tensões resulta simultaneamente de resistências iguais e corrente comum.

Percorremos a malha no sentido da corrente, começando no polo negativo da pilha:

| Elemento atravessado | Variação de potencial | Motivo |
|---|---|---|
| Pilha, do − para o + | $+\mathcal E$ | Aumento de potencial, (Y) |
| L₁ | $-V_{1s}$ | Queda de potencial no sentido da corrente |
| L₂ | $-V_{2s}$ | Queda de potencial no sentido da corrente |

Pela lei das malhas:

$$\mathcal E-V_{1s}-V_{2s}=0$$

Como as tensões são iguais:

$$\mathcal E-2V_{1s}=0\quad\Rightarrow\quad V_{1s}=\frac{\mathcal E}{2}$$

O 2 resulta das duas lâmpadas ✅ (1) e da igualdade demonstrada; não é uma constante física.

**Substituição e cálculo:**

$$V_{1s}=\frac{2,0\,\mathrm V}{2}=1,0\,\mathrm V$$

**Resultado [2]:**

$$\boxed{V_{1s}=1,0\,\mathrm V}$$

Podemos agora obter a tensão na segunda lâmpada sem arredondar dados intermédios.

#### 🟧 [3] Calcular a tensão na segunda lâmpada

**Fórmula original F4 — Formulário, p. 1:**

$$\sum_i V_i=0$$

Dedução da malha anterior: $V_{2s}=\mathcal E-V_{1s}$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\mathcal E$ | 2,0 | V | [1], (Y) |
| $V_{1s}$ | 1,0 | V | [2] |
| $V_{2s}$ | A calcular | V | 🟧 [3] |
| $i$ | Fonte e duas lâmpadas | — | Malha série ✅ (2) |

**Substituição e cálculo:**

$$V_{2s}=2,0\,\mathrm V-1,0\,\mathrm V=1,0\,\mathrm V$$

**Resultado [3]:**

$$\boxed{V_{2s}=1,0\,\mathrm V}$$

**Resposta da parte b):** cada lâmpada tem 1,0 V nos seus terminais. Coincide com o segundo resultado do professor. As duas quedas de potencial somam a tensão da pilha.

### c) Lâmpadas em paralelo — resistências diferentes

#### 🟧 [4] Calcular a tensão na primeira lâmpada

**Objetivo:** verificar a tensão entre os terminais de uma lâmpada ligada diretamente aos dois nós da pilha.

**Fórmula original F4 — Formulário, p. 1:**

$$\sum_i V_i=0$$

Justificação: ✅ (3), hipóteses (Y), (Z). Há uma malha que contém apenas a pilha e L₁. Os fios ideais não causam quedas de tensão.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\mathcal E$ | 2,0 | V | [1], (Y) |
| $V_{1p}$ | A calcular | V | 🟧 [4] |
| $i$ | Pilha e L₁ | — | Malha de L₁, ✅ (3) |

**Dedução:**

$$\mathcal E-V_{1p}=0\quad\Rightarrow\quad V_{1p}=\mathcal E$$

**Substituição e cálculo:**

$$V_{1p}=2,0\,\mathrm V$$

**Resultado [4]:**

$$\boxed{V_{1p}=2,0\,\mathrm V}$$

O mesmo raciocínio aplica-se à segunda lâmpada, embora a sua resistência seja diferente.

#### 🟧 [5] Calcular a tensão na segunda lâmpada

**Fórmula original F4 — Formulário, p. 1:**

$$\sum_i V_i=0$$

Justificação: ✅ (3), (Y), (Z); segunda malha independente, que inclui a pilha e L₂.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\mathcal E$ | 2,0 | V | [1], (Y) |
| $V_{2p}$ | A calcular | V | 🟧 [5] |
| $i$ | Pilha e L₂ | — | Malha de L₂, ✅ (3) |

**Dedução:**

$$\mathcal E-V_{2p}=0\quad\Rightarrow\quad V_{2p}=\mathcal E$$

**Substituição e cálculo:**

$$V_{2p}=2,0\,\mathrm V$$

**Resultado [5]:**

$$\boxed{V_{2p}=2,0\,\mathrm V}$$

**Resposta da parte c):** cada lâmpada tem 2,0 V nos terminais, mesmo que uma tenha o dobro da resistência da outra. Coincide com o terceiro resultado impresso.

### Porque é que a resistência dupla não altera a igualdade das tensões?

Aplicamos a fórmula original F2, $V=RI$ (p. 1), a cada ramo, com ✅ (3), (W) e os resultados [4] e [5].

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $V_{1p},V_{2p}$ | 2,0 | V | [4], [5] |
| $R_{1p}$ | $R'$ | Ω | ✅ (3), indeterminado |
| $R_{2p}$ | $2R'$ | Ω | ✅ (3), indeterminado |
| $I_{1p},I_{2p}$ | Indeterminados numericamente | A | Lei de Ohm; apenas a razão pode ser calculada |

Isolando a corrente em cada ramo e substituindo:

$$I_{1p}=\frac{2,0\,\mathrm V}{R'},\qquad I_{2p}=\frac{2,0\,\mathrm V}{2R'}$$

As resistências simbólicas nas frações são expressas em ohms. Dividindo as duas expressões:

$$\frac{I_{1p}}{I_{2p}}=2$$

Portanto, a lâmpada de menor resistência é atravessada pelo dobro da corrente da outra. A tensão, porém, é igual porque os dois ramos partilham os mesmos nós A e B. Não temos informação para calcular as correntes em ampères, mas esta razão confirma a interpretação física.

## 7. Verificação e interpretação

| Verificação | Cálculo/argumento | Conclusão |
|---|---|---|
| Unidades de f.e.m. | J/C = V | Correto |
| Energia transformada | $2,0\,\mathrm V\times3,0\,\mathrm C=6,0\,\mathrm J$ | Reproduz os dados ✅ (4), (5) segundo (X) |
| Malha série | $2,0-1,0-1,0=0$ V | Kirchhoff satisfeito |
| Malha de L₁ em paralelo | $2,0-2,0=0$ V | Kirchhoff satisfeito |
| Malha de L₂ em paralelo | $2,0-2,0=0$ V | Kirchhoff satisfeito |
| Nós do paralelo | $I_{\mathrm{fonte}}=I_{1p}+I_{2p}$ | Corrente divide-se; não se duplica a tensão |

**Conservação da energia:** na série a mesma carga percorre sucessivamente as duas lâmpadas; usando a relação de energia por carga, cada coulomb perde 1 J de energia elétrica em cada lâmpada. No paralelo, cada coulomb que passa por um ramo perde 2 J de energia elétrica nesse ramo; a carga total divide-se pelos ramos. Assim, não se deve somar as tensões de ramos em paralelo nem interpretar os 3,0 C como a carga fornecida a cada lâmpada em paralelo.

**Limitação física:** numa pilha com resistência interna não desprezável, a tensão terminal seria diferente da f.e.m. quando existe corrente (Aula 4_5.pdf, p. 3, diap. 9). Sem o valor da resistência interna e das cargas, não se obteriam as tensões numéricas indicadas. Também não se conhece o comportamento térmico das lâmpadas. Os resultados são válidos no modelo indicado em (X–W), não uma previsão de qualquer pilha real.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «pilha tem 6 J de energia e fornece 3,0 C» → f.e.m.; «em serie» → corrente comum; «em paralelo» → tensão comum. |
| Fórmulas? | F1 (energia e carga), F2 (resistência e corrente), F3 (conservação da corrente nos nós), F4 (soma das variações de potencial na malha). Todas no formulário, p. 1. |
| Hipóteses? | (X) Energia efetivamente transformada; (Y) pilha ideal; (Z) fios ideais e regime estacionário; (W) resistências nas condições indicadas. |
| O que memorizar? | Série: corrente igual, tensões repartem-se segundo as resistências. Paralelo: tensão igual, correntes repartem-se segundo as resistências. F.e.m. mede energia por carga, não energia por tempo. |

| Parte | Resposta final | Comparação com o professor |
|---|---|---|
| a) F.e.m. [1] | **2,0 V** | Coincide |
| b) Série [2], [3] | **1,0 V em cada lâmpada** | Coincide |
| c) Paralelo [4], [5] | **2,0 V em cada lâmpada** | Coincide |

**Conclusão:** não é necessário conhecer o valor absoluto das resistências para responder à pergunta, mas é indispensável reconhecer a topologia de cada montagem e explicitar a hipótese de pilha ideal.

## 9. Utilização no VS Code

Extrair o ZIP para uma pasta, abrir este ficheiro Markdown e pressionar `Ctrl + Shift + V`. O PNG está referenciado por caminho relativo; deve permanecer na mesma pasta. Existe ainda uma versão JPEG alternativa do esquema.
