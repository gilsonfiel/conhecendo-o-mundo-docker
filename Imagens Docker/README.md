# Imagens Docker, Dockerfile e Docker Hub

## Introdução
Este é o segundo tópico do projeto Conhecendo o Mundo Docker. Neste capítulo, você vai entender o papel das imagens Docker, aprender como criar suas próprias imagens com Dockerfile e conhecer o vasto repositório Docker Hub.

---

## Imagens Docker
Pense em uma confeiteira que faz diversos biscoitos sempre em formato de estrela. Para tal, ela utiliza sempre o mesmo molde (imagem Docker) para que todos os biscoitos (contêineres) saiam com o mesmo formato.

Essa é uma analogia simples para entender o que são as imagens Docker. Trata-se de um arquivo estático que contém tudo que a aplicação precisa para rodar: código, dependências, bibliotecas, etc. É apenas um molde para criar algo, porém a imagem em si não executa nada.

### Camadas de Imagens Docker
Uma imagem Docker é composta por várias camadas. Cada camada representa uma instrução do Dockerfile (como FROM, RUN, COPY) e contém alterações feitas no sistema de arquivos. Essas camadas são empilhadas para formar a imagem final. O Docker armazena cada camada separadamente e reutiliza camadas idênticas entre diferentes imagens, tornando o processo mais eficiente e economizando espaço em disco.

Quando você cria ou modifica uma imagem, apenas as camadas novas ou alteradas são baixadas ou armazenadas, acelerando o build e o compartilhamento de imagens.

