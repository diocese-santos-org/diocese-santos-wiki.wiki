# Modelo Banco de Dados
Nessa seção, mostraremos o modelo de banco de dados definido e estruturado do sistema, apresentando seus devidos relacionamentos com as tabelas.

![Modelagem Banco de Dados Diocese](https://github.com/diocese-santos-org/diocese-santos-wiki/blob/main/img/modelagem_bd.png)

## Requisitos de Armazenamento e Acesso a Dados
Segue abaixo os requisitos de armazenamento e acesso aos dados do aplicativo:

### Armazenamento de Dados
Com um banco de dados relacional para armazenar informações estruturadas, será criado uma entidade baseando-se no modelo de dados. Além disso, será definido chaves primárias e chaves estrangeiras para manter a integridade dos dados e facilitar consultas.

### Acesso a Dados
Será utilizado uma camada de acesso a dados (Data Access Layer) para interagir com o banco de dados. Juntamente com a API, irá permita consultar e atualizar as informações das paróquias, eventos religiosos e procissões.

No mais, implementaremos mecanismos de autenticação e autorização para garantir que apenas usuários autorizados acessem os dados. Com um mecanismo para consumir periodicamente a API de informações de paróquias e atualizar o banco de dados com os dados mais recentes.

Implementando caching para otimizar o desempenho e reduzir a carga na API externa.

### Segurança e Privacidade
Garantimos a segurança dos dados armazenados e transmitidos, cumprindo os regulamentos de privacidade e informações sensíveis baseando-se na LGPD.