# Fliperama em Java (MeuApp v5.0)

## O que e
O Fliperama e um programa desenvolvido em Java para cadastrar jogadores e organizar partidas.
Ele foi criado a partir de uma versao anterior em Python, C e C++ utilizando recursos da linguagem Java para o desenvolvimento.

## Como compilar e rodar
javac fliperama.java
java fliperama

## Arquivos
- fliperama.java:contem o codigo principal do programa, responsavel pelo cadastro e gerenciamento dos jogadores
- jogadores.csv : arquivo utilizado para armazenar os dados dos jogadores, organizados em colunas

## C++ x Java: o que mudou
| O que | No fliperama.cpp (linha) | no fliperama.java (linha) |
|---|---|---|
|guardar um jogador | apelidos.push_back(novo) (l.) | jogadores.add(novo) (l.) |
|comparar apelidos | == (l.) | .equals(...) (l.) |
|a funcao que cadastra | void cadastrar(... & apelido, ...) (l. 105) | static void cadastrar(ArrayList<Jogador> jogadores) (l. 105) |


## Autoavaliacao
|Criterio | Conceito que espero | Onde se prova (arquivo e linha) |
|---|---|---|
|1.Estrutura, compilacao e git [A]. Compila em silencio; .gitignore com *.class; acredito que tenha feito todos os commits. |
|2.Cadastro: fichas e lista [A ou B]. o if do repetido esta em fliperama.java linha [105]. |
|3.Jogos e partidas [A ou B]. soma da partida: adivinhe linha [129], pedra papel linha [188]. |
|4.Persistencia [A ou B]. salvar na linha [73], carregar na linha [85]; csv com 3 pessoas. |
|5.Documentacao e comparacao [A ou B]. README com a tabela de 3 a 6 linhas. | 