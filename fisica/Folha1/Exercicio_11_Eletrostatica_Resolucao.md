# Exercício 11 — Eletrostática: duas placas infinitas, diferença de potencial e trabalho

![Esboço visual](Esquema_Exercicio_11_Eletrostatica.png)

**Objetivo:** aprender a resolver exercícios com distribuições superficiais de carga, sobreposição de campos elétricos e trabalho de uma força conservativa.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou dado da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «duas planos metálicas infinitas e paralelas carregadas eletricamente» | Duas distribuições planas; idealização de extensão infinita; placas paralelas | Campo de um plano infinito, perpendicular ao plano. Somar vetorialmente as contribuições das duas placas. |
| «$\sigma_{(+)}=6,8\ \mu\mathrm C/\mathrm m^2$ para a placa carregada positivamente» | ✅ (1) $\sigma_+=+6,8\ \mu\mathrm C/\mathrm m^2$ | O módulo da densidade entra na fórmula do campo do plano infinito; o sinal determina o sentido (afastamento da placa). |
| «$\sigma_{(-)}=4,3\ \mu\mathrm C/\mathrm m^2$ para a placa com carga de sinal negativo» | ✅ (2) $\sigma_-=-4,3\ \mu\mathrm C/\mathrm m^2$ (o enunciado dá o módulo e indica o sinal por palavras) | O campo aponta para a placa negativa. Não subtrair automaticamente os módulos por causa do sinal da carga. |
| Figura: placa positiva à esquerda e negativa à direita | Disposição espacial das fontes | Os dois campos apontam para a direita no espaço entre as placas. |
| «Determine o campo elétrico na região entre as placas.» | 🟧 [3] $\vec E$ — a calcular | Sobreposição dos campos individuais [1] e [2]. |
| «Qual é a diferença de potencial entre as duas placas sabendo que a distância que as separa é de 5 mm?» | ✅ (3) $d=5\ \mathrm{mm}$; 🟧 [4] diferença de potencial — a calcular | O campo uniforme e a separação perpendicular permitem relacionar campo e tensão. |
| «deslocar uma carga de -3,5µC segundo o trajeto AB indicado na figura» | ✅ (4) $q=-3,5\ \mu\mathrm C$; trajeto de A (esquerda) para B (direita), com um segmento vertical e outro horizontal | Trabalho da força elétrica entre dois pontos: depende da carga com sinal e da diferença de potencial entre os pontos. 🟧 [5] — a calcular. |

**O que é a densidade superficial de carga?** É a carga elétrica por unidade de área. Não é a carga total de uma placa. A fórmula $\sigma=q/A$ do formulário (p. 1) apresenta esta definição. Uma placa infinita pode ter uma densidade finita, apesar de não ter uma carga total finita. Não precisamos de conhecer a sua área.

**O que é o campo elétrico?** É uma grandeza vetorial que caracteriza a ação elétrica num ponto. O seu sentido coincide com o sentido da força que atuaria numa carga de prova positiva. Uma carga negativa sofre força no sentido oposto.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Cada placa é modelada como uma folha infinita com densidade uniforme total por unidade de área. | O enunciado indica placas infinitas e densidades superficiais. É o modelo de plano infinito estudado na sebenta. | Aplicar o campo de uma folha e sobrepor os dois campos. |
| (Y) | O meio é o vácuo ou ar aproximado pelo vácuo, com permissividade $\varepsilon_0$. | Não é indicado qualquer dielétrico. | Obter um valor numérico de campo com a constante do formulário. |
| (Z) | As cargas das placas mantêm-se fixas na distribuição indicada durante o deslocamento da carga de prova. | Pretende-se calcular o campo eletrostático das placas e o trabalho nesse campo. | Usar um campo constante e conservativo. Desprezar a perturbação do campo pela carga de prova. |
| (U) | A e B estão junto às faces das placas, nos limites interiores, e a projeção horizontal de AB é a separação $d$. | É a leitura natural do desenho, sem indicação de afastamentos adicionais. | Igualar $V_A-V_B$ à diferença de potencial entre as placas. |

