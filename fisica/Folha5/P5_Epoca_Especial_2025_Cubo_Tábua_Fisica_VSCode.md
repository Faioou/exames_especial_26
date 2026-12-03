# Exercício P.5 — Radiação e condução térmica

![Esboço visual](Esquema_Exercicio.png)

## 1. Esboço e enunciado

> Um cubo de um determinado material está dentro de uma estufa, e depois de algum tempo e de estabilizar a temperatura a 40 °C, o cubo é removido e colocado diretamente em cima de uma tábua de madeira, que por sua vez se encontra em cima de uma mesa de metal. O recipiente tem a forma de um cubo, com uma área superficial de 0,30 m². A emissividade do cubo, à temperatura indicada, é de 0,75. A temperatura ambiente é de 23 °C.
>
> a) (10%) Que quantidade de calor perde o cubo para o ambiente durante 20 minutos em cima da tábua?
>
> b) (9%) Qual a resistência térmica que esta tábua de madeira oferece à transferência de calor do cubo para a mesa de metal? A tábua tem uma espessura de 2,5 cm e uma condutividade térmica 0,13 W/(m K).
>
> c) (11%) Admita que 35% do calor do cubo, foi transferido à tábua de madeira exclusivamente por contacto, qual a temperatura na interface tábua/mesa de metal?

O cubo perde calor por radiação através das cinco faces expostas e pode perder calor por condução pela face inferior. O sentido descendente do calor na madeira é uma hipótese; a temperatura da mesa não foi fornecida. O esboço não está à escala.

**Incógnitas finais:** a) 🟧 [6] $\Delta Q_{perdida,rad,cubo}$; b) 🟧 [7] $R_{cond,madeira}$; c) 🟧 [9] $T_{interface,madeira/metal}$.

## 2. Fundamentação literal — antes das fórmulas

| Excerto literal | Significado físico, símbolo e dado | Consequência para a fórmula |
|---|---|---|
| «estabilizar a temperatura a 40° C» | ✅ (1) $t_{cubo, inicial}=40\,{}^\circ C$ | Temperatura inicial a converter para escala absoluta na radiação. |
| «forma de um cubo, com uma área superficial de 0,30 m²» | ✅ (2) $A_{superficial,total,cubo}=0,30\,m^2$ | Geometria: seis faces iguais; distinguir áreas de radiação e condução. |
| «emissividade do cubo [...] de 0,75» | ✅ (3) $\varepsilon_{cubo}=0,75$ (adimensional) | Identifica a radiação térmica. |
| «temperatura ambiente é de 23 °C» | ✅ (4) $t_{viz}=23\,{}^\circ C$ | Temperatura da vizinhança para a troca radiativa, sob hipótese (Y). |
| «durante 20 minutos» | ✅ (5) $\Delta t=20\,min$ | Pede energia em intervalo de tempo, não potência. |
| «colocado diretamente em cima de uma tábua de madeira» | Contacto direto com uma face | Sob (Z), excluir essa face da área de radiação para o ambiente. |
| «espessura de 2,5 cm» | ✅ (6) $\Delta x_{madeira}=2,5\,cm$ | Espessura na direção do fluxo, necessária à resistência de condução. |
| «condutividade térmica 0,13 W/(m K)» | ✅ (7) $k_{madeira}=0,13\,W/(m\cdot K)$ | Propriedade da madeira que identifica a condução. |
| «35% do calor do cubo [...] exclusivamente por contacto» | ✅ (8) $\eta_{contacto}=0,35$ | Fração de energia por condução; a base da percentagem não é inequívoca. |
| «temperatura na interface tábua/mesa de metal» | 🟧 [9] temperatura da face inferior da madeira | Deduzir a queda de temperatura a partir da potência conduzida e da resistência. |

## 3. Hipóteses e limitações

