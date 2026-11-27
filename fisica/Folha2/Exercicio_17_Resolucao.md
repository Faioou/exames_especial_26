![alt text](image-15.png)
![alt text](image-14.png)

**Física Aplicada — Temática 2 | Aulas 4 e 5**

## 1. Leitura do esquema

O desenho original foi reorganizado em três ramos horizontais, sem alterar qualquer ligação. Todos ligam o mesmo par de nós, $a$ e $b$. As quatro fontes mantêm as polaridades da figura original. A placa comprida da fonte representa o polo positivo; a curta, o negativo.

As correntes $I_4$, $I_2$ e $I_6$ são identificadas pela resistência do respetivo ramo (4, 2 e 6 Ω). As setas apontam de $a$ para $b$ **por escolha de referência**, não por conhecimento antecipado do sentido real. Um valor negativo indicará o sentido inverso.

Não se trata de três resistências isoladas em paralelo: cada ramo inclui também uma ou duas fontes. Por isso, não basta calcular a resistência equivalente e dividir uma tensão arbitrária por ela.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou inscrição da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Dado o circuito apresentado» | A figura mostra três caminhos entre os nós $a$ e $b$ | A existência de um nó de divisão de corrente e de malhas fechadas justifica as leis de Kirchhoff. |
| «4 Ω» (ramo superior) | ✅ (1) $R_4=4\,\Omega$ | Lei de Ohm para a queda de tensão na resistência. |
| «2 Ω» (ramo médio) | ✅ (2) $R_2=2\,\Omega$ | Lei de Ohm para a queda de tensão neste ramo. |
| «6 Ω» (ramo inferior) | ✅ (3) $R_6=6\,\Omega$ | Lei de Ohm para a queda de tensão neste ramo. |
| «12 V» (ramo superior) | ✅ (4) $\mathcal E_{12}=12\,\mathrm V$, polo positivo à esquerda | Ao percorrê-la da esquerda para a direita, a variação de potencial é negativa. |
| «6 V» (ramo médio) | ✅ (5) $\mathcal E_{6m}=6\,\mathrm V$, polo positivo à esquerda | É uma fonte distinta da de 6 V no ramo inferior. |
| «8 V» (ramo inferior) | ✅ (6) $\mathcal E_8=8\,\mathrm V$, polo positivo à direita | É necessário determinar a corrente que a atravessa para calcular a potência. |
| «6 V» (ramo inferior) | ✅ (7) $\mathcal E_{6i}=6\,\mathrm V$, polo positivo à esquerda | A sua polaridade opõe-se à da fonte de 8 V ao longo deste ramo. |
| «Determine a corrente que passa na resistência de 4 Ω.» | 🟧 [2] $I_4=?$ A | Resolver as equações de Kirchhoff, em conjunto com a lei de Ohm. |
| «Determine qual a potência da fonte de 8 V.» | 🟧 [5] $P_8=?$ W | Fórmula $P=VI$, após determinação da corrente do ramo inferior. |
| «Determine qual a diferença de potencial existente entre os pontos a e b, representados no circuito.» | 🟧 [6] $V_{ab}=V_a-V_b=?$ V | Somar as variações de potencial ao percorrer um caminho entre os dois nós. |

**Respostas impressas do professor:** a) 1,45 A, 0,09 A, 1,36 A; b) 10,9 W; c) 6,2 V. Estes valores servem apenas para comparação no final; não são dados de cálculo.

### Conceitos novos

- **Nó:** ponto (ou conjunto de pontos ligados por fio ideal) onde os ramos se encontram. A corrente pode dividir-se nesse nó. Os pontos $a$ e $b$ são os dois nós essenciais.
- **Ramo:** caminho entre dois nós. Dentro de cada um dos três ramos, a corrente é a mesma em todos os seus componentes, pois não existe uma bifurcação intermédia.
- **Malha:** percurso fechado. Escolhemos duas malhas independentes; a terceira equação necessária vem da lei dos nós.
- **Força eletromotriz (f.e.m.):** energia fornecida pela fonte por unidade de carga. Mede-se em volt. Para uma fonte ideal, a tensão entre os polos é igual à sua f.e.m. em módulo.
- **Diferença de potencial:** $V_{ab}=V_a-V_b$. Não é uma corrente; é energia por unidade de carga, expressa em volt.

