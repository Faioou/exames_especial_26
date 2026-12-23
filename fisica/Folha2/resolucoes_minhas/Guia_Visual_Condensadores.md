# Guia visual — Condensadores: reconhecer enunciados e escolher fórmulas

**Objetivo:** 29 exemplos de treino, com um esboço individual, enunciado, fórmula, substituição e resultado. Os exemplos 01–22 correspondem às fórmulas solicitadas; 23–29 tratam perguntas típicas de exame. Os valores dos exemplos são escolhidos para facilitar o treino, salvo os exemplos inversos baseados nas medições do exercício 19 e os do exercício 14 indicados no texto.

## Hipóteses e fontes

- Circuitos RC ideais, resistências óhmicas, capacidade constante, comutação ideal; carga a partir de um condensador descarregado para as expressões crescentes e descarga através de resistências sem fonte a impor uma tensão final diferente de zero.
- Formulário.pdf, p. 1: $V=Q/C$, $E=\frac{1}{2} QV$, associações de resistências e capacidades, $V=RI$, $\sum_iV_i=0$, $\sum_iI_i=0$, $\tau=R_{eq}C$, fórmulas exponenciais de Q, V e i.
- Aula 4/5, PDF p. 4–5: condensadores e associação; p. 5, slides 19–20: carga RC; p. 6, slides 21–23: constante de tempo, carga e descarga praticamente completas a 5τ (a menos de 1%). Slide 24: energia armazenada.

## 1. Rede capacitiva: carga e energia

$\boxed{Q_{\mathrm{conjunto}}=C_{eq,\mathrm{conjunto}}V_{\mathrm{conjunto}}}$ e $\boxed{E_{\mathrm{conjunto}}=\frac{1}{2} Q_{\mathrm{conjunto}}V_{\mathrm{conjunto}}}$ são deduzidas/usadas a partir de $V=Q/C$ e $E=\frac{1}{2}QV$ (Formulário p. 1).

A rede de referência tem $C_1=4\,\mu F, C_2=12\,\mu F, C_3=6\,\mu F$ e $V_{AB}=12\,V$. O nó M é inicialmente neutro. C₁ e C₂ estão em série: $1/C_{12}=1/C_1+1/C_2$, logo $C_{12}=3\,\mu F$. C₃ está em paralelo com o conjunto C₁₂: $C_{eq}=3+6=9\,\mu F$. A carga das placas em série em módulo é $Q_1=Q_2=Q_{12}=36\,\mu C$; daí $V_{AM}=9\,V$, $V_{MB}=3\,V$. $Q_{eq}$ é a carga terminal fornecida à rede; não é a soma dos módulos das cargas de todos os condensadores em série.

| Grandeza | Símbolo | Unidade SI |
|---|---|---|
| Carga terminal | $Q$ | C |
| Capacidade | $C$ | F |
| Tensão entre terminais | $V_{XY}=V_X-V_Y$ | V |
| Energia armazenada | $E$ | J |
| Resistência | $R$ | Ω |
| Constante de tempo, tempo | $\tau,t$ | s |
| Corrente | $i,I_0$ | A |

Conversões: $1\,\mu F=10^{-6}\,F$; $1\,\mu C=10^{-6}\,C$; $1\,\mu J=10^{-6}\,J$; $1\,mA=10^{-3}\,A$; $1\,k\Omega=1000\,\Omega$.

### 01 — Carga elétrica — C₁

![Esboço visual 01](esbocos/01_Esboco.png)

**Enunciado de treino:** Calcule a carga terminal de C₁ sabendo que a capacidade considerada é 4 μF e a tensão VAM = 9 V.

$$Q_1=C_1\cdot V_{AM}$$

**Substituição:** $4\,\mu F\times9\,V$.

**Resposta:** 36 μC.

**Quando escolher:** Use os terminais A e M, não a tensão total AB.

### 02 — Carga elétrica — C₂

![Esboço visual 02](esbocos/02_Esboco.png)

**Enunciado de treino:** Calcule a carga terminal de C₂ sabendo que a capacidade considerada é 12 μF e a tensão VMB = 3 V.

$$Q_2=C_2\cdot V_{MB}$$

