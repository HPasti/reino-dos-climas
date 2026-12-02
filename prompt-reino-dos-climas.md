# PROMPT COMPLETO — REINO DOS CLIMAS

> Use este texto como prompt para gerar o jogo. As partes marcadas com **[EDITÁVEL]** são as mais fáceis de mudar para a versão final.

---

## 1. Visão geral

Crie um jogo educativo de navegador chamado **Reino dos Climas**: uma aventura de ação vista de cima (top-down), no gênero de exploração com espada, ilhas, inimigos, chefes e desafios. O jogo ensina **Meteorologia** para estudantes do Ensino Fundamental II, com uma região especial inspirada no **Espírito Santo (ES)**.

Os personagens, lugares, criaturas e a arte são originais. O jogo segue o gênero de aventura de ação, mas não copia nomes, personagens, músicas, mapas ou visual de nenhum jogo existente.

**Objetivo pedagógico:** fazer o estudante entender tempo e clima, elementos e instrumentos meteorológicos, ciclo da água e nuvens, temperatura e massas de ar, El Niño e La Niña, eventos extremos, prevenção de desastres e a meteorologia no Espírito Santo. Cada pergunta tem uma razão para existir dentro da história, e todo erro vem acompanhado de uma explicação.

**Idioma:** todo o jogo em português do Brasil.

---

## 2. Requisitos técnicos

- Um único arquivo **HTML** com CSS e JavaScript embutidos, sem bibliotecas externas e sem imagens externas. Todo o cenário e os personagens são desenhados por código no `<canvas>`.
- Fontes do Google Fonts: **Fredoka** (títulos, botões, textos do jogo) e **Nunito** (textos longos, perguntas e explicações).
- **Tela de jogo:** resolução lógica de 320×240 (4:3), desenhada em alta resolução (escala 3, canvas de 960×720), com suavização ligada. A tela se ajusta ao tamanho da janela mantendo a proporção.
- **Mapa em blocos (tiles)** de 16×16 px lógicos. A câmera segue o jogador com suavização e para nas bordas do mapa.
- O jogo roda a 60 quadros por segundo com `requestAnimationFrame`, com limite de passo de tempo para não "pular" em quedas de desempenho.
- Funciona em computador (teclado) e em celular/tablet (controles de toque na tela).
- Os sons são gerados por código com Web Audio API: efeitos e músicas curtas em laço, originais.
- **Progresso salvo no navegador** (localStorage), com botão Continuar na tela inicial.
- **Banco de perguntas editável** por uma área do administrador (ver seção 14).

---

## 3. História

**Aetheria** é um reino de ilhas flutuantes suspensas entre as nuvens. Os ventos guiavam barcos pelos céus e as chuvas alimentavam florestas encantadas.

O equilíbrio era protegido por cinco **Pedras Elementais**: Pedra dos Ventos, Pedra das Águas, Pedra das Temperaturas, Pedra das Tempestades e Pedra do Equilíbrio Climático. A **Ordem dos Guardiões do Clima** cuidava delas.

O feiticeiro **Malgron** rompeu o selo das pedras e corrompeu os Guardiões de cada ilha. Chuvas sem fim, secas devastadoras e tempestades mágicas começaram a castigar Aetheria. Uma profecia anuncia um novo guardião, capaz de vencer o caos com **conhecimento**: o jogador.

**Introdução (4 telas, com botões Continuar e Pular):**
1. *Aetheria:* "Há milhares de anos existia AETHERIA, um reino de ilhas flutuantes suspensas entre as nuvens. Os ventos guiavam barcos pelos céus e as chuvas alimentavam florestas encantadas."
2. *As Pedras Elementais:* "O equilíbrio do reino era protegido por cinco Pedras Elementais: dos Ventos, das Águas, das Temperaturas, das Tempestades e do Equilíbrio Climático. A Ordem dos Guardiões do Clima cuidava delas."
3. *A sombra de Malgron:* "Mas o feiticeiro Malgron rompeu o selo das pedras e corrompeu os Guardiões de cada ilha. Chuvas sem fim, secas devastadoras e tempestades mágicas começaram a castigar Aetheria."
4. *A profecia:* "Uma antiga profecia anunciou que surgiria um novo guardião, capaz de vencer o caos com CONHECIMENTO. A Academia de Aetheria está à espera dessa pessoa. E essa pessoa é você!"

---

## 4. Telas e fluxo

1. **Tela inicial:** logotipo "Reino dos Climas" (texto grande em degradê dourado, "dos" menor em azul-claro), subtítulo "Uma aventura pelos mistérios da Meteorologia". Ao fundo, o mapa da Academia passeando devagar. Botões: **Novo jogo**, **Continuar** (só se houver progresso salvo), **Como jogar** e **Administrador** (só para quem pode editar). Frase: "Explore cinco ilhas flutuantes, vença os Totens do Saber e recupere as Pedras Elementais. Inclui as Terras Capixabas, inspiradas no Espírito Santo."
2. **Como jogar:** controles de teclado, controles de toque e resumo da missão.
3. **Introdução** (4 telas da seção 3).
4. **Criação do personagem** (seção 5).
5. **Academia de Aetheria** (ilha central).
6. **Ilhas** (5), cada uma com **arena do Guardião**.
7. **Torre de Malgron** (batalha final).
8. **Tela final** com certificado.

Elementos sempre visíveis durante o jogo: barra superior (HUD) e os botões **Som** e **Menu** no topo central.

---

## 5. Criação do personagem

- **Nome:** campo de texto (até 14 caracteres). Sem nome, o jogo usa "Aventureiro".
- **Classe** (cada uma com uma vantagem):
  - **Guerreiro(a):** espada com dano dobrado e 1 coração extra (4 corações).
  - **Mago(a):** em vez da espada, lança orbes de vento mágico à distância.
  - **Explorador(a):** corre 28% mais rápido e encontra mais cristais.
  - **Cientista:** dicas do Nimbus de graça nos desafios.
- **Aparência:** 7 cores de roupa, 7 cores de cabelo, 4 estilos de cabelo (Curto, Longo, Trança, Cacheado) e 5 tons de pele.
- **Prévia** grande do personagem, com botão **Girar** para ver as 4 direções.
- Cada classe tem um acessório visível: Mago com chapéu pontudo roxo e manto; Explorador com chapéu de aba e mochila; Cientista com óculos de proteção e jaleco branco; Guerreiro com faixa vermelha na cabeça e escudo.

---

## 6. Controles

**Teclado:**
- Setas ou WASD: andar (8 direções, o personagem olha para 4 direções)
- Espaço ou J: espada. Se houver alguém ou algo interativo à frente, fala ou ativa.
- E, K ou Enter: falar, ler placas e ativar totens.
- Esc ou I: menu e inventário.
- M: ligar e desligar o som.
- Nos desafios: teclas 1 a 4 (ou A a D) escolhem a alternativa.

**Toque (celular e tablet):** direcional circular no canto inferior esquerdo; botões **Espada** e **Falar** no canto inferior direito. Tocar na caixa de diálogo avança o texto.

---

## 7. Personagens

