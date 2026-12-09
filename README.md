# Passo a Passo terminal

## Tutorial pelo CMD de Banco de Dados

Para começarmos a utilizar o MariaDB, precisamos entrar no terminal linux, dessa forma, entramos com o comando: 

```
ssh meuUsuario@10.111.9.113
```

- 10.111.9.113 é o servidor que estamos utilizando

Colocamos a senha que é a nossa matricula e seguimos.
#

Agora estamos dentro do terminal linux.

Para entrarmos no Banco de Dados, colocamos o comando

```
mysql -u meuUsuario -p
```
O terminal vai pedir a senha, e a senha geral é <i><b>Mudar@123</b></i>

#

Dentro do terminal, para vermos os nossos Bancos de Dados, utilizamos o comando

```
show databases;
```
Lembrando sempre de colocar ponto e virgula.

Esse comando vai mostrar todos os Bancos de Dados que temos em nosso usuário nesse computador. No meu caso, tem o "db_yunas.moura"

Utilizamos o comando 

```
use nomedoBanco;
```
#
### Criação de Tabelas

Para ver as tabelas utilizamos 

```
show tables;
```

E para criar, utilizamos:

```
create tables cadastro(
    -> id INT AUTO_INCREMENT PRIMARY KEY,
    -> nome VARCHAR(100)
    -> endereço VARCHAR(100)
);
``` 
Esse é um exemplo de tabela

INT é o tipo numérico

VARCHAR é o tipo texto

AUTO_INCREMENT ele completa a sequencia de lista, 1, 2, 3, 4 ...

#
### Dropar Tabelas

Drop serve para apagar a tabela, para isso utilizamos o comando:

```
drop table nomeTabela;
```

#
### Selecionar

O comando de selecionar é o **SELECT**, serve para vizualização, ele não altera nada dentro do Banco.

O asteristico é o TUDO
## '*' 

```
select * from nomeTabela;
```
Esse trecho lemos "Selecione tudo da nomeTabela"

#
### Inserir

O **INSERT** serve para inserir algo na tabela

```
insert into cadastro (nome, endereço) value ('José Carlos','Rua das Flores 123');
```
#
### Atualizar

O **UPDATE** é utilizado para modificar ou atualizar dados que já existem em uma tabela.

Esse comando serve para modificar dados presentes na coluna de uma tabela, todos de uma vez só.
```
update nomeTabela set nomeColuna
```
Esse outro serve para mudar uma parte especifica da tabela.
```
update nomeTabela set nomeColuna = nomeAlterar where id = x
```
O nomeAlterar é o que quer mudar, e o where id = x é o id onde esse nome está.

#
### Apagar

O **DELETE** serve para deletar uma coluna ou uma tabela
```
delete from nomeColuna
```


#
### Exemplo da criação de uma Tabela

```
create tables cadastro(
    ->id INT INT AUTO_INCREMENT PRIMARY KEY,
    -> nome VARCHAR(100)
    -> endereço VARCHAR(100)
    -> criado_por VARCHAR(100) DEFAULT (USER())
);
```