| Ref. | Hipótese | Porque é razoável como modelo | Necessária para |
|---|---|---|---|
| (X) | Cubo aproximadamente a 40 °C e emissividade constante durante 20 min | Simplificação habitual; faltam massa, calor específico e evolução da temperatura | a), c) |
| (Y) | Vizinhança radiativa equivalente a corpo negro uniforme a 23 °C, absortividade do cubo igual à emissividade | Única temperatura ambiente fornecida; assume-se iluminação térmica uniforme | a) |
| (Z) | Contacto de toda a face inferior, cinco faces expostas; área de condução igual à face, sem dispersão lateral | Cubo apoiado diretamente na tábua | a), b), c) |
| (W) | Desprezo da convecção e de outras perdas na alínea a) | Não é fornecido coeficiente convectivo; só emissividade | a) |
| (V) | Condução estacionária unidimensional, contacto ideal, face superior da madeira a 40 °C | Modelo de resistência térmica; não demonstrado no enunciado | b), c) |
| (U) | 35% da energia radiativa da alínea a) é a referência de cálculo do contacto | Interpretação de trabalho para reproduzir o procedimento anterior, não conclusão necessária | c) |
| (U2) | Alternativamente, 35% da perda total é por contacto e 65% exclusivamente por radiação | Leitura literal de «35% do calor do cubo» com exclusão de outras perdas | c), alternativa |

A temperatura estabilizou **dentro da estufa**, não necessariamente depois. Não se pode afirmar regime estacionário do cubo após a remoção. A temperatura da mesa e a história térmica do conjunto não foram fornecidas. Sem condições adicionais não há solução exata para a perda de calor ao longo de 20 minutos nem solução única para a interface.

**Sebenta consultada:** `Aula_10_11_12.pdf`, p. 6, diapositivos 22–23 (radiação e Stefan–Boltzmann); p. 7, diapositivos 25–27 (analogia térmica, resistência de condução) e 28 (exemplo de interface). O formulário, p. 2, contém as quatro fórmulas usadas abaixo e a constante de Stefan–Boltzmann de $5,6697\times10^{-8}\,W/(m^2 K^4)$ (valor adotado, mesmo que a sebenta use arredondamento diferente).

## 4. Fórmulas do formulário — símbolos, SI e aplicação

Convenção: $f$ é o objeto em estudo (aqui cubo), $viz$ é a vizinhança, $cond$ é condução e $rad$ é radiação. Os subscritos são acrescentados para clareza, não novas leis. Quantidades recebidas e perdidas são expressas em módulo, quando os sentidos assumidos se verificam.

### 4.1. Radiação líquida

✅ Original, `Formulário.pdf`, p. 2:

$$q=\varepsilon\sigma A(T_f^4-T_{viz}^4)$$

Justificação: ✅ (1), (2), (3), (4); hipóteses (X), (Y), (Z), (W). A fórmula calcula o saldo entre emissão e absorção radiativas. O cubo inicialmente mais quente perde calor líquido.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q$ | Potência térmica líquida | W |
| $\varepsilon$ | Emissividade | Adimensional |
| $\sigma$ | Constante de Stefan–Boltzmann | W/(m²·K⁴) |
| $A$ | Área superficial de troca radiativa | m² |
| $T_f$ | Temperatura absoluta do objeto | K |
| $T_{viz}$ | Temperatura radiativa da vizinhança | K |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q_{perdida,rad,cubo}$ | W | W | [5] a calcular |
| $\varepsilon_{cubo}$ | — | — | 0,75 ✅ (3) |
| $\sigma$ | W/(m²·K⁴) | W/(m²·K⁴) | $5,6697\times10^{-8}$, formulário |
| $A_{superficial,exposta,cubo}$ | m² | m² | [2] a calcular |
| $T_{cubo}$ | K | K | [3] a converter de (1) |
| $T_{viz}$ | K | K | [4] a converter de (4) |

### 4.2. Quantidade de calor e potência

✅ Original, formulário, p. 2:

$$q=\frac{\Delta Q}{\Delta t}$$

Justificação: ✅ (5), «durante 20 minutos». Relação geral para qualquer mecanismo; $q$ é a potência média durante o intervalo. Sob (X) a potência radiativa é tomada constante.