**Cuidado com o termo “metálicas”:** num condutor em equilíbrio eletrostático, as cargas podem redistribuir-se entre as faces. Neste exercício interpreta-se cada densidade indicada como a densidade total por unidade de área de uma folha ideal, não como uma densidade previamente especificada apenas na face interior de um condutor espesso. Se fossem dadas densidades de faces individuais, seria necessário esclarecer essa distribuição e as condições exteriores. Em particular, densidades totais diferentes não implicam campo exterior nulo. Não é legítimo usar automaticamente a fórmula de um condensador com placas de cargas iguais e opostas.

### Referencial e fontes consultadas

Escolhemos $+x$ da placa positiva para a negativa (direita) e $+y$ para cima. O ponto M é o canto do trajeto, acrescentado para fins didáticos.

- **Formulário.pdf, página 1:** campo de um plano infinito, força elétrica, relação campo–tensão, trabalho elétrico e produto escalar.
- **Formulário.pdf, página 2:** $\varepsilon_0=8,85\times10^{-12}\ \mathrm{C^2/(N\,m^2)}$ (constante física, não um dado direto do enunciado).
- **2_3_aulas_cargas_campos_potencial.pdf, página 8, diapositivos 15 e 16:** campo resultante como somatório vetorial dos campos individuais.
- **Mesma sebenta, página 13, diapositivo 26:** lei de Gauss e campo elétrico de um plano infinito uniformemente carregado.
- **Mesma sebenta, página 14, diapositivos 27 e 28:** força elétrica conservativa, trabalho, energia potencial e diferença de potencial.
- **Mesma sebenta, página 15, diapositivos 29 e 30:** relação entre campo, potencial e superfícies equipotenciais.

## 3. Fórmulas do formulário e unidades SI

### F1 — Campo elétrico produzido por um plano infinito (p. 1)

Expressão original do formulário:

$$\lvert\vec E\rvert=\frac{\sigma}{2\varepsilon_0}$$

Como estamos a calcular um **módulo**, usamos $\lvert\sigma\rvert$ quando a densidade é negativa. O sentido é determinado separadamente.

Justificação: «infinitas e paralelas», ✅ (1), ✅ (2); hipóteses (X), (Y), (Z). A sebenta, p. 13, diapositivo 26, deduz esta relação por simetria através da lei de Gauss.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E$ | Campo elétrico de uma placa | N/C ou V/m |
| $\sigma$ | Densidade superficial de carga (módulo na expressão) | C/m² |
| $\varepsilon_0$ | Permissividade elétrica do vácuo | C²/(N·m²), ou F/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E_+$ | N/C | N/C | a calcular [1] |
| $E_-$ | N/C | N/C | a calcular [2] |
| $\sigma_+$ | C/m² | C/m² | ✅ (1), converter de µC/m² |
| $\lvert\sigma_-\rvert$ | C/m² | C/m² | ✅ (2), converter de µC/m² |
| $\varepsilon_0$ | C²/(N·m²) | C²/(N·m²) | $8,85\times10^{-12}$, formulário p. 2 |

### F2 — Sobreposição dos campos (dedução a partir de $\vec F=q\vec E$, p. 1)

Expressão original:

$$\vec F=q\vec E$$

Pela sobreposição das forças (sebenta, p. 7), a força sobre uma carga de prova é a soma das forças de cada placa. Aplicando F2 a cada força e ao total, para uma carga de prova não nula, obtemos:

$$q\vec E=q\vec E_++q\vec E_-\quad\Longrightarrow\quad \vec E=\vec E_++\vec E_-$$

