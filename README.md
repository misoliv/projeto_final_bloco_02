# Farmácia - Projeto Final Bloco 02

<br />

<div align="center">
   <img width="512" height="512" src="https://ik.imagekit.io/milenasoliv10/PerformanceGo_2/logo_farmacia.png?updatedAt=1761577922841" title="source: imgur.com" /> 
</div>


<br /><br />

## 1. Descrição

A Farmasia faz parte do Projeto Final Bloco 02 - Backend Java Spring Boot.

Entre os principais recursos que uma Farmácia oferece, destacam-se:

- Usuário: representa os usuários que utilizam o sistema.
- Produtos: os produtos cadastrados no sistema contendfo as seguintes informações: .
- Categorias: as categorias dos produtos.

------

## 2. Sobre esta API

A API da Farmasia foi desenvolvida em Java, utilizando o framework Spring, e segue os princípios da Arquitetura MVC e REST. Ela disponibiliza endpoints para o gerenciamento dos recursos Usuário, Categoria, Produto com testes de CRUD (Create, Read, Update e Delete) realizados por meio do Insomnia.

### 2.1. Principais Funcionalidades

1 - Organizar informações por categorias.
2 - Gerenciar produtos.
3 - Cadastrar usuários.

------

## 3. Diagrama de Classes

O Diagrama de Classes é um modelo visual usado na programação orientada a objetos para representar a estrutura de um sistema. Ele exibe classes, atributos, métodos e os relacionamentos entre elas, como associações, heranças e dependências.

Esse diagrama ajuda a planejar e entender a arquitetura do sistema, mostrando como as entidades interagem e se conectam. É amplamente utilizado nas fases de design e documentação de projetos.

```mermaid

classDiagram
    direction LR

    class tb_usuarios {
        +BIGINT id <<PK>>
        DATE data_nascimento
        VARCHAR foto "VARCHAR(5000)"
        VARCHAR nome "VARCHAR(255)"
        VARCHAR senha "VARCHAR(255)"
        VARCHAR usuario "VARCHAR(255)"
    }

    class tb_categorias {
        +BIGINT id <<PK>>
        VARCHAR tipo "VARCHAR(255)"
    }

    class tb_produtos {
        +BIGINT id <<PK>>
        VARCHAR descricao "VARCHAR(100)"
        VARCHAR foto "VARCHAR(255)"
        VARCHAR marca "VARCHAR(100)"
        VARCHAR nome "VARCHAR(100)"
        DECIMAL preco "DECIMAL(38,2)"
        BIGINT categoria_id <<FK>>
    }

    tb_categorias "1" --> "many" tb_produtos : possui

```

------

## 4. Diagrama Entidade-Relacionamento (DER)

O DER (Diagrama Entidade-Relacionamento) do projeto Farmácia representa de forma visual como os dados estão organizados no banco de dados relacional e como as entidades se relacionam entre si.

<div align="center">
    <img src="https://ik.imagekit.io/milenasoliv10/PerformanceGo_2/der_farmacia.png?updatedAt=1761579168265" title="source: imgur.com" />
</div>

------

## 5. Tecnologias utilizadas

| Item                          | Descrição       |
| ----------------------------- | ----------------|
| **Servidor**                  | Apache Tomcat   |
| **Linguagem de programação**  | Java            |
| **Framework**                 | SpringBoot      |
| **ORM**                       | JPA + Hibernate |
| **Banco de dados Relacional** | MySQL           |

------

## 6. Requisitos
 
<br />
 
Para executar os códigos localmente, você precisará:
 
- [Java JDK 17+](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
- Banco de dados [MySQL](https://dev.mysql.com/downloads/)
- [STS](https://spring.io/tools)
- [Insomnia](https://insomnia.rest/download) 
 
<br />
 
## 7. Como Executar o projeto no STS
 
<br />
 
### 7.1. Importando o Projeto
 
1. Clone o repositório do Projeto [Farmácia](https://github.com/misoliv/projeto_final_bloco_02) dentro da pasta do *Workspace* do STS
 
```bash
git clone https://github.com/misoliv/projeto_final_bloco_02
```
 
2. **Abra o STS** e selecione a pasta do *Workspace* onde você clonou o repositório do projeto
3. No menu superior do STS, clique na opção: **File 🡲 Import...**
4. Na janela **Import**, selecione a opção: **General 🡲 Existing Projects into Workspace** e clique no botão **Next**
5. Na janela **Import Projects**, no item **Select root directory**, clique no botão **Browse...** e selecione a pasta do Workspace onde você clonou o repositório do projeto
6. O STS reconhecerá o projeto automaticamente
7. Marque o Projeto Final Bloco 02 no item **Projects** e clique no botão **Finish** para concluir a importação
 
<br />
 
### 7.2. Executando o projeto
 
1. Na Guia **Boot Dashboard**, localize o  **Projeto Final Bloco 02**
2. Selecione o **Projeto Final Bloco 02**
3. Clique no botão **Start or Restart** <img src="https://i.imgur.com/wdoZqWP.png" title="source: imgur.com" width="4%"/> para iniciar a aplicação
4. Caso seja perguntado se você deseja autorizar o acesso ao projeto via rede, clique no botão **Permitir Acesso**
5. Acompanhe a inicialização do projeto no console do STS
6. Verifique se o banco de dados `db_farmacia` foi criado corretamente e se as tabelas foram geradas automaticamente.
7. Utilize o [Insomnia](https://insomnia.rest/) para testar os endpoints.
 
<br />
 
> [!TIP]
>
> Ao acessar a URL `http://localhost:8080` em seu navegador, a interface do Swagger será carregada automaticamente, permitindo a visualização e a interação com os endpoints da API, bem como a consulta dos modelos de dados utilizados.
 
<br />

## 8. Contribuição
 
<br />
 
Este repositório é parte de um projeto educacional, mas contribuições são sempre bem-vindas! Caso tenha sugestões, correções ou melhorias, fique à vontade para:
 
- Criar uma **issue**
- Enviar um **pull request**
- Compartilhar com colegas que estejam aprendendo Java!
 
<br />
 
##  9. Contato
 
<br />
 
Desenvolvido por [**Milena**](https://github.com/misoliv)
Para dúvidas, sugestões ou colaborações, entre em contato via GitHub ou abra uma issue!bra uma issue!