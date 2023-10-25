# Registro de Decisão de Arquitetura (ADR)

## Título: Utilização do Framework Scrapy para o Serviço de [85ESE-web-crawler-cifras](https://github.com/Mateus-Gabardo/85ESE-web-crawler-cifras)

## Status: Aceito

## Contexto

O projeto em questão tem como objetivo criar um serviço de crawler para extrair informações de músicas do site CifraClub bem como outros sites de cifras disponíveis na web. O serviço será o núcleo de todo o projeto devendo ser escalonável e eficiente, permitir a expansão para outros sites de cifras.

## Decisão

A decisão tomada pela equipe de desenvolvimento é a utilização do framework Scrapy para a implementação do serviço de crawler. O Scrapy é um framework de web scraping em Python amplamente reconhecido e utilizado pela comunidade de desenvolvedores. A escolha se baseia em diversas razões técnicas:

1. **Eficiência e Desempenho:** O Scrapy é conhecido por sua eficiência e desempenho na realização de tarefas de web scraping. Ele é capaz de extrair dados de forma rápida e eficaz, o que é essencial para coletar um grande volume de informações do site CifraClub.

2. **Robustez:** O Scrapy oferece mecanismos robustos para lidar com situações imprevistas, como falhas de rede, requisições interrompidas e validação de dados coletados. Essa robustez é fundamental para garantir a confiabilidade do serviço de crawler.

3. **Arquitetura Modular:** O Scrapy adota uma arquitetura modular que permite separar as diferentes etapas do processo de web scraping, como a solicitação de páginas, o processamento de dados e o armazenamento em bancos de dados. Isso facilita a manutenção e escalabilidade do serviço.

4. **Comunidade Ativa:** O Scrapy possui uma comunidade ativa de desenvolvedores e uma ampla documentação disponível. Isso significa que a equipe terá suporte e recursos para solucionar problemas e implementar melhorias de forma contínua.

5. **Flexibilidade:** O Scrapy oferece flexibilidade para personalizar o comportamento do crawler de acordo com as necessidades específicas do projeto. É possível definir regras de extração, limitar o acesso a domínios específicos e muito mais.

## Consequências

A decisão de utilizar o framework Scrapy para o serviço de crawler traz as seguintes consequências:
**Positivas**
- Garante a confiabilidade e robustez do serviço, tornando-o capaz de lidar com diferentes cenários e situações adversas.
- Simplifica a manutenção e evolução do serviço, graças à arquitetura modular e à documentação abrangente do Scrapy.
- Permite a extração de uma grande quantidade de dados de músicas de forma escalável.
- Promove a padronização da implementação, uma vez que o Scrapy é amplamente reconhecido como uma escolha sólida para web scraping em Python.

**Desafios potencias**

1. **Configuração Inicial:** A configuração inicial do ambiente de desenvolvimento e do Scrapy pode ser desafiadora, especialmente para membros da equipe que não têm experiência anterior com a ferramenta.

2. **Modelagem de Dados:** A extração e modelagem dos dados coletados dos sites de cifras exigem a modelagem correta para a extração dos mesmos.

3. **Taxa de Acesso ao Site:** É importante garantir que o crawler não sobrecarregue o site CifraClub com solicitações excessivas. Isso fará com que ele fique inacessível e não consiga exercer a função destinada a ele.