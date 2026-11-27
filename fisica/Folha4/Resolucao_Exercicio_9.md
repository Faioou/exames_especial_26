![alt text](image-19.png)
![alt text](image-18.png)

O desenho é ilustrativo, não está à escala angular. A normal é perpendicular à interface. O símbolo ⊙ indica uma direção perpendicular ao plano da folha; representa a orientação da polarização, não um campo constante. O campo elétrico oscila. As referências [1]–[3] pertencem à alínea a) e [4] à alínea b).

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «luz polarizada aleatoriamente» | Feixe inicial não polarizado numa direção fixa | Não aplicar diretamente Malus ao feixe inicial; distinguir o feixe refletido |
| «ângulo de incidência particular designado por ângulo de Brewster» | Incidência $\theta_B$ — a calcular simbolicamente [3] | Relacionar reflexão e refração |
| «índice de refração do vidro n2» | ✅ (1) $n_2$, índice do vidro, adimensional, sem valor numérico | Lei de Snell na passagem ar–vidro |
| «índice de refração do ar n1» | ✅ (2) $n_1$, índice do ar, adimensional; valor 1 no formulário, não no enunciado | Lei de Snell |
| «fazem um ângulo de 90°» | ✅ (3) separação angular entre os raios refletido e refratado: $90^\circ$ | Permite relacionar os ângulos com a normal |
| «mostre que o ângulo de Brewster» | Demonstração simbólica, não cálculo numérico | Isolar $\theta_B$ sem inventar $n_2$ |
| «a luz que é refletida está completamente polarizada» | Feixe refletido linearmente polarizado, perpendicular ao plano de incidência | Lei de Malus para o polarizador posterior |
| «a sua janela de transmissão fizesse um ângulo de 90° com o vetor campo elétrico» | ✅ (4) $\gamma=90^\circ$ entre eixo de transmissão e campo elétrico | Lei de Malus: projeção da polarização sobre o eixo |
| «qual a intensidade de luz transmitida?» | $I_T$ — a calcular [4], em W/m² | Determinar a intensidade à saída do polarizador, não à saída do vidro |

**Conceitos novos:** polarização linear significa que o campo elétrico oscila numa direção fixa transversal à propagação. O plano de incidência contém o raio incidente e a normal. O raio refletido no ângulo de Brewster tem polarização perpendicular a esse plano, segundo o enunciado. A normal não é a superfície. A intensidade incidente no polarizador é a do raio refletido, não a do feixe inicial.

### Confirmação nas sebentas

- `Aulas_8_9.pdf`, página PDF 6, diapositivo 24: feixe não polarizado e polarização linear.
- Página PDF 7, diapositivo 25: o filtro transmite a componente do campo elétrico paralela à sua direção de polarização.
- Página PDF 7, diapositivo 26: polarização por reflexão e ângulo de Brewster.
- Página PDF 7, diapositivo 27: Lei de Malus para luz polarizada.
- Página PDF 8, diapositivos 29–30: reflexão, refração e Lei de Snell.

A escolha das fórmulas decorre dos excertos do enunciado acima; a sebenta confirma os conceitos. A fórmula de Brewster é o resultado a demonstrar, não uma fórmula inicial importada.

## 2. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Interface plana e meios homogéneos, isotrópicos, dielétricos transparentes | Figura e referência a vidro e ar | Aplicar as leis de reflexão e refração da ótica geométrica |
| (Y) | Ângulos óticos medidos com a normal; raios no plano de incidência | Figura e convenção das aulas 8–9 | Relacionar os ângulos dos raios |
| (Z) | Polarizador linear ideal | Enunciado e modelo da Lei de Malus | Calcular extinção completa para eixos cruzados |

A perpendicularidade entre os raios e a polarização completa são dados do enunciado, não hipóteses. O índice do vidro e a intensidade incidente no filtro são indeterminados numericamente. Não é necessário adotar um índice típico do vidro nem a regra da metade para luz não polarizada.

## 3. Fórmulas originais, símbolos e unidades

### F1 — Lei da reflexão (Formulário.pdf, p. 2)

$$\theta_{incidente}=\theta_{refletido}$$

Justificação: «luz ... refletida», ✅ (3); hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\theta_{incidente}$ | Ângulo de incidência | rad |
| $\theta_{refletido}$ | Ângulo de reflexão | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\theta_{incidente}$ | rad | ° | $\theta_B$, incógnita [3] |
| $\theta_{refletido}$ | rad | ° | $\theta_R$, a calcular [1] simbolicamente |

### F2 — Lei de Snell (Formulário.pdf, p. 2)

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}$$