**Substituição:** $12\,\mu F\times3\,V$.

**Resposta:** 36 μC.

**Quando escolher:** Use os terminais M e B. Em série, Q₁ = Q₂.

### 03 — Carga elétrica — C₃

![Esboço visual 03](esbocos/03_Esboco.png)

**Enunciado de treino:** Calcule a carga terminal de C₃ sabendo que a capacidade considerada é 6 μF e a tensão VAB = 12 V.

$$Q_3=C_3\cdot V_{AB}$$

**Substituição:** $6\,\mu F\times12\,V$.

**Resposta:** 72 μC.

**Quando escolher:** C₃ liga diretamente A a B.

### 04 — Carga elétrica — conjunto C₁₂

![Esboço visual 04](esbocos/04_Esboco.png)

**Enunciado de treino:** Calcule a carga terminal de conjunto C₁₂ sabendo que a capacidade considerada é 3 μF e a tensão VAB = 12 V.

$$Q_{12}=C_{12}\cdot V_{AB}$$

**Substituição:** $3\,\mu F\times12\,V$.

**Resposta:** 36 μC.

**Quando escolher:** Substitua C₁ e C₂ pela capacidade equivalente em série.

### 05 — Carga elétrica — rede completa

![Esboço visual 05](esbocos/05_Esboco.png)

**Enunciado de treino:** Calcule a carga terminal de rede completa sabendo que a capacidade considerada é 9 μF e a tensão VAB = 12 V.

$$Q_{eq}=C_{eq,\mathrm{total}}\cdot V_{AB}$$

**Substituição:** $9\,\mu F\times12\,V$.

**Resposta:** 108 μC.

**Quando escolher:** Some as capacidades equivalentes dos dois caminhos em paralelo.

## 2. Energia elétrica armazenada

### 06 — Energia armazenada — C₁

![Esboço visual 06](esbocos/06_Esboco.png)

**Enunciado de treino:** Determine a energia armazenada em C₁, sabendo que a carga terminal é 36 μC e VAM = 9 V.

$$E_1=\frac{1}{2} Q_1\cdot V_{AM}$$

**Substituição:** $\frac{1}{2}(36\,\mu C)(9\,V)$.

**Resposta:** 162 μJ.

**Quando escolher:** Energia de C₁: use exclusivamente Q₁ e V_AM.

### 07 — Energia armazenada — C₂

![Esboço visual 07](esbocos/07_Esboco.png)

**Enunciado de treino:** Determine a energia armazenada em C₂, sabendo que a carga terminal é 36 μC e VMB = 3 V.

$$E_2=\frac{1}{2} Q_2\cdot V_{MB}$$

**Substituição:** $\frac{1}{2}(36\,\mu C)(3\,V)$.

**Resposta:** 54 μJ.

**Quando escolher:** Energia de C₂: use V_MB, não V_AB.

### 08 — Energia armazenada — C₃

![Esboço visual 08](esbocos/08_Esboco.png)

**Enunciado de treino:** Determine a energia armazenada em C₃, sabendo que a carga terminal é 72 μC e VAB = 12 V.

$$E_3=\frac{1}{2} Q_3\cdot V_{AB}$$

**Substituição:** $\frac{1}{2}(72\,\mu C)(12\,V)$.

**Resposta:** 432 μJ.

**Quando escolher:** Energia de C₃: a tensão é a dos nós A e B.

### 09 — Energia armazenada — conjunto C₁₂

![Esboço visual 09](esbocos/09_Esboco.png)

**Enunciado de treino:** Determine a energia armazenada em conjunto C₁₂, sabendo que a carga terminal é 36 μC e VAB = 12 V.

$$E_{12}=\frac{1}{2} Q_{12}\cdot V_{AB}$$

**Substituição:** $\frac{1}{2}(36\,\mu C)(12\,V)$.

**Resposta:** 216 μJ.

**Quando escolher:** Energia de ambos os condensadores em série; equivale a E₁ + E₂.

### 10 — Energia armazenada — rede completa

![Esboço visual 10](esbocos/10_Esboco.png)

**Enunciado de treino:** Determine a energia armazenada em rede completa, sabendo que a carga terminal é 108 μC e VAB = 12 V.

