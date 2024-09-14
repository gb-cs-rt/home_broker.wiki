### UC-01 Identificar-se
| Identificação  | UC-01 Identificar-se |
| -------------- | -------------------- |
| Função         | Realizar a validação biométrica do usuário |
| Atores         | Usuário, Azure |
| Pré-condição   | O usuário já deve estar cadastrado no sistema |
| Pós-condição   | O sistema confirma a identidade do usuário e permite o acesso ao sistema |
| Fluxo Principal| 1. O usuário solicita a identifica para a API de reconhecimento facial (Azure)<br>4. A API (Azure) verifica os dados biométricos em comparação aos dados cadastrados.<br>5. A API autoriza o acesso se a biometria for validada.<br>6. O sistema autoriza a ação solicitada pelo usuário. |
| Fluxo Alternativo | 2a. Se os dados biométricos estiverem ilegíveis, o sistema solicita que o usuário repita o processo. |
| Fluxo de Exceção | 3a. Se a biometria não for validada, o sistema nega o acesso e solicita ao usuário que tente novamente. |

### UC-02 Cadastrar-se
| Identificação  | UC-02 Cadastrar-se |
| -------------- | ------------------ |
| Função         | Realizar o cadastro do usuário no sistema |
| Atores         | Usuário, Azure |
| Pré-condição   | Não se aplica |
| Pós-condição   | O sistema cria um novo usuário e envia uma notificação para confirmação do cadastro |
| Fluxo Principal| 1. O usuário acessa a tela de cadastro.<br>2. O usuário preenche os dados requeridos (nome, e-mail, senha, etc.).<br>3. O sistema valida os dados inseridos.<br>4. O sistema solicita o envio da documentação para conferência.<br>5. O sistema cadastra a face reconhecida no documento na API de reconhecimento facial (Azure)<br>6. Após a validação da documentação, o sistema finaliza o cadastro e envia uma notificação de confirmação ao usuário. |
| Fluxo Alternativo | 3a. Se os dados inseridos forem inválidos ou incompletos, o sistema solicita a correção antes de prosseguir. |
| Fluxo de Exceção | 4a. Se a documentação não for aprovada, o sistema rejeita o cadastro e informa ao usuário. |

### UC-03 Logar-se
| Identificação  | UC-03 Logar-se |
| -------------- | -------------- |
| Função         | Validar as credenciais do usuário e iniciar sua sessão |
| Atores         | Usuário |
| Pré-condição   | O usuário já deve estar cadastrado no sistema |
| Pós-condição   | O sistema inicia a sessão do usuário e registra a data e horário do login |
| Fluxo Principal| 1. O usuário acessa a tela de login.<br>2. O usuário insere as credenciais (e-mail e senha).<br>3. O sistema valida as credenciais.<br>4. O sistema inicia a sessão do usuário e redireciona para a página inicial. |
| Fluxo Alternativo | 3a. Se as credenciais estiverem incorretas, o sistema solicita nova tentativa.<br>3b. Se o usuário exceder o número de tentativas, o sistema bloqueia o acesso e envia um alerta por SMS ou e-mail. |
| Fluxo de Exceção | 3b. Se o acesso for bloqueado, o sistema exige a recuperação de senha para liberar o acesso novamente. |

### UC-04 Recuperar senha
| Identificação  | UC-04 Recuperar senha |
| -------------- | --------------------- |
| Função         | Possibilitar que o usuário recupere sua senha de acesso, após identificação |
| Atores         | Usuário |
| Pré-condição   | O usuário já deve estar cadastrado no sistema |
| Pós-condição   | O sistema envia um e-mail com as instruções para recuperação da senha |
| Fluxo Principal| 1. O usuário acessa a opção de recuperação de senha.<br>2. O usuário insere o e-mail cadastrado.<br>3. O sistema verifica o e-mail informado.<br>4. O sistema envia um e-mail com as instruções para recuperação de senha. |
| Fluxo Alternativo | 2a. Se o e-mail informado não for encontrado no sistema, o sistema exibe uma mensagem de erro e solicita nova tentativa. |
| Fluxo de Exceção | Não se aplica |

