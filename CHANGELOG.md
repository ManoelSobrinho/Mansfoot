# MansFoot — Histórico de Versões

## Regra de versionamento
- Mudança pequena (poucas alterações): +0.1 → ex.: 1.1 → 1.2
- Mudança média (~10 alterações): +0.4 → ex.: 1.1 → 1.5
- Mudança grande (mais de 20 alterações): próxima versão maior → ex.: 1.x → 2.0

A versão aparece no jogo (canto do menu) e neste arquivo.

---

## v26.4 — 2026-11-26
- **Social:** em "Quem mais gastou" e "Quem mais vendeu", ao lado esquerdo do valor aparece 👤 com a quantidade de jogadores comprados ou vendidos.

## v26.3 — 2026-11-26
- **Busca por perfil do olheiro mostra um intervalo de força, não o valor exato** (ex.: 80–85).
  - Largura do intervalo pelo nível do olheiro: nível 1 = 10 pontos, 2 = 8, 3 = 6, 4 = 4, 5 = 2. O físico segue a mesma regra.
  - Os indicados ficam com 60% de conhecimento (antes 100%). Para ver a força exata, mande um olheiro observá-los (Jogadores observados).
  - A notícia do fim da busca já traz o intervalo de cada indicado.
  - Os intervalos das buscas valem até a virada do ano.

## v26.2 — 2026-11-26
- **Rebaixados vendem para fazer caixa:** na janela de janeiro, os clubes do computador que caíram (Série B ou Primera Nacional) vendem de 0 a 4 jogadores.
  - A quantidade depende de quanto a folha passa da folha típica da nova divisão e de quantos "anos de folha" o clube tem em caixa.
  - Caixa curto vende mais; caixa folgado vende pouco ou nada.
  - Saem primeiro os salários mais altos (até 33 anos), sem desmontar posição nem deixar o elenco abaixo de 18.
  - O preço fica abaixo do valor de mercado (venda às pressas).
  - Os compradores são clubes da primeira divisão, de preferência do mesmo país. As vendas aparecem no Social.

## v26.1 — 2026-11-26
- **Campeonatos** abre direto na competição do seu próximo jogo (liga, Copa do Brasil, Copa da Liga ou Libertadores).
- **Clubes** sempre abre primeiro no seu clube (antes podia mostrar o clube de outro save).
- **Página Social remodelada** (o conteúdo antigo saiu):
  - Top 10 transferências mais caras da janela.
  - Top 10 clubes que mais gastaram e que mais venderam (em R$).
  - Top 10 maiores patrocínios do ano.
  - Todos os técnicos demitidos e contratados.
  - Grandes promessas que subiram da base para o profissional, com o clube.
- **40 novos patrocinadores pequenos e genéricos** (75 no total), para nenhum clube ficar sem patrocínio. Sem imagem, eles mostram as iniciais.
- **Pesquisa de jogadores:** filtro por característica e opção de mostrar a característica na tabela.
- **Olheiro com busca por perfil:** escolha posição, característica e valor de mercado máximo.
  - A busca demora conforme o nível: 28, 22, 17, 13 ou 9 dias.
  - Quantidade de indicados: nível 1 e 2 acham 1 jogador, nível 3 até 2, nível 4 até 3 e nível 5 até 4.
  - Os indicados ficam 100% conhecidos e vão para os Jogadores observados. Sai uma notícia ao fim da busca.

## v25.7 — 2026-11-26
- **Caixa inicial pelo poder financeiro real dos clubes** (vale para os próximos saves):
  - Cada clube tem a receita anual aproximada da vida real (por volta de 2024, em R$; argentinos convertidos do dólar).
  - O caixa continua entre R$ 10 e 30 mi na primeira divisão e entre R$ 5 e 10 mi na segunda.
  - A posição de cada clube na faixa segue a receita, comparada com a de todos os clubes do mesmo nível, Brasil e Argentina juntos. Assim os argentinos, mais pobres na realidade, começam com menos: River e Boca com R$ 21,4 mi, contra R$ 30 mi do Flamengo.
  - Antes, o caixa vinha da torcida e da força do elenco, comparadas só dentro da divisão.

## v25.6 — 2026-11-25
- **Clubes ricos investem pesado.** Um clube da máquina com muito dinheiro sobrando (mais de R$ 30 milhões além da reserva que o técnico quer manter) entra em modo investidor na janela de transferências:
  - Vai atrás dos melhores reforços para as posições mais fracas do time: jogadores bem melhores que os de hoje, de nível de time titular forte, de até 31 anos, de preferência com o estilo do técnico.
  - Paga acima do pedido para convencer o clube vendedor, e quanto mais rico, mais vezes tenta (às vezes dois reforços no mesmo dia).
  - Com o elenco cheio, vende o pior jogador da posição para abrir vaga.
  - Também faz mais propostas, e mais altas, pelos seus jogadores.
  - Contratações a partir de R$ 10 milhões viram manchete no Social ("💸 O clube abriu o cofre…").
- No teste (clubes com R$ 120 mi em caixa): gastaram de R$ 16 mi a R$ 65 mi numa janela, e a força média do time titular subiu de 0,8 a 5,2 pontos.

## v25.5 — 2026-11-22
- **Novo calendário** (vale a partir da próxima temporada nos saves em andamento):
  - Ligas de pontos corridos (Brasileiro Séries A e B, Liga Argentina e Primera Nacional): de março a novembro, só aos domingos (as 38 rodadas cabem sem jogos no meio da semana). Na Liga Argentina, a 1ª fase vai de março a julho e a 2ª fase de julho a novembro.
  - Copas (Copa do Brasil e Copa da Liga Argentina): quartas-feiras de abril a novembro, com a final no fim de novembro.
  - Libertadores: fase de grupos de abril a agosto, semifinais (ida e volta) em setembro, final em novembro.
  - Janela de transferências continua de 2 a 10 de janeiro.

## v25.4 — 2026-11-22
- **Gestão do elenco dos técnicos.** Cada técnico da máquina tem um jeito de escalar, que aparece no perfil dele:
  - Rodízio (35%): quando o clube disputa mais de uma competição (ainda vivo na copa nacional ou na Libertadores), poupa quem está cansado e roda o elenco. Com só a liga, escala como o Equilibrado.
  - Equilibrado (40%): troca só quem está bem cansado (o jeito de antes).
  - Time titular (25%): joga quase sempre com os mesmos, mesmo cansados.
- No teste, numa temporada, os times de Rodízio da Libertadores entraram em campo com 87,8% de energia média, contra 84% dos de Time titular.

## v25.3 — 2026-11-22
- **Correção: a energia "pulava" quando a partida começava.**
  - A Escalação mostrava o elenco como estava no dia de jogos de outros clubes (ex.: uma quarta de copa), mas a sua partida era dias depois. Ao clicar em Jogar, esses dias passavam e os jogadores recuperavam energia.
  - Agora, depois de cada jogo seu e ao fechar a janela de transferências, os dias de jogos dos outros clubes passam na hora. A Escalação já mostra energia, lesões e suspensões do dia da sua partida.
  - Testado em 28 jogos seguidos: a energia mostrada antes de jogar é sempre a mesma do início da partida.

## v25.2 — 2026-11-20
- **Hall da Fama › Lendas:** os recordes da história, de jogadores em atividade e aposentados, um cartão para cada:
  - Mais gols numa temporada e mais assistências numa temporada (todas as competições do ano).
  - Maior artilheiro da história e mais jogos na história.
  - Mais gols num jogo, com o placar e o campeonato.
  - Clube com mais títulos (ligas e copas) e jogador com mais títulos.
  - Mais vezes melhor do mundo (com as estrelas), e o mais jovem e o mais velho a serem eleitos.
  - Mais velho a se aposentar.
  - Goleiro com mais pênaltis defendidos (no jogo e nas disputas).
  - Jogador que mais vendeu camisas na carreira.
- Três dados que o jogo não registrava passam a ser registrados a partir desta versão: gols num jogo, pênaltis defendidos e camisas vendidas na carreira. Os outros recordes usam toda a história do save.

## v25.1 — 2026-11-20
- **Técnicos, anos antigos com copas.** Os anos de antes da v25.0 agora também somam os jogos de copa:
  - Os jogos saem dos confrontos registrados no histórico de cada copa.
  - O número de jogos é exato. Finais em jogo único e a fase de grupos da Libertadores (pela tabela final do grupo) também têm resultado exato.
  - Nos confrontos de ida e volta, o resultado de cada jogo é estimado pelo placar somado. Esses anos aparecem com "≈", e o mouse sobre o número mostra "Liga X + copas Y".
- **Quadro de títulos do técnico:** uma linha por campeonato, com a taça, o nome e a quantidade; o mouse mostra os anos e os clubes.
- **Bandeira da nacionalidade antes do nome do técnico:** na aba Técnicos (Você e Todos) e no perfil.

## v25.0 — 2026-11-20
- **Números dos técnicos com todas as competições.**
  - Jogos, V-E-D, % de vitórias, aproveitamento e títulos somam a liga, a copa nacional (Copa do Brasil ou Copa da Liga Argentina) e a Libertadores.
  - Valem na aba Técnicos (Você e Todos), no perfil de cada técnico e nos técnicos do Hall da Fama do clube.
  - Títulos de copa contam no total e aparecem com 🥇 ao lado da colocação do ano. Os nomes das conquistas aparecem no quadro de títulos.
  - Quando um técnico troca de clube no meio do ano, cada jogo de copa vai para quem estava no clube naquele dia.
  - Os jogos de copa de cada ano ficam guardados no histórico a partir desta versão. Nos anos anteriores entram só os títulos de copa (os jogos daquelas copas não tinham sido guardados).

## v24.9 — 2026-11-20
- Hall da Fama › Melhores do mundo: cada linha mostra as estrelas que o jogador tinha naquele ano, contando os prêmios até aquele ano. Ex.: no 1º prêmio, 1 vermelha; no 2º, 2 vermelhas; no 3º, 1 roxa…

## v24.8 — 2026-11-20
- Hall da Fama › Melhores do mundo: cada jogador mostra as estrelas de melhor do mundo que tem na carreira (vermelha, roxa, azul ou colorida), e não mais sempre uma estrela vermelha. Também aparece a bandeira da nacionalidade antes do nome.

## v24.7 — 2026-11-20
- **Correção da estrela colorida (10 prêmios de melhor do mundo):**
  - No campinho ela sumia, e só o glitter branco aparecia; na lista da Escalação ficava tão pálida que quase não se via.
  - Agora a cor da estrela percorre o arco-íris, com um contorno de duas cores e brilho colorido em volta, além do glitter.
  - Ela aparece igual em qualquer lugar: lista, campinho, ficha e rankings.

## v24.6 — 2026-11-20
- **Novas estrelas de melhor do mundo**, que se somam como notas: colorida = 10, azul = 5, roxa = 3, vermelha = 1.
  - De 1 a 4: 1 vermelha · 2 vermelhas · 1 roxa · 1 roxa + 1 vermelha.
  - De 5 a 9: 1 azul · 1 azul + 1 vermelha · 1 azul + 2 vermelhas · 1 azul + 1 roxa · 1 azul + 1 roxa + 1 vermelha.
  - 10: estrela colorida, com as cores girando, brilho pulsando e glitter.
  - 11 em diante: uma colorida para cada 10 prêmios, e o resto como acima (ex.: 11 = colorida + vermelha · 20 = 2 coloridas · 24 = 2 coloridas + roxa + vermelha).
  - Passando o mouse aparece quantas vezes o jogador foi melhor do mundo.

## v24.5 — 2026-11-20
- **Correção: clicar num jogador abria a ficha de outro.**
  - Ao carregar um save antigo que ganhou clubes novos (como os argentinos), os jogadores desses clubes recebiam ids que já eram de garotos da base, de jogadores sem contrato ou de aposentados.
  - Agora os ids novos ficam acima de todos os já usados.
  - Ao carregar, saves já afetados são consertados sozinhos: quem tinha id repetido ganha um novo, e a escalação, o banco e os capitães do clube passam a apontar para o jogador certo.

## v24.4 — 2026-11-20
- **Melhor do mundo:**
  - O cartão mostra os números do ano inteiro, em todas as competições (liga, copa nacional e Libertadores): jogos, gols, assistências e nota. Antes mostrava só a liga.
  - A escolha também considera o ano inteiro e os títulos do clube (liga de 1ª divisão, Libertadores e copa nacional). Concorrem jogadores da Série A e da Liga Argentina.
  - O prêmio agora é decidido quando a temporada inteira acaba, depois da final da Libertadores em novembro, e não mais quando a liga termina.

## v24.3 — 2026-11-20
- **Finais em jogo único num estádio neutro, sorteado entre os maiores:**
  - Copa do Brasil: um dos 5 maiores estádios do Brasil.
  - Copa da Liga Argentina: um dos 5 maiores estádios da Argentina.
  - Nas duas copas nacionais, nunca é o estádio de um dos finalistas.
  - Libertadores: um dos maiores estádios do mundo (Camp Nou, Wembley, Monumental, Bernabéu, Azteca, MetLife, Signal Iduna Park, Stade de France, Maracanã, San Siro).
- Na final: casa quase cheia, ingresso pela média dos dois clubes, renda dividida meio a meio e sem fator casa.
- O estádio aparece no próximo jogo, no chaveamento e no calendário.

## v24.2 — 2026-11-20
- **Correção:** o próximo jogo da Libertadores aparecia como "Campeonato Brasileiro Série A · Rodada undefined", com a posição do adversário argentino como "undefined°".
  - Agora mostra "Libertadores · Fase de grupos (rodada X de 6) · grupo A" e a posição de cada time no grupo.
  - No mata-mata não aparece posição; a final mostra "campo neutro".
- Na Liga Argentina, a posição em cima do escudo é a do grupo (1ª fase) ou a da 2ª fase.
- O texto do próximo jogo ficou "Liga Argentina 2026 · Rodada…", sem o "Campeonato" na frente.

## v24.1 — 2026-11-19
- Campinho da Escalação: as estrelas do jogador não somem mais quando o nome é comprido. Só o nome encolhe (com reticências), e as estrelas ficam sempre visíveis.

