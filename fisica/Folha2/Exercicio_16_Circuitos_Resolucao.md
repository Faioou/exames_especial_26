![alt text](image-17.png)
![alt text](image-16.png)

**Temática 2 — Corrente elétrica, associações de resistências e leis de Kirchhoff.**

O desenho conserva as ligações, polaridades e setas do enunciado. Acrescentei o nó inferior comum $O$ e nomes aos resistores para facilitar a leitura. Os dois painéis correspondem a estados diferentes do mesmo circuito, e não a dois circuitos ligados entre si.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Dado o circuito apresentado na figura» | ✅ (1) Fonte esquerda $\mathcal E_L=12,0\,\mathrm V$; terminal positivo voltado para $a$ | As polaridades determinam o sinal das variações de potencial nas malhas |
| «Dado o circuito apresentado na figura» | ✅ (2) Fonte direita $\mathcal E_R=9,0\,\mathrm V$; terminal positivo voltado para $a$ | Atravessar esta fonte da esquerda para a direita corresponde a uma descida de potencial |
| Figura: «3,0 Ω» e «4,0 Ω», ramo esquerdo | ✅ (3) $R_{L1}=3,0\,\Omega$; ✅ (4) $R_{L2}=4,0\,\Omega$ | A ausência de bifurcação entre elas permite a associação em série |
| Figura: «3,0 Ω» e «5,0 Ω», ramo direito | ✅ (5) $R_{R1}=3,0\,\Omega$; ✅ (6) $R_{R2}=5,0\,\Omega$ | Permite calcular a resistência em série do ramo direito |
| Figura: «4,0 Ω», ramo central | ✅ (7) $R_M=4,0\,\Omega$ | Lei de Ohm no ramo central |
| Figura: setas $I_1$, $I_2$ e $I_3$ | ✅ (8) Referências: $I_1$ para cima à esquerda, $I_2$ para baixo à direita, $I_3$ para cima ao centro | Fixam os sinais na lei dos nós e nas malhas |
| «Considere o interruptor S aberto, calcule as correntes $I_1$, $I_2$ e $I_3$» | ✅ (9) Ramo central interrompido; incógnitas [1] e [4] | Lei dos nós e lei das malhas para o único percurso fechado |
| «O interruptor S é fechado, calcule as correntes $I_1$, $I_2$ e $I_3$» | ✅ (10) Ramo central passa a ligar os nós superior e inferior; incógnitas [5] | Há três ramos e duas malhas independentes; são necessárias três equações |
| «Quando o interruptor S está aberto qual a diferença de potencial que se verifica entre os pontos a e b» | ✅ (11) Estado aberto novamente; $V_{ab}$ a calcular [6] | Lei de Ohm e soma algébrica das variações de potencial ao longo de um percurso entre $b$ e $a$ |

**Importante:** os valores apresentados na linha «R» são as respostas do professor. Não são dados a utilizar nos cálculos; serão consultados apenas no fim de cada alínea.

### Conceitos necessários, confirmados nas sebentas

- **Nó:** ponto de ligação onde pode ocorrer divisão da corrente. `Aula 4_5.pdf`, p. 3 (diapositivo 10).
- **Ramo:** percurso entre nós, que pode conter resistências, fontes e interruptores. Numa secção sem bifurcação, a corrente tem a mesma intensidade em todos os componentes (diapositivos 10 e 11, p. 3).
- **Malha:** percurso fechado. A soma algébrica das variações de potencial ao completá-lo é nula (diapositivo 10, p. 3).
- **Fonte ideal:** a força eletromotriz coincide com a tensão aos seus terminais; não existe queda de tensão interna no modelo ideal. A sebenta apresenta a tensão aos terminais e a resistência interna no diapositivo 9, p. 3.
- **Sentido de referência:** uma seta de corrente é uma escolha para escrever as equações. Um valor negativo indica que a corrente real tem sentido contrário, não que a intensidade física seja negativa.
- **Interruptor aberto:** impede a corrente pelo seu ramo, mas os contactos podem estar a potenciais diferentes. Não se deve confundir corrente nula com diferença de potencial nula entre os contactos.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese / condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fontes ideais, de tensão constante | A figura não fornece resistências internas | Usar diretamente 12,0 V e 9,0 V como variações de potencial |
| (Y) | Fios e interruptor fechado ideais; interruptor aberto não condutor | Não são indicadas resistências parasitas | Identificar os nós equipotenciais, estabelecer corrente nula no ramo interrompido |
| (Z) | Regime de corrente contínua estacionário em cada estado | Apenas há fontes contínuas e resistores, sem elementos de armazenamento no modelo | Aplicar as leis de Kirchhoff às correntes estáveis |
| (W) | Resistências óhmicas constantes | São fornecidos os valores das resistências e não há indicação de dependência térmica | Aplicar $V=RI$ |

