![alt text](image-13.png)
![alt text](image-12.png)

**Matéria:** Temática 2 — intensidade de corrente, associações de resistências, lei de Ohm, leis de Kirchhoff e efeito de Joule.

O mesmo circuito tem dois estados. Com K aberto, o ramo horizontal central é interrompido. Com K fechado, passam a existir duas malhas independentes. As fontes de 12 V e 10 V têm o terminal positivo à esquerda; a de 6 V tem o terminal positivo à direita. A placa mais comprida do símbolo da fonte indica o terminal positivo.

Os nomes A, B, C (esquerda, de cima para baixo) e D, E, F (direita, de cima para baixo) foram introduzidos para facilitar a leitura. A letra E usada como nó não representa energia nem força eletromotriz. As setas são sentidos de referência: o cálculo confirmará ou inverterá esses sentidos.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou inscrição na figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «12 V» | ✅ (1) $\mathcal E_{12}=12\,\mathrm V$; positivo em A, negativo em D | A fonte introduz uma subida ou descida de potencial nas malhas, consoante o percurso. |
| «6 V» | ✅ (2) $\mathcal E_6=6\,\mathrm V$; positivo em F, negativo em C | Introduz outra diferença de potencial no circuito exterior. |
| «10 V» | ✅ (3) $\mathcal E_{10}=10\,\mathrm V$; positivo à esquerda, negativo em E | Só integra uma malha fechada quando K está fechado. |
| «4 Ω» | ✅ (4) $R_4=4\,\Omega$ entre A e B | Lei de Ohm: queda de tensão associada à corrente no ramo superior. |
| «3 Ω» | ✅ (5) $R_3=3\,\Omega$ entre B e C | Lei de Ohm no ramo inferior. |
| Duas inscrições «8 Ω» | ✅ (6) $R_{8a}=8\,\Omega$; ✅ (7) $R_{8b}=8\,\Omega$, ambas entre D e E | Como partilham os dois nós, a associação é em paralelo. |
| «1 Ω» | ✅ (8) $R_1=1\,\Omega$ entre E e F | Lei de Ohm no ramo inferior. |
| «6 Ω» (no ramo central) | ✅ (9) $R_6=6\,\Omega$ | Lei de Ohm quando K fecha; a resistência dissipa energia. |
| «com o interruptor K desligado» | ✅ (10) Estado inicial: K aberto | Ramo central interrompido: $I_6=0$ neste estado; a malha exterior permanece fechada. |
| «A corrente que passa nas resistências de 4 Ω e 1 Ω» | 🟧 [3] Corrente comum $I$ a calcular | Reduzir a associação e aplicar a lei das malhas e a lei de Ohm. |
| «Liga-se o interruptor K, quais as correntes nas resistências de 4 Ω, 6 Ω e 1 Ω» | ✅ (11) K fechado; 🟧 [5] $I_4$, [6] $I_6$, [7] $I_1$ a calcular | Existem ramificações: aplicar conservação da corrente nos nós e conservação das diferenças de potencial nas malhas. |
| «energia dissipada pela resistência de 6 Ω, ao fim de uma hora em funcionamento» | ✅ (12) $\Delta t=1\,\mathrm h$; 🟧 [10] $\Delta E_6$ a calcular | Potência dissipada pelo efeito de Joule e relação entre potência, energia e tempo. |

**Atenção à notação:** os índices de $R_4$, $R_6$, $R_1$ e das respetivas correntes identificam o valor nominal da resistência em ohm, não o número de ordem de um componente no formulário. A fonte de 6 V é diferente da resistência de 6 Ω.

### Conceitos novos (sebenta do professor)

- **Nó:** ponto de ligação de ramos; num fio ideal todos os pontos do mesmo nó têm o mesmo potencial. Aula 4_5.pdf, p. 3, diapositivo 10.
- **Malha:** percurso fechado. A soma algébrica das variações de potencial ao longo do percurso é nula. Mesma página e diapositivo.
- **Série:** componentes percorridos pela mesma corrente. Num nó entre dois elementos em série não existe outro ramo ativo. Aula 4_5.pdf, p. 3, diapositivo 11.
- **Paralelo:** componentes ligados aos mesmos dois nós, com igual diferença de potencial. Aula 4_5.pdf, p. 3, diapositivo 12.
- **Efeito de Joule:** transformação de energia elétrica em calor num elemento resistivo. A potência mede energia transformada por unidade de tempo. Aula 4_5.pdf, p. 2, diapositivo 8.

