# Revisão

Esta atividade deve ser realizada em duplas ou em grupos de três alunos. Para cada equipe é necessário um repositório no Github para centralizar e gerenciar o código fonte. Deve ser mantida uma lista com os requisitos implementados em cada _release_. 
Após concluída cada _release_ deve ser criada uma _tag_ no repositório de forma que seja possível identificar a conclusão da _release_. 

Cada equipe deve desenvolver uma aplicação que na implementação de sua regra de negócio utilize os conceitos de SessionBeans e Objetos gerenciados pelo container.

## _Release_ - 1
A aplicação deve ser implementada como um único módulo web, contendo as regras de negócio, modelo e tecnologias web. Neste primeiro momento, a aplicação pode ser executada localmente.

Deve ser possível que o usuário realize as operações de CRUD para as entidades `Cliente` e `Produto`. As funcionalidades precisam estar disponíveis com UI (interface para o usuário) com um template usável. 

```java
class Produto{
    private String descricao;
    private float valor;
    private int codigo;
}
class Cliente{
    private int id;
    private String nome;
    private LocalDate dataDeNascimento;
    private CPF cpf = new CPF("");
}
```
## _Release_ - 2

Como principal requisito desta _release_ o usuário poderá realizar uma `Venda`. Cada usuário pode, inserir e remover produtos antes de finalizar a `Venda`. Lembrando que as funcionalidades precisam estar disponíveis com UI (interface para o usuário) com um template usável. 

```java
class Venda{
    private int id;
    private List<Produto> produtos;
    private LocalDateTime criadaEm;
    private Cliente cliente;
}
```
## _Release_ - 3

Como principal requisito desta _release_ o usuário poderá optar por apenas um dos produtos em promoção. Uma promoção contém um conjunto de produtos com desconto e está disponível a todos os usuários. Há uma página para gerenciar quais produtos e porcentagem será aplicada. 

## _Release_ - 4

Neste momento, a arquitetura da aplicação precisará ser alterada e deve ser implementada em três subsistemas: um para a regra de negócio; um para implementação e acesso de tecnologias web; e, um para compartilhar informações e recursos entre os demais subsistemas.

## _Release_ - 5

Toda a aplicação deve estar disponível para ser distribuída com o Docker. 

**Como bônus**: utilizar os _profiles_ do maven para gerenciar o artefato gerado. Pode ser criado um (dev) para executar a aplicação localmente, outro (prod) para fazer o _deploy_ utilizando o Docker. Um [exemplo](https://github.com/pkainulainen/maven-examples/tree/master/properties-filtering) de como isso pode ser feito :)