| Símbolo | Significado | SI |
|---|---|---|
| $q$ | Potência térmica média | W |
| $\Delta Q$ | Quantidade de calor transferida | J |
| $\Delta t$ | Intervalo de tempo | s |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q_{perdida,rad,cubo}$ | W | W | [5] a calcular |
| $\Delta Q_{perdida,rad,cubo}$ | J | J | [6] a calcular |
| $\Delta t$ | s | s | 20 min × 60 s/min ✅ (5) |

### 4.3. Resistência por condução

✅ Original, formulário, p. 2:

$$R=\frac{\Delta x}{kA}$$

Justificação: ✅ (2), (6), (7), «resistência térmica», hipóteses (Z), (V). A resistência representa a oposição à passagem de calor pela madeira plana e uniforme.

| Símbolo | Significado | SI |
|---|---|---|
| $R$ | Resistência térmica | K/W |
| $\Delta x$ | Espessura do material | m |
| $k$ | Condutividade do material | W/(m·K) |
| $A$ | Área transversal ao fluxo | m² |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_{cond,madeira}$ | K/W | K/W | [7] a calcular |
| $\Delta x_{madeira}$ | m | m | 2,5 cm a converter ✅ (6) |
| $k_{madeira}$ | W/(m·K) | W/(m·K) | 0,13 ✅ (7) |
| $A_{madeira,transversal}$ | m² | m² | [1] a calcular, (Z) |

### 4.4. Potência de condução e interface

✅ Original, formulário, p. 2:

$$q=kA\frac{\Delta T}{\Delta x}$$

Justificação: ✅ (6), (7), (8), pedido de temperatura na interface; (Z), (V), (U) ou (U2). Usando a resistência original:

$$\frac{1}{R}=\frac{kA}{\Delta x}\quad\Longrightarrow\quad q=\frac{\Delta T}{R}$$

🔵 Dedução, não fórmula impressa no formulário (a relação também está na sebenta, p. 7, diap. 25):

$$T_{interface,madeira/metal}=T_{superior,madeira}-q_{cond,madeira}R_{cond,madeira}$$

| Símbolo | Significado | SI |
|---|---|---|
| $q$ | Potência conduzida | W |
| $k$ | Condutividade | W/(m·K) |
| $A$ | Área transversal | m² |
| $\Delta T$ | Diferença de temperaturas entre as faces | K |
| $\Delta x$ | Espessura | m |
| $R$ | Resistência térmica | K/W |
| $T_{superior,madeira}$ | Temperatura da face superior | K |
| $T_{interface,madeira/metal}$ | Temperatura da face inferior | K |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q_{cond,madeira}$ | W | W | [8] a calcular |
| $k_{madeira}$ | W/(m·K) | W/(m·K) | 0,13 (7) |
| $A_{madeira,transversal}$ | m² | m² | [1] a calcular |
| $\Delta x_{madeira}$ | m | m | 2,5 cm a converter (6) |
| $\Delta T$ | K | K | A calcular em [9] |
| $R_{cond,madeira}$ | K/W | K/W | [7] a calcular |
| $T_{superior,madeira}$ | K | °C | 40 °C, (1) e (V) |
| $T_{interface,madeira/metal}$ | K | °C | [9] a calcular |

🟣 Relação matemática complementar para uma fração de energia: $\Delta Q_{contacto}=\eta_{contacto}\Delta Q_{referencia}$, logo $q_{contacto}=\eta_{contacto}q_{referencia}$ para o mesmo intervalo (potências médias). Não é uma nova fórmula física. A identificação da referência exige (U) ou (U2).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\eta_{contacto}$ | — | — | 0,35 ✅ (8) |
| $\Delta Q_{referencia}$ | J | J | [6] sob (U); perda total desconhecida sob (U2) |
| $\Delta Q_{contacto}$ | J | J | A calcular em [8] |
| $q_{referencia}$ | W | W | [5] sob (U); perda total desconhecida sob (U2) |
| $q_{contacto}$ | W | W | [8] a calcular |
| $\Delta t$ | s | s | 20 min × 60 (5) |

## 5. Tabelas por objeto e conversões

### Cubo

