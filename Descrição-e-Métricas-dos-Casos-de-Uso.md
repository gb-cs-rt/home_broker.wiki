### Descrição das Métricas

| Peso | Descrição das métricas orientadas à função                                                                                                                                                                |
|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1    | Lida somente com elementos visuais e camada da interface do usuário (UI). Inclui personalizações básicas que não são cruciais para o funcionamento do sistema.         |
| 2    | Faz requisições de leitura para a API B3 (como obter carteira de ações do usuário, sugestões de investimentos, gráficos e histórico das ações). Realiza apenas leitura no banco de dados do usuário e integrações com a API B3 na interface. |
| 3    | Realiza requisições de escrita/efetivação na API B3 e lida com autenticação de dados biométricos utilizando API de reconhecimento facial. Inclui operações de escrita no banco de dados do usuário (como cadastro, alteração de senha e saldo), além de lidar com transações financeiras. |

| Peso | Descrição das métricas orientadas à quantidade de atores                                                                                         |
|------|----------------------------------------------------------------------------------------------------|
| 1    | Somente um ator envolvido no caso de uso (ex.: o próprio usuário realizando ações individuais).   |
| 2    | Dois ou mais atores envolvidos no caso de uso (ex.: usuário e API B3, ou usuário e API de Reconhecimento Facial).|


### Módulo de Cadastro/Login
| Identificação                       | Descrição                                                                                       | Peso | Complexidade | Fator Calculado |
|-------------------------------------|-------------------------------------------------------------------------------------------------|------|--------------|-----------------|
| UC-01: Identificar-se               | Realiza a validação biométrica do usuário.                                                      | 4    | 8            | 32              |
| UC-02: Cadastrar-se                 | Realiza o cadastro do usuário no sistema. Inclui UC-01. Extende UC-03.                         | 4    | 7            | 28              |
| UC-03: Logar-se                     | Valida as credenciais do usuário e inicia sua sessão.                                           | 5    | 6            | 30              |
| UC-04: Recuperar senha              | Possibilita que o usuário recupere sua senha após identificação. Inclui UC-01.                 | 3    | 6            | 18              |
| UC-05: Alterar senha                | Permite ao usuário modificar sua senha. Inclui UC-03.                                          | 3    | 4            | 12              |
| UC-06: Modificar informações de cadastro | Permite que o usuário altere dados cadastrais. Inclui UC-03.                                 | 2    | 5            | 10              |

### Módulo de Ordem de Compra
| Identificação                       | Descrição                                                                                       | Peso | Complexidade | Fator Calculado |
|-------------------------------------|-------------------------------------------------------------------------------------------------|------|--------------|-----------------|
| UC-07: Simular ordem de compra      | Permite ao usuário simular ordens de compra de ações e visualizar o valor da transação.         | 4    | 6            | 24              |
| UC-08: Efetivar ordem de compra     | Permite ao usuário enviar a ordem de compra simulada para a bolsa. Extende UC-07.               | 5    | 8            | 40              |
| UC-09: Cancelar ordem de compra     | Oferece funcionalidade para cancelar ordens de compra antes da execução.                        | 4    | 5            | 20              |
| UC-10: Modificar ordem de compra    | Permite alteração de ordens de compra que ainda não foram executadas.                           | 3    | 5            | 15              |
| UC-11: Consultar status da ordem de compra | Facilita a consulta ao status das ordens de compra.                                   | 3    | 4            | 12              |
| UC-12: Consultar histórico de ordens de compra | Oferece visão histórica das ordens de compra do usuário.                              | 3    | 4            | 12              |

### Módulo de Ordem de Venda
| Identificação                       | Descrição                                                                                       | Peso | Complexidade | Fator Calculado |
|-------------------------------------|-------------------------------------------------------------------------------------------------|------|--------------|-----------------|
| UC-13: Simular ordem de venda       | Permite ao usuário simular ordens de venda de ações e visualizar o valor da transação.          | 4    | 6            | 24              |
| UC-14: Efetivar ordem de venda      | Permite ao usuário enviar a ordem de venda simulada para a bolsa. Extende UC-13.               | 5    | 8            | 40              |
| UC-15: Cancelar ordem de venda      | Oferece funcionalidade para cancelar ordens de venda antes da execução.                         | 4    | 5            | 20              |
| UC-16: Modificar ordem de venda     | Permite alteração de ordens de venda que ainda não foram executadas.                            | 3    | 5            | 15              |
| UC-17: Consultar status da ordem de venda | Facilita a consulta ao status das ordens de venda.                                       | 3    | 4            | 12              |
| UC-18: Consultar histórico de ordens de venda | Oferece visão histórica das ordens de venda do usuário.                              | 3    | 4            | 12              |

### Módulo de Carteira de Ações
| Identificação                       | Descrição                                                                                       | Peso | Complexidade | Fator Calculado |
|-------------------------------------|-------------------------------------------------------------------------------------------------|------|--------------|-----------------|
| UC-19: Visualizar carteira de ações | Permite ao usuário visualizar as ações que compõem sua carteira.                                | 5    | 5            | 25              |
| UC-20: Agrupar ações na carteira    | Oferece a funcionalidade de agrupar ações por critérios personalizados. Inclui UC-19.           | 3    | 5            | 15              |
| UC-21: Visualizar extrato de ações  | Proporciona visão detalhada das transações realizadas. Inclui UC-19.                            | 4    | 6            | 24              |
| UC-22: Visualizar sugestões de compra e venda de ações | Oferece recomendações baseadas em análises de mercado. Includes UC-19.  | 3    | 7            | 21              |
| UC-23: Consultar gráfico intraday e histórico de ação específica | Permite visualizar gráficos e históricos de preços. Includes UC-19. | 4    | 6            | 24              |
| UC-24: Personalizar visualização das cotações | Proporciona customização da forma de apresentação das cotações.                    | 2    | 4            | 8               |
| UC-25: Configurar alertas de cotação | Permite configurar alertas para notificação em caso de variação de valor.                      | 3    | 5            | 15              |

### Módulo de Introdução ao Usuário
| Identificação                       | Descrição                                                                                       | Peso | Complexidade | Fator Calculado |
|-------------------------------------|-------------------------------------------------------------------------------------------------|------|--------------|-----------------|
| UC-26: Tour para iniciantes         | Oferece um tour guiado para novos usuários sobre as funcionalidades do sistema.                 | 2    | 3            | 6               |
