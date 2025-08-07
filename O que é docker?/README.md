# O que é Docker?

![Docker](docker.jpg)

Esse é o primeiro tópico a ser abordado pelo projeto Conhecendo o Mundo Docker, trazendo de forma conceitual o que é Docker, contêineres e a diferença para máquinas virtuais.

Este guia foi pensado para iniciantes e para quem busca uma referência rápida e prática sobre Docker. Nos próximos capítulos, você encontrará conteúdos sobre imagens Docker, Dockerfile, Docker Hub e outros aspectos práticos do uso da tecnologia. 

Começo com uma pergunta primordial para este tema. A definição da Docker Inc., empresa responsável por vender a versão comercial do Docker, é:

> Docker é uma plataforma aberta para desenvolver, enviar e executar aplicações. O Docker permite que você separe suas aplicações da infraestrutura, possibilitando a entrega rápida de software.

Basicamente, através do uso de contêineres, o Docker é capaz de executar vários aplicativos em diferentes ambientes. Por exemplo, o Docker permite executar o WordPress em sistemas Windows, Linux e MacOS.

## O que é um contêiner
Container é um pacote de uma aplicação que funciona de forma isolada do sistema operacional, com todas as suas dependências dentro de si. Uma aplicação autocontida que se comporta da mesma forma independente do ambiente em que está.

Uma analogia simples: pense em um contêiner Docker como uma marmita. Assim como uma marmita guarda uma refeição pronta, com todos os ingredientes necessários, independente de onde você vai comer, o contêiner guarda uma aplicação com tudo que ela precisa para funcionar, independente do sistema operacional ou ambiente em que será executada.

## Contêineres x VM's
A imagem abaixo elucida bastante a diferença entre essas duas tecnologias. 

![Container vs VM](containerXvm.png)

<sub>Fonte da imagem: <a href="https://4linux.com.br/wp-content/uploads/2021/08/imagem-1024x594.png" target="_blank">4linux.com.br</a></sub>

As máquinas virtuais possuem um Sistema Operacional completo somado à aplicação e suas dependências funcionando na máquina hospedeira, enquanto os contêineres são praticamente apenas a aplicação e suas dependências, utilizando o máximo possível de "coisas" da máquina hospedeira.

## Como o Docker funciona?
A tecnologia Docker usa o kernel do Linux e funcionalidades do kernel, como cGroups e namespaces, para segregar processos.
O objetivo dos containers é criar independência: a habilidade de executar diversos processos e apps separadamente para utilizar melhor a infraestrutura e, ao mesmo tempo, manter a segurança que você teria em sistemas separados.

- **Namespaces:** É através dos namespaces que conseguimos o isolamento dos processos que rodam dentro dos container.
- **Cgroups:** É uma abreviação para control groups, através do cgroups é possível limitar e isolar o acesso a recursos da máquina como processador, memória e tráfego de rede.

## Vantagens de utilizar Docker

- **Portabilidade:** através do empacotamento de dependências de uma aplicação, ela pode ser facilmente implantada em qualquer sistema operacional que suporte o Docker. Por exemplo, você pode rodar o mesmo container em diferentes servidores sem ajustes.
- **Velocidade:** como não existe a necessidade de um sistema operacional dedicado para funcionar, um container Docker pode ser iniciado e executado em poucos segundos.
- **Economia:** o Docker, graças à característica anterior, consome pouca memória e, de forma geral, outros recursos do host.
- **Segurança:** os contêineres Docker trabalham de forma isolada e independente, reduzindo riscos para o sistema hospedeiro.
- **Escalabilidade:** o Docker permite uma escalabilidade horizontal de maneira muito simples, facilitando o crescimento de aplicações conforme a demanda.

Essas vantagens tornam o Docker uma escolha popular para desenvolvedores e empresas que buscam agilidade, eficiência e flexibilidade na entrega de aplicações.