### UC-05 Alterar senha
| Identificação  | UC-05 Alterar senha |
| -------------- | ------------------- |
| Função         | Permitir ao usuário modificar sua senha atual para uma nova |
| Atores         | Usuário |
| Pré-condição   | O usuário deve estar logado no sistema |
| Pós-condição   | O sistema atualiza a senha do usuário e registra a data da alteração |
| Fluxo Principal| 1. O usuário acessa a área de suporte e a opção de alteração de senha.<br>2. O usuário insere a senha atual e a nova senha.<br>3. O sistema verifica a validade da senha atual.<br>4. O sistema atualiza a senha no banco de dados. |
| Fluxo Alternativo | 3a. Se a senha atual estiver incorreta, o sistema solicita nova tentativa ou recuperação de senha. |
| Fluxo de Exceção | 4a. Se ocorrer um erro ao atualizar a senha, o sistema exibe uma mensagem de erro e solicita nova tentativa. |

### UC-06 Modificar informações de cadastro
| Identificação  | UC-06 Modificar informações de cadastro |
| -------------- | -------------------------------------- |
| Função         | Permitir que o usuário altere seus dados cadastrais, como endereço, telefone, etc. |
| Atores         | Usuário |
| Pré-condição   | O usuário deve estar logado no sistema |
| Pós-condição   | O sistema atualiza as informações de cadastro e as salva no banco de dados |
| Fluxo Principal| 1. O usuário acessa a área de suporte e a opção de modificação de cadastro.<br>2. O usuário insere as novas informações cadastrais.<br>3. O sistema valida os dados inseridos.<br>4. O sistema salva as novas informações no banco de dados. |
| Fluxo Alternativo | 3a. Se os dados inseridos forem inválidos, o sistema solicita a correção antes de prosseguir. |
| Fluxo de Exceção | 4a. Se ocorrer um erro ao salvar as novas informações, o sistema exibe uma mensagem de erro e solicita nova tentativa. |

### UC-07 Simular ordem de compra
| Identificação | UC-07 Simular ordem de compra |
|--|--|
| Função | Permitir ao usuário simular ordens de compra de ações, especificando parâmetros como quantidade, preço desejado, a mercado ou a gatilho, etc., e visualizar o valor da transação. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema e na tela de compra ou da carteira|
| Pós-condição | A simulação é realizada e exibida ao usuário. |
| Fluxo Principal | 1. O usuário informa os parâmetros da simulação (quantidade de ações, preço, tipo de ordem, etc.). <br> 2. O sistema envia os dados para a API B3 para simulação. <br> 3. A API B3 retorna o resultado da simulação. <br> 4. O sistema exibe o valor estimado da transação e outros detalhes ao usuário. |
| Fluxo Alternativo | Se o usuário estiver na tela de carteira o cálculo é feita automaticamente com o número total de ações. <br> 2a. Se a API B3 não estiver disponível: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando a indisponibilidade temporária da simulação. |
| Fluxo de Exceção | 2a. Se o usuário informar dados inválidos: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem de erro, indicando os campos que precisam ser corrigidos. |

### UC-08 Efetivar ordem de compra
| Identificação | UC-08 Efetivar ordem de compra |
|--|--|
| Função | Permitir ao usuário enviar a ordem de compra que simulou, enviando por definitivo a ordem de compra para a bolsa. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema e ter simulado uma ordem de compra. |
| Pós-condição | A ordem de compra é enviada para execução na bolsa de valores. |
| Fluxo Principal | 1. O usuário confirma a ordem de compra simulada. <br> 2. O sistema envia a ordem para a API B3. <br> 3. A API B3 confirma o recebimento e a execução da ordem. <br> 4. O sistema exibe a confirmação da efetivação da ordem ao usuário. |
| Fluxo Alternativo | 2a. Se a API B3 retornar um aviso sobre o mercado fracionário: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe um aviso ao usuário, permitindo que ele confirme ou cancele a ordem. |
| Fluxo de Exceção | 3a. Se a API B3 não puder executar a ordem: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem de erro com os detalhes do problema. |