As condições S aberto e S fechado são **dados**, não hipóteses. A escolha $V_{ab}=V_a-V_b$ fixa a ordem da subtração; se a ordem pedida fosse inversa, mudaria o sinal.

## 3. Fórmulas do formulário, símbolos e unidades

Todas as fórmulas físicas usadas na resolução encontram-se na **página 1 de `Formulário.pdf`**. A fundamentação das regras de associação e sinais é dada em `Aula 4_5.pdf`. Não será necessário recorrer a fórmulas externas.

### F1 — Resistências em série

Expressão original (Formulário, p. 1):

$$R_{eq}=\sum_i R_i$$

Justificação: ✅ (3), (4), (5), (6), (8); não há bifurcações entre os dois resistores de cada ramo exterior. Hipóteses (Y), (Z), (W). Sebenta, p. 3, diapositivo 11.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente do conjunto | $\Omega$ |
| $R_i$ | Resistência de cada componente | $\Omega$ |
| $i$ | Índice de soma, não a corrente | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_{eq}$ | Ω | Ω | [2], [3] a calcular |
| $R_i$ | Ω | Ω | 3,0 e 4,0 à esquerda ✅ (3),(4); 3,0 e 5,0 à direita ✅ (5),(6) |
| $i$ | — | — | Dois resistores por associação |

### F2 — Lei de Ohm

Expressão original (Formulário, p. 1):

$$V=RI$$

Justificação: ✅ (3)–(7), (8), (11); o circuito inclui resistores com valores conhecidos e pretende-se encontrar correntes e diferenças de potencial. Hipóteses (Y), (Z), (W). Sebenta p. 2, diapositivos 5 e 6.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial no resistor | V |
| $R$ | Resistência elétrica | Ω |
| $I$ | Corrente elétrica, com sinal segundo a referência | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V$ | V | V | Quedas nos resistores a calcular no percurso de cada malha |
| $R$ | Ω | Ω | ✅ (3)–(7), ou [2], [3] a calcular |
| $I$ | A | A | [1], [4], [5] a calcular |

Ao percorrer um resistor **no sentido de referência da corrente**, a variação de potencial é $-RI$; no sentido contrário é $+RI$. Trata-se da aplicação com sinal da lei de Ohm, não de outra fórmula física.

### F3 — Primeira lei de Kirchhoff (lei dos nós)

Expressão original (Formulário, p. 1):

$$\sum_i I_i=0$$

Justificação: ✅ (8)–(10); os ramos encontram-se no nó inferior $O$. Hipóteses (Y), (Z). Sebenta p. 3, diapositivo 10: a soma das correntes que entram é igual à soma das que saem.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_i$ | Corrente algébrica de cada ramo | A |
| $i$ | Índice do ramo | Adimensional |
| $\sum_i I_i$ | Soma algébrica de correntes | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_1,I_2,I_3$ | A | A | [1], [4], [5] a calcular; referências ✅ (8) |
| $i$ | — | — | Três ramos |
| $\sum_i I_i$ | A | A | 0, lei dos nós |

### F4 — Segunda lei de Kirchhoff (lei das malhas)

Expressão original (Formulário, p. 1):

$$\sum_i V_i=0$$

Justificação: ✅ (1)–(10); existem fontes, resistores e percursos fechados. Hipóteses (X), (Y), (Z), (W). Sebenta p. 3, diapositivo 10.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de potencial em cada elemento da malha | V |
| $i$ | Índice do elemento | Adimensional |
| $\sum_i V_i$ | Soma das variações de potencial numa volta fechada | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_i$ (fontes) | V | V | $\pm12,0$ e $\pm9,0$ conforme percurso ✅ (1),(2), (X) |
| $V_i$ (resistores) | V | V | $\pm RI$ a calcular, F2 |
| $i$ | — | — | Elementos da malha selecionada |
| $\sum_i V_i$ | V | V | 0, lei das malhas |

### Convenção das diferenças de potencial

