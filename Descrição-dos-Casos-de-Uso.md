### Módulo de Cadastro/Login
| Identificação | Descrição |
| -- | -- |
| UC-01: Identificar-se | Realiza a validação biométrica do usuário (para qualquer ação que necessite de identificação, como login, transação, etc.) |
| UC-02: Cadastrar-se | Realiza o cadastro do usuário no sistema. Includes: "UC-01 Identificar-se". Extends: "UC-03 Logar-se" |
| UC-03: Logar-se | Valida as credenciais do usuário e inicia sua sessão. |
| UC-04: Recuperar senha | Possibilita que o usuário recupere sua senha de acesso, após identificação. Includes: "UC-01 Identificar-se" |
| UC-05: Alterar senha | Permite ao usuário modificar sua senha atual para uma nova, aumentando a segurança do acesso ao sistema. Includes: "UC-03 Logar-se" |
| UC-06: Modificar informações de cadastro | Permite que o usuário altere seus dados cadastrais, como endereço, telefone, etc. Includes: "UC-03 Logar-se" |

### Módulo de Ordem de Compra
| Identificação | Descrição |
| -- | -- |
| UC-07: Simular ordem de compra | Permite ao usuário simular ordens de compra de ações, especificando parâmetros como quantidade ou preço desejado, a mercado ou a gatilho, etc., e visualizar o valor da transação. Essa "simulação" na verdade, diz respeito à uma visualização da operação antes de efetivá-la (próximo caso de uso).  |
| UC-08: Efetivar ordem de compra | Permite ao usuário enviar a ordem de compra que simulou, enviando por definitivo a ordem de compra para a bolsa. Extends: "UC-07 Simular ordem de compra" |
| UC-09: Cancelar ordem de compra | Oferece a funcionalidade para cancelar ordens de compra de ações antes que sejam executadas no mercado. |
| UC-10: Modificar ordem de compra | Permite a alteração de ordens de compra de ações que ainda não foram executadas, ajustando critérios como preço ou quantidade. |
| UC-11: Consultar status da ordem de compra | Facilita a consulta ao status atual das ordens de compra, permitindo ao usuário verificar se foram executadas, canceladas ou estão pendentes. |
| UC-12: Consultar histórico de ordens de compra | Oferece uma visão histórica das ordens de compra realizadas pelo usuário. |

### Módulo de Ordem de Venda
| Identificação | Descrição |
| -- | -- |
| UC-13: Simular ordem de venda | Permite ao usuário simular ordens de venda de ações, especificando parâmetros como quantidade ou preço desejado, a mercado ou a gatilho, etc., e visualizar o valor da transação. Essa "simulação" na verdade, diz respeito à uma visualização da operação antes de efetivá-la (próximo caso de uso). |
| UC-14: Efetivar ordem de compra | Permite ao usuário enviar a ordem de venda que simulou, enviando por definitivo a ordem de venda para a bolsa. Extends: "UC-13 Simular ordem de venda" |
| UC-15: Cancelar ordem de venda | Oferece a funcionalidade para cancelar ordens de venda de ações antes que sejam executadas no mercado. |
| UC-16: Modificar ordem de venda | Permite a alteração de ordens de venda de ações que ainda não foram executadas, ajustando critérios como preço ou quantidade. |
| UC-17: Consultar status da ordem de venda | Facilita a consulta ao status atual das ordens de venda, permitindo ao usuário verificar se foram executadas, canceladas ou estão pendentes. |
| UC-18: Consultar histórico de ordens de venda | Oferece uma visão histórica das ordens de venda realizadas pelo usuário. |

### Módulo de Carteira de Ações
| Identificação | Descrição |
| -- | -- |
| UC-19: Visualizar carteira de ações | Permite ao usuário visualizar as ações que compõem sua carteira. |
| UC-20: Agrupar ações na carteira | Oferece a funcionalidade de agrupar ações de acordo com critérios personalizados, como setor, empresa, valor de mercado, tipo, etc. Includes: "UC-19 Visualizar carteira de ações" |
| UC-21: Visualizar extrato de ações | Proporciona ao usuário uma visão detalhada das transações realizadas com ações, incluindo compras, vendas e dividendos recebidos. Includes: "UC-19 Visualizar carteira de ações" |
| UC-22: Visualizar sugestões de compra e venda de ações | Oferece ao usuário recomendações baseadas em análises de mercado, sugerindo oportunidades de compra ou venda de ações. Includes: "UC-19 Visualizar carteira de ações" |
| UC-23: Consultar gráfico intraday e histórico de ação específica | Permite ao usuário visualizar gráficos intraday e o histórico de preços de ações (valor atual, valor de abertura, valor de fechamento, valor de fechamento anterior, valor máximo, valor mínimo). Includes: "UC-19 Visualizar carteira de ações" |
| UC-24: Personalizar visualização das cotações | Proporciona a customização da forma como as cotações das ações são apresentadas, de acordo com as preferências do usuário. |
| UC-25: Configurar alertas de cotação | Permite ao usuário configurar alertas personalizados para notificá-lo quando uma ação atingir determinado valor. |

### Módulo de Introdução ao Usuário
| Identificação | Descrição |
| -- | -- |
| UC-26: Tour para iniciantes (novos usuários) | Oferece um tour guiado para novos usuários, apresentando as principais funcionalidades do sistema e como utilizá-las. |
