![alt text](image-46.png)
![alt text](image-45.png)

## 1. Leitura do esboço visual

Temos três lâmpadas, um controlador de tempo (temporizador) e um horário diário de funcionamento. O esquema funcional representa as lâmpadas em paralelo à saída da alimentação controlada pelo temporizador, apenas para ilustrar o funcionamento simultâneo. A cablagem e a tensão de alimentação não são fornecidas nem necessárias aos cálculos.

O que procuramos é o custo da energia elétrica consumida pelas três lâmpadas durante as férias. Os valores assinalados com 🟧 [1] a [5] serão determinados pela ordem indicada abaixo.

## 2. Fundamentação exclusivamente a partir do enunciado

### 2.1. Enunciado

> Se um casal que vai de férias durante 15 dias e pretender que 3 lâmpadas acendam sempre durante a sua ausência, entre às 18h e às 23h (com um controlador de tempo) qual o custo final? A potência indicada nas lâmpadas é de 100 W e o preço de 1 kWh de energia é de 0,0674 euros.
>
> R: 1,51 euros.

### 2.2. Identificação dos dados e escolha da matéria

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «durante 15 dias» | ✅ (1) Número de dias $D=15$ dias. | O período de iluminação diário repete-se 15 vezes; permite calcular o tempo acumulado. |
| «3 lâmpadas» | ✅ (2) Número de lâmpadas $N=3$. | É necessário somar a energia (ou a potência, se funcionarem simultaneamente) das três lâmpadas. |
| «entre às 18h e às 23h» | ✅ (3) Hora de início $t_i=18\,\mathrm{h}$; ✅ (4) hora de fim $t_f=23\,\mathrm{h}$. | A diferença entre as horas dá o tempo diário de funcionamento. Não se deve contar cada dia como 24 h de consumo. |
| «com um controlador de tempo» | O temporizador estabelece o horário. | Justifica calcular o consumo apenas durante o intervalo diário indicado, segundo as hipóteses abaixo. |
| «A potência indicada nas lâmpadas é de 100 W» | ✅ (5) Potência nominal de cada lâmpada $P_L=100\,\mathrm{W}$. | A energia consumida durante um intervalo é obtida pela definição de potência $P=\Delta E/\Delta t$, se a potência efetiva corresponder à nominal. |
| «o preço de 1 kWh de energia é de 0,0674 euros» | ✅ (6) Preço unitário $p=0{,}0674\,\mathrm{€/kWh}$. | É conveniente calcular a energia em kWh, para que a unidade se cancele no cálculo do custo. |
| «qual o custo final?» | 🟧 [5] Custo monetário $K$ — a calcular. | Multiplicar a energia consumida pela tarifa unitária. Esta é uma operação comercial, não uma nova fórmula física. |

### 2.3. Conceitos novos

- **Potência elétrica**: energia transferida por unidade de tempo. Uma lâmpada de 100 W, quando funciona à potência nominal, recebe 100 J de energia elétrica por segundo.
- **Energia elétrica consumida**: energia acumulada ao longo do funcionamento. Depende simultaneamente da potência e da duração.
- **kW** (quilowatt): unidade de potência. **kWh** (quilowatt-hora): unidade de energia, não de potência. O símbolo não significa kW por hora.
- **Tarifa de energia**: preço por unidade de energia consumida; não é o preço por hora de funcionamento.

**Fundamentação nas fontes do professor:** `Formulário.pdf`, página 1, apresenta $P=\Delta E/\Delta t$. A sebenta `Aula 4_5.pdf`, página 2 (diapositivo 8, «Efeito de Joule»), explica a potência como transferência/dissipação de energia por unidade de tempo e a equivalência $1\,\mathrm{W}=1\,\mathrm{J/s}$. Não é necessário utilizar a lei de Ohm, nem conhecer a tensão ou a corrente, porque a potência já é fornecida.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Cada lâmpada consome efetivamente a potência nominal de 100 W enquanto está ligada; o consumo quando desligada é nulo. | O enunciado fornece a potência indicada nas lâmpadas e não outras condições elétricas. | Aplicar a potência constante durante os intervalos de iluminação. |
| (Y) | As três lâmpadas funcionam simultaneamente em cada um dos 15 dias completos, no horário especificado, sem interrupções. | É o funcionamento pretendido pelo controlador de tempo. | Somar os tempos diários e as potências das lâmpadas. |
| (Z) | A tarifa fornecida é constante; não há custos adicionais a contabilizar. | Só é indicado um preço por kWh. | Determinar o custo variável da energia das lâmpadas. |
| (W) | Despreza-se o consumo do temporizador e dos restantes aparelhos. | Não são dadas as respetivas potências. | Isolar o custo das três lâmpadas. |