- **Jogador:** criado pelo estudante.
- **Nimbus:** pequena nuvem cúmulo com olhos e bochechas rosadas que segue o jogador. Mostra balões de fala curtos ("Faltam 2 totens!", "O escudo caiu! Ataque agora!") e dá dicas nos desafios.
- **Mestra Elara:** guardiã da Academia (roupa azul-esverdeada, cabelo branco longo, chapéu de mago e cajado com cristal brilhante). Explica a missão e orienta o próximo destino.
- **Mestre Borin:** inventor de instrumentos (barba branca, óculos de cientista). Tem uma oficina-loja.
- **Aprendiz Tito:** estudante da Academia que conta uma curiosidade aleatória a cada conversa.
- **Um personagem de missão em cada ilha** (falas na seção 9).
- **Guardiões corrompidos:** Ventus (grifo), Nymara (serpente aquática), Solária (fênix), Tormentus (dragão), Floran (cervo encantado).
- **Malgron:** feiticeiro de capuz roxo com olhos brilhantes cor-de-rosa e cajado com orbe mágico.

**Falas da Mestra Elara no primeiro encontro:**
- "Seja bem-vindo à Academia de Aetheria, {nome}! Eu sou a Mestra Elara."
- "Malgron rompeu o selo das cinco Pedras Elementais e corrompeu os Guardiões. Sem as pedras, o tempo e o clima de Aetheria enlouqueceram."
- "Em cada ilha há três Totens do Saber. Responda aos desafios deles e o Portão do Guardião vai se abrir."
- "Os Guardiões estão envolvidos por um escudo sombrio. Espada nenhuma o atravessa... mas o conhecimento, sim! Na arena, use o Cristal da Sabedoria."
- "Comece por Aeron, o Reino dos Ventos. O portal fica a leste daqui."
- Nimbus: "Oi! Eu sou o Nimbus, uma nuvenzinha do tipo cúmulo. Vou com você! Se precisar, peço dicas nos desafios."

Depois, Elara informa quantas pedras já foram recuperadas e o próximo destino, e lembra que o Borin vende itens. Com as 5 pedras: "As cinco pedras estão reunidas! A barreira da Torre de Malgron, ao norte, se desfez. Vá, {nome}!"

---

## 8. Academia de Aetheria (ilha central)

Mapa de 40×32 blocos, ilha flutuante sem inimigos, com música calma. **Visual inspirado em uma ilustração de ilha flutuante mágica, ensolarada e dourada:**
- Céu azul-turquesa com nuvens creme fofas e luz dourada. Ao longe, no canto superior direito do céu, a **silhueta da Torre de Malgron** numa ilhota escura, com redemoinho roxo e raios.
- **Praça central** circular com pavimento de pedras claras, anéis decorativos e uma **fonte** de pedra com borda dourada, água azul-turquesa animada, jatos e um cristal no topo. O jogador começa logo abaixo da fonte.
- **Academia (observatório)** ao norte da praça: prédio de pedra clara com colunas, janelas em arco iluminadas, estandartes azul-esverdeados com emblema dourado, trepadeiras, escadaria, porta de madeira em arco e uma **grande cúpula de vidro** com uma **esfera armilar dourada** girando dentro e sol laranja brilhante no centro. A Mestra Elara fica na porta.
- **Oficina do Borin:** chalé de telhado de telhas verdes, paredes de enxaimel, janelas amareladas, chaminé com fumaça e uma engrenagem dourada girando. Borin fica à frente.
- **Barraca de instrumentos** ao lado da oficina: toldo listrado creme e verde-água, luneta de latão, termômetro alto, globo de vidro com uma nuvem dentro, anemômetro girando e livros. Ao interagir, explica os instrumentos:
  - "Termômetro: mede a temperatura do ar, em °C. Fica num abrigo branco e ventilado, longe do sol direto."
  - "Pluviômetro: mede a chuva em milímetros. 1 mm é igual a 1 litro de água por metro quadrado."
  - "Anemômetro: mede a velocidade do vento. A biruta e o cata-vento mostram a direção."
  - "Barômetro: mede a pressão atmosférica, em hPa. Higrômetro: mede a umidade relativa do ar, em %."
- **Cinco portais** ao redor da praça, um para cada ilha: **arcos de pedra clara** com detalhe dourado, um **cristal na cor da ilha** no topo e um **redemoinho brilhante** dentro do arco, com partículas subindo. Acima, uma etiqueta com o nome da ilha (✓ quando a pedra já foi recuperada). Portais bloqueados ficam escuros, com correntes e cadeado. Posições: Aeron a leste, Aquaria a sudeste, Ignis ao sul, Tempestia a sudoeste e Verdantis a oeste.
- **Torre de Malgron** ao norte, ligada por caminho de pedra e ponte de madeira sobre o céu: castelo escuro de torres pontiagudas, janelas cor-de-rosa brilhantes e redemoinho de nuvens roxas com raios. Uma **barreira roxa** a envolve até o jogador ter as 5 pedras.
- Decoração: dois chalés de telhado verde com floreiras lilás (um com toldo listrado), uma **árvore grande** com lanternas penduradas, **lampiões acesos** pelos caminhos, árvores verde-amareladas e **árvores de flores lilás**, arbustos com flores lilás, canteiros de flores, uma placa com os controles e o Aprendiz Tito.
- **Bordas da ilha:** a parte de baixo é de rocha clara e irregular com musgo e trepadeiras penduradas, sombra projetada no céu e **cachoeiras** caindo das bordas.

**Progressão:** só o portal de Aeron começa aberto. Cada pedra recuperada abre o portal da ilha seguinte. Ilhas já vencidas podem ser visitadas de novo.

---

## 9. As cinco ilhas

Cada ilha é um mapa de 44×34 blocos, gerado a partir de uma semente fixa (sempre igual), com formato orgânico de ilha flutuante. Cada uma tem:
- Um **portal de retorno** à Academia (arco de pedra com redemoinho claro) e dois lampiões na chegada.
- O **personagem da missão** perto da chegada.
- **3 Totens do Saber** espalhados, ligados por caminhos de pedra (pontes de madeira sobre água ou sobre o céu).
- O **Portão do Guardião** ao norte: arco de pedra com 3 gemas que acendem conforme os totens são ativados. Fechado: porta de madeira. Aberto: passagem roxa com brilho.
- Inimigos, vegetação, clima e cores próprios, além das cachoeiras nas bordas.

| Ilha | Tema | Visual | Clima visual | Inimigos | Extras |
|---|---|---|---|---|---|
| 1. **Aeron** — O Reino dos Ventos | Tempo e clima, elementos e instrumentos | Grama verde-clara, céu azul-claro | Rajadas de vento cruzando a tela | **Sylph** (espírito do vento que voa em zigue-zague) | Moinhos de vento girando |
| 2. **Aquaria** — O Reino das Águas | Ciclo da água, nuvens e chuva | Verde-água, muitos lagos | Garoa | **Aquon** (gosma azul que pula no jogador) | 9 lagos com pontes |
| 3. **Ignis** — O Reino do Calor | Temperatura, sensação térmica, massas de ar | Areia alaranjada, cactos, pedras avermelhadas, céu de pôr do sol | Brasas subindo, tom quente | **Ignix** (chama que atira bolas de fogo) | Poças de **lava** que tiram vida; cristais de fogo |
| 4. **Tempestia** — O Reino das Tormentas | El Niño, La Niña, eventos extremos e prevenção | Tons cinza-esverdeados, pinheiros escuros, céu tempestuoso | Chuva forte, relâmpagos que clareiam a tela, trovões | **Voltrix** (bola elétrica que treme e avança como um raio) | Música mais tensa |
| 5. **Verdantis** — Terras Capixabas | Meteorologia no Espírito Santo, agricultura, mudanças climáticas | Verde intenso, cafezais em fileiras com frutos vermelhos, pedras de granito | Folhas caindo | **Lodo** (criatura de lama da erosão) e Sylph | Placa: "Terras Capixabas. Uma região de Verdantis inspirada nas paisagens do Espírito Santo: cafezais, serras com neblina e o vale do Rio Doce." |

