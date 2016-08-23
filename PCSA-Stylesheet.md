#PCSA Stylesheet

This document brings a series of coding conventions to be used in the PCSA-Android project.

1.  [Naming](#1-naming)
2.  [Formatting](#2-formatting)
3.  [Comentários](#3-comentários)
4.  [Boas práticas](#4-boas-práticas)
5.  [Exceções](#5-exceções)


***

##1. Naming

**1.1 Name of the File**

All the project files should use UpperCamelCase on its name.
```java
//good example

//bad example

```

**1.2 Atributes**

The atributes must be written in lowerCamelCase and there should be only one per line. Furthermore, the atributes should not be abbreviated and must not have special characters.
```java
//good example

//bad example

```
**1.3 Methods & Parameters**

* All methods and parameters should use UpperCamelCase. 
* All methods will have their initial and final parameters without a blank space between them and the parenthesis.
* Any additional parameter will have a blank space after the comma that separate them with the beginning of the following parameter. 
* The methods names should have a name representing what it means, using a action verb.
```java
//good example

//bad example

```
**1.4 Classes & Interfaces**

For classes and interfaces names their name should begin with a capital letter, be in the singular form, and must not be abbreviated. Names composed by multiple words should use the UpperCamelCase and there should not be any other character that is not present in the alphabet.
```java
//good example

//bad example

```
**1.5 Acronyms** 

Treat acronyms as a word.
```java
//good example

//bad example

```
**1.6 Constants** 

Constants must be written in SCREAMING_SNAKE_CASE
```java
//good example

//bad example

```
##2. Formatting

**2.1 Tabs**

Use tabulação com tamanho 4 para identação

`    //good example`

`    //bad example`

**2.2** O tamanho máximo de uma linha poderá ser de 110 caracteres, o comando deve ser divido em quantas linhas forem necessárias para aumentar a visibilidade do código.

`    //good example`

`    //bad example`

**2.3** Instruções que quebram a linha devem estar alinhadas com o operador '+' na linha seguinte.

`    //good example`

`    //bad example`

**2.4** Use uma linha em branco para separar grupos lógicos.

`    //good example`

`    //bad example`

**2.5** As chaves serão abertas na mesma linha, não havendo espaço entre abertura da chave e o ultimo caractere da linha, e fechadas na mesma posição horizontalmente de onde foi chamada. 

`    //good example`

`    //bad example`


**2.6** Use um espaço antes e depois dos operadores `=`, `:`, `?`, `<`, `>`, `==`

`    //good example`

`    //bad example`

**2.7** Não use espaços após `(` e `[` e antes de `)` e `]`

`    //good example`

`    //bad example`

**2.8** * Em métodos cada parâmetro adicional terá uma vírgula no final da sequência e um espaço para o início do novo parâmetro.

`    //good example`

`    //bad example`

**2.9** Não use espaços após o nome do método, `if`, `else if`, `switch`, `for`, `try`, `catch`

`    //good example`

`    //bad example`

# 3. Comentários

**3.1** Os comentários devem ser inicializados pela primeira vez com letra maiúscula e ser finalizando com ponto final para indicar que o comentário chegou ao fim.

`    //good example`

`    //bad example`

**3.2** Para documentar um método ou uma classe, você deve usar o tipo '/ ** e * /.

`    //good example`

`    //bad example`

# 4. Boas práticas

**4.1** Faça um comentário no início do arquivo informando o que o código faz, essa explicação deve ser feita iniciando com letra maiúscula e terminando com ponto final. 

`    //good example`

`    //bad example`

# 5. Exceções