**Confirmação nas sebentas:** `Aula 4_5.pdf`, p. 3 (diapositivo 9: força eletromotriz e tensão aos terminais; diapositivo 10: leis dos nós e das malhas; diapositivo 11: mesma corrente nos elementos em série). Na p. 2, diapositivos 5–6, encontra-se a lei de Ohm, e no diapositivo 8, a expressão da potência elétrica.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou escolha | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fios ideais, sem resistência | A figura só fornece três resistências; não há indicação de resistência dos fios | Os pontos ligados diretamente por fio têm o mesmo potencial. |
| (Y) | Fontes ideais, sem resistência interna | São indicadas somente as tensões das fontes | Usar a tensão nominal como diferença de potencial entre os seus polos. |
| (Z) | Corrente contínua em regime estacionário; resistências óhmicas constantes | A figura representa fontes de tensão contínua e resistores, sem elementos de armazenamento ou comutação | Aplicar a lei de Ohm e as leis de Kirchhoff ao circuito. |
| (W) | Correntes de referência positivas de $a$ para $b$ | Escolha matemática livre, não um facto físico | Construir equações coerentes e interpretar o sinal final. |
| (T) | Convenção $V_{ab}=V_a-V_b$; potência fornecida positiva quando a fonte entrega energia | O enunciado pede a diferença entre a e b e a potência da fonte | Evitar ambiguidades de sinal nas alíneas b) e c). |

A ausência de indicação de tempo, por si só, não demonstra regime estacionário. A escolha (Z) é sustentada pelo tipo de circuito representado. Se existissem resistências internas relevantes e não fornecidas, os resultados seriam condicionados por essas resistências.

## 4. Fórmulas do formulário, unidades SI e valores de aplicação

Todas as expressões físicas de partida seguintes constam de `Formulário.pdf`, p. 1. As relações adicionais utilizadas nos cálculos são deduções algébricas destas expressões e das polaridades representadas.

### 4.1. Lei de Ohm

**Original — p. 1:**

$$V=RI$$

Justificação: ✅ (1), (2), (3), três resistências de valores conhecidos e correntes a determinar; hipóteses (X), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Tensão na resistência, com referência coerente | V |
| $R$ | Resistência elétrica | Ω |
| $I$ | Corrente elétrica algébrica | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V$ | V | V | A calcular pelas correntes [2], [3], [4] |
| $R$ | Ω | Ω | 4, 2 ou 6, ✅ (1)–(3) |
| $I$ | A | A | 🟧 [2] $I_4$, [3] $I_2$, [4] $I_6$, a calcular |

Atravessando uma resistência no sentido da corrente de referência, a variação de potencial é $-RI$; no sentido inverso, $+RI$. A expressão continua válida se $I$ for negativo. Não se deve alterar a equação a meio da resolução.

### 4.2. Primeira lei de Kirchhoff — lei dos nós

**Original — p. 1:**

$$\sum_i I_i=0$$

Justificação: figura do enunciado, onde os três ramos se encontram no nó $a$ (e também em $b$). Hipóteses (X), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_i$ | Corrente algébrica de cada ramo | A |
| $i$ | Índice do ramo | Adimensional |
| $\sum_i I_i$ | Soma algébrica das correntes no nó | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I_4$ | A | A | 🟧 [2] A calcular |
| $I_2$ | A | A | 🟧 [3] A calcular |
| $I_6$ | A | A | 🟧 [4] A calcular |
| $i$ | — | — | Três ramos da figura |
| $\sum_i I_i$ | A | A | 0, conservação da carga no nó |