Não se conhecem a corrente, a tensão, o tipo de lâmpada, as perdas da instalação ou o consumo do temporizador. Não precisamos desses dados no modelo adotado. O resultado não representa a fatura total da habitação. Não se consulta uma tarifa atual: a tarifa a usar é exclusivamente a que o enunciado fornece.

## 4. Fórmulas do formulário, símbolos SI e unidades escolhidas

### 4.1. Fórmula física original — definição de potência

**Formulário.pdf, p. 1:**

$$P=\frac{\Delta E}{\Delta t}$$

Justificação: ✅ (5) fornece a potência nominal e ✅ (1), (3), (4) permitem obter o tempo. Aplicam-se (X) e (Y).

Isolando a energia, multiplicamos ambos os membros pelo intervalo de tempo:

$$\Delta E=P\,\Delta t$$

A fórmula original expressa a potência média no intervalo. Aqui, pela hipótese (X), essa potência é constante durante o funcionamento. Como existem períodos desligados, o tempo a aplicar é o tempo acumulado em que as lâmpadas estão ligadas, não os 15 dias completos.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $P$ | Potência elétrica média no intervalo | W = J/s |
| $\Delta E$ | Energia elétrica transferida para as lâmpadas (consumida da rede) | J |
| $\Delta t$ | Intervalo de funcionamento | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $P$ | W | kW | Potência total — a calcular [3] a partir de ✅ (2), (5) |
| $\Delta t$ | s | h | Tempo total ligado — a calcular [2] a partir de ✅ (1), (3), (4) |
| $\Delta E$ | J | kWh | Energia total — a calcular [4] |

**Conversões:** $1\,\mathrm{kW}=1000\,\mathrm{W}$; $1\,\mathrm{h}=3600\,\mathrm{s}$.

Por definição de potência e da unidade kWh:

$$1\,\mathrm{kWh}=1000\,\mathrm{W}\times3600\,\mathrm{s}=3{,}6\times10^6\,\mathrm{J}$$

Podemos trabalhar diretamente com kW e h para obter kWh. Não misturamos W com kWh sem a conversão correspondente.

### 4.2. Soma das potências — dedução, não fórmula física adicional

Pela definição do formulário, para cada lâmpada $j$ temos $\Delta E_j=P_j\Delta t$. As energias das três lâmpadas somam-se. Aplicando o mesmo intervalo de funcionamento (Y):

$$\Delta E_{\mathrm{tot}}=\sum_{j=1}^{N}\Delta E_j=\left(\sum_{j=1}^{N}P_j\right)\Delta t$$

Dividindo pelo intervalo não nulo, e usando a mesma definição de potência:

$$P_{\mathrm{tot}}=\sum_{j=1}^{N}P_j=NP_L$$

A última igualdade exige potências iguais, conforme ✅ (2), (5) e (X), (Y).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $P_{\mathrm{tot}}$ | Potência conjunta das lâmpadas | W |
| $P_j$ | Potência da lâmpada de índice $j$ | W |
| $P_L$ | Potência de cada lâmpada, sendo todas iguais | W |
| $N$, $j$ | Número de lâmpadas e índice | adimensional |
| $\Delta E_j$, $\Delta E_{\mathrm{tot}}$ | Energias individual e total | J |
| $\Delta t$ | Duração comum de funcionamento | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $P_{\mathrm{tot}}$ | W | W e kW | A calcular [3] |
| $P_j=P_L$ | W | W | 100, ✅ (5), (X) |
| $N$ | — | — | 3, ✅ (2) |
| $j$ | — | — | 1, 2, 3; índice de contagem |
| $\Delta E_j$ | J | kWh | Não é necessário calcular individualmente no método principal |
| $\Delta E_{\mathrm{tot}}$ | J | kWh | A calcular [4] |
| $\Delta t$ | s | h | A calcular [2]; cancela-se na dedução da potência total |