$$E_{\mathrm{total}}=\frac{1}{2} Q_{eq}\cdot V_{AB}$$

**Substituição:** $\frac{1}{2}(108\,\mu C)(12\,V)$.

**Resposta:** 648 μJ.

**Quando escolher:** Energia de toda a rede; equivale a E₁ + E₂ + E₃.

## 3. Resistências e constantes de tempo

No circuito de referência: fonte de 12 V, $R_1=2\,k\Omega$, $R_2=3\,k\Omega$, $C=100\,\mu F$. K fechado liga a fonte ideal ao nó A: apenas R₁ está em série com o condensador, R₂ é um ramo próprio. K aberto exclui a fonte do percurso de corrente; R₁ e R₂ ficam em série na descarga. Assim $R_{eq,c}=R_1$ e $R_{eq,d}=R_1+R_2$. **Não são regras universais**; dependem da topologia. Em cada posição identifique a rede resistiva vista pelo condensador.

### 11 — Resistência equivalente de carga

![Esboço visual 11](esbocos/11_Esboco.png)

**Enunciado de treino:** Fecha-se K. Determine a resistência equivalente do percurso de carga do condensador.

$$R_{eq,\mathrm{carga}}=R_1$$

**Substituição:** $R_1=2000\,\Omega$.

**Resposta:** 2,0 kΩ.

**Quando escolher:** R₂ conduz corrente própria enquanto K está fechado, mas não está no percurso em série com C.

### 12 — Resistência equivalente de descarga

![Esboço visual 12](esbocos/12_Esboco.png)

**Enunciado de treino:** O condensador está carregado. Abre-se K. Determine a resistência equivalente do percurso de descarga.

$$R_{eq,\mathrm{descarga}}=R_1+R_2$$

**Substituição:** $2000+3000\,\Omega$.

**Resposta:** 5,0 kΩ.

**Quando escolher:** A fonte está excluída; o único percurso de descarga passa por R₁ e R₂ em série.

### 13 — Constante de tempo de carga

![Esboço visual 13](esbocos/13_Esboco.png)

**Enunciado de treino:** Fecha-se K com o condensador de 100 μF descarregado. Calcule a constante de tempo de carga.

$$\tau_{\mathrm{carga}}=R_{eq,\mathrm{carga}}C$$

**Substituição:** $2000\,\Omega\times100\times10^{-6}\,F$.

**Resposta:** 0,200 s.

**Quando escolher:** Ao fim de τ, Q e V atingem 63,2% dos valores finais. Se τ e C forem conhecidos, pode isolar R_eq.

### 14 — Constante de tempo de descarga

![Esboço visual 14](esbocos/14_Esboco.png)

**Enunciado de treino:** Abre-se K depois da carga. Com C = 100 μF, determine a constante de tempo de descarga.

$$\tau_{\mathrm{descarga}}=R_{eq,\mathrm{descarga}}C$$

**Substituição:** $5000\,\Omega\times100\times10^{-6}\,F$.

**Resposta:** 0,500 s.

**Quando escolher:** Ao fim de τ, resta 36,8% da carga e da tensão inicial.

## 4. Tensão e carga instantâneas

$t$ começa no início de cada fase. $V_{C,\max}$ é o valor limite de carga; não é necessariamente igual à fonte noutros circuitos. Aqui, no limite, $i_C\to0$ e a queda em R₁ tende a zero. Na descarga, use a tensão/carga efetiva imediatamente antes da comutação (não necessariamente a máxima).

### 15 — Tensão durante o carregamento

![Esboço visual 15](esbocos/15_Esboco.png)

**Enunciado de treino:** O condensador está inicialmente descarregado. Fecha-se K. Qual a tensão do condensador após 0,200 s?

$$V_{C,\mathrm{carga}}(t)=V_{C,\max}(1-e^{-t/\tau_{\mathrm{carga}}})$$

**Substituição:** $12(1-e^{-0,200/0,200})$.

**Resposta:** 7,59 V.

**Quando escolher:** Use quando o enunciado dá ou pergunta tensão, tempo ou τ durante carga a partir de zero.

### 16 — Tensão durante o descarregamento

![Esboço visual 16](esbocos/16_Esboco.png)