### 4.3. Segunda lei de Kirchhoff — lei das malhas

**Original — p. 1:**

$$\sum_i V_i=0$$

Justificação: a figura contém percursos fechados com fontes ✅ (4)–(7) e resistências ✅ (1)–(3). Hipóteses (X), (Y), (Z), (W). Ver `Aula 4_5.pdf`, p. 3, diapositivo 10.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de potencial num componente | V |
| $i$ | Índice do componente percorrido | Adimensional |
| $\sum_i V_i$ | Soma das variações de potencial ao longo da malha | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_i$ (fontes) | V | V | ±12, ±6, ±8, ±6; ✅ (4)–(7), sinal conforme percurso |
| $V_i$ (resistências) | V | V | ±$R_4I_4$, ±$R_2I_2$, ±$R_6I_6$; lei de Ohm, a calcular |
| $i$ | — | — | Componentes da malha escolhida |
| $\sum_i V_i$ | V | V | 0, percurso fechado |

**Regras de sinais:**

| Componente | Sentido de travessia | Variação de potencial |
|---|---|---|
| Fonte ideal | Polo negativo → positivo | $+\mathcal E$ |
| Fonte ideal | Polo positivo → negativo | $-\mathcal E$ |
| Resistência | Sentido de referência da corrente | $-RI$ |
| Resistência | Sentido contrário à referência da corrente | $+RI$ |

### 4.4. Potência elétrica

**Original — p. 1:**

$$P=VI$$

Justificação: a alínea b) pede potência da fonte de 8 V ✅ (6); a corrente dessa fonte é a do ramo inferior [4]. Hipóteses (Y), (Z), (T). Ver `Aula 4_5.pdf`, p. 2, diapositivo 8, e p. 3, diapositivo 9.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $P$ | Potência elétrica | W |
| $V$ | Tensão entre os terminais | V |
| $I$ | Corrente que atravessa o componente | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $P$ | W | W | 🟧 [5] A calcular |
| $V$ | V | V | 8, ✅ (6), fonte ideal (Y) |
| $I$ | A | A | 🟧 [4] $I_6$, a calcular |

Para determinar se a fonte fornece ou absorve energia, é indispensável observar o sentido real da corrente. Na convenção passiva, a potência absorvida é positiva quando a corrente entra no polo positivo. Se a corrente entra no polo negativo e sai pelo positivo, a fonte entrega potência ao circuito.

## 5. Tabelas por componente e conjuntos

Todos os valores fornecidos já estão em unidades SI; não é necessária qualquer conversão.

### Resistência de 4 Ω — ramo superior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_4$ | ✅ (1) 4 Ω | Nenhuma | 4 Ω |
| Corrente | $I_4$ | [2] | Sistema de equações | A calcular |

### Fonte de 12 V — ramo superior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| F.e.m. | $\mathcal E_{12}$ | ✅ (4) 12 V | Nenhuma | 12 V |
| Polaridade | — | Figura | Leitura da placa comprida | + à esquerda |
| Corrente | $I_4$ | [2] | Mesmo ramo | A calcular |

### Resistência de 2 Ω — ramo médio

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_2$ | ✅ (2) 2 Ω | Nenhuma | 2 Ω |
| Corrente | $I_2$ | [3] | Sistema de equações | A calcular |

### Fonte de 6 V — ramo médio

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| F.e.m. | $\mathcal E_{6m}$ | ✅ (5) 6 V | Nenhuma | 6 V |
| Polaridade | — | Figura | Leitura da placa comprida | + à esquerda |
| Corrente | $I_2$ | [3] | Mesmo ramo | A calcular |

### Fonte de 8 V — ramo inferior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| F.e.m. | $\mathcal E_8$ | ✅ (6) 8 V | Nenhuma | 8 V |
| Polaridade | — | Figura | Leitura da placa comprida | + à direita |
| Corrente | $I_6$ | [4] | Mesmo ramo | A calcular |
| Potência fornecida | $P_8$ | [5] | Produto da tensão pela corrente real | A calcular |

