# Alinhavo

![Alinhavo, criação de figurino](marca/alinhavo-assinatura.svg)

**Criação de figurino sobre o croqui.**

Alinhavo é um aplicativo web gratuito para criar figurinos de teatro: da ficha da personagem à prancha final, sobre um croqui ajustável ao corpo de quem vai vestir, com épocas tiradas da literatura de figurino e moda em domínio público.

Acesse: https://gomesreuel.github.io/alinhavo/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25109098.svg)](https://doi.org/10.5281/zenodo.25109098)

## Instalar no celular ou tablet

O Alinhavo funciona como app (PWA): abre em tela cheia, tem ícone próprio e funciona sem internet.

- **Android (Chrome):** abra o site e toque em **Instalar o app** no topo, ou no menu ⋮ → **Instalar app**.
- **iPhone e iPad (Safari):** abra o site, toque em **Compartilhar** → **Adicionar à Tela de Início**.
- Se o link foi aberto dentro do WhatsApp ou do Instagram, abra-o primeiro no navegador (Chrome ou Safari): navegadores internos não instalam apps.

No celular, as abas ficam numa barra fixa embaixo da tela e um espelho do croqui acompanha a rolagem no canto, para ver cada troca de peça, cor ou tecido sem perder o lugar na lista. No tablet e no computador, o croqui fica fixo ao lado do painel enquanto você trabalha.

### Usabilidade (versão 1.1)

- As cinco abas seguem um caminho numerado (Personagem → Época → Croqui → Peças → Prancha), com botão de próximo passo no fim de cada uma.
- Peças escolhidas pelo desenho: cada categoria abre uma faixa de miniaturas da peça no corpo, uma paleta de cores de tinturaria e amostras visuais de tecido.
- Desfazer e refazer (Ctrl+Z e Ctrl+Shift+Z no computador); "Limpar" pode ser desfeito na hora pelo aviso.
- A prancha pronta tem botão de baixar PNG e, no celular, de compartilhar direto pelo WhatsApp, e-mail ou outro app.
- O app lembra a aba e as categorias abertas da última visita.



### Sergipe (Kizomba dos Saberes)

A nova região **Sergipe** tem 21 figurinos em 12 manifestações:
- Parafusos (Lagarto)
- Lambe-sujo e Caboclinhos (Laranjeiras)
- Taieiras: Taieira, Lacraia e Rainha
- Cacumbi: mestre e dançador
- Chegança ou Mourama: almirante cristão e rei mouro
- Guerreiro: Palhaço e Embaixador
- Reisado: Dona do Baile e figura de cordão
- São Gonçalo da Mussuca: Patrão e dançador
- Samba de Pareia
- Samba de Aboio
- Batucada de Estância
- Batalhão

Peças novas:
- chapéu cônico com renda
- cinco saias brancas com renda
- rosto pintado de tabatinga
- tamancos
- kerékexé
- lenço vermelho de mão
- faca e foice de pau

As pinturas corporais de Lambe-sujos e Caboclinhos não são desenhadas: são tradição da própria comunidade e não devem virar fantasia fora dela. Os trajes que a fonte não descreve estão marcados como figurino-tipo.

Fonte: Kizomba dos Saberes, *Manifestações culturais*, https://www.kizombadosaberes.com.br/manifestacoes-culturais

### Aguada em aquarela e paletas harmônicas