## v24.0 — 2026-11-18
**Futebol argentino e Libertadores**
- **30 clubes argentinos**, com escudos em img/clubes/argentina, cores, cidade, estádio, torcida e força baseados na realidade.
- **Jogadores e técnicos argentinos** com nomes, sobrenomes e apelidos argentinos (alguns engraçados), nacionalidade Argentina e bandeira. Não há nomes repetidos.
- **Novo jogo:** você escolhe primeiro o país (Brasil ou Argentina) e depois o clube.
- **Liga Argentina (20 clubes):**
  - 1ª fase em dois grupos de 10, sorteados de forma equilibrada, com ida e volta no grupo.
  - Os 5 melhores de cada grupo vão para a 2ª fase, com os pontos zerados e ida e volta entre os 10; o 1º é o campeão.
  - Os 2 últimos de cada grupo caem para a Primera Nacional.
  - Premiação total de R$ 60 milhões, pela classificação final.
- **Primera Nacional (10 clubes):** pontos corridos com ida e volta; os 4 primeiros sobem. Premiação de R$ 30 milhões.
- **Copa da Liga Argentina (16 clubes):**
  - Entram os 10 da 2ª fase da Liga do ano anterior e o 6º, o 7º e o 8º de cada grupo da 1ª fase.
  - Oitavas, quartas e semifinal em ida e volta; final em jogo único, em campo neutro.
  - Prêmios: quartas R$ 5 mi por clube, semifinal R$ 10 mi por clube, vice R$ 20 mi e campeão R$ 40 mi.
- **Libertadores (8 clubes):**
  - Entram os 4 melhores do Brasileiro Série A e os 4 melhores da 2ª fase da Liga Argentina do ano anterior.
  - Sorteio no início do ano: grupos A e B, com 2 brasileiros e 2 argentinos em cada.
  - De abril a novembro, às quintas-feiras, sem bater com os outros jogos.
  - Grupos em ida e volta; semifinal 1º do A x 2º do B e 1º do B x 2º do A, em ida e volta; final em jogo único, em campo neutro.
  - Prêmios: semifinal R$ 10 mi por clube, vice R$ 20 mi e campeão R$ 50 mi.
  - Estatísticas próprias (gols, assistências, jogos) e cartões/suspensões separados.
- **Final em campo neutro:** sem fator casa, e a renda é dividida entre os finalistas.
- **Primeiro ano do save:** as vagas da Copa da Liga Argentina e da Libertadores são definidas pela força dos elencos.
- **Novas taças:** Sol de Maio (Liga Argentina e Primera Nacional), Taça Clássica de Prata (Copa da Liga Argentina) e Esfera Estrelada (Libertadores). Aparecem na galeria de troféus, nos títulos do clube e no calendário.
- **Telas:**
  - Campeonatos: Liga Argentina com os grupos e a 2ª fase, Primera Nacional, chaveamento da Copa da Liga Argentina, grupos e mata-mata da Libertadores, e artilharias de cada competição.
  - Histórico: Liga Argentina, Primera Nacional, Copa da Liga Argentina e Libertadores, com campeões, vices, artilheiros e títulos por clube.
- **Confiança:** ficar na zona de rebaixamento da Liga Argentina tira confiança; classificar-se ou não para a 2ª fase e para a semifinal da Libertadores também mexe com ela.
- **Mercado:** as janelas de transferência são as mesmas nos dois países, e os clubes negociam entre as ligas.
- **Bandeiras:** a bandeira da nacionalidade aparece antes do nome nas artilharias, no ranking de Jogadores, no Hall da Fama e no Histórico.
- A Copa do Brasil continua só com clubes brasileiros (artilharia e prêmios também).
- Saves antigos: os clubes argentinos são criados ao carregar e entram nos campeonatos a partir da temporada seguinte.

## v23.1 — 2026-11-18
- Escudos organizados por país:
  - Os 40 escudos dos clubes brasileiros estão em img/clubes/brasil/, e o jogo usa o caminho novo.
  - Os 30 escudos dos clubes argentinos estão em img/clubes/argentina/, com clubes.json listando nome e arquivo de cada um. Eles ainda não são usados no jogo.

## v23.0 — 2026-11-18
- **Nomes mais variados.**
  - Cerca de 90 novos nomes e 80 novos sobrenomes.
  - A lista de apelidos aumentou para cerca de 190 (ex.: Pé de Pano, Canela Seca, Pão de Queijo, Cabeça de Bagre, Muralha, Capixaba), e mais jogadores recebem apelido (22% dos jogadores novos).
- **Nacionalidade.** Jogadores e técnicos têm nacionalidade, mostrada com a bandeira do país:
  - no perfil do jogador, ao lado da posição;
  - no perfil do técnico;
  - na aba Técnicos, ao lado do seu nome.
  - Por enquanto todos são brasileiros (bandeira em img/paises/brasil.png).
- Os nomes novos valem para saves novos e para os jogadores que surgem daqui em diante (base e novos jogadores). Os jogadores atuais mantêm o nome.

## v22.9 — 2026-11-18
- A coluna "G/A" da temporada na Escalação agora soma o Brasileiro e a Copa do Brasil, igual à ficha do jogador. Antes mostrava só o Brasileiro. Passando o mouse aparece a divisão entre os dois.

## v22.8 — 2026-11-18
- **Janela do pênalti (no jogo) maior e em colunas.**
  - Os 11 jogadores aparecem de uma vez, sem rolagem, numa tabela com as colunas Pos, Jogador, Força, Energia (barra e %), Característica e Pênaltis na carreira.
  - Clique na linha para escolher o batedor.
- **Histórico de pênaltis de cada jogador**, de toda a carreira: cobrados e convertidos, com o aproveitamento.
  - Conta os pênaltis durante as partidas e as cobranças das disputas da Copa vistas ao vivo.
  - Começa a contar a partir desta versão.

## v22.7 — 2026-11-18
- **"Últimos 5 resultados" mais claro.**
  - O "@" (que indicava jogo fora de casa) virou "casa" ou "fora".
  - O placar agora aparece do ponto de vista do time (gols dele primeiro), e o mouse sobre a linha mostra o placar oficial (mandante x visitante).

## v22.6 — 2026-11-18
- **10 novos patrocinadores** (35 no total), com logos em img/patrocinio/:
  - Tier 5: Amazon.
  - Tier 4: Mercado Livre, Ambev, Toyota.
  - Tier 3: Unilever, Nestlé, Natura, Grupo Boticário, iFood.
  - Tier 2: Porto Seguro.

## v22.5 — 2026-11-17
- **Fase em alta / em baixa equilibrada.**
  - A fase já valia para os jogadores de todos os clubes, inclusive no rendimento em campo. Mas as linhas de corte estavam desalinhadas com as notas do jogo (média ~5,6): cerca de 48% dos jogadores ficavam em baixa e só ~2% em alta.
  - Agora: em alta com média 6,6 ou mais nas últimas notas, em baixa com 4,6 ou menos.
  - Resultado: cerca de 10% em alta e 10% em baixa, para todos os times.

## v22.4 — 2026-11-17
- O calendário em Meu Clube abre sempre no mês atual (o do próximo jogo), mesmo depois de você navegar para outros meses ou jogar.
- Na Escalação, o nome do jogador machucado fica vermelho, como o do suspenso, e o mouse sobre o nome mostra quantos jogos ele fica fora.
- **Escalação automática com subposições.**
  - Quando falta alguém da posição, ela prefere quem joga bem ali (90%+), depois quem joga razoável (80%+), e só então quem nunca jogou lá.
  - Jogador da própria posição continua com prioridade.
  - Ela também pode mudar um titular de posição quando ele joga bem na vaga e há um reserva da posição dele para cobrir. Exemplo: lateral que joga bem de zagueiro vai para a zaga, e o lateral reserva entra.
  - Vale também para os times da máquina.

## v22.3 — 2026-11-16
- **Jogador quase sem energia joga muito mal.**
  - Até 30% de energia o rendimento cai devagar, como antes. Abaixo disso, ele despenca: 30% rende 0,69 do normal, 20% rende 0,50, 10% rende 0,34 e 0% rende 0,19 (antes, 0% ainda rendia 0,55).
  - Vale no jogo (inclusive conforme o jogador cansa durante a partida), na escalação automática e na escolha de reservas.
  - O computador tira no 2º tempo, a qualquer minuto, quem fica abaixo de 30% (se ainda puder trocar). Na escalação automática, só escala esse jogador se não houver outro.
  - A Escalação avisa "🪫 Quase sem energia no time" para titulares abaixo de 45%.
  - Nos testes, um time inteiro com 20% de energia quase nunca pontua. A média de gols dos jogos normais não mudou.

## v22.2 — 2026-11-16
- **Goleadas seguidas.**
  - Goleada é perder por 4 ou mais gols de diferença.
  - A partir da 3ª goleada sofrida seguida, cada uma tira confiança a mais: na 3ª, torcida −4 e diretoria −3; na 4ª, −8/−6; da 5ª em diante, −12/−9.
  - Isso vem além do que já se perde pela derrota. Uma notícia avisa a cada uma.
- **Zona de rebaixamento da Série A.**
  - A partir da 3ª rodada, cada rodada do Brasileiro terminada entre os 4 últimos tira confiança: diretoria −1,2, torcida −1 e elenco −0,4.
  - Uma notícia avisa ao entrar na zona e a cada 5 rodadas nela.

## v22.1 — 2026-11-16
- **A janela de pênalti durante a partida fica mais clara.** Ela mostra o minuto (ex.: "aos 90'+2 · lance do jogo") e avisa que é uma falta na área durante o jogo, valendo um gol, e não a disputa de pênaltis da Copa, para não confundir com ela. A animação da cobrança também mostra o minuto.

## v22.0 — 2026-11-16
- **Jejum de vitórias derruba a confiança.**
  - A partir de 5 jogos seguidos sem vencer (empates contam), cada jogo a mais tira confiança de todos, principalmente da torcida.
  - O efeito cresce a cada jogo até o 9º. Por jogo, no máximo: torcida −3,5, diretoria −1,75 e elenco −1,5. Isso vem além do que já se perde por derrota e por sequência de derrotas.
  - Uma notícia avisa no 5º jogo e a cada 3 jogos depois.
  - Uma vitória encerra o jejum, e ele também recomeça quando você troca de clube.

## v21.9 — 2026-11-16
- **Lesão no seu time durante a partida ao vivo: você escolhe o substituto.**
  - O jogo para, o jogador machucado já vem marcado para sair, e você só clica no reserva que entra (ou escolhe outra troca).
  - Se voltar ao jogo sem trocá-lo, ele sai e o time fica com um a menos.
  - Sem trocas ou paradas disponíveis, ele sai direto.
  - Ao pular a partida, o melhor reserva da posição entra sozinho.
  - Nos jogos simulados e nos times da máquina, a troca continua automática.

## v21.8 — 2026-11-16
- **Instruções individuais na pausa da partida ao vivo**: marcação individual (volantes em campo) e lateral liberado.
  - Valem na hora, não contam como parada e aparecem no lance a lance.
  - A pausa mostra quem está sendo marcado.
  - O que você mudar no jogo continua valendo nos próximos jogos, como a tática.

## v21.7 — 2026-11-16
- **Nova característica: Cobrança de falta** (meias, pontas e atacantes).
  - Novo lance de falta perigosa na entrada da área (~0,4 por jogo). Aparece no lance a lance, sem parar o jogo.
  - Quem cobra é o especialista do time; sem ele, quem chuta melhor.
  - Com a característica, a falta vira gol cerca de 2,6 vezes mais. O goleiro de reflexo defende mais.
- **Nova característica de goleiro: Saída de bola.** Substitui o "Passe" dos goleiros: os goleiros que tinham Passe nos saves antigos passam a ter Saída de bola. Conta no encaixe do Contra-ataque e da Posse de bola.
- **Novo estilo: Posse de bola.**
  - Domina o meio-campo e cria menos chances.
  - Fura times fechados (defensivos ou com marcação recuada).
  - Sofre contra o Contra-ataque e contra a pressão.
  - Em 800 jogos por confronto (pontos por jogo, comparado ao Equilibrado): +0,18 a +0,20 contra times fechados, −0,28 contra o Contra-ataque, −0,07 contra a pressão e cerca de 0 contra o Ofensivo. Fecha o "pedra, papel e tesoura".
  - Encaixe: passe e resistência nos meias, e saída de bola no goleiro.
- **Encaixe também na marcação.**
  - Pressão combina com resistência: dá um pequeno bônus no meio, e esses jogadores cansam bem menos pressionando.
  - Recuada combina com marcação e cabeceio na defesa: dá um pequeno bônus na defesa.
  - A Escalação mostra as duas barrinhas de encaixe.
- **Instruções individuais** (na Escalação):
  - Marcação individual: um volante seu persegue o jogador mais perigoso do adversário e reduz o rendimento dele (reduz mais se o volante tiver Marcação). Em troca, o volante quase não participa do ataque.
  - Lateral liberado: o lateral apoia o ataque o tempo todo e deixa espaço atrás.
  - O lance a lance avisa no início do jogo. Os técnicos da máquina também usam, conforme o perfil: defensivos e de contra-ataque marcam, ofensivos e de posse liberam o lateral.
  - Nos testes, as duas são trocas: o lateral liberado faz e sofre mais gols; a marcação individual tira gols dos dois lados e ajuda um pouco mais contra times com um craque.