## 3. Hipóteses implícitas e limitações

| Ref. | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fontes ideais, com tensão terminal igual à f.e.m. e resistência interna desprezável | A figura fornece apenas as tensões, sem resistências internas. | Usar diretamente 12, 6 e 10 V nas malhas. |
| (Y) | Fios e interruptor ideais: resistência nula quando fechado e circuito interrompido quando aberto | Não são fornecidas resistências adicionais. | Identificar nós e excluir o ramo central na alínea a). |
| (Z) | Resistências óhmicas constantes e regime de corrente contínua estacionário em cada estado | A figura contém apenas fontes contínuas, resistências e interruptor; não há elementos de armazenamento indicados. | Aplicar Ohm e Kirchhoff, e considerar constante a potência durante a hora. |
| (W) | Na alínea c), K permanece fechado durante a hora | A expressão «em funcionamento» segue a alínea b), na qual K foi fechado. | Utilizar a corrente da alínea b) na resistência de 6 Ω. Se K estiver aberto toda a hora, a energia dissipada nessa resistência é nula. |

Nenhum sentido de corrente é imposto pelo enunciado. Escolhemos sentidos de referência para resolver o sistema. Um resultado negativo significaria que a corrente real circula no sentido oposto à seta escolhida.

## 4. Fórmulas do formulário, unidades SI e incógnitas

Todas as expressões físicas de partida abaixo constam da **página 1 de Formulário.pdf**. As restantes relações serão obtidas por álgebra, conservação e conversão de unidades. As páginas das sebentas são as páginas físicas do PDF.

### 4.1. Associação em paralelo

$$\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}$$

Justificação: ✅ (6) e (7) e os nós D e E comuns aos dois resistores; (Y), (Z). Sebenta Aula 4_5.pdf, p. 3, diapositivo 12.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente | Ω |
| $R_i$ | Resistência individual | Ω |
| $i$ | Índice dos resistores | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_{eq}=R_p$ | Ω | Ω | 🟧 [1] a calcular |
| $R_i$ | Ω | Ω | $8;8$ ✅ (6),(7) |
| $i$ | — | — | Dois resistores |

### 4.2. Associação em série

$$R_{eq}=\sum_i R_i$$

Justificação: ✅ (10), (4), (5), (8) e o equivalente [1], no circuito exterior de K aberto; (X), (Y), (Z). Sebenta, p. 3, diapositivo 11.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente em série | Ω |
| $R_i$ | Resistência de cada elemento ou conjunto equivalente | Ω |
| $i$ | Índice dos elementos | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_{eq}=R_s$ | Ω | Ω | 🟧 [2] a calcular |
| $R_i$ | Ω | Ω | $4;3;1$ ✅ (4),(5),(8); $R_p$ [1] a calcular |
| $i$ | — | — | Quatro elementos após redução |

### 4.3. Lei de Ohm

$$V=RI$$

Justificação: resistências indicadas em ✅ (4)–(9); pretende-se calcular correntes e quedas de potencial. Hipóteses (Y), (Z). Sebenta, p. 2, diapositivos 5 e 6.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial (queda de tensão orientada no sentido da corrente) | V |
| $R$ | Resistência | Ω |
| $I$ | Corrente elétrica algébrica | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V$ | V | V | A calcular; determinado pelas malhas |
| $R$ | Ω | Ω | Dados ✅ (4)–(9), [1], [2] a calcular |
| $I$ | A | A | [3], [5], [6], [7] a calcular |

### 4.4. Segunda lei de Kirchhoff — lei das malhas

$$\sum_i V_i=0$$

Justificação: existem percursos fechados contendo fontes e resistências, conforme ✅ (1)–(11). Aplicam-se (X), (Y), (Z). Sebenta, p. 3, diapositivo 10.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de potencial de cada elemento | V |
| $i$ | Índice dos elementos percorridos | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_i$ | V | V | Fontes 12, 6, 10 V ✅ (1)–(3); resistências: $\pm RI$ (correntes a calcular) |
| $i$ | — | — | Elementos de cada malha |
| $\sum_i V_i$ | V | V | 0, lei das malhas |

**Regra dos sinais:** fonte de − para +: $+\mathcal E$; de + para −: $-\mathcal E$. Resistência no sentido da corrente de referência: $-RI$; no sentido contrário: $+RI$. O sentido de percurso da malha pode ser escolhido livremente; inverter o percurso inverte todos os sinais, não apenas alguns.