**Personagens e falas de cada ilha:**

**Aeron — Sentinela Aerin**
- "Aventureiro, que bom que você chegou! Ventos furiosos derrubaram nossas pontes e o Guardião Ventus perdeu o controle."
- "Missão 01: O Segredo dos Ventos. Ative os três Totens do Saber desta ilha e o Portão do Guardião vai se abrir."
- "Cuidado com os Sylphs, espíritos do vento que Malgron espalhou por aí. Um golpe de espada os acalma."
- Depois da pedra: "Os ventos voltaram a soprar em harmonia. A Ordem agradece, guardião!"
- Guardião ao entrar: "GRRAAH! Os ventos agora obedecem a Malgron! Ninguém atravessa os céus de Aeron!"
- Guardião purificado: "A névoa sombria se foi... Eu sou Ventus. Malgron usou minha força para bagunçar a pressão do ar. Leve a Pedra dos Ventos, jovem guardião."

**Aquaria — Pescadora Iara**
- "Os lagos de Aquaria ora transbordam, ora secam de uma hora para outra. O ciclo da água ficou desregulado!"
- "Missão 02: O Caminho da Gota. Os totens guardam os segredos da evaporação, da condensação e da chuva."
- "Os Aquons, espíritos da água, estão agitados. Eles pulam em cima de quem chega perto!"
- Depois da pedra: "Os rios voltaram ao normal. A água evapora, condensa e cai de novo, como deve ser!"
- Guardião ao entrar: "Sssss... Eu decido quando chove e quando seca. A água é minha!"
- Guardião purificado: "Sssim... agora enxergo com clareza. A água precisa circular: evaporar, condensar e cair. Leve a Pedra das Águas."

**Ignis — Ferreira Brasa**
- "Ufa, que calor! Desde que Malgron chegou, Ignis enfrenta uma onda de calor atrás da outra."
- "Missão 03: O Termômetro Perdido. Resolva os totens e descubra como a temperatura funciona."
- "E não pise na lava! Os Ignix também cospem bolas de fogo. Ataque quando eles pararem."
- Depois da pedra: "O calor voltou ao normal. Agora dá até para trabalhar na forja sem derreter!"
- Guardião ao entrar: "Queimem, queimem! O sol de Malgron nunca vai se pôr sobre Ignis!"
- Guardião purificado: "Minhas chamas voltam a aquecer, e não a queimar. Leve a Pedra das Temperaturas e lembre-se: calor demais também é um risco."

**Tempestia — Capitã Nívea**
- "Atenção! Tempestia está em alerta máximo: chuva intensa, raios e encostas instáveis."
- "Missão 04: Alerta Vermelho. Os totens explicam o El Niño, a La Niña e como proteger a população."
- "Os Voltrix avançam rápidos como raios. Desvie quando eles tremerem e contra-ataque!"
- Depois da pedra: "O alerta foi suspenso. Prevenção e informação salvam vidas!"
- Guardião ao entrar: "RRROOAR! Meus raios vão rachar cada encosta desta ilha!"
- Guardião purificado: "Tempestades fazem parte da natureza. O desastre acontece quando falta prevenção. Leve a Pedra das Tempestades."

**Verdantis — Seu Joaquim, cafeicultor**
- "Seja bem-vindo às Terras Capixabas, a região de Verdantis inspirada no Espírito Santo!"
- "Aqui tem cafezal, montanha com neblina e rio que às vezes transborda. Os acontecimentos citados nos totens aconteceram de verdade no ES."
- "Missão 05: Guardiões do Equilíbrio. Visite a Vila dos Cafezais, as Montanhas de Neblina e o Vale dos Rios."
- "E cuidado com os Lodos: criaturas da erosão que aparecem onde a terra fica sem proteção."
- Depois da pedra: "O cafezal floresceu de novo! Chuva na medida certa é tudo que o agricultor pede."
- Guardião ao entrar: "A floresta não confia mais nos humanos! Malgron me mostrou o que vocês fizeram com ela!"
- Guardião purificado: "Florestas protegem rios, solo e plantações. Cuide delas. A Pedra do Equilíbrio Climático é sua."

Ao chegar a cada ilha pela primeira vez, o Nimbus diz "Fale com [nome do personagem]!".

---

## 10. Mecânicas de jogo

### 10.1 Vida, cristais e itens
- **Corações:** 3 (ou 4 para Guerreiro), cada um dividido em duas metades.
- **Dano:** inimigo ou projétil tira meio coração; contato com chefe ou raio tira 1 coração; erro em desafio tira 1 coração, mas nunca zera a vida.
- Depois de levar dano, o jogador fica piscando e invencível por cerca de 1 segundo e é empurrado para trás.
- **Cristais** (moeda): +10 por totem ativado, +25 por Guardião vencido, além dos que caem de inimigos e arbustos (cristal comum vale 1; cristal rosa vale 5).
- **Corações** também caem de inimigos e arbustos e recuperam 1 coração.
- **Arbustos** podem ser cortados com a espada ou com o orbe do mago.
- **Desmaio:** com a vida zerada, o Nimbus diz "Ai! Você desmaiou... Eu te levei de volta para um lugar seguro. Seus totens e pedras continuam salvos!" e leva o jogador de volta, com vida cheia: para a chegada da ilha, para a frente do portão (se estava na arena) ou para a Academia (se estava na torre).

### 10.2 Combate
- **Espada:** golpe em arco à frente do personagem, com rastro branco. Derruba inimigos, corta arbustos e rebate projéteis.
- **Mago:** orbe brilhante que voa reto. Atinge inimigos, chefes e arbustos.
- **Inimigos:** 2 ou 3 de vida, piscam ao serem atingidos e são empurrados. Quando derrotados, viram partículas e podem soltar cristal ou coração (o Explorador tem mais chance).
- **Comportamento:** o Sylph persegue em zigue-zague; o Aquon pula em direção ao jogador; o Ignix atira bolas de fogo; o Voltrix treme e depois avança em alta velocidade; o Lodo persegue devagar.

### 10.3 Totens do Saber
Obelisco de pedra com uma runa brilhante na cor da ilha e um "?" flutuando. Ao interagir, abre um desafio (seção 11). Se o jogador acerta, o totem fica dourado com um feixe de luz, ele ganha 10 cristais e o Nimbus avisa quantos faltam. Se erra, perde 1 coração, lê a explicação e pode tentar de novo.

### 10.4 Portão do Guardião
- Com totens faltando, o Nimbus avisa: "O portão está selado. Ative mais X Totens do Saber para abri-lo."
- Com os 3 ativados, o portão abre e leva à arena: "O portão está aberto! Lá dentro está [Guardião]. Lembre: o escudo sombrio só se quebra com conhecimento. Use o Cristal da Sabedoria!"