### UC-09 Cancelar ordem de compra
| Identificação | UC-09 Cancelar ordem de compra |
|--|--|
| Função | Oferecer a funcionalidade para cancelar ordens de compra de ações antes que sejam executadas no mercado. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema e a ordem de compra deve estar pendente. |
| Pós-condição | A ordem de compra é cancelada e não será executada na bolsa de valores. |
| Fluxo Principal | 1. O usuário acessa a lista de ordens de compra pendentes. <br> 2. O usuário seleciona a ordem que deseja cancelar. <br> 3. O sistema envia a solicitação de cancelamento para a API B3. <br> 4. A API B3 confirma o cancelamento da ordem. <br> 5. O sistema exibe a confirmação do cancelamento ao usuário. |
| Fluxo Alternativo | 3a. Se a API B3 não estiver disponível: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando a indisponibilidade temporária do cancelamento. |
| Fluxo de Exceção | 2a. Se a ordem já tiver sido executada: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema informa ao usuário que a ordem não pode ser cancelada. |

### UC-10 Modificar ordem de compra
| Identificação | UC-10 Modificar ordem de compra |
|--|--|
| Função | Permitir a alteração de ordens de compra de ações que ainda não foram executadas, ajustando critérios como preço ou quantidade. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema e a ordem de compra deve estar pendente. |
| Pós-condição | A ordem de compra é modificada conforme solicitado pelo usuário. |
| Fluxo Principal | 1. O usuário acessa a lista de ordens de compra pendentes. <br> 2. O usuário seleciona a ordem que deseja modificar. <br> 3. O usuário altera os critérios da ordem (preço, quantidade, etc.). <br> 4. O sistema envia a solicitação de modificação para a API B3. <br> 5. A API B3 confirma a modificação da ordem. <br> 6. O sistema exibe a confirmação da modificação ao usuário. |
| Fluxo Alternativo | 3a. Se o usuário alterar a ordem para um mercado fracionário: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe um aviso ao usuário sobre a alteração. |
| Fluxo de Exceção | 5a. Se a API B3 não puder modificar a ordem: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem de erro com os detalhes do problema. |

### UC-11 Consultar status da ordem de compra
| Identificação | UC-11 Consultar status da ordem de compra |
|--|--|
| Função | Facilitar a consulta ao status atual das ordens de compra, permitindo ao usuário verificar se foram executadas, canceladas ou estão pendentes. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | O status da ordem de compra é exibido ao usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de consulta de status das ordens de compra. <br> 2. O sistema envia uma solicitação de status para a API B3. <br> 3. A API B3 retorna o status da ordem de compra. <br> 4. O sistema exibe o status ao usuário (executada, cancelada, pendente, etc.). |
| Fluxo Alternativo | 3a. Se a API B3 não estiver disponível: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando a indisponibilidade temporária da consulta. |
| Fluxo de Exceção | Não se aplica. |

### UC-12 Consultar histórico de ordens de compra
| Identificação | UC-12 Consultar histórico de ordens de compra |
|--|--|
| Função | Oferecer uma visão histórica das ordens de compra realizadas pelo usuário. |
| Atores | Usuário |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | O histórico de ordens de compra é exibido ao usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de histórico de ordens de compra. <br> 2. O sistema recupera o histórico das ordens de compra do usuário. <br> 3. O sistema exibe o histórico ao usuário, permitindo filtros por data, ação, etc. |
| Fluxo Alternativo | Não se aplica. |
| Fluxo de Exceção | 2a. Se o sistema não encontrar registros no histórico: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando que não há registros de ordens de compra. |

### UC-13 Simular ordem de venda
| Identificação | UC-13 Simular ordem de venda |
|--|--|
| Função | Permitir ao usuário simular ordens de venda de ações, especificando parâmetros como quantidade, preço desejado, a mercado ou a gatilho, etc., e visualizar o valor estimado da transação. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | A simulação é realizada e exibida ao usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de simular ordem de venda. <br> 2. O usuário informa os parâmetros da simulação (quantidade de ações, preço, tipo de ordem, etc.). <br> 3. O sistema envia os dados para a API B3 para simulação. <br> 4. A API B3 retorna o resultado da simulação. <br> 5. O sistema exibe o valor estimado da transação e outros detalhes ao usuário. |
| Fluxo Alternativo | 3a. Se a API B3 não estiver disponível: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando a indisponibilidade temporária da simulação. |
| Fluxo de Exceção | 2a. Se o usuário informar dados inválidos: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem de erro, indicando os campos que precisam ser corrigidos. |

