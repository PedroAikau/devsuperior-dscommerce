# Sumário
* [JDBC](#jdbc-java-database-connectivity)
* [JPA](#jpa)
# Introdução
## JDBC (Java Database Connectivity)
JDBC é uma API padrão em Java projetada para conectar-se a banco de Dados. É uma das bibliotecas mais antigas e utilizadas para acessar bases de dados relacionais.
Com ele, podemos executar operações SQL diretamente a partir do código Java, como consultas, atualizações e inserções de dados. A API JDBC fornece um meio para
estabelecer uma conexão com o banco, executar comandos SQL e gerenciar respostas. Essa biblioteca é fundamental para aplicações que necessitam de interação
direta com o banco de dados, sem o uso de abstrações adicionais.

## JPA
O JPA é uma especificação da linguagem Java que fornece um framework para mapeamento relacional de objetos, conhecido como ORM (Object Relational Mapping). 
O JPA permite que desenvolvedores mapeiem classes Java a tabelas de banco de dados de forma a gerenciar as operações de banco de dados em um nível alto de abstração.
Utilizando annotations ou arquivos xml, nós podemos definir como as entidades Java correspondem às tabelas do banco, como operações CRUD são executadas, e como
as relações entre entidades são gerenciadas 