### 10.5 Arena do Guardião
- Plataforma flutuante de piso de pedra com um emblema circular no centro, 4 pilares de pedra e cores da ilha.
- O Guardião fala uma frase de ameaça ao entrar e o Nimbus explica a regra.
- O Guardião é protegido por um **escudo sombrio roxo**: a espada bate e faz faísca, sem causar dano.
- **Cristal da Sabedoria:** pedestal com um cristal azul flutuante na parte de baixo da arena. Ao interagir, abre uma pergunta sorteada do banco daquele Guardião:
  - **Acertou:** o escudo quebra por 8 segundos (7 contra Malgron), o Guardião fica mais lento e o jogador ataca.
  - **Errou:** o Guardião recupera 1 ponto de vida e o cristal recarrega por 2,5 segundos.
- **Vida:** 6 pontos para os Guardiões e 10 para Malgron. A barra inferior mostra nome, vida, "ESCUDO" ou "ATAQUE! Xs".
- **Ataques:**
  - Ventus: 3 rajadas de vento em leque.
  - Nymara: anel de 8 gotas.
  - Solária: 3 bolas de fogo seguidas.
  - Tormentus: dois raios marcados no chão (um onde o jogador está) que caem depois de 0,9 s, mais faíscas.
  - Floran: investida em direção ao jogador e anel de folhas.
  - Malgron: alterna todos os ataques e se teletransporta.
- **Vitória:** o Guardião some em luz e aparece a Pedra Elemental flutuando. Ao pegá-la, o Guardião purificado fala, o jogador ganha 25 cristais, recupera a vida e volta para a Academia, onde o portal seguinte se abre.

### 10.6 Batalha final
Com as 5 pedras, a barreira da Torre de Malgron some. Na arena final (cores roxas e escuras):
- Malgron: "Então você reuniu as cinco pedras... Com elas eu controlaria cada nuvem, cada gota e cada raio de Aetheria!" e "Conhecimento? Hah! Vamos ver se você entende mesmo o clima!"
- Ao vencer, Malgron: "Impossível... a ciência... é mais forte que a minha magia..."
- Nimbus: "Conseguimos, {nome}! As cinco pedras estão brilhando juntas!"
- Elara: "Você restaurou o equilíbrio de Aetheria. Bem-vindo à Ordem dos Guardiões do Clima!"

### 10.7 Oficina do Borin (loja)
Borin: "Ho ho! Sou o Mestre Borin, inventor de instrumentos meteorológicos. Quer ver o que tenho na oficina?"
- **Poção de Orvalho** (15 cristais): restaura todos os corações.
- **Cristal-Coração** (50 cristais): +1 coração máximo, até 2 compras.

### 10.8 Menu e inventário
Mostra o nome e a classe do jogador; as 5 Pedras Elementais (acesas ou apagadas) com o número de totens ativados em cada ilha; as conquistas; e o diário (acertos, erros, aproveitamento em %, cristais e corações). Botões: **Salvar e sair** e **Voltar ao jogo**.

### 10.9 Conquistas
- **Aprendiz:** venceu o primeiro Totem do Saber.
- **Explorador:** recuperou duas Pedras Elementais.
- **Investigador:** acertou 15 desafios científicos.
- **Guardião:** derrotou Malgron e salvou Aetheria.

Cada conquista aparece num aviso no topo da tela, com som.

### 10.10 Tela final e certificado
Título "O equilíbrio voltou a Aetheria" e um texto de encerramento. Abaixo, um **certificado** em estilo pergaminho: "Certificado de Guardião do Clima — A Ordem dos Guardiões do Clima reconhece [NOME]", com a classe, "por recuperar as cinco Pedras Elementais e derrotar Malgron com o poder do conhecimento científico", acertos, cristais e data. Botões: **Continuar explorando** e **Jogar de novo** (apaga o progresso).

---

## 11. Janela de desafio (pergunta)

- **Título:** nome do totem, ou "Cristal da Sabedoria" na arena. Ao lado: ilha e "Desafio X de 3", ou o nome do Guardião.
- **Enunciado** em destaque e **4 alternativas** (A, B, C, D) em ordem embaralhada a cada vez.
- Botão **"Pedir dica ao Nimbus"**: custa 5 cristais (grátis para Cientista) e mostra a dica.
- **Depois de responder:** a alternativa correta fica verde e a escolhida errada fica vermelha. Aparece "Correto!" ou "Ainda não...", seguido da **explicação**. Quando o jogador erra, aparece também: "Você perdeu 1 coração. Releia a explicação: o desafio pode voltar!". Botão **Continuar**.
- **Sons:** melodia de acerto e som grave de erro.

---

## 12. Estilo visual

- **Estilo geral:** desenho vetorial suave e arredondado, colorido e luminoso, com degradês, sombras suaves e brilhos ("glow"). Visual moderno de jogo de aventura em estilo "chibi" (cabeças grandes, olhos com brilho e bochechas rosadas). Sem pixel art.
- **Ilhas flutuantes:** grama com manchas de tons variados e tufos, bordas superiores claras e cantos arredondados. Por baixo, **penhasco de rocha** irregular com estratos, musgo, trepadeiras e sombra projetada. **Cachoeiras** animadas caindo das bordas.
- **Caminhos:** pavimento de pedras arredondadas, como paralelepípedos claros, com rejunte.
- **Água:** azul com reflexo, espuma branca nas margens e ondinhas animadas.
- **Lava:** laranja brilhante com bolhas luminosas.
- **Árvores:** copas redondas de várias esferas com luz no canto superior esquerdo; pinheiros em Tempestia; cactos em Ignis; árvores lilás na Academia.
- **Céu:** degradê na cor do tema, nuvens fofas com movimento em paralaxe e vinheta escura suave nas bordas da tela.
- **Interface (HUD):** corações vetoriais num painel arredondado translúcido no canto superior esquerdo; contador de cristais ao lado; 5 gemas das pedras no canto superior direito; banner arredondado com o nome do local ao entrar; ícone "!" amarelo sobre o que pode ser ativado.
- **Janelas e menus:** painéis de vidro azul-escuro translúcido com bordas arredondadas e brilho sutil; botões em forma de pílula (dourado para a ação principal, azul para as outras); diálogo na parte de baixo da tela com o nome de quem fala numa etiqueta colorida e texto aparecendo letra por letra.
- **Fundo da página:** céu noturno azul-escuro com brilhos suaves.

---

## 13. Som

- Efeitos gerados por código: golpe de espada, corte de arbusto, acerto, dano, cristal, coração, acerto e erro no desafio, fala (bipes curtos), portal, quebra de escudo, raio, fanfarra de vitória e conquista.
- Músicas curtas originais em laço: Academia (calma), ilhas (aventura), Tempestia (tensa), chefes (rápida) e final (triunfal).
- O som só começa depois do primeiro clique e pode ser desligado no botão **Som** ou na tecla M.

---

## 14. Área do administrador (banco de questões)