### UC-14 Efetivar ordem de venda
| Identificação | UC-14 Efetivar ordem de venda |
|--|--|
| Função | Permitir ao usuário enviar a ordem de venda que simulou, enviando por definitivo a ordem de venda para a bolsa. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema e ter simulado uma ordem de venda. |
| Pós-condição | A ordem de venda é enviada para execução na bolsa de valores. |
| Fluxo Principal | 1. O usuário confirma a ordem de venda simulada. <br> 2. O sistema envia a ordem para a API B3. <br> 3. A API B3 confirma o recebimento e a execução da ordem. <br> 4. O sistema exibe a confirmação da efetivação da ordem ao usuário. |
| Fluxo Alternativo | 2a. Se a API B3 retornar um aviso sobre o mercado fracionário: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe um aviso ao usuário, permitindo que ele confirme ou cancele a ordem. |
| Fluxo de Exceção | 3a. Se a API B3 não puder executar a ordem: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem de erro com os detalhes do problema. |

### UC-15 Cancelar ordem de venda
| Identificação | UC-15 Cancelar ordem de venda |
|--|--|
| Função | Oferecer a funcionalidade para cancelar ordens de venda de ações antes que sejam executadas no mercado. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema e a ordem de venda deve estar pendente. |
| Pós-condição | A ordem de venda é cancelada e não será executada na bolsa de valores. |
| Fluxo Principal | 1. O usuário acessa a lista de ordens de venda pendentes. <br> 2. O usuário seleciona a ordem que deseja cancelar. <br> 3. O sistema envia a solicitação de cancelamento para a API B3. <br> 4. A API B3 confirma o cancelamento da ordem. <br> 5. O sistema exibe a confirmação do cancelamento ao usuário. |
| Fluxo Alternativo | 3a. Se a API B3 não estiver disponível: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando a indisponibilidade temporária do cancelamento. |
| Fluxo de Exceção | 2a. Se a ordem já tiver sido executada: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema informa ao usuário que a ordem não pode ser cancelada. |

### UC-16 Modificar ordem de venda
| Identificação | UC-16 Modificar ordem de venda |
|--|--|
| Função | Permitir a alteração de ordens de venda de ações que ainda não foram executadas, ajustando critérios como preço ou quantidade. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema e a ordem de venda deve estar pendente. |
| Pós-condição | A ordem de venda é modificada conforme solicitado pelo usuário. |
| Fluxo Principal | 1. O usuário acessa a lista de ordens de venda pendentes. <br> 2. O usuário seleciona a ordem que deseja modificar. <br> 3. O usuário altera os critérios da ordem (preço, quantidade, etc.). <br> 4. O sistema envia a solicitação de modificação para a API B3. <br> 5. A API B3 confirma a modificação da ordem. <br> 6. O sistema exibe a confirmação da modificação ao usuário. |
| Fluxo Alternativo | 3a. Se o usuário alterar a ordem para um mercado fracionário: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe um aviso ao usuário sobre a alteração. |
| Fluxo de Exceção | 5a. Se a API B3 não puder modificar a ordem: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem de erro com os detalhes do problema. |

### UC-17 Consultar status da ordem de venda
| Identificação | UC-17 Consultar status da ordem de venda |
|--|--|
| Função | Facilitar a consulta ao status atual das ordens de venda, permitindo ao usuário verificar se foram executadas, canceladas ou estão pendentes. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | O status da ordem de venda é exibido ao usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de consulta de status das ordens de venda. <br> 2. O sistema envia uma solicitação de status para a API B3. <br> 3. A API B3 retorna o status da ordem de venda. <br> 4. O sistema exibe o status ao usuário (executada, cancelada, pendente, etc.). |
| Fluxo Alternativo | 3a. Se a API B3 não estiver disponível: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando a indisponibilidade temporária da consulta. |
| Fluxo de Exceção | Não se aplica. |

### UC-18 Consultar histórico de ordens de venda
| Identificação | UC-18 Consultar histórico de ordens de venda |
|--|--|
| Função | Oferecer uma visão histórica das ordens de venda realizadas pelo usuário. |
| Atores | Usuário |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | O histórico de ordens de venda é exibido ao usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de histórico de ordens de venda. <br> 2. O sistema recupera o histórico das ordens de venda do usuário. <br> 3. O sistema exibe o histórico ao usuário, permitindo filtros por data, ação, etc. |
| Fluxo Alternativo | Não se aplica. |
| Fluxo de Exceção | 2a. Se o sistema não encontrar registros no histórico: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando que não há registros de ordens de venda. |

