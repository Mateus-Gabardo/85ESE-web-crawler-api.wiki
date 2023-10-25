# Documento de especificações do projeto de Microserviços para Extração de Letras de Músicas

## Visão Geral
O projeto tem como objetivo criar um sistema de microserviços para extrair informações de músicas do site cifraclub.com.br, organizar as informações relevantes e armazená-las em um banco de dados PostgreSQL. O sistema será composto por três microserviços interconectados via arquitetura REST que desempenham funções específicas, incluindo especificamente um crawler para extrair letras de músicas, um agendador para chamar o crawler em intervalos regulares e uma API backend para interagir com os dados coletados bem como realizar a comunicação entre eles.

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

## Arquitetura do software
A arquitetura proposta para este projeto é baseada em microserviços interconectados, que desempenham funções específicas no contexto da extração, organização e armazenamento de informações de músicas do site cifraclub.com.br, bem como outros sites de música. Microserviços é uma abordagem arquitetônica para o desenvolvimento de software na qual uma aplicação é desmembrada em componentes independentes e altamente especializados, chamados de microserviços. Cada microserviço executa uma função específica e se comunica com os outros por meio de interfaces bem definidas, normalmente utilizando protocolos como HTTP/REST ou gRPC. Essa abordagem permite o desenvolvimento, implantação e escalabilidade independentes de cada microserviço, facilitando a manutenção e melhorando a flexibilidade do sistema como um todo. Neste caso, o sistema aqui apresentado é composto por três microserviços interconectados, implementando um crawler para extração de letras de músicas, um agendador para chamar o crawler em intervalos regulares e uma API backend para interagir com os dados coletados e coordenar a comunicação entre esses componentes.

A comunicação entre esses microserviços é realizada seguindo o padrão REST (Representational State Transfer). O REST é um estilo arquitetural que utiliza o protocolo HTTP para realizar a comunicação entre sistemas distribuídos. No contexto deste projeto, a API backend e os outros microserviços se comunicam por meio de solicitações HTTP, como GET, POST, PUT e DELETE, para acessar e manipular recursos (como as letras de músicas) de forma padronizada.

O REST é baseado em princípios simples, incluindo a utilização de URIs (Uniform Resource Identifiers) para identificar recursos, o uso de métodos HTTP para definir ações a serem executadas nos recursos (por exemplo, GET para recuperar, POST para criar), e a transferência de representações de recursos (normalmente em formato JSON ou XML) entre o cliente e o servidor. Isso torna a comunicação eficiente e altamente flexível.

### Estilo arquitetural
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




### ADRs

## Padrões de projeto

## Pipeline
### Versionamento
### Servidor CI/CD
### Implementação de build