| Grandeza | Símbolo | Dado e referência | Operação | Valor final |
|---|---|---|---|---|
| Área total | $A_{superficial,total,cubo}$ | 0,30 m² (2) | — | 0,30 m² |
| Área de uma face | $A_{face,cubo}$ | 6 faces iguais | 0,30/6 | [1] a calcular |
| Área radiativa | $A_{superficial,exposta,cubo}$ | 5 faces (Z) | 5 × [1] | [2] a calcular |
| Temperatura | $T_{cubo}$ | 40 °C (1) | 40+273,15 | [3] a calcular |
| Emissividade | $\varepsilon_{cubo}$ | 0,75 (3) | — | 0,75 |

### Vizinhança

| Grandeza | Símbolo | Dado e referência | Operação | Valor final |
|---|---|---|---|---|
| Temperatura radiativa | $T_{viz}$ | 23 °C (4), (Y) | 23+273,15 | [4] a calcular |
| Intervalo de tempo | $\Delta t$ | 20 min (5) | 20 × 60 | 1200 s |

### Tábua de madeira

| Grandeza | Símbolo | Dado e referência | Operação | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_{madeira}$ | 2,5 cm (6) | 2,5/100 | 0,025 m |
| Condutividade | $k_{madeira}$ | 0,13 (7) | — | 0,13 W/(m·K) |
| Área transversal | $A_{madeira,transversal}$ | Área de contacto (Z) | Usar [1] | A calcular |
| Resistência | $R_{cond,madeira}$ | — | $\Delta x/(kA)$ | [7] a calcular |
| Fração de calor | $\eta_{contacto}$ | 35% (8) | 35/100 | 0,35 |

### Mesa de metal e interface

| Grandeza | Símbolo | Dado e referência | Operação | Valor final |
|---|---|---|---|---|
| Temperatura da mesa | $T_{mesa}$ | Não fornecida | — | Indeterminada |
| Temperatura superior da madeira | $T_{superior,madeira}$ | (1), (V) | Contacto ideal | 40 °C, por hipótese |
| Temperatura inferior da madeira | $T_{interface,madeira/metal}$ | Alínea c) | $T_{superior}-qR$ | [9] a calcular |

## 6. Resolução — alínea a)

### 🟧 [1] Área de uma face

Relação geométrica: $A_{superficial,total,cubo}=6A_{face,cubo}$.

| Símbolo | Valor e origem |
|---|---|
| $A_{superficial,total,cubo}$ | 0,30 m² ✅ (2) |
| 6 | Número de faces iguais de um cubo |
| $A_{face,cubo}$ | [1] a calcular |

$$A_{face,cubo}=\frac{0,30\,m^2}{6}=\boxed{0,05\,m^2}$$

Usaremos [1] para a área de contacto na alínea b) e para calcular [2].

### 🟧 [2] Área superficial exposta à radiação

Relação geométrica (Z): $A_{superficial,exposta,cubo}=5A_{face,cubo}$.

| Símbolo | Valor e origem |
|---|---|
| 5 | Cinco faces expostas; face inferior em contacto (Z) |
| $A_{face,cubo}$ | 0,05 m² [1] |
| $A_{superficial,exposta,cubo}$ | [2] a calcular |

$$A_{superficial,exposta,cubo}=5\times0,05\,m^2=\boxed{0,25\,m^2}$$

A área superficial total continua a ser 0,30 m²; apenas a área de troca radiativa para o ambiente é 0,25 m².

### 🟧 [3] Temperatura absoluta do cubo

Conversão de escala: $T(K)=t({}^\circ C)+273,15$.

| Símbolo | Valor e origem |
|---|---|
| $t_{cubo}$ | 40 °C ✅ (1) |
| 273,15 | Deslocamento entre escalas |
| $T_{cubo}$ | [3] a calcular |

$$T_{cubo}=40+273,15=\boxed{313,15\,K}$$

### 🟧 [4] Temperatura absoluta da vizinhança

Conversão de escala: $T(K)=t({}^\circ C)+273,15$.