- Botão **Administrador** na tela inicial, visível **só** para o dono do jogo e quem tem permissão de edição.
- Uma **aba para cada ilha** e uma para **Malgron (final)**.
- **Em cada ilha:**
  - **Totens do Saber:** 3 perguntas fixas, com o nome do totem editável.
  - **Perguntas do Guardião:** lista com botão **Adicionar pergunta** e **Remover** (mínimo de 2).
- **Campos de cada pergunta:** Pergunta, Resposta correta (destacada em verde), 3 Alternativas incorretas, Explicação (aparece depois da resposta) e Dica do Nimbus (opcional).
- **Salvar alterações:** valida antes de salvar e marca em vermelho os campos vazios. As mudanças valem para todos os jogadores a partir da próxima partida, sem apagar o progresso de ninguém.
- **Restaurar perguntas originais:** exige dois cliques para confirmar.
- **Exportar e importar:** gera um texto (JSON) para backup ou para levar a outro computador.
- Avisa quando há alterações não salvas ao fechar.
- **Quando o arquivo é aberto fora da plataforma:** a área aparece só com `#admin` no endereço e salva apenas naquele navegador.

---

## 15. Banco de questões completo (48 perguntas)

Cada pergunta tem 4 alternativas (a primeira é a correta; a ordem é embaralhada na tela), uma explicação e uma dica. **[EDITÁVEL]**

### Ilha 1: Aeron (O Reino dos Ventos) — Pedra dos Ventos

#### Totens do Saber

*Totem 1: Totem da Torre dos Ventos*

**1. Hoje, em Vitória, amanheceu nublado e com garoa. Essa informação descreve...**
- Resposta correta: O tempo atmosférico
- Alternativas incorretas: O clima | A estação do ano | A latitude da cidade
- Explicação: Tempo atmosférico é o estado da atmosfera em um lugar e momento: horas ou poucos dias. Clima é o comportamento médio do tempo ao longo de muitos anos (em geral, 30 anos de observação).
- Dica do Nimbus: A frase fala de HOJE ou de décadas?

*Totem 2: Totem do Moinho Antigo*

**2. Qual destas frases descreve o CLIMA de um lugar?**
- Resposta correta: O litoral capixaba costuma ter verões quentes e chuvosos e invernos mais secos
- Alternativas incorretas: Vai chover às 15h em Linhares | Agora faz 31 °C em Colatina | Ontem à tarde ventou forte em Vila Velha
- Explicação: Clima fala de padrões que se repetem por muitos anos: verões quentes e chuvosos, invernos mais secos. As outras frases falam de um momento específico, ou seja, do tempo.
- Dica do Nimbus: Procure a frase que vale para muitos anos, não para um dia.

*Totem 3: Totem da Ponte das Nuvens*

**3. Qual instrumento mede a PRESSÃO atmosférica?**
- Resposta correta: Barômetro
- Alternativas incorretas: Anemômetro | Pluviômetro | Higrômetro
- Explicação: Barômetro: pressão atmosférica (em hPa). Anemômetro: velocidade do vento. Pluviômetro: quantidade de chuva. Higrômetro: umidade do ar.
- Dica do Nimbus: "Baro" vem do grego e significa peso. O ar também tem peso!

#### Perguntas do Guardião Ventus, o Grifo (Cristal da Sabedoria)

**1. O anemômetro, com suas conchas que giram, mede...**
- Resposta correta: A velocidade do vento
- Alternativas incorretas: A direção do vento | A umidade do ar | A temperatura
- Explicação: O anemômetro mede a velocidade do vento (km/h ou m/s). Quem indica a direção é a biruta ou o cata-vento.
- Dica do Nimbus: Quanto mais rápido as conchas giram...

**2. O vento se forma principalmente por causa de...**
- Resposta correta: Diferenças de pressão atmosférica entre regiões
- Alternativas incorretas: A rotação das nuvens | O movimento das marés | A luz da Lua
- Explicação: O ar se desloca das áreas de alta pressão para as de baixa pressão. Quanto maior a diferença, mais forte o vento.
- Dica do Nimbus: Pense no ar saindo de um balão cheio para o lado de fora.

**3. Qual instrumento indica a DIREÇÃO do vento?**
- Resposta correta: Biruta
- Alternativas incorretas: Termômetro | Barômetro | Pluviômetro
- Explicação: A biruta, aquele cone de pano visto em aeroportos, aponta para onde o vento está indo. O cata-vento também indica a direção.
- Dica do Nimbus: É um cone de pano que balança em aeroportos.

**4. Qual destes NÃO é um elemento meteorológico?**
- Resposta correta: Relevo
- Alternativas incorretas: Temperatura | Umidade do ar | Pressão atmosférica
- Explicação: Relevo é um FATOR climático: ele influencia o clima, mas não é medido na atmosfera. Os elementos são temperatura, umidade, pressão, ventos e precipitação.
- Dica do Nimbus: Qual deles faz parte da superfície da Terra, e não do ar?

**5. O higrômetro é usado para medir...**
- Resposta correta: A umidade do ar
- Alternativas incorretas: A pressão atmosférica | A quantidade de chuva | A radiação do Sol
- Explicação: "Hygros" quer dizer úmido. O higrômetro mede a umidade relativa do ar, em porcentagem.
- Dica do Nimbus: "Hidro" e "higro" lembram água.


### Ilha 2: Aquaria (O Reino das Águas) — Pedra das Águas

#### Totens do Saber

*Totem 1: Totem da Cachoeira*

**1. Quando a água de rios e mares vira vapor por causa do calor do Sol, acontece a...**
- Resposta correta: Evaporação
- Alternativas incorretas: Condensação | Precipitação | Infiltração
- Explicação: Evaporação é a passagem da água líquida para vapor. O calor do Sol é o motor do ciclo da água.
- Dica do Nimbus: A água "vai embora" para o ar como gás.

*Totem 2: Totem do Lago Cristalino*

**2. As nuvens se formam quando o vapor de água...**
- Resposta correta: Esfria e se condensa em gotículas
- Alternativas incorretas: Esquenta e vira gás | Se mistura com fumaça e afunda | Congela dentro do solo
- Explicação: Ao subir, o ar esfria. O vapor se condensa em gotículas (ou cristais de gelo) em volta de partículas minúsculas de poeira e sal: os núcleos de condensação. Milhões delas formam a nuvem.
- Dica do Nimbus: Lembre do copo gelado que fica "suado".

*Totem 3: Totem do Pluviômetro de Pedra*

**3. Um pluviômetro registrou 30 mm de chuva. Isso quer dizer que...**
- Resposta correta: Caíram 30 litros de água em cada metro quadrado
- Alternativas incorretas: Choveu durante 30 minutos | A chuva caiu a 30 km/h | 30% do céu ficou nublado
- Explicação: 1 milímetro de chuva equivale a 1 litro de água por metro quadrado. Então 30 mm = 30 litros em cada m².
- Dica do Nimbus: 1 mm de chuva = 1 litro por m².

#### Perguntas do Guardião Nymara, a Serpente (Cristal da Sabedoria)

**1. Qual nuvem, alta e em forma de torre, está ligada a tempestades, raios e granizo?**
- Resposta correta: Cumulonimbus
- Alternativas incorretas: Cirrus | Stratus | Altocumulus
- Explicação: A cumulonimbus pode passar de 10 km de altura. Dentro dela há correntes de ar fortes que formam raios, granizo e pancadas de chuva.
- Dica do Nimbus: O nome junta "cumulus" (amontoado) e "nimbus" (chuva).