### Resistência de 6 Ω — ramo inferior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_6$ | ✅ (3) 6 Ω | Nenhuma | 6 Ω |
| Corrente | $I_6$ | [4] | Sistema de equações | A calcular |

### Fonte de 6 V — ramo inferior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| F.e.m. | $\mathcal E_{6i}$ | ✅ (7) 6 V | Nenhuma | 6 V |
| Polaridade | — | Figura | Leitura da placa comprida | + à esquerda |
| Corrente | $I_6$ | [4] | Mesmo ramo | A calcular |

### Circuito completo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Sistema de equações | — | [1] | Kirchhoff e Ohm | A construir |
| Diferença de potencial | $V_{ab}$ | [6] | Variações de potencial entre os nós | A calcular |

---

## 6. Resolução passo a passo

# Alínea a) Corrente na resistência de 4 Ω

## 🟧 [1] Construir o sistema de equações

**Objetivo:** determinar três correntes desconhecidas. Para isso, precisamos de três equações independentes: uma equação de nó e duas equações de malha.

**Fórmulas originais — Formulário.pdf, p. 1:**

$$\sum_i I_i=0,\qquad \sum_i V_i=0,\qquad V=RI$$

**Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I_4,I_2,I_6$ | A calcular | A | [2], [3], [4] |
| $R_4$ | 4 | Ω | ✅ (1) |
| $R_2$ | 2 | Ω | ✅ (2) |
| $R_6$ | 6 | Ω | ✅ (3) |
| $\mathcal E_{12}$ | 12 | V | ✅ (4) |
| $\mathcal E_{6m}$ | 6 | V | ✅ (5) |
| $\mathcal E_8$ | 8 | V | ✅ (6) |
| $\mathcal E_{6i}$ | 6 | V | ✅ (7) |
| $V_i$ (resistências) | A calcular via $RI$ | V | Lei de Ohm |
| $\sum_i I_i$ | 0 | A | Lei dos nós |
| $\sum_i V_i$ | 0 | V | Lei das malhas |
| $i$ | Índice | — | Componentes ou ramos escolhidos |

### Equação 1 — nó a

Como escolhemos todas as correntes de referência a sair de $a$ (W), usamos a soma das correntes de saída com sinal algébrico:

$$I_4+I_2+I_6=0\tag{1}$$

Isto não significa que as três correntes reais saiam de $a$. Pelo menos uma terá de entrar, o que aparecerá como valor negativo. A equação no nó $b$ seria a mesma com todos os sinais invertidos, logo não é independente.

### Equação 2 — malha superior + média

Percurso escolhido: $a\to b$ pelo ramo superior e $b\to a$ pelo ramo médio. O sentido de percurso da malha é independente do sentido de referência das correntes.

| Componente, por ordem do percurso | Sentido de travessia | Variação de potencial (V) |
|---|---|---|
| Fonte de 12 V | + → − | $-12$ |
| Resistência de 4 Ω | A favor de $I_4$ | $-4I_4$ |
| Resistência de 2 Ω | Contra $I_2$ | $+2I_2$ |
| Fonte de 6 V média | − → + | $+6$ |

Substituição na lei das malhas (coeficientes das correntes em Ω):

$$-12-4I_4+2I_2+6=0$$

$$-4I_4+2I_2=6\tag{2}$$

### Equação 3 — malha média + inferior

Percurso: $a\to b$ pelo ramo médio e $b\to a$ pelo inferior.

| Componente, por ordem do percurso | Sentido de travessia | Variação de potencial (V) |
|---|---|---|
| Fonte de 6 V média | + → − | $-6$ |
| Resistência de 2 Ω | A favor de $I_2$ | $-2I_2$ |
| Fonte de 6 V inferior | − → + | $+6$ |
| Resistência de 6 Ω | Contra $I_6$ | $+6I_6$ |
| Fonte de 8 V | + → − | $-8$ |