| Símbolo | Valor e origem |
|---|---|
| $t_{viz}$ | 23 °C ✅ (4), (Y) |
| 273,15 | Deslocamento entre escalas |
| $T_{viz}$ | [4] a calcular |

$$T_{viz}=23+273,15=\boxed{296,15\,K}$$

**Porquê Kelvin?** A fórmula exige $T_{cubo}^4-T_{viz}^4$, não uma diferença simples $\Delta T$. A conversão é obrigatória antes das potências.

### 🟧 [5] Potência térmica líquida perdida por radiação

✅ Fórmula original, formulário, p. 2:

$$q=\varepsilon\sigma A(T_f^4-T_{viz}^4)$$

| Símbolo | Valor e origem |
|---|---|
| $q_{perdida,rad,cubo}$ | [5] a calcular |
| $\varepsilon_{cubo}$ | 0,75 ✅ (3) |
| $\sigma$ | $5,6697\times10^{-8}\,W/(m^2\cdot K^4)$, formulário |
| $A_{superficial,exposta,cubo}$ | 0,25 m² [2] |
| $T_{cubo}$ | 313,15 K [3], (X) |
| $T_{viz}$ | 296,15 K [4], (Y) |

$$q_{perdida,rad,cubo}=\varepsilon_{cubo}\sigma A_{superficial,exposta,cubo}(T_{cubo}^4-T_{viz}^4)$$

$$q_{perdida,rad,cubo}=0,75\times5,6697\times10^{-8}\frac{W}{m^2K^4}\times0,25\,m^2\times[(313,15\,K)^4-(296,15\,K)^4]$$

$$313,15^4=9,616336769\times10^9$$

$$296,15^4=7,692135890\times10^9$$

$$T_{cubo}^4-T_{viz}^4=1,924200879\times10^9\,K^4$$

$$\boxed{q_{perdida,rad,cubo}=20,455578237\,W\approx20,46\,W}$$

É a potência líquida perdida por radiação nas condições iniciais, considerada constante sob (X). Usaremos [5] em [6].

### 🟧 [6] Quantidade de calor perdido em 20 minutos

✅ Fórmula original, formulário, p. 2:

$$q=\frac{\Delta Q}{\Delta t}\quad\Longrightarrow\quad \Delta Q=q\Delta t$$

| Símbolo | Valor e origem |
|---|---|
| $q_{perdida,rad,cubo}$ | 20,455578237 W [5], (X) |
| $\Delta t$ | 20 min × 60 s/min = 1200 s ✅ (5) |
| $\Delta Q_{perdida,rad,cubo}$ | [6] a calcular |

$$\Delta Q_{perdida,rad,cubo}=20,455578237\frac{J}{s}\times1200\,s$$

$$\boxed{\Delta Q_{perdida,rad,cubo}=24546,69\,J\approx24,55\,kJ}$$

**Resposta a): aproximadamente 24,55 kJ**, por radiação das cinco faces, sob (X)–(W). Não é necessariamente o calor total perdido pelo cubo. Sem a evolução de temperatura e os dados de convecção, não existe resultado exato. Não foi fornecida resposta oficial desta versão.

## 7. Resolução — alínea b)

### 🟧 [7] Resistência térmica por condução da tábua

✅ Fórmula original, formulário, p. 2:

$$R=\frac{\Delta x}{kA}$$

| Símbolo | Valor e origem |
|---|---|
| $\Delta x_{madeira}$ | 2,5 cm / 100 = 0,025 m ✅ (6) |
| $k_{madeira}$ | 0,13 W/(m·K) ✅ (7) |
| $A_{madeira,transversal}$ | 0,05 m² [1], (Z) |
| $R_{cond,madeira}$ | [7] a calcular |

$$R_{cond,madeira}=\frac{0,025\,m}{0,13\frac{W}{m\cdot K}\times0,05\,m^2}$$

$$R_{cond,madeira}=\frac{0,025}{0,0065}\frac{K}{W}$$

$$\boxed{R_{cond,madeira}=3,846153846\,K/W\approx3,85\,K/W}$$

**Resposta b): 3,85 K/W**, para condução unidimensional através da área de contacto de uma face. Não inclui resistência da mesa nem das interfaces. Não foi fornecida resposta oficial.

