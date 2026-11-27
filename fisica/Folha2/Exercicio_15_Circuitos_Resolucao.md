![alt text](image-19.png)
![alt text](image-18.png)

O desenho apresenta o circuito experimental durante a descarga (à esquerda) e a sua representação equivalente (à direita). O voltímetro está ligado diretamente aos terminais A e B do condensador. A caixa tracejada representa o instrumento através da sua resistência interna de entrada, $R_V$.

As incógnitas são 🟧 [1] $R_{eq}$ e 🟧 [2] $\tau$. Não existem alíneas no enunciado: ambas pertencem à mesma questão. Os sentidos das correntes são ilustrativos, condicionados à escolha de A inicialmente a potencial superior a B. O enunciado não indica a polaridade inicial nem o valor da tensão.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «a descarga de um condensador de capacidade C» | ✅ (1) Capacidade $C$, em F; valor numérico não fornecido. O condensador perde a carga anteriormente armazenada. | A constante de tempo de um circuito RC depende da capacidade e da resistência equivalente do percurso de descarga. |
| «através de uma resistência R» | ✅ (2) Resistência de descarga $R$, em $\Omega$; valor numérico não fornecido. | É necessário determinar a resistência que o condensador efetivamente vê durante a descarga. |
| «medindo a tensão nos terminais de um condensador» | ✅ (3) O voltímetro mede a diferença de potencial entre os mesmos dois terminais A e B do condensador. | A ligação do voltímetro é em paralelo com o condensador e com a resistência de descarga. A associação de resistências em paralelo permite calcular $R_{eq}$. |
| «supor que o voltímetro é ideal» | Referência ao modelo ideal: resistência interna infinita, sem corrente no voltímetro. | O modelo ideal é apenas uma referência para comparar o resultado obtido com o instrumento real. |
| «a sua resistência interna R_V não for infinita» | ✅ (4) Resistência interna finita $R_V$, em $\Omega$; valor numérico não fornecido. | O voltímetro oferece um segundo percurso de descarga. Devemos incluir $R_V$ no cálculo de $R_{eq}$. |
| «qual a constante de tempo do circuito?» | 🟧 [2] $\tau$, em s — a calcular. | A fórmula da constante de tempo aplica-se depois de determinar a resistência equivalente 🟧 [1]. |

**Atenção:** os dados são simbólicos. Nenhum valor numérico de $R$, $R_V$ ou $C$ é indicado. Por isso, a resposta será uma expressão algébrica, não um número de segundos.

### 2.1. Conceitos novos e ligação às sebentas

- **Condensador:** componente que armazena carga elétrica; durante a descarga fornece energia ao circuito resistivo.
- **Voltímetro:** instrumento utilizado para medir diferenças de potencial. Liga-se entre os dois pontos cuja tensão se pretende medir. Na sebenta `Aula 4_5.pdf`, página 7 do PDF, diapositivo 25 («Equipamentos de Medida»), o desenho mostra a ligação em paralelo e indica que a resistência interna do voltímetro deve ser aproximadamente infinita.
- **Resistência interna do voltímetro:** neste exercício, é a resistência de entrada entre os seus terminais. Sendo finita, permite a passagem de corrente e altera o circuito medido. Este efeito é deduzido da associação em paralelo, não é uma fórmula nova.
- **Nó:** ponto de ligação elétrica comum; fios ideais que ligam vários pontos sem componentes intermédios pertencem ao mesmo nó. A sebenta, página 3, diapositivo 10, introduz os nós e as leis de Kirchhoff.
- **Associação em paralelo:** os componentes estão ligados aos mesmos dois nós e têm a mesma diferença de potencial. A página 3, diapositivo 12, apresenta esta associação e a expressão da resistência equivalente.
- **Constante de tempo:** caracteriza a rapidez da evolução da tensão ou carga no circuito RC. A página 6, diapositivos 21 a 23, apresenta a constante de tempo e as curvas de descarga. Após uma constante de tempo, a tensão de descarga é aproximadamente 37% da inicial; após cinco constantes de tempo, resta menos de 1% (descarga praticamente completa, não exatamente nula).

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fonte de carregamento desligada durante a descarga; não existem outros ramos relevantes além dos representados. | O enunciado descreve a descarga através de uma resistência, sem mencionar fonte ligada. | Identificar o percurso de descarga e aplicar o modelo RC. |
| (Y) | O voltímetro real é modelado apenas por uma resistência de entrada positiva e finita $R_V$, constante. | É o único parâmetro não ideal referido. | Associar $R_V$ em paralelo com $R$. |
| (Z) | Condensador ideal de capacidade constante $C>0$, resistência $R>0$ constante e fios ideais; desprezam-se outras fugas, capacitâncias parasitas e resistências internas. | Não são fornecidos dados para um modelo mais complexo. | Aplicar a expressão da constante de tempo de primeira ordem. |
| (W) | Para ilustrar os sentidos das correntes, A está inicialmente a potencial superior a B. | A polaridade não é especificada; pode escolher-se uma referência. | Desenhar correntes sem atribuir uma polaridade como facto. Não afeta a constante de tempo. |