- **O técnico da máquina respeita o perfil durante o jogo.**
  - Ele só usa estilos parecidos com o dele.
  - Perdendo, só se lança ao ataque no tempo do perfil: ofensivo a partir dos 55', posse dos 65', contra-ataque dos 72', defensivo só dos 80' (nos testes, nunca antes dos 85'). Antes disso, um técnico cauteloso apenas adianta um pouco o time.
  - Para segurar um resultado, cada um usa o próprio jeito: técnico ofensivo fica no equilibrado, técnico de posse segura a bola.
  - A troca para 3 atacantes também respeita o perfil.
- Técnicos novos da máquina podem ter o perfil Posse de bola.

## v21.3 — 2026-11-16
- **Nova característica de goleiro: Defender pênalti.** Defende mais pênaltis, no jogo e nas disputas: tira ~7 pontos da chance de quem bate. Aparece em ~22% dos goleiros novos.
- **Encaixe no estilo de jogo.** Titulares cujas características combinam com a tática dão um pequeno bônus ao time:
  - Contra-ataque: velocidade nos atacantes e alas, e passe nos defensores e no goleiro (lançamentos). Melhora o ataque.
  - Defensivo: marcação, e cabeceio na defesa. Melhora a defesa.
  - Ofensivo: passe nos meias, e drible em qualquer posição. Melhora o ataque.
  - A Escalação mostra o encaixe (barrinha e nomes), sem porcentagens.
  - Do encaixe natural ao máximo, a diferença medida em 900 jogos simulados foi de cerca de +0,05 a +0,15 ponto por jogo.
- **Perfil tático dos técnicos.** Cada técnico do computador tem um estilo de jogo próprio, visto no perfil dele.
  - O clube joga nesse estilo, e a marcação acompanha.
  - No mercado (livres, compras e propostas por jogadores seus), ele prefere jogadores com as características que combinam. No teste, 77% das contratações combinaram; por acaso seriam 14%.
- **Pênaltis durante a partida** (~1 a cada 4 jogos). Quem ataca melhor sofre mais.
  - Na partida ao vivo, quando o pênalti é seu, o jogo para e abre uma janela para escolher o batedor. Ela mostra força, energia no jogo, característica e um batedor sugerido.
  - Depois vem a animação da cobrança: gol, defesa ou para fora. Pênalti da máquina mostra só a animação.
  - Ao pular a partida, o batedor sugerido cobra.
  - Quem tem Finalização bate melhor, também nas disputas de pênaltis.
- Os lances de gol ficaram um pouco mais raros, para compensar os pênaltis: a média segue em ~2,7 gols por jogo.
- A disputa de pênaltis mostra a característica de cada batedor.

## v20.9 — 2026-11-16
- **Balanceamento do Contra-ataque**: antes ele nunca rendia menos que o Equilibrado e, contra times ofensivos com pressão, rendia demais (bônus somados de +19%).
  - Contra quem se expõe o bônus do ataque ficou menor: ofensivo +8% e pressão +4%, que juntos dão +12%.
  - Contra quem se fecha agora há penalidade: defensivo −6%, marcação recuada −3% e outro time no contra-ataque −4%.
  - Em 800 jogos simulados por confronto, o estilo ficou bom contra times ofensivos e pior que o Equilibrado contra times fechados.
  - A descrição na Escalação avisa isso, sem porcentagens.

## v20.8 — 2026-11-16
- **Computador muda a tática durante o jogo** (no intervalo e aos 60', 70', 78' e 85'), com aviso no lance a lance:
  - Perdendo a partir dos 60': vai para cima (estilo ofensivo); dos 70' em diante aperta a marcação se o time tiver fôlego.
  - Perdendo por 1 ou 2 gols nos últimos 20 minutos com 11 em campo: muda para uma formação com 3 atacantes (uma vez por jogo).
  - Ganhando a partir dos 70': segura o resultado (defensivo, ou contra-ataque se o adversário estiver se expondo) e recua a marcação.
  - Empatando em casa no fim: arrisca pela vitória.
  - Adversário ofensivo ou pressionando: alguns técnicos apostam no contra-ataque.
  - Time cansado deixa de pressionar; quando o placar muda, o time pode voltar ao plano inicial.

## v20.7 — 2026-11-15
- **Computador reage à expulsão**: quando um time da máquina fica com um a menos (expulsão ou lesão sem troca), ele se reorganiza numa formação menor (ex.: 4-4-1) sem deixar buracos. Normalmente sacrifica o ataque; se estiver perdendo do meio do segundo tempo em diante, mantém o ataque e abre mão do meio. Quem precisar recua para a posição vaga, e se alguém ficar improvisado o técnico troca por um reserva da posição. Goleiro expulso: entra o reserva (sai um atacante) ou alguém improvisa no gol. O campinho e a lista mostram a nova formação.

## v20.6 — 2026-11-15
- Na partida, jogador seu fora de posição mostra a força real naquela posição (selo vermelho no campinho e na lista), como na Escalação.
- O "fator casa" não aparece mais no próximo jogo (continua valendo nos cálculos).
- Descrição do estilo Contra-ataque (e do pé trocado) sem porcentagens: os valores ficam só nos cálculos.

## v20.5 — 2026-11-15
- Novo estilo de jogo **Contra-ataque**: defesa mais forte (+6%) e ataque um pouco menor (−5%), mas o ataque rende +12% contra times ofensivos e +6% contra quem marca sob pressão (os dois somam). Disponível na Escalação e na pausa da partida; clubes mais fracos do computador também usam.
- **Uma troca de clube por janela**: um jogador só pode ser contratado uma vez na mesma janela de transferências, por qualquer clube (compra, contratação sem contrato ou empréstimo). Quem chegou ao seu clube na janela também não pode ser vendido nem emprestado nela. A ficha mostra "Já trocou de clube nesta janela" e os observados mostram o aviso. Zera quando abre a próxima janela.
- **Pênaltis ao vivo na Copa do Brasil**: quando o jogo de volta (ou a final) termina com o total empatado e você está assistindo, abre a tela da disputa. Você escolhe a ordem dos 5 batedores entre quem terminou em campo (com força, energia e chance de converter de cada um) e acompanha as cobranças uma a uma, com morte súbita se empatar. O resultado vale para o confronto.
- **Em baixa** agora funciona como o em alta: acaba quando o jogador fica 2 jogos sem entrar em campo. O ícone virou 3 setas vermelhas para baixo, metalizadas, com o mesmo brilho das setas verdes.
- **Sequências na confiança**: a partir de 3 vitórias seguidas, cada vitória a mais na sequência dá bônus extra para torcida e diretoria (cresce até a 6ª). A partir de 3 derrotas seguidas, perda extra, menor que o bônus das vitórias (cerca de 60%). Notícias avisam na 3ª e a cada 5. Empate quebra a sequência.

## v20.1 — 2026-11-15
- Caixa inicial pela grandeza do clube (no começo de um save): **Série A de R$ 10 a 30 milhões**, **Série B de R$ 5 a 10 milhões**. A grandeza é a torcida (60%) e a força do elenco (40%), comparadas com os clubes da mesma divisão. Ex.: Flamengo R$ 29,1 mi, Palmeiras R$ 27,8 mi, Mirassol R$ 11,8 mi; Sport R$ 10 mi, Remo R$ 9,6 mi, Athletic Club R$ 5 mi.
- Clubes novos que entram num save antigo também recebem o caixa por esse cálculo. Os clubes que já estavam no save não mudam.

## v20.0 — 2026-11-15
- No início de um save, os jogadores dos clubes da Série B são mais fracos: cada jogador criado num clube da Série B tem 5 a menos de força. Força média dos titulares: Série A ~76, Série B ~64 (antes ~70). Nenhum clube da B começa mais forte que o mais fraco da A. Salários e valores de mercado da B ficam menores junto.
- Depois do começo, acesso, rebaixamento, evolução e mercado mudam isso normalmente. Os reforços que o jogo cria para completar elencos também seguem a divisão atual do clube.

## v19.9 — 2026-11-15
- Técnicos não têm mais idade: saiu do perfil do técnico, da aba Técnicos → Você (no lugar aparece "Técnico desde") e da lista de Técnicos → Todos.

## v19.8 — 2026-11-15
- Jogador que você vendeu não pode ser recomprado (nem pedido emprestado) na mesma janela de transferências. A ficha dele mostra "💱 Vendido por você nesta janela" no lugar dos botões, e a lista de observados mostra "vendido nesta janela". Na próxima janela ele pode ser negociado normalmente. Vale também para as vendas feitas pelos dirigentes.

## v19.7 — 2026-11-15
- 5 clubes novos na Série B: Cuiabá, Londrina, Avaí, América Mineiro e Ponte Preta. Agora são **40 clubes**: 20 na Série A e 20 na Série B (as duas com 38 rodadas, sem folga).
- **Copa do Brasil com 32 clubes**: nova fase de **16 avos de final** antes das oitavas (ida e volta). Jogam os 20 da Série A e os 12 melhores da Série B do ano anterior (no primeiro ano, os 12 mais fortes da B). Chave com 9 colunas; classificar para as oitavas paga R$ 2,5 mi.
- Acesso e rebaixamento: 4 descem da Série A e 4 sobem da Série B (como já era).
- **Premiação da Série B = metade da Série A** no total (antes era 25%).
- Nomes: "Campeonato Brasileiro" virou **Campeonato Brasileiro Série A** (e Série B) nas telas, no calendário, na partida e nos destaques da temporada.
- **Histórico da Série B**: em Histórico → Competição, escolha Série A, Série B ou Copa do Brasil. A Série B mostra campeões, vices, quem subiu, artilheiros e assistências (todo o tempo ou ano a ano, com a tabela final). O ano da Série A tem um link para a Série B do mesmo ano.
- Correção: com 40 clubes os nomes de jogadores podiam acabar e o jogo travava ao criar um jogo novo. Mais nomes e sobrenomes, e quando as combinações acabam o jogador ganha dois sobrenomes.

## v19.3 — 2026-11-15
- 15 clubes novos: Remo, Chapecoense, Novorizontino, Juventude, Vila Nova, Criciúma, Atlético Goianiense, CRB, Goiás, Sport, Operário-PR, São Bernardo, Botafogo-SP, Athletic Club e Náutico. Agora são **35 clubes**.
- Brasões de todos os clubes agora ficam em `img/clubes/` (os caminhos antigos `img/*.png` foram atualizados).
- **Série B**: os 20 clubes que já existiam formam a Série A (38 rodadas) e os 15 novos formam a Série B (30 rodadas, com uma folga por rodada). As duas são jogadas nas mesmas datas.
- **Acesso e rebaixamento**: no fim do ano, os 4 últimos da Série A caem e os 4 primeiros da Série B sobem. A tabela mostra as zonas (verde = acesso, vermelho = rebaixamento).
- Subir dá confiança e reputação; cair derruba a confiança da torcida, da diretoria e do elenco.
- A Série B paga 25% da premiação da Série A. Campeão da Série B ganha taça própria na galeria de troféus.
- Campeonatos: escolha entre Brasileiro Série A, Brasileiro Série B e Copa do Brasil (abre na divisão do seu clube). Artilharia e assistências separadas por divisão.
- Prêmios do Brasileiro (melhor do campeonato, artilheiro, assistências) e a tabela histórica continuam sendo da Série A. A Copa do Brasil continua com os 16 melhores da Série A.
- "Outros jogos" na partida mostra só os jogos da sua divisão. Topo e partida mostram "Brasileiro Série A/B".
- Destaques da temporada: novo quadro "Acesso e rebaixamento" e a sua colocação na divisão.
- Histórico: coluna com o campeão da Série B e, em cada ano, a tabela final da Série B com quem subiu e quem caiu.
- Técnicos: campanhas na Série B entram na carreira (aparecem como "B" na coluna de posição).
- Novo jogo: dá para começar num clube da Série B (a lista é separada por divisão).
- Saves antigos: os clubes novos são criados ao carregar. Se o campeonato ainda não começou, a Série B já começa no ano; senão, começa no ano seguinte.

## v18.9 — 2026-11-15
- Perfil dos técnicos: na aba Técnicos → Todos, clique num técnico para abrir o perfil (idade, situação atual e desde quando, prestígio, formação e estilo do time) com a carreira: títulos, jogos, por clube (com período), por ano e a trajetória (contratações e demissões).
- Troca de técnico no meio do ano agora divide a campanha: cada técnico fica só com os jogos que comandou (quem saiu aparece como "saiu" na coluna de posição).
- Aba Técnicos com duas abas no topo: **Você** (sua carreira, idade, reputação, confiança e propostas) e **Todos** (todos os técnicos, 20 por página com setas). "Por clube", "Por ano" e "Trajetória" mostram até 10 por página, com setas.
- Propostas de emprego saíram de Meu Clube: agora ficam no 📜 no topo, ao lado da confiança. Apagado sem propostas; aceso, pulsando e com o número quando chegam. Clique para aceitar ou recusar.
- Jogadores observados: botão 💰 Negociar direto na lista. Garotos da base a qualquer momento (agora você escolhe o valor da oferta: mais dinheiro, mais chance); jogadores do profissional só com a janela de transferências aberta. São 3 tentativas por jogador, que zeram quando abre uma nova janela.
- Olheiros: o destino é escolhido em dois passos. Primeiro o clube (em ordem alfabética), depois 👔 Profissional ou 🌱 Base.

## v18.8 — 2026-11-15
- Manutenção do estádio: todos os clubes pagam no fim do ano R$ 30 por lugar (Maracanã, 78.838 lugares: ~R$ 2,4 mi/ano; Allianz Parque: ~R$ 1,3 mi; São Januário: ~R$ 656 mil). Ampliar o estádio aumenta o custo. Aparece na tela do estádio, no "Pagamento no fim do ano" do Financeiro e como uma linha nas Movimentações.
- Estrelas pedem salários maiores na renovação: +10% por nível de estrela (prateada, dourada, melhor do mundo), até +50%. A tela de renovação avisa.
- Jogador perdendo força (caiu no último ano ou está abaixo do melhor nível da carreira) aceita ganhar menos na renovação: pede até 30% menos, aceita reduzir até 40% do salário atual e recusa renovar com menos frequência. A tela de renovação mostra "📉 Está perdendo força e aceita um salário menor".
- Categoria de base: cerca de 45% dos garotos novos são pouco versáteis e só rendem bem em 1, 2 ou 3 posições (a dele e mais 0 a 2 parecidas). Os jogadores atuais não mudam.
- Físico: a partir dos 35 anos o jogador perde de 1 a 3 pontos de físico por ano (mínimo 30).

## v18.7 — 2026-11-14
- Veteranos com mais de 35 anos cansam um pouco mais durante o jogo: +6% de desgaste por ano acima dos 35 (36 anos: +6%, 38: +18%, 40: +30%, que é o máximo). Exemplo: um zagueiro que perde 25,6 de energia num jogo passa a perder 27,1 aos 36 e 30,2 aos 38. Vale para o desgaste ao vivo, na simulação e no cansaço depois do jogo.

## v18.6 — 2026-11-14
- Meu Clube: quando um olheiro termina a observação, aparece um número vermelho em cima do botão Olheiros com quantos terminaram. Some quando você escolhe um novo destino.
- Copa do Brasil, jogo de volta: durante a partida o placar mostra entre parênteses os gols de cada time no jogo de ida, ao lado dos gols do jogo atual. Exemplo: "(1) 0 x 0 (1)".
- Fim de jogo: o quadro de cima mostra só as notas dos jogadores (e o resultado do confronto, na Copa). As estatísticas e o público saíram dali, porque as estatísticas já ficam embaixo do campinho.

## v18.5 — 2026-11-14
- Pausa: a linha das trocas escolhidas tem altura fixa (com "Nenhuma troca escolhida" quando vazia). Escolher ou desfazer trocas não muda mais o tamanho das caixas nem do campinho. Se forem muitas trocas, a linha rola para o lado.
- Estatísticas com a mesma largura do campinho: a coluna do campinho fica com a largura exata do campo, e o espaço que sobrava vai para as listas dos jogadores.
- Listas dos jogadores mais largas (~380px em 1900×910, antes 280), com nomes maiores (14px), posição e barra de energia maiores.

## v18.4 — 2026-11-14
- Partida: as estatísticas voltam a aparecer uma abaixo da outra (número, barra, número e o nome embaixo) e ocupam o resto da tela abaixo do campinho, até o fim.
- O campinho usa o espaço que sobra e mantém a proporção do campo. Em 1900×910 fica com ~780×507.
- As listas dos jogadores dos dois times vão do topo do campinho até o fim das estatísticas, alinhadas com elas. As duas listas dividem a altura igualmente.
- Com o jogo parado (barra de tática e trocas em cima), as estatísticas ficam compactas em colunas para o campinho não encolher demais. Tudo continua cabendo sem rolar.

## v18.3 — 2026-11-14
- Partida: as estatísticas ficam logo abaixo do campinho, em colunas e compactas (cerca de 80px de altura), sempre visíveis, inclusive com o jogo parado.
- As listas dos jogadores dos dois times (ou titulares + banco, na pausa) ocupam a mesma altura do campinho + estatísticas: começam alinhadas com o topo do campinho e terminam alinhadas com o fim das estatísticas.
- O campinho se ajusta à altura da tela para tudo caber sem rolar. Em 1900×910 tem 569px de altura com o jogo rodando e 505px na pausa (por causa da barra de tática e trocas).

## v18.2 — 2026-11-14
- Correção: num jogo da Copa do Brasil aparecia o quadro "Outros jogos" do jogo anterior (Brasileiro), porque ele não era limpo no começo da partida. Agora começa vazio e, no fim, mostra só os jogos do mesmo campeonato e da mesma rodada ou fase.
- Pausa: a lista do time adversário sai e, no lugar dela, aparece o banco do seu time, no mesmo formato da lista dos titulares (posição, nome, força e energia). Ali se clica ou arrasta para substituir.
- Pausa: o campinho não diminui mais e a coluna extra de banco que aparecia ao lado dos titulares foi retirada. As estatísticas ficam escondidas só enquanto o jogo está parado, para tudo caber sem rolar.

## v18.1 — 2026-11-14
**Partida ao vivo**
- Estatísticas encaixadas abaixo da lista do segundo time, em formato compacto (número, nome e barra fina). Numa tela de 1900×910 tudo cabe sem rolar.
- Lance a lance mais largo (cerca de 36% da tela) e campinho um pouco menor.
- Bolinha e nome do jogador maiores no campinho.

**Pausa (intervalo, expulsão ou botão de substituições)**
- Sai a janela grande de substituições. No lugar dela fica uma barra fina com o motivo da parada, formação, estilo e marcação, as trocas escolhidas e os botões Confirmar / Voltar ao jogo.
- O campinho diminui e o banco aparece ao lado dos seus titulares, pela ordem das posições, com força e energia. Os titulares também mostram a força.
- Para trocar: clique num reserva e num titular (em qualquer ordem), ou arraste o reserva até o jogador no campinho ou na lista. A troca fica marcada (⬇ sai / ⬆ entra, e o nome de quem entra aparece no campinho). Cada troca tem ✕ para desfazer, e clicar de novo no jogador também desfaz. Nada vale até confirmar, sempre respeitando o limite de trocas e de paradas.

**Expulsão**
- A formação se mantém: no lugar do expulso fica uma vaga vazia (bolinha tracejada) no campinho. Arraste um jogador seu para a vaga para ele mudar de posição (a posição de onde ele saiu fica vazia). O jogo continua parando na expulsão do seu time, para substituir ou só voltar ao jogo.

## v17.7 — 2026-11-14
**Olheiros (Meu Clube → Olheiros)**
- A página abre com a lista dos seus olheiros. Cada um mostra o destino e o progresso da observação atual: barra, percentual e quantos jogadores ele já conhece.
- Clique num olheiro para ver os jogadores que ele observou: força, físico ou potencial, conhecimento e proposta para garotos da base. Ali também se troca o destino ou se demite.
- Quando um olheiro termina de observar o destino, chega uma notícia e o cartão dele fica verde, com "Para onde ele vai agora?" para escolher o próximo destino. Olheiro que terminou ou que está sem destino conta como pendência no número vermelho do Meu Clube.
- Nova aba "⭐ Jogadores observados": na lista de um olheiro, "⭐ Observar" guarda o jogador (com pelo menos 50% de conhecimento). A ficha guardada é a do ano em que foi observado (estática) e mostra onde ele está agora. A lista vale enquanto você estiver no clube e zera ao trocar de clube.
- Reobservar: novo destino "⭐ Reobservar os jogadores acompanhados". O olheiro estuda só eles, 3x mais rápido, e a ficha guardada é atualizada para o ano atual. Fichas de anos anteriores aparecem marcadas com ⏳.

**Base**
- Limite de 20 jogadores na categoria de base. Com a base cheia não chegam garotos novos, e não dá para tirar garotos de outros clubes até liberar vaga.

## v17.3 — 2026-11-14
- Em alta: o jogador perde o status se ficar 2 jogos seguidos sem entrar em campo (no banco, fora da lista ou suspenso). Aparece uma notícia quando isso acontece com um jogador seu. Entrar em campo zera a contagem.

## v17.2 — 2026-11-13
- Fase do jogador (em alta / em baixa) zera quando a temporada acaba e quando ele se machuca; recomeça a contar a partir dos próximos jogos.
- Insatisfação por não jogar (😒) também zera no início de cada temporada.
- Escalação: jogador suspenso no campeonato do próximo jogo aparece com o nome em vermelho na lista do elenco.

## v17.1 — 2026-11-13
- Destaques da temporada: ao clicar em "Iniciar temporada", aparece antes uma tela com o que marcou o ano: campeão do Brasileiro (com 2º e 3º e o técnico), campeão da Copa do Brasil (vice e placar da final), melhor do mundo, melhor do Brasileiro, artilheiros, assistências, melhores técnicos (campeões e os que mais superaram o esperado), clubes que mais venderam camisas, maiores transferências e o resumo do seu clube. Depois é só clicar em "Iniciar temporada" para seguir.
- Táticas do jogo continuam valendo: formação, estilo e marcação mudados durante a partida viram a tática do time depois do jogo (com os titulares redistribuídos na formação nova).
- A partida só para na expulsão de um jogador do seu time (a do adversário não para mais).
- Próximo jogo: a posição no Brasileiro fica acima do brasão (não cobre mais o escudo) e o "ver escalações" saiu, deixando os escudos alinhados. Clicar no rival continua abrindo as escalações e os últimos 5 resultados.
- Camisas: todos os clubes vendem camisas (já era assim; confirmado no ranking dos destaques).

## v17.0 — 2026-11-13
- Loja: a camisa agora custa R$ 200 e vende muito mais (Flamengo: ~130 mil camisas por ano). O clube fica com 30% de cada camisa vendida; os outros 70% vão para a fornecedora do material esportivo. Outros produtos da loja continuam entrando para o clube. A página mostra camisas vendidas, total em vendas, quanto ficou para o clube e, por jogador, vendas e parte do clube. Receita do clube por ano: de ~R$ 1,5 mi (Mirassol) a ~R$ 10 mi (Flamengo), conforme torcida, humor, estrelas e títulos.
- Partida: no painel de substituições, o banco aparece pela ordem das posições, e os titulares também mostram a força ao lado do nome.
- Partida: as listas ao lado do campinho mostram só os jogadores em campo dos dois times (sem o banco e sem quem saiu).
- Campeonatos → Copa do Brasil: não mostra mais os campeões de outros anos (continuam na aba Histórico).
- Rival antes do jogo: mostra só os últimos 5 resultados.
- Escalação: no próximo jogo do Brasileiro, a posição de cada clube na tabela aparece em cima do brasão (na Copa não aparece).
- Confiança: vitórias agora aumentam mais a confiança da diretoria e do elenco (não só da torcida).
- Escalação: a lista do elenco ficou um pouco maior (letra e espaçamento), mantendo a rolagem própria ao lado do campinho.

## v16.6 — 2026-11-13
**Partida**
- Acréscimos em cada tempo, conforme o que parou o jogo (gols, cartões, trocas, lesões): em média ~2 minutos no 1º tempo (1 a 4) e ~4 no 2º (1 a 7). O relógio mostra 45 +2, 90 +4…; o lance a lance anuncia os acréscimos e marca os lances como 90+3'.
- Parada no intervalo: o jogo para e abre o painel de substituições e tática. As trocas do intervalo não contam como parada.
- Parada em toda expulsão (dos dois times): o jogo para; você substitui (se ainda puder) ou só volta ao jogo.
- Troca pendente: cada troca escolhida tem um botão "✕ Cancelar" para desfazer só ela antes de confirmar.
- Trocar arrastando: no campinho ou na lista do seu time, arraste um jogador sobre outro em campo para trocarem de posição (livre). Arraste um reserva (o banco aparece na sua lista) sobre um jogador em campo para substituir, respeitando o limite de trocas e de paradas.
- Nome do jogador na cor do cartão (amarelo ou vermelho) na lista e no campinho.
- Fim de jogo: resultados dos outros jogos da rodada num quadro lá embaixo, depois das estatísticas.

**Campeonatos**
- Cartões e suspensões valem só no campeonato em que aconteceram: suspenso no Brasileiro joga a Copa do Brasil e vice-versa. Cada campeonato zera os seus no fim dele.
- Confiança (diretoria, torcida e elenco) continua de um ano para o outro, sem voltar a 50; só a avaliação de fim de ano da diretoria mexe nela. Volta a 50 só ao assumir outro clube.

**Telas**
- Fase "em alta": três setas verdes empilhadas, com brilho metalizado (no lugar do 🔥).
- Aba Meu Clube: número azul com as notícias não lidas (ao lado do número vermelho de pendências).
- Barras de rolagem no visual do jogo (verde).
- Escalação: a lista do elenco ficou mais compacta e com rolagem própria, e o campinho fica parado ao lado. Dá para arrastar qualquer jogador sem rolar a página.

## v16.2 — 2026-11-13
Nova tela da partida ao vivo, ocupando a tela inteira:
- Placar em cima. À esquerda: campinho tático e, ao lado dele, a lista de quem está em campo nos dois times; estatísticas logo abaixo. À direita: lance a lance numa caixa de tamanho fixo, com rolagem própria (não estica mais a tela).
- Campinho com as duas formações (casa ataca para a direita, visitante para a esquerda) na cor de cada clube; se as cores forem parecidas, o visitante usa a segunda cor. Cada jogador tem a posição na bolinha, o nome e uma barrinha de energia. Amarelo aparece como cartão na bolinha e quem marcou ganha uma ⚽. Expulsos, machucados e substituídos saem do campinho; mudanças de formação aparecem na hora.
- Lista de cada time: energia caindo em tempo real, ⚽ para gol (⚽x2, ⚽x3…), 👟 para assistência (👟x2…), cartão amarelo ou vermelho, 🚑 para machucado, ⬆ e o minuto para quem entrou. Quem saiu fica no fim da lista, apagado, com o minuto da saída.
- Painel de substituições e tática e as notas do fim de jogo aparecem no topo da coluna da esquerda.
- No celular a tela vira uma coluna: campinho, listas, estatísticas e, por último, o lance a lance.

## v16.1 — 2026-11-12
- Correção: ao abrir "Substituições e tática" durante a partida o jogo podia travar. A janela tinha altura fixa e não rolava; com o painel aberto, os botões "Confirmar" e "Voltar ao jogo" ficavam fora da tela e, com o jogo parado, nada respondia.
- Partida ao vivo agora ocupa a tela inteira, com rolagem; placar e escudos maiores; estatísticas sempre visíveis na lateral (abaixo do lance a lance no celular).
- A barra de botões fica fixa embaixo. Com o painel aberto, o botão de substituições vira "▶ Voltar ao jogo"; a tecla Esc também volta ao jogo.
- Lance a lance: eventos do time da casa à esquerda e do visitante à direita, com a cor de cada clube; avisos gerais (início, intervalo, fim) no centro. Defesas do goleiro aparecem do lado de quem defende.

## v16.0 — 2026-11-12
**Confiança, carreira de técnico e mercado de técnicos**
- Confiança no técnico (você): diretoria, torcida e elenco, de 0 a 100, aparecem no topo ao lado do nome do clube. Tudo começa em 50 ao assumir um clube.
  - Torcida: vitórias, derrotas e títulos.
  - Elenco: resultados e punições (multas pesam; rescisões também).
  - Diretoria: resultados, colocação comparada ao que o elenco promete, caixa negativo e o balanço financeiro do ano.
  - Demissão quando a soma fica abaixo de 80 ou qualquer uma fica abaixo de 20. Aviso nas notícias quando alguma está baixa, e alerta "cargo em risco" no Meu Clube.
  - Títulos dão um grande impulso (Brasileiro mais que Copa); eliminação na Copa irrita a torcida.
- Reputação do técnico: sobe com títulos e campanhas acima do esperado, cai com demissões. Define quais clubes se interessam por você.
- Propostas de emprego chegam no 1º dia de janeiro, abril, julho e outubro, conforme a reputação e o momento do clube que procura técnico. Empregado, dá para aceitar (troca de clube) ou recusar.
- Demitido: tela "Sem clube" com as propostas (aceitar ou recusar). Pode não haver nenhuma; "Esperar até a próxima janela" avança o tempo, e o clube antigo segue com um técnico novo.
- Técnicos do computador também são demitidos: durante o campeonato (sequência ruim bem abaixo do esperado) e na avaliação do fim do ano. O clube sempre contrata outro na hora; aparece no Social.

**Partida**
- Táticas durante o jogo: no botão "Substituições e tática" dá para mudar formação, estilo, marcação e pressão com a partida rolando.
- Estatísticas da partida: posse, finalizações, no alvo, escanteios e faltas, ao vivo, no fim do jogo e no calendário (jogos já disputados).

**Jogadores**
- Fase e moral: as últimas 5 notas definem a fase (🔥 em alta rende +3%, 🥶 em baixa −3%). Quem fica 6 jogos sem entrar fica 😒 insatisfeito (−2% e perde apego). Aparece na escalação e na ficha.
- Empréstimos (só na janela, até o fim da temporada): 🔁 Emprestar na ficha dos seus jogadores e 🔁 Pedir emprestado na dos outros clubes (taxa de 10% do valor de mercado; o dono quase nunca libera titular). Emprestado não pode ser vendido, rescindido nem colocado à venda; jovens até 23 anos que jogam 10+ jogos podem evoluir +1. Volta na virada do ano. Lista dos seus emprestados em Financeiro → Elenco e marca EMP na escalação.

**Meu Clube**
- 🔭 Olheiros (até 3): mercado com nível 1 a 5 e salário anual (pago no fim do ano; aparece no pagamento do Financeiro). Mande cada um observar o profissional ou a base de um clube. Por dia ele estuda 1 jogador (nível 5: 2); quanto maior o nível, mais rápido (nível 1 ≈ 17 dias por jogador, nível 5 ≈ 5).
  - Com 50% de conhecimento aparece a estimativa de força, físico e potencial; com 100%, o valor exato (também na ficha do jogador, marcado com 🔭).
  - Proposta por garotos da base de outros clubes, na própria página dos olheiros: cara (mínimo R$ 1,5 mi, promessas bem mais) e difícil (4% a 30% de chance; melhor com olheiro de nível alto na base desse clube). Recusou, só no ano seguinte.
  - O conhecimento cai pela metade a cada virada de ano (os jogadores evoluem).
- 🛍️ Loja oficial: receita a cada rodada do Brasileiro para todos os clubes (uma linha por ano nas Movimentações), conforme torcida, humor da torcida, estrelas e títulos. Página com faturamento, previsão, fatores e o ranking das camisas mais vendidas.

**Saves**
- Salvamento automático (ligado por padrão; ⚙ → "Salvamento automático"): grava no espaço atual depois de cada jogo, de simular, da virada de ano e da troca de clube. Precisa ter salvo uma vez para escolher o espaço.

**Correção**
- A fase do jogador tinha o mesmo nome de uma função antiga (aproveitamento do time, usada na bilheteria e no humor da torcida), que acabava substituída. Separadas.

## v15.9 — 2026-11-12
- Correção dos saves: na v15.8, saves grandes (muitas temporadas) não apareciam. O jogo tentava copiar o save antigo dentro do localStorage, que tem limite de poucos MB; a cópia falhava em silêncio e o espaço 1 ficava vazio. O save antigo nunca foi apagado.
- Os 5 espaços agora ficam no IndexedDB do navegador (aguenta saves de vários MB). Ao abrir o jogo, o save antigo e os da v15.8 são copiados para lá; o original só é apagado depois de conferir que a cópia ficou igual. Se o IndexedDB não funcionar, o jogo usa o localStorage e o espaço 1 continua lendo o save antigo.
- Se um save não abrir, a mensagem agora mostra o motivo e avisa que ele continua guardado.

## v15.8 — 2026-11-12
- 5 espaços de save: "Carregar Jogo" (menu) e ⚙ → "Salvar em outro espaço…" mostram os 5 espaços com clube, técnico, temporada e data. O primeiro "Salvar jogo" pede o espaço; depois salva sempre no mesmo. Dá para apagar (com confirmação) e substituir. O save antigo vira o espaço 1.
- Pasta de saves: nova pasta `saves` dentro do jogo. No Chrome/Edge, escolha essa pasta no jogo e cada save também vira o arquivo save1.json … save5.json nela ("Da pasta" carrega de volta). Em qualquer navegador: Exportar (baixa o arquivo) e Importar (traz um arquivo para um espaço). Instruções em `saves/LEIA-ME.txt`.
- Fator casa: o mandante, motivado pela torcida, rende 6% a mais (antes era um bônus pequeno que quase não aparecia). Resultado em 1.520 jogos: mandante vence 48,8%, empate 24,9%, visitante 26,3%; média de gols mantida (2,32). A barra do próximo jogo mostra "fator casa +6%" quando você joga em casa.
- Galeria de troféus: um quadro para cada campeonato (Brasileiro e Copa do Brasil) com todas as taças dele, menores, com o ano; passando o mouse aparece a campanha.
- Calendário: no dia do jogo, a taça do campeonato aparece no canto superior direito (escudo = Brasileiro, taça = Copa do Brasil).
- Notícias do Meu Clube: carta ao lado de cada notícia; clique para marcar como lida (vira carta aberta e a linha fica mais apagada) ou como não lida. Botão "Marcar tudo como lido" e contador de não lidas. A lista guarda até 80 notícias.
- Financeiro → Movimentações: os prêmios da Copa do Brasil aparecem numa linha só por ano ("Copa do Brasil 2026") com o total.
- Copa do Brasil sem o emoji de taça no nome (Campeonatos e Histórico).

## v15.4 — 2026-11-12
- Meu Clube: Dirigentes, Sócio torcedor, Galeria de troféus e Hall da Fama agora abrem como páginas no lugar da página do clube (não mais como janela por cima), com o botão "← Voltar para Meu Clube" no topo. Clicar na aba Meu Clube também volta para a página principal. Links de outras telas (ex.: "Contrate um dirigente" no Financeiro) abrem a página direto.

## v15.3 — 2026-11-12
- Troféus desenhados: Campeonato Brasileiro = escudo em madeira com placa prateada e bola; Copa do Brasil = taça alongada prateada com detalhes dourados. Aparecem na galeria de troféus (Meu Clube e Clubes), no aviso de campeão de cada competição e no centro do chaveamento da Copa.

## v15.2 — 2026-11-12
- Histórico: nova lista "Competição" para escolher entre Campeonato Brasileiro e Copa do Brasil. A Copa tem "Todo o tempo" (campeão, vice, placar da final, artilheiro, assistências e melhor jogador de cada ano) e a página de cada ano, com as oitavas, quartas e semifinais (fases guardadas a partir desta versão).
- Galeria de troféus (Meu Clube e Clubes): os títulos da Copa do Brasil aparecem junto com os do Brasileiro.

## v15.1 — 2026-11-11
- Escalação: o destaque de força alta agora tem três cores, com os mesmos efeitos (linha em negrito, dados coloridos e reflexo de luz no nome e na força): força 100 = dourado; 101 a 109 = vermelho; 110 (o máximo) = roxo.

## v15.0 — 2026-11-11
**Copa do Brasil (novo campeonato)**
- 16 clubes: os 16 melhores do Campeonato Brasileiro do ano anterior (no primeiro ano, os 16 mais fortes).
- Sorteio equilibrado em chaveamento com dois lados: os 8 melhores pegam os 8 piores nas oitavas, e os cabeças 1 e 2, 3 e 4, 5 e 6, 7 e 8 ficam em lados opostos.
- Oitavas, quartas e semifinal em ida e volta (a volta é na casa do mais bem colocado); final em jogo único. Empate no total: pênaltis.
- De março a agosto, sempre em quartas-feiras. A torcida comparece em peso: com ingresso em preço normal, os estádios lotam.
- Premiação por fase: quartas R$ 5 mi por clube, semifinal R$ 10 mi por clube, campeão R$ 50 mi, vice R$ 20 mi.
- Prêmios individuais da Copa: artilheiro, líder de assistências e melhor jogador (contam para as estrelas). Título da Copa conta para o jogador, para a galeria de troféus, para os títulos do clube e para os rankings.
- Números da Copa são separados dos do Brasileiro (artilharia, nota); a carreira e a ficha do jogador somam os dois.
- "Jogar" passa direto os dias em que seu clube não joga e para no seu próximo jogo, do Brasileiro ou da Copa. "Simular temporada" joga os dois campeonatos. O ano só vira quando os dois terminam.
- Calendário do Meu Clube mostra os jogos da Copa (🏆), com detalhes ao clicar. A partida ao vivo mostra quem passou de fase.
- Saves em andamento: a Copa começa na próxima temporada.

**Campeonatos**
- A aba "Campeonato" virou "Campeonatos": escolha entre Campeonato Brasileiro e Copa do Brasil. A Copa mostra o chaveamento (oitavas, quartas e semi dos dois lados, final no meio), datas, artilheiros e assistências da Copa e os campeões anteriores.
- O campeonato passou a se chamar Campeonato Brasileiro.
- Calendário: o Brasileiro vai de fevereiro a agosto, com os jogos espaçados (domingos, e algumas quartas quando há muitas rodadas). A janela de transferências continua de 2 a 10 de janeiro.
- Intervalo mínimo de 3 dias entre um jogo e outro.

**Hall da Fama**
- A coluna-alvo de cada ranking ganhou uma borda.
- Total de prêmios: a coluna Total vem logo depois da situação.
- Melhor do campeonato, Artilharias e Lideranças de assistências: só Total, Liga (Brasileiro) e Copa (Copa do Brasil).
- Melhor do mundo: só a quantidade de prêmios.
- Clubes → Ranking de todos os tempos: colunas de Brasileiros e Copas; ordenar por títulos soma os dois.

**Escalação**
- Jogador com força acima de 100: todos os dados da linha em negrito e o nome com o mesmo reflexo dourado da força.

## v14.5 — 2026-11-11
- Financeiro → Movimentações: ao abrir um ano, os lançamentos aparecem do que mais deu dinheiro ao que mais deu prejuízo.
- Hall da Fama: a coluna do ranking escolhido agora vem logo depois da coluna de jogos (J). Na tabela de prêmios, logo depois da situação; "Total de prêmios" continua com o Total no fim. O Hall da Fama do clube voltou à ordem com "Jogos pelo clube" antes da coluna do ranking.
- Escalação: jogador com força acima de 100 não tem mais a linha dourada; agora o nome, os gols/assistências, a força e o físico ficam em dourado, e a força tem um reflexo de luz passando pelo número.

## v14.4 — 2026-11-11
- Premiação do campeonato 50% maior: com 20 clubes, total ≈ R$ 54,3 mi (campeão ≈ R$ 5,2 mi, último ≈ R$ 259 mil).
- Hall da Fama: a coluna do ranking escolhido vem logo depois do jogador (ex.: ranking de Nota → Nota; de Assistências → Assist.), destacada. Vale para todos os rankings, menos "Total de prêmios", que continua com o Total no fim. Também no Hall da Fama do clube.
- Escalação: jogador com força acima de 100 fica com um tom dourado discreto na linha (com uma faixa dourada à esquerda e a força em dourado), sendo titular ou não.

## v14.3 — 2026-11-11
- 6 clubes novos: Athletico (Ligga Arena), Coritiba (Couto Pereira), Fortaleza e Ceará (Arena Castelão), Mirassol (Maião) e Red Bull Bragantino (Nabi Abi Chedid), com escudos em `img/` (athletico, coritiba, fortaleza, ceara, mirassol, bragantino .png). Agora são 20 clubes e 38 rodadas.
- Saves em andamento: o campeonato atual não muda; os clubes novos recebem elenco, base, caixa e técnico e entram no campeonato a partir da próxima temporada. Num jogo novo, já começam jogando.
- Calendário: com mais rodadas o campeonato vai além de maio — com 20 clubes, de janeiro até o começo de julho (domingos e algumas quartas).
- Premiação: o total cresce com o número de clubes, para manter os valores por posição (20 clubes: R$ 36,2 mi no total, campeão ≈ R$ 3,45 mi, último ≈ R$ 172 mil).
- Patrocínio: se não houver empresa do porte certo livre na renovação, a menor empresa que sobrou faz proposta (com 20 clubes, ninguém fica sem patrocinador).

## v13.9 — 2026-11-10
- Entrosamento refeito: cada jogador tem seu entrosamento com o clube (0 a 100), que cresce com o tempo de casa — a cada rodada de treino ganha 1,2% do que falta para 100, e a cada 90 minutos jogados 4,5% (desacelera perto do topo). Quem já está no elenco vai ficando entrosado mesmo sem jogar sempre, então rodar o time quase não pesa.
- O que derruba o entrosamento é colocar recém-chegados no time titular: contratados (transferência ou sem contrato) começam com 20 e levam cerca de meio campeonato jogando para chegar perto de 60; garotos que sobem da base começam com 55. Num jogo novo cada jogador começa entre 55 e 95 (tempo de casa); em saves antigos, 80.
- Entrosamento do time = 85% a média dos 11 titulares + 15% o costume com a formação (8% do que falta por jogo nela). Efeito continua de −3% a +3%. No teste: os times começam entre 69 e 79, chegam a ~93 no fim da temporada e, depois da janela, caem para 66–86 conforme os reforços que contrataram.
- Escalação: o quadro mostra quantos recém-chegados estão no time; passando o mouse aparece quem são e o costume com a formação. A ficha do jogador mostra o entrosamento dele.
- Virada do ano: o entrosamento dos jogadores cai só 5% e o costume com as formações 10%.
- Escalações do rival: no campinho, a camisa mostra a nota média do jogador no ano, em vez da força.

## v13.8 — 2026-11-10
- Entrosamento: na virada do ano cai só 10% (antes caía 25%).
- Entrosamento separado do banco: agora fica num quadro próprio no alto, à direita, logo abaixo dos botões "Escalar automaticamente" e "Limpar escalação" e acima do campinho e do banco.
- Classificação: setinha ao lado da posição mostrando quantas posições o time subiu (▲ verde) ou caiu (▼ vermelho) desde a rodada anterior.
- Financeiro: a lista "Exibir" segue a ordem Elenco, Patrocínios e Movimentações.

## v13.7 — 2026-11-10
- Escalações do rival: o time-base agora aparece num campinho, na formação mais usada, com o jogador que mais começou em cada posição (embaixo, em quantos jogos ele começou ali). Clique no jogador para ver a ficha.

## v13.6 — 2026-11-10
- Entrosamento (0 a 100), exibido na Escalação acima do banco: a cada jogo anda em direção a um alvo — mesmo time e mesma formação = 100; quanto mais titulares trocados, menor o alvo (3 trocas por rodada ≈ 62). Trocar a formação tira 15 na hora e cada titular trocado tira 2 naquele jogo. Afeta o desempenho de −3% (0) a +3% (100). Passando o mouse aparece quanto a escalação atual perde e para onde vai depois do jogo. Vale para todos os clubes; na pré-temporada cai um pouco.
- Escalação: clique no clube rival do próximo jogo para ver as escalações mais usadas nos últimos 10 jogos do ano — formações (quantas vezes cada), o time-base (quem mais começou jogando), entrosamento, estilo de jogo e os resultados com a formação usada.
- Hall da Fama do clube: novos rankings "👕 Mais jogos" e "👔 Técnicos" (ordenados por títulos, com período, temporadas, jogos, V/E/D e aproveitamento pelo clube).
- Clubes: a galeria de troféus pode ser minimizada (clique no título).

## v13.2 — 2026-11-10
- Hall da Fama do clube: a janela ficou mais larga (até 860px), sem a barra de rolagem lateral na tabela. O quadro em Meu Clube mostra só "Hall da Fama" (sem "Top 20").

## v13.1 — 2026-11-10
**Meu Clube**
- 🎟️ Sócio torcedor (ao lado de Dirigentes): mostra quantos sócios o clube tem, a mensalidade, a receita estimada por ano e o recebido no ano. Você escolhe a mensalidade (R$ 10 a R$ 150) com prévia de sócios e receita. Mais sócios quando o time vai bem (vitórias, tabela), tem jogadores estrela e mais títulos; mensalidade cara afasta. A mensalidade entra a cada rodada (uma linha por ano em Movimentações). Todos os clubes têm sócios.
- 🏆 Galeria de troféus: um troféu para cada título, com o ano e a campanha (pontos, V/E/D, gols).
- 🏛️ Hall da Fama do clube (último quadro): top 20 artilheiros, assistências, mais prêmios, mais melhores do mundo e mais títulos — contando só o que o jogador fez pelo clube.
- Títulos: o quadro mostra só a quantidade.
- Vestiário e notícias: a lista fica na altura do calendário e ganha barra de rolagem (mostra todas as notícias do ano).

**Outros**
- Jogadores (pesquisa): filtro por pé (canhoto/destro).
- Premiação do campeonato 30% maior: R$ 19,5 mi → R$ 25,35 mi (campeão ≈ R$ 3,4 mi).

## v12.7 — 2026-11-10
- Propostas recebidas por um jogador que está à venda mostram o 🏷️ ao lado do nome (no aviso de Meu Clube e na notícia do vestiário).

## v12.6 — 2026-11-10
- Clubes: nova opção "Exibir → 🏆 Ranking de todos os tempos", com títulos, temporadas, pontos, jogos, V/E/D, gols e aproveitamento de cada clube (campeonatos encerrados + o atual em andamento). Dá para ordenar por títulos, vitórias, aproveitamento ou pontos; clicar num clube abre a página dele.
- Dirigentes podem vender jogadores: na ficha de um jogador seu, durante a janela de transferências, escolha um dirigente livre e clique em "Designar". A cada dia ele procura um comprador (nível maior = mais chance e melhor preço: ~87% do valor de mercado no nível 1 até ~107% no nível 5). Enquanto vende, fica ocupado e as renovações dele ficam paradas. Se a janela fechar sem comprador, ele desiste. A venda aparece em Meu Clube ("Negócios dos dirigentes") e no vestiário; dá para cancelar pela ficha ou pelo quadro Dirigentes.

## v12.5 — 2026-11-10
**Dirigentes**
- Meu Clube: novo quadro "👔 Dirigentes" ao lado da galeria de troféus. Nele você contrata até 2 dirigentes do mercado (5 candidatos por ano, nível 1 a 5) e pode demitir (multa de metade do salário anual) para contratar outro.
- Salário anual por nível: ~R$ 200 mil (nível 1) a ~R$ 1,7 mi (nível 5), pago no fim do ano junto com a folha (aparece no Financeiro).
- Financeiro → Elenco: cada renovação pendente tem a escolha do dirigente que vai negociar, e o botão "Distribuir entre os dirigentes" divide todas de uma vez.
- Cada dirigente negocia 1 contrato por dia (nível 5: 2 por dia), durante a janela de transferências e nos dias entre as rodadas.
- Quanto maior o nível: mais desconto no salário pedido (3% a 15%), menos a conversa trava e mais chance de convencer quem não quer renovar (12% a 60%).
- Negociação travada: o jogador sobe o pedido; na 3ª vez o dirigente desiste e a renovação volta para você. Aparece em "Vestiário e notícias".
- Renovação fechada: aparece em Meu Clube (quadro "Renovações dos dirigentes") e no vestiário, com o salário e a economia.

## v12.1 — 2026-11-09
- Hall da Fama → Melhores do mundo: nova coluna com a idade do jogador no ano em que ganhou.
- Financeiro → Elenco: clique no título de qualquer coluna (Pos, Jogador, Idade, Força, Salário, Valor de mercado, Contrato) para ordenar; clicar de novo inverte. A coluna ativa fica destacada com ▲/▼.
- Jogadores (pesquisa): nova coluna "Também joga" com as outras posições em que o jogador rende bem (as apagadas ele joga de forma razoável).

## v12.0 — 2026-11-09
**Características dos jogadores**
- Cada jogador tem uma característica, sorteada pela posição de origem, com uma ilustração própria: Finalização, Cabeceio, Chute de longe, Passe, Cruzamento, Drible, Velocidade, Marcação, Resistência e Reflexo (goleiros).
- Por posição: goleiro = reflexo ou passe; zagueiro = marcação, cabeceio, passe ou velocidade; laterais = cruzamento, velocidade, marcação ou resistência; volante = marcação, passe, resistência ou chute; meias = passe, drible, chute, resistência, cruzamento ou velocidade; atacantes = finalização, cabeceio, chute, drible ou velocidade (atacante não tem marcação).
- Efeitos na partida: finalização chuta mais e converte mais; cabeceio faz mais gols (zagueiro com cabeceio marca bem mais); chute de longe arrisca mais e converte um pouco mais; passe e cruzamento dão mais assistências (passe também fortalece o meio); drible e velocidade fortalecem o ataque; marcação fortalece a defesa (e faz um pouco mais de faltas); resistência cansa 15% menos; reflexo fortalece a defesa e faz mais defesas.
- A característica aparece na ficha do jogador; na escalação há a opção "Característica" em Exibir. Saves antigos: os jogadores ganham uma característica ao carregar.

**Outros**
- Hall da Fama: os rankings de prêmios (Total de prêmios, Melhor do mundo, Melhor do campeonato, Artilharias, Lideranças de assistências) mostram uma tabela de prêmios: quantos de cada o jogador ganhou e o total, com a soma da lista no fim. "Melhor do mundo" virou um ranking novo e passou a contar no total de prêmios.
- Premiação do campeonato 50% maior: total de R$ 13 mi → R$ 19,5 mi (campeão ≈ R$ 2,6 mi).

## v11.6 — 2026-11-08
- Estrelas de melhor do mundo: 1 e 2 prêmios = estrelas vermelhas; 3 = as vermelhas viram uma estrela roxa; 4 = roxa + vermelha; 5 = uma estrela azul; a partir daí, +1 azul a cada prêmio (6 = 2 azuis, 7 = 3 azuis…). Só muda o desenho: os efeitos continuam contando cada prêmio.

## v11.5 — 2026-11-08
- Bônus do CT da base e do centro de treinamento um pouco menores (nível 5, antes → agora):
  - CT da base: +1 extra por ano 75% → 50%; teto do potencial +5 → +4 (garotos por ano continuam 1/2/3).
  - Campos de treino: 50% → 35% de chance de +1 por ano.
  - Academia: −7,5 → −5,5 de cansaço por jogo; veteranos 50% → 40%.
  - Equipe médica: −40% → −30% de lesões; recuperar 2 jogos por rodada 80% → 50%.
  - Cantina: +20% → +15% de recuperação por dia.
  - Piscina: +10 → +8 de apego por ano.
  - Análise de desempenho: +3% → +2,5% de rendimento.
- Liderança (chance de ser bom capitão): além da idade, agora cresce com as conquistas. Cada prêmio individual (melhor do campeonato, artilharia, assistências) +0,25, cada título +0,15, cada melhor do mundo +0,4, até +1,5 no total. Vale também para os prêmios que os jogadores já ganharam.

## v11.4 — 2026-11-07
- Escalação: a linha de status mostra também o tamanho do elenco, ex.: "Elenco: 24/32 · Titulares: 11/11 · Reservas: 10/10".
- Elenco máximo passou de 30 para 32 jogadores (todos os clubes).

## v11.3 — 2026-11-07
- Salários acompanham o valor de mercado: o salário justo é ~14% do valor de um jogador no auge (mínimo R$ 60 mil). Ex.: força 75 ≈ R$ 280 mil/ano, 85 ≈ R$ 1,1 mi, 90 ≈ R$ 2,3 mi. Antes ia só até R$ 200 mil (teto de R$ 300 mil na renovação), e um craque de R$ 17 mi ganhava 1% do valor dele.
- Garotos até 20 anos ganham 70% do justo, de 21 a 23 anos 85%, veteranos de 34+ 80%; estrelas ganham mais.
- Vale para jogadores novos, renovações (que também consideram desempenho e apego), contratações sem contrato e transferências.
- Reajuste anual: na virada do ano, quem evoluiu e ficou abaixo de 85% do salário justo ganha aumento automático. Aparece uma notícia com quantos jogadores do seu clube foram reajustados e o impacto na folha. Em saves antigos, isso acontece na próxima temporada.

## v11.2 — 2026-11-07
- Escalação: as opções "Gols na temporada" e "Gols na carreira" viraram "Gols/assistências", e a coluna mostra os dois juntos, ex.: 1/0 (1 gol, 0 assistências).

## v11.1 — 2026-11-07
- Premiação do campeonato 30% maior: o total passou de R$ 10 milhões para R$ 13 milhões, dividido do 1º ao último colocado como antes.

## v11.0 — 2026-11-07
- Pé: na posição de origem o pé não muda nada (nem bônus, nem penalidade). Só conta quando o jogador é improvisado num lado que não é o dele.
- Pé dos jogadores novos por posição: laterais quase sempre do lado (LE 90% canhotos, LD 94% destros); meias de lado na maioria (ME 70% canhotos, MD 88% destros); pontas muitas vezes invertidos (PE 55% destros, PD 40% canhotos), porque cortam para o meio para chutar.

## v10.9 — 2026-11-07
- Pé dos jogadores novos agora combina com a posição: quem joga pela esquerda (LE, ME, PE) é canhoto em 80% dos casos, pela direita (LD, MD, PD) destro em 92%; no meio ~1 em 4 é canhoto. Antes era sorteado igual para todos, e muitos laterais-esquerdos saíam destros.
- Campinho: passando o mouse no jogador aparece o pé e o motivo da força mostrada (pé certo para o lado = bônus; pé trocado = −2%; fora de posição).

## v10.8 — 2026-11-07
- Financeiro → Movimentações: as transferências do ano aparecem numa linha só, com o saldo (vendas menos compras) e quantas foram, ex.: "Transferências 2026 (3 vendas, 1 compra)". Vale também para saves antigos.

## v10.7 — 2026-11-07
- Brasão do Atlético Mineiro: o jogo agora usa o arquivo `img/atletico-mineiro.png`.

## v10.6 — 2026-11-07
- Saves antigos: ao carregar, os contratos de patrocínio e as propostas em aberto são reajustados na hora para a escala nova (×2,5). A diferença do ano atual entra no caixa de cada clube ("Reajuste do patrocínio" em Movimentações). Saves já criados na v10.5 não são reajustados de novo.

## v10.5 — 2026-11-07
- Patrocínios: o valor no jogo passou de 8% para 20% do valor real estimado de cada empresa (ex.: Betano até R$ 20 mi/ano, Petrobras até R$ 8 mi, SuperBox até R$ 400 mil). Contratos em andamento se ajustam aos poucos na renegociação anual (no máximo ±15% por ano).

## v10.4 — 2026-11-07
- 11 patrocinadores novos (agora são 25), com valor de acordo com o porte real da empresa (estimativa, em milhões por ano; no jogo vale 8% disso, ajustado pela atratividade do clube):
  Claro 18 · Magalu 16 · Carrefour 15 · Ipiranga 12 · Atacadão 10 · Drogasil 9 · Cimed 8 · Renner 7 · Americanas 6 · Unicred 4 · Growth Supplements 4.
- Com 14 clubes e 25 empresas, sobram opções para todos na hora de renovar.

## v10.0 — 2026-11-07
**Clubes**
- 8 clubes novos: São Paulo, Santos, Grêmio, Internacional, Bahia, Vitória, Cruzeiro e Atlético Mineiro (14 no total, 26 rodadas). Escudos em `img/` (saopaulo, santos, gremio, internacional, bahia, vitoria, cruzeiro, atletico .png); sem o arquivo aparece o escudo com as cores do clube.
- Saves antigos: os clubes novos ganham elenco, base, caixa e técnico; entram no campeonato do ano seguinte (ou já neste, se ele não começou).
- Clube sem patrocinador do porte certo disponível fica com a menor empresa livre (antes o jogo podia travar).

**Banco de reservas e substituições**
- Banco com 10 reservas, mostrado como bolinhas à direita do campinho (de cima para baixo). Arraste ou clique para escalar; na lista do elenco os reservas aparecem com "R".
- "Escalar automaticamente" também escolhe os reservas (goleiro reserva, um de cada setor e os melhores que sobraram); "Limpar" esvazia o banco também.
- Partida ao vivo: botão "🔄 Substituições" para o jogo e mostra quem está em campo (com a energia do momento) e o banco. Máximo de 5 trocas em até 3 paradas; o intervalo não conta como parada.
- Lesão: entra automaticamente o melhor reserva da posição; sem substituição disponível, o time fica com um a menos.
- Os clubes do computador fazem trocas no intervalo e no segundo tempo, tirando os mais cansados.
- A partida agora é simulada minuto a minuto: os jogadores cansam durante o jogo e quem entra descansado rende mais. O cansaço depois do jogo é proporcional aos minutos jogados.

**Cansaço**
- Goleiros cansam bem menos, zagueiros um pouco menos; laterais, pontas, meias e alas um pouco mais.
- Marcação por pressão cansa mais (de +5 para +7).
- Recuperação por dia de descanso um pouco maior, porque agora há mais jogos no meio de semana.

**Obras**
- Estádio: clique no estádio para ampliar. São 5 obras de +10 mil lugares cada, caríssimas (R$ 30 a 55 milhões), e cada uma leva 2 anos para ficar pronta.
- Centro de treinamento: cada obra leva 1 ano; o nível e o bônus só sobem quando ela fica pronta, no começo do ano seguinte.

**Telas**
- Hall da Fama: "Maiores transferências" e "Melhores do mundo" viraram opções na lista "Exibir". Os melhores do mundo aparecem por ano, com jogos, gols, assistências e nota daquela temporada.
- Escalação: "Escalar automaticamente" e "Limpar escalação" ficam à direita, em cima do campinho.
- Meu Clube: a galeria de troféus virou um botão no canto superior direito; clique para ver os troféus.
- Média de gols ajustada para continuar em ~2,3 por jogo.

## v9.5 — 2026-11-07
- A janela de transferências não fecha enquanto o clube estiver sem patrocinador e houver propostas: é preciso assinar uma antes. "Passar o dia" no último dia, "Pular até o fim" e "Simular temporada" levam a Financeiro → Patrocínios, e a barra da janela mostra o aviso.

## v9.4 — 2026-11-06
- Centro de treinamento: cada instalação tem seu preço de obra e manutenção. Campos de treino (mais cara) > equipe médica > piscina > academia > análise de desempenho > cantina (mais barata).
- Janela de transferências agora é antes do campeonato, de 2 a 10 de janeiro. Você passa os dias ("☀️ Passar o dia") sem jogar; os outros clubes negociam a cada dia. Dá para pular até o fim da janela. A 1ª rodada só pode ser jogada depois que ela fecha.
- "Simular temporada" passa a janela direto e joga as rodadas.
- Escalação: formação e estilo de jogo foram para a direita, abaixo do campinho.

## v9.3 — 2026-11-06
- Meu Clube: "Vestiário e notícias" fica à esquerda e o calendário, menor, à direita (em telas estreitas um fica embaixo do outro).

## v9.2 — 2026-11-06
- O calendário de Meu Clube virou uma folhinha mensal, de domingo a sábado, com setas ◀ ▶ para trocar de mês.
  - Os dias de jogo mostram o brasão do adversário, casa ou fora e o placar.
  - Cores: verde para vitória, vermelho para derrota, cinza para empate e amarelo para o próximo jogo.
- Clicar no dia do jogo abre os detalhes:
  - Jogos já disputados: placar, público, bilheteria, melhor em campo e o resumo (gols, expulsões, lesões).
  - Jogos futuros: casa ou fora, dias de descanso e posição dos dois times na tabela.
- O resumo detalhado só existe para jogos disputados a partir desta versão.

## v9.1 — 2026-11-06
- Categoria de base: agora chega só 1 garoto novo por ano. Com o CT da base no nível 3 chegam 2, e no nível 5, 3. Antes chegavam 3 por ano.
- Saiu o limite de promoções da v9.0 (que foi um engano): o técnico volta a poder subir quantos jogadores quiser.

## v9.0 — 2026-11-06
**Confirmações e técnicos**
- Assinar patrocínio, simular a temporada e voltar ao menu pedem confirmação dentro do jogo, sem a janela do navegador.
- Técnicos dos outros clubes têm um perfil escondido: gastador, conservador, de projeto (prefere jovens e investe em estrutura) ou equilibrado. O perfil define compras, propostas e obras.

**Calendário**
- O campeonato vai de janeiro a maio. As rodadas são em domingos e, às vezes, em quartas.
- Meu Clube mostra o calendário com data, dia da semana, adversário, placar e dias de descanso. O topo mostra a data da próxima rodada.
- O cansaço segue os dias de descanso: jogando uma vez por semana quase não cansa, duas vezes na semana já pesa.
- Escalação automática: jogador muito cansado perde a vaga para um mais descansado.

**Escalação**
- Ao arrastar um jogador aparece um cartão dele (camisa, nome, posição e idade), e não mais a linha inteira da tabela.
- Campinho com marcações: grandes e pequenas áreas, marcas do pênalti, centro, linha do meio e escanteios.
- 3 formações novas: 4-1-4-1, 3-4-3 e 4-3-1-2.
- Estilo de jogo: equilibrado, ofensivo ou defensivo.
- Marcação: normal, pressão ou recuada.
- Os estilos mexem no ataque, no meio, na defesa, na quantidade de chances, nos cartões e no cansaço. Os clubes do computador escolhem os deles a cada temporada.
- Sugestão de capitão:
  - Aparece no começo do ano e some depois que você escolhe os 3 capitães.
  - Volta se algum capitão sair do clube.
  - Se nenhum dos 3 capitães estiver entre os titulares, aparece um aviso.

**Clube e finanças**
- Galeria de troféus em Meu Clube e em Clubes.
- Centro de treinamento, aberto pelo link ao lado do estádio em Meu Clube: 6 instalações com 5 níveis cada, para todos os clubes. As melhorias ficam no clube mesmo quando o técnico sai.
  - Campos de treino: evolução.
  - Academia: menos cansaço e veteranos caindo mais devagar.
  - Equipe médica: menos lesões e recuperação mais rápida.
  - Piscina e lazer: apego ao clube.
  - Cantina e nutrição: recupera mais energia.
  - Análise de desempenho: rendimento nas partidas.
- Centro de treinamento: obras caras (de R$ 2 mi a R$ 16 mi), uma por instalação por ano. A manutenção anual aparece no Financeiro.
- Categoria de base: só 1 jogador sobe por ano. Com o CT da base no nível 3 sobem 2, e no nível máximo, 3.
- Financeiro → Elenco: botão "Vender" coloca o jogador à venda. Chegam mais propostas, mas abaixo do valor de mercado.

**Estrelas e prêmios**
- Estrela prateada: 4 prêmios individuais (melhor do campeonato, artilheiro, líder de assistências) em 3 temporadas.
- Estrela dourada: fazer o feito da prateada mais de uma vez.
- Novo prêmio de melhor do mundo, com uma estrela vermelha por prêmio.
- As estrelas aparecem ao lado do nome na escalação, no campinho, em Clubes e na ficha.
- Efeitos das estrelas: pedem salários maiores, valem mais no mercado, levam mais torcedores ao estádio e evoluem mais.
- Força máxima de 100 para os jogadores normais e de 110 para quem tem estrela.
- Os jogadores evoluem até cerca de 28 a 31 anos e caem a partir dos 32.

**Social e Hall da Fama**
- Social: cada caixa mostra 10 eventos, com setas para os próximos 10.
- Hall da Fama: as 20 maiores transferências da história.
- Histórico: melhor do mundo de cada temporada.

## v8.5 — 2026-11-05
- Compra de jogador: quando o clube faz contraproposta, aparece o botão "Aceitar por R$ …".
  - A contraproposta vale enquanto a janela estiver aberta, mesmo depois das 3 tentativas.
- Social: só mostra o ano atual e é apagado no começo de cada temporada.
  - Ficam só os fatos da virada do ano: aposentadorias e jogadores sem clube.
  - Os destaques jovens são calculados com os números da temporada atual.
  - Nova seção de patrocínios.
- Menos cartões: cerca de 2,7 amarelos por jogo (antes eram cerca de 3,5).
- Escalação: o botão "Limpar" virou "🧹 Limpar escalação" e remove todos os escalados.
- A aba Meu Clube mostra "!" com a quantidade de pendências: propostas recebidas, multas, renovações, decisões da base e propostas de patrocínio.
- Jogadores com apelido, aumentativo ou diminutivo (Juninho, Carlão, Pezão, Rafinha…), em cerca de 15% dos jogadores novos.
- Jogando fora da posição, o jogador vai se acostumando: cada jogo melhora o encaixe na nova posição (até 0,95), e cerca de 10 jogos já fazem bastante diferença. Avisa quando ele se acostumou.
- Lesões durante a partida (cerca de 1 a cada 3 jogos):
  - O risco é maior para quem tem pouco físico ou está cansado.
  - O jogador sai e é substituído, e o aviso aparece na partida e nas notícias.
  - Fica fora de 1 a 12 jogos, quase sempre poucos, e é marcado com uma cruz vermelha em fundo branco (✚) ao lado do nome.
  - Não pode ser escalado até se recuperar. A pré-temporada recupera todos.
- LAT foi dividido em LE (lateral esquerdo) e LD (lateral direito).
  - Saves antigos convertem os laterais, de preferência pelo pé.
  - O pé ajuda no lado certo.
- Dispensar jogador da base e melhorar o CT agora pedem confirmação dentro do jogo, sem a janela do navegador.

## v8.1 — 2026-11-05
- Financeiro → Movimentações: compras e vendas de jogadores aparecem só como "Transferência", sem o nome do jogador.
- A aba Meu Clube mostra uma exclamação (!) quando chega uma proposta de compra por um jogador seu.

## v8.0 — 2026-11-05
- Financeiro → Patrocínios mostra só o patrocínio do seu clube. O patrocinador de cada clube aparece na aba Clubes.
- O porte das empresas (💰) ficou oculto.
- Financeiro: "Salários dos jogadores" passou a se chamar "Elenco".
- CT da base: só uma obra por ano, para você e para os clubes do computador.
- Elenco principal: limite subiu de 28 para 30 jogadores.
- Patrocínios: valores um pouco maiores (8% do valor real, antes 6%).
- Ficha do jogador: jogos, gols, assistências e nota de cada ano, com o brasão do clube em que ele jogou, mais o total da carreira.
  - Quem mudou de clube no meio do ano aparece com uma linha para cada clube.
  - Saves antigos mostram os anos sem detalhe numa linha "Antes de …".
- Janela de transferências:
  - Abre no começo de cada temporada e fecha depois da 3ª rodada. Durante essas rodadas dá para comprar e vender.
  - Fazer proposta por jogador de outro clube: o clube aceita, recusa ou diz quanto pede, com até 3 tentativas por jogador.
  - O jogador assina por 3 temporadas, com aumento de salário. Jogador muito apegado ao clube pode recusar a mudança.
  - Contratar jogador sem contrato, sem custo de transferência.
  - Os outros clubes fazem propostas pelos seus jogadores, e você aceita ou recusa em Meu Clube.
  - Os clubes do computador também compram entre si.
  - Compras e vendas aparecem no Financeiro e no Social.
- Clubes do computador buscam jogadores sem contrato para fortalecer o elenco.

## v7.6 — 2026-11-05
- Logos reais dos 14 patrocinadores em `img/patrocinio/`. Os arquivos estão em minúsculas e sem espaços (ex.: `betano.png`, `cocacola.png`, `bebidaspoty.png`).

## v7.5 — 2026-11-05
- Braçadeira de capitão agora é branca, com o "C" mais destacado.
- Ficha do jogador: o botão "Tirar do time" saiu (continua só na aba Escalação). No lugar entrou "Rescindir contrato".
- Rescisão: o clube paga uma multa de 50% dos salários que faltam e o jogador sai sem contrato. É preciso marcar "Concordo" e depois confirmar, para evitar clique sem querer.
- Fim do campeonato: as suspensões e os amarelos acumulados zeram.
- 3 amarelos em jogos diferentes = 1 jogo de suspensão. Dois amarelos no mesmo jogo continuam valendo como expulsão.
- Categoria de Base: CT da base (centro de treinamento de juniores), com níveis de 0 a 5.
  - As obras são caras: de R$ 3 mi a R$ 18 mi.
  - Bônus pequeno na evolução dos jovens: chance de +1 de força por ano e potencial um pouco maior.
- CT da base: a manutenção anual aparece no Financeiro (pagamento do fim do ano e movimentações). Os clubes do computador também investem no CT.
- Atacantes (CA, SA, PD, PE) passam a ser os que mais fazem gols no time.
- Financeiro: nova opção "Patrocínios" no menu, mostrando o patrocinador master do clube e os patrocinadores dos outros clubes.
- Patrocínio: um contrato por clube, de 2 anos, com o valor renegociado a cada ano conforme os resultados. O valor do ano entra no caixa no começo da temporada.
- Fim do contrato de patrocínio:
  - A empresa decide se renova.
  - Outras empresas, mais fortes ou mais fracas, também fazem propostas, e você escolhe uma.
  - Cada empresa patrocina só um clube por vez.
- Social: nova seção "Patrocínios".
- 14 empresas reais: Betano, Superbet, Petrobras, Itaú, Caixa, Nubank, Bradesco, Santander, Vale, Inter, Coca-Cola, Tang, Bebidas Poty e SuperBox Brasil.
  - O porte e o valor seguem a estimativa real de cada empresa, em escala de jogo (6% do valor real). Exemplo: Betano, ≈ R$ 100 mi reais, vira R$ 6 mi no jogo.
  - As logos ficam em `img/patrocinio/`. Sem o arquivo, aparecem as iniciais na cor da marca.

## v7.1 — 2026-11-05
- As posições de meio-campo (VOL, MEI, MO, MD, ME) voltam a usar o verde de antes, e as de ataque (CA, SA, PD, PE) o vermelho de antes

## v7.0 — 2026-11-05
**Novas posições**
- Meio-campo: Volante (VOL), Meia central (MEI), Meia ofensivo (MO), Meia direita (MD) e Meia esquerda (ME)
- Ataque: Centroavante (CA), Segundo atacante (SA), Ponta direita (PD) e Ponta esquerda (PE)
- Formações refeitas com as novas posições; nova formação 4-2-3-1
- Campinho com mais linhas (ponta, meia, volante, defesa e goleiro)
- Cada jogador tem um encaixe próprio em cada posição, sorteado quando ele entra no jogo: posições parecidas perdem pouco (ex.: CA → SA), muito diferentes perdem bastante (ex.: CA → ZAG); uns jogadores são mais versáteis que outros
- A ficha dos seus jogadores mostra em quais outras posições ele também joga bem

**Melhor pé**
- Todo jogador tem pé direito ou esquerdo (cerca de 1 em cada 4 é canhoto)
- Efeito pequeno: canhoto rende um pouco mais pela esquerda (ME, PE) e destro pela direita (MD, PD)

**Capitães**
- O técnico escolhe 3 capitães na Escalação
- Na partida, a braçadeira vai para o melhor capitão em campo; se ele for expulso, passa para o próximo
- Cada jogador tem um nível de liderança de 1 a 5, escondido; veteranos tendem a ser melhores
- Com o capitão em campo o time joga mais focado: um bônus pequeno que depende do nível
- Braçadeira (C, C2, C3) na lista e no campinho
- Ser escolhido capitão aumenta a satisfação do jogador
- No início da temporada, Meu Clube mostra sugestões de capitão (a escolha é sua)
- Os clubes do computador quase sempre escolhem o melhor capitão
- Na aba Clubes aparecem os capitães de cada clube, com aviso se estão suspensos

**Social (nova primeira aba)**
- Acontecimentos do futebol, separados por tipo e por temporada: aposentadorias, jogadores em ascensão, jogadores sem clube, contratações, técnicos demitidos ou contratados e transferências
- As duas últimas seções ficam vazias até existirem esses eventos no jogo

**Torcida**
- A torcida fica mais fiel quando o time vence, está no alto da tabela e vem de bons resultados
- Novo indicador de humor da torcida na ficha do estádio
- Preparado para copas de mata-mata, em que o estádio quase sempre vai lotar

**Telas**
- Escalação: opções para exibir o pé, os gols na temporada e os gols na carreira
- Campeonato: mostra sempre a rodada atual, com lista suspensa para ver outra
- Clubes: escolha do clube por lista suspensa, em ordem alfabética
- Jogadores: os números (jogos, gols, assistências, nota) são sempre da carreira
- Financeiro → Movimentações: cada ano aparece com o saldo (positivo ou negativo); clique no ano para ver os detalhes

**Saves antigos**
- Os jogadores MEI e ATA ganham uma das novas posições, além de pé, encaixe e liderança; os capitães são definidos automaticamente

## v6.0 — 2026-11-05
**Contratos**
- Todo jogador tem contrato; no começo do jogo, todos os clubes têm contratos de 2 a 4 anos
- No último ano de contrato o jogador precisa renovar; a negociação vai durante a temporada inteira
- O jogador pede salário e anos conforme a força, os números durante o contrato (nota, gols, assistências) e o apego ao clube
- Negociação em Financeiro → Salários: nova coluna de contrato, aviso RENOVAR e botão Negociar
- Proposta baixa pode ser recusada e deixa o jogador chateado; ele pode desistir de renovar
- O novo salário vale a partir do ano seguinte
- Quem não renovar até o fim da temporada sai de graça e fica sem contrato
- Os clubes do computador também renovam (ou não) seus contratos
- Jogadores sem contrato podem ser contratados pelos clubes do computador; depois de 2 anos sem clube se aposentam
- Lembrete em Meu Clube de quem precisa renovar

**Cartões e disciplina**
- Cartões amarelos e vermelhos durante a partida (cerca de 3,7 amarelos e 0,25 vermelho por jogo)
- Vermelhos podem ser por dois amarelos ou diretos
- Um time com jogador expulso fica mais fraco no resto do jogo
- 3 amarelos ou expulsão = suspensão automática
- Conduta violenta (rara): o tribunal dá de 2 a 10 jogos de suspensão
- Jogador suspenso não pode ser escalado (marca SUSP na lista)
- Conduta violenta no seu time: você escolhe a multa (sem multa, 10, 20, 30, 40 ou 50% do salário), que entra no caixa
- Multa e punição reduzem o apego; sem multa o jogador agradece
- Os cartões entram na nota do jogador e aparecem na ficha

**Partidas**
- Média de cerca de 2 gols por jogo, com 0x0 de vez em quando e goleadas raras (de 7 gols ou mais, muito raras)
- O time pode ter um dia inspirado ou apagado

**Satisfação (apego)**
- Quem chega a um clube começa com satisfação neutra (jovens da base, jogadores contratados)
- Título aumenta a satisfação (mais para quem jogou)
- Punições, multas e negociações aparecem nas notícias de Meu Clube

**Meu Clube**
- Avisos: multas a decidir, contratos a renovar, decisões da base
- Avisos de jogadores novos na base, com as promessas destacadas
- Notícias do vestiário

**Categoria de Base e elenco**
- Todo ano chegam 3 jovens novos na base de cada clube
- Limite de 28 jogadores no elenco profissional para todos os clubes

**Jogadores (nova aba depois de Técnicos)**
- Lista de jogadores de todos os clubes e sem contrato
- Filtros: nome, clube, posição, contrato (último ano, sem contrato), idade mínima e máxima, gols e assistências mínimos
- Números da temporada ou da carreira e ordenação por valor, nota, gols, assistências, jogos, idade ou nome

**Outros**
- Força, físico e salário de jogadores de outros clubes ficam ocultos em todo o jogo; continuam visíveis a nota e o valor de mercado
- Histórico: removida a lista de jogos por rodada
- Histórico: nova opção "Todo o tempo", uma tabela com campeão, vice, artilheiro, líder de assistências, melhor do campeonato e técnico campeão de todos os anos
- Financeiro: a bilheteria aparece em uma linha por ano (total, jogos e público), não mais por rodada
- Saves antigos ganham contratos e as bilheterias são agrupadas por ano

## v5.0 — 2026-11-05
**Categoria de Base**
- Nova aba Categoria de Base, entre Financeiro e Escalação
- Todos os clubes têm base com 10 jovens de 15 a 19 anos, mas você só vê e gerencia a do seu clube
- Força proporcional à idade (cerca de 38 aos 15 anos até 58 aos 19)
- Cerca de 2 em cada 10 jovens são promessas: começam mais fortes e evoluem mais rápido
- Potencial mostrado em estrelas (1 a 5)
- A base evolui todo ano em direção ao potencial
- Salário da base bem menor (R$ 10 mil a R$ 40 mil por ano)
- Ao subir para o profissional, o salário é ajustado para o do profissional
- Dá para subir ou dispensar um jovem a qualquer momento
- Com 20 anos é obrigatório decidir entre subir ou dispensar; só dá para jogar depois de decidir (aviso vermelho na aba)
- Os clubes do computador decidem sozinhos
- Todo ano chegam garotos de 15 a 16 anos para completar as 10 vagas
- Salários da base são pagos no fim do ano e aparecem no Financeiro
- Aposentados não são mais trocados automaticamente por um jovem: o elenco se renova pela base
- Se faltar jogador numa posição, o clube contrata um jogador livre sem custo

**Técnicos**
- Nova aba Técnicos, depois de Clubes
- Ranking de todos os técnicos: clube atual, títulos, jogos, vitórias, empates, derrotas, % de vitórias e aproveitamento
- A carreira de cada técnico mostra os títulos, os clubes por onde passou, o % de vitórias por clube e o desempenho ano a ano, com a posição final

**Hall da Fama**
- Nova aba Hall da Fama, depois de Histórico
- Top 100 jogadores de todos os tempos, em atividade ou aposentados
- O ranking pode ser por nota média (mínimo de 10 jogos), gols, assistências, títulos, total de prêmios, melhor do campeonato, artilharias, lideranças de assistências ou jogos
- Jogadores aposentados ficam guardados com os números da carreira e abrem uma ficha própria

**Outros**
- Títulos de campeão contados por jogador, para quem entrou em campo pelo campeão; aparecem na ficha
- Nova ordem das abas: Meu Clube, Financeiro, Categoria de Base, Escalação, Campeonato, Clubes, Técnicos, Histórico, Hall da Fama
- Saves antigos ganham as categorias de base

## v4.1 — 2026-11-04
- A ficha do jogador mostra os números da temporada e da carreira toda: jogos, gols, assistências e nota média
- Removidos os ícones de prêmios ao lado dos nomes na aba Clubes (os prêmios continuam na ficha do jogador)
- Financeiro: menu suspenso para escolher entre ver os salários dos jogadores ou as movimentações

## v4.0 — 2026-11-04
- Novos clubes: Fluminense (Maracanã) e Botafogo (Nilton Santos), com brasões
- O campeonato agora tem 6 clubes: 10 rodadas, com 3 jogos por rodada
- Com 6 clubes, a premiação de R$ 10 milhões é dividida em 6 partes
- Nova aba Clubes, depois de Histórico, com todos os clubes (o seu também)
- A aba Clubes mostra o técnico, o estádio e a capacidade de cada clube
- A aba Clubes mostra o balanço do ano anterior (lucro ou prejuízo, e de quanto) e o resultado do ano atual até agora
- A aba Clubes mostra o elenco de cada clube, com idade, nota, força, físico e valor de mercado, e o valor total do elenco
- Técnicos fictícios para os clubes controlados pelo computador
- Novo valor de mercado do jogador, calculado pela força, idade e salário
- O valor de mercado aparece na ficha do jogador, no Financeiro e na aba Clubes
- Prêmios individuais contados por jogador: melhor do campeonato, artilheiro e líder de assistências
- Os prêmios aparecem na ficha do jogador, com a quantidade de cada um
- Ícones dos prêmios (⭐ ⚽ 🅰️) ao lado do nome na aba Clubes
- A ficha do jogador abre para jogadores de qualquer clube; o botão de escalar só aparece para os do seu time
- Os jogadores das listas de artilheiros e assistências (Campeonato e Histórico) também abrem a ficha
- Menos gols com assistência (cerca de 65%)
- Gols sem passe são narrados: jogada individual, pênalti, rebote, falta, chute de longe, falha da defesa
- A aba Clube agora se chama Meu Clube
- Ícones à esquerda de cada aba (🏠 💰 📋 🏆 📜 🛡️)
- Saves antigos ganham os clubes novos, os técnicos e os prêmios contados a partir do histórico

## v3.4 — 2026-11-04
- Estádio clicável na página do Clube, que abre a ficha do estádio
- Capacidade de cada estádio: Maracanã 78.838, São Januário 21.880, Allianz Parque 43.713, Neo Química Arena 47.605
- Ticket médio da bilheteria, começando em R$ 45 para todos os clubes
- Você pode alterar o ticket médio do seu clube (R$ 5 a R$ 500)
- Ao mudar o preço, aparece uma estimativa de público e bilheteria para o próximo jogo em casa
- Bilheteria em todo jogo em casa: público × ticket médio vai para o caixa do mandante
- O público depende do preço, do tamanho da torcida, da fase do time e do adversário, e não passa da capacidade do estádio
- Público médio, ocupação, total arrecadado e lista dos jogos em casa na ficha do estádio
- Cada bilheteria aparece nas movimentações do Financeiro, e há um quadro com o total do ano
- Público e bilheteria aparecem no fim de cada partida
- Nova opção "Simular temporada" (na Escalação e na engrenagem ⚙): joga todas as rodadas que faltam sem a partida ao vivo, escalando seu time automaticamente
- Saves antigos recebem o ticket médio de R$ 45

## v3.0 — 2026-11-04
- Premiação do campeonato: R$ 10 milhões divididos entre todos os clubes por posição (com 4 clubes: 1º R$ 4 mi, 2º R$ 3 mi, 3º R$ 2 mi, 4º R$ 1 mi)
- A premiação entra no caixa e nas movimentações de cada clube quando o campeonato termina
- Coluna "Prêmio" na classificação e valor recebido no quadro do campeão
- Abas do jogo (Clube, Financeiro, Escalação, Campeonato, Histórico) agora ficam num menu vertical à esquerda

## v2.9 — 2026-11-04
- Novos clubes: Palmeiras e Corinthians, com brasões
- Escolha do clube por lista suspensa, com prévia do brasão
- Campeonato com 4 clubes em pontos corridos, ida e volta (6 rodadas, 2 jogos por rodada)
- Os outros jogos da rodada são simulados juntos e aparecem no fim da sua partida
- Lista de jogos do Campeonato separada por rodada, com o seu jogo destacado
- Idade em vermelho para jogadores com 32 anos ou mais
- Ao clicar no jogador abre a ficha dele: idade, nota média, força, físico, energia, gols e assistências, salário e apego
- A ficha tem um botão para colocar ou tirar o jogador do time
- Novo atributo Apego (0 a 100, todos começam com 80), mostrado só como carinha
- Nova aba Financeiro, depois de Clube
- Todos os clubes começam com R$ 10 milhões em caixa
- Salários anuais entre R$ 50 mil e R$ 200 mil, de acordo com a força
- Salários pagos uma vez por ano, quando vira o ano
- A aba Financeiro mostra o saldo, a folha salarial, o saldo previsto, os salários de cada jogador e as movimentações
- Todos os clubes guardam finanças, apego e salários, mas você só vê os do seu clube
- Lista suspensa no Histórico para escolher qual campeonato exibir
- Saves antigos são atualizados: os clubes novos recebem elenco e finanças

## v2.5 — 2026-11-04
- Nova aba Clube, antes da Escalação e aberta por padrão
- A página do clube mostra o brasão, nome, cidade, estádio, ano de fundação e técnico
- Ela também mostra os títulos, a posição atual, a força do elenco, a idade média, o craque, o artilheiro e a melhor nota média
- Aposentadoria: cada jogador tem uma idade de aposentadoria sorteada entre 32 e 45 anos, mais comum perto de 38
- A página do clube avisa quem vai se aposentar no fim do ano e lista os aposentados recentes
- Cada aposentado é substituído por um jovem da base (16 a 19 anos) na mesma posição
- Veteranos (32+) perdem força todo ano conforme a nota média do ano anterior: acima de 9 não cai, acima de 7 cai 1, de 5 a 7 cai 2, abaixo de 5 cai 3 (quem não jogou cai 2)
- Os aposentados de cada ano aparecem também na aba Histórico

## v2.2 — 2026-11-04
- Jogar fora de posição agora reduz bastante a força
- O campinho mostra a força real do jogador na posição em que ele está (camisa vermelha quando está fora de posição)
- Jogador que fica sem jogar recupera bem mais energia
- Notas de 3.0 a 10.0 por partida, conforme o resultado, os gols, as assistências, os gols sofridos e as defesas
- Nota média ao lado da idade na lista do elenco
- Notas do seu time mostradas no fim de cada partida
- Coluna de nota nos rankings de artilheiros e assistências
- Brasões do Flamengo e do Vasco (pasta `img/`)
- Nova aba Histórico com o campeão, a classificação final, os jogos, os artilheiros e os líderes de assistências de cada ano
- Prêmio de Melhor do Campeonato: maior nota média, mas só vale quem jogou pelo menos metade dos jogos do seu time
- Melhor do campeonato também aparece no quadro do campeão

## v1.8 — 2026-11-04
- Engrenagem ⚙ no topo da tela do jogo com menu de opções
- Opção "Salvar jogo" (salva no navegador)
- Opção "Voltar ao menu"
- Botão "Carregar Jogo" do menu agora funciona (fica desativado sem save)
- Novo campeonato a cada ano (2027, 2028...), com evolução dos jogadores pela idade
- Lista de campeões anteriores
- Arrastar e soltar jogadores no campinho (da lista para o campo, trocar posições, tirar do time)
- Escalar clicando numa posição do campo e depois no jogador
- Jogador fora de posição rende menos (aviso "!" no campinho)
- Nova característica Físico (fixa, nunca muda)
- Nova Energia de 0 a 100% com barrinha; menos energia = joga pior
- Recuperação de energia depende da idade e do físico
- Artilheiros e líderes de assistências na aba Campeonato

## v1.4 — 2026-11-04
- Botão "Novo Jogo" agora funciona
- Tela para digitar o nome do técnico
- Tela de escolha do time: Flamengo ou Vasco
- Tela principal do jogo com time, técnico, ano e rodada
- Elencos com 20 jogadores (nomes fictícios), posição, idade e força
- Escolha da formação tática (4-4-2, 4-3-3, 3-5-2, 4-5-1, 5-3-2)
- Escalação manual clicando nos jogadores + escalação automática
- Campinho mostrando o time titular na formação
- Campeonato 2026 com 2 jogos (ida e volta) e tabela de classificação
- Botão "Jogar" com partida ao vivo (lances, gols, velocidade 1x/2x/4x e pular)
- Campeão definido ao final (pênaltis se terminar tudo empatado)

## v1.0 — 2026-11-04
- Criação do projeto (`index.html`)
- Menu inicial com título MansFoot
- Botões Novo Jogo, Carregar Jogo, Opções e Créditos (ainda sem função)
- Exibição da versão no menu
