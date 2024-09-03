### UC-01 Identificar-se
| Identificação | UC-01 Identificar-se |
|--|--|
| Função | Criar um cadastro do cliente na loja |
| Atores | Cliente, Sistema de cadastro alternativo (Google, Apple) |
| Pré-condição | Estar na página de login |
| Pós-condição | E-mail de confirmação enviado ao cliente |
| Fluxo Principal | 1- O cliente seleciona a opção "Crie sua conta" na página de login.<br>2- O sistema retorna um formulário ao cliente, solicitando o preenchimento de seus dados pessoais, e-mail e senha.<br>3- O cliente preenche o formulário com os dados solicitados e confirma o cadastro.<br>4- O sistema recebe os dados de cadastro, exibe mensagem de confirmação e redireciona o cliente para a página de login. |
| Fluxo Alternativo | 1- O cliente seleciona a opção "Crie sua conta" na página de login.<br>2- O sistema retorna um formulário ao cliente, solicitando o preenchimento de seus dados pessoais, e-mail e senha.<br>3- O cliente, ao invés de preencher o formulário, seleciona a opção de cadastrar-se com um serviço de terceiros (Google ou Apple).<br>4- O sistema recebe os dados de cadastro do sistema de terceiros, exibe mensagem de confirmação e redireciona o cliente para a página inicial (já logado). |
| Fluxo de Exceção | A partir do passo 3 do fluxo principal:<br>4- Caso o sistema identifique que os dados inseridos são inválidos (formato do CPF incorreto ou senhas discrepantes), exibe mensagem de erro.<br>5- Retorna ao passo 2 do fluxo principal. |

### UC-02 Cadastrar-se
| Identificação | UC-02 Cadastrar-se |
|--|--|
| Função | Iniciar sessão do usuário na loja |
| Atores | Cliente, Sistema de cadastro alternativo (Google, Apple) |
| Pré-condição | Cliente deve possuir um cadastro na loja |
| Pós-condição | Redirecionamento para página inicial (catálogo) |
| Fluxo Principal | 1- O cliente seleciona a opção de login.<br>2- O sistema exibe a página de login e solicita o preenchimento dos dados de login (e-mail e senha).<br>3- O cliente preenche os dados de login e realiza o envio do formulário.<br>4- O sistema realiza a verificação dos dados inseridos pelo cliente e exibe a página de início do site (catálogo) com a sessão do usuário. |
| Fluxo Alternativo | 1- O cliente seleciona a opção de login.<br>2- O sistema exibe a página de login e solicita o preenchimento dos dados de login (e-mail e senha).<br>3- O cliente, ao invés de preencher os dados de login, seleciona a opção de logar-se com um serviço de terceiros (Google ou Apple).<br>4- O sistema recebe os dados de login do sistema de terceiros, exibe mensagem de confirmação e exibe a página de início do site (catálogo) com a sessão do usuário. |
| Fluxo de Exceção | A partir do passo 3 do fluxo principal:<br>4- Em caso de senha incorreta fornecida pelo usuário, exibe mensagem de erro: "Senha incorreta! Tente novamente".<br>5- Retorna ao passo 2 do fluxo principal.<br><br>A partir do passo 3 do fluxo principal:<br>4- Em caso de e-mail nunca cadastrado na plataforma, exibe mensagem de erro: "E-mail não encontrado na plataforma. Você deve se cadastrar primeiro".<br>5- Retorna ao passo 2 do fluxo principal. |

### UC-03 Logar-se
| Identificação | UC-03 Logar-se |
|--|--|
| Função | Exibir ao cliente todos os produtos disponíveis na loja |
| Atores | Cliente |
| Pré-condição | Não há |
| Pós-condição | Não há |
| Fluxo Principal | 1- O cliente, a partir de qualquer página, acessa a página inicial da loja (catálogo).<br>2- O sistema exibe todos os produtos e modelos disponíveis na loja, ordenados por popularidade (quantidade de acessos). |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | 1- O cliente, a partir de qualquer página, acessa a página inicial da loja (catálogo).<br>2-	Caso não haja nenhum produto em estoque, exibe mensagem de erro: "Lamentamos, não há nenhum produto disponível!". |

