# Exercício 9 — Eletrostática: descarga elétrica no ar

![Esboço visual](Esquema_Exercicio_09_Eletrostatica.png)

## 1. Fundamentação a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Quando o campo elétrico existente no ar é superior a $3,0\times10^6$ V m⁻¹, pode torná-lo condutor» | ✅ (1) Limiar de rutura dielétrica: $E_{\rm lim}=3,0\times10^6\ \mathrm{V/m}$ | A descarga observada permite estimar o módulo do campo imediatamente antes da descarga pelo limiar, sob hipótese (X). |
| «o seu corpo ganha uma determinada quantidade de carga» | Eletrização do corpo; carga total e sinal não fornecidos. | Justifica procurar uma densidade superficial de carga, e não calcular a carga total do corpo. |
| «à distância de 0,50 cm deste sente uma descarga elétrica» | ✅ (2) Separação $d=0,50\ \mathrm{cm}$ | A distância perpendicular entre as superfícies permite relacionar campo uniforme e diferença de potencial. |
| «Considere o campo elétrico entre a extremidade do seu dedo e o botão como o campo elétrico entre dois planos infinitos» | Modelo geométrico explicitamente imposto; dois planos paralelos idealizados. | Usar o campo de um plano infinito e a sobreposição de ambos; no modelo de condensador com cargas opostas iguais, os campos somam-se no espaço interior. |
| «Da diferença de potencial que deveria existir entre o seu dedo e o botão do elevador» | 🟧 [2] $\lvert\Delta V\rvert$, a calcular. | Usar a expressão do formulário que relaciona campo uniforme, tensão e distância. |
| «Da carga por unidade de área que existia na ponta do dedo» | 🟧 [3] $\lvert\sigma_{\rm dedo}\rvert$, a calcular. | Usar a expressão do campo de um plano infinito, deduzindo a relação para dois planos. |

**Conceitos novos:** o ar normalmente comporta-se como um isolador. Quando o campo é suficientemente intenso, pode ocorrer ionização e tornar-se temporariamente condutor. A descarga eletrostática é uma transferência de carga através do ar. O exercício pede estimativas no instante anterior à descarga, não a corrente da descarga nem a energia libertada.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | A descarga inicia-se aproximadamente no limiar: $E\approx E_{\rm lim}$. | É o único valor de campo fornecido e o enunciado pede uma estimativa. | Obter valores numéricos em a) e b). Se o campo exceder o limiar, os valores são limites inferiores no mesmo modelo. |
| (Y) | As superfícies são paralelas, com distribuição uniforme, e desprezam-se os efeitos de borda. | O enunciado impõe o modelo de dois planos infinitos. | Aplicar as fórmulas do campo de um plano infinito e do campo uniforme. |
| (Z) | Antes da descarga, a permissividade do ar é aproximada pela do vácuo: $\varepsilon_{\rm ar}\approx\varepsilon_0$. | É a aproximação usada para o modelo eletrostático elementar no ar. | Usar a constante do formulário. |
| (T) | As faces do dedo e do botão voltadas para o intervalo de ar têm densidades de carga de igual módulo e sinais opostos; outros campos são desprezados. | É o modelo habitual de condensador de placas paralelas, ilustrado nas aulas 4 e 5. Não é afirmado explicitamente no enunciado. | Determinar a densidade individual do dedo a partir do campo total, na alínea b). |
| (U) | Para ilustrar, escolhe-se o dedo positivo e o botão negativo. | A polaridade real não é fornecida; a escolha não afeta os módulos procurados. | Desenhar o sentido do campo e explicar o sinal da diferença de potencial. |

**Limitações:** sem (T), o campo total não basta, no modelo de duas folhas com cargas independentes, para determinar a densidade de cada uma. Sem (U), o sinal da tensão e da carga não é conhecido. A hipótese (U) é apenas gráfica, não uma condição necessária aos cálculos dos módulos. A forma curva do dedo e a geometria do botão real, a humidade e outras condições do ar podem alterar o campo e o limiar de descarga. Não se conhece a área carregada nem a carga total.