$$-6-2I_2+6+6I_6-8=0$$

$$-2I_2+6I_6=8\tag{3}$$

**Resultado [1] — sistema completo:**

$$\boxed{\begin{cases}
I_4+I_2+I_6=0\\
-4I_4+2I_2=6\\
-2I_2+6I_6=8
\end{cases}}$$

As equações estão escritas com valores numéricos em SI: a primeira em A; as outras duas em V (cada coeficiente de corrente representa uma resistência em Ω). A seguir resolvemos o sistema por substituição.

## 🟧 [2] Calcular a corrente de 4 Ω

**Objetivo:** obter a incógnita principal da alínea a).

**Fórmulas originais — p. 1:** $\sum_i I_i=0$, $\sum_i V_i=0$, $V=RI$. Aplicadas em [1].

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $I_4$ | A calcular [2] | A |
| $I_2$ | A calcular [3] | A |
| $I_6$ | A calcular [4] | A |
| $R_4,R_2,R_6$ | 4, 2, 6, ✅ (1)–(3) | Ω |
| $\mathcal E_{12},\mathcal E_{6m},\mathcal E_8,\mathcal E_{6i}$ | 12, 6, 8, 6, ✅ (4)–(7) | V |
| $V_i$ | Expressões de [1] | V |
| $\sum_i I_i,\sum_i V_i$ | Nulos, [1] | A, V respetivamente |
| $i$ | Índice | — |

Da equação (2), isolamos $I_2$:

$$2I_2=6+4I_4\quad\Rightarrow\quad I_2=3+2I_4$$

Da equação (1):

$$I_6=-I_4-I_2=-I_4-(3+2I_4)=-3-3I_4$$

Substituímos as duas expressões na equação (3):

$$-2(3+2I_4)+6(-3-3I_4)=8$$

$$-6-4I_4-18-18I_4=8$$

$$-22I_4=32$$

Explicitando as unidades no último passo:

$$I_4=\frac{32\,\mathrm V}{-22\,\Omega}=-\frac{16}{11}\,\mathrm A$$

**Resultado [2]:**

$$\boxed{I_4=-1,454545\ldots\,\mathrm A\quad (\text{referência }a\to b)}$$

O sinal negativo significa que o sentido real é **de b para a**, ou seja, da direita para a esquerda na resistência superior. A intensidade, que é o módulo da corrente, é positiva.

## 🟧 [3] Calcular a corrente de 2 Ω

**Objetivo:** completar a distribuição de correntes; o professor apresenta também este resultado.

**Fórmulas originais — p. 1:** $\sum_i V_i=0$, $V=RI$. Da malha (2) em [1], isolamos $I_2=3+2I_4$ (valores em SI).

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $I_2$ | A calcular [3] | A |
| $I_4$ | $-16/11$, [2] | A |
| $R_2,R_4$ | 2, 4, ✅ (2), (1) | Ω |
| $\mathcal E_{12},\mathcal E_{6m}$ | 12, 6, ✅ (4), (5) | V |
| $V_i$ | Termos da equação (2), [1] | V |
| $\sum_i V_i$ | 0 | V |
| $i$ | Índice de componente | — |

Substituição e cálculo:

$$I_2=\frac{(12-6)\,\mathrm V+(4\,\Omega)(-16/11\,\mathrm A)}{2\,\Omega}$$

$$I_2=\frac{6-64/11}{2}\,\mathrm A=\frac{66-64}{22}\,\mathrm A=\frac{1}{11}\,\mathrm A$$

**Resultado [3]:** $\boxed{I_2=+0,090909\ldots\,\mathrm A}$, de $a$ para $b$. Falta a corrente que passa na fonte de 8 V.