O valor da tensão inicial é indeterminado e não é necessário para calcular $\tau$. O voltímetro considera-se ligado ao longo da descarga. Se o instrumento tivesse capacitância de entrada significativa ou se a fonte permanecesse ligada, seria necessário analisar o circuito correspondente; não existem dados para tal.

## 4. Fórmulas originais do formulário e unidades SI

### 4.1. Resistências em paralelo

**Formulário.pdf — página 1:**

$$
\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}
$$

Justificação: ✅ (2), ✅ (3) e ✅ (4). As duas resistências estão entre A e B. Hipóteses (X), (Y), (Z). Confirmado na sebenta `Aula 4_5.pdf`, página 3, diapositivo 12.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente da associação | $\Omega$ |
| $R_i$ | Resistência de cada ramo resistivo | $\Omega$ |
| $i$ | Índice que identifica cada resistência | Adimensional |
| $R$ | Resistência de descarga (primeiro termo) | $\Omega$ |
| $R_V$ | Resistência interna do voltímetro (segundo termo) | $\Omega$ |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $R_{eq}$ | $\Omega$ | $\Omega$ | 🟧 [1] A calcular |
| $R_i$ | $\Omega$ | $\Omega$ | $R$ e $R_V$ — ✅ (2), ✅ (4) |
| $i$ | — | — | Dois termos, pela topologia |
| $R$ | $\Omega$ | $\Omega$ | Dado simbólico ✅ (2) |
| $R_V$ | $\Omega$ | $\Omega$ | Dado simbólico ✅ (4) |

### 4.2. Constante de tempo do circuito RC

**Formulário.pdf — página 1:**

$$
\tau=R_{eq}C
$$

Justificação: ✅ (1), ✅ (2), ✅ (3) e ✅ (4). Trata-se da descarga de um condensador através da rede resistiva real. Hipóteses (X), (Y), (Z). A sebenta, página 6, diapositivos 21 e 22, apresenta a constante de tempo do circuito RC.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\tau$ | Constante de tempo | s |
| $R_{eq}$ | Resistência equivalente vista pelo condensador | $\Omega$ |
| $C$ | Capacidade do condensador | F |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\tau$ | s | s | 🟧 [2] A calcular |
| $R_{eq}$ | $\Omega$ | $\Omega$ | 🟧 [1] A calcular |
| $C$ | F | F | Dado simbólico ✅ (1) |

## 5. Tabelas por componente e organização da resolução

### Condensador

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Capacidade | $C$ | ✅ (1) | Nenhuma conversão necessária; unidade SI F | $C$ (F) |
| Tensão inicial | $V(0)$ | Não fornecida | Não necessária para a constante de tempo | Indeterminada |

### Resistência de descarga

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Resistência | $R$ | ✅ (2) | Nenhuma; unidade SI $\Omega$ | $R$ ($\Omega$) |
| Terminais | A e B | Circuito de descarga; (X) | Identificação dos nós | A–B |

### Voltímetro real

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Resistência interna | $R_V$ | ✅ (4) | Nenhuma; unidade SI $\Omega$ | $R_V$ ($\Omega$), finita |
| Terminais | A e B | ✅ (3) | Identificação da ligação de medida | A–B |

