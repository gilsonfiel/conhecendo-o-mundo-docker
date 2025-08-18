# Portainer - GUI Poderosa para Docker

## O que é?
Imagina ter um painel de controle visual para o Docker, é isso que o Portainer permite!

Portainer é uma ferramenta de gerenciamento de contêineres que simplifica a implementação, gerenciamento e manutenção de contêineres Docker. Através de uma interface gráfica de usuário (GUI), o Portainer permite gerenciar contêineres, imagens, volumes, redes e stacks sem precisar usar comandos no terminal.

Portainer pode ser usado para gerenciar contêineres em ambientes locais, bem como em clusters Docker Swarm ou Kubernetes.

## Benefícios
- Interface amigável e intuitiva (dashboard web)
- Suporte a múltiplos ambientes Docker
- Controle de acesso e usuários

## Instalação do Portainer
**Pré-requisito:** uma instância Docker.

A instalação é muito simples e exige apenas dois comandos no terminal:

**1º passo: Criar o volume Docker para armazenamento persistente dos dados do Portainer:**
```bash
docker volume create portainer_data
```

**2º passo: Executar o container Portainer:**
```bash
docker run -d \
  -p 8000:8000 \
  -p 9000:9000 \
  --name portainer \
  --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:lts
```

Pronto! Utilize `docker ps` para verificar o status do Portainer:
```text
CONTAINER ID   IMAGE                        COMMAND        CREATED         STATUS         PORTS                                                                                            NAMES
220d30c29921   portainer/portainer-ce:lts   "/portainer"   3 seconds ago   Up 2 seconds   0.0.0.0:8000->8000/tcp, 0.0.0.0:9000->9000/tcp, 9443/tcp   portainer
```

## Primeiro acesso
Para acessar a interface, abra o navegador e utilize: [http://localhost:9000](http://localhost:9000)

No primeiro acesso, é necessário definir um usuário e senha de acesso.

![Primeiro acesso](primeiro-acesso.png)

Após isso, basta escolher se quer gerenciar uma instância Docker local ou um cluster remoto.

![Dashboard inicial](dashboard.png)

No exemplo, foi escolhida uma instância local. Essa é a tela principal do Portainer, onde é possível gerenciar toda a estrutura Docker.

![Dashboard principal](dashboard2.png)

# Criando um container MySQL no Portainer

## Passo a passo

1. **Acesse o painel do Portainer**
   - Abra o navegador e acesse [http://localhost:9000](http://localhost:9000)
   - Faça login com seu usuário e senha.

2. **Selecione o ambiente Docker**
   - Escolha a instância local ou o ambiente desejado.

3. **Vá até Containers**
   - No menu lateral, clique em "Containers".
   - Clique em "Add container" (Adicionar container).

4. **Configure o container MySQL**
   - Em "Name", digite: `mysql`
   - Em "Image", digite: `mysql:8.0`

![Criando MySQL](criando-mysql.png)

5. **Configurar portas**
   - Em "Network ports configuration", clique em "Map additional port":
     - "Host" = `3306`, "Container" = `3306`

6. **Defina variáveis de ambiente**
   - Role até "Advanced container settings" > "Env".
   - Clique em "Add environment variable" e adicione:
     - `MYSQL_ROOT_PASSWORD` = `sua_senha_segura`

7. **Configure volumes (opcional, recomendado para persistência)**
   - Em "Volumes", clique em "map additional volume".
   - Em "Container", digite: `/var/lib/mysql`
   - Em "Host", digite: `/home/seu_usuario/mysql_data` (ou outro caminho desejado)

8. **Criar o container**
   - Clique em "Deploy the container".

## Resultado
O container MySQL será criado e iniciado. Você poderá visualizar logs, status e gerenciar o container diretamente pelo Portainer.

---

**Dica:** Para conectar ao MySQL, utilize um cliente MySQL apontando para `localhost:3306` com o usuário `root` e a senha definida.

**Documentação oficial do MySQL no Docker:** [https://hub.docker.com/_/mysql](https://hub.docker.com/_/mysql)

# Conclusão

Neste guia, você aprendeu como instalar, acessar e utilizar o Portainer para gerenciar ambientes Docker de forma visual e intuitiva. Foram abordados os principais benefícios da ferramenta, o passo a passo para criar containers.

O Portainer facilita o gerenciamento de containers, imagens, volumes e redes, tornando o uso do Docker mais acessível para todos os perfis de usuários. 

Para aprofundar ainda mais, consulte a [documentação oficial do Portainer](https://docs.portainer.io/) e experimente gerenciar outros tipos de aplicações e stacks pelo painel.