A relação deduzida é confirmada na sebenta, p. 8. Justificação: há duas placas carregadas, ✅ (1), ✅ (2), e procura-se o campo resultante. Hipóteses (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga de prova genérica não nula, cancelada na dedução | C |
| $\vec E,\vec E_+,\vec E_-$ | Campo total e campos individuais | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q$ | C | C | Simbólica; cancela-se |
| $\vec F$ | N | N | Simbólica; não é necessário calcular nesta dedução |
| $\vec E_+,\vec E_-$ | N/C | N/C | a calcular [1], [2] |
| $\vec E$ | N/C | N/C | a calcular [3] |

### F3 — Relação entre campo uniforme e diferença de potencial (p. 1)

Expressão original:

$$\lvert\vec E\rvert=\frac{\Delta V}{d}$$

Nesta expressão de módulo, $\Delta V$ é o valor positivo da diferença de potencial. O potencial diminui no sentido do campo, pelo que a placa positiva tem maior potencial neste modelo. Assim, $V_+-V_-=Ed$.

Justificação: «diferença de potencial entre as duas placas», ✅ (3), campo resultante [3] a calcular; hipóteses (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\lvert\vec E\rvert$ | Intensidade do campo uniforme | V/m ou N/C |
| $\Delta V$ | Módulo da diferença de potencial | V |
| $d$ | Separação perpendicular entre as placas | m |
| $V_+,V_-$ | Potenciais das placas positiva e negativa | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\lvert\vec E\rvert$ | V/m | V/m | a calcular [3] |
| $d$ | m | m | ✅ (3), converter de mm |
| $\Delta V=V_+-V_-$ | V | V | a calcular [4] |
| $V_+,V_-$ | V | V | Indeterminados isoladamente; só interessa a diferença |

### F4 — Trabalho da força elétrica (p. 1)

Expressão original:

$$W_{A\to B}=q(V_A-V_B)$$

Justificação: «trabalho realizado pela força elétrica» e «deslocar uma carga de -3,5µC segundo o trajeto AB», ✅ (4). Hipóteses (Z), (U); o campo é eletrostático e conservativo (sebenta, p. 14).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W_{A\to B}$ | Trabalho da força elétrica de A até B | J |
| $q$ | Carga deslocada, incluindo o sinal | C |
| $V_A,V_B$ | Potenciais inicial e final | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q$ | C | C | ✅ (4), converter de µC |
| $V_A,V_B$ | V | V | Indeterminados isoladamente |
| $V_A-V_B$ | V | V | a calcular [4], por (U) |
| $W_{A\to B}$ | J | J | a calcular [5] |

### F5 — Verificação pelo produto escalar (p. 1)

Expressões originais:

$$\vec F=q\vec E,\qquad W=\vec F\cdot\vec d$$

O produto escalar é a operação matemática $\vec F\cdot\vec d=Fd\cos\alpha$. Aqui $\vec d$ representa um vetor deslocamento, não necessariamente a separação das placas. Só se usa diretamente para força constante, condição satisfeita pelas hipóteses (X), (Y), (Z). Justificação: ✅ (4), trajetória AB com segmentos perpendicular e paralelo ao campo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga de prova | C |
| $\vec E$ | Campo elétrico | N/C |
| $\vec d$ | Deslocamento | m |
| $\alpha$ | Ângulo entre força e deslocamento | rad (ou graus na trigonometria) |
| $W$ | Trabalho | J |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q$ | C | C | ✅ (4) |
| $\vec E$ | N/C | N/C | a calcular [3] |
| $\vec F$ | N | N | a calcular apenas na verificação |
| $\vec d_{AM}$ | m | m | Vertical; comprimento não dado e desnecessário |
| $\vec d_{MB}$ | m | m | Horizontal, módulo ✅ (3) por (U) |
| $\alpha$ | rad | graus | 90° em AM e 180° em MB, a justificar pelos sentidos |
| $W$ | J | J | a calcular [5] e verificar |

## 4. Tabelas por objeto e conversões

O prefixo micro ($\mu$) significa $10^{-6}$. O prefixo mili (m) significa $10^{-3}$. A área nas densidades já está em metros quadrados.

### Placa positiva (esquerda)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Densidade superficial | $\sigma_+$ | ✅ (1) $+6,8\ \mu\mathrm C/m^2$ | $6,8\times10^{-6}$ | $+6,8\times10^{-6}\ \mathrm C/m^2$ |
| Campo produzido | $\vec E_+$ | [1] | F1 e sentido | a calcular |

### Placa negativa (direita)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Densidade superficial | $\sigma_-$ | ✅ (2) $-4,3\ \mu\mathrm C/m^2$ | $-4,3\times10^{-6}$ | $-4,3\times10^{-6}\ \mathrm C/m^2$ |
| Módulo da densidade | $\lvert\sigma_-\rvert$ | ✅ (2) | retirar o sinal para o módulo | $4,3\times10^{-6}\ \mathrm C/m^2$ |
| Campo produzido | $\vec E_-$ | [2] | F1 e sentido | a calcular |

### Região entre as placas

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Permissividade | $\varepsilon_0$ | Formulário p. 2; (Y) | já em SI | $8,85\times10^{-12}\ \mathrm{C^2/(N\,m^2)}$ |
| Separação | $d$ | ✅ (3) 5 mm | $5\times10^{-3}$ | $0,005\ \mathrm m$ |
| Campo total | $\vec E$ | [3] | F2 | a calcular |
| Tensão entre as placas | $V_+-V_-$ | [4] | F3 | a calcular |

### Carga de prova e percurso

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q$ | ✅ (4) $-3,5\ \mu\mathrm C$ | $-3,5\times10^{-6}$ | $-3,5\times10^{-6}\ \mathrm C$ |
| Deslocamento horizontal | $\Delta x$ | ✅ (3), (U) | $5\times10^{-3}$ | $+0,005\ \mathrm m$ |
| Deslocamento vertical | $\Delta y$ | Figura | Não fornecido | Indeterminado; desnecessário |
| Trabalho elétrico | $W_{A\to B}$ | [5] | F4 | a calcular |

## 5. Resolução detalhada

### Alínea a) Campo elétrico na região entre as placas

#### 🟧 [1] Campo criado pela placa positiva

**Objetivo:** determinar a contribuição da placa da esquerda.

**Fórmula original (p. 1):**

$$\lvert\vec E\rvert=\frac{\sigma}{2\varepsilon_0}$$

Aplicação: $E_+=\lvert\sigma_+\rvert/(2\varepsilon_0)$, por ✅ (1) e (X), (Y), (Z).

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $E_+$ | a calcular (N/C) | [1] |
| $\sigma_+$ | $6,8\times10^{-6}\ \mathrm{C/m^2}$ | ✅ (1), conversão |
| $\varepsilon_0$ | $8,85\times10^{-12}\ \mathrm{C^2/(N\,m^2)}$ | Formulário p. 2 |

**Substituição e cálculo:**

$$E_+=\frac{6,8\times10^{-6}\ \mathrm{C/m^2}}{2\times8,85\times10^{-12}\ \mathrm{C^2/(N\,m^2)}}$$

$$E_+=\frac{6,8}{17,7}\times10^{6}=384180,79096\ \mathrm{N/C}$$

A placa é positiva, logo o campo afasta-se dela. No espaço à direita da placa, aponta para $+x$.

**Resultado [1]:**

$$\boxed{\vec E_+=384180,79096\,\vec e_x\ \mathrm{N/C}}$$

**Próximo passo:** calcular a contribuição da placa negativa.

#### 🟧 [2] Campo criado pela placa negativa

**Fórmula original (p. 1):**

$$\lvert\vec E\rvert=\frac{\sigma}{2\varepsilon_0}$$

Aplicação: $E_-=\lvert\sigma_-\rvert/(2\varepsilon_0)$, por ✅ (2) e (X), (Y), (Z).

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $E_-$ | a calcular (N/C) | [2] |
| $\lvert\sigma_-\rvert$ | $4,3\times10^{-6}\ \mathrm{C/m^2}$ | ✅ (2), módulo e conversão |
| $\varepsilon_0$ | $8,85\times10^{-12}\ \mathrm{C^2/(N\,m^2)}$ | Formulário p. 2 |

**Substituição e cálculo:**

$$E_-=\frac{4,3\times10^{-6}\ \mathrm{C/m^2}}{2\times8,85\times10^{-12}\ \mathrm{C^2/(N\,m^2)}}$$

$$E_-=\frac{4,3}{17,7}\times10^6=242937,85311\ \mathrm{N/C}$$

A placa é negativa, logo o campo aponta para ela. No espaço à esquerda desta placa, esse sentido é também $+x$.

**Resultado [2]:**

$$\boxed{\vec E_-=242937,85311\,\vec e_x\ \mathrm{N/C}}$$

**Próximo passo:** somar vetorialmente os campos. O sinal negativo da densidade não significa uma componente negativa do vetor neste ponto.

#### 🟧 [3] Campo elétrico resultante

**Fórmula original (p. 1) e dedução F2:**

$$\vec F=q\vec E\quad\Longrightarrow\quad \vec E=\vec E_++\vec E_-$$

Justificação: duas placas e sobreposição das contribuições [1], [2], com (X), (Y), (Z).

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\vec E$ | a calcular (N/C) | [3] |
| $\vec E_+$ | $384180,79096\,\vec e_x\ \mathrm{N/C}$ | [1] |
| $\vec E_-$ | $242937,85311\,\vec e_x\ \mathrm{N/C}$ | [2] |
| $q$ | Carga de prova genérica, cancelada (C) | Dedução F2 |
| $\vec F$ | Força simbólica (N), eliminada | Dedução F2 |

**Substituição e cálculo:**

$$\vec E=(384180,79096+242937,85311)\,\vec e_x\ \mathrm{N/C}$$

$$\vec E=627118,64407\,\vec e_x\ \mathrm{N/C}$$

Não é necessário aplicar Pitágoras: os vetores têm a mesma direção **e o mesmo sentido**. Somamos os módulos.

**Resposta final da alínea a) — [3]:**

$$\boxed{\vec E\simeq6,3\times10^5\,\vec e_x\ \mathrm{N/C}}$$

Direção horizontal, perpendicular às placas; sentido da positiva para a negativa. Coincide com o professor ($6,3\times10^5\ \mathrm{N/C}$). Mantemos o valor não arredondado para a alínea seguinte.

---

### Alínea b) Diferença de potencial entre as placas

#### 🟧 [4] Tensão entre a placa positiva e a negativa

**Fórmula original (p. 1):**

$$\lvert\vec E\rvert=\frac{\Delta V}{d}$$

A escolha é justificada pelo pedido de diferença de potencial e pela separação ✅ (3), juntamente com o campo uniforme [3] e hipóteses (X), (Y), (Z).

**Isolar a incógnita:** multiplicar ambos os membros por $d$:

$$\Delta V=\lvert\vec E\rvertd$$

O campo aponta para a direita, logo o potencial diminui nesse sentido. Definimos $\Delta V$ nesta expressão como $V_+-V_->0$.

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\lvert\vec E\rvert$ | $627118,64407\ \mathrm{V/m}$ | [3], N/C = V/m |
| $d$ | $5\times10^{-3}\ \mathrm m$ | ✅ (3), conversão |
| $\Delta V=V_+-V_-$ | a calcular (V) | [4] |
| $V_+,V_-$ | Indeterminados isoladamente (V) | Não há referência absoluta de potencial |

**Substituição e cálculo:**

$$\Delta V=(627118,64407\ \mathrm{V/m})(5\times10^{-3}\ \mathrm m)$$

$$\Delta V=3135,59322035\ \mathrm V=3,13559322035\ \mathrm{kV}$$

**Resposta final da alínea b) — [4]:**

