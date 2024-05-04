# Wiki do Código do Jogo Tamagoshi

## Introdução
Este código implementa um jogo do Tamagoshi, um jogo no qual o jogador cuida de um bichinho virtual. O jogador deve alimentar, brincar e garantir que o bichinho durma para mantê-lo saudável e feliz.

## Descrição Geral
O jogo é uma simulação de um bichinho virtual que o jogador deve cuidar. O bichinho tem várias características, incluindo:

Nome: O jogador pode escolher ou alterar o nome do bichinho.
Fome: Representa o nível de fome do bichinho, de 0 a 100.
Saúde: Representa a saúde do bichinho, de 0 a 100.
Idade: Representa a idade do bichinho.
Humor: É calculado com base na fome e na saúde do bichinho.
Dinheiro: O jogador ganha ou perde dinheiro ao interagir com o bichinho.
Personalidade: O bichinho tem uma personalidade aleatória (brincalhão, tímido, amigável, agressivo).
O jogo continua enquanto a saúde do bichinho é maior que 0 e a fome é menor que 100.

## Melhorias Feitas
Em relação ao código original, as seguintes melhorias foram implementadas:

* Eventos Aleatórios: O código agora inclui eventos aleatórios que afetam a saúde, dinheiro ou humor do bichinho.
* Salvamento e Carregamento de Progresso: O código pode salvar o progresso do jogo em um arquivo JSON, permitindo que o jogador carregue o jogo de onde parou.
* Ações Adicionais: Foram adicionadas novas ações, como comprar comida, comprar remédio, treinar o bichinho, e brincar para melhorar o humor do bichinho.
* Personalidade do Bichinho: O bichinho tem uma personalidade aleatória que afeta a maneira como ele responde às ações do jogador.
* Interface Melhorada: Os desenhos do bichinho e as mensagens foram incorporadas a todas as interações para fornecer uma experiência mais envolvente para o jogador.

# Como Jogar
* Inicie o jogo.
* Escolha o nome do seu bichinho.
* Interaja com o bichinho escolhendo uma das ações disponíveis.
* Verifique o humor, saúde e fome do bichinho para decidir as próximas ações.
* Escolha salvar ou carregar o progresso do jogo conforme necessário.
* Continue cuidando do bichinho até que ele morra ou você decida parar de jogar.

## Funções e Classes
Classe BichinhoVirtual
__init__(self, nome, dinheiro=100): Inicializa as propriedades do bichinho, incluindo nome, fome, saúde, idade, humor, dinheiro e personalidade.
mostrar_desenho(self): Exibe o desenho do bichinho baseado em sua saúde e fome.
alterar_nome(self, novo_nome): Altera o nome do bichinho.
alterar_fome(self, valor_fome): Altera a fome do bichinho e atualiza o humor.
alterar_saude(self, valor_saude): Altera a saúde do bichinho e atualiza o humor.
alterar_idade(self): Aumenta a idade do bichinho e verifica eventos aleatórios.
atualizar_humor(self): Atualiza o humor do bichinho com base na saúde e na fome.
verificar_eventos_aleatórios(self): Verifica se há eventos aleatórios que podem afetar o bichinho.
interagir(self): Permite que o jogador interaja com o bichinho, escolhendo ações.
brincar(self): Brinca com o bichinho, aumentando seu humor e saúde.
comprar_comida(self): Compra comida para o bichinho, reduzindo a fome.
comprar_remedio(self): Compra remédio para o bichinho, aumentando a saúde.
treinar(self): Treina o bichinho, aumentando sua experiência.
visualizar_informacoes(self): Exibe informações do bichinho.
verificar_desafios(self): Verifica se os desafios foram completados.
salvar_progresso(self, nome_arquivo): Salva o progresso do jogo em um arquivo JSON.
carregar_progresso(self, nome_arquivo): Carrega o progresso do jogo de um arquivo JSON.

## Estrutura do Jogo
O jogo é iniciado com a função iniciar_jogo(), que cria um bichinho virtual.
Em um loop, o jogo permite ao jogador interagir com o bichinho.
O jogador pode salvar ou carregar o progresso do jogo.
Quando a saúde do bichinho chega a 0 ou a fome chega a 100, o jogo termina.
O jogo pode ser continuado ou encerrado pelo jogador.