### UC-04 Recuperar senha
| Identificação | UC-04 Recuperar senha |
|--|--|
| Função | Escolher o modelo e definir a estampa do produto |
| Atores | Cliente, IA Generativa |
| Pré-condição | Estar na página de catálogo |
| Pós-condição | Carrinho e valor total atualizado |
| Fluxo Principal | 1- O cliente seleciona, dentre as opções do catálogo, o modelo desejado.<br>2- O sistema fornece opções de tamanho e cor para o modelo escolhido.<br>3- O cliente seleciona o tamanho e cor que deseja.<br>4- O sistema solicita ao cliente a inserção da descrição da estampa.<br>5- O cliente preenche com a descrição da estampa que deseja.<br>6- O sistema solicita 5 opções de estampa para a IA Generativa com a descrição fornecida pelo cliente.<br>7- A IA Generativa fornece ao sistema 5 opções de estampa com a descrição solicitada.<br>8- O sistema exibe as opções de estampa geradas pela IA Generativa ao cliente.<br>9- O cliente seleciona a estampa desejada dentre as opções fornecidas.<br>10- O sistema adiciona o produto personalizado ao carrinho. |
| Fluxo Alternativo | A partir do passo 8 do fluxo principal:<br>9- O cliente, caso não goste de nenhuma das 5 opções de estampa, seleciona a opção "Gerar novas estampas", solicitando a criação de outras 5 estampas distintas com a mesma descrição.<br>Retorna ao passo 6 do fluxo principal.<br><br>A partir do passo 8 do fluxo principal:<br>9- Caso o cliente deseje alterar a descrição da estampa, ele pode selecionar a opção "Voltar".<br>Retorna ao passo 4 do fluxo principal. |
| Fluxo de Exceção | A partir do passo 6 do fluxo principal:<br>7- Em caso de indisponibilidade da IA Generativa ou erro de conexão, o sistema exibe mensagem de erro: "Não foi possível gerar estampas. Tente novamente mais tarde!"<br>Retorna ao passo 4 do fluxo principal. |

### UC-05 Alterar senha
| Identificação | UC-05 Alterar senha |
|--|--|
| Função | Permitir que o cliente visualize todos os produtos que adicionou em seu carrinho |
| Atores | Cliente |
| Pré-condição | Não há |
| Pós-condição | Não há |
| Fluxo Principal | 1- O cliente, a partir de qualquer página, seleciona o ícone de carrinho.<br>2- O sistema carrega a página de carrinho do cliente, exibindo todos os produtos que ele adicionou em seu carrinho e seu valor total (em reais). |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | 1- O cliente, a partir de qualquer página, seleciona o ícone de carrinho.<br>2- Caso nenhum produto tenha sido adicionado ao carrinho previamente, ou seja, caso o carrinho esteja vazio, o sistema notifica o cliente com a mensagem: “O carrinho está vazio”, e não muda de página.<br><br>1- O cliente, a partir de qualquer página, seleciona o ícone de carrinho.<br>2- Caso o cliente tenha perdido a conexão com o site, será exibida a mensagem de erro: “Não foi possível carregar o carrinho! Tente novamente mais tarde.” |