- **Modo Aguada:** cada peça é pintada em camadas transparentes em *multiply*, com borda seca descontínua, grão de pigmento e textura de papel. As técnicas vêm da skill [watercolor-svg](https://github.com/ABYR1206/watercolor-svg) (MIT).
- **Variações e "Harmonizar as cores atuais":** paletas geradas em OKLCH a partir da cor principal do figurino, nas harmonias análoga, complementar, tríade e complementar dividida. A claridade varia com o croma fixo, as peças grandes recebem a cor dominante, os adereços recebem o acento, e as zonas barrentas são evitadas. Os princípios vêm da skill [color-expert](https://github.com/meodai/skill.color-expert) (CC BY 4.0).
- **Ajustes da auditoria [Hallmark](https://github.com/Nutlope/hallmark) (MIT):** botões desativados agora mudam o fundo, o texto e o cursor, e não só a opacidade; os rótulos em caixa-alta espaçada passaram a ser escritos normalmente.

### Catálogo de adereços e réplicas

Botão **✦ Catálogo de adereços** (no topo e na aba Peças). Reúne cerca de 100 adereços das referências do Alinhavo, divididos em chapéus, coroas e cocares; máscaras e cabeças; cabelos e tranças; colares e joias; objetos de mão; armações e grandes adereços. Dá para filtrar por região e por dificuldade e para buscar por nome ou material.

Cada ficha tem:
- o modelo desenhado;
- os figurinos e manifestações em que o adereço aparece, cada um com um botão que abre o figurino no croqui;
- as referências;
- os materiais acessíveis: EVA, papelão, papel machê, arame, contas, chapéu de palha, cabo de vassoura, tecido;
- um passo a passo da réplica e os cuidados de segurança;
- o botão **Vestir no croqui** e a opção de imprimir a ficha.

As fichas também mostram uma **foto ilustrativa** de uma réplica feita com materiais acessíveis, gerada no Canva (pasta `fotos/`). Peças sagradas ou de identidade de um povo não ganham foto.

Algumas peças são sagradas ou marcam a identidade de um povo. Essas fichas não trazem passo a passo da réplica e orientam a trabalhar com artistas e consultores desse povo. Objetos de orixás, de povos originários e de matriz africana trazem uma nota de respeito.

## O que o app faz

- **Ficha da personagem:** espetáculo, cena, época, condição social, necessidades de cena, o que o figurino deve contar e a maneira de usar a roupa.
- **Croqui ajustável:** 8, 9 ou 10 cabeças; corpo feminino, masculino ou neutro; largura do corpo; tom do manequim; grade de cabeças e linha de equilíbrio.
- **99 silhuetas de época:** da Grécia antiga aos anos 1920, organizadas como em *Três Séculos de Modas*; referências populares brasileiras; registros históricos de povos originários (Tupinambá segundo Léry, Alto Xingu segundo von den Steinen); e trajes africanos e afro-brasileiros (crioula baiana e malês segundo Querino, iorubás segundo Samuel Johnson, corte axânti segundo Bowdich).
- **Orixás no candomblé:** Exu, Ogum, Oxóssi, Omolu, Xangô, Iansã, Iemanjá, Oxum, Nanã e Oxalá, com roupa (saia de armação, saiote, calçolão, bantés, ojá) e insígnias (adê com chorão, capacete com mariô, filá de palha, oxê, abebé, ofá, xaxará, ibiri, paxorô, ogó), segundo Manuel Querino (1916) e A. B. Ellis (1894). Cada uma traz o lembrete de que roupa de orixá é sagrada e muda de casa para casa.
- **Alagoas, em dois grupos:** *ciclo natalino* (Presépio com o Anjo Gabriel e o Demônio Lusbel; Pastoril com pastoras dos cordões, Diana e Borboleta; Reisado com mestra, figurante e Mateus de cafuringa; Guerreiro com mestre, rainha e Índio Peri; Chegança e Fandango com Almirante, oficial, marujo, maruja e Rei Mouro) e *danças, devoções e cortejos* (Negra da Costa, Quilombo, Samba-de-Matuto, Taieira, Baianas, Coco, Quadrilha, Maracatu de Alagoas, Bumba-meu-boi, Mané do Rosário, Bando da Tapera, Dança de São Gonçalo, Caboclinho do Norte e Cambindas). Os figurinos seguem a pesquisa de Carmem Lúcia Dantas em *Alagoas Popular: Folguedos e Danças da Nossa Gente* (Instituto Arnon de Mello, 2013), além de Mello Moraes Filho.
- **Peças novas para os folguedos:** asas, auréola, chifres e tridente, macacão bicolor, chapéu de reisado de aba dobrada, cafuringa, foice de madeira, quepe, urupemba, faixa de peito, elmo com penacho, chapéu com véu do Mané do Rosário, estola, máscara de papel machê, boina, lenço de cabeça e flor no cabelo.
- **Povos originários da América Latina:** incas (nobre e mulher, segundo Guamán Poma, 1615), mexicas (homem e mulher, segundo o Códice Mendoza), maias da Guatemala, mapuche (segundo o Atlas de Claudio Gay, 1854) e guna do Panamá. Peças novas: unku, anaku, lliclla, llautu, maxtlatl, tilmatli, huipil, corte, tocoyal, küpam, trarilonko, trapelakucha, makuñ, chiripá, blusa de mola, winis e faixa de cabeça de lã.
- **Costas no 360°:** a vista de trás não repete mais a frente. Máscaras, colares, óculos e bonecas somem nas costas; botões, decotes, bordados de peito e dobras saem das camisas, túnicas e casacos; turbantes, lenços, gorros, capuzes e cabeleiras cobrem a nuca; capas, costeiros, asas e plumas aparecem por trás do corpo. O volume é montado com o contorno da frente e o das costas juntos.
- **Pose de passarela (opcional):** o croqui padrão é simétrico, de frente. Em Ajustes do croqui, a opção Pose de passarela deixa a figura em contrapposto, com o peso numa perna: quadril deslocado e inclinado, ombros inclinados no sentido contrário, perna de apoio sob a linha de equilíbrio e perna livre com o joelho solto. Corpo e peças se deformam juntos, então todos os figurinos já saem na pose.
- **Etapa Ilustração (nova padrão):** o croqui ganha acabamento de ilustração de moda feita à mão: sombra de marcador no lado oposto à luz (que vem do alto, à esquerda) e brilho no lado iluminado de cada peça, dobras reforçadas na cor do tecido, contorno de nanquim com leve tremor de mão, granulação de papel, rosto delicado (sobrancelhas, olhos, nariz, boca e blush), sombra no chão e uma mancha de aquarela ao fundo na cor principal do figurino.
- **Matrizes africanas: África e diáspora:** kente (Gana), iro, buba e gele (iorubá), grand boubou (Senegal), bogolan (Mali), tuaregue, masai (homem e mulher), kanga suaíli, mulher herero (Namíbia), negra de tabuleiro (Julião e Debret), rei e rainha do Congo, baiana de acarajé e Irmandade da Boa Morte. Peças novas: bubu, gele, colar largo de contas, otjikaiva, tagelmust e tabuleiro. Referências: Heloísa Alberto Torres (1950), Vestes da Boa Morte (UFRB, 2015), Maria do Carmo Paulino dos Santos (FAU-USP), Dossiê do Ofício das Baianas de Acarajé (Iphan), Debret (1834–1839), Carlos Julião (séc. XVIII), John Gillow e John Picton & John Mack.
- **Mais povos originários:** aimarás (chola paceña), quéchuas de Cusco (homem e mulher), wayuu (mulher e palabrero) e shipibo-konibo (mulher e homem), com bombín, tranças, chullo, montera, manta guajira, mochila, waireñas, chitonti e kushma com kené.
- **Regiões e manifestações:** o quadro de épocas organiza os figurinos em regiões (Linha do tempo, Povos originários, Matrizes africanas, Brasil popular, Alagoas, Pernambuco, Rio de Janeiro) e, dentro de cada região, em manifestações e folguedos (Pastoril, Reisado, Guerreiro, Maracatu rural, Cavalo-marinho, Frevo e blocos líricos etc.).
- **Croqui em 3 passos, busca, variações e desenho técnico:** atalhos no topo (época → peças → prancha), busca de peças por nome em todas as categorias, botão Variações que sugere quatro versões do figurino atual (outras cores, tecidos e peças) e a etapa Desenho técnico, com traço preto sobre branco, como nas fichas de confecção.
- **Pernambuco ampliado (carnaval do Recife):** baiana do maracatu nação, Arreiamá do baque solto, Pierrô e porta-flabelo de bloco lírico, porta-estandarte de clube de frevo, morcego, turmas de mascarados (palhaço, alma, Fantásticos do Pina), papangu, urso de carnaval e Italiano, e as figuras do boi de carnaval (Capitão do cavalo-marinho, Mateus/Bastião, Caipora, Padre). Peças novas: cabeça de urso, capuz de alma, cabeça de urupema, estandarte/flabelo, asas de morcego, vara com bexigas e macacão inteiro. Referência: Cristiane Gusmão Nery, *Imagens fantásticas do carnaval do Recife* (UEMG, 2012).
- **Pernambuco: maracatu rural (baque solto):** grupo próprio com caboclo e cabocla de lança (cabeleira e gola redesenhadas, maiores), caboclo de lança antigo, Arreiamá com chapéu de penas de pavão, baiana, dama do paço com calunga, rei, rainha, Mateus, Catita, burra Calu (armação nova), caçador e porta-estandarte. Fontes: Guaraldo (Arte da Cena, 2017), Cavalcanti (Altera/UFPB), Bessoni e Silva (Iphan) e Nery (2012).
- **Pernambuco: cavalo-marinho:** grupo próprio com Capitão Marinho montado no cavalo, Mateus, Bastião, Catirina, galante com arco de fitas, dama, Ambrósio com o bastão de máscaras, Soldado da Gurita, Valentão, Mané do Baile, Véia do Bambu e Caboclo de Arubá. Peças novas: armação de cavalo, arco de fitas, máscara de couro com barba e bastão de máscaras. Fontes: Dossiê do Cavalo-Marinho (Iphan, 2014), Teixeira (Anuário Antropológico, 2016), Grillo (Anpuh, 2011) e Móin-Móin (Udesc).
- **Pernambuco: Baile do Menino Deus:** figurinos-tipo para o auto de Natal de Ronaldo Correia de Brito e Assis Lima (1983), encenado no Marco Zero do Recife: Mateus, menino, José, Maria, Rei Negro, Rei Branco, Rei Índio, cigana, pastora e Burrinha. Inspirados nas tradições que a peça reúne, não nos figurinos de suas montagens.
- **Carnaval: escolas de samba:** porta-bandeira com pavilhão, mestre-sala, ala das baianas, destaque de luxo, passista, passista malandro e ritmista, com peças novas (saia armada de baiana, costeiro e cabeça de plumas, pavilhão) e o cartão "Croqui de carnaval". São figurinos-tipo das funções; para ver croquis reais, o app indica o Acervo Iconográfico Rosa Magalhães (Rede Sirius/Uerj).
- **Manifestações de Pernambuco:** caboclo de lança do maracatu rural (cabeleira de celofane, gola de lantejoulas, surrão de chocalhos, calça fofa, guiada, óculos e cravo), rei, rainha e dama do paço com a calunga do maracatu nação (segundo Pereira da Costa), passista de frevo com sombrinha e caboclinho com cocar, tanga de plumas e preaca.
- **Quem veste:** cada figurino de orixá, folguedo e manifestação popular diz quem veste o papel e como isso mudou, com fontes. Entraram a maruja da chegança, a mestra de reisado, o Velho do pastoril, a Catirina (papel feminino feito por homens), a cabocla de lança do Maracatu Coração Nazareno e a cacica do caboclinho.
- **Pranchas em PDF:** um arquivo com o croqui completo e a ficha, uma página para cada peça (desenho ampliado, cor, amostra de tecido, onde fica no croqui, texto sobre a peça e linhas para anotações de costura e prova) e uma página com as escolhas da ficha, a referência de época, quem veste e as fontes. No celular, dá para compartilhar o PDF direto.
- **Da criação à costura:** cada peça tem um guia de confecção (molde, tecido, quanto comprar, aviamentos, técnicas, passo a passo, cuidados de palco e nível de dificuldade). Com as medidas de quem veste (altura, busto, cintura, quadril e largura do tecido), o app estima a metragem. O PDF ganhou a ficha técnica de produção, com lista de compras de tecidos e aviamentos e a ordem de trabalho. Há também um glossário de costura. Base técnica: Kate Heintz Watson, *Textiles and Clothing* (1907), e Constance D'Arcy Mackay, *Costumes and Scenery for Amateurs* (1915).
- **Moldes para imprimir:** o botão *✂ Moldes para imprimir (PDF)* traça, com as medidas da ficha, moldes básicos em tamanho real: corpo (frente e costas, com pences), mangas (justa, curta, bufante, presunto, pendente), calças (frente e costas) e gomos de gorro. Eles são divididos em folhas A4 com quadriculado de 5 cm para montar, quadrado de teste de 5 × 5 cm, fio reto, dobra e piques. Saias de pano, capas, mantos, faixas e panos saem como planos de corte com as medidas. A pessoa escolhe quais peças imprimir. São moldes simplificados, sem margem de costura, para testar em morim antes do tecido da cena.
- **Mais de 120 peças:** vestes, corpetes, saias, calças, mangas, golas, sobreposições, cabelos, chapéus, calçados e acessórios, pintura corporal e colares, cada uma com cor e tecido (liso, listras, xadrez, poá, chita/brocado, renda, couro, veludo, tiras tecidas em tear estreito e grafismo).
- **Etapas do desenho:** silhueta, lápis, aguada e acabado, seguindo o método de Constantin Guys descrito por Baudelaire.
- **Croqui em 360°:** o botão Girar 360° transforma o desenho num volume que gira (frente, lado, costas, ângulo livre ou giro automático). O volume é calculado a partir do desenho de frente de cada peça, como um manequim de costura.
- **Prancha de figurino:** croqui, ficha e materiais numa imagem para a costura e a direção. Os figurinos podem ser guardados no navegador.

## Identidade visual

O símbolo é um manequim de costura contornado por um alinhavo amarelo-giz, com alfinete rosa e agulha. No logotipo, o pingo do i é o alfinete e a linha alinhavada termina numa agulha. Cores: anil `#26318A`, papel `#FBFBFE`, tinta `#151A3C`, giz `#F4D23C` e alfinete `#E5466B`. Tipografia: Fraunces e Figtree.

Guia completo e arquivos (SVG e PNG): https://gomesreuel.github.io/alinhavo/marca/ e pasta [`marca/`](marca/).

## Base bibliográfica

Edições em português mediadas por Reuel Gomes da Silva: *Três Séculos de Modas* (João Affonso, 1923), *O pintor da vida moderna* (Charles Baudelaire, 1863), *Do dandismo e de George Brummell* (Barbey d’Aurevilly, 1845), *Vida vertiginosa* (João do Rio, 1911) e *O século de Luís XIV* (Voltaire, 1751).

Povos originários e povos africanos: Jean de Léry (1578), Karl von den Steinen (1894), Couto de Magalhães (1876), Debret (1834–1839), Rugendas (1835), Manuel Querino (1916), Samuel Johnson (1921) e T. E. Bowdich (1819). O app indica quando o registro é de um viajante europeu e lembra que pintura corporal, plumária, contas e panos são marcas de identidade e fé, não fantasia: para levar essas personagens à cena, trabalhe com artistas e consultores dessas culturas.

Orixás: Manuel Querino, *A raça africana e os seus costumes na Bahia* (1916; ed. *Costumes africanos no Brasil*, 1938); A. B. Ellis, *The Yoruba-speaking peoples of the Slave Coast of West Africa* (1894).

Folguedos: Mello Moraes Filho, *Festas do Natal* (série *Costumes e tradições do Brazil*), com o bumba-meu-boi de Alagoas e o Reisado. Para aprofundar: Théo Brandão, *Folguedos natalinos de Alagoas* (1961), e o acervo do Museu Théo Brandão (UFAL). Alagoas: Carmem Lúcia Dantas (pesquisa e texto), *Alagoas Popular: Folguedos e Danças da Nossa Gente*, Maceió, Instituto Arnon de Mello, 2013 (obra protegida por direitos autorais, usada como referência; os textos do app são resumos próprios). Carnaval: Acervo Iconográfico Rosa Magalhães, Rede Sirius/Uerj (https://www.sirius.uerj.br/portais/acervomagalhaes/), imagens protegidas por direitos autorais, indicadas como link; Madson Oliveira, *Os figurinos carnavalescos de Rosa Magalhães para as comissões de frente* (ModaPalavra, 2015); D. R. B. Osinski e G. Krelling, *Rosa de Ouro nunca foi de brincadeira* (Uerj, 2011).

Pernambuco: F. A. Pereira da Costa, *Folk-lore pernambucano* (1908). Para aprofundar: os dossiês de registro do IPHAN sobre o frevo, o caboclinho e o maracatu de baque solto.

Outras obras em domínio público: Racinet, *Le Costume historique*; Planché, *A Cyclopaedia of Costume*; Talbot Hughes, *Dress Design*; Hartman, *Instructive Costume Design*; Edith Young, *Student’s Manual of Fashion Drawing*; e outras listadas no app.

## Autoria

Idealização e direção pedagógica: **Reuel Gomes da Silva** (reuel.aulas@gmail.com).
Desenvolvido com mediação do Claude (Anthropic).

## Como citar

SILVA, Reuel Gomes da. **Alinhavo**: criação de figurino sobre o croqui. Versão 1.0.0. [S. l.]: Zenodo, 2026. Software. DOI: https://doi.org/10.5281/zenodo.25109098.

## Licença

- Código: [MIT](LICENSE)
- Textos e materiais didáticos: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt_BR)
- A visualização 3D usa a biblioteca [three.js](https://threejs.org) (r128, licença MIT), incluída em `vendor/`.

O exemplo de personagem que abre o app é uma amostra para o protótipo.