### Confirmação nas fontes do projeto

- `Formulário.pdf`, p. 1, primeira linha: relação entre o campo uniforme e a diferença de potencial; campo de um plano infinito; definição de densidade superficial. P. 2, constantes físicas: $\varepsilon_0=8,85\times10^{-12}\ \mathrm{C^2/(N\,m^2)}$.
- `2_3_aulas_cargas_campos_potencial.pdf`, p. 13, diapositivo 26: campo elétrico de um plano infinito uniformemente carregado, deduzido pela lei de Gauss. P. 14, diapositivo 28: potencial elétrico e diferença de potencial.
- `Aula 4_5.pdf`, p. 4, diapositivos 15 e 16: modelo de placas paralelas, campo uniforme interior, relação entre densidade superficial e campo e entre tensão e separação das placas. A relação para dois planos será deduzida a partir da fórmula de um único plano do formulário.

## 3. Fórmulas do formulário, símbolos e unidades SI

### 3.1. Campo elétrico uniforme e diferença de potencial

**Expressão original — Formulário.pdf, p. 1:**

$$
|\vec E|=\frac{\Delta V}{d}
$$

A expressão usa uma diferença de potencial positiva (módulo da queda de potencial). Para evitar confusão com a variação assinada $V_f-V_i$, nesta resolução escrevemos $\vert \Delta V\vert $.

**Justificação:** ✅ (1) campo no ar e ✅ (2) separação entre as superfícies; modelo de planos infinitos imposto pelo enunciado. Hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vert \vec E\vert $ | Intensidade do campo elétrico | V/m ou N/C |
| $\Delta V$ | Diferença de potencial em módulo na expressão original | V |
| $d$ | Separação perpendicular dos planos | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vert \vec E\vert $ | V/m | V/m | $3,0\times10^6$, ✅ (1), (X) |
| $d$ | m | m | a calcular 🟧 [1], a partir de ✅ (2) |
| $\vert \Delta V\vert $ | V | V e kV | a calcular 🟧 [2] |

### 3.2. Campo elétrico de um único plano infinito

**Expressão original — Formulário.pdf, p. 1:**

$$
|\vec E|=\frac{\sigma}{2\varepsilon_0}
$$

Quando a densidade é negativa, escreve-se o seu módulo no numerador para calcular uma intensidade; o sentido do vetor é determinado separadamente. O campo afasta-se de um plano positivo e aponta para um plano negativo.

**Justificação:** modelo explícito de planos infinitos e ✅ (1). Hipóteses (X), (Y), (Z), (T) para obter a densidade individual.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vert \vec E\vert $ | Intensidade do campo criado por um plano isolado | V/m ou N/C |
| $\sigma$ | Densidade superficial de carga | C/m² |
| $\varepsilon_0$ | Permissividade elétrica do vácuo | F/m ou C²/(N·m²) |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vert \vec E_{\rm dedo}\vert $ | V/m | V/m | a determinar simbolicamente na dedução de [3] |
| $\vert \vec E_{\rm botão}\vert $ | V/m | V/m | a determinar simbolicamente na dedução de [3] |
| $\vert \vec E_{\rm total}\vert $ | V/m | V/m | $3,0\times10^6$, ✅ (1), (X) |
| $\sigma$ | C/m² | C/m² e µC/m² | a calcular 🟧 [3] |
| $\varepsilon_0$ | F/m | C²/(N·m²) | $8,85\times10^{-12}$, formulário p. 2, (Z) |

### 3.3. Definição de densidade superficial

**Expressão original — Formulário.pdf, p. 1:**

$$
\sigma=\frac{q}{A}
$$

