# Projeto de Cadastro de Livros em uma Biblioteca com Django REST Framework

GitHub: [Link](https://github.com/brennovasque/biblioteca)

## Introdução

O projeto consiste em uma aplicação desenvolvida em Python usando o framework Django, incluindo o Django REST Framework para a criação de APIs. Ele permite o cadastro de livros em uma biblioteca, juntamente com o registro de autores e gêneros dos livros. A aplicação oferece funcionalidades para adicionar, visualizar, atualizar e excluir livros, autores e gêneros, além de fornecer uma API para interações externas.

## Estrutura do Projeto

O projeto é composto por vários arquivos, incluindo os modelos (models.py) mencionados abaixo:

### Author
O modelo Author representa um autor de livro e possui os seguintes campos:

firstName (CharField): O primeiro nome do autor (limite de 15 caracteres).
lastName (CharField): O sobrenome do autor (limite de 20 caracteres).
birthDate (DateField): A data de nascimento do autor (opcional).

O modelo Author utiliza a classe Meta para definir a ordenação padrão dos registros por firstName. Além disso, é aplicada uma restrição de unicidade, garantindo que não haja dois autores com o mesmo nome completo (firstName + lastName). Caso essa restrição seja violada, uma mensagem de erro personalizada será exibida.

### Genre
O modelo Genre representa um gênero de livro e possui o seguinte campo:

name (CharField): O nome do gênero (limite de 30 caracteres).

O modelo Genre utiliza a classe Meta para definir a ordenação padrão dos registros por name. Também é aplicada uma restrição de unicidade para o campo name, garantindo que não haja dois gêneros com o mesmo nome. Caso essa restrição seja violada, uma mensagem de erro personalizada será exibida.

### Book
O modelo Book representa um livro e possui os seguintes campos:

name (CharField): O nome do livro (limite de 40 caracteres).
genre (ForeignKey): A referência ao gênero do livro.
author (ForeignKey): A referência ao autor do livro.
amountPages (PositiveIntegerField): O número de páginas do livro (valor positivo).
publicationDate (DateField): A data de publicação do livro.
rent (BooleanField): Um campo booleano que indica se o livro está alugado ou não (padrão é False).

O modelo Book utiliza o método __str__ para retornar o nome do livro como representação de string.

### Além disso, existem os seguintes arquivos relacionados ao Django REST Framework:

### urls.py
O arquivo `urls.py` define as rotas e endpoints da API. Ele importa as views e os viewsets necessários e utiliza o `routers.DefaultRouter` para registrar a rota dos livros (`books`) com o viewset `BooksViewSet`. Também são definidas rotas para as views relacionadas à interface web, como a listagem, criação, edição e exclusão de livros.

### serializers.py
O arquivo `serializers.py` contém os serializadores do Django REST Framework. No caso deste projeto, há apenas um serializador chamado `BooksSerializer`, que mapeia o modelo `Book` para uma representação em formato JSON. O serializador especifica o modelo e os campos a serem incluídos na serialização, neste caso, todos os campos do modelo `Book` são incluídos.

### viewsets.py
O arquivo `viewsets.py` contém os viewsets do Django REST Framework. Neste projeto, há um viewset chamado `BooksViewSet` que herda de `viewsets.ModelViewSet`. O viewset define a classe do serializador como `BooksSerializer` e o conjunto de consultas como `models.Book.objects.all()`, o que indica que todas as instâncias do modelo `Book` devem ser incluídas na API.

## Funcionalidades

A aplicação oferece as seguintes funcionalidades tanto na interface web quanto na API:

### Cadastro de Autores
- Adicionar um novo autor, informando o primeiro nome, sobrenome e data de nascimento (opcional).
- Visualizar a lista de autores cadastrados.
- Atualizar as informações de um autor existente (somente na tela de admin do Django).
- Excluir um autor (somente na tela de admin do Django).

### Cadastro de Gêneros
- Adicionar um novo gênero, informando o nome.
- Visualizar a lista de gêneros cadastrados.
- Atualizar as informações de um gênero existente (somente na tela de admin do Django).
- Excluir um gênero (somente na tela de admin do Django).

### Cadastro de Livros
- Adicionar um novo livro, informando o nome, gênero, autor, número de páginas, data de publicação e status de aluguel.
- Visualizar a lista de livros cadastrados.
- Atualizar as informações de um livro existente.
- Excluir um livro.


### API de Livros
- A API disponibiliza endpoints para interações externas com os livros cadastrados.
- Os endpoints incluem a listagem, criação, atualização e exclusão de livros.
- Os dados são retornados em formato JSON, seguindo a estrutura definida no serializador `BooksSerializer`.

# Documentação - Rota "/booklist/books/"

Quando o usuário acessa a URL "http://127.0.0.1:8080/booklist/books/" da aplicação, ocorre o redirecionamento para a rota correspondente no Django, que está configurada no arquivo urls.py do app criado. Essa rota está associada à listagem de livros cadastrados na biblioteca. A seguir, detalharemos o que acontece quando o usuário acessa essa rota.

## Fluxo da Rota

1.	O usuário faz uma solicitação HTTP GET para a URL "http://127.0.0.1:8080/booklist/books/".
2.	A solicitação é enviada para o servidor onde a aplicação Django está sendo executada.
3.	O Django recebe a solicitação e começa a processá-la.
4.	O Django verifica as configurações de rota definidas no arquivo urls.py do aplicativo principal para determinar qual função ou classe de visualização deve lidar com essa rota.
5.	Como a rota "/booklist/books/" não está definida diretamente no arquivo urls.py do aplicativo principal, a solicitação é passada para o arquivo urls.py do app criado.
6.	O arquivo urls.py do app criado define a rota "/list/" associada à classe de visualização BookList.as_view().
7.	A classe de visualização BookList é instanciada.
8.	A classe de visualização contém a lógica necessária para processar a solicitação GET e retornar a lista de livros cadastrados na biblioteca.
9.	A classe de visualização executa as operações necessárias, como acessar o modelo Book e recuperar os registros correspondentes.
10.	Os registros dos livros são serializados usando o BooksSerializer, que converte os objetos Python em uma representação JSON adequada para a resposta da API.
11.	A classe de visualização retorna a resposta HTTP contendo a lista de livros serializados.
12.	O Django envia a resposta de volta ao cliente que fez a solicitação.
13.	O cliente recebe a resposta HTTP contendo a lista de livros cadastrados na biblioteca.

## Resposta da Rota

Quando a rota "/booklist/books/" é acessada com uma solicitação HTTP GET, a resposta retornada contém uma lista de livros cadastrados na biblioteca. A lista é retornada em formato JSON, seguindo a estrutura definida no BooksSerializer. Cada livro na lista contém informações como o nome do livro, gênero, autor, número de páginas, data de publicação e status de aluguel.

Exemplo de resposta em formato JSON:
[
   {
        "id": 1,
        "name": "Livro 1",
        "genre": "Ficção Científica",
        "author": "Autor 1",
        "amountPages": 300,
        "publicationDate": "2022-01-01",
        "rent": false
    },
    {
        "id": 2,
        "name": "Livro 2",
        "genre": "Romance",
        "author": "Autor 2",
        "amountPages": 250,
        "publicationDate": "2021-05-10",
        "rent": true
    },
    ...
]

# Documentação - Rota "/booklist/booksrent/"

Quando o usuário acessa a URL "http://127.0.0.1:8080/booklist/booksrent/" da aplicação, ocorre o redirecionamento para a rota correspondente no Django, que está configurada no arquivo urls.py do app criado. Essa rota está associada à API que retorna a lista de livros alugados na biblioteca. A seguir, detalharemos o que acontece quando o usuário acessa essa rota.

## Fluxo da Rota

1.	O usuário faz uma solicitação HTTP GET para a URL "http://127.0.0.1:8080/booklist/booksrent/".
2.	A solicitação é enviada para o servidor onde a aplicação Django está sendo executada.
3.	O Django recebe a solicitação e começa a processá-la.
4.	O Django verifica as configurações de rota definidas no arquivo urls.py do aplicativo principal para determinar qual função ou classe de visualização deve lidar com essa rota.
5.	Como a rota "/booklist/booksrent/" não está definida diretamente no arquivo urls.py do aplicativo principal, a solicitação é passada para o arquivo urls.py do app criado.
6.	O arquivo urls.py do app criado define a rota "/booksrent/" associada à classe de visualização BooksRent.as_view().
7.	A classe de visualização BooksRent é instanciada.
8.	A classe de visualização contém a lógica necessária para processar a solicitação GET e retornar a lista de livros alugados na biblioteca.
9.	A classe de visualização executa as operações necessárias, como acessar o modelo Book e filtrar os registros com o status de aluguel marcado como "True".
10.	Os registros dos livros alugados são serializados usando o BooksSerializer, que converte os objetos Python em uma representação JSON adequada para a resposta da API.
11.	A classe de visualização retorna a resposta HTTP contendo a lista de livros alugados serializados.
12.	O Django envia a resposta de volta ao cliente que fez a solicitação.
13.	O cliente recebe a resposta HTTP contendo a lista de livros alugados na biblioteca.

## Resposta da Rota

Quando a rota "/booklist/booksrent/" é acessada com uma solicitação HTTP GET, a resposta retornada contém uma lista de livros atualmente alugados na biblioteca. A lista é retornada em formato JSON, seguindo a estrutura definida no BooksSerializer. Cada livro na lista contém informações como o nome do livro, gênero, autor, número de páginas, data de publicação e status de aluguel.
Exemplo de resposta em formato JSON:

[
    {
        "id": 2,
        "name": "Livro 2",
        "genre": "Romance",
        "author": "Autor 2",
        "amountPages": 250,
        "publicationDate": "2021-05-10",
        "rent": true
    },
    {
        "id": 5,
        "name": "Livro 5",
        "genre": "Suspense",
        "author": "Autor 3",
        "amountPages": 400,
        "publicationDate": "2020-09-15",
        "rent": true
    },
    ...
]

Em ambos os endpoints das APIs, acessando via navegador (http://127.0.0.1:8080/), ao fim das páginas, o usuário também consegue adicionar livros à Biblioteca, colocar as informações necessárias e clicando no método “Post”:
 
 
## Postman

Para utilizar a API, você pode acessar os seguintes links no seu navegador ou em ferramentas como o Postman:

* Para obter a lista de todos os livros alugados, acesse: http://localhost:8080/booklist/booksrent
* Para obter a lista de todos os livros cadastrados na biblioteca, acesse: http://localhost:8080/booklist/books

Ao acessar esses links, você receberá a resposta contendo as informações relevantes conforme descrito na documentação. Certifique-se de que o ambiente esteja em execução para garantir o correto funcionamento da API.

## Observações Importantes

Antes de executar a aplicação, é importante realizar algumas etapas de configuração. Primeiramente, certifique-se de ter instalado a Venv (Virtual Environment) localmente no projeto, pois isso garantirá a criação de um ambiente isolado com as dependências corretas. Isso pode ser feito executando o comando python -m venv nome_da_venv no diretório raiz do projeto. Em seguida, ative a Venv com o comando source nome_da_venv/bin/activate (no Linux/Mac) ou .\nome_da_venv\Scripts\activate (no Windows).
Além disso, para uma experiência completa, é recomendável preencher o banco de dados com pelo menos 3 livros antes de utilizar a aplicação. Isso permitirá explorar todas as funcionalidades, como a listagem, criação, atualização e exclusão de livros. Caso o banco de dados esteja vazio, a resposta da aplicação pode não refletir corretamente o funcionamento esperado. Portanto, certifique-se de inserir dados suficientes para uma demonstração adequada da aplicação.
Após seguir essas orientações, você estará pronto para executar a aplicação e desfrutar de todas as suas funcionalidades.

## Considerações Finais

Este projeto em Python/Django utiliza o Django REST Framework para fornecer uma API para o cadastro de livros em uma biblioteca, juntamente com o registro de autores e gêneros. Além das funcionalidades oferecidas na interface web, a API permite interações externas com os dados, facilitando a integração com outros sistemas ou aplicativos. O uso do Django REST Framework proporciona uma maneira eficiente e flexível de criar APIs no contexto do framework Django.
