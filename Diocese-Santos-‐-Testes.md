# Plano de Testes

Tela principal
	- Validar botão de Mapa com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja logado no app
			- Quando clico no botão "Mapa"
		* Resultado Esperado:
			- Então valido que sou levado para a tela de Mapa com sucesso

	- Validar botão de Paróquias com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja logado no app
			- Quando clico no botão "Paróquias"
		* Resultado Esperado:
			- Então valido que sou levado para a tela de Paróquias com sucesso

	- Validar botão de Eventos com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja logado no app
			- Quando clico no botão "Eventos"
		* Resultado Esperado:
			- Então valido que sou levado para a tela de Eventos com sucesso

	- Validar botão de Avisos com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja logado no app
			- Quando clico no botão "Avisos"
		* Resultado Esperado:
			- Então valido que sou levado para a tela de Avisos com sucesso

Geral
	- Validar botão Mapa na toolbar com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Paróquias
			- Quando clico no botão "Mapa" na toolbar
		* Resultado Esperado:
			- Então valido que sou levado para a tela de Mapa com sucesso

	- Validar botão Paróquias na toolbar com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Mapa
			- Quando clico no botão "Paróquias" na toolbar
		* Resultado Esperado:
			- Então valido que sou levado para a tela de Paróquias com sucesso

	- Validar botão Eventos na toolbar com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Avisos
			- Quando clico no botão "Eventos" na toolbar
		* Resultado Esperado:
			- Então valido que sou levado para a tela de Eventos com sucesso

	- Validar botão Avisos na toolbar com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Eventos
			- Quando clico no botão "Avisos" na toolbar
		* Resultado Esperado:
			- Então valido que sou levado para a tela de Avisos com sucesso

Mapa
	- Validar que as paróquias aparecem no mapa com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Mapa
			- Quando visualizo a tela
		* Resultado Esperado:
			- Então valido que as paróquias são apresentadas no mapa

	- Validar nome da paróquia aparece ao clicar com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Mapa
			- Quando clico em uma paróquia específica no mapa
		* Resultado Esperado:
			- Então valido que o nome da paróquia é exibida acima da paróquia específica

	- Validar scroll de paróquias com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Mapa
			- Quando realizo o scroll das paróquias apresentadas abaixo
		* Resultado Esperado:
			- Então valido que ocorre o scroll entre as paróquias

	- Validar ao clicar na paróquia desejada o zoom com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Mapa
			- Quando clico em uma paróquia na lista de paróquias
		* Resultado Esperado:
			- Então valido que ocorre um zoom no mapa e é centralizado na tela da paróquia específica

	- Validar ao clicar na paróquia desejada o botão ver rotas aparece com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Mapa
			- Quando clico em uma paróquia na lista de paróquias
		* Resultado Esperado:
			- Então valido que é apresentado o botão "Ver Rotas" da paróquia específica

	- Validar ao clicar na paróquia desejada o botão ver rotas envia para o app de mapa do usuário com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Mapa
			- E clico em uma paróquia na lista de paróquias
			- Quando clico em "Ver Rotas" da paróquia específica
		* Resultado Esperado:
			- Então valido que sou levado para o app de mapas já com a rota para a paróquia da minha localização atual

	- Validar a visualização do mapa com sucesso
		* Pré requisito:
			- Ter acesso ao app
		* Passo-a-passo:
			- Dado que eu esteja na tela Mapa
			- Quando realizo a navegação pelo mapa através de touch
		* Resultado Esperado:
			- Então valido a navegação do mapa através de touch com sucesso