Por definição, $V_{ab}=V_a-V_b$. A sebenta p. 3, diapositivo 9, ilustra a diferença de potencial entre terminais. Ao percorrer um caminho de $b$ até $a$, somam-se as variações de potencial: o resultado é $V_a-V_b$. É a mesma contabilidade de tensões da lei das malhas, mas para um caminho aberto, sem impor soma nula.

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor/origem |
|---|---|---|---|---|
| $V_a$ | Potencial do contacto superior | V | V | A calcular relativamente a $O$ |
| $V_b$ | Potencial do contacto inferior | V | V | A calcular relativamente a $O$ |
| $V_{ab}$ | Diferença de potencial ordenada | V | V | [6] a calcular |

## 4. Tabelas por componente e organização dos dados

Todos os dados já estão em unidades SI: não é necessária qualquer conversão.

| Objeto / região | Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes da resolução |
|---|---|---|---|---|---|
| Fonte esquerda | F.e.m. | $\mathcal E_L$ | ✅ (1) | Nenhuma | 12,0 V |
| Fonte direita | F.e.m. | $\mathcal E_R$ | ✅ (2) | Nenhuma | 9,0 V |
| Resistor vertical esquerdo | Resistência | $R_{L1}$ | ✅ (3) | Nenhuma | 3,0 Ω |
| Resistor horizontal esquerdo | Resistência | $R_{L2}$ | ✅ (4) | Nenhuma | 4,0 Ω |
| Resistor vertical direito | Resistência | $R_{R1}$ | ✅ (5) | Nenhuma | 3,0 Ω |
| Resistor horizontal direito | Resistência | $R_{R2}$ | ✅ (6) | Nenhuma | 5,0 Ω |
| Resistor central | Resistência | $R_M$ | ✅ (7) | Nenhuma | 4,0 Ω |
| Interruptor | Estado | $S$ | ✅ (9)–(11) | Separar situações | Aberto em a), c); fechado em b) |

### Conjuntos de resistências e incógnitas

| Conjunto | Símbolo | Dado e referência | Operação | Valor final |
|---|---|---|---|---|
| Ramo central aberto | $I_3$ | ✅ (9) | Continuidade da corrente | [1] a calcular |
| Resistências do ramo esquerdo | $R_L$ | ✅ (3),(4) | F1 | [2] a calcular |
| Resistências do ramo direito | $R_R$ | ✅ (5),(6) | F1 | [3] a calcular |
| Malha exterior aberta | $I_1,I_2$ | ✅ (1),(2),(8),(9) | F2, F3, F4 | [4] a calcular |
| Circuito fechado | $I_1,I_2,I_3$ | ✅ (1),(2),(7),(8),(10) | Sistema F2–F4 | [5] a calcular |
| Contactos do interruptor aberto | $V_{ab}$ | ✅ (11) | Diferenças de potencial e F2 | [6] a calcular |

**Atenção:** os resistores centrais e exteriores não podem ser reduzidos como se fossem três resistências passivas em paralelo quando as fontes estão presentes. Cada ramo exterior possui uma fonte, que deve ser contabilizada nas equações de malha.

## 5. Resolução passo a passo

# Alínea a) Interruptor S aberto

### 🟧 [1] Corrente no ramo central

**Objetivo:** estabelecer a corrente $I_3$ antes de calcular as restantes correntes.

**Fórmula original:** $\sum_i I_i=0$ (F3, formulário p. 1). A conservação de corrente aplica-se ao ramo interrompido, em conjunto com (Y) e (Z): não existe passagem de corrente através do contacto aberto, nem outro caminho para a corrente no resistor central.

| Símbolo | Unidade | Valor/origem |
|---|---|---|
| $I_S$ | A | 0; condição de interruptor aberto ✅ (9), hipótese (Y) |
| $I_3$ | A | A calcular [1] |
| $\sum_i I_i$ | A | 0, F3 |

No contacto $b$, considerando o trecho central sem bifurcação:

$$I_3-I_S=0$$

$$I_3-0\,\mathrm A=0$$

**Resultado [1]:** $\boxed{I_3=0\,\mathrm A}$.

O ramo central não participa no percurso fechado da corrente. Vamos reduzir os resistores dos ramos exteriores.

### 🟧 [2] Resistência do ramo esquerdo

**Fórmula original:** $R_{eq}=\sum_i R_i$ (F1, p. 1). ✅ (3),(4); (Y), (W).