$$\boxed{V_+-V_-\simeq3,14\ \mathrm{kV}}$$

O professor indica 3,15 kV: esse resultado obtém-se ao substituir o campo já arredondado da alínea a), $6,3\times10^5\ \mathrm{V/m}$, na expressão original. A diferença é de cerca de 0,46%. Com dois algarismos significativos, ambos dão 3,1 kV; se os 5 mm forem tomados literalmente com um único algarismo significativo, dá 3 kV. Mantivemos três algarismos na resposta para permitir a comparação.

A diferença $V_--V_+$ teria o sinal oposto. **Próximo passo:** usar a diferença de potencial entre os pontos A e B, que por (U) coincide com [4].

---

### Alínea c) Trabalho realizado pela força elétrica ao deslocar a carga de A até B

#### 🟧 [5] Trabalho elétrico no percurso AB

**Fórmula original (p. 1):**

$$W_{A\to B}=q(V_A-V_B)$$

Justificação: pedido de trabalho da força elétrica, ✅ (4), e campo eletrostático conservativo (Z). Por (U), A está junto da placa positiva e B junto da negativa; por isso $V_A-V_B=V_+-V_-$.

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $W_{A\to B}$ | a calcular (J) | [5] |
| $q$ | $-3,5\times10^{-6}\ \mathrm C$ | ✅ (4), conversão |
| $V_A,V_B$ | Indeterminados isoladamente (V) | Não é dado um zero de potencial |
| $V_A-V_B$ | $3135,59322035\ \mathrm V$ | [4], hipótese (U) |

