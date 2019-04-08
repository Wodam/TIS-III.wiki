## **Índice**
1. ### [UC01](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#uc01---manter-prova)
   1. [Breve descrição](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#breve-descri%C3%A7%C3%A3o)
   1. [Ator principal](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#ator-principal)
   1. [Fluxo de eventos](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#fluxo-de-eventos)
      1. [Fluxo básico](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#fluxo-b%C3%A1sico)
      1. [Fluxo alternativo](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#fluxos-alternativos)
      1. [Fluxo de exceção](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#fluxo-de-exce%C3%A7%C3%A3o)
   1. [Condições prévias](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#condi%C3%A7%C3%B5es-pr%C3%A9vias)
      1. [Autentição de usuário](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#autentica%C3%A7%C3%A3o-de-usu%C3%A1rio)
   1. [Condições posteriores](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#condi%C3%A7%C3%B5es-posteriores)
   1. [Mensagens](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#mensagens)
1. ### [UC02](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#uc02---manter-quest%C3%B5es)
   1. [Breve descrição](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#breve-descri%C3%A7%C3%A3o-1)
   1. [Ator principal](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#ator-principal-1)
   1. [Fluxo de eventos](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#fluxo-de-eventos-1)
      1. [Fluxo básico](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#fluxo-b%C3%A1sico-1)
      1. [Fluxo alternativo](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#fluxos-alternativos-1)
      1. [Fluxo de exceção](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#fluxo-de-exce%C3%A7%C3%A3o-1)
   1. [Condições prévias](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#condi%C3%A7%C3%B5es-pr%C3%A9vias-1)
      1. [Autentição de usuário](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#autentica%C3%A7%C3%A3o-de-usu%C3%A1rio-1)
      1. [Entrar no fluxo básico](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#entrar-no-fluxo-b%C3%A1sico)
   1. [Condições posteriores](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#condi%C3%A7%C3%B5es-posteriores-1)
   1. [Mensagens](https://github.com/IsCoolTech/tis3/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Uso#mensagens-1)




## UC01 - Manter Prova
### Breve Descrição
Esta funcionalidade define as operações de CRUD relacionadas ao objeto da classe Exam (Prova). CRUD é a sigla em inglês para as quatro operações básicas para a manipulação de entidades no sistema que seriam: criar, atualizar, deletar e listar (Create Read Update Delete).
### Ator principal
* Professor
## Fluxo de Eventos
### Fluxo Básico
[FB] Esse fluxo se inicia quando o professor pretende buscar uma prova no sistema.

1. O professor solicita a busca da prova. [FA03]
1. O professor define as características da prova a ser consultada. [FE01]
1. O sistema recupera as provas com as características definidas pelo professor.
1. O sistema exibe as provas para o professor. [FA01] [FA02]
1. O fluxo se encerra.

### Fluxos Alternativos
[FA01] Esse Fluxo é iniciado quando o professor pretende alterar uma prova.

1. O professor seleciona a prova dentre as provas que o sistema retornou. [FA04] [FA05]
1. O professor define as novas características da prova.
1. O sistema valida as alterações.[FE02] 
1. O fluxo se encerra.

[FA02] Esse Fluxo se inicia quando o professor pretende excluir uma prova.

1. O professor seleciona a prova dentre as provas que o sistema retornou.
1. O professor exclui a prova.
1. O sistema valida as alterações. [FE02] 
1. O fluxo se encerra.

[FA03] Esse Fluxo se inicia quando o professor pretende incluir uma nova prova.

1.  O professor solicita a inclusão de nova prova.
1. O professor define as novas características da nova prova.
1. O sistema valida as alterações.[FE02] 
1. O fluxo retorna ao fluxo básico 5º passo.

[FA04] Esse Fluxo se inicia quando o professor pretende incluir uma questão a uma prova.

1. O professor solicita a inclusão de uma nova questão à prova.
1. O fluxo básico do UC02 é executado
1. O professor define as questões a serem incluídas na prova. [ME03]
1. O sistema valida as alterações. [FE02]
1. O fluxo retorna ao [FA01] 2º passo.

[FA05] Esse Fluxo se inicia quando o professor pretende excluir uma questão de uma prova.

1. O professor solicita a exclusão de uma questão da prova. [ME04]
1. O professor define as questões a serem excluídas da prova. 
1. O sistema valida as alterações. [FE02]
1. O fluxo retorna ao [FA01] 2º passo.
### Fluxo de Exceção

[FE01] Validação de consulta.

No passo 2 do fluxo básico o professor preenche algum dos campos de prova de maneira inválida ou não preencher campo algum. O sistema exibe uma mensagem de erro e retorna ao passo 2. [ME01]

[FE02] Validação de Nome.

No passo 3 dos fluxos alternativos, o professor preenche o campo de nome de forma inválida ou não preenche. O sistema exibe uma mensagem de erro e retorna ao passo 3. [ME01] [ME02]


## Condições Prévias
### Autenticação de usuário

[FB][FA01][FA02][FA03][FA04][FA05] Estar conectado no sistema como professor.

## Condições Posteriores

Ao final do caso de uso:

[FA01] Uma prova existente será alterada no sistema.

[FA02] Uma prova existente será deletada do sistema.

[FA03] Uma nova prova será criada no sistema.


## Mensagens
[ME01] - Campo não pode estar vazio.

[ME02] - Campo nome deve possuir de 3 a 255 caracteres.

[ME03] - Deve-se selecionar ao menos uma questão.

[ME04] - Não há questões na prova específica.

<br></br>

***

## UC02 - Manter Questões
### Breve Descrição
Esta funcionalidade define as operações de CRUD relacionadas ao objeto da classe Question  (Questão). CRUD é a sigla em inglês para as quatro operações básicas para a manipulação de entidades no sistema que seriam: criar, atualizar, deletar e listar (Create Read Update Delete).
### Ator principal
* Professor
## Fluxo de Eventos
### Fluxo Básico
[FB] Esse fluxo se inicia quando o professor pretende consultar uma questão no sistema.

1-O professor solicita a busca da questão. [FA03]
2-O professor define as características da questão a ser consultada. [FE01]
3-O sistema recupera as questões com as características definidas pelo professor.
4-O sistema exibe as questões recuperadas para o professor. [FA01] [FA02]
5-O fluxo se encerra.
### Fluxos Alternativos
[FA01] Esse Fluxo é iniciado quando o professor solicita a alteração de uma questão. 

1. O professor seleciona a questão entre as que foram retornadas após a consulta.
1. O professor define as novas características da questão. 
1. O sistema valida as alterações.[FE02] 
1. O fluxo se encerra.

[FA02] Esse Fluxo se inicia quando o professor pretende excluir uma questão.

1. O professor seleciona a questão entre as retornadas pelo sistema após a consulta.
1. O professor solicita a exclusão da questão.
1. O sistema valida as alterações. [FE02] 
1. O fluxo se encerra.

[FA03] Esse Fluxo se inicia quando o professor pretende incluir uma nova questão.

1. O professor solicita a inclusão de nova prova.
1. O professor define as características da nova questão.
1. O sistema valida as alterações.[FE03] 
1. O fluxo se encerra. 

### Fluxo de Exceção

[FE01] Validação de consulta.

No passo 2 do fluxo básico o professor informa dados inválidos ou insuficientes para a consulta. O sistema exibe uma mensagem de erro e retorna ao passo 2. [ME01]

[FE02] Validação da exclusão

No passo 3 em [FA02], o professor solicita a exclusão de uma questão que já foi utilizada para compor uma prova. O sistema exibe uma mensagem solicitando a confirmação para excluí-la. [ME02]. Caso o professor confirme a exclusão, o fluxo é encerrado. Caso contrário, é acionado o passo 3 em [FB].    

[FE03] Validação da inclusão

No passo 3 em [FA03], o professor informa dados inválidos ou insuficientes para inclusão da questão. É exibida uma mensagem de erro e o fluxo retorna no passo 2. [ME03]  

## Condições Prévias
### Autenticação de usuário
[FB][FA01][FA02][FA03] Estar conectado no sistema  autenticado como professor.

### Entrar no fluxo básico
[FA01][FA02][FA03] Passar pelo primeiro passo do fluxo básico.

## Condições Posteriores
Ao final do caso de uso:

[FB] Questões que atendem aos critérios de consulta serão mostradas pelo sistema. 

[FA01] Uma questão existente será alterada no sistema.

[FA02] Uma questão existente será deletada do sistema.

[FA03] Uma nova questão será criada no sistema.

## Mensagens
[ME01] - Campo não pode estar vazio.

[ME02] - Esta questão está relacionada às provas <provas>. Após a exclusão, ela será anulada e o resultado das provas será modificado. Deseja excluí-la mesmo assim ? 

[ME03] É necessário informar o enunciado e 5 alternativas para a questão. Preencha estes campos antes de prosseguir. 