Justificação: ✅ (1), (2), (3), passagem do ar ao vidro; hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1$ | Índice do meio incidente (ar) | 1 (adimensional) |
| $n_2$ | Índice do meio refratado (vidro) | 1 |
| $\theta_{incidente}$ | Ângulo de incidência em Brewster | rad |
| $\theta_{refractado}$ | Ângulo de refração | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1$ | 1 | 1 | ✅ (2), simbólico; ar = 1 no formulário, p. 2 |
| $n_2$ | 1 | 1 | ✅ (1), simbólico |
| $\theta_{incidente}$ | rad | ° | $\theta_B$, a calcular [3] |
| $\theta_{refractado}$ | rad | ° | $\theta_r$, a calcular [2] |

### F3 — Lei de Malus (Formulário.pdf, p. 2)

$$I_{transmitido}=I_{incidente}\cos^2\theta$$

Justificação: ✅ (4) e feixe refletido totalmente polarizado; hipótese (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_{transmitido}$ | Intensidade após o filtro | W/m² |
| $I_{incidente}$ | Intensidade que chega ao filtro | W/m² |
| $\theta$ | Ângulo entre polarização e eixo de transmissão | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_{transmitido}$ | W/m² | W/m² | $I_T$, a calcular [4] |
| $I_{incidente}$ | W/m² | W/m² | $I_0$, não fornecido, mantém-se simbólico |
| $\theta$ | rad | ° | $\gamma=90^\circ$, ✅ (4) |

## 4. Tabelas por meio físico e conversões

### Ar — meio 1

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Índice | $n_1$ | ✅ (2), formulário p. 2 | Não necessita | 1; manter simbólico na demonstração |
| Incidência | $\theta_B$ | Pedido a) | Nenhuma | A calcular [3] |
| Reflexão | $\theta_R$ | Raio refletido | Nenhuma | A calcular [1] |

### Vidro — meio 2

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Índice | $n_2$ | ✅ (1) | Não necessita | Simbólico, sem número |
| Refração | $\theta_r$ | Figura | Nenhuma | A calcular [2] |

### Interface ar–vidro

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Separação dos raios | $\delta$ | ✅ (3), 90° | $90\times\pi/180$ | $\pi/2$ rad = 90° |
| Ângulo raso | — | Geometria | $180\times\pi/180$ | $\pi$ rad = 180° |

### Polarizador

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Ângulo entre eixos | $\gamma$ | ✅ (4), 90° | $90\times\pi/180$ | $\pi/2$ rad = 90° |
| Intensidade à entrada | $I_0$ | Não fornecida | Nenhuma | Simbólica |
| Intensidade à saída | $I_T$ | Pedido b) | Nenhuma | A calcular [4] |

Usamos graus por conveniência, coerentemente em todas as funções trigonométricas (modo DEG da calculadora). O radiano é a unidade SI de ângulo. Os índices são adimensionais.

## 5. Resolução da alínea a)

### 🟧 [1] Relacionar incidência e reflexão

**Objetivo:** determinar simbolicamente o ângulo refletido.

**Fórmula original:** Lei da reflexão, formulário p. 2 (F1).

$$\theta_{incidente}=\theta_{refletido}$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $\theta_{incidente}$ | ° | $\theta_B$, a calcular [3] |
| $\theta_{refletido}$ | ° | $\theta_R$, a calcular [1] |

**Substituição e cálculo:**

$$\theta_B=\theta_R$$

**Resultado [1]:** $\boxed{\theta_R=\theta_B}$ (em graus). O raio refletido faz com a normal o mesmo ângulo que o incidente, mas segue outra direção.

**Próximo passo:** usar a perpendicularidade dos raios refletido e refratado.

### 🟧 [2] Determinar a relação geométrica com o ângulo refratado

**Objetivo:** escrever o ângulo de refração em função de Brewster.

**Relação geométrica:** os ângulos consecutivos do lado direito da normal somam um ângulo raso; não é uma nova fórmula física.

$$\theta_R+\delta+\theta_r=180^\circ$$

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $\theta_R$ | ° | $\theta_B$ [1] |
| $\delta$ | ° | 90°, ✅ (3) |
| $\theta_r$ | ° | A calcular [2] |
| $\theta_B$ | ° | A calcular [3] |

**Substituição:**

$$\theta_B+90^\circ+\theta_r=180^\circ$$

**Cálculo:**

$$\theta_r=180^\circ-90^\circ-\theta_B$$

**Resultado [2]:**

$$\boxed{\theta_r=90^\circ-\theta_B}$$

Os ângulos de Brewster e de refração são complementares. Pela trigonometria, $\sin(90^\circ-\theta_B)=\cos\theta_B$.

**Próximo passo:** substituir [2] na Lei de Snell.

### 🟧 [3] Demonstrar a expressão do ângulo de Brewster

**Objetivo:** obter a relação solicitada sem a assumir previamente.

