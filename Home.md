## Introdução

Este mini projeto, tem como tema: Como LLM pode promover o aprendizado e o desenvolvimento de aplicações Ruby?. Utilizei o GitHub Copilot (baseado no modelo GPT-4) como ferramenta LLM para auxiliar no desenvolvimento dos exercícios do Homework 01 em Ruby. A extensão foi utilizada no vscode. Abaixo estão detalhadas as soluçõe dos exercícios, além de como o Copilot foi útil no processo.

## Exercício 1:

Função _palindrome?_: Verifica se uma string é um palíndromo, ignorando maiúsculas e caracteres não alfanuméricos. A função usa _downcase_ para uniformizar o caso, _gsub_ para remover caracteres indesejados, e reverse para verificar a igualdade invertida.
Função _count_words_: Conta a frequência de cada palavra em uma string, ignorando case e caracteres não alfanuméricos. A função usa _scan_ para encontrar palavras e um _hash_ para acumular as contagens.
Copilot: foi utilizado para sugerir o código base e as expressões regulares para manipulação de strings, o que economizou tempo. A ferramenta ajudou na construção da lógica do palindrome? e na estrutura de contagem de palavras.

## Exercício 2:

Função _rps_game_winner_: Determina o vencedor em um jogo entre dois jogadores. Verifica o número de jogadores e a validade das estratégias, e então aplica as regras de "pedra, papel e tesoura" (R, P, S).
Função _rps_tournament_winner_: Resolve um torneio de jogos recursivamente, chamando rps_game_winner até que reste apenas um vencedor.
Copilot: foi útil para construir a lógica de verificação de condições e na estrutura recursiva para o torneio. Ele sugeriu uma estrutura para organizar o código que tornou a implementação mais funcional.

## Exercício 3:

A função _combine_anagrams_ agrupa palavras que são anagramas em um array de arrays. Cada palavra é processada para uma chave canônica, criada ao ordenar os caracteres em minúsculas.
Copilot: O Copilot ajudou a configurar o hash para o agrupamento e a identificar a técnica de chave canônica com sort e downcase, facilitando o desenvolvimento do algoritmo de anagramas.

## Exercício 4:

_Classe Dessert_: Classe básica para sobremesas, com atributos name e calories, e métodos _healthy?_ e _delicious?_.
_Classe JellyBean_: Extende Dessert e adiciona flavor, redefinindo _delicious?_ para retornar falso se o sabor for "black licorice".
Copilot: O Copilot ajudou com a sintaxe Ruby para herança de classes e a definição de métodos sobrepostos.

## Exercício 5:

Define _attr_accessor_with_history_, que cria um histórico de valores para o atributo. Usa _class_eval_ para gerar métodos dinamicamente.
Copilot: O Copilot sugeriu a estrutura do class_eval e ajudou a implementar a lógica para armazenar o histórico dos valores do atributo.

## Exercício 6:

Conversão de Moedas: A classe _Numeric_ é estendida para permitir métodos de conversão de moedas com method_missing.
Método palindrome?: Implementado para String e Enumerable, verificando se uma string ou coleção é palíndroma.
Copilot: Utilizado para configurar o method_missing e implementar a conversão entre moedas, além de adaptar a lógica de palíndromos para diferentes tipos de dados.

## Análise do Tempo e Esforço
Tempo para Entendimento: O uso do Copilot reduziu bastante o tempo para entender e implementar os conceitos de Ruby, pois sugeriu estruturas que me ajudaram a resolver os problemas, corrigiu os erros e sugeriu algoritmos melhores.
Esforço no Desenvolvimento: O Copilot forneceu partes do código, permitindo foco na lógica do problema em vez de detalhes específicos da linguagem.

## Conclusão

O GitHub Copilot se mostrou uma ferramenta extremamente útil para aprender Ruby. Ele forneceu sugestões relevantes e ajudou a compreender novas sintaxes e técnicas ao "colocar a mão na massa". O uso do Copilot facilitou o aprendizado de Ruby e a resolução de problemas de forma prática e intuitiva.