## 🟧 [4] Calcular a corrente de 6 Ω

**Objetivo:** obter a corrente do ramo inferior, necessária à alínea b).

**Fórmula original — p. 1:** $\sum_i I_i=0$. Da equação (1): $I_6=-I_4-I_2$.

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $I_6$ | A calcular [4] | A |
| $I_4$ | $-16/11$, [2] | A |
| $I_2$ | $1/11$, [3] | A |
| $\sum_i I_i$ | 0, conservação da carga | A |
| $i$ | Índice de ramo | — |

Substituição e cálculo:

$$I_6=-\left(-\frac{16}{11}\,\mathrm A\right)-\frac{1}{11}\,\mathrm A=\frac{15}{11}\,\mathrm A$$

**Resultado [4]:** $\boxed{I_6=+1,363636\ldots\,\mathrm A}$, de $a$ para $b$.

### Resposta final da alínea a)

A incógnita pedida é [2], com intensidade $\boxed{|I_4|\simeq1,45\,\mathrm A}$ e sentido real de $b$ para $a$.

| Resistência | Corrente algébrica (A) | Intensidade aproximada (A) | Sentido real |
|---|---:|---:|---|
| 4 Ω [2] | $-16/11$ | 1,45 | b → a |
| 2 Ω [3] | $+1/11$ | 0,09 | a → b |
| 6 Ω [4] | $+15/11$ | 1,36 | a → b |

**Comparação:** os três módulos coincidem com os do professor. As duas correntes adicionais foram calculadas para completar o circuito e permitir a alínea b). Conservamos as frações exatas para evitar arredondamentos intermédios.

---

# Alínea b) Potência da fonte de 8 V

## 🟧 [5] Calcular a potência

**Objetivo:** determinar a taxa de energia fornecida pela fonte de 8 V.

**Fórmula original — Formulário.pdf, p. 1:**

$$P=VI$$

Como não existe bifurcação no ramo inferior, a corrente na fonte de 8 V é igual à corrente na resistência de 6 Ω [4]. Pela figura, a fonte de 8 V tem o polo negativo à esquerda e o positivo à direita. A corrente real vai da esquerda para a direita, logo entra pelo polo negativo e sai pelo positivo: a fonte **fornece** energia ao circuito.

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $P_8$ | A calcular [5] | W |
| $V$ | 8, ✅ (6), fonte ideal (Y) | V |
| $I$ | $15/11$, [4], de a para b | A |

**Substituição e cálculo:**

$$P_{8,\mathrm{forn}}=(8\,\mathrm V)\left(\frac{15}{11}\,\mathrm A\right)=\frac{120}{11}\,\mathrm W=10,909090\ldots\,\mathrm W$$

Na convenção de potência absorvida, o valor é $-120/11\,\mathrm W$, precisamente porque a fonte está a fornecer energia.

### Resposta final da alínea b)

$$\boxed{P_{8,\mathrm{forn}}\simeq10,9\,\mathrm W}\qquad\text{🟧 [5]}$$

**Comparação:** coincide com o professor (10,9 W). A fonte fornece aproximadamente 10,9 J de energia por segundo.

---

# Alínea c) Diferença de potencial entre a e b

## 🟧 [6] Calcular $V_{ab}=V_a-V_b$

**Objetivo:** encontrar a diferença de potencial com sinal, na ordem dos pontos indicada.

**Fórmulas originais — p. 1:** $\sum_i V_i=0$, $V=RI$. A diferença entre os potenciais dos dois nós é obtida somando as variações de potencial ao percorrer um caminho; é a mesma para qualquer caminho entre os nós, como garante a lei das malhas.