| Símbolo | Unidade | Valor/origem |
|---|---|---|
| $R_L$ | Ω | A calcular [2] |
| $R_{L1}$ | Ω | 3,0 ✅ (3) |
| $R_{L2}$ | Ω | 4,0 ✅ (4) |
| $i$ | — | Dois resistores |

$$R_L=R_{L1}+R_{L2}$$
$$R_L=3,0\,\Omega+4,0\,\Omega=7,0\,\Omega$$

**Resultado [2]:** $\boxed{R_L=7,0\,\Omega}$.

### 🟧 [3] Resistência do ramo direito

**Fórmula original:** $R_{eq}=\sum_i R_i$ (F1, p. 1). ✅ (5),(6); (Y), (W).

| Símbolo | Unidade | Valor/origem |
|---|---|---|
| $R_R$ | Ω | A calcular [3] |
| $R_{R1}$ | Ω | 3,0 ✅ (5) |
| $R_{R2}$ | Ω | 5,0 ✅ (6) |
| $i$ | — | Dois resistores |

$$R_R=R_{R1}+R_{R2}$$
$$R_R=3,0\,\Omega+5,0\,\Omega=8,0\,\Omega$$

**Resultado [3]:** $\boxed{R_R=8,0\,\Omega}$.

Já podemos escrever a equação da malha exterior, conservando as duas fontes.

### 🟧 [4] Correntes nos ramos exteriores

**Fórmulas originais:** (Formulário, p. 1)

$$\sum_i I_i=0;\qquad \sum_i V_i=0;\qquad V=RI$$

✅ (1),(2),(8),(9), resultados [1]–[3]; hipóteses (X)–(W).

| Símbolo | Unidade | Valor/origem |
|---|---|---|
| $I_1,I_2$ | A | A calcular [4] |
| $I_3$ | A | 0 [1] |
| $I$ | A | Corrente comum a calcular [4] |
| $R_L$ | Ω | 7,0 [2] |
| $R_R$ | Ω | 8,0 [3] |
| $\mathcal E_L$ | V | 12,0 ✅ (1) |
| $\mathcal E_R$ | V | 9,0 ✅ (2) |
| $V_i$ | V | Variações nos elementos, calculadas por F2 e polaridade |
| $i$ | — | Índice do ramo ou elemento |
| $\sum_i I_i,\sum_i V_i$ | A, V | 0 e 0 respetivamente, F3 e F4 |

**Primeiro, lei dos nós.** No nó inferior $O$, $I_2$ entra (vem do ramo direito); $I_1$ e $I_3$ saem. Assim:

$$I_2-I_1-I_3=0$$
$$I_2-I_1-0=0\quad\Longrightarrow\quad I_1=I_2=I$$

**Segundo, lei das malhas.** Percorremos a malha exterior no sentido horário, começando em $O$, seguindo pelo lado esquerdo até $a$, depois pelo lado direito até $O$.

| Elemento atravessado | Sentido de travessia | Variação de potencial |
|---|---|---|
| Resistores esquerdos | No sentido de $I_1$ | $-R_L I$ |
| Fonte de 12 V | De − para + | $+\mathcal E_L$ |
| Fonte de 9 V | De + para − | $-\mathcal E_R$ |
| Resistores direitos | No sentido de $I_2$ | $-R_R I$ |

Portanto:

$$-R_L I+\mathcal E_L-\mathcal E_R-R_R I=0$$

Substituição:

$$-(7,0\,\Omega)I+12,0\,\mathrm V-9,0\,\mathrm V-(8,0\,\Omega)I=0$$

$$3,0\,\mathrm V=(15,0\,\Omega)I$$

$$I=\frac{3,0\,\mathrm V}{15,0\,\Omega}=0,20\,\mathrm A$$

O sinal positivo confirma os sentidos das duas setas originais: para cima à esquerda e para baixo à direita.

**Resposta da alínea a) — [1] e [4]:**

$$\boxed{I_1=I_2=0,20\,\mathrm A;\qquad I_3=0\,\mathrm A}$$

Coincide com o professor. Note-se que as fontes se opõem na malha exterior: a diferença entre as suas tensões é 3 V, não 21 V.

# Alínea b) Interruptor S fechado

### 🟧 [5] Determinar simultaneamente as três correntes

**Objetivo:** calcular $I_1$, $I_2$ e $I_3$ no novo estado. Não se podem reutilizar as correntes da alínea a), porque o interruptor fechado cria um novo ramo condutor.