**2. Chuva, granizo e neve são formas de...**
- Resposta correta: Precipitação
- Alternativas incorretas: Evaporação | Transpiração | Condensação
- Explicação: Precipitação é toda água que cai das nuvens até o solo, em estado líquido ou sólido.
- Dica do Nimbus: É o que o pluviômetro mede.

**3. A água que as plantas liberam para a atmosfera pelas folhas se chama...**
- Resposta correta: Transpiração
- Alternativas incorretas: Infiltração | Escoamento | Precipitação
- Explicação: As plantas "transpiram" vapor de água pelas folhas. Florestas devolvem muita umidade ao ar e ajudam a formar chuva.
- Dica do Nimbus: As plantas também "suam".

**4. Quando a chuva cai sobre asfalto e concreto...**
- Resposta correta: A infiltração diminui e a água escorre mais pela superfície
- Alternativas incorretas: A água infiltra mais rápido no solo | A evaporação para totalmente | A água vira granizo
- Explicação: Superfícies impermeáveis impedem a infiltração. A água escorre e se acumula, e por isso cidades muito asfaltadas alagam com mais facilidade.
- Dica do Nimbus: A água consegue atravessar o asfalto?

**5. Nuvens finas, brancas e com aspecto de "fios" ou "penas", bem no alto do céu, são as...**
- Resposta correta: Cirrus
- Alternativas incorretas: Cumulonimbus | Nimbostratus | Stratus
- Explicação: Cirrus ficam muito altas e são formadas por cristais de gelo. Costumam indicar tempo bom, mas podem anunciar mudanças.
- Dica do Nimbus: O nome vem do latim e quer dizer "cacho de cabelo".


### Ilha 3: Ignis (O Reino do Calor) — Pedra das Temperaturas

#### Totens do Saber

*Totem 1: Totem do Abrigo Branco*

**1. Nas estações meteorológicas, o termômetro fica dentro de uma caixa branca e ventilada. Por quê?**
- Resposta correta: Para medir a temperatura do ar sem o efeito do sol direto
- Alternativas incorretas: Para proteger o aparelho contra ladrões | Para aquecer o termômetro | Para medir também a chuva
- Explicação: O abrigo meteorológico é branco para refletir a radiação do Sol e tem frestas para o ar circular. Assim o termômetro mede a temperatura do AR, e não a do sol batendo nele.
- Dica do Nimbus: O que acontece com um termômetro deixado ao sol?

*Totem 2: Totem das Dunas*

**2. Num dia de 32 °C com umidade do ar muito alta, as pessoas sentem ainda mais calor porque...**
- Resposta correta: O suor evapora com mais dificuldade e o corpo se resfria menos
- Alternativas incorretas: O termômetro está errado | O ar úmido tem mais oxigênio | A umidade aumenta a força do Sol
- Explicação: Sensação térmica é a temperatura que o corpo percebe. Com ar muito úmido, o suor evapora devagar e o corpo perde menos calor. O vento faz o contrário: aumenta a sensação de frio.
- Dica do Nimbus: Como o suor ajuda o corpo a esfriar?

*Totem 3: Totem da Cidade de Brasa*

**3. Por que o centro das grandes cidades costuma ser mais quente do que as áreas rurais em volta?**
- Resposta correta: Asfalto e concreto acumulam calor e há pouca vegetação
- Alternativas incorretas: Porque fica mais perto do Sol | Por causa das nuvens que ficam paradas ali | Porque chove mais nas cidades
- Explicação: É a ilha de calor urbana: asfalto, telhados e concreto absorvem calor durante o dia e o liberam à noite. Com pouca vegetação e pouca água evaporando, a cidade esquenta mais.
- Dica do Nimbus: Compare uma praça arborizada com um estacionamento ao meio-dia.

#### Perguntas do Guardião Solária, a Fênix (Cristal da Sabedoria)

**1. Uma onda de calor é...**
- Resposta correta: Um período de vários dias com temperaturas bem acima do normal da região
- Alternativas incorretas: Um único dia quente de verão | Uma corrente marítima quente | Um vento quente que sopra todos os dias do ano
- Explicação: Onda de calor é uma sequência de dias com temperaturas muito acima da média esperada para aquele lugar e época. Exige cuidado com hidratação, idosos e crianças.
- Dica do Nimbus: A palavra "onda" sugere que dura mais de um dia.

**2. A chegada de uma massa de ar polar ao Sudeste do Brasil costuma provocar...**
- Resposta correta: Queda da temperatura
- Alternativas incorretas: Calor intenso | Formação de furacões | Seca imediata
- Explicação: Massas de ar polar são frias e secas. Quando avançam pelo Brasil, fazem a temperatura cair, às vezes de forma brusca.
- Dica do Nimbus: "Polar" lembra o quê?

**3. Quando uma frente fria passa por uma região, é comum ocorrer...**
- Resposta correta: Chuva, mudança na direção do vento e queda da temperatura
- Alternativas incorretas: Céu limpo e calor por várias semanas | Neve no litoral | Terremotos
- Explicação: A frente fria é o encontro de uma massa de ar frio com uma massa de ar quente. O ar quente sobe, forma nuvens e chuva, e depois a temperatura cai.
- Dica do Nimbus: O ar quente é empurrado para cima e...

**4. Por que a umidade do ar muito baixa faz mal à saúde?**
- Resposta correta: Resseca as vias respiratórias, os olhos e a pele
- Alternativas incorretas: Aumenta o oxigênio do ar | Provoca enchentes | Esfria demais o corpo
- Explicação: Com o ar muito seco, nariz, garganta, olhos e pele ressecam e problemas respiratórios pioram. Valores abaixo de 30% já pedem atenção: beba água e evite esforço nas horas mais quentes.
- Dica do Nimbus: Pense no nariz e na garganta em dias muito secos.

**5. Massas de ar são...**
- Resposta correta: Grandes porções de ar com temperatura e umidade parecidas
- Alternativas incorretas: Nuvens muito pesadas | Ventos que giram em círculo | Camadas de poluição
- Explicação: Massas de ar ganham as características da região onde se formam (quente ou fria, úmida ou seca) e as levam quando se deslocam.
- Dica do Nimbus: Imagine um "bloco" gigante de ar.


### Ilha 4: Tempestia (O Reino das Tormentas) — Pedra das Tempestades

#### Totens do Saber

*Totem 1: Totem do Oceano Quente*

**1. O fenômeno El Niño é caracterizado por...**
- Resposta correta: Aquecimento anormal das águas do Oceano Pacífico Equatorial
- Alternativas incorretas: Resfriamento das águas do Oceano Atlântico | Um furacão que atinge o Brasil | Uma massa de ar polar
- Explicação: No El Niño, as águas do Pacífico Equatorial ficam mais quentes que o normal. Isso altera a circulação da atmosfera no planeta inteiro. No Brasil, costuma deixar o Sul mais chuvoso e o Norte e o Nordeste mais secos.
- Dica do Nimbus: "El Niño" se refere a um oceano mais quente.

*Totem 2: Totem do Oceano Frio*