### 4.5. Primeira lei de Kirchhoff — lei dos nós

$$\sum_i I_i=0$$

Justificação: K fechado ✅ (11) cria uma junção de três ramos nos nós B e E. Hipóteses (Y), (Z). Sebenta, p. 3, diapositivo 10. A carga não se acumula num nó em regime estacionário.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $I_i$ | Corrente algébrica de cada ramo | A |
| $i$ | Índice dos ramos | — |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_i$ | A | A | $I_4$, $I_6$, $I_1$, a calcular [5]–[7] |
| $i$ | — | — | Três ramos no nó B |
| $\sum_i I_i$ | A | A | 0; escolher correntes que entram positivas, que saem negativas |

### 4.6. Potência elétrica e energia

Expressões originais do formulário:

$$P=VI \qquad P=\frac{\Delta E}{\Delta t}$$

Justificação: ✅ (9) e (12), energia dissipada numa resistência durante uma hora. Hipóteses (Z), (W). Sebenta, p. 2, diapositivo 8, efeito de Joule.

Com $V=RI$, deduzimos $P=RI^2$. Com potência constante, $\Delta E=P\Delta t$. Não são novas fórmulas físicas de partida; são consequências algébricas das expressões do formulário. A potência dissipada é positiva mesmo se a corrente algébrica for negativa.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $P$ | Potência | W |
| $V$ | Queda de tensão na resistência | V |
| $I$ | Corrente na resistência | A |
| $R$ | Resistência | Ω |
| $\Delta E$ | Energia dissipada | J |
| $\Delta t$ | Duração | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P=P_6$ | W | W | 🟧 [9] a calcular |
| $V=V_6$ | V | V | $R_6I_6$; a calcular implicitamente |
| $I=I_6$ | A | A | 🟧 [6] a calcular |
| $R=R_6$ | Ω | Ω | 6 ✅ (9) |
| $\Delta E=\Delta E_6$ | J | J e kJ | 🟧 [10] a calcular |
| $\Delta t$ | s | s | 1 h ✅ (12); converter [8] |

## 5. Tabelas por componente e conjunto

### 5.1. Resistores individuais

| Grandeza / objeto | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Resistência A–B | $R_4$ | 4 Ω ✅ (4) | Já SI | 4 Ω |
| Corrente em A–B | $I_4$ | [3] / [5] | Depende do estado de K | A calcular |
| Resistência B–C | $R_3$ | 3 Ω ✅ (5) | Já SI | 3 Ω |
| Corrente em B–C | $I_3$ | Geometria do ramo inferior | Igual a $I_1$ por continuidade, sentido B→C | A calcular |
| Primeira resistência D–E | $R_{8a}$ | 8 Ω ✅ (6) | Já SI | 8 Ω |
| Corrente em $R_{8a}$ | $I_{8a}$ | Paralelo | Divisão de corrente; ver verificação | A calcular |
| Segunda resistência D–E | $R_{8b}$ | 8 Ω ✅ (7) | Já SI | 8 Ω |
| Corrente em $R_{8b}$ | $I_{8b}$ | Paralelo | Divisão de corrente; ver verificação | A calcular |
| Resistência E–F | $R_1$ | 1 Ω ✅ (8) | Já SI | 1 Ω |
| Corrente em E–F | $I_1$ | [3] / [7] | Depende do estado de K | A calcular |
| Resistência central | $R_6$ | 6 Ω ✅ (9) | Já SI | 6 Ω |
| Corrente central | $I_6$ | ✅ (10),(11) | Aberto: 0; fechado: [6] | 0 A na alínea a); a calcular na b) |

### 5.2. Fontes

| Grandeza / objeto | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Fonte superior, + em A | $\mathcal E_{12}$ | ✅ (1) | Já SI | 12 V |
| Fonte inferior, + em F | $\mathcal E_6$ | ✅ (2) | Já SI | 6 V |
| Fonte central, + à esquerda | $\mathcal E_{10}$ | ✅ (3) | Já SI | 10 V |

