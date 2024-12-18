# Base de dados

A base de dados do sistema deve possuir o nome DBCompras. Ela deve estar contida no SQLite e deve ser executada  nativamente. A conexão com o banco de dados deve ser feita através do arquivo `DBCompras`.
# Diagrama Relacional de Banco de Dados

![image](https://github.com/user-attachments/assets/ff39266a-a5e9-4f2a-a447-f5d4b58890ad)

# Tabelas 

A seguir são descritas as tabelas a serem modeladas no banco de dados.

## produtos

| Nome               | Tipo                | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|--------------------|---------------------|----------|---------|---------------------|------------|-----------|
| Id                 | int                 | Não      | Não     | Chave Primária, auto-incremento | Única | Identificador do produto|
| nome | text                | Não      | Não     | -                   | -          | Nome do produto |
| quantidade              | int | Não      | Não     | -                   | -          | Quantidade de produtos |
| descricao | text | Não      | Não     | -                   | -          | Referente a descrição dos produtos |
| pego | bit | Não      | Não     | -                   | -          | Verificador se um produto foi pego ou não |


**Descrição**: A tabela `produtos` armazena todos os produtos da lista de compras do usuário, incluindo o nome, quantidade, descrição e se o produto foi pego ou não.