### UC-06 Modificar informações de cadastro
| Identificação | UC-06 Modificar informações de cadastro |
|--|--|
| Função | Coletar os dados de entrega do cliente e realizar a cobrança financeira do pedido |
| Atores | Cliente, API Pagamento |
| Pré-condição | Estar logado; Cliente ter adicionado pelo menos um produto em seu carrinho |
| Pós-condição | Status do pedido atualizado para “concluído”; Pedido é inserido na fila de confecção |
| Fluxo Principal | 1- Na página de carrinho do cliente, o cliente seleciona a opção de “Prosseguir para os dados de entrega”.<br>2- O sistema fornece um formulário para preenchimento dos dados de entrega (endereço e destinatário).<br>3- O cliente preenche o formulário com seus dados de endereço (CEP, rua, número, cidade, estado, país e complemento) e destinatário (nome da pessoa que receberá o pedido).<br>4- O sistema fornece algumas opções de transportadoras, com seus respectivos valores de frete, para o cliente.<br>5- O cliente escolhe a opção de frete de sua preferência.<br>6- O sistema atualiza o valor (em reais) do pedido para incluir o valor do frete escolhido pelo cliente.<br>7- O cliente, com seu cursor, seleciona a opção “Prosseguir para dados de pagamento”.<br>8- O sistema carrega a janela da API de Pagamento, que fornece a escolha de algumas formas de pagamento ao cliente (cartão de crédito, boleto ou PIX).<br>9- O cliente seleciona a forma de pagamento de sua preferência.<br>10- A API de pagamento fornece um formulário para preenchimento dos dados de pagamento (cartão de crédito) ou código de barras (boleto ou PIX).<br>11- O cliente preenche o formulário com seus dados de pagamento (cartão de crédito) ou realiza o pagamento através do código de barras (boleto ou PIX).<br>12- A API de pagamento valida a transação, realiza a cobrança na forma de pagamento selecionada pelo cliente e notifica o sistema de que o pagamento foi efetuado com sucesso.<br>13- O sistema exibe uma mensagem de confirmação para o cliente: “Pedido concluído com sucesso”. |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | A partir do passo 3 do fluxo principal:<br>4- O sistema identifica que o CEP inserido é invalido e exibe uma mensagem de erro para o cliente: “O CEP inserido é inválido. Verifique o CEP inserido e tente novamente”.<br>5- Retorna ao passo 2 do fluxo principal.<br><br>A partir do passo 11 do fluxo principal:<br>12- A API de pagamento não consegue validar a transação, pois os dados de pagamento são inválidos, e notifica o sistema de que não foi possível efetuar o pagamento.<br>13- O sistema exibe uma mensagem de erro para o cliente: “Não foi possível efetuar o pagamento. Verifique os dados inseridos e tente novamente”.<br>14- Retorna ao passo 10 do fluxo principal. |

### UC-07 Simular ordem de compra
| Identificação | UC-07 Simular ordem de compra |
|--|--|
| Função | Verificar/atualizar o status de entrega do pedido |
| Atores | Cliente, Transportadora |
| Pré-condição | Estar logado; Cliente ter pelo menos um pedido ativo; Estar na página "Meus Pedidos" |
| Pós-condição | Não há |
| Fluxo Principal | 1- O cliente seleciona a opção "Rastrear pedido" no pedido desejado.<br>2- O sistema solicita as informações de rota e status de entrega do pedido para a transportadora.<br>3- A transportadora devolve ao sistema as informações de rota e status de entrega do pedido.<br>4- O sistema exibe ao cliente o status e rota de entrega atual do pedido selecionado. |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | A partir do passo 2 do fluxo principal:<br>3- Caso o sistema da transportadora esteja indisponível, exibe mensagem de erro.<br>4- Retorna à página de "Meus Pedidos". |