### 5.3. Conjuntos e duração

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Dois resistores de 8 Ω | $R_p$ | ✅ (6),(7) | Paralelo [1] | A calcular |
| Circuito exterior aberto no centro | $R_s$ | ✅ (4),(5),(8), [1] | Série [2] | A calcular |
| Duração de funcionamento | $\Delta t$ | 1 h ✅ (12) | $1\times60\times60$ s [8] | A calcular |
| Energia dissipada no resistor central | $\Delta E_6$ | [9], [8] | Potência × tempo [10] | A calcular |

---

## 6. Resolução detalhada

## Alínea a) — K aberto

### 🟧 [1] Reduzir os dois resistores de 8 Ω em paralelo

**Fórmula original — Formulário, p. 1:**

$$\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}$$

Os dois elementos ligam D a E, logo têm a mesma tensão, independentemente do estado de K.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R_{eq}=R_p$ | A calcular | Ω | [1] |
| $R_{8a}$ | 8 | Ω | ✅ (6) |
| $R_{8b}$ | 8 | Ω | ✅ (7) |
| $i$ | Dois elementos | — | Figura |

**Substituição e cálculos:**

$$\frac1{R_p}=\frac1{8\,\Omega}+\frac1{8\,\Omega}=\frac2{8\,\Omega}=\frac1{4\,\Omega}$$

Invertendo os dois membros:

$$\boxed{R_p=4\,\Omega}$$

**Resultado [1]:** a associação em paralelo equivale a 4 Ω, menor que cada resistência individual. Usaremos este conjunto nas duas alíneas seguintes.

### 🟧 [2] Calcular a resistência equivalente da malha exterior

K aberto implica $I_6=0$: a fonte de 10 V e o resistor de 6 Ω não participam numa malha fechada. Depois de substituir o paralelo [1], todos os elementos resistivos exteriores são percorridos pela mesma corrente.

**Fórmula original — Formulário, p. 1:**

$$R_{eq}=\sum_iR_i$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R_{eq}=R_s$ | A calcular | Ω | [2] |
| $R_4$ | 4 | Ω | ✅ (4) |
| $R_3$ | 3 | Ω | ✅ (5) |
| $R_1$ | 1 | Ω | ✅ (8) |
| $R_p$ | 4 | Ω | [1] |
| $i$ | Quatro elementos | — | Malha exterior |

$$R_s=4\,\Omega+3\,\Omega+1\,\Omega+4\,\Omega$$

$$\boxed{R_s=12\,\Omega}$$

**Resultado [2]:** resistência equivalente da malha exterior, sem contabilizar resistências internas das fontes (X).

### 🟧 [3] Calcular a corrente comum na malha exterior

**Fórmulas originais — Formulário, p. 1:**

$$\sum_i V_i=0 \qquad V=RI$$

Escolhemos o percurso A→B→C→F→E→D→A. É um percurso anti-horário no desenho. A fonte de 6 V é atravessada de − para + (C→F) e a de 12 V também de − para + (D→A): **as duas fontes ajudam a corrente no mesmo sentido**. Não se subtraem simplesmente por estarem desenhadas em lados opostos.

| Elemento percorrido | Variação de potencial | Origem |
|---|---|---|
| A→B, resistor 4 Ω | $-R_4 I$ | ✅ (4) |
| B→C, resistor 3 Ω | $-R_3 I$ | ✅ (5) |
| C→F, fonte 6 V | $+\mathcal E_6$ | ✅ (2) |
| F→E, resistor 1 Ω | $-R_1 I$ | ✅ (8) |
| E→D, paralelo equivalente | $-R_p I$ | [1] |
| D→A, fonte 12 V | $+\mathcal E_{12}$ | ✅ (1) |

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I$ | A calcular | A | [3] |
| $R_s$ | 12 | Ω | [2] |
| $\mathcal E_{12}$ | 12 | V | ✅ (1) |
| $\mathcal E_6$ | 6 | V | ✅ (2) |
| $V_i$ | Conforme tabela anterior | V | Lei de Ohm e fontes |
| $i$ | Seis elementos | — | Percurso |
| $\sum_i V_i$ | 0 | V | Lei das malhas |

A soma é:

$$-R_4I-R_3I+\mathcal E_6-R_1I-R_pI+\mathcal E_{12}=0$$

Reagrupando os termos e isolando $I$:

$$R_s I=\mathcal E_{12}+\mathcal E_6$$

$$I=\frac{12\,\mathrm V+6\,\mathrm V}{12\,\Omega}=\frac{18}{12}\,\mathrm A$$

$$\boxed{I=1,5\,\mathrm A}$$