### Conjunto resistivo e circuito RC

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Resistência equivalente | $R_{eq}$ | ✅ (2), ✅ (4), (X)–(Z) | Associação em paralelo | 🟧 [1] A calcular |
| Constante de tempo | $\tau$ | ✅ (1), [1], (X)–(Z) | Fórmula RC | 🟧 [2] A calcular |

**Sequência:** [1] resistência equivalente → [2] constante de tempo (resposta final).

## 6. Resolução passo a passo

### 🟧 [1] Determinar a resistência equivalente vista pelo condensador

**Objetivo:** substituir os dois percursos resistivos de descarga por uma única resistência equivalente.

**1.º — Fórmula original (Formulário.pdf, página 1)**

$$
\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}
$$

**Porque é paralelo e não série?** Observe o esquema: uma extremidade de $R$ está ligada ao nó A e a outra ao nó B. O mesmo acontece com $R_V$. Assim, a corrente que sai do condensador pode dividir-se em dois percursos. A corrente não tem de atravessar primeiro $R$ e depois $R_V$. A associação é em paralelo, independentemente de como os componentes estão desenhados. Aplicam-se (X), (Y), (Z).

**2.º — Valores e origem**

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $R_{eq}$ | $\Omega$ | 🟧 [1] A calcular |
| $R_i$ | $\Omega$ | $R$, $R_V$ |
| $i$ | — | Dois termos da soma (topologia A–B) |
| $R$ | $\Omega$ | ✅ (2), simbólico |
| $R_V$ | $\Omega$ | ✅ (4), simbólico e finito |

**3.º — Substituição simbólica**

$$
\frac{1}{R_{eq}}=\frac{1}{R}+\frac{1}{R_V}
$$

Cada termo do lado direito tem unidade $\Omega^{-1}$.

**4.º — Desenvolvimento algébrico**

Colocamos as duas frações com o mesmo denominador:

$$
\frac{1}{R_{eq}}=\frac{R_V}{RR_V}+\frac{R}{RR_V}
$$

$$
\frac{1}{R_{eq}}=\frac{R_V+R}{RR_V}
$$

Invertemos os dois membros (as resistências são positivas, hipótese Z):

$$
R_{eq}=\frac{RR_V}{R+R_V}
$$

**5.º — Resultado [1]**

$$
\boxed{R_{eq}=\frac{RR_V}{R+R_V}\quad (\Omega)}
$$

A unidade é $\Omega^2/\Omega=\Omega$. O voltímetro adiciona um percurso para a descarga, pelo que a resistência equivalente diminui relativamente a $R$.

**6.º — Ligação ao próximo passo:** conhecemos agora a resistência efetiva do circuito de descarga. Vamos utilizá-la na expressão da constante de tempo.

### 🟧 [2] Determinar a constante de tempo do circuito

**Objetivo:** obter a expressão de $\tau$ em função das três grandezas fornecidas simbolicamente pelo enunciado.

**1.º — Fórmula original (Formulário.pdf, página 1)**

$$
\tau=R_{eq}C
$$

Usamos $R_{eq}$, não apenas $R$, porque o voltímetro real está ligado durante a descarga (X), (Y), (Z).

**2.º — Valores e origem**

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $\tau$ | s | 🟧 [2] A calcular |
| $R_{eq}$ | $\Omega$ | $RR_V/(R+R_V)$, resultado 🟧 [1] |
| $C$ | F | ✅ (1), simbólico |
| $R$ | $\Omega$ | ✅ (2), incluído em [1] |
| $R_V$ | $\Omega$ | ✅ (4), incluído em [1] |

**3.º — Substituição**

$$
\tau=\left(\frac{RR_V}{R+R_V}\right)C
$$

**4.º — Cálculo algébrico**

$$
\tau=\frac{CRR_V}{R+R_V}
$$

Não existem números a substituir. A expressão está na forma pedida.

**5.º — Resultado [2] e resposta final**

$$
\boxed{\tau=\frac{CRR_V}{R+R_V}\quad (\mathrm{s})}
$$

