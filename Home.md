# Bem-vindo ao wiki do Diocese Santos!
A solução da Diocese de Santos será composta por um aplicativo mobile que permitirá a visualização das paróquias e facilitará a localização das mais próximas dada a localização do usuário.

Além disso, os usuários poderão visualizar os horários das missas, que tem horários padrões para cada paróquia, e das procissão que ocorrerão futuramente,
juntamente com as datas de cada evento. No mais, nosso público-alvo são os idosos que precisam de informações mais rápidas, organizadas e de fácil acesso para conseguir adequar a sua agenda para ir em alguma paróquia ou buscar informações.

A missão desse produto é fornecer aos usuários um meio fácil de encontrar igrejas próximas com base em sua localização geográfica. O aplicativo teria como finalidade principal facilitar a busca por paróquias, fornecendo informações detalhadas sobre elas.

### Benefícios do produto
| Número de Ordem | Benefícios | Valor para o usuário |
| :---: | :---: | :---: |
| 1  | Facilidade para encontrar paróquias próximas | Essencial |
| 2  | Reunir as informações em um lugar de fácil acesso | Essencial |

# Link Importantes
- ORG do projeto: [Diocese Santos - ORG](https://github.com/diocese-santos-org)
- Front-End do projeto: [Diocese Santos - Front-End](https://github.com/diocese-santos-org/diocese-santos-front)
- Back-End do projeto: [Diocese Santos - Back-End](https://github.com/diocese-santos-org/diocese-santos-backend)

## Integrantes
> - Carlos Eduardo Lorenzetti Júnior
> - Elián Roventini de Andrade - [Linkedin - Elián Andrade](https://www.linkedin.com/in/elianroventini/)
> - Gabriel Souza Recouso - [Linkedin - Gabriel Recouso](https://www.linkedin.com/in/gabrielrecouso/)
> - Gustavo Lino Barbosa - [Linkedin - Gustavo Barbosa](https://www.linkedin.com/in/gustavobarb/)
> - Lara Iasmine Pedroso Fabiano - [Linkedin - Lara Iasmine](https://www.linkedin.com/in/lara-iasmine-fabiano/)
> - Leonardo Ribeiro Blume - [Linkedin - Leonardo Blume](https://www.linkedin.com/in/leonardo-blume-5484311b5/)
> - Matheus La Scala Candido da Costa - [Linkedin - Matheus La Scala](https://www.linkedin.com/in/matheus-la-scala-1a1b091b0/)
> - Tiago Samuel Sousa dos Santos - [Linkedin - Tiago Samuel](https://www.linkedin.com/in/tiagosts99)

## Tecnologias utilizadas
Nessa seção, apresentaremos as tecnologias utilizadas na criação do sistema e os frameworks utilizados.

Para realização do Mobile da aplicação, utilizaremos o React Native é construído com base no React, uma biblioteca JavaScript, pois queremos disponibilizar para o máximo de usuários possíveis em Android e iOS.

Em relação ao Back-End da aplicação, utilizaremos a linguagem de programação Java, juntamente com seu framework Springboot, devido ao fato de ter maiores recursos no mercado e a melhor escolha para realização dessa aplicação.

No mais, para armazenamento de dados, utilizaremos o banco de dados MySQL, e para manipulação de dados, utilizaremos o framework Spring Data. Pois estamos em busca de armazenar as informações da API oferecida pelo site, criando nossa própria API para o aplicativo consumir nossa API e futuramente o site. Além disso, o foco é criar nosso próprio banco de dados, juntando as informações necessárias dentro do mesmo.

Além disso, utilizamos Docker para simular um banco de dados.

### Integração de Terceiros
Para realização de integração de terceiros, utilizaremos a API de localização que o Google oferece, para realizarmos a geolocalização do usuário em relação às paróquias e utilizaremos a API oferecida pelo site para consumir e adicionar as informações que precisamos dentro do nosso banco de dados, para assim, criarmos nossa própria API.

No mais, utilizaremos sistema de token para garantir a segurança e privacidade das informações.

# Como clonar o projeto e configurar um ambiente de desenvolvimento?

## Back-End

### Pré requisitos
- [Java 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
- Maven (vem junto ao projeto)
- [Docker](https://www.docker.com/products/docker-desktop/)
- [Intellij IDEA (facilita para rodar)](https://www.jetbrains.com/idea/download/?section=windows)
- [Git](https://git-scm.com/downloads)

### Execução local subindo o banco

1. Já com git instalado, clone este repositório para o seu ambiente de desenvolvimento.

```bash
git clone https://github.com/diocese-santos-org/diocese-santos-backend.git
```

2. Abra seu docker

3. Navegue até o diretório clonado:

```bash
cd nome_do_diretório 
```

4. Execute o script .sh:

```bash
   sh script-banco.sh
```

5. Levantar a aplicação
```bash
./mvnw spring-boot:run
```

### Uso

O backend estará acessível em: `http://localhost:8080 = {urlLocal}`. 

Caso queira mudar a porta, modificar a server.port=8080 para a porta deseada


#### Token
Token para acessar esta disponível para ser gerado na url:`{urlLocal}/token`

#### Documentação: 
Acesse `{urlLocal}/swagger-ui.html` para ver todos os endpoints da aplicação e lembre-se de utilizar a autenticação Bearer

#### Collection
A [collection]( ./collection) do insomnia foi exportada para esta pasta.


As urls estão com Enviroments, para adcionar basta colar esse json: 

```bash
{
	"url": "http://localhost:",
	"porta": "8080"
}
```

## Front-End

### Pré-requisitos

Certifique-se de ter os seguintes itens abaixos estão instalados em sua máquina:

- [Node.js](https://nodejs.org/)
- [Git](https://git-scm.com/downloads)

### Instalação

1. Primeiro, instale o [Git](https://git-scm.com/downloads) e o [Node.js](https://nodejs.org/en/download/) em seu computador.


2. Clone este repositório.
   ```bash
   git clone https://github.com/diocese-santos-org/diocese-santos-front.git
    ```

3. Navegue até o diretório do projeto e instale as dependências com o comando:
    ```bash
    npm install
    ```

4. Crie um arquivo **.env.local** usando como exemplo o [.env.example](./.env.example) com as informações especificadas nele.


5. Usar o backend, existem 2 (duas) opções:
    #### 1 - Baixar o NGROK extrair e rodar o app gerado.
	>Com o terminal do aplicativo rodando, digitar o comando: 
	> ```
 	> ngrok.exe http 8080
 	> ```
   	> Após isso, copiar o ip gerado, exemplo:  https://ebfd-2804-431-cfe9-48ed-3d45-c9d5-9851-4cec.ngrok.io
   	> 	
	> e colar na variável do arquivo .env.local: EXPO_PUBLIC_API_URL
	> Com a token gerada na url:`{urlLocal}/token` cole na variável do arquivo .env.local: EXPO_PUBLIC_API_TOKEN
   
    #### 2 - Utilizar localhost.run
	>Com o terminal do aplicativo rodando, abra outro terminal e digite o comando: 
	> ```
 	> ssh -R 80:localhost:8080 nokey@localhost.run
 	> ```
   	> Após isso, copiar o ip gerado, exemplo: https://ea28d87c2470dd.lhr.life
   	> 	
	> e colar na variável do arquivo .env.local: EXPO_PUBLIC_API_URL 
	> Com a token gerada na url:`{urlLocal}/token` cole na variável do arquivo .env.local: EXPO_PUBLIC_API_TOKEN

Nota: a diferença entre as opções seria que o NGROK dura cerca de 2 horas o servidor. Já o localhost.run, por ser algo online, dura cerca de 30 minutos.



### Uso

1. Inicie o servidor de desenvolvimento do Expo com o comando: 
    ```
    npx expo start
    ```
2. Faça download na Play Store ou App Store em seu celular do aplicativo **Expo GO**.

3. Escanear o QR Code que aparecer usando um celular que tenha o **Expo GO** instalado.

4. Aguarde ser buildado por completo o aplicativo.

5. Caso necessário, com o terminal aberto, utilize o comando para recarregar o aplicativo clicando na tecla:
   ```
   r
   ```

    E para visualizar as requisições, abrir: http://localhost:4040
6. Agora você pode utilizar a Diocese Santos!