O sinal positivo confirma o sentido de referência: A→B no resistor de 4 Ω e F→E no de 1 Ω.

**Resposta final a):** $\boxed{I_4=I_1=1,5\,\mathrm A}$ (módulos). Coincide exatamente com o professor. A corrente central é nula neste estado.

---

## Alínea b) — K fechado

Agora o nó B permite que três ramos troquem corrente. Não podemos somar todas as resistências em série. Mantemos o paralelo de 8 Ω já reduzido em [1].

### 🟧 [4] Construir o sistema de três equações

**Fórmulas originais — Formulário, p. 1:**

$$\sum_i I_i=0 \qquad \sum_i V_i=0 \qquad V=RI$$

**Sentidos escolhidos (como no esquema):**

- $I_4$: A→B, ramo superior (também E→D→A).
- $I_6$: E→B, ramo central, atravessando a fonte de 10 V e depois o resistor de 6 Ω.
- $I_1$: F→E, ramo inferior (também B→C→F).

A corrente no resistor de 3 Ω coincide com $I_1$, porque não existe nenhuma ramificação entre B e E pelo caminho inferior. A corrente no conjunto equivalente de 4 Ω em E→D coincide com $I_4$. Não se afirma que cada resistor de 8 Ω conduz $I_4$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I_4,I_6,I_1$ | A calcular | A | [5],[6],[7] |
| $R_4,R_3,R_1,R_6$ | 4, 3, 1, 6 | Ω | ✅ (4),(5),(8),(9) |
| $R_p$ | 4 | Ω | [1] |
| $\mathcal E_{12},\mathcal E_6,\mathcal E_{10}$ | 12, 6, 10 | V | ✅ (1),(2),(3) |
| $V_i$ | $\pm RI$ e $\pm\mathcal E$ | V | Ohm e polaridades |
| $i$ | Índice de elementos/ramos | — | Percursos abaixo |
| $\sum_i V_i,\sum_i I_i$ | 0, 0 | V, A | Leis das malhas e dos nós |

#### Equação 1 — lei dos nós em B

Entram $I_4$ e $I_6$; sai $I_1$. Logo:

$$\sum_i I_i=0\Rightarrow I_4+I_6-I_1=0$$

$$\boxed{I_1=I_4+I_6}\tag{1}$$

#### Equação 2 — malha superior D→A→B→E→D

| Percurso | Elemento | Sentido de percurso comparado com a polaridade/corrente | Variação |
|---|---|---|---|
| D→A | Fonte 12 V | − para + | $+12\,\mathrm V$ |
| A→B | 4 Ω | A favor de $I_4$ | $-(4\,\Omega)I_4$ |
| B→E | 6 Ω | Contra $I_6$ | $+(6\,\Omega)I_6$ |
| B→E | Fonte 10 V | + para − | $-10\,\mathrm V$ |
| E→D | $R_p=4\,\Omega$ | A favor de $I_4$ | $-(4\,\Omega)I_4$ |

$$\sum_i V_i=0$$

$$12\,\mathrm V-(4\,\Omega)I_4+(6\,\Omega)I_6-10\,\mathrm V-(4\,\Omega)I_4=0$$

Agrupando, com as correntes expressas em ampere:

$$\boxed{8I_4-6I_6=2}\tag{2}$$

Aqui e nas equações numéricas seguintes, os coeficientes 8 e 6 são em Ω e o termo independente é em V; escrevemos apenas os números para resolver o sistema.

#### Equação 3 — malha inferior B→C→F→E→B

| Percurso | Elemento | Sentido | Variação |
|---|---|---|---|
| B→C | 3 Ω | A favor de $I_1$ | $-(3\,\Omega)I_1$ |
| C→F | Fonte 6 V | − para + | $+6\,\mathrm V$ |
| F→E | 1 Ω | A favor de $I_1$ | $-(1\,\Omega)I_1$ |
| E→B | Fonte 10 V | − para + | $+10\,\mathrm V$ |
| E→B | 6 Ω | A favor de $I_6$ | $-(6\,\Omega)I_6$ |

$$\sum_i V_i=0$$

$$-(3\,\Omega)I_1+6\,\mathrm V-(1\,\Omega)I_1+10\,\mathrm V-(6\,\Omega)I_6=0$$

$$\boxed{4I_1+6I_6=16}\tag{3}$$

**Resultado [4] — sistema pronto a resolver:**