Escolhemos o ramo médio, por ser simples. Percorremos $a\to b$ e calculamos primeiro $V_b-V_a$ (final menos inicial). A fonte de 6 V é atravessada de + para −, e a resistência de 2 Ω no sentido da corrente real. Ambos os termos são negativos.

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $V_{ab}$ | A calcular [6] | V |
| $V_a,V_b$ | Potenciais absolutos não fixados; apenas a diferença interessa | V |
| $V_i$ (fonte) | $-6$, ✅ (5) e percurso | V |
| $V_i$ (resistência) | $-R_2I_2$, a substituir | V |
| $R_2$ | 2, ✅ (2) | Ω |
| $I_2$ | $1/11$, [3] | A |
| $\sum_i V_i$ | 0 em qualquer malha fechada | V |
| $i$ | Índice de componente | — |

**Substituição e cálculo:**

$$V_b-V_a=-\mathcal E_{6m}-R_2I_2$$

$$V_b-V_a=-6\,\mathrm V-(2\,\Omega)\left(\frac{1}{11}\,\mathrm A\right)=-\frac{68}{11}\,\mathrm V$$

O exercício pede a ordem $ab$, por isso invertemos a diferença (não o sentido físico da corrente):

$$V_{ab}=V_a-V_b=-(V_b-V_a)=\frac{68}{11}\,\mathrm V=6,181818\ldots\,\mathrm V$$

### Resposta final da alínea c)

$$\boxed{V_{ab}\simeq+6,2\,\mathrm V}\qquad\text{🟧 [6]}$$

O nó $a$ está a um potencial superior ao do nó $b$. Se a pergunta fosse $V_{ba}$, o resultado teria sinal negativo.

**Comparação:** coincide com o valor 6,2 V do professor.

---

## 7. Verificação e interpretação física

### 7.1. Conservação da carga no nó

Fórmula original, p. 1: $\sum_i I_i=0$.

| Símbolo | Valor | Origem |
|---|---|---|
| $I_4$ | $-16/11\,\mathrm A$ | [2] |
| $I_2$ | $1/11\,\mathrm A$ | [3] |
| $I_6$ | $15/11\,\mathrm A$ | [4] |
| $\sum_i I_i$ | A confirmar (A) | Lei dos nós |
| $i$ | Índice de ramo | — |

$$\sum_i I_i=\frac{-16+1+15}{11}\,\mathrm A=0\,\mathrm A$$

A corrente que entra em $a$ pelo ramo superior divide-se pelos dois restantes. A conservação da carga é satisfeita exatamente.

### 7.2. Verificação da tensão pelos três caminhos

Fórmulas originais, p. 1: $V=RI$, $\sum_i V_i=0$. Dados: ✅ (1)–(7) e correntes [2]–[4]. Os termos da tabela são quedas de potencial algébricas de $a$ para $b$; uma fonte percorrida de − para + contribui negativamente para a queda $V_a-V_b$.

| Caminho | Expressão com valores em SI | Resultado |
|---|---|---|
| Superior | $12+4(-16/11)$ V | $68/11$ V |
| Médio | $6+2(1/11)$ V | $68/11$ V |
| Inferior | $-8+6(15/11)+6$ V | $68/11$ V |

Os três caminhos dão exatamente o mesmo potencial [6], verificando também a lei das malhas. Os ramos inteiros estão em paralelo entre $a$ e $b$, mas as resistências isoladas não estão diretamente ligadas ao mesmo par de nós.

### 7.3. Verificação energética independente

Fórmulas originais, p. 1: $P=VI$ e $V=RI$. Para um resistor, substituindo a lei de Ohm na potência, deduz-se $P_R=(RI)I=RI^2$; o quadrado da corrente torna a dissipação positiva, mesmo se a corrente de referência for negativa.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R$ | Ω | ✅ (1)–(3) |
| $I$ | A | [2]–[4] |
| $V$ | V | $RI$ nos resistores; ✅ (4)–(7) nas fontes |
| $P$ | W | A verificar |