**2. E a La Niña é caracterizada por...**
- Resposta correta: Resfriamento anormal das águas do Oceano Pacífico Equatorial
- Alternativas incorretas: Aquecimento das águas do Pacífico | Uma tempestade de areia | Uma chuva de granizo
- Explicação: Na La Niña, o Pacífico Equatorial fica mais frio que o normal. Os efeitos costumam ser o oposto do El Niño: Sul do Brasil mais seco, Norte e Nordeste com mais chuva.
- Dica do Nimbus: É a "irmã oposta" do El Niño.

*Totem 3: Totem da Rua Alagada*

**3. Água acumulada nas ruas porque o sistema de drenagem não deu conta da chuva é chamada de...**
- Resposta correta: Alagamento
- Alternativas incorretas: Enchente | Estiagem | Erosão
- Explicação: Alagamento: água acumulada nas ruas por drenagem insuficiente. Enchente: o rio sobe até o limite do leito. Inundação: o rio transborda e ocupa as áreas vizinhas.
- Dica do Nimbus: Aqui o problema é a rua, não o rio.

#### Perguntas do Guardião Tormentus, o Dragão (Cristal da Sabedoria)

**1. Quais sinais podem indicar risco de deslizamento em uma encosta?**
- Resposta correta: Rachaduras no solo e nas paredes, árvores e postes inclinados
- Alternativas incorretas: Céu azul e vento fraco | Pássaros cantando de manhã | Rio com pouca água
- Explicação: Rachaduras, muros "embarrigados", árvores e postes tortos e água minando do barranco são sinais de alerta. Nesses casos, saia do local e chame a Defesa Civil (199).
- Dica do Nimbus: O que muda no terreno quando ele começa a se mover?

**2. Diante de um alerta de chuva forte da Defesa Civil, a atitude correta é...**
- Resposta correta: Evitar áreas de risco, seguir as orientações e sair de casa se for indicado
- Alternativas incorretas: Atravessar ruas alagadas de carro | Ficar perto da encosta para observar | Ignorar o aviso
- Explicação: Alertas existem para dar tempo de agir. Nunca atravesse água corrente: 30 cm de água em movimento podem arrastar um carro.
- Dica do Nimbus: Qual opção protege a vida?

**3. Uma chuva forte se torna um DESASTRE quando...**
- Resposta correta: Causa danos a pessoas, bens ou ao ambiente além da capacidade de resposta da comunidade
- Alternativas incorretas: Dura mais de uma hora | Acontece durante a noite | Forma um arco-íris
- Explicação: A chuva é um fenômeno natural. Somada à vulnerabilidade (casas em áreas de risco, falta de drenagem), vira risco. Quando o impacto supera a capacidade da comunidade de lidar com ele, é desastre.
- Dica do Nimbus: Pense em quem é atingido.

**4. O raio é...**
- Resposta correta: Uma descarga elétrica entre nuvens ou entre a nuvem e o solo
- Alternativas incorretas: Um tipo de vento muito forte | Fogo que cai do céu | A luz da Lua refletida
- Explicação: Dentro da cumulonimbus, gelo e gotas se chocam e separam cargas elétricas. Quando a diferença fica enorme, acontece a descarga: o raio. O trovão é o som do ar aquecido se expandindo.
- Dica do Nimbus: Tem a ver com eletricidade.

**5. Durante uma tempestade com raios, onde é mais seguro ficar?**
- Resposta correta: Dentro de uma construção ou de um carro fechado
- Alternativas incorretas: Embaixo de uma árvore isolada | No meio de um campo aberto | Dentro da piscina
- Explicação: Construções e carros fechados protegem. Árvores isoladas, campos abertos e água são os lugares mais perigosos.
- Dica do Nimbus: Fuja de pontos altos e isolados.

**6. Uma seca prolongada pode causar...**
- Resposta correta: Falta de água para consumo, perdas na agricultura e mais risco de incêndios
- Alternativas incorretas: Mais enchentes nas cidades | Aumento do volume dos rios | Chuva de granizo
- Explicação: Na seca, rios e reservatórios baixam, lavouras e animais sofrem, e a vegetação seca pega fogo com facilidade.
- Dica do Nimbus: O que falta numa seca?


### Ilha 5: Verdantis (Terras Capixabas) — Pedra do Equilíbrio Climático

#### Totens do Saber

*Totem 1: Vila dos Cafezais*

**1. No Norte do Espírito Santo, região de São Gabriel da Palha, predomina o café conilon. Entre 2014 e 2016, uma das piores estiagens da história do estado atingiu a região. Qual impacto era esperado nas lavouras?**
- Resposta correta: Queda na produção, por falta de água para as plantas
- Alternativas incorretas: Aumento da produção, porque café gosta de seca | Nenhum impacto, porque café não precisa de água | Troca automática do conilon por café arábica
- Explicação: A crise hídrica secou rios e reservatórios e causou grandes perdas na safra de conilon. Irrigação eficiente, cobertura do solo e reservação de água da chuva ajudam o agricultor a se adaptar.
- Dica do Nimbus: Planta sem água consegue produzir bem?

*Totem 2: Montanhas de Neblina*

**2. Santa Teresa e outros municípios da região Serrana costumam ser mais frios que Vitória, no litoral. O principal motivo é...**
- Resposta correta: A altitude: quanto mais alto, menor a temperatura
- Alternativas incorretas: A distância do Sol | A quantidade de café plantado | O fuso horário diferente
- Explicação: Em média, a temperatura do ar cai cerca de 0,6 °C a cada 100 m de altitude. Por isso a região Serrana é mais fresca e favorável ao café arábica.
- Dica do Nimbus: Pense no Pico da Bandeira, lá no alto.

*Totem 3: Vale dos Rios*

**3. Em dezembro de 2013, chuvas muito intensas fizeram rios capixabas transbordarem e atingiram cidades como Colatina e Linhares, às margens do Rio Doce. Que medida ajuda a reduzir os danos das inundações?**
- Resposta correta: Preservar a mata ciliar e evitar construções nas áreas que o rio ocupa nas cheias
- Alternativas incorretas: Construir casas na beira do rio | Jogar lixo nos bueiros | Retirar a vegetação das margens
- Explicação: A mata ciliar protege as margens, segura o solo e diminui o assoreamento. Não ocupar a várzea (área que o rio inunda nas cheias) evita que pessoas fiquem no caminho da água.
- Dica do Nimbus: O rio precisa de espaço e de proteção nas margens.

#### Perguntas do Guardião Floran, o Cervo (Cristal da Sabedoria)

**1. Em março de 2024, chuvas extremas causaram uma tragédia no sul do Espírito Santo, com destaque para Mimoso do Sul. Qual órgão emite alertas e coordena a resposta a desastres?**
- Resposta correta: Defesa Civil
- Alternativas incorretas: Receita Federal | Detran | Correios
- Explicação: A Defesa Civil monitora riscos, emite alertas, orienta evacuações e coordena o socorro. Em emergências, ligue 199.
- Dica do Nimbus: O telefone dela é 199.

**2. O INCAPER, no Espírito Santo, ajuda na meteorologia porque...**
- Resposta correta: Monitora o tempo e o clima e produz previsões e boletins para a agricultura e a população
- Alternativas incorretas: Fabrica guarda-chuvas | Controla o trânsito nas rodovias | Administra os portos
- Explicação: O INCAPER mantém estações meteorológicas e divulga previsões e boletins climáticos que ajudam o agricultor a planejar plantio, colheita e irrigação.
- Dica do Nimbus: É um instituto ligado à agricultura.