$$\begin{cases} I_1=I_4+I_6\\8I_4-6I_6=2\\4I_1+6I_6=16\end{cases}$$

### 🟧 [5] Determinar a corrente na resistência de 4 Ω

**Fórmulas de origem — Formulário, p. 1:** $\sum_i I_i=0$, $\sum_i V_i=0$, $V=RI$. Utilizamos as equações delas deduzidas em [4].

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I_4$ | A calcular | A | [5] |
| $I_6$ | A calcular, eliminar algebricamente | A | [6] |
| $I_1$ | A calcular, substituir pela equação (1) | A | [7] |
| Coeficientes das equações (2),(3) | 8, 6, 4 | Ω | Resistências [4] |
| Termos independentes | 2 e 16 | V | Diferenças/somas das fontes em [4] |

Substituímos (1) em (3):

$$4(I_4+I_6)+6I_6=16$$

$$4I_4+10I_6=16\tag{4}$$

Multiplicamos (2) por 5 e (4) por 3, para eliminar $I_6$ por adição:

$$\begin{aligned}40I_4-30I_6&=10\\12I_4+30I_6&=48\end{aligned}$$

$$52I_4=58$$

$$I_4=\frac{58}{52}=\frac{29}{26}\,\mathrm A$$

$$\boxed{I_4=1,115384615\ldots\,\mathrm A\approx1,12\,\mathrm A}$$

**Resultado [5]:** corrente positiva, A→B (para baixo). Guardamos $29/26$ A para os restantes cálculos, sem arredondar.

### 🟧 [6] Determinar a corrente na resistência de 6 Ω

**Fórmulas de origem — Formulário, p. 1:** $\sum_i V_i=0$, $V=RI$. Usar equação (2) de [4].

$$8I_4-6I_6=2\Rightarrow I_6=\frac{8I_4-2}{6}$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I_6$ | A calcular | A | [6] |
| $I_4$ | $29/26$ | A | [5] |
| 8 | 8 | Ω | $R_4+R_p$ |
| 6 | 6 | Ω | ✅ (9) |
| 2 | 2 | V | $12-10$ V |

$$I_6=\frac{(8\,\Omega)(29/26\,\mathrm A)-2\,\mathrm V}{6\,\Omega}$$

$$I_6=\frac{232/26-2}{6}\,\mathrm A=\frac{180}{156}\,\mathrm A=\frac{15}{13}\,\mathrm A$$

$$\boxed{I_6=1,153846154\ldots\,\mathrm A\approx1,15\,\mathrm A}$$

**Resultado [6]:** corrente positiva, E→B (da direita para a esquerda). Guardamos $15/13$ A para calcular a energia.

### 🟧 [7] Determinar a corrente na resistência de 1 Ω

**Fórmula original — Formulário, p. 1:**

$$\sum_i I_i=0$$

Usando a equação (1) de [4]:

$$I_1=I_4+I_6$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I_1$ | A calcular | A | [7] |
| $I_4$ | $29/26$ | A | [5] |
| $I_6$ | $15/13$ | A | [6] |
| $i$ | Três ramos | — | Nó B |

$$I_1=\frac{29}{26}\,\mathrm A+\frac{15}{13}\,\mathrm A=\frac{29+30}{26}\,\mathrm A$$

$$\boxed{I_1=\frac{59}{26}\,\mathrm A=2,269230769\ldots\,\mathrm A\approx2,27\,\mathrm A}$$

**Resultado [7]:** corrente positiva, F→E (para cima).

**Resposta final b):**

| Resistência | Corrente (módulo) | Sentido real |
|---|---|---|
| 4 Ω | **1,12 A** | Para baixo, A→B |
| 6 Ω | **1,15 A** | Para a esquerda, E→B |
| 1 Ω | **2,27 A** | Para cima, F→E |

Os três módulos coincidem com os do professor após arredondamento.

---

## Alínea c) — Energia dissipada em 6 Ω durante uma hora

### 🟧 [8] Converter a duração para segundos

**Relação de conversão (não é uma fórmula física):** $1\,\mathrm h=60\,\mathrm{min}$; $1\,\mathrm{min}=60\,\mathrm s$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\Delta t$ | 1 | h | ✅ (12) |
| $\Delta t$ convertido | A calcular | s | [8] |

$$\Delta t=1\,\mathrm h\times\frac{60\,\mathrm{min}}{1\,\mathrm h}\times\frac{60\,\mathrm s}{1\,\mathrm{min}}$$