**Justificação:** «carga por unidade de área» é precisamente esta grandeza. Não é necessário aplicar numericamente esta expressão, porque $q$ e $A$ não são fornecidos. A densidade será obtida através do campo em [3]. Hipótese (Y) para tratar a densidade local como uniforme.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\sigma$ | Carga por unidade de área | C/m² |
| $q$ | Carga elétrica da superfície considerada | C |
| $A$ | Área da superfície considerada | m² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\sigma$ | C/m² | C/m² e µC/m² | a calcular [3] através do campo |
| $q$ | C | C | indeterminado, não fornecido |
| $A$ | m² | m² | indeterminada, não fornecida |

## 4. Tabelas por objeto e região — preparação dos dados

### 4.1. Dedo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Densidade superficial | $\sigma_{\rm dedo}$ | pedida em b) | deduzir a partir de [3] | a calcular |
| Carga total | $q$ | não fornecida | não é necessária | indeterminada |
| Área | $A$ | não fornecida | não é necessária | indeterminada |

### 4.2. Botão metálico

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Densidade superficial da face voltada para o dedo | $\sigma_{\rm botão}$ | (T) | $\sigma_{\rm botão}=-\sigma_{\rm dedo}$ | a determinar com [3] |
| Potencial | $V_{\rm botão}$ | não fornecido | não se escolhe arbitrariamente um valor absoluto | indeterminado |

### 4.3. Intervalo de ar e conjunto de planos

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Campo limiar | $E_{\rm lim}$ | ✅ (1) | já em SI | $3,0\times10^6\ \mathrm{V/m}$ |
| Distância | $d$ | ✅ (2) $0,50\ \mathrm{cm}$ | multiplicar por $10^{-2}$, [1] | a calcular |
| Permissividade | $\varepsilon_0$ | formulário p. 2, (Z) | já em SI | $8,85\times10^{-12}\ \mathrm{C^2/(N\,m^2)}$ |
| Diferença de potencial | $\vert \Delta V\vert $ | alínea a) | calcular em [2] | a calcular |

## 5. Resolução — alínea a)

### 🟧 [1] Converter a distância para metros

**Objetivo:** obter a separação perpendicular em SI para aplicar a fórmula do campo uniforme.

**Relação de conversão (não é uma fórmula física):** $1\ \mathrm{cm}=10^{-2}\ \mathrm m$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $d_{\rm cm}$ | m | cm | $0,50$, ✅ (2) |
| fator de conversão | m/cm | m/cm | $10^{-2}$, prefixo centi |
| $d$ | m | m | a calcular [1] |

**Substituição e cálculo:**

$$
d=0,50\ \mathrm{cm}\times\frac{10^{-2}\ \mathrm m}{1\ \mathrm{cm}}
=0,0050\ \mathrm m
$$

**Resultado [1]:** $\boxed{d=5,0\times10^{-3}\ \mathrm m}$.

A distância é positiva, não uma coordenada assinada. Utilizamo-la no passo seguinte.

### 🟧 [2] Diferença de potencial entre o dedo e o botão

**Objetivo:** determinar a tensão necessária para atingir aproximadamente o limiar de descarga.

**Fórmula original — formulário p. 1:**

$$
|\vec E|=\frac{\Delta V}{d}
$$

Pelos dados ✅ (1), ✅ (2) e hipóteses (X), (Y), isolamos a diferença de potencial em módulo, multiplicando ambos os membros por $d$:

$$
|\Delta V|=|\vec E|d
$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vert \vec E\vert $ | V/m | V/m | $3,0\times10^6$, ✅ (1), (X) |
| $d$ | m | m | $5,0\times10^{-3}$, [1] |
| $\vert \Delta V\vert $ | V | V e kV | a calcular [2] |

**Substituição:**

$$
|\Delta V|=(3,0\times10^6\ \mathrm{V/m})(5,0\times10^{-3}\ \mathrm m)
$$

**Cálculo:**

$$
|\Delta V|=15,0\times10^{6-3}\ \mathrm V
=1,5\times10^4\ \mathrm V
$$