Veja aqui como instalar Docker nos mais diversos Sistemas Operacionais: [Instalar Docker](https://docs.docker.com/get-started/get-docker/)

Irei utilizar o ambiente Linux para os exemplos.

---

## Hello World com Docker
Docker não é uma linguagem de programação, mas também tem o tradicional "Hello, World!".

Existe uma imagem oficial chamada [hello-world](https://hub.docker.com/_/hello-world) que serve para testar se o ambiente Docker está funcional.

Para inicializar um container com a imagem hello-world:
```bash
docker run hello-world
```
Caso tudo corra bem, o retorno será:
```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
e6590344b1a5: Pull complete 
Digest: sha256:ec153840d1e635ac434fab5e377081f17e0e15afab27beb3f726c3265039cfff
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

Docker procurou a imagem hello-world localmente e não encontrou, então fez o download na web ([Docker Hub](https://hub.docker.com/)). Essa imagem confirma que a instalação do Docker está funcionando.

---

## Dockerfile
![Fluxo de Build](fluxo-build.png)

<sub>Fonte da imagem: <a href="https://miro.medium.com/v2/resize:fit:1079/0*Uw0RmvCbgHBkZfi1.png" target="_blank">medium.com</a></sub>

O Dockerfile é uma ferramenta essencial para a construção de imagens Docker personalizadas. Ele é como uma receita de bolo para a geração de novas imagens.

Um Dockerfile é um script que contém instruções para construir uma imagem Docker. Ele define a imagem base, configura variáveis de ambiente, instala software e configura o contêiner para uma aplicação ou serviço.

Exemplo de Dockerfile:
```Dockerfile
# Passo 1: Escolher a imagem base
FROM alpine:latest

# Passo 2: Definir o comando padrão
CMD ["echo", "Olá, Mundo! Este é um exemplo de imagem gerada por um Dockerfile."]
```

Para criar a imagem:
```bash
docker build -t ola-mundo:1.0 .
```
- `docker build`: comando para gerar novas imagens
- `-t ola-mundo:1.0`: nome_da_imagem:tag
- `.`: contexto de build é o diretório atual

Exemplo de saída:
```
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
Install the buildx component to build images with BuildKit:
https://docs.docker.com/go/buildx/

Sending build context to Docker daemon  170.5kB
Step 1/2 : FROM alpine:latest
latest: Pulling from library/alpine
9824c27679d3: Pull complete 
Digest: sha256:4bcff63911fcb4448bd4fdacec207030997caf25e9bea4045fa6c8c44de311d1
Status: Downloaded newer image for alpine:latest
 ---> 9234e8fb04c4
Step 2/2 : CMD ["echo", "Olá, Mundo! Este é um exemplo de imagem gerada por um Dockerfile."]
 ---> Running in 7a5963550d62
 ---> Removed intermediate container 7a5963550d62
 ---> dc5bcde5aa17
Successfully built dc5bcde5aa17
Successfully tagged ola-mundo:1.0
```

Para verificar as imagens locais:
```bash
docker images
```
Exemplo de retorno:
```
REPOSITORY     TAG     IMAGE ID       CREATED              SIZE
ola-mundo      1.0     dc5bcde5aa17   About a minute ago   8.31MB
hello-world    latest  74cc54e27dc4   6 months ago         10.1kB
```

Para executar um container com a nova imagem:
```bash
docker run ola-mundo:1.0
```
Retorno:
```
Olá, Mundo! Este é um exemplo de imagem gerada por um Dockerfile.
```

Exatamente o texto definido no Dockerfile! Esse é um exemplo simples, mas o Dockerfile é uma ferramenta poderosa para desenvolvimento de aplicações.

## Gerenciando Contêineres Docker

Para verificar todos os contêineres, independente de estarem em execução ou não, utilize:

```bash
docker ps -a
```

O retorno será semelhante a:

```
CONTAINER ID   IMAGE            COMMAND                  CREATED          STATUS                      PORTS   NAMES
dbba37f583ec   ola-mundo:1.0    "echo 'Olá, Mundo! E…"   15 seconds ago   Exited (0) 15 seconds ago           gifted_yonath
f14f6ea0e980   hello-world      "/hello"                 2 minutes ago    Exited (0) 2 minutes ago            funny_wing
```

Perceba que os contêineres possuem o Status = `Exited`, ou seja, eles não estão mais em execução. Porém, o container ainda existe.

Para excluir o container é simples:

```bash
docker rm <CONTAINER_ID>
```

---

## Docker Hub
[Docker Hub](https://hub.docker.com/) é um enorme repositório público de imagens de contêineres, onde pessoas e empresas podem publicar imagens de soluções.

Por padrão, o Docker Hub é o repositório utilizado para busca de imagens.

Exemplo para baixar uma imagem Docker do [MySQL](https://hub.docker.com/_/mysql) sem executar um container:
```bash
docker pull mysql:8.0
```
Exemplo de saída:
```
8.0: Pulling from library/mysql
6f32662abb49: Pull complete 
4a8ddcb7e704: Pull complete 
ea719addcd30: Pull complete 
75a12750a873: Pull complete 
b78669873da4: Pull complete 
c1edfa30430d: Pull complete 
ee347274aa7e: Pull complete 
0caed9277bad: Pull complete 
d264cd155754: Pull complete 
031435f082ae: Pull complete 
746449b7a9a4: Pull complete 
Digest: sha256:e95435ce9c6b5507dc38ba2bf4da9d8d91d6a5d55045e70c0ffc4befd66b1eae
Status: Downloaded newer image for mysql:8.0
docker.io/library/mysql:8.0
```

Verificando as imagens:
```bash
docker images
```
Retorno:
```
REPOSITORY     TAG     IMAGE ID       CREATED          SIZE
ola-mundo      1.0     dc5bcde5aa17   13 minutes ago   8.31MB
mysql          8.0     af332304d0c6   2 weeks ago      781MB
hello-world    latest  74cc54e27dc4   6 months ago     10.1kB
```

Pronto! A imagem do MySQL está na sua máquina.

## Excluindo Imagens Docker

Para excluir as imagens `ola-mundo:1.0` e `hello-world` basta utilizar a linha de comando:

```bash
docker rmi ola-mundo:1.0 hello-world 
```

O retorno será:
```text
Untagged: ola-mundo:1.0
Deleted: sha256:dc5bcde5aa17380ea930a5e224fcc98786d2f946922ebe5028602c74d34d2ee1
Untagged: hello-world:latest
Untagged: hello-world@sha256:ec153840d1e635ac434fab5e377081f17e0e15afab27beb3f726c3265039cfff
Deleted: sha256:74cc54e27dc41bb10dc4b2226072d469509f2f22f1a3ce74f4a59661a1d44602
Deleted: sha256:63a41026379f4391a306242eb0b9f26dc3550d863b7fdbb97d899f6eb89efe72
```

O parâmetro `-f` é utilizado para forçar a exclusão mesmo que a imagem esteja em uso ou não. Deve ser utilizado com cuidado.

**Dica:** O comando `docker image prune` remove todas as imagens que não estão em uso. Utilize-o com cautela.

Para fazer upload de uma imagem para o Docker Hub, crie uma conta gratuita na plataforma. A imagem deve seguir o formato `seu_usuario/nome_da_imagem:tag`.

Para saber mais sobre compartilhar imagens via Docker Hub e o uso do comando docker push, veja: [docker push](https://docs.docker.com/reference/cli/docker/image/push/)

---
## Conclusão
Agora que você conhece os fundamentos de imagens Docker, Dockerfile e Docker Hub, experimente criar suas próprias imagens, publicar no Docker Hub e explorar diferentes cenários. 