### UC-08 Efetivar ordem de compra
| Identificação | UC-08 Efetivar ordem de compra |
|--|--|
| Função | Avaliar um produto após a compra |
| Atores | Cliente |
| Pré-condição | Estar logado; Ter recebido o produto |
| Pós-condição | Pop-up na tela e um e-mail de agradecimento pela avaliação |
| Fluxo Principal | 1- O cliente seleciona a página do produto comprado.<br>2- O sistema exibe a página do produto.<br>3. O cliente seleciona a opção de avaliar o produto.<br>4- O sistema solicita uma descrição sobre a experiência.<br>5- O cliente preenche o campo de descrição solicitado e envia sua avaliação.<br>6- O sistema recebe a avaliação e exibe a avaliação na página do produto. |
| Fluxo Alternativo | 1- O cliente seleciona a página meus pedidos.<br>2- O sistema exibe a página dos pedidos.<br>3- O cliente seleciona o pedido que deseja avaliar.<br>4- O sistema retorna informações sobre o produto e solicita uma avaliação.<br>5- O cliente seleciona a opção de avaliar o produto.<br>6- O sistema solicita uma descrição sobre a experiência.<br>7- O cliente preenche o campo de descrição solicitado e envia sua avaliação.<br>8- O sistema recebe a avaliação e exibe a avaliação na página do produto. |
| Fluxo de Exceção | 1- O cliente seleciona a página do produto comprado.<br>2- O sistema exibe a página do produto.<br>3- O cliente seleciona a opção de avaliar o produto.<br>4- O sistema solicita uma descrição sobre a experiencia.<br>5- O cliente preenche o campo de descrição solicitado e envia sua avaliação.<br>6- Caso o cliente tenha perdido a conexão com o site, será exibida a mensagem de erro: “Não foi enviar sua avaliação! Tente novamente mais tarde.” |

### UC-09 Cancelar ordem de compra
| Identificação | UC-09 Modificar ordem de compra |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-10 Modificar ordem de compra
| Identificação | UC-10 Consultar status da ordem de compra |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-11 Consultar status da ordem de compra
| Identificação | UC-11 Consultar status da ordem de compra |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-12 Consultar histórico de ordens de compra
| Identificação | UC-12 Consultar histórico de ordens de compra |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-13 Simular ordem de venda
| Identificação | UC-13 Simular ordem de venda |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-14 Efetivar ordem de venda
| Identificação | UC-14 Efetivar ordem de venda |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-15 Cancelar ordem de venda
| Identificação | UC-15 Cancelar ordem de venda |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-16 Modificar ordem de venda
| Identificação | UC-16 Modificar ordem de venda |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-17 Consultar status da ordem de venda
| Identificação | UC-17 Consultar status da ordem de venda |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-18 Consultar histórico de ordens de venda
| Identificação | UC-18 Consultar histórico de ordens de venda |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-19 Visualizar carteira de ações
| Identificação | UC-19 Visualizar carteira de ações |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-20 Agrupar ações na carteira
| Identificação | UC-20 Agrupar ações na carteira |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-21 Visualizar extrato de ações
| Identificação | UC-21 Visualizar extrato de ações |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-22 Visualizar sugestões de compra e venda de ações
| Identificação | UC-22 Visualizar sugestões de compra e venda de ações |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-23 Consultar gráfico intraday e histórico de ação específica
| Identificação | UC-23 Consultar gráfico intraday e histórico de ação específica |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-24 Personalizar visualização das cotações
| Identificação | UC-24 Personalizar visualização das cotações |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-25 Configurar alertas de cotação
| Identificação | UC-25 Configurar alertas de cotação |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |

### UC-26 Tour para iniciantes (novos usuários)
| Identificação | UC-26 Tour para iniciantes (novos usuários) |
|--|--|
| Função | Receber a lista de produtos que deverão ser confeccionados |
| Atores | Equipe de estamparia |
| Pré-condição | Deve haver pelo menos um pedido na lista de confecção |
| Pós-condição | Não há |
| Fluxo Principal | 1- A equipe de estamparia recebe a lista de pedidos por e-mail.<br>2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de outro e-mail. |
| Fluxo Alternativo | 1- A equipe de estamparia recebe a lista de pedidos por WhatsApp.<br> 2- O sistema solicita uma confirmação do recebimento da lista.<br>3- A equipe de estamparia confirma o recebimento para o sistema através de uma mensagem. |
| Fluxo de Exceção | 1- Caso o sistema, por algum problema de conexão, não consiga recuperar a lista de pedidos, exibe mensagem de erro: "Não foi possível emitir a lista de pedidos. Tente novamente mais tarde." |