$$\boxed{\Delta t=3600\,\mathrm s}$$

### 🟧 [9] Calcular a potência dissipada no resistor de 6 Ω

**Fórmulas originais — Formulário, p. 1:**

$$P=VI \qquad V=RI$$

Substituindo a segunda na primeira:

$$P=(RI)I=RI^2$$

Utilizamos apenas a resistência de 6 Ω e a corrente que efetivamente a atravessa, não a corrente total do circuito nem a tensão da fonte de 10 V. A diferença de potencial do resistor é $R_6I_6$, distinta da tensão da fonte.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $P=P_6$ | A calcular | W | [9] |
| $V=V_6$ | $R_6 I_6$ (substituído algebricamente) | V | Lei de Ohm |
| $R=R_6$ | 6 | Ω | ✅ (9) |
| $I=I_6$ | $15/13$ | A | [6] |

$$P_6=(6\,\Omega)\left(\frac{15}{13}\,\mathrm A\right)^2$$

$$P_6=6\frac{225}{169}\,\mathrm W=\frac{1350}{169}\,\mathrm W$$

$$\boxed{P_6=7,988165680\ldots\,\mathrm W}$$

**Resultado [9]:** aproximadamente 7,99 joules de energia transformados em calor por segundo. Conservamos a fração exata.

### 🟧 [10] Calcular a energia dissipada

**Fórmula original — Formulário, p. 1:**

$$P=\frac{\Delta E}{\Delta t}$$

Como a potência é constante no modelo (Z), (W), isolamos a energia:

$$\Delta E=P\Delta t$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\Delta E=\Delta E_6$ | A calcular | J | [10] |
| $P=P_6$ | $1350/169$ | W | [9] |
| $\Delta t$ | 3600 | s | [8] |

$$\Delta E_6=\frac{1350}{169}\,\mathrm W\times3600\,\mathrm s$$

$$\Delta E_6=\frac{4860000}{169}\,\mathrm J=28757,3964497\ldots\,\mathrm J$$

Conversão: $1\,\mathrm{kJ}=1000\,\mathrm J$.

$$\boxed{\Delta E_6=28,75739645\ldots\,\mathrm{kJ}\approx28,8\,\mathrm{kJ}}$$

**Resposta final c): 28,8 kJ**, arredondando apenas no final a uma casa decimal em kJ (ou 29 kJ a dois algarismos significativos).

**Comparação com o professor:** a resposta impressa é 28,6 kJ. Se arredondarmos antecipadamente $I_6$ para 1,15 A, obtemos:

$$\Delta E_6=6\times(1,15)^2\times3600\,\mathrm J=28566\,\mathrm J=28,566\,\mathrm{kJ}\approx28,6\,\mathrm{kJ}$$

Assim, o valor do professor é reproduzido pelo arredondamento intermédio; não é necessário alterar a física nem os dados para o obter. A diferença é cerca de 0,19 kJ antes do arredondamento final (0,67%). No exame, conservar o máximo de precisão e mostrar as etapas permite justificar a diferença.

---

## 7. Verificação e interpretação

### 7.1. Conservação da corrente

Fórmula do formulário, p. 1: $\sum_i I_i=0$.

No nó B, usando [5], [6] e [7]:

$$\frac{29}{26}+\frac{15}{13}-\frac{59}{26}=0\,\mathrm A$$

No nó E, entra $I_1$ e saem $I_4$ e $I_6$: a equação é a oposta da anterior, logo também se verifica.

Nos dois resistores de 8 Ω, as tensões são iguais por partilharem D e E. Pela lei de Ohm, as correntes também são iguais, e pela lei dos nós cada uma é metade da corrente do equivalente: com K aberto, $1,5/2=0,75\,\mathrm A$; com K fechado, $(29/26)/2=29/52\,\mathrm A\approx0,558\,\mathrm A$, ambas no sentido E→D. A corrente de 3 Ω é 1,5 A com K aberto e $59/26$ A com K fechado, sentido B→C.

### 7.2. Conservação da tensão

Lei das malhas (formulário, p. 1): $\sum_i V_i=0$.

Com K aberto: $12+6-12(1,5)=0\,\mathrm V$.

Com K fechado, verificar a malha exterior, que não foi usada diretamente na resolução do sistema da alínea b):