### 4.3. Relações aritméticas do tempo e do custo

Não são novas fórmulas de Física. São operações decorrentes do horário e da definição de preço unitário.

$$\Delta t_d=t_f-t_i,\qquad \Delta t=D\,\Delta t_d$$

Na segunda expressão, $D$ é o número de dias de funcionamento, isto é, o número de repetições do intervalo diário.

$$K=p\,\Delta E_{\mathrm{tot}}$$

| Símbolo | Significado | Unidade SI / unidade adequada |
|---|---|---|
| $t_i,t_f$ | Horas de início e fim no mesmo dia | s; utiliza-se h |
| $\Delta t_d$ | Duração diária de iluminação | s; utiliza-se h |
| $D$ | Número de repetições diárias | adimensional (contagem de dias) |
| $\Delta t$ | Tempo de funcionamento acumulado | s; utiliza-se h |
| $K$ | Custo monetário | € (não é grandeza física SI) |
| $p$ | Preço por unidade de energia | €/J; utiliza-se €/kWh |
| $\Delta E_{\mathrm{tot}}$ | Energia consumida pelas três lâmpadas | J; utiliza-se kWh |

| Símbolo | Unidade SI / adequada | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $t_i$ | s | h | 18, ✅ (3) |
| $t_f$ | s | h | 23, ✅ (4) |
| $\Delta t_d$ | s | h | A calcular [1] |
| $D$ | — | contagem de dias | 15, ✅ (1) |
| $\Delta t$ | s | h | A calcular [2] |
| $p$ | €/J | €/kWh | 0,0674, ✅ (6) |
| $\Delta E_{\mathrm{tot}}$ | J | kWh | A calcular [4] |
| $K$ | € | € | A calcular [5] |

## 5. Tabelas por objeto e organização dos dados

### 5.1. Lâmpada 1

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potência | $P_1$ | ✅ (5), (X) | Nenhuma | 100 W |
| Tempo ligado | $\Delta t$ | ✅ (1), (3), (4) | Calcular [1], [2] | A calcular |

### 5.2. Lâmpada 2

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potência | $P_2$ | ✅ (5), (X) | Nenhuma | 100 W |
| Tempo ligado | $\Delta t$ | ✅ (1), (3), (4) | Mesmo horário (Y) | A calcular [2] |

### 5.3. Lâmpada 3

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potência | $P_3$ | ✅ (5), (X) | Nenhuma | 100 W |
| Tempo ligado | $\Delta t$ | ✅ (1), (3), (4) | Mesmo horário (Y) | A calcular [2] |

### 5.4. Temporizador e período de férias

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Número de dias | $D$ | ✅ (1) | Contagem de repetições | 15 dias |
| Hora inicial | $t_i$ | ✅ (3) | Nenhuma | 18 h |
| Hora final | $t_f$ | ✅ (4) | Nenhuma | 23 h |
| Duração diária | $\Delta t_d$ | [1] | Subtrair horas | A calcular |
| Duração acumulada | $\Delta t$ | [2] | Multiplicar pelo número de dias | A calcular |

### 5.5. Conjunto das três lâmpadas e custo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Número de lâmpadas | $N$ | ✅ (2) | Nenhuma | 3 |
| Potência total | $P_{\mathrm{tot}}$ | [3] | Somar potências e converter W para kW | A calcular |
| Energia total | $\Delta E_{\mathrm{tot}}$ | [4] | Aplicar a definição de potência | A calcular |
| Tarifa | $p$ | ✅ (6) | Nenhuma | 0,0674 €/kWh |
| Custo final | $K$ | [5] | Multiplicar energia por tarifa | A calcular |

## 6. Resolução completa — ordem de cálculo [1] a [5]

### 🟧 [1] Calcular o tempo diário de funcionamento

**Objetivo:** descobrir quantas horas as lâmpadas estão ligadas em cada dia.

**Relação aritmética original:** diferença entre a hora final e a inicial, no mesmo dia (Y).

$$\Delta t_d=t_f-t_i$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\Delta t_d$ | A calcular, h | [1] |
| $t_f$ | 23 h | ✅ (4) |
| $t_i$ | 18 h | ✅ (3) |

**Substituição e cálculo:**

$$\Delta t_d=23\,\mathrm{h}-18\,\mathrm{h}=5\,\mathrm{h}$$