**Fórmulas originais:** (Formulário, p. 1)

$$\sum_i I_i=0;\qquad \sum_i V_i=0;\qquad V=RI$$

✅ (1),(2),(7),(8),(10), resultados [2],[3]; hipóteses (X)–(W). As resistências equivalentes dos ramos exteriores permanecem iguais porque as ligações dentro de cada ramo não foram alteradas.

| Símbolo | Unidade | Valor/origem |
|---|---|---|
| $I_1$ | A | A calcular [5], para cima à esquerda (referência) |
| $I_2$ | A | A calcular [5], para baixo à direita (referência) |
| $I_3$ | A | A calcular [5], para cima no centro (referência) |
| $R_L$ | Ω | 7,0 [2] |
| $R_R$ | Ω | 8,0 [3] |
| $R_M$ | Ω | 4,0 ✅ (7) |
| $\mathcal E_L$ | V | 12,0 ✅ (1) |
| $\mathcal E_R$ | V | 9,0 ✅ (2) |
| $V_i$ | V | A determinar por $\pm RI$ e polaridades |
| $i$ | — | Índice dos ramos/elementos |
| $\sum_i I_i,\sum_i V_i$ | A, V | 0 e 0, F3 e F4 |

#### Equação 1 — Nó inferior O

$I_2$ entra; $I_1$ e $I_3$ saem, de acordo com as setas escolhidas na figura, independentemente dos seus sinais finais.

$$I_2-I_1-I_3=0$$

$$\boxed{I_2=I_1+I_3}\tag{1}$$

#### Equação 2 — Malha esquerda

Percurso escolhido: $O\to$ lado esquerdo $\to a\to b\to O$ (horário).

| Elemento | Travessia | Variação de potencial |
|---|---|---|
| Resistores esquerdos | No sentido de $I_1$ | $-R_L I_1$ |
| Fonte de 12 V | De − para + | $+\mathcal E_L$ |
| Interruptor fechado | Fio ideal | 0 |
| Resistor central | Para baixo, contrário à referência $I_3$ | $+R_M I_3$ |

$$-R_L I_1+\mathcal E_L+R_M I_3=0$$

$$-(7\,\Omega)I_1+12\,\mathrm V+(4\,\Omega)I_3=0$$

$$\boxed{7 I_1-4 I_3=12}\tag{2}$$

Na forma numérica simplificada, as correntes são expressas em A, os coeficientes em Ω e o termo independente em V.

#### Equação 3 — Malha direita

Percurso escolhido: $a\to$ lado direito $\to O\to b\to a$ (horário).

| Elemento | Travessia | Variação de potencial |
|---|---|---|
| Fonte de 9 V | De + para − | $-\mathcal E_R$ |
| Resistores direitos | No sentido de $I_2$ | $-R_R I_2$ |
| Resistor central | Para cima, no sentido de $I_3$ | $-R_M I_3$ |
| Interruptor fechado | Fio ideal | 0 |

$$-\mathcal E_R-R_R I_2-R_M I_3=0$$

$$-9\,\mathrm V-(8\,\Omega)I_2-(4\,\Omega)I_3=0$$

$$\boxed{8 I_2+4 I_3=-9}\tag{3}$$

#### Resolução algébrica do sistema

Reunindo as três equações, com valores numéricos em unidades SI:

$$\begin{cases}
I_2=I_1+I_3\\
7I_1-4I_3=12\\
8I_2+4I_3=-9
\end{cases}$$

Substituir a equação (1) na (3):

$$8(I_1+I_3)+4I_3=-9$$
$$8I_1+12I_3=-9\tag{4}$$

Multiplicar a equação (2) por 3 (operação algébrica):

$$21I_1-12I_3=36\tag{5}$$

Somar (4) e (5), cancelando $I_3$:

$$29I_1=27$$
$$I_1=\frac{27}{29}\,\mathrm A=0,9310344828\,\mathrm A$$

Da equação (2):

$$4I_3=7I_1-12$$
$$I_3=\frac{7(27/29)-12}{4}\,\mathrm A=-\frac{159}{116}\,\mathrm A=-1,3706896552\,\mathrm A$$

Da equação (1):

$$I_2=\frac{27}{29}\,\mathrm A-\frac{159}{116}\,\mathrm A=-\frac{51}{116}\,\mathrm A=-0,4396551724\,\mathrm A$$

**Resposta da alínea b) — [5]:**