**Fórmula original:** Lei de Snell (F2), formulário p. 2.

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $n_1$ | 1 | ✅ (2), ar; manter simbólico |
| $n_2$ | 1 | ✅ (1), vidro; não fornecido numericamente |
| $\theta_{incidente}$ | ° | $\theta_B$, a calcular [3] |
| $\theta_{refractado}$ | ° | $90^\circ-\theta_B$, [2] |

**Substituição:**

$$n_1\sin\theta_B=n_2\sin(90^\circ-\theta_B)$$

**Cálculos:** pela identidade trigonométrica de ângulos complementares,

$$n_1\sin\theta_B=n_2\cos\theta_B$$

Dividindo ambos os membros por $n_1\cos\theta_B$ (positivo para os índices e ângulos físicos considerados):

$$\frac{n_1\sin\theta_B}{n_1\cos\theta_B}=\frac{n_2\cos\theta_B}{n_1\cos\theta_B}$$

Cancelando os fatores comuns:

$$\frac{\sin\theta_B}{\cos\theta_B}=\frac{n_2}{n_1}$$

Por definição trigonométrica da tangente:

$$\tan\theta_B=\frac{n_2}{n_1}$$

Aplicamos a função inversa da tangente (arctangente), não o inverso multiplicativo da tangente.

### Resposta da alínea a) — [3]

$$\boxed{\theta_B=\tan^{-1}\left(\frac{n_2}{n_1}\right)}$$

A expressão coincide exatamente com a que o professor pede para demonstrar. A razão é adimensional e o resultado é um ângulo. Para ar, $n_1=1$, mas sem $n_2$ não há resposta numérica determinada. Não se inventa um valor para o vidro.

**Próximo passo:** seguir o raio refletido, que agora está linearmente polarizado, até ao polarizador.

## 6. Resolução da alínea b)

### 🟧 [4] Calcular a intensidade transmitida pelo polarizador

**Objetivo:** calcular a intensidade à saída do filtro.

**Fórmula original:** Lei de Malus (F3), formulário p. 2.

$$I_{transmitido}=I_{incidente}\cos^2\theta$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $I_{transmitido}$ | W/m² | $I_T$, a calcular [4] |
| $I_{incidente}$ | W/m² | $I_0$, intensidade do raio refletido que chega ao filtro, não fornecida |
| $\theta$ | ° | $\gamma=90^\circ$, ✅ (4) |

**Substituição:**

$$I_T=I_0\cos^2(90^\circ)$$

**Cálculo:**

$$\cos(90^\circ)=0$$

$$I_T=I_0\times 0^2=I_0\times 0$$

O valor de $I_0$ não precisa de ser conhecido: qualquer intensidade incidente finita multiplicada por zero dá zero. Não estamos a afirmar que não existe raio refletido; afirmamos que o polarizador ideal bloqueia a sua polarização.

### Resposta da alínea b) — [4]

$$\boxed{I_T=0\;\mathrm{W/m^2}}$$

**Professor:** $I_T=0$. Coincide exatamente. O eixo de transmissão é perpendicular ao campo elétrico, pelo que nenhuma componente é transmitida no modelo ideal (Z).

## 7. Verificação e interpretação física

| Verificação | Conclusão |
|---|---|
| Lei da reflexão | Os ângulos incidente e refletido são iguais [1] |
| Geometria | Os raios refletido e refratado são perpendiculares porque $\theta_B+\theta_r=90^\circ$ |
| Lei de Snell | A expressão [3] resulta da substituição de [2] na lei |
| Dimensões | $n_2/n_1$ é adimensional; a arctangente devolve um ângulo |
| Intensidade | $0\leq I_T\leq I_0$, coerente com Malus |
| Modelo real | Um polarizador real pode deixar passar uma pequena fração de luz; o exercício usa o ideal |

Não confundir o ângulo de Brewster com o ângulo crítico: Brewster descreve polarização por reflexão; o ângulo crítico refere-se à reflexão interna total. Neste exercício há um raio refratado no vidro. A extinção da alínea b) ocorre no filtro, não na interface ar–vidro.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «ângulo de Brewster», «completamente polarizada», «janela de transmissão» |
| Fórmulas? | Reflexão e Snell para a); Malus para b); todas na página 2 do formulário |
| Hipóteses? | (X) interface e meios ideais; (Y) geometria e normais; (Z) polarizador ideal |
| Resposta a)? | $\theta_B=\arctan(n_2/n_1)$ |
| Resposta b)? | $I_T=0\;\mathrm{W/m^2}$ |
| O que memorizar? | Medir ângulos óticos com a normal; no ângulo de Brewster os raios refletido e refratado são perpendiculares; Malus usa o ângulo entre a polarização e o eixo do filtro |

## 9. Entrega e visualização

Manter `Esquema_Exercicio_9.png` e `Resolucao_Exercicio_9.md` na mesma pasta. No VS Code, abrir o Markdown e usar Ctrl + Shift + V. A imagem tem caminho relativo e as equações usam delimitadores Markdown/LaTeX.