Como $1\ \mathrm{kV}=10^3\ \mathrm V$:

$$
|\Delta V|=15000\ \mathrm V\times\frac{1\ \mathrm{kV}}{1000\ \mathrm V}=15\ \mathrm{kV}
$$

**Resposta da alínea a) — [2]:** $\boxed{\vert \Delta V\vert \approx15\ \mathrm{kV}}$.

Coincide com o professor. Na polaridade ilustrativa (U), $V_{\rm dedo}-V_{\rm botão}\approx+15\ \mathrm{kV}$; se o dedo for negativo, o sinal inverte-se. O módulo é o mesmo. A tensão é elevada, mas só por si não permite calcular a energia ou a corrente do choque.

## 6. Resolução — alínea b)

### 🟧 [3] Densidade superficial de carga na ponta do dedo

**Objetivo:** determinar a carga por unidade de área, sem confundir o campo de uma única folha de carga com o campo entre duas placas.

**Fórmula original — formulário p. 1:**

$$
|\vec E|=\frac{\sigma}{2\varepsilon_0}
$$

**Justificação:** dois planos infinitos (enunciado), ✅ (1) e hipóteses (X), (Y), (Z), (T).

**Dedução para dois planos:** adotando a polaridade ilustrativa (U), o campo devido ao dedo positivo aponta para o botão; o campo devido ao botão negativo também aponta para o botão. Por sobreposição, somam-se as intensidades porque os dois vetores são paralelos e têm o mesmo sentido na região interior. Se a polaridade for inversa, ambos os sentidos invertem-se, mantendo os módulos.

$$
E_{\rm dedo}=\frac{|\sigma_{\rm dedo}|}{2\varepsilon_0},\qquad
E_{\rm botão}=\frac{|\sigma_{\rm botão}|}{2\varepsilon_0}
$$

Pela hipótese (T), ambos os módulos são iguais a $\vert \sigma\vert $. Assim,

$$
\begin{aligned}
E_{\rm total}&=E_{\rm dedo}+E_{\rm botão}\\
&=\frac{|\sigma|}{2\varepsilon_0}+\frac{|\sigma|}{2\varepsilon_0}\\
&=\frac{2|\sigma|}{2\varepsilon_0}\\
&=\frac{|\sigma|}{\varepsilon_0}
\end{aligned}
$$

O fator 2 cancela. Esta relação coincide com a apresentada no diapositivo 15 das aulas 4 e 5, mas foi aqui **deduzida da fórmula do formulário**, não introduzida como uma fórmula nova independente.

Isolando a incógnita:

$$
|\sigma_{\rm dedo}|=\varepsilon_0 E_{\rm total}
$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{\rm dedo}$ | V/m | V/m | expressão simbólica $\vert \sigma\vert /(2\varepsilon_0)$, dedução acima |
| $E_{\rm botão}$ | V/m | V/m | mesma expressão, (T) |
| $E_{\rm total}$ | V/m | V/m | $3,0\times10^6$, ✅ (1), (X) |
| $\varepsilon_0$ | F/m | C²/(N·m²) | $8,85\times10^{-12}$, formulário p. 2, (Z) |
| $\vert \sigma_{\rm dedo}\vert $ | C/m² | C/m² e µC/m² | a calcular [3] |

**Substituição:** usando $1\ \mathrm{V/m}=1\ \mathrm{N/C}$,

$$
|\sigma_{\rm dedo}|=\left(8,85\times10^{-12}\ \frac{\mathrm{C^2}}{\mathrm{N\,m^2}}\right)
\left(3,0\times10^6\ \frac{\mathrm N}{\mathrm C}\right)
$$

**Cálculo:**

$$
|\sigma_{\rm dedo}|=26,55\times10^{-6}\ \mathrm{C/m^2}
=2,655\times10^{-5}\ \mathrm{C/m^2}
$$

Como $1\ \mathrm{\mu C}=10^{-6}\ \mathrm C$:

