# Criando o container MongoDB no Docker
Nesta sessão, vamos criar juntos o nosso container no docker!!!

1. Abra o seu terminal e rode o comando abaixo:

`docker run -d --name mongodb -p 27017:27017 mongo --auth`

2. Após a imagem do mongodb ser baixado e construido o container, verifique se o mesmo está executando corretamente:

`docker ps`

![](https://user-images.githubusercontent.com/44936493/93631019-4d5a7680-f9c1-11ea-9a83-238aaf6ef990.png)

# Criando os Usuários no MongoDB

1. Feito isso vamos nos conectar ao mongodb dentro do container para criarmos nossos dois usuários:
* koaAdmin: este será o usuário terá os privilégios *root*.
* koaAPI: este será o usuário que vai se comunicar com o mongodb e terá os privilégios *readWrite, dbAdmin*

2. Faça a conexão no mongodb com o seguinte comando:

`docker exec -it mongodb mongo admin`

Isso abre o shell do mongodb, veja:

![](https://user-images.githubusercontent.com/44936493/93631945-dc1bc300-f9c2-11ea-853a-cef9b1600d80.png)

3. Vamos criar nosso usuário koaAdmin:

```
use admin

db.createUser({user: "koaAdmin", pwd: "koaAdmin", roles[{role: "root", db: "admin"}]})

exit
```
Você deve obter a saída da imagem abaixo:

![](https://user-images.githubusercontent.com/44936493/93634227-a4167f00-f9c6-11ea-94c9-8404ed048f53.png)

4. Agora, vamos verificar se nosso usuário está conseguindo fazer conexão com nosso banco de dados com os seguintes comandos:

```
docker exec -it mongodb bash

mongo -u koaAdmin -p --authenticationDatabase admin

```

O resultado deve ser o seguinte:

![](https://user-images.githubusercontent.com/44936493/93634318-c9a38880-f9c6-11ea-98a0-1c03f590f58b.png)

5. Agora vamos criar o usuário de nossa API, ainda nesse shell, execute:

```
use koa-blog

db.createUser({user: "koaAPI", pwd: "koaAPI", roles: [{role: "readWrite", db: "koa-blog"}, {role: "dbAdmin", db: "koa-blog"}]})
```

O resultado dever ser este:

![](https://user-images.githubusercontent.com/44936493/93635518-d1642c80-f9c8-11ea-9c51-3438befdc629.png)

6. Vamos fazer o teste de conexão com nosso usuário novo também:

```
exit

mongo -u koaAPI -p --authenticationDatabase koa-blog
```
O resultado deve ser este:

![](https://user-images.githubusercontent.com/44936493/93635954-7bdc4f80-f9c9-11ea-9f2b-b1545f4716f3.png)

# Instalando e Configurando a IDE Nosql Client para Acessar o MongoDB

Agora vamos executar um novo container com o NosqlClient para utilizarmos com nosso MongoDB.

1. Vamos subir um novo container com o comando:

`docker run -d -p 3000:3000 mongoclient/mongoclient`

2. Agora, vamos nos conectar ao mongodb com um de nossos usuários através do Nosql Client:
* Primeiro acesse http://localhost:3000, este será o endereço do NosqlClient
* Clique em **Connect**

![](https://user-images.githubusercontent.com/44936493/93640402-ea70db80-f9d0-11ea-854b-f53c6c6f977f.png)

> Atenção: antes de criar a conexão, verifique em qual interface de rede seu container está conectado executando o seguinte comando no terminal:
>
> `docker inspect mongodb`
>
> Procure por **NetworkSettings** | **Networks** | **Gateway**

3. Crie uma nova conexão fornecendo um dos dados:
* **Host/Port:** <Seu endereço IP encontrado em Gateway>
* **Database Name:** koa-blog

![](https://user-images.githubusercontent.com/44936493/93641736-2b69ef80-f9d3-11ea-9a94-496947593e5f.png)

4. Vá para a aba Authentication e forneça os dados:
* **Authentication Type:** Scram-Sha-1
* **Username:** koaAPI
* **Password:** koaAPI
* **Authentication DB:** koa-blog

![](https://user-images.githubusercontent.com/44936493/93641954-9d423900-f9d3-11ea-8a27-2254ff96a84d.png)

5. Salve a configuração e tente se conectar.... Agora você deve ser apresentado a tela a seguir:

![](https://user-images.githubusercontent.com/44936493/93642115-e72b1f00-f9d3-11ea-9ebc-62e178c41012.png)

>
>Atenção: não se esqueça de alterar o arquivo **db.js** na raiz do projeto com os dados de **usuário**, **senha** e **nome do banco de dados** que você criar a partir desse exemplo!!
>