### UC-19 Visualizar carteira de ações
| Identificação | UC-19 Visualizar carteira de ações |
|--|--|
| Função | Permitir ao usuário visualizar as ações que compõem sua carteira, incluindo o valor atual, quantidade, variação, etc. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | A carteira de ações é exibida ao usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de visualizar carteira de ações. <br> 2. O sistema solicita os dados da carteira à API B3. <br> 3. A API B3 retorna os dados atualizados da carteira. <br> 4. O sistema exibe a carteira ao usuário, mostrando os detalhes das ações. |
| Fluxo Alternativo | 3a. Se a API B3 não estiver disponível: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando a indisponibilidade temporária da carteira. |
| Fluxo de Exceção | Não se aplica. |

### UC-20 Agrupar ações na carteira
| Identificação | UC-20 Agrupar ações na carteira |
|--|--|
| Função | Permitir ao usuário criar grupos e subgrupos personalizados de ações na sua carteira, como por setor, tipo de ação, etc. |
| Atores | Usuário |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | Os grupos e subgrupos de ações são criados conforme a personalização do usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de agrupar ações na carteira. <br> 2. O usuário seleciona o critério de agrupamento (setor, tipo, etc.). <br> 3. O sistema cria os grupos/subgrupos conforme o critério escolhido. <br> 4. O sistema exibe a carteira com os grupos e subgrupos formados. |
| Fluxo Alternativo | 2a. Se o usuário quiser editar ou excluir um grupo: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O usuário seleciona a opção de editar/excluir grupo. <br>&nbsp;&nbsp;&nbsp;&nbsp;2. O sistema atualiza a carteira conforme a ação escolhida. |
| Fluxo de Exceção | Não se aplica. |

### UC-21 Visualizar extrato de ações
| Identificação | UC-21 Visualizar extrato de ações |
|--|--|
| Função | Proporcionar ao usuário uma visão detalhada das transações realizadas com ações, como compras, vendas, dividendos recebidos, etc. |
| Atores | Usuário |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | O extrato das ações é exibido ao usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de visualizar extrato de ações. <br> 2. O usuário seleciona o período desejado para o extrato. <br> 3. O sistema recupera as transações do período selecionado. <br> 4. O sistema exibe o extrato das ações ao usuário. |
| Fluxo Alternativo | 2a. Se o usuário quiser filtrar o extrato por tipo de transação (compra, venda, dividendos, etc.): <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O usuário seleciona o filtro desejado. <br>&nbsp;&nbsp;&nbsp;&nbsp;2. O sistema aplica o filtro e exibe o extrato filtrado. |
| Fluxo de Exceção | 3a. Se o sistema não encontrar registros no período selecionado: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando que não há registros no período. |

### UC-22 Visualizar sugestões de compra e venda de ações
| Identificação | UC-22 Visualizar sugestões de compra e venda de ações |
|--|--|
| Função | Oferecer ao usuário recomendações personalizadas de compra e venda de ações, baseadas em análises de mercado. |
| Atores | Usuário, Módulo de Análise de Mercado |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | As sugestões de compra e venda são exibidas ao usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de visualizar sugestões de compra e venda de ações. <br> 2. O sistema solicita ao Módulo de Análise de Mercado as sugestões personalizadas. <br> 3. O Módulo de Análise de Mercado retorna as sugestões baseadas no perfil e na carteira do usuário. <br> 4. O sistema exibe as sugestões de compra e venda ao usuário. |
| Fluxo Alternativo | 3a. Se o Módulo de Análise de Mercado não tiver sugestões para o perfil do usuário: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando que não há sugestões disponíveis no momento. |
| Fluxo de Exceção | Não se aplica. |

