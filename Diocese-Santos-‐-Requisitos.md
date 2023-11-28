# Requisitos Funcionais e Requisitos Não-Funcionais
Nessa página, você encontrará descrição das funcionalidades do sistema.

## Requisitos Funcionais
Para facilitar a compreensão dos requisitos funcionais, foram definidos na tabela abaixo os seguintes termos que serão empregados:
|      ID       |         Descrição dos Requisitos Funcionais          | Prioridade |
| ------------- | ---------------------------------------------------- | ---------- | 
|     RF-01     | Consultar paróquias próximas dado sua geolocalização | Essencial  | 
|     RF-02     | Consultar todas as paróquias                         | Essencial  | 
|     RF-03     | Consultar todas as informações de uma paróquia       | Essencial  | 

## Diagrama de Caso de Uso
Nesse tópico, mostraremos o diagrama de caso de uso para um melhor entendimento dos requisitos do sistema.
> O diagrama de caso de uso descreve a funcionalidade proposta para um novo sistema que será projetado, é uma excelente ferramenta para o levantamento dos requisitos funcionais do sistema

![Diagrama de Caso de Uso Diocese](https://github.com/diocese-santos-org/diocese-santos-wiki/blob/main/img/uml_diocese.png)

## Requisitos Não-Funcionais
Os requisitos não-funcionais são uma parte importante do sistema, uma vez que demonstram componentes diversos e sua notoriedade em relação ao sistema.

### Requisitos de Portabilidade
|     ID     | Descrição |
| ---------- | --------- |
| RNF/POR-01 | O aplicativo deverá ser utilizado em qualquer dispositivo móvel. |

### Requisitos de Usabilidade
|     ID     | Descrição |
| ---------- | --------- |
| RNF/USA-01 | O software deverá ter uma interface amigável, permitindo aos usuários uma rápida consulta. |
| RNF/USA-02 | O software receberá informações de formulários apenas em formato JSON. |

### Requisitos de Legais
|     ID     | Descrição |
| ---------- | --------- |
| RNF/LEG-01 | O software deverá seguir todas as normas e leis impostas pela LGPD. |

### Requisitos de Integração
|     ID     | Descrição |
| ---------- | --------- |
| RNF/INT-01 | O software deverá integrar com a aplicação em Web Service. |

### Requisitos de Implementação
|     ID     | Descrição |
| ---------- | --------- |
| RNF/IMP-01 | O aplicativo deverá ser codificado em React Native. |
| RNF/IMP-02 | A API será codificada em Java com Spring Boot. |

## Detalhamento de Fluxos
Nessa seção, mostraremos o detalhamento de cada Requisito Funcional apresentado nesse documento, com foco em exibir sua descrição, o(s) ator(es)
relacionados, sua prioridade, os requisitos não-funcionais atrelados, suas pré-condições e sua(s) entrada(s) para realização do requisito.

### [RF-01] Consultar paróquias próximas dado sua geolocalização (Usuário)
| Título | Explicação |
| ---------- | --------- |
| Descrição: | O sistema permite que o usuário consulte as paróquias próximas com base em sua localização geográfica, fornecendo informações sobre a distância e detalhes relevantes. |
| Ator: | Usuário |
| Prioridade: | Essencial |
| Requisitos Não-Funcionais Associados: | RF/LEG-01 (Segurança e Privacidade) |
| Pré-Condições: | Conexão com internet. |
| Entrada: | O usuário acessa a funcionalidade no aplicativo. O sistema obtém a localização atual do usuário. |
| Saída: | O sistema exibe uma lista das paróquias próximas, ordenadas por proximidade. Para cada paróquia, são exibidos detalhes como nome, endereço, horários de missas e informações relevantes.  |

### [RF-02] Consultar todas as paróquias (Usuário)
| Título | Explicação |
| ---------- | --------- |
| Descrição: | O sistema permite que o usuário consulte todas as paróquias disponíveis, fornecendo informações detalhadas sobre cada uma. |
| Ator: | Usuário |
| Prioridade: | Essencial |
| Requisitos Não-Funcionais Associados: | RF/LEG-01 (Segurança e Privacidade) |
| Pré-Condições: | Conexão com internet. |
| Entrada: | O usuário acessa a funcionalidade no aplicativo. |
| Saída: | O sistema exibe uma lista de todas as paróquias disponíveis. Para cada paróquia, são exibidos detalhes como nome, endereço, horários de missas e informações relevantes. |

### [RF-03] Consultar todas as informações de uma paróquia (Usuário)
| Título | Explicação |
| ---------- | --------- |
| Descrição: | O sistema permite que o usuário consulte todas as informações detalhadas de uma paróquia específica.  |
| Ator: | Usuário |
| Prioridade: | Essencial |
| Requisitos Não-Funcionais Associados: | RF/LEG-01 (Segurança e Privacidade) |
| Pré-Condições: | Conexão com internet. |
| Entrada: | O usuário seleciona uma paróquia específica na lista de paróquias disponíveis. |
| Saída: | O sistema exibe todas as informações detalhadas da paróquia selecionada, incluindo nome, endereço, horários de missas e outras informações relevantes. |