## 8. Resolução — alínea c)

### 🟧 [8] Potência por contacto — interpretação de trabalho (U)

O enunciado indica 35% de calor transferido exclusivamente por contacto. A quantidade de calor deve ser distinguida da potência. A mesma transferência que sai do cubo entra na madeira (em módulo, sem acumulação na interface).

🟣 Relação matemática complementar:

$$\Delta Q_{recebida,cond,madeira}=\eta_{contacto}\Delta Q_{referencia}$$

✅ Fórmula original, formulário, p. 2: $q=\Delta Q/\Delta t$.

Dividindo a igualdade pelo mesmo intervalo de tempo, obtemos:

$$q_{recebida,cond,madeira}=\eta_{contacto}q_{referencia}$$

| Símbolo | Valor e origem |
|---|---|
| $\eta_{contacto}$ | 35/100 = 0,35 ✅ (8) |
| $\Delta Q_{referencia}$ | 24546,693884 J [6], **apenas sob (U)** |
| $q_{referencia}$ | 20,455578237 W [5], **apenas sob (U)** |
| $\Delta t$ | 1200 s (5) |
| $\Delta Q_{recebida,cond,madeira}$ | A calcular |
| $q_{recebida,cond,madeira}$ | [8] a calcular |

$$\Delta Q_{recebida,cond,madeira}=0,35\times24546,693884\,J=8591,342859\,J$$

$$q_{recebida,cond,madeira}=\frac{8591,342859\,J}{1200\,s}=7,159452383\,W$$

Sob (V), sem perdas laterais nem acumulação de energia na madeira, a potência que entra na madeira é igual à que atravessa a madeira:

$$\boxed{q_{cond,madeira}=7,159452383\,W\approx7,16\,W}$$

É uma potência condicionada à interpretação (U); não é consequência obrigatória de «35% do calor do cubo».

### 🟧 [9] Temperatura na interface madeira/metal

✅ Fórmulas originais, formulário, p. 2:

$$q=kA\frac{\Delta T}{\Delta x}\qquad R=\frac{\Delta x}{kA}$$

🔵 Dedução: $q=\Delta T/R$, de onde $\Delta T=qR$. Sob (V):

$$\Delta T=T_{superior,madeira}-T_{interface,madeira/metal}$$

$$T_{interface,madeira/metal}=T_{superior,madeira}-q_{cond,madeira}R_{cond,madeira}$$

| Símbolo | Valor e origem |
|---|---|
| $k_{madeira}$ | 0,13 W/(m·K) (7), incorporado em R |
| $A_{madeira,transversal}$ | 0,05 m² [1], incorporado em R |
| $\Delta x_{madeira}$ | 0,025 m (6), incorporado em R |
| $q_{cond,madeira}$ | 7,159452383 W [8], sob (U), (V) |
| $R_{cond,madeira}$ | 3,846153846 K/W [7] |
| $T_{superior,madeira}$ | 40 °C, (1), (V) |
| $\Delta T$ | A calcular |
| $T_{interface,madeira/metal}$ | [9] a calcular |

$$\Delta T=7,159452383\,W\times3,846153846\frac{K}{W}=27,536355319\,K$$

Uma diferença em kelvin tem o mesmo valor numérico em graus Celsius. Assim:

$$T_{interface,madeira/metal}=40\,{}^\circ C-27,536355319\,{}^\circ C$$

$$\boxed{T_{interface,madeira/metal}\approx12,46\,{}^\circ C}$$

**Resposta c), interpretação (U): 12,46 °C, resultado algébrico condicionado**, inferior à temperatura ambiente de 23 °C. Não é uma previsão fisicamente garantida; se a mesa estiver inicialmente à temperatura ambiente e não existir fonte fria, o resultado é incompatível com a situação estacionária passiva descrita. Não há resposta oficial para comparação.

### Leitura alternativa (U2): 35% da perda total do cubo

Se os 35% incidirem sobre a perda total e os restantes 65% forem exclusivamente radiação, então:

