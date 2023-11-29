# Plano de Testes

```
O plano de teste é um documento com uma abordagem sistemática para o teste de sistemas como hardware ou software.
Ele geralmente consiste numa modelagem detalhada do fluxo de trabalho durante o processo
```

## Tela principal

### Validar botão de Mapa com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja logado no app; 2. Quando clico no botão "Mapa" |
| Resultado Esperado: | Então valido que sou levado para a tela de Mapa com sucesso |

### Validar botão de Paróquias com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja logado no app; 2. Quando clico no botão "Paróquias" |
| Resultado Esperado: | Então valido que sou levado para a tela de Paróquias com sucesso |

### Validar botão de Eventos com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja logado no app; 2. Quando clico no botão "Eventos" |
| Resultado Esperado: | Então valido que sou levado para a tela de Eventos com sucesso |

### Validar botão de Avisos com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja logado no app; 2. Quando clico no botão "Avisos" |
| Resultado Esperado: | Então valido que sou levado para a tela de Avisos com sucesso |


## Geral

### Validar botão Mapa na toolbar com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Paróquias; 2. Quando clico no botão "Mapa" na toolbar |
| Resultado Esperado: | Então valido que sou levado para a tela de Mapa com sucesso |

### Validar botão Paróquias na toolbar com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Mapa; 2. Quando clico no botão "Paróquias" na toolbar |
| Resultado Esperado: | Então valido que sou levado para a tela de Paróquias com sucesso |

### Validar botão Eventos na toolbar com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Avisos; 2. Quando clico no botão "Eventos" na toolbar |
| Resultado Esperado: | Então valido que sou levado para a tela de Eventos com sucesso |

### Validar botão Avisos na toolbar com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Eventos; 2. Quando clico no botão "Avisos" na toolbar |
| Resultado Esperado: | Então valido que sou levado para a tela de Avisos com sucesso |


## Mapa

### Validar que as paróquias aparecem no mapa com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Mapa; 2. Quando visualizo a tela |
| Resultado Esperado: | Então valido que as paróquias são apresentadas no mapa |

### Validar nome da paróquia aparece ao clicar com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Mapa; 2. Quando clico em uma paróquia específica no mapa |
| Resultado Esperado: | Então valido que o nome da paróquia é exibida acima da paróquia específica |

### Validar scroll de paróquias com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Mapa; 2. Quando realizo o scroll das paróquias apresentadas abaixo |
| Resultado Esperado: | Então valido que ocorre o scroll entre as paróquias |

### Validar ao clicar na paróquia desejada o zoom com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Mapa; 2. Quando clico em uma paróquia na lista de paróquias |
| Resultado Esperado: | Então valido que ocorre um zoom no mapa e é centralizado na tela da paróquia específica |

### Validar ao clicar na paróquia desejada o botão ver rotas aparece com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Mapa; 2. Quando clico em uma paróquia na lista de paróquias |
| Resultado Esperado: | Então valido que é apresentado o botão "Ver Rotas" da paróquia específica |

### Validar ao clicar na paróquia desejada o botão ver rotas envia para o app de mapa do usuário com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Mapa; 2. E clico em uma paróquia na lista de paróquias; 3. Quando clico em "Ver Rotas" da paróquia específica |
| Resultado Esperado: | Então valido que sou levado para o app de mapas já com a rota para a paróquia da minha localização atual |

### Validar a visualização do mapa com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Mapa; 2. Quando realizo a navegação pelo mapa através de touch |
| Resultado Esperado: | Então valido a navegação do mapa através de touch com sucesso |


## Paróquias

### Validar que paróquia está sendo apresentada com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja no menu geral; 2. Quando clico no menu Paróquias |
| Resultado Esperado: | Então valido as informações em relação à Paróquias |

### Validar que ao clicar na paróquia exibirá as informações com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja no menu geral; 2. Quando clico no menu Paróquias |
| Resultado Esperado: | Então valido as informações em relação à Paróquias |

### Validar botão de facebook com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela de uma Paróquia selecionada; 2. Quando a paróquia em questão possuir um Facebook |
| Resultado Esperado: | Então valido o botão de facebook, para que me direcione até a página da paróquia no App Facebook. |


## Eventos

### Validar que as informações do evento específico estão sendo apresentadas com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja no menu geral; 2. Quando clico no menu Eventos |
| Resultado Esperado: | Então valido as informações em relação à Eventos |

### Validar ordenação de data e hora de postagem do evento com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Eventos; 2. Quando possuir mais de 1 evento |
| Resultado Esperado: | Então valido as datas e horas em ordem decrescente |


## Avisos

### Validar que as informações do aviso específico estão sendo apresentadas com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja no menu geral; 2. Quando clico no menu Avisos|
| Resultado Esperado: | Então valido as informações em relação à Avisos |

### Validar ordenação do mais recente (por id) de postagem do aviso com sucesso
| Título | Explicação |
| ----- | ----- |
| Pré requisito: | Ter acesso ao app |
| Passo-a-passo: | 1. Dado que eu esteja na tela Avisos; 2. Quando possuir mais de 1 aviso |
| Resultado Esperado: | Então valido a ordenação dos eventos por id |


## Testes em iOS

### Tela Principal
| Teste: | Validar botão de Mapa com sucesso |
| ----- | ----- |
| Status: | Validado com sucesso! |
| Evidência: | [Tela Principal - Mapa](https://github.com/diocese-santos-org/diocese-santos-wiki/blob/main/testes/ios/01_tela_principal/tela_principal_mapa.mp4) |

| Teste: | Validar botão de Paróquias com sucesso |
| ----- | ----- |
| Status: | Validado com sucesso! |
| Evidência: | [Tela Principal - Paróquias](https://github.com/diocese-santos-org/diocese-santos-wiki/blob/main/testes/ios/01_tela_principal/tela_principal_paroquias.mp4) |

| Teste: | Validar botão de Eventos com sucesso |
| ----- | ----- |
| Status: | Validado com sucesso! |
| Evidência: | [Tela Principal - Eventos](https://github.com/diocese-santos-org/diocese-santos-wiki/blob/main/testes/ios/01_tela_principal/tela_principal_eventos.mp4) |

| Teste: | Validar botão de Avisos com sucesso |
| ----- | ----- |
| Status: | Validado com sucesso! |
| Evidência: | [Tela Principal - Avisos](https://github.com/diocese-santos-org/diocese-santos-wiki/blob/main/testes/ios/01_tela_principal/tela_principal_avisos.mp4) |


### Geral