**Resultado [1]:** $\boxed{\Delta t_d=5\,\mathrm{h}}$ por dia.

Próximo passo: repetir este intervalo ao longo dos 15 dias.

### 🟧 [2] Calcular o tempo total de funcionamento

**Objetivo:** determinar o número total de horas durante as quais cada lâmpada funciona.

**Relação aritmética:** soma de $D$ intervalos diários iguais, hipótese (Y).

$$\Delta t=D\,\Delta t_d$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\Delta t$ | A calcular, h | [2] |
| $D$ | 15 repetições diárias | ✅ (1) |
| $\Delta t_d$ | 5 h | [1] |

**Substituição e cálculo:**

$$\Delta t=15\times5\,\mathrm{h}=75\,\mathrm{h}$$

Conversão para SI (para verificação posterior):

$$75\,\mathrm{h}\times\frac{3600\,\mathrm{s}}{1\,\mathrm{h}}=270000\,\mathrm{s}$$

**Resultado [2]:** $\boxed{\Delta t=75\,\mathrm{h}=270000\,\mathrm{s}}$.

Não multiplicamos este tempo por 3 no método da potência total: as lâmpadas funcionam simultaneamente. Isso duplicaria a contagem quando somássemos as potências.

Próximo passo: calcular a potência das três lâmpadas em conjunto.

### 🟧 [3] Determinar a potência total

**Objetivo:** somar as potências das três lâmpadas e expressar o resultado em kW.

**Fórmula original — Formulário.pdf, p. 1:**

$$P=\frac{\Delta E}{\Delta t}$$

Da soma das energias e do intervalo comum, como demonstrado em 4.2, decorre (X), (Y):

$$P_{\mathrm{tot}}=P_1+P_2+P_3=NP_L$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $P_{\mathrm{tot}}$ | A calcular, W | [3] |
| $P_1,P_2,P_3,P_L$ | 100 W cada | ✅ (5), (X) |
| $N$ | 3 | ✅ (2) |
| $\Delta E$, $\Delta t$ | Energia a calcular [4]; tempo comum [2] | Relação original; o tempo cancela-se na dedução |

**Substituição e cálculo:**

$$P_{\mathrm{tot}}=3\times100\,\mathrm{W}=300\,\mathrm{W}$$

Como a tarifa é dada em €/kWh, convém converter W em kW:

$$300\,\mathrm{W}\times\frac{1\,\mathrm{kW}}{1000\,\mathrm{W}}=0{,}300\,\mathrm{kW}$$

**Resultado [3]:** $\boxed{P_{\mathrm{tot}}=300\,\mathrm{W}=0{,}300\,\mathrm{kW}}$.

Próximo passo: calcular a energia consumida durante as 75 h de funcionamento.

### 🟧 [4] Determinar a energia total consumida

**Objetivo:** obter a energia em kWh, a unidade utilizada na tarifa.

**Fórmula original — Formulário.pdf, p. 1:**

$$P=\frac{\Delta E}{\Delta t}$$

Isolando a incógnita, (X), (Y):

$$\Delta E_{\mathrm{tot}}=P_{\mathrm{tot}}\Delta t$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\Delta E_{\mathrm{tot}}$ | A calcular, kWh | [4] |
| $P_{\mathrm{tot}}$ | 0,300 kW | [3] |
| $\Delta t$ | 75 h | [2] |

**Substituição e cálculo:**

$$\Delta E_{\mathrm{tot}}=0{,}300\,\mathrm{kW}\times75\,\mathrm{h}$$

$$\Delta E_{\mathrm{tot}}=22{,}5\,\mathrm{kWh}$$

**Resultado [4]:** $\boxed{\Delta E_{\mathrm{tot}}=22{,}5\,\mathrm{kWh}}$.

A potência não é 22,5 kW. O resultado é energia, porque multiplicámos potência por tempo.

Próximo passo: aplicar o preço de cada kWh.

### 🟧 [5] Determinar o custo final

**Objetivo:** calcular quanto custa a energia consumida pelas três lâmpadas.

**Relação comercial:** preço por unidade de energia multiplicado pelo número de unidades consumidas (Z), (W).