**Enunciado de treino:** Carregado a 12 V, o condensador é desligado da fonte. Qual a tensão após 0,500 s de descarga?

$$V_{C,\mathrm{descarga}}(t)=V_{C,\mathrm{inicial}}e^{-t/\tau_{\mathrm{descarga}}}$$

**Substituição:** $12e^{-0,500/0,500}$.

**Resposta:** 4,41 V.

**Quando escolher:** Use quando o enunciado refere tensão restante após abrir K. O tempo começa na abertura.

### 17 — Carga armazenada durante o carregamento

![Esboço visual 17](esbocos/17_Esboco.png)

**Enunciado de treino:** Fecha-se K. Sabendo que C = 100 μF, qual a carga armazenada ao fim de 0,200 s de carga?

$$Q_{C,\mathrm{carga}}(t)=Q_{C,\max}(1-e^{-t/\tau_{\mathrm{carga}}})$$

**Substituição:** $1200(1-e^{-1})\,\mu C$.

**Resposta:** 759 μC.

**Quando escolher:** Q_max = C V_max = 1200 μC. Use quando se pede carga em coulombs e existe um instante.

### 18 — Carga restante durante o descarregamento

![Esboço visual 18](esbocos/18_Esboco.png)

**Enunciado de treino:** O condensador tem inicialmente 1200 μC. Abre-se K. Qual a carga restante após 0,500 s?

$$Q_{C,\mathrm{descarga}}(t)=Q_{C,\mathrm{inicial}}e^{-t/\tau_{\mathrm{descarga}}}$$

**Substituição:** $1200e^{-1}\,\mu C$.

**Resposta:** 441 μC.

**Quando escolher:** Use a carga efetiva no início da descarga, mesmo que não seja a carga máxima.

## 5. Corrente instantânea e duração prática

A expressão da carga resulta de multiplicar a tensão instantânea por C (V=Q/C). Para a corrente, a lei das malhas dá $i_{C,c}=(V_{C,\max}-V_C)/R_{eq,c}$ e $i_{C,d}=V_C/R_{eq,d}$, nos sentidos próprios. Substituindo as tensões exponenciais obtêm-se as expressões do formulário para i(t).

As correntes nos exemplos são positivas segundo o sentido próprio de cada fase. Se for mantido o mesmo sentido de referência para carga e descarga, a corrente de uma das fases poderá ter sinal negativo. A expressão $i=I_0e^{-t/\tau}$ usa o valor algébrico de $I_0$ nessa referência. Em circuitos com outros ramos de fonte, $i_C$ não tem de ser a corrente total da fonte.

### 19 — Corrente durante o carregamento

![Esboço visual 19](esbocos/19_Esboco.png)

**Enunciado de treino:** Com o condensador inicialmente descarregado, determine a corrente que passa por C após 0,200 s.

$$i_{C,\mathrm{carga}}(t)=I_{C,\mathrm{inicial,carga}}e^{-t/\tau_{\mathrm{carga}}}$$

**Substituição:** $6e^{-1}\,\mathrm{mA}$.

**Resposta:** 2,21 mA.

**Quando escolher:** I_C,0 = 12 V/2000 Ω = 6 mA. Esta não é a corrente total da fonte (há R₂ em paralelo).

### 20 — Corrente durante o descarregamento

![Esboço visual 20](esbocos/20_Esboco.png)

**Enunciado de treino:** Abre-se K com o condensador carregado a 12 V. Determine a corrente de descarga após 0,500 s.

$$i_{C,\mathrm{descarga}}(t)=I_{C,\mathrm{inicial,descarga}}e^{-t/\tau_{\mathrm{descarga}}}$$

**Substituição:** $2,4e^{-1}\,\mathrm{mA}$.

**Resposta:** 0,883 mA.

**Quando escolher:** I_C,0 = 12 V/5000 Ω = 2,4 mA, tomando o sentido de descarga como positivo.

### 21 — Tempo de carga praticamente completa

![Esboço visual 21](esbocos/21_Esboco.png)

**Enunciado de treino:** O condensador começa a carregar, com τ_carga = 0,200 s. Calcule o tempo necessário para ficar praticamente carregado.