**Substituição e cálculo:**

$$W_{A\to B}=(-3,5\times10^{-6}\ \mathrm C)(3135,59322035\ \mathrm V)$$

$$W_{A\to B}=-0,0109745762712\ \mathrm J$$

$$W_{A\to B}=-10,9745762712\times10^{-3}\ \mathrm J$$

**Resposta final da alínea c) — [5]:**

$$\boxed{W_{A\to B}\simeq-11\times10^{-3}\ \mathrm J}$$

Coincide com o professor. O trabalho é negativo: a força sobre a carga negativa aponta para a esquerda, enquanto a componente horizontal do deslocamento aponta para a direita. A força elétrica opõe-se ao deslocamento horizontal. Não se trata do trabalho de um agente exterior.

## 6. Verificação e interpretação física

### Verificação do trabalho pelo percurso indicado

Não se deve usar a distância total percorrida no lugar da projeção sobre a direção da força. A fórmula do formulário (p. 1) é:

$$\vec F=q\vec E$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\vec F$ | a calcular (N) | Verificação |
| $q$ | $-3,5\times10^{-6}\ \mathrm C$ | ✅ (4) |
| $\vec E$ | $627118,64407\,\vec e_x\ \mathrm{N/C}$ | [3] |

$$\vec F=(-3,5\times10^{-6}\ \mathrm C)(627118,64407\,\vec e_x\ \mathrm{N/C})=-2,19491525424\,\vec e_x\ \mathrm N$$

