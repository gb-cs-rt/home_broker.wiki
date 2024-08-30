## Módulo de Cadastro/Login
| ID  | Descrição do Requisito Funcional |
| ------------- | ------------- |
| RF01 | O sistema deve realizar o cadastro do usuário |
| RF02 | O sistema deve realizar o login do usuário no sistema |
| RF03 | O sistema deve bloquear o acesso do usuário após muitas tentativas de acesso sem sucesso |
| RF04 | O sistema deve enviar um alerta por SMS ou e-mail quando o acesso for bloqueado por excesso de tentativas |
| RF05 | O sistema só deve liberar o cadastro após conferência da documentação do usuário |
| RF06 | O sistema deve permitir que o usuário recupere a senha por e-mail, após identificação |
| RF07 | O sistema deve permitir que o usuário altere a senha pela área de suporte |
| RF08 | O sistema deve permitir a modificação do cadastro |
| RF09 | O sistema deve exibir a data e horário do último login |

| ID  | Descrição do Requisito não Funcional |
| ------------- | ------------- |
| RNF01 | O sistema deve bloquear o acesso do usuário após muitas tentativas de acesso sem sucesso |
| RNF02 | O sistema deve enviar um alerta por SMS ou e-mail quando o acesso for bloqueado por excesso de tentativas |
| RNF03 | O sistema só deve liberar o cadastro após conferência da documentação do usuário |

## Módulo de Ordens de Compra
| ID  | Descrição do Requisito Funcional |
| ------------- | ------------- |
| RF10 | O sistema deve permitir o envio de ordens de compra |
| RF11 | O sistema deve permitir o cancelamento da ordem de compra |
| RF12 | O sistema deve permitir a modificação da ordem de compra |
| RF13 | O sistema deve permitir a consulta do status da ordem de compra |
| RF14 | O sistema deve permitir o envio de ordens de compra tanto por quantidade de ações, quanto por valor financeiro  |
| RF15 | O sistema deve permitir a consulta do histórico de ordens de compra |
| RF16 | O sistema deve permitir o envio de ordens de compra a valor da melhor oferta do mercado |
| RF17 | O sistema deve permitir filtrar a visualização de ordens de compra por ação selecionada |
| RF18 | O sistema deve permitir o envio de ordens de compra por valor de gatilho desejado (encomenda) |
| RF19 | O sistema deve distribuir automaticamente a quantidade de ações desejadas em lotes de ações e ações fracionárias<br><br> _ex: se o usuário deseja comprar 125 ações, o sistema deve comprar o maior quantidade possível em lote (lote de 100 ações, por exemplo) e comprar o restante em ações fracionárias (25 ações, nesse caso)_ |
| RF20 | O sistema deve emitir aviso caso cliente esteja negociando no mercado fracionário |

| ID  | Descrição do Requisito não Funcional |
| ------------- | ------------- |
| RNF04 | O sistema deve permitir filtrar a visualização de ordens de compra por ação selecionada (NAO SEI SE É) |
| RNF05 | O sistema deve emitir aviso caso cliente esteja negociando no mercado fracionário |

## Módulo de Ordens de Venda
| ID  | Descrição do Requisito Funcional |
| ------------- | ------------- |
| RF21 | O sistema deve permitir o envio de ordens de venda |
| RF22 | O sistema deve permitir o cancelamento da ordem de venda |
| RF23 | O sistema deve permitir a modificação da ordem de venda |
| RF24 | O sistema deve permitir a consulta do status da ordem de venda |
| RF25 | O sistema deve permitir o envio de ordens de venda tanto por quantidade de ações, quanto por valor financeiro |
| RF26 | O sistema deve permitir a consulta do histórico de ordens de venda |
| RF27 | O sistema deve permitir o envio de ordens de venda a valor da melhor oferta do mercado |
| RF28 | O sistema deve permitir filtrar a visualização de ordens de venda por ação selecionada |
| RF29 | O sistema deve permitir o envio de ordens de venda por valor desejado (gatilho) |
| RF30 | O sistema deve distribuir automaticamente a quantidade de ações a serem vendidas em lotes de ações e ações fracionárias<br><br> _ex: se o usuário deseja vender 125 ações, o sistema deve vender a maior quantidade possível em lote (lote de 100 ações, por exemplo) e vender o restante em ações fracionárias (25 ações, nesse caso)_ |

| ID  | Descrição do Requisito não Funcional |
| ------------- | ------------- |
| RNF06 | O sistema deve permitir filtrar a visualização de ordens de venda por ação selecionada (NAO SEI SE É) |

## Módulo de Carteira de Ações
| ID  | Descrição do Requisito Funcional |
| ------------- | ------------- |
| RF31 | O sistema deve permitir a visualização da carteira de ações |
| RF32 | O sistema deve permitir a criação de grupos e subgrupos de ações na carteira (setor, ordinária, preferencial, empresa, etc.)<br><br> _obs: unificação dos requisitos 28 e 29, pois interpretamos o requisito 29 como criação de "subgrupos" dentro dos grupos descritos pelo requisito 28_ |
| RF33 | O sistema deve permitir a visualização do extrato das ações em um determinado período |
| RF34 | O sistema deve permitir a visualização de maiores baixas e maiores altas entre as ações na carteira |
| RF35 | O sistema deve fornecer sugestões personalizadas de compra e venda de ações para o usuário |
| RF36 | O sistema deve apresentar um gráfico "intraday" e histórico da ação (valor atual, valor de abertura, valor de fechamento, valor de fechamento anterior, valor máximo, valor mínimo)<br><br> _obs: unificação dos requisitos 43 e 44 (lista original), pois o requisito 44 descreve os elementos que devem constar no requisito 43_ |
| RF37 | O sistema deve fornecer a cotação atual da carteira do usuário |
| RF38 | O sistema deve permitir a personalização da visualização das cotações (*a definir tipos de personalização) |
| RF39 | O sistema deve incluir um botão de "negócio rápido" para ações na carteira<br><br> _obs: esse requisito já incorpora o requisito 38 (lista original), pois o botão de negócio rápido será incluído em todas as ações, inclusive as ações que serão exibidas como maior alta e maior baixa. Portanto, o requisito 38 foi removido_ |
| RF40 | O sistema deve permitir a configuração de alertas de cotação por e-mail ou SMS |
| RF41 | O sistema deve permitir envio de ordens de compra e venda atavés da tela de carteira do cliente (comunicação com módulos de OC e OV) |

| ID  | Descrição do Requisito não Funcional |
| ------------- | ------------- |
| RNF07 | O sistema deve permitir a configuração de alertas de cotação por e-mail ou SMS |

## Módulo de Introdução ao Usuário
| ID  | Descrição do Requisito Funcional |
| ------------- | ------------- |
| RF42 | O sistema deve exibir a "guia do iniciante" para novos usuários, que exibe tutoriais e um tour pelas principais funcionalidades da aplicação |
| RF43 | O sistema deve realizar a simulação de opções de negócios (compra e venda) |