$$q_{perdida,cond,cubo}=0,35q_{perdida,total,cubo}$$

$$q_{perdida,rad,cubo}=0,65q_{perdida,total,cubo}$$

Dividindo as duas expressões:

$$q_{cond,madeira}=\frac{0,35}{0,65}q_{perdida,rad,cubo}$$

| Símbolo | Valor e origem |
|---|---|
| 0,35 | Fração de condução (8) |
| 0,65 | Fração radiativa, apenas sob (U2) |
| $q_{perdida,rad,cubo}$ | 20,455578237 W [5] |
| $q_{cond,madeira}$ | A calcular, alternativa [8] |
| $R_{cond,madeira}$ | 3,846153846 K/W [7] |
| $T_{superior,madeira}$ | 40 °C, (V) |
| $T_{interface,madeira/metal}$ | A calcular, alternativa [9] |

$$q_{cond,madeira}=\frac{0,35}{0,65}\times20,455578237\,W=11,014542128\,W$$

$$T_{interface,madeira/metal}=40-(11,014542128\times3,846153846)=\boxed{-2,36\,{}^\circ C}$$

Também este resultado é meramente algébrico e exigiria condições de fronteira não dadas (por exemplo, uma mesa fria mantida a essa temperatura). A leitura literal dos 35% é a fração da perda total; sem excluir outras perdas e sem conhecer as condições térmicas da mesa, **não há uma temperatura de interface única rigorosamente determinável**. Não se deve apresentar nenhuma das leituras como solução oficial.

## 9. Verificação e interpretação

| Verificação | Resultado |
|---|---|
| Área | 0,25 + 0,05 = 0,30 m²; não há contagem dupla das faces. |
| Radiação | $[q]=W/(m^2K^4)\times m^2\times K^4=W$; sentido inicial cubo → ambiente. |
| Quantidade de calor | $[\Delta Q]=W\cdot s=J$. |
| Resistência | $[R]=m/[W/(mK)\cdot m^2]=K/W$. |
| Queda térmica | $[qR]=W\cdot K/W=K$. |
| Interface | Temperaturas condicionadas abaixo dos 23 °C do ambiente; é necessário conhecer a condição da mesa. |

Se ambas as faces da madeira estivessem entre 23 e 40 °C, a potência conduzida máxima sob (V) seria $(40-23)/3,846153846=4,42\,W$. Tanto 7,16 W como 11,01 W excedem esse limite. Isto evidencia o problema físico sob a condição adicional de mesa não inferior ao ambiente, não um erro aritmético. Não é legítimo forçar a temperatura da mesa a 23 °C nem inventar um mecanismo de arrefecimento.

## 10. Resumo para o exame

**Matéria?** Radiação («emissividade»), condução («condutividade», «espessura»), energia num intervalo («durante 20 minutos»), percentagem («35%»).

**Fórmulas?** Originais na p. 2 do formulário: $q=\varepsilon\sigma A(T_f^4-T_{viz}^4)$, $q=\Delta Q/\Delta t$, $R=\Delta x/(kA)$, $q=kA\Delta T/\Delta x$. Deduzida: $T_{interface}=T_{superior}-qR$.

**Hipóteses?** (X)–(W) para a radiação; (Z), (V) para a resistência e condução; (U) ou (U2) para interpretar a percentagem. Não há regime estacionário global garantido.

| Alínea | Resposta | Condição |
|---|---|---|
| a) | 24,55 kJ | Aproximação radiativa, cinco faces e temperatura constante |
| b) | 3,85 K/W | Madeira, área de uma face e condução unidimensional |
| c) | 12,46 °C | Apenas se 35% da energia da alínea a) for a referência (U) |
| c), leitura alternativa | −2,36 °C | 35% da perda total, restantes 65% radiativos (U2) |

**O que memorizar?** Distinguir área total, área superficial exposta e área transversal. Converter temperaturas absolutas para K antes das potências de quarta ordem. Calor é energia (J); potência térmica é energia por tempo (W). A percentagem aplica-se à grandeza de referência correta. Nunca confundir regime estacionário com a mera informação de uma temperatura inicial.