$$t_{\mathrm{carga}}\approx5\tau_{\mathrm{carga}}$$

**Substituição:** $5\times0,200\,s$.

**Resposta:** 1,00 s.

**Quando escolher:** Após 5τ, a carga e a tensão atingem 99,33% do limite. Não é a duração para atingir qualquer percentagem.

### 22 — Tempo de descarga praticamente completa

![Esboço visual 22](esbocos/22_Esboco.png)

**Enunciado de treino:** Abre-se K num condensador carregado. Com τ_descarga = 0,500 s, determine o tempo de descarga.

$$t_{\mathrm{descarga}}\approx5\tau_{\mathrm{descarga}}$$

**Substituição:** $5\times0,500\,s$.

**Resposta:** 2,50 s.

**Quando escolher:** Após 5τ, resta 0,674% da carga e da tensão. A descarga a exatamente zero é assintótica.

## 6. Perguntas típicas de exame — aplicação de fórmulas conhecidas

No circuito simples de carga, $V_C(0^+)=0$ se descarregado e, pela lei das malhas, $I_{C,0}=E/R_{eq,c}$. No final $i_C\to0$; correntes em outros ramos podem persistir. Na descarga $I_{C,0}=V_{C,0}/R_{eq,d}$.

### 23 — Exame — corrente fornecida pela fonte em t = 0⁺

![Esboço visual 23](esbocos/23_Esboco.png)

**Enunciado de treino:** O condensador está descarregado. Fecha-se K. Qual a corrente fornecida pela fonte imediatamente a seguir?

$$I_{\mathrm{fonte},0}=I_{C,0}+I_{R_2}$$

**Substituição:** $\frac{12}{2000}+\frac{12}{3000}=0,006+0,004\,\mathrm{A}$.

**Resposta:** 10 mA.

**Quando escolher:** V_C(0⁺)=0; R₂ recebe 12 V. Distinga a corrente da fonte da corrente de C, que é 6 mA.

### 24 — Exame — fim da carga

![Esboço visual 24](esbocos/24_Esboco.png)

**Enunciado de treino:** Espera-se tempo suficiente com K fechado. Determine a corrente da fonte, a tensão e a carga do condensador.

$$I_C\to0;\quad V_{C,\max}=12\,V;\quad Q_{\max}=CV_{C,\max}$$

**Substituição:** $I_{\mathrm{fonte}}=12/3000=4\,mA;\ Q_{\max}=100\,\mu F\times12\,V$.

**Resposta:** 4 mA; 12 V; 1200 μC.

**Quando escolher:** O ramo de C deixa de conduzir, mas R₂ continua ligado à fonte. Num circuito sem R₂, I_fonte também tende a zero.

### 25 — Exame — corrente a meia carga

![Esboço visual 25](esbocos/25_Esboco.png)

**Enunciado de treino:** No circuito de carga com E = 10 V e R_eq = 1 kΩ, C está a meia carga. Determine a intensidade da corrente.

$$I_{\mathrm{carga}}=\frac{E-V_C}{R_{eq,\mathrm{carga}}}$$

**Substituição:** $V_C=10/2=5\,V;\ I=(10-5)/1000$.

**Resposta:** 5,0 mA.

**Quando escolher:** Q=Q_max/2 ⇒ V_C=V_max/2. Não é necessário calcular t ou usar exponenciais.

### 26 — Exame — corrente no instante inicial da descarga

![Esboço visual 26](esbocos/26_Esboco.png)

**Enunciado de treino:** Após carregar C = 5 μF a 10 V, comuta-se para B, cuja resistência equivalente é 3 Ω. Qual a corrente nesse preciso instante?

$$I_{C,\mathrm{inicial,descarga}}=\frac{V_{C,\mathrm{inicial}}}{R_{eq,\mathrm{descarga}}}$$

**Substituição:** $10\,V/3\,\Omega$.

**Resposta:** 3,33 A.

**Quando escolher:** A tensão de C não varia instantaneamente neste circuito; a corrente pode mudar ao comutar.

### 27 — Exame — gráfico i(t) em τ, 2τ e 3τ

![Esboço visual 27](esbocos/27_Esboco.png)