$$\boxed{I_1=+0,93\,\mathrm A;\quad I_2=-0,44\,\mathrm A;\quad I_3=-1,37\,\mathrm A}$$

| Corrente | Valor algébrico | Intensidade (módulo) | Sentido real |
|---|---|---|---|
| $I_1$ | +0,93 A | 0,93 A | Para cima, igual à seta |
| $I_2$ | −0,44 A | 0,44 A | Para cima, contrário à seta |
| $I_3$ | −1,37 A | 1,37 A | Para baixo, contrário à seta |

Coincide com o professor, após arredondamento. As fontes alimentam o ramo central, pelo que as correntes exteriores chegam ao nó superior e a corrente central sai dele para baixo.

# Alínea c) Diferença de potencial entre a e b com S aberto

### 🟧 [6] Calcular $V_{ab}$

**Objetivo:** determinar a tensão entre os contactos no estado aberto. Retomamos os valores da alínea a), não os da alínea b).

**Fórmula original:** $V=RI$ (F2, Formulário p. 1), usando a soma algébrica das variações de potencial conforme F4 e a definição $V_{ab}=V_a-V_b$.

✅ (1),(7),(11), resultados [1],[2],[4]; hipóteses (X)–(W).

| Símbolo | Unidade | Valor/origem |
|---|---|---|
| $V_{ab}$ | V | A calcular [6] |
| $V_O$ | V | 0, escolha de referência conveniente; não é uma ligação física à terra |
| $V_b-V_O$ | V | A calcular por F2 |
| $V_a-V_O$ | V | A calcular pelo ramo esquerdo |
| $R_M$ | Ω | 4,0 ✅ (7) |
| $I_3$ | A | 0 [1] |
| $R_L$ | Ω | 7,0 [2] |
| $I_1$ | A | 0,20 [4] |
| $\mathcal E_L$ | V | 12,0 ✅ (1) |

#### 1.º — Percurso de b até O

Como a corrente no resistor central é nula, a sua diferença de potencial também é nula:

$$V_O-V_b=R_M I_3$$
$$V_O-V_b=(4,0\,\Omega)(0\,\mathrm A)=0\,\mathrm V$$

Logo, $V_b=V_O=0\,\mathrm V$ na referência escolhida.

#### 2.º — Percurso de O até a pelo ramo esquerdo

Atravessamos os resistores no sentido da corrente e a fonte de 12 V do terminal negativo para o positivo.

$$V_a-V_O=-R_L I_1+\mathcal E_L$$

$$V_a-V_O=-(7,0\,\Omega)(0,20\,\mathrm A)+12,0\,\mathrm V$$

$$V_a-V_O=-1,40\,\mathrm V+12,0\,\mathrm V=10,60\,\mathrm V$$

#### 3.º — Diferença de potencial entre os contactos

$$V_{ab}=V_a-V_b=(V_a-V_O)-(V_b-V_O)$$

$$V_{ab}=10,60\,\mathrm V-0\,\mathrm V$$

**Resposta da alínea c) — [6]:**

$$\boxed{V_{ab}=+10,6\,\mathrm V}$$

O ponto $a$ está a um potencial 10,6 V superior ao ponto $b$. O resultado coincide com o professor. Se fosse solicitada $V_{ba}$, o resultado seria −10,6 V.

O interruptor aberto não permite corrente, mas pode suportar uma tensão não nula. O contacto $b$ permanece ligado ao nó inferior através do resistor de 4 Ω; como não existe corrente nesse resistor, não há queda de tensão nele.

## 6. Verificação e interpretação física

### 6.1. Unidades

| Operação | Verificação dimensional |
|---|---|
| Resistências em série | Ω + Ω = Ω |
| Corrente pela lei de Ohm | V/Ω = A |
| Variação de potencial em resistor | Ω × A = V |
| Lei dos nós | Soma algébrica de grandezas em A |
| Lei das malhas | Soma algébrica de grandezas em V |

### 6.2. Conferência da alínea a)

Com S aberto, a soma das variações da malha exterior é:

$$12-9-7(0,2)-8(0,2)=3-1,4-1,6=0\,\mathrm V$$

A lei dos nós também se verifica: $0,2-0,2-0=0\,\mathrm A$.

### 6.3. Conferência da alínea b) por potenciais nodais

Escolha $V_O=0$. Com S fechado, os contactos $a$ e $b$ têm o mesmo potencial, $V_N$. Pelas mesmas expressões F2 e F4, cada ramo fornece uma maneira independente de determinar esse potencial:

