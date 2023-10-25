# Documento de especificações do projeto de Microserviços para Extração de Letras de Músicas

![](https://github.com/Mateus-Gabardo/85ESE-web-crawler-api/assets/46227839/cc49404b-84c3-4210-986e-1e3261e1ccb1)

## Visão Geral
O projeto tem como objetivo criar um sistema de microserviços para extrair informações de músicas do site cifraclub.com.br, organizar as informações 
relevantes e armazená-las em um banco de dados PostgreSQL. O sistema será composto por três microserviços interconectados via arquitetura REST que desempenham funções específicas, incluindo especificamente um crawler para extrair letras de músicas, um agendador para chamar o crawler em intervalos regulares e uma API backend para interagir com os dados coletados bem como realizar a comunicação entre eles.

![](https://github.com/Mateus-Gabardo/85ESE-web-crawler-api/assets/46227839/933380bd-ac8a-45e3-8c5b-47d830eea931)

## Microserviços

### 1. Crawler de Letras de Músicas
   - **Objetivo**: Extrair informações de músicas do site cifrasclub.com, incluindo letras, letras e acordes título e compositor.
   - **Tecnologia**: Utilizar o framework Scrapy para a extração de dados.
   - **Funcionalidades**:
     - Deverá ser capaz de entrar navegar dentro site, na listagem específica e extrair todas as informações relevantes.
     - Deve ser capaz de coletar o título, compositor, somente a letra e letra e acordes.
     - Deve retornar os dados em um formato estruturado em JSON.

### 2. Agendador
   - **Objetivo**: Chamar o crawler de letras de músicas em intervalos regulares para identificar novas músicas que foram adicionadas ao site cifrasclub.com.
   - **Tecnologia**: Microserviço desenvolvido de Spring-Boot (Java);
   - **Funcionalidades**:
     - Configurar e gerenciar o agendamento das tarefas do crawler.
     - Executar o crawler em intervalos predefinidos.

### 3. API Backend
   - **Objetivo**: Fornecer uma interface para interagir com o microserviço de crawler dados coletados pelo crawler e agendador.
   - **Tecnologia**: Desenvolver uma API RESTful usando um framework adequado (por exemplo, Flask ou Django).
   - **Funcionalidades**:
     - Disponibilizar endpoints para acessar informações sobre músicas.
     - Permitir consultas por título, artista, acordes, etc.
     - Suportar operações CRUD (Create, Read, Update, Delete) para gerenciar os dados no banco de dados.

## Banco de Dados
- Utilizar PostgreSQL como o sistema de gerenciamento de banco de dados para armazenar as informações das músicas coletadas.

## Fluxo de Trabalho
1. O Agendador chama periodicamente o Crawler de Letras de Músicas.
2. O Crawler extrai informações de músicas do site cifrasclub.com e retorna as informações úteis já formatadas.
3. A API Backend fornece uma interface para consultar e gerenciar os dados coletados, bem como chamar o crawler de música para realizar a extração dos dados. Será ele o responsável por salvar os dados.

## Requisitos funcionais

| **Id** | **Descrição** | **Versão** | **Data**       | **Status** |
|--------|---------------|------------|----------------|------------|
| RF01   | O sistema deve ser capaz de extrair as letras de músicas do site cifraclub.com.br | V01 | 23-10-23 | Em desenvolvimento |
| RF02   | O sistema deve ser capaz de organizar as informações relevantes extraídas das músicas | V01 | 23-10-23 | Em desenvolvimento |
| RF03   | O sistema deve ser capaz de armazenar as informações das músicas em um banco de dados PostgreSQL | V01 | 23-10-23 | Em desenvolvimento |
| RF04   | O sistema deve ser capaz de validar e limpar os dados extraídos das músicas para eliminar informações indesejadas | V01 | 23-10-23 | Em desenvolvimento |
| RF05   | O sistema deve ser capaz de agendar a extração das letras de músicas em intervalos regulares | V01 | 23-10-23 | Em desenvolvimento |
| RF06   | O sistema deve fornecer uma API backend para interagir com os dados coletados e permitir a comunicação entre os componentes | V01 | 23-10-23 | Em desenvolvimento |
| RF07   | O sistema deve permitir aos usuários visualizar as letras de músicas de forma legível e amigável | V01 | 23-10-23 | Em desenvolvimento |
| RF08   | O sistema deve ser capaz de atualizar periodicamente as letras de músicas para refletir as alterações no site cifraclub.com.br | V01 | 23-10-23 | Em desenvolvimento |

## Requisitos não funcionais

| **Id** | **Descrição** | **Versão** | **Data** | **Status** |
|--------|---------------|------------|----------|------------|
| RNF01  | O sistema deve ser disponibilizado como uma API (Application Programming Interface) para permitir a interação e integração com outros sistemas e aplicativos de forma eficiente e padronizada. | V01 | 23-10-23 | Em desenvolvimento |

## Diagrama de casos de uso
<img src="https://github.com/Mateus-Gabardo/85ESE-web-crawler-api/assets/92892326/172b721d-7dd5-40cf-b143-f8c693993ab1" width="600">

## Detalhamento dos casos de uso

### UC01 - Extrair Letras de Músicas
| Nome | UC01 - Extrair Letras de Músicas |
|------|----------------------------------|
| Escopo | Extrair letras de músicas do site de cifras (RF01) |
| Descrição do Propósito | Permitir que o sistema extraia letras de músicas do site de cifras |
| Interessados e Interesses | Sistema, administradores do sistema |
| Pré-condições | N/A |
| Pós-Condições | Letras de músicas extraídas e armazenadas no banco de dados (RF02, RF03) |
| Fluxo de Eventos Normal | 1. O sistema inicia a extração das letras de músicas. 2. O sistema organiza as informações extraídas (RF02). 3. O sistema armazena as informações no banco de dados PostgreSQL (RF03). |
| Fluxo de Eventos de Exceção | 1. O sistema não consegue extrair uma letra de música específica.|

**P01**

Payload
```json
{
"url" : "Url do site de cifras"
}
```
Response
```json
{
"title":"Titulo da musica",
"lyric": "Letra",
"author": "Nome do autor",
"cifra" : "XML da cifra",
"link_ref" : "endereço da url"
}
```
### UC02 - Agendar Extração de Letras de Músicas
| Nome | UC02 - Agendar Extração de Letras de Músicas |
|------|-----------------------------------------------|
| Escopo | Agendar a extração de letras de músicas em intervalos regulares (RF05) |
| Descrição do Propósito | Permitir que o sistema agende a extração de letras de músicas em momentos específicos. |
| Interessados e Interesses | Sistema, administradores do sistema |
| Pré-condições | N/A |
| Pós-Condições | Agendamento realizado com sucesso (RF05) |
| Fluxo de Eventos Normal | 1. O sistema agenda a extração de letras de músicas em intervalos regulares. |

### UC03 - Manter letras de música
| Nome | UC03 - Manter letras de música |
|------|-----------------------------------------------|
| Escopo | Fornecer uma API backend para interagir com os dados coletados e permitir a comunicação entre os componentes (RF06) |
| Descrição do Propósito | Permitir que os usuários e outros sistemas interajam com os dados coletados. |
| Interessados e Interesses | Usuários, sistemas externos |
| Pré-condições | N/A |
| Pós-Condições | Interações com os dados coletados realizadas com sucesso (RF06) |
| Fluxo de Eventos Normal | 1. Os usuários ou sistemas externos fazem solicitações para interagir com os dados. 2. O sistema responde às solicitações e permite a interação com os dados (RF06). |
| Fluxo de Eventos de Exceção | 1. O sistema não consegue atender a uma solicitação específica. |

## Arquitetura do software
A arquitetura proposta para este projeto é baseada em microserviços interconectados, que desempenham funções específicas no contexto da extração, organização e armazenamento de informações de músicas do site cifraclub.com.br, bem como outros sites de música. Microserviços é uma abordagem arquitetônica para o desenvolvimento de software na qual uma aplicação é desmembrada em componentes independentes e altamente especializados, chamados de microserviços. Cada microserviço executa uma função específica e se comunica com os outros por meio de interfaces bem definidas, normalmente utilizando protocolos como HTTP/REST ou gRPC. Essa abordagem permite o desenvolvimento, implantação e escalabilidade independentes de cada microserviço, facilitando a manutenção e melhorando a flexibilidade do sistema como um todo. Neste caso, o sistema aqui apresentado é composto por três microserviços interconectados, implementando um crawler para extração de letras de músicas, um agendador para chamar o crawler em intervalos regulares e uma API backend para interagir com os dados coletados e coordenar a comunicação entre esses componentes.

A comunicação entre esses microserviços é realizada seguindo o padrão REST (Representational State Transfer). O REST é um estilo arquitetural que utiliza o protocolo HTTP para realizar a comunicação entre sistemas distribuídos. No contexto deste projeto, a API backend e os outros microserviços se comunicam por meio de solicitações HTTP, como GET, POST, PUT e DELETE, para acessar e manipular recursos (como as letras de músicas) de forma padronizada.

O REST é baseado em princípios simples, incluindo a utilização de URIs (Uniform Resource Identifiers) para identificar recursos, o uso de métodos HTTP para definir ações a serem executadas nos recursos (por exemplo, GET para recuperar, POST para criar), e a transferência de representações de recursos (normalmente em formato JSON ou XML) entre o cliente e o servidor. Isso torna a comunicação eficiente e altamente flexível.

### Estilo arquitetural
#### **Web-crawler-api**
Utilizará a arquitetura própria do framework Spring que une o padrão de arquitetura em camadas (também conhecido como arquitetura de camadas) e o princípio de Inversão de Controle (IoC);
Dentre as camadas comum estão:

   - **Camada de Modelo (Model):** Nesta camada, você define as classes que representam seus objetos de negócios, também conhecidos como modelos. Essas classes geralmente mapeiam diretamente para tabelas de banco de dados em aplicativos de persistência de dados.

   - **Camada de Repositório (Repository):** A camada de repositório é responsável pelo acesso a dados. Aqui, você define interfaces de repositório ou classes que interagem com o banco de dados para realizar operações de CRUD (Create, Read, Update, Delete) em objetos de modelo.

   - **Camada de Serviço (Service):** A camada de serviço contém a lógica de negócios do aplicativo. Os serviços coordenam as operações entre os repositórios e modelam as classes para executar a lógica de negócios.

   - **Camada de Controle (Controller):** A camada de controle cuida das solicitações e respostas HTTP. Controladores recebem solicitações do cliente, interagem com os serviços e retornam respostas apropriadas.

   - **Camada de Apresentação (View):** Em muitos casos, especialmente em aplicativos da web, há uma camada de apresentação que lida com a renderização de páginas e a apresentação de dados para o usuário.

2. **Inversão de Controle (IoC):**
   O Spring faz uso extensivo do princípio de Inversão de Controle (IoC) por meio de seu contêiner IoC. Isso significa que o controle da criação e gerenciamento de objetos é transferido do código de aplicativo para o contêiner Spring. Isso promove a desvinculação e facilita a manutenção e teste de componentes individuais.

#### **Web-crawler-cifras**
Utilizará a arquitetura própria do framework utilizado para web scraping [Scrapy](https://docs.scrapy.org/en/latest/index.html). Ele une a arquitetura de camadas ([Layered Arqchitecture](https://www.baeldung.com/cs/layered-architecture).
O Scrapy é um framework de web scraping e crawling rápido e poderoso usado para extrair dados estruturados de sites. É um framework de código aberto e colaborativo que pode ser utilizado para uma ampla gama de finalidades, desde mineração de dados até monitoramento e testes automatizados. Foi projetada para ser **modular** e **extensível** contendo os seguintes componentes:

- **Engine (Motor)**: O motor é responsável por controlar o fluxo de dados entre todos os componentes do sistema e acionar eventos quando ocorrem ações específicas.
- **Scheduler (Agendador)**: O agendador recebe solicitações do motor e as enfileira para serem processadas posteriormente (também para o motor) quando o motor as solicitar.
- **Downloader (Baixador)**: O baixador é responsável por buscar páginas da web e entregá-las ao motor, que por sua vez, as fornece para os spiders.
- **Spiders (Spiders)**: Os spiders são classes personalizadas escritas pelos usuários do Scrapy para analisar respostas e extrair itens delas ou gerar solicitações adicionais a serem seguidas.
- **Item Pipeline (Pipeline de Itens)**: A pipeline de itens é responsável por processar os itens depois que eles são extraídos (ou raspados) pelos spiders. Tarefas típicas incluem limpeza, validação e persistência (como armazenar o item em um banco de dados).

<div style="text-align:center;">
  <figure>
    <img src="https://docs.scrapy.org/en/latest/_images/scrapy_architecture_02.png" width="600" alt="Arquitetura do Scrapy">
  </figure>
</div>

###### Relação com o SOLID
A arquitetura em camadas tem algumas relações com os princípios do SOLID, que são diretrizes de design de código orientado a objetos. Dentre os princípios do SOLID, podemos destacar os seguintes e relacioná-los à arquitetura em camadas:

1. **Princípio da Responsabilidade Única (SRP - Single Responsibility Principle):** O SRP prega que uma classe deve ter apenas um motivo para mudar. Na arquitetura em camadas, cada camada tem uma responsabilidade claramente definida.

2. **Princípio do Aberto/Fechado (OCP - Open/Closed Principle):** O OCP incentiva que o software seja aberto para extensão, mas fechado para modificação. Na arquitetura em camadas, as camadas são projetadas de forma a permitir a extensão por meio da adição de novas camadas ou componentes, sem a necessidade de modificar as camadas existentes. Isso promove a extensibilidade da arquitetura.

3. **Princípio da Inversão de Dependência (DIP - Dependency Inversion Principle):** O DIP incentiva a dependência em abstrações, não em implementações concretas. Na arquitetura em camadas, as camadas superiores dependem das camadas inferiores por meio de interfaces bem definidas, o que promove a inversão de dependência. Isso permite que diferentes implementações possam ser usadas em cada camada, desde que cumpram as interfaces especificadas.

4. **Princípio da Substituição de Liskov (LSP - Liskov Substitution Principle):** Embora o LSP seja mais aplicável a relacionamentos de herança, ele enfatiza que os objetos derivados devem ser substituíveis por objetos de suas classes base. Na arquitetura em camadas, a consistência nas interfaces entre camadas garante que diferentes implementações possam ser usadas de maneira intercambiável nas camadas, desde que cumpram as interfaces definidas.

### ADRs
* [ADR web‐crawler‐cifras](https://github.com/Mateus-Gabardo/85ESE-web-crawler-api/wiki/Architecture-decision-records-for-web%E2%80%90crawler%E2%80%90cifras)
* [ADR web‐crawler-api](https://github.com/Mateus-Gabardo/85ESE-web-crawler-api/wiki/Architecture-decision-record--web%E2%80%90crawler%E2%80%90api)
* [ADR web‐crawler-scheduler](https://github.com/Mateus-Gabardo/85ESE-web-crawler-api/wiki/Architecture-decision-records-for-web%E2%80%90crawler%E2%80%90scheduler)

## Padrões de projeto
O uso de padrões de projeto é fundamental na engenharia de software e no desenvolvimento de sistemas complexos. Esses padrões são soluções comprovadas para problemas recorrentes de design e arquitetura de software, eles oferecem uma base sólida para a criação de sistemas que atendam às necessidades dos usuários, sejam facilmente mantidos e evoluam conforme as mudanças ocorrem.

### **Web-crawler-scheduler**
O serviço utiliza um padrão de projeto chamado _scheduler pattern_, que é responsável por controlar a execução threads de acordo com uma determinada politica de agendamento. Assim, o código só sera executado quando a condição pré estabelecida for cumprida, o que possibilita a execução recorrente de maneira automatizada.

## Pipeline
### Versionamento
- **GitHub**
Plataforma de hospedagem de código-fonte que oferece controle de versão e colaboração para desenvolvedores. Ele é amplamente utilizado para armazenar e gerenciar o código-fonte de projetos de software.

### Servidor CI/CD
- **Jenkins**
Ferramenta de automação de código aberto que permite criar pipelines de entrega contínua e integração contínua. Ele é altamente configurável e suporta uma ampla variedade de plugins que facilitam a automação de tarefas, como compilação, teste e implantação.

### Implementação de build
- **Maven e Docker**
O Maven é uma ferramenta de automação de compilação amplamente utilizada na construção de projetos Java. Ele simplifica o processo de compilação, teste e empacotamento de aplicativos Java, garantindo que as dependências sejam gerenciadas de forma eficaz.
Já o Docker é uma plataforma de contêiner que permite empacotar aplicativos e suas dependências em contêineres isolados. Ele simplifica o processo de implantação, garantindo que os aplicativos sejam executados consistentemente em diferentes ambientes, desde o desenvolvimento até a produção.

### Ambientes
Foram definidos três ambientes conforme o padrão atual do mercado de desenvolvimento de software, são eles:

* **Local** - O ambiente de desenvolvimento local é amplamente utilizado no processo de desenvolvimento de software. Este ambiente é configurado na própria máquina do desenvolvedor, com o objetivo de permitir a execução e teste prático do software de maneira controlada e isolada dos demais ambientes. Garantindo assim que as modificações realizadas durante o desenvolvimento funcionem de maneira esperada, servindo como uma revisão antes que o software seja liberado para o ambiente de homologação.

* **Homologação** - O ambiente de homologação é extremamente importante para a garantia de qualidade do software, apôs o desenvolvimento e teste inicial do sistema, o software é testado de maneira rigorosa para garantir que atenda aos requisitos de negócio, qualidade e segurança. Com a aprovação nesses testes, o software é homologado e está pronto para seguir para produção.

* **Produção** - O ambiente de produção é o ponto mais crítico e a etapa final no ciclo do processo de desenvolvimento, este ambiente disponibiliza efetivamente o sistema ao uso final do cliente. O ambiente de produção deve garantir que o sistema possua disponbilidade, desempenho, confiabilidade e segurança.

Cada um dos ambientes possui caracteristicas e usos distintos, mas somente se utilizados de maneira conjunta e em sequência poderam garantir que o software seja desenvolvido de maneira profissional, e o processo de desenvolvimento cause o mínimo impacto possível aos usuários do sistema.

### Deploy
* **Github Actions, Jenkins e Nexus** O Github Actions é uma ferramenta integrada ao Github que permite a execução de fluxos de trabalho de maneira automatizada por meio da utilização de gatilhos de eventos, como ao realizar o push em uma branch específica o processo de deploy ser executado automaticamente.

### Execução
- **Docker e Kubernetes**
O Kubernetes é um orquestrador automatizado de containers, nele é possível automatizar a implantação, escalonamento e o gerenciamento dos aplicativos. O Docker e o Kubernetes funcionam de maneira extremamente eficiêntes quando utilizados em conjunto, ficando em responsabilidade do Docker a criação do container, e do Kubernetes o gerenciamento deles em cluster. Sendo assim, é possível controlar diversos aspectos, como o número máximo de réplicas, a quantidade de memória e processamento utilizado. O que trás diversos aspectos positivos, como a escalabidade, a auto recuperação, a reversão em caso de falha e a implementação contínua.

### Testes
- **Unitário (JUnit)** O JUnit é a ferramenta mais popular para testes unitários em Java, ela permite que o código seja testado de maneira isolada.
- **Integração (Postman)** O Postman é uma ferramenta amplamente utilizada para testes de API, com ela é possível definir solicitações e validar suas respostas.
- **Cobertura** Para o presente trabalho foi definido uma cobertura mínima de 60%.

### Gerenciamento de artefatos
- **SonarQube** O Sonar é uma ferramenta utilizada para a garantia de qualidade do código, com ela é possível gerar uma série de relatórios importantes como a medição da cobertura de código, detecção de vulnerabilidades, revisão de código e análise de código.

### Monitoramento
- **Grafana** O Grafana é uma ferramenta para monitoramento e visualização de dados da aplicação, ela permite a visualização acessível e interativa de informações relevantes do sistema por meio de painéis.

### Documentação
- **Swagger**
O Swagger é um conjunto de ferramentas amplamente utilizado no mercado para a documentação de APIs, ele oferece um conjunto de funcionalidades que permite que a documentação seja construida de maneira automática com base no código que foi desenvolvido. Isso possibilita que a documentação esteja sempre atualizada e disponível para consulta quando necessario. Essas caracteristicas fazem com o que o Swagger seja fundamental em sistemas com amplas arquiteturas ou com uma grande complexidade na comunicação, já que faz com que não seja necessário o acionamento do time responsável para a integração da API com outros sistemas.

### Gerenciamento do projeto
Para gerenciamento do projeto será utilizado a própria plataforma do GitHub no link
https://github.com/users/Mateus-Gabardo/projects/2/views/1