| Componente | Substituição (SI) | Potência fornecida ou absorvida (W) |
|---|---|---|
| Fonte de 12 V | $12(16/11)$ | $192/11$, fornecida |
| Fonte de 8 V | $8(15/11)$ | $120/11$, fornecida |
| Fonte de 6 V média | $6(1/11)$ | $6/11$, absorvida |
| Fonte de 6 V inferior | $6(15/11)$ | $90/11$, absorvida |
| Resistência de 4 Ω | $4(-16/11)^2$ | $1024/121$, dissipada |
| Resistência de 2 Ω | $2(1/11)^2$ | $2/121$, dissipada |
| Resistência de 6 Ω | $6(15/11)^2$ | $1350/121$, dissipada |

A potência líquida fornecida pelas fontes é

$$\frac{192+120-6-90}{11}\,\mathrm W=\frac{216}{11}\,\mathrm W.$$

A potência total dissipada nas resistências é

$$\frac{1024+2+1350}{121}\,\mathrm W=\frac{2376}{121}\,\mathrm W=\frac{216}{11}\,\mathrm W.$$

Os dois resultados são iguais. O modelo conserva energia. As duas fontes de 6 V absorvem energia no modelo ideal; o enunciado não indica se são baterias reais recarregáveis.

### 7.4. Unidades e sinais

- $\mathrm{V}/\Omega=\mathrm A$ (lei de Ohm).
- $\Omega\cdot\mathrm A=\mathrm V$ (quedas de tensão).
- $\mathrm V\cdot\mathrm A=\mathrm W$ (potência).
- Um sinal negativo numa corrente é uma indicação de sentido, não uma intensidade negativa.
- A potência de uma fonte pode corresponder à energia fornecida ou à energia absorvida: é necessário verificar a polaridade.

## 8. Resumo para o exame

| Pergunta | Como identificar a matéria e resolver |
|---|---|
| Matéria? | «Circuito apresentado», três ramos com quatro fontes, pedido de correntes, potência e diferença de potencial: corrente contínua e leis de Kirchhoff. |
| Fórmulas? | $V=RI$, $\sum_i I_i=0$, $\sum_i V_i=0$, $P=VI$ (Formulário.pdf, p. 1). |
| Hipóteses? | (X) fios ideais, (Y) fontes ideais, (Z) regime contínuo óhmico, (W) sentidos de referência, (T) convenção de sinais. |
| O que memorizar? | Placa comprida = polo +; fonte de − para +: subida de tensão; resistor no sentido de referência da corrente: variação $-RI$. Em cada ramo sem bifurcação, a corrente é a mesma. |
| Ordem de cálculo? | [1] sistema → [2] corrente superior → [3] corrente média → [4] corrente inferior → [5] potência → [6] tensão entre nós. |

| Alínea | Resposta | Professor |
|---|---|---|
| a) [2] | $|I_4|\approx1,45\,\mathrm A$, de b para a; $I_2\approx0,09\,\mathrm A$ e $I_6\approx1,36\,\mathrm A$ de a para b | Coincide |
| b) [5] | $P_{8,\mathrm{forn}}\approx10,9\,\mathrm W$ | Coincide |
| c) [6] | $V_{ab}\approx+6,2\,\mathrm V$ | Coincide |

## 9. Ficheiros e pré-visualização no VS Code

Extrair o ZIP, mantendo `Exercicio_17_Resolucao.md` e `Esquema_Exercicio_17.png` na mesma pasta. Abrir o Markdown e usar **Ctrl + Shift + V** para pré-visualizar a imagem e as equações. O JPEG é uma alternativa de visualização. O esquema usa caminhos relativos; não depende de uma ligação à Internet. Foi verificada a integridade dos ficheiros no ambiente de criação; a pré-visualização na instalação concreta do VS Code não foi testada.

**Fontes consultadas:** `Formulário.pdf`, p. 1; `Aula 4_5.pdf`, pp. 2–3, diapositivos 5–6, 8–11; enunciado e figura do exercício 17 fornecidos pelo aluno. Nenhuma fórmula física externa foi necessária.