**Enunciado de treino:** Para a descarga anterior, com I₀ = 10/3 A e τ = 15 μs, calcule i(τ), i(2τ), i(3τ) e represente a curva.

$$i(t)=I_0e^{-t/\tau}$$

**Substituição:** $i(n\tau)=\frac{10}{3}e^{-n}\ \mathrm{A},\quad n=1,2,3$.

**Resposta:** 1,23 A; 0,451 A; 0,166 A.

**Quando escolher:** Em 15, 30 e 45 μs, a corrente diminui exponencialmente. Use o mesmo sentido de referência.

## 7. Questões inversas — descobrir tempo e resistências

As relações com logaritmos seguintes são deduções algébricas da fórmula exponencial, não novas leis físicas. Para a descarga com tensão final zero: $\tau=-t/\ln(V_C/V_{C,0})$. Para carga a partir de zero: $\tau=-t/\ln(1-V_C/V_{C,\max})$.

### 28 — Exame — obter τ e tempo de carga a partir de tensão

![Esboço visual 28](esbocos/28_Esboco.png)

**Enunciado de treino:** No circuito de carga de 60 V e C = 50 mF, após 2 s mede-se V_C = 20 V. Determine τ e o tempo de carga.

$$V_C=V_{\max}(1-e^{-t/\tau})\ \Rightarrow\ \tau=\frac{-t}{\ln(1-V_C/V_{\max})}$$

**Substituição:** $\tau=-2/\ln(1-20/60)\approx4,933\,s;\ t_{\mathrm{carga}}\approx5\tau$.

**Resposta:** 24,7 s.

**Quando escolher:** A expressão com ln é um isolamento algébrico da fórmula do formulário. A tensão limite é 60 V porque no fim da carga a queda resistiva é nula.

### 29 — Exame — calcular R₁ e R₂ a partir de duas medições

![Esboço visual 29](esbocos/29_Esboco.png)

**Enunciado de treino:** Na carga a 60 V: V_C(2 s)=20 V. Após carregar e abrir K: V_C(30 s)=36,5 V. Com C=50 mF, calcule R₁ e R₂.

$$\tau_d=\frac{-t}{\ln(V_C/V_{C,0})},\quad R_1=\tau_c/C,\quad R_2=\tau_d/C-R_1$$

**Substituição:** $\tau_c\approx4,9326\,s;\ \tau_d\approx60,3583\,s$.

**Resposta:** R₁ ≈ 98,65 Ω; R₂ ≈ 1108,51 Ω.

**Quando escolher:** Calcule R₁ com a constante de carga; use a constante de descarga para obter R₁ + R₂ e isole R₂.

## 8. Resumo para o exame

| Expressão no enunciado | Decisão |
|---|---|
| «Carga em cada condensador» | $Q=CV$ com os dois nós corretos |
| «Energia armazenada» | $E=\frac{1}{2} QV$ |
| «Imediatamente após fechar» | $V_C(0^+)$ mantém o valor inicial; se descarregado, zero. Lei de Ohm + malhas |
| «Após terminar a carga» | $i_C\to0$; determinar tensão final e $Q_{\max}$; verificar se há outros ramos de corrente |
| «Constante de tempo» | $\tau=R_{eq}C$ para a posição do interruptor |
| «Ao fim de t segundos, tensão/carga/corrente» | Selecionar a grandeza e a fase na fórmula exponencial |
| «Metade da carga máxima» | $Q_C=Q_{\max}/2\Rightarrow V_C=V_{\max}/2$; obter corrente pela malha |
| «Nesse preciso instante após comutar» | Usar continuidade da tensão de C e corrente inicial da nova malha |
| «Tempo de carga/descarga» (praticamente completa) | $t\approx5\tau$, não confundir com τ |
| «Gráfico em τ, 2τ, 3τ» | Substituir $t=n\tau$, marcar pontos e traçar curva |

**Verificação de sinal:** a tensão do condensador não muda instantaneamente com a comutação, mas a corrente pode mudar; as fórmulas crescentes assumem carga inicial nula e as decrescentes descarga para zero. Em 5τ a aproximação é de 99,326% de carga ou 0,674% restante. Não use 5τ se a percentagem-alvo for outra.