A força é constante e aponta para $-x$. Para cada segmento do percurso, usamos a fórmula original (p. 1):

$$W=\vec F\cdot\vec d$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $W_{AM},W_{MB}$ | a calcular (J) | Verificação |
| $\vec F$ | $-2,19491525424\,\vec e_x\ \mathrm N$ | Cálculo anterior |
| $\vec d_{AM}$ | vertical para baixo, comprimento $h$ não dado (m) | Figura |
| $\vec d_{MB}$ | $0,005\,\vec e_x\ \mathrm m$ | ✅ (3), (U) |
| $\alpha_{AM}$ | 90° | Força horizontal e deslocamento vertical |
| $\alpha_{MB}$ | 180° | Força para a esquerda e deslocamento para a direita |

Segmento AM:

$$W_{AM}=(2,19491525424\ \mathrm N)h\cos90^\circ=0\ \mathrm J$$

O valor de $h$ é desnecessário, pois o cosseno é zero. A e M estão na mesma superfície equipotencial.

Segmento MB:

$$W_{MB}=(2,19491525424\ \mathrm N)(0,005\ \mathrm m)\cos180^\circ=-0,0109745762712\ \mathrm J$$

Somando os trabalhos dos segmentos (aditividade do produto escalar):

$$W_{AB}=W_{AM}+W_{MB}=0-0,0109745762712=-0,0109745762712\ \mathrm J$$