$$V_N=12-7I_1=9+8I_2=-4I_3$$

Substituindo os valores exatos de [5], em volts:

$$12-7\frac{27}{29}=\frac{159}{29}\approx5,48276$$

$$9+8\left(-\frac{51}{116}\right)=\frac{159}{29}\approx5,48276$$

$$-4\left(-\frac{159}{116}\right)=\frac{159}{29}\approx5,48276$$

Os três ramos dão o mesmo potencial. A lei dos nós verifica-se exatamente:

$$-\frac{51}{116}-\frac{108}{116}-\left(-\frac{159}{116}\right)=0\,\mathrm A$$

No circuito fechado, o interruptor ideal tem tensão nula entre contactos, apesar de transportar corrente.

### 6.4. Conferência da alínea c) pelo ramo direito

Com S novamente aberto, percorremos $O\to$ ramo direito $\to a$. O caminho é contrário à referência $I_2$ e atravessa a fonte de 9 V de − para +:

$$V_a-V_O=R_R I_2+\mathcal E_R$$

$$V_a-V_O=(8\,\Omega)(0,20\,\mathrm A)+9\,\mathrm V=10,6\,\mathrm V$$

Como $V_b=V_O$, obtemos novamente $V_{ab}=10,6\,\mathrm V$.

### 6.5. Interpretação global

| Estado | Ramo esquerdo | Ramo direito | Ramo central |
|---|---|---|---|
| Aberto | Corrente para cima | Corrente para baixo | Sem corrente |
| Fechado | Corrente para cima | Corrente para cima | Corrente para baixo |

A abertura ou fecho do interruptor altera a topologia do circuito e, consequentemente, as correntes. É errado reutilizar os valores de corrente do estado aberto no estado fechado. As fontes e fios foram modelados como ideais; não foram fornecidos dados para incluir resistências internas ou efeitos transitórios reais.

## 7. Resumo para o exame

| Pergunta | O que identificar no enunciado |
|---|---|
| Matéria? | «circuito», «interruptor S aberto», «S é fechado», «diferença de potencial»: Temática 2 |
| Fórmulas? | Associação em série, $V=RI$, $\sum_i I_i=0$, $\sum_i V_i=0$; todas na p. 1 do formulário |
| Hipóteses? | Fontes e fios ideais; interruptor ideal; resistências óhmicas; regime estacionário |
| Resposta a) | $I_1=I_2=0,20\,\mathrm A$; $I_3=0\,\mathrm A$ |
| Resposta b) | $I_1=0,93\,\mathrm A$; $I_2=-0,44\,\mathrm A$; $I_3=-1,37\,\mathrm A$ |
| Resposta c) | $V_{ab}=+10,6\,\mathrm V$ |

### O que memorizar

1. A placa longa do símbolo de uma fonte indica o terminal positivo.
2. Atravessar uma fonte de − para + dá uma subida de potencial; no sentido inverso, uma descida.
3. Num resistor, ao percorrer o sentido de referência da corrente escreve-se $-RI$; no sentido contrário, $+RI$.
4. Na lei dos nós, distinguir correntes que entram e saem pelas setas de referência; manter a convenção até ao fim.
5. Uma corrente negativa indica inversão do sentido real, não um erro de cálculo.
6. Interruptor aberto: corrente nula no ramo, tensão entre contactos não necessariamente nula. Interruptor fechado ideal: tensão nula entre contactos, corrente não necessariamente nula.
7. Para cada posição do interruptor, reavaliar a topologia antes de escrever as equações.

## 8. Fontes de estudo e utilização no VS Code

- `Formulário.pdf`, página 1: lei de Ohm, resistências em série e duas leis de Kirchhoff.
- `Aula 4_5.pdf`, página 2, diapositivos 5–6: lei de Ohm e resistência de um condutor; página 3, diapositivo 9: força eletromotriz; diapositivo 10: leis de Kirchhoff; diapositivo 11: resistências em série.
- Enunciado e figura do exercício 16 fornecidos nesta conversa; soluções impressas utilizadas exclusivamente para comparação.

Extrair o ZIP para uma pasta, abrir este Markdown e utilizar `Ctrl + Shift + V` no VS Code. O ficheiro PNG deve ficar na mesma pasta que o Markdown. A versão JPEG é uma alternativa de visualização.