**3. Como receber alertas de risco da Defesa Civil no celular?**
- Resposta correta: Enviando o CEP por SMS para o número 40199
- Alternativas incorretas: Ligando para 190 | Mandando um e-mail para o prefeito | Não existe essa opção
- Explicação: Basta mandar o CEP da sua casa por SMS para 40199 e o celular passa a receber alertas gratuitos daquela região.
- Dica do Nimbus: É um número de 5 dígitos que começa com 40.

**4. O desmatamento de encostas e margens de rios pode...**
- Resposta correta: Aumentar a erosão, os deslizamentos e o assoreamento dos rios
- Alternativas incorretas: Diminuir as enchentes | Aumentar a infiltração da água | Acabar com as secas
- Explicação: Sem as raízes, o solo fica solto. A chuva arrasta a terra para os rios (assoreamento), as encostas ficam instáveis e as enchentes pioram.
- Dica do Nimbus: O que segura o solo no lugar?

**5. O aquecimento global, intensificado pelas atividades humanas, está associado a...**
- Resposta correta: Eventos extremos mais frequentes, como ondas de calor e chuvas intensas
- Alternativas incorretas: Fim de todas as chuvas do planeta | Resfriamento da Terra | Desaparecimento dos ventos
- Explicação: Mais gases de efeito estufa retêm mais calor. Uma atmosfera mais quente guarda mais vapor de água, o que favorece chuvas extremas, e também aumenta as ondas de calor.
- Dica do Nimbus: Atmosfera mais quente = mais energia nos eventos.

**6. Para enfrentar períodos de estiagem, uma boa estratégia para o agricultor capixaba é...**
- Resposta correta: Usar irrigação eficiente, manter o solo coberto e guardar água da chuva
- Alternativas incorretas: Desmatar as nascentes | Queimar a palhada da lavoura | Plantar sem nenhum planejamento
- Explicação: Gotejamento, cobertura morta (palhada), barraginhas e caixas de captação ajudam a guardar água no solo e a atravessar a seca.
- Dica do Nimbus: Como guardar e economizar água?


### Batalha final: Malgron, o Feiticeiro

**1. Afinal, qual é a diferença entre tempo e clima?**
- Resposta correta: Tempo é o estado da atmosfera agora; clima é o padrão de muitos anos
- Alternativas incorretas: São a mesma coisa | O clima muda a cada hora e o tempo a cada século | Tempo só existe no verão
- Explicação: Tempo: condição momentânea (hoje está chovendo). Clima: média de longos períodos (o verão capixaba costuma ser chuvoso).
- Dica do Nimbus: Agora versus décadas.

**2. A previsão para Vitória diz: "Máxima 33 °C, mínima 24 °C, 80% de chance de pancadas à tarde". Qual é o melhor plano?**
- Resposta correta: Levar guarda-chuva e se hidratar bem
- Alternativas incorretas: Sair com casaco pesado | Esperar neve no fim do dia | Ir à praia à tarde sem se preocupar com raios
- Explicação: Calor forte pede hidratação. 80% de chance de pancadas à tarde quer dizer chuva muito provável e possíveis raios: nada de praia nessa hora!
- Dica do Nimbus: Quente e com grande chance de chuva...

**3. Durante o El Niño, o Sul do Brasil costuma ter...**
- Resposta correta: Mais chuva
- Alternativas incorretas: Neve todos os dias | Seca total | Furacões
- Explicação: O El Niño costuma aumentar as chuvas no Sul e reduzir no Norte e no Nordeste. Na La Niña, o padrão tende a se inverter.
- Dica do Nimbus: O oposto do Nordeste.

**4. Qual combinação aumenta MAIS o risco de deslizamento?**
- Resposta correta: Chuva intensa, encosta desmatada e moradias em áreas de risco
- Alternativas incorretas: Céu limpo e vegetação preservada | Vento fraco em terreno plano | Frio e neblina
- Explicação: Risco = ameaça (chuva forte) somada à vulnerabilidade (solo exposto, ocupação irregular). Quanto mais fatores juntos, maior o perigo.
- Dica do Nimbus: Junte ameaça e vulnerabilidade.

**5. O que o pluviômetro mede?**
- Resposta correta: A quantidade de chuva
- Alternativas incorretas: A pressão do ar | A velocidade do vento | A temperatura
- Explicação: O pluviômetro mede a chuva em milímetros: 1 mm é 1 litro por metro quadrado.
- Dica do Nimbus: "Pluvia" é chuva em latim.

**6. Por que reflorestar a mata ciliar ajuda os rios e as cidades?**
- Resposta correta: Protege as margens, favorece a infiltração e reduz o assoreamento
- Alternativas incorretas: Aumenta a erosão | Esquenta a água do rio | Diminui as chuvas
- Explicação: A vegetação das margens funciona como um "cílio" que protege o rio: segura o solo, filtra sedimentos e ajuda a água a infiltrar.
- Dica do Nimbus: Ela funciona como os cílios protegem os olhos.


### Curiosidades do Aprendiz Tito

- Sabia que o Pico da Bandeira, na divisa do Espírito Santo com Minas Gerais, tem quase 2.892 metros? Lá em cima pode até gear no inverno!
- O Espírito Santo é o maior produtor de café conilon do Brasil. E o café depende muito do tempo e do clima!
- O nome El Niño ("o menino", em espanhol) veio de pescadores do Peru, que notavam o mar mais quente perto do Natal.
- Durante o dia, a brisa marítima sopra do mar para a terra e refresca cidades do litoral, como Vitória.
- Para descrever o clima de um lugar, os cientistas usam a média de 30 anos de observações. Isso se chama normal climatológica.
- O ar dentro de um raio pode chegar a cerca de 30.000 °C, mais quente que a superfície do Sol!
- Satélites meteorológicos fotografam as nuvens lá do espaço e ajudam a prever o tempo.
- Barômetro caindo rápido costuma indicar mudança no tempo: muitas vezes, chuva chegando.

---

## 16. Observações de conteúdo

- Os fatos do Espírito Santo citados são reais:
  - a estiagem de 2014 a 2016 no Norte do estado, que afetou o café conilon;
  - as cheias de dezembro de 2013 em Colatina e Linhares, no Rio Doce;
  - a tragédia de março de 2024 em Mimoso do Sul;
  - o papel do INCAPER e da Defesa Civil (telefone 199) e os alertas por SMS no 40199.
- Os personagens são fictícios. Nenhum acontecimento inventado é atribuído a municípios reais.

---

## 17. Sugestões para a versão final [EDITÁVEL]

Use esta lista para dizer o que mudar. Exemplos:
- Ajustar a dificuldade: vida dos chefes, tempo do escudo aberto, dano dos inimigos.
- Trocar ou acrescentar perguntas (seção 15), ou mudar o número de totens por ilha.
- Mudar a série ou o público-alvo e o nível de linguagem.
- Acrescentar novas ilhas, personagens ou missões secundárias.
- Mudar o visual: cores de cada ilha, estilo dos prédios, perspectiva.
- Acrescentar um modo em equipes ou um ranking de turma.