$$K=p\,\Delta E_{\mathrm{tot}}$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $K$ | A calcular, € | [5] |
| $p$ | 0,0674 €/kWh | ✅ (6) |
| $\Delta E_{\mathrm{tot}}$ | 22,5 kWh | [4] |

**Substituição e cálculo:**

$$K=0{,}0674\,\frac{\mathrm{€}}{\mathrm{kWh}}\times22{,}5\,\mathrm{kWh}$$

Os kWh cancelam-se. O valor monetário não arredondado é:

$$K=1{,}5165\,\mathrm{€}$$

Arredondando apenas no final, aos cêntimos, a terceira casa decimal é 6, pelo que a segunda casa aumenta uma unidade.

### Resposta final do exercício

$$\boxed{K\approx1{,}52\,\mathrm{€}}$$

**Comparação com o professor:** a resposta impressa indica 1,51 €. Com os dados fornecidos, o produto exato é 1,5165 €. O valor 1,51 € corresponde ao truncamento a duas casas decimais, não ao arredondamento usual. Não é possível saber se foi esse o procedimento usado pelo professor. A diferença é de um cêntimo entre os resultados apresentados; não se deve alterar qualquer dado para forçar a coincidência.

## 7. Verificação e interpretação física

### 7.1. Verificação independente através do SI

Repetimos a definição de potência (Formulário.pdf, p. 1), usando W e s em vez de kW e h:

$$\Delta E=P\Delta t$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\Delta E$ | A confirmar, J | [4] |
| $P$ | 300 W | [3] |
| $\Delta t$ | 270000 s | [2] |

$$\Delta E=300\,\frac{\mathrm{J}}{\mathrm{s}}\times270000\,\mathrm{s}=81000000\,\mathrm{J}$$

$$\Delta E=8{,}1\times10^7\,\mathrm{J}\times\frac{1\,\mathrm{kWh}}{3{,}6\times10^6\,\mathrm{J}}=22{,}5\,\mathrm{kWh}$$

Confirma [4]. Alternativamente, uma lâmpada consome $0{,}100\,\mathrm{kW}\times75\,\mathrm{h}=7{,}5\,\mathrm{kWh}$. As três consomem $3\times7{,}5=22{,}5\,\mathrm{kWh}$, o mesmo resultado.

### 7.2. Coerência das unidades e do modelo

| Grandeza | Verificação | Conclusão |
|---|---|---|
| Tempo | 5 h por dia × 15 dias | 75 h, inferior às 360 h do período completo |
| Potência | 3 × 100 W | 300 W enquanto ligadas |
| Energia | kW × h = kWh | 22,5 kWh |
| Custo | €/kWh × kWh = € | 1,5165 € antes do arredondamento |

O consumo é positivo e aumenta proporcionalmente à potência, ao número de lâmpadas e ao tempo ligado. A energia elétrica recebida é transformada em luz e calor; o preço incide sobre a energia elétrica total consumida, e não apenas sobre a energia luminosa útil.

## 8. Resumo para o exame

| Pergunta | O que identificar |
|---|---|
| Matéria? | Potência e energia elétrica: «100 W», «15 dias», «18h ... 23h», «preço de 1 kWh». |
| Fórmula? | $P=\Delta E/\Delta t$, Formulário.pdf, p. 1; isolar $\Delta E$. |
| Hipóteses? | Potência nominal efetiva, horário diário completo, tarifa fixa, restantes consumos desprezáveis. |
| Resposta? | [5] 1,5165 €; aos cêntimos, **1,52 €**. |
| O que memorizar? | W e kW medem potência; J e kWh medem energia; converter W em kW, calcular apenas horas ligadas, multiplicar pela tarifa e arredondar no fim. |

**Sequência de exame:** tempo diário → tempo acumulado → potência total → energia em kWh → custo em euros.

## 9. Visualização no VS Code

Extrair o ZIP mantendo o Markdown e as imagens na mesma pasta. Abrir este ficheiro e pressionar `Ctrl + Shift + V`. As expressões matemáticas utilizam os delimitadores Markdown/LaTeX `$...$` e `$$...$$`. O PNG é a imagem principal; o JPEG é uma alternativa de abertura.

**Fontes consultadas:** `Formulário.pdf`, p. 1; `Aula 4_5.pdf`, p. 2, diapositivo 8. As operações de contagem, conversão e cálculo do preço são aritméticas, não fórmulas físicas externas.