$$
|\sigma_{\rm dedo}|=26,55\ \mathrm{\mu C/m^2}\approx27\ \mathrm{\mu C/m^2}
$$

**Resposta da alínea b) — [3]:** $\boxed{\vert \sigma_{\rm dedo}\vert \approx27\ \mathrm{\mu C/m^2}}$.

Coincide com o professor (dois algarismos significativos). A densidade poderá ser positiva ou negativa, porque o enunciado não indica o sinal da carga adquirida pelo corpo. O valor é condicionado ao modelo (T).

## 7. Verificação e interpretação

### 7.1. Unidades

- Tensão: $(\mathrm{V/m})\mathrm m=\mathrm V$.
- Densidade: $[\mathrm{C^2/(N\,m^2)}][\mathrm{N/C}]=\mathrm{C/m^2}$.
- O prefixo micro significa $10^{-6}$; o prefixo quilo significa $10^3$.

### 7.2. Verificação por substituição nas expressões originais

Usando os valores antes do arredondamento final:

$$
\frac{15000\ \mathrm V}{0,0050\ \mathrm m}=3,0\times10^6\ \mathrm{V/m}
$$

$$
\frac{2,655\times10^{-5}}{2(8,85\times10^{-12})}=1,5\times10^6\ \mathrm{V/m}
$$

Cada plano contribui com metade do campo total; a soma é $3,0\times10^6\ \mathrm{V/m}$, como exigido pelo enunciado.

### 7.3. E se as densidades das duas folhas não forem iguais?

Com o eixo $x$ orientado do dedo para o botão, a fórmula do plano e a sobreposição dão, para densidades assinadas independentes,

$$
E_x=\frac{\sigma_{\rm dedo}-\sigma_{\rm botão}}{2\varepsilon_0}.
$$

O campo conhecido fixa apenas o módulo da diferença das densidades, não os dois valores separadamente. No modelo de condensador adotado na sebenta, (T) permite obter a resposta individual. Usar apenas o campo de uma folha e atribuir todo o campo ao dedo daria um valor duas vezes maior; isso corresponderia a outro modelo físico, não ao modelo de placas opostas adotado.

### 7.4. Limiar e realidade física

A igualdade ao limiar é uma estimativa de início de descarga. Se o campo for estritamente superior a $3,0\times10^6\ \mathrm{V/m}$, no mesmo modelo o módulo da tensão será superior a $15\ \mathrm{kV}$ e a densidade superior a $26,55\ \mathrm{\mu C/m^2}$ antes de arredondar. Não se determina a energia da descarga sem informação adicional.

## 8. Resumo para o exame

| Pergunta | O que recordar |
|---|---|
| Matéria? | «campo elétrico», «dois planos infinitos», «diferença de potencial», «carga por unidade de área»: eletrostática e modelo de placas paralelas. |
| Fórmulas? | Campo uniforme e campo de um plano infinito, formulário p. 1. Para dois planos de cargas opostas iguais, somar os campos e deduzir $E=\vert \sigma\vert /\varepsilon_0$. |
| Hipóteses? | (X) limiar de descarga, (Y) planos infinitos uniformes, (Z) ar aproximado por vácuo, (T) densidades opostas iguais. (U) polaridade apenas ilustrativa. |
| Resposta a) | $\vert \Delta V\vert \approx15\ \mathrm{kV}$. |
| Resposta b) | $\vert \sigma_{\rm dedo}\vert \approx27\ \mathrm{\mu C/m^2}$, condicionado a (T). |
| O que memorizar? | Converter cm em m; distinguir módulo e sinal; distinguir um plano isolado de dois planos; não inventar o sinal da carga. |

**Para visualizar no VS Code:** extraia o ZIP para uma pasta, mantenha o PNG junto deste ficheiro e abra a pré-visualização com `Ctrl + Shift + V`. O JPEG é uma alternativa de visualização.
