# StylesSheet

Este documento trás uma série de convenções de codificação a serem utilizadas no projeto PCSA-Android.


1.  [Nomeação](#1-Nomeação)
2.  [Formatação](#2-Formatação)
3.  [Comentários](#3-Comentários)
4.  [Boas práticas](#4-Boas-Praticas)
5.  [Exceções](#5-Exceções)


***

# 1. Nomeação

**1.1** Use camelCase para nomear atributos

`    //good example`

`    //bad example`

**1.2** Use camelCase para nomear métodos e parâmetros

`    //good example`

`    //bad example`



**1.3** Use PascalCase para nomear classes e interfaces

`    //good example`

`    //bad example`



**1.4** Use nomes significativos para nomear atributos. Abreviações não devem ser utilizadas.

`    //good example`

`    //bad example`



**1.5** O nome de um método deve representar o que ele significa, utilizando um verbo.

`    //good example`

`    //bad example`



**1.6** Trate acrônimos como uma palavra

`    //good example`

`    //bad example`



**1.7** Use SCREAMING_SNAKE_CASE para nomear constantes

`    //good example`

`    //bad example`   

# 2. Formatação

# 3. Comentários

# 4. Boas práticas

# 5. Exceções

### 1. Nome do arquivo
Todos os nomes dos arquivos devem ser escritos em inglês. O nome do arquivo deve ter o mesmo nome da classe. Em java estabelece-se uma ordem que deve ser usado no arquivo:

* Pacote
* Imports
* Classes e Métodos

### 2. Classes
O nome das classes deve :
* Começar com letra maiúscula, seguindo o padrão UpperCamelCase.
* As palavras devem ser escritas no singular e não devem ser abreviadas. 
* Não deve haver caracteres que não seja letras do alfabeto.


### 3. Métodos
* Todos os métodos terão seus parâmetros iniciais e finais sem um espaço entre a abertura e o fechamento de seus parênteses. 
* Cada parâmetro adicional terá uma vírgula no final da sequência e um espaço para o início do novo parâmetro. 
* Não deve haver espaço entre o fechamento do parênteses e a abertura das chaves. 
* O fechamento da função precisa de ser alinhado com a linha na qual foi aberto.

### 4. Atributos
* Os atributos devem seguir o padrão lowerCamelCase e serem declarados um em cada linha.
* Os atributos não podem ser abreviados nem conter caracteres especiais.
* Para nomes constantes com dois nomes, eles precisam ser separados por underline e ser escrito todo em letras maiúsculas.

### 5. Comentários
* Os comentários devem ser inicializados pela primeira vez com letra maiúscula e ser finalizando com ponto final para indicar que o comentário chegou ao fim.
* Para documentar um método ou uma classe, você deve usar o tipo '/ ** e * /.

### 6 . Identação 
Será utilizada tabulação de tamanho 4. 

### 7. Chaves 
As chaves serão abertas na mesma linha e fechadas na mesma posição  horizontalmente de onde foi chamada. 

### 8. Cabeçalho do arquivo 
Comentário no início do arquivo informando o que o código faz, essa explicação deve ser feita iniciando com letra maiúscula e terminando com ponto final. 

### 9.  Tamanho da linha 
No caso de um comando ter mais de uma linha, o comando deve ser divido em quantas linhas forem necessárias para aumentar a visibilidade do código.
Instruções que quebram a linha deve estar alinhado com o operador '+' na linha seguinte. Em parâmetros, o disjuntor de linha (se necessário) deve ser depois de uma vírgula.

### 10. Exceções
Quando terminar a "try", deve começar na mesma linha com a "catch" com um espaço do fim de um eo início de outro.