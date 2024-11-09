## Introdução

Este mini projeto, tem como tema: Como LLM pode promover o aprendizado e o desenvolvimento de aplicações Ruby?. Utilizei o GitHub Copilot (baseado no modelo GPT-4) como ferramenta LLM para auxiliar no desenvolvimento dos exercícios do Homework 01 em Ruby. A extensão foi utilizada no vscode. Abaixo estão detalhadas as soluçõe dos exercícios, além de como o Copilot foi útil no processo.

## Exercício 1:

Função _palindrome?_

**Objetivo**: Determinar se uma string é um palíndromo, ignorando maiúsculas, espaços e caracteres não alfanuméricos.

**Algoritmo**:
Converte a string para minúsculas com _downcase_ para garantir que a comparação seja case-insensitive.
Usa _gsub(/\W/, '')_ para remover todos os caracteres que não são letras ou números (onde \W é uma expressão regular para correspondência de caracteres não alfanuméricos).
Compara a string "limpa" com sua versão invertida usando reverse. Se forem iguais, a string é um palíndromo.

**Copilot**: O Copilot ajudou a sugerir o uso das expressões regulares e na sequência lógica de operações necessárias para limpar e comparar a string.

Função _count_words_

**Objetivo**: Contar a frequência de cada palavra em uma string.

**Algoritmo**:
Converte a string para minúsculas para ignorar case.
Usa scan(/\b\w+\b/) para encontrar todas as "palavras" na string, onde \b corresponde aos limites de palavra e \w+ encontra sequências de caracteres alfanuméricos.
Cria um hash (Hash.new(0)) para armazenar as contagens, onde cada palavra é uma chave e o valor é incrementado cada vez que a palavra aparece.

**Copilot**: Sugeriu o uso de scan com a expressão regular correta e o uso de um hash com valor padrão para simplificar o cálculo das frequências.
## Exercício 2:

Função _rps_game_winner_

**Objetivo**: Determinar o vencedor entre dois jogadores de "pedra, papel e tesoura".

**Algoritmo**:
Verifica se há exatamente 2 jogadores, levantando um _WrongNumberOfPlayersError_ caso contrário.
Define as estratégias válidas (R, P, S) e verifica se ambas as estratégias dos jogadores são válidas; se não, levanta _NoSuchStrategyError_.
Compara as estratégias: se forem iguais, o primeiro jogador vence; caso contrário, aplica as regras do jogo (R > S, S > P, P > R) para determinar o vencedor.

**Copilot**: Auxiliou na estrutura condicional para verificar as estratégias e definir o vencedor.
Função _rps_tournament_winner_

**Objetivo**: Resolver um torneio de "pedra, papel e tesoura" representado como uma estrutura de árvore, até restar apenas um vencedor.

**Algoritmo**:
Usa recursão para navegar pela estrutura de torneio; cada partida é resolvida chamando _rps_game_winner_.
Para cada "round", chama rps_tournament_winner nas subestruturas até obter o vencedor final.

**Copilot**: Sugeriu a abordagem recursiva para navegar na estrutura de torneio e aplicar a função rps_game_winner em cada confronto.
## Exercício 3:

Função _combine_anagrams_

**Objetivo**: Agrupar palavras que são anagramas em subarrays.

**Algoritmo**:

Cria um hash onde cada chave é a versão ordenada (em minúsculas) das letras de uma palavra, e o valor é uma lista de palavras.
Para cada palavra, converte para minúsculas, ordena as letras e usa essa sequência como chave no hash.
No final, retorna apenas os valores do hash, que são os grupos de anagramas.

**Copilot**: Sugeriu a estrutura do hash com valor padrão (array) e o uso de sort para gerar a chave canônica de cada grupo de anagramas.

## Exercício 4:

Classe _Dessert_

Objetivo: Representar uma sobremesa com propriedades básicas.

**Algoritmo**:

Define atributos name e calories com attr_accessor para getters e setters.
O método _healthy_? verifica se as calorias são menores que 200.
O método _delicious_? retorna true para todas as sobremesas.

**Copilot**: Sugeriu a estrutura da classe e ajudou a definir os métodos healthy? e delicious?.

Classe _JellyBean_

**Objetivo**: Representar um tipo específico de sobremesa (JellyBean) com sabor.

**Algoritmo**:

Extende a classe Dessert, adicionando o atributo flavor.
Redefine o método delicious? para retornar false se o sabor for "black licorice", caso contrário, retorna true.

**Copilot**: Facilitou a implementação da herança e a modificação do método delicious?.

## Exercício 5:

Método _attr_accessor_with_history_

**Objetivo**: Criar um acessor com histórico para um atributo.

**Algoritmo**:
Define um getter e um getter de histórico (attr_reader "#{attr_name}_history").
Usa class_eval para criar dinamicamente um setter que registra os valores anteriores em um array de histórico (@#{attr_name}_history).

**Copilot**: Ajudou a estruturar o class_eval e a lógica de armazenamento de histórico para cada novo valor.
## Exercício 6:

Conversão de Moedas

**Objetivo**: Permitir conversão entre várias moedas usando uma extensão da classe Numeric.

**Algoritmo**:
Define uma hash de taxas de conversão e usa _method_missing_ para detectar chamadas de métodos que representam moedas (por exemplo, 5.dollars).
Converte o valor para a moeda de destino com o método in, dividindo pela taxa de conversão da moeda.

**Copilot**: Sugeriu o uso de method_missing e ajudou a configurar a lógica para manipular as conversões de moedas.

Método _palindrome_? em _String_ e _Enumerable_

**Objetivo**: Verificar se uma string ou uma coleção é um palíndromo.

**Algoritmo**:
Para String, limpa a string e a compara com sua versão invertida.
Para Enumerable, converte a coleção em um array e verifica se é igual ao seu reverso.

**Copilot**: Auxiliou na implementação do método palindrome? em Enumerable e na adaptação da lógica para diferentes tipos de dados.

## Análise do Tempo e Esforço
Tempo para Entendimento: O uso do Copilot reduziu bastante o tempo para entender e implementar os conceitos de Ruby, pois sugeriu estruturas que me ajudaram a resolver os problemas, corrigiu os erros e sugeriu algoritmos melhores.
Esforço no Desenvolvimento: O Copilot forneceu partes do código, permitindo foco na lógica do problema em vez de detalhes específicos da linguagem.

## Conclusão

O GitHub Copilot se mostrou uma ferramenta extremamente útil para aprender Ruby. Ele forneceu sugestões relevantes e ajudou a compreender novas sintaxes e técnicas ao "colocar a mão na massa". O uso do Copilot facilitou o aprendizado de Ruby e a resolução de problemas de forma prática e intuitiva.
