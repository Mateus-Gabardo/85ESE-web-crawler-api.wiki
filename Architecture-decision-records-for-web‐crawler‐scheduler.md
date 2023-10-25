# Criação de um serviço de scheduler

## Status: Aceito

## Contexto

O projeto em questão tem como objetivo criar um serviço de crawler para extrair informações de músicas do site CifraClub bem como outros sites de cifras disponíveis na web. O serviço deve ser altamente escalonável e eficiente, permitindo a expansão para suportar outros sites de cifras no futuro. É essencial garantir que o sistema seja capaz de realizar a coleta de dados de maneira regular e eficiente, mantendo o banco de dados atualizado com as informações mais recentes.

## Decisão

Decidimos implementar um scheduler personalizado para automatizar as tarefas de coleta de cifras musicais. O scheduler será responsável por agendar e executar tarefas de rastreamento em intervalos regulares, garantindo a atualização constante do banco de dados de cifras e letras de músicas.

## Consequências

A decisão de criar um serviço de scheduler traz as seguintes consequências:

**Positivas**
- **Coleta Programada** O scheduler permitirá a coleta programada de cifras musicais de acordo com os horários e frequências definidos. Isso garante que os dados estejam sempre atualizados e precisos.

- **Escalabilidade** A implementação de um scheduler personalizado oferece flexibilidade para acomodar a coleta de cifras de uma variedade de fontes. À medida que o sistema cresce, é possível expandir o scheduler de acordo com as necessidades de coleta.

- **Controle Total** Um scheduler personalizado oferece controle total sobre o agendamento e a execução das tarefas de coleta. Isso permite ajustar a frequência de coleta, prioridades e políticas de rastreamento de acordo com os requisitos específicos do sistema.

**Desafios potencias**

- **Desenvolvimento e Manutenção** A criação de um scheduler personalizado pode exigir tempo e recursos significativos para o desenvolvimento, teste e manutenção contínua. Isso pode resultar em maior complexidade no código.

- **Monitoramento Customizado** A criação de recursos de monitoramento para acompanhar o status das tarefas de coleta requer esforço adicional.