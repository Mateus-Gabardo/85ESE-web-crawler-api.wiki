# Utilização do Framework Scrapy para o Serviço de [85ESE-web-crawler-api](https://github.com/Mateus-Gabardo/85ESE-web-crawler-api)

## Status: Aceito

## Contexto

O projeto visa criar um serviço de API para a extração de informações musicais de diversos sites, incluindo o CifraClub, e organizá-las para armazenamento em um banco de dados PostgreSQL. O serviço deve ser altamente escalonável e eficiente, permitindo a expansão para suportar outros sites de cifras no futuro.

## Decisão

A equipe de desenvolvimento optou por utilizar o framework Spring Boot para a implementação do serviço de API. Essa decisão foi baseada em várias razões técnicas:

1. **Eficiência e Desempenho:** O Spring Boot é conhecido por sua eficiência e desempenho no desenvolvimento de serviços e APIs. Sua capacidade de processar solicitações HTTP e gerenciar conexões de banco de dados de forma eficiente é fundamental para lidar com a alta demanda de acesso aos dados musicais.

2. **Facilidade de Configuração:** O Spring Boot simplifica a configuração de aplicativos, oferecendo um mecanismo eficaz de injeção de dependência e configuração por meio de anotações. Isso acelera o desenvolvimento e a configuração do serviço.

3. **Arquitetura de Camadas:** O Spring Boot adota uma arquitetura de camadas que se alinha perfeitamente com as melhores práticas de desenvolvimento de software. As camadas de modelo, repositório, serviço e controle podem ser facilmente implementadas usando os recursos do Spring Boot.

4. **Comunidade Ativa:** O Spring Boot possui uma comunidade ativa de desenvolvedores e ampla documentação disponível. Isso garante suporte e recursos para solucionar problemas e implementar melhorias de forma contínua.

5. **Segurança Integrada:** O Spring Boot oferece suporte integrado para segurança, incluindo autenticação e autorização, o que é essencial para proteger os dados e as operações do serviço.

## Consequências

A decisão de utilizar o framework Spring Boot para o serviço de API resulta nas seguintes consequências:

**Positivas**
- Garantia de eficiência e desempenho no processamento de solicitações de API, tornando-o capaz de suportar uma carga significativa de tráfego.
- Facilidade de configuração e desenvolvimento ágil, graças à abordagem de injeção de dependência e configuração por anotações do Spring Boot.
- Implementação das camadas de modelo, repositório, serviço e controle, promovendo a modularização e escalabilidade do código.
- Suporte contínuo da ativa comunidade Spring Boot para resolução de problemas e aprimoramentos.
- Integração simplificada de recursos de segurança para proteção dos dados e operações do serviço.

**Desafios Potenciais**
- Necessidade de configuração inicial do ambiente de desenvolvimento Spring Boot, que pode ser desafiadora para membros da equipe sem experiência prévia com a tecnologia.
- Modelagem de dados adequada, especialmente no que diz respeito à estrutura de armazenamento em um banco de dados PostgreSQL.
- Garantia do controle adequado da taxa de acesso ao site, evitando sobrecarga de solicitações aos sites de cifras, o que pode resultar em bloqueios ou restrições de acesso.