Confirma-se [5]. Se A e B estivessem afastados das placas por distâncias horizontais não indicadas, o trabalho seria dado pela projeção horizontal efetiva $\Delta x$, isto é, $W=qE\Delta x$, deduzida das mesmas fórmulas. Não seria possível obter o valor numérico sem essa informação.

### Verificação dimensional

- Campo: $(\mathrm{C/m^2})/(\mathrm{C^2/(N\,m^2)})=\mathrm{N/C}$.
- Tensão: $(\mathrm{V/m})\,\mathrm m=\mathrm V$.
- Trabalho: $\mathrm C\,\mathrm V=\mathrm J$ (equivalente a $\mathrm N\,\mathrm m$).

### Energia e sinal do trabalho

O formulário (p. 1) indica $E_p=qV$ e $\Delta E_c=-\Delta E_p$ para a ação exclusiva de forças conservativas. A sebenta (p. 14) esclarece que o trabalho da força elétrica é o negativo da variação de energia potencial elétrica. Assim, no percurso AB, a energia potencial elétrica aumenta aproximadamente 0,011 J. Se um agente exterior realizar o deslocamento sem variar a energia cinética, o seu trabalho será positivo e de igual módulo. Essa não é a grandeza solicitada em c).

## 7. Resumo para o exame

| Questão | O que identificar |
|---|---|
| Matéria? | «planos ... infinitas e paralelas»: campo de planos carregados; «diferença de potencial»: campo uniforme; «trabalho realizado pela força elétrica»: trabalho eletrostático. |
| Fórmulas? | $E=\lvert\sigma\rvert/(2\varepsilon_0)$; sobreposição vetorial deduzida de $\vec F=q\vec E$; $\Delta V=Ed$; $W=q(V_A-V_B)$. Todas derivadas das expressões da p. 1 do formulário. |
| Hipóteses? | (X) folhas infinitas uniformes, (Y) meio equivalente ao vácuo, (Z) campo fixo, (U) pontos junto às placas. |
| a) | [3] $\vec E\simeq6,3\times10^5\,\vec e_x\ \mathrm{N/C}$, da positiva para a negativa. |
| b) | [4] $V_+-V_-\simeq3,14\ \mathrm{kV}$ (3,15 kV usando o campo arredondado). |
| c) | [5] $W_{A\to B}\simeq-11\times10^{-3}\ \mathrm J$. |

**O que memorizar:**

1. O campo de uma folha infinita é perpendicular à folha; sai de cargas positivas e entra em negativas.
2. A contribuição de cada folha usa o módulo da densidade, mas a soma dos campos é vetorial. Entre duas folhas com sinais opostos, os campos têm o mesmo sentido.
3. O potencial diminui na direção do campo. A força sobre uma carga negativa tem sentido contrário ao campo.
4. O trabalho elétrico depende apenas dos extremos do percurso, desde que o campo seja eletrostático. Um deslocamento perpendicular à força não produz trabalho.
5. Guardar a precisão dos cálculos até ao fim; não usar o campo arredondado da alínea anterior se o valor completo estiver disponível.

---

**Visualização no VS Code:** manter este ficheiro e `Esquema_Exercicio_11_Eletrostatica.png` na mesma pasta. Abrir o Markdown e usar `Ctrl + Shift + V`. A imagem JPEG é uma alternativa de visualização.