$$12+6-(4+4)\frac{29}{26}-(3+1)\frac{59}{26}=18-\frac{232+236}{26}=0\,\mathrm V$$

Verificação adicional das malhas superior e inferior:

$$8\frac{29}{26}-6\frac{15}{13}=2\,\mathrm V$$

$$4\frac{59}{26}+6\frac{15}{13}=16\,\mathrm V$$

Todas as equações estão satisfeitas.

### 7.3. Verificação das unidades e potência

| Grandeza | Relação dimensional | Unidade final |
|---|---|---|
| Resistência equivalente | Soma em série ou inverso de soma de inversos | Ω |
| Corrente | V/Ω | A |
| Tensão | Ω·A | V |
| Potência | Ω·A² = V·A | W |
| Energia | W·s | J |

A potência dissipada é positiva, pois $R_6>0$ e $I_6^2>0$. O modelo ideal prevê que a corrente e a potência permaneçam constantes durante a hora. Em resistores reais, a temperatura pode variar e alterar a resistência; o exercício não fornece informação para modelar esse efeito.

### 7.4. Verificação independente por potenciais nodais

Escolhemos $V_B=0$ V (referência arbitrária). Pela lei de Ohm e pelas polaridades das fontes:

- $V_A=4I_4=58/13$ V.
- $V_D=V_A-12=-98/13$ V.
- $V_C=V_B-3I_1=-177/26$ V.
- $V_F=V_C+6=-21/26$ V.
- $V_E=V_F-I_1=-40/13$ V.

A diferença $V_E-V_D=58/13$ V é a queda no paralelo equivalente em E→D. Dividindo por 4 Ω, reencontramos $29/26$ A. No ramo central, o terminal positivo da fonte de 10 V está a $V_E+10=90/13$ V. A diferença em relação a B, dividida por 6 Ω, devolve $15/13$ A. Logo, as correntes são consistentes também com os potenciais dos nós.

## 8. Resumo para o exame

| Pergunta | O que reconhecer |
|---|---|
| Matéria? | «interruptor K desligado», «liga-se», fontes e resistências → circuitos de corrente contínua; «energia dissipada» → efeito de Joule. |
| Fórmulas? | Formulário, p. 1: associação série/paralelo, $V=RI$, $\sum V_i=0$, $\sum I_i=0$, $P=VI$, $P=\Delta E/\Delta t$. |
| Hipóteses? | (X) fontes ideais; (Y) fios e K ideais; (Z) resistores óhmicos, regime estacionário; (W) K fechado na hora da alínea c). |
| a) | $I_4=I_1=1,5\,\mathrm A$ |
| b) | $I_4\approx1,12\,\mathrm A$; $I_6\approx1,15\,\mathrm A$; $I_1\approx2,27\,\mathrm A$ |
| c) | $\Delta E_6\approx28,8\,\mathrm{kJ}$ sem arredondamento intermédio; 28,6 kJ com a corrente arredondada do professor. |

**O que memorizar:**

1. Antes de calcular, identifique os nós e o estado do interruptor. Um ramo aberto não conduz corrente, mesmo que tenha uma fonte.
2. Série significa mesma corrente; paralelo significa mesma tensão. A posição visual dos símbolos não basta.
3. Em cada malha, assinale as polaridades das fontes e o sentido de referência das correntes antes de escrever sinais.
4. Não confunda sentido de percurso com sentido real da corrente.
5. Para energia dissipada, utilize a corrente que atravessa o resistor pretendido, não outra corrente da rede. Converta horas para segundos e joules para kilojoules apenas no final.
6. Não arredonde valores intermédios se vão ser reutilizados, sobretudo quando serão elevados ao quadrado.

**Fontes de estudo consultadas:** Formulário.pdf, p. 1; Aula 4_5.pdf, p. 2, diapositivos 5–8 (lei de Ohm e efeito de Joule), p. 3, diapositivos 9–12 (f.e.m., Kirchhoff e associações). Enunciado e figura fornecidos pelo utilizador.

## 9. Pré-visualização no VS Code

Extraia todos os ficheiros do ZIP para a mesma pasta. Abra este ficheiro Markdown e use `Ctrl + Shift + V`. O PNG é referenciado por caminho relativo; mantenha-o junto ao Markdown. O JPEG é uma alternativa para abrir diretamente se o visualizador tiver dificuldades. As equações utilizam delimitadores `$...$` e `$$...$$` (requer suporte matemático ativo na pré-visualização).