**Comparação com o professor:** o resultado impresso é $CR_VR/(R+R_V)$. É exatamente a mesma expressão, apenas com a ordem dos fatores do numerador trocada. O resultado coincide.

**6.º — Ligação à verificação:** resta confirmar se a expressão tem as unidades corretas e se recupera o caso ideal quando $R_V$ tende para infinito.

## 7. Verificação e interpretação física

### 7.1. Verificação dimensional

Pelas definições das unidades do SI, $1\,\Omega=1\,\mathrm{V/A}$, $1\,\mathrm{F}=1\,\mathrm{C/V}$ e $1\,\mathrm{A}=1\,\mathrm{C/s}$. Aqui, C na unidade representa coulomb; o símbolo $C$ em itálico representa capacidade.

$$
[\tau]=\frac{\mathrm{F}\,\Omega^2}{\Omega}
=\mathrm{F}\,\Omega
=\frac{\mathrm{C}}{\mathrm{V}}\frac{\mathrm{V}}{\mathrm{A}}
=\frac{\mathrm{C}}{\mathrm{A}}=\mathrm{s}
$$

As unidades são corretas.

### 7.2. Limite do voltímetro ideal

Partimos do resultado [2] e dividimos numerador e denominador por $R_V$ (operação algébrica):

$$
\tau=\frac{CR}{1+R/R_V}
$$

Quando $R_V\to\infty$, o quociente $R/R_V\to0$. Portanto:

$$
\lim_{R_V\to\infty}\tau=CR
$$

Recuperamos a constante de tempo habitual do condensador que descarrega apenas através de $R$.

### 7.3. Comparação com o instrumento real

Para $R>0$ e $0<R_V<\infty$ temos $1+R/R_V>1$. Logo, pela expressão já deduzida:

$$
0<\tau<RC
$$

A resistência interna finita faz com que a descarga ocorra mais rapidamente. O instrumento não se limita a observar a tensão: também altera o circuito.

Como teste algébrico (não é um dado do enunciado), se $R_V=R$, então:

$$
\tau=\frac{CR^2}{2R}=\frac{RC}{2}
$$

A constante de tempo fica reduzida a metade da do circuito sem o voltímetro. Se $R_V$ for muito maior do que $R$, a perturbação é pequena. A descarga continua a ser exponencial no modelo resistivo adotado, como apresentado na página 6, diapositivos 22 e 23, da sebenta.

**Atenção para o exame:** uma constante de tempo não é o tempo de descarga completa. Na convenção da sebenta, após aproximadamente cinco constantes de tempo a descarga é praticamente completa.

## 8. Resumo para o exame

| Questão | Resposta a recordar |
|---|---|
| Matéria? | «descarga de um condensador», «resistência interna», «voltímetro» → circuitos RC e associação de resistências. |
| Fórmulas? | Formulário, p. 1: $1/R_{eq}=\sum_i1/R_i$ (mesmos nós); $\tau=R_{eq}C$ (descarga RC). |
| Hipóteses? | (X) fonte desligada; (Y) voltímetro resistivo; (Z) componentes ideais e parâmetros constantes. (W) é apenas uma escolha gráfica. |
| Resposta? | $\tau=CRR_V/(R+R_V)$, em segundos quando os parâmetros estão no SI. |
| O que memorizar? | Voltímetro liga-se em paralelo; resistência de entrada idealmente infinita; em paralelo a resistência equivalente diminui; na constante de tempo usa-se a resistência vista pelo condensador. |

## 9. Ficheiros e pré-visualização

Fontes consultadas: `Formulário.pdf`, página 1; `Aula 4_5.pdf`, página 3 (diapositivos 10 e 12), página 6 (diapositivos 21–23) e página 7 (diapositivo 25). Todas as fórmulas físicas utilizadas nos cálculos provêm do formulário. As restantes expressões são deduções algébricas, comparações, limites ou verificações de unidades.

Extraia os ficheiros do ZIP para a mesma pasta. No VS Code, abra este Markdown e prima `Ctrl + Shift + V`. A imagem utiliza um caminho relativo. O JPEG é fornecido como alternativa de visualização. O nome dos ficheiros inclui `Circuitos` para distinguir este exercício do exercício 15 de eletromagnetismo.