### UC-23 Consultar gráfico intraday e histórico de ação específica
| Identificação | UC-23 Consultar gráfico intraday e histórico de ação específica |
|--|--|
| Função | Permitir ao usuário visualizar gráficos intraday e o histórico de preços de ações, incluindo valor atual, valor de abertura, fechamento, etc. |
| Atores | Usuário, API B3 |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | Os gráficos e históricos são exibidos ao usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de consultar gráfico intraday e histórico de ação. <br> 2. O usuário seleciona a ação desejada. <br> 3. O sistema solicita os dados à API B3. <br> 4. A API B3 retorna os dados do gráfico e histórico da ação. <br> 5. O sistema exibe o gráfico intraday e o histórico da ação ao usuário. |
| Fluxo Alternativo | 3a. Se a API B3 não estiver disponível: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema exibe uma mensagem informando a indisponibilidade temporária dos gráficos e históricos. |
| Fluxo de Exceção | Não se aplica. |

### UC-24 Personalizar visualização das cotações
| Identificação | UC-24 Personalizar visualização das cotações |
|--|--|
| Função | Permitir ao usuário personalizar a forma como as cotações das ações são apresentadas, como layout, tipo de informação, etc. |
| Atores | Usuário |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | A visualização das cotações é personalizada conforme as preferências do usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de personalizar visualização das cotações. <br> 2. O usuário seleciona as preferências de visualização (layout, tipo de informação, etc.). <br> 3. O sistema salva as preferências do usuário. <br> 4. O sistema exibe as cotações conforme a personalização realizada. |
| Fluxo Alternativo | 2a. Se o usuário quiser reverter para a visualização padrão: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O usuário seleciona a opção de reverter personalização. <br>&nbsp;&nbsp;&nbsp;&nbsp;2. O sistema restaura a visualização padrão. |
| Fluxo de Exceção | Não se aplica. |

### UC-25 Configurar alertas de cotação
| Identificação | UC-25 Configurar alertas de cotação |
|--|--|
| Função | Permitir ao usuário configurar alertas para ser notificado quando uma ação atingir determinado valor, via e-mail ou SMS. |
| Atores | Usuário, Sistema de Notificação |
| Pré-condição | O usuário deve estar logado no sistema. |
| Pós-condição | Os alertas de cotação são configurados conforme a solicitação do usuário. |
| Fluxo Principal | 1. O usuário acessa a opção de configurar alertas de cotação. <br> 2. O usuário seleciona as ações e os valores para os alertas. <br> 3. O usuário escolhe o método de notificação (e-mail, SMS). <br> 4. O sistema salva as configurações de alerta. <br> 5. O Sistema de Notificação monitora as cotações e envia alertas conforme configurado. |
| Fluxo Alternativo | 2a. Se o usuário quiser editar ou excluir um alerta: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O usuário acessa a lista de alertas configurados. <br>&nbsp;&nbsp;&nbsp;&nbsp;2. O usuário edita/exclui o alerta desejado. <br>&nbsp;&nbsp;&nbsp;&nbsp;3. O sistema atualiza as configurações conforme solicitado. |
| Fluxo de Exceção | Não se aplica. |

### UC-26 Tour para iniciantes (novos usuários)
| Identificação | UC-26 Tour para iniciantes (novos usuários) |
|--|--|
| Função | Oferecer um tour guiado para novos usuários, apresentando as principais funcionalidades do sistema e como utilizá-las. |
| Atores | Usuário |
| Pré-condição | O usuário deve ser novo no sistema (primeiro acesso). |
| Pós-condição | O tour é finalizado, e o usuário tem uma visão geral das funcionalidades do sistema. |
| Fluxo Principal | 1. O usuário faz login pela primeira vez no sistema. <br> 2. O sistema detecta que é o primeiro acesso do usuário. <br> 3. O sistema oferece a opção de iniciar um tour guiado. <br> 4. O usuário aceita e inicia o tour. <br> 5. O sistema guia o usuário pelas principais funcionalidades da aplicação, mostrando tutoriais e dicas. <br> 6. O tour é concluído, e o usuário pode começar a usar o sistema normalmente. |
| Fluxo Alternativo | 3a. Se o usuário optar por pular o tour: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema registra a escolha e apresenta a tela inicial do sistema. |
| Fluxo de Exceção | 5a. Se o usuário encerrar o tour antes de finalizá-lo: <br>&nbsp;&nbsp;&nbsp;&nbsp;1. O sistema registra a escolha e apresenta a tela inicial do sistema. |