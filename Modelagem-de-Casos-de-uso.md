## Diagrama de Casos de uso
![Casos de Uso (7)](https://github.com/user-attachments/assets/b6a4a4fa-e08f-4176-8a1f-ea957dde594d)


## Especificação dos Casos de uso

| Campo           | Valor |                                                                                                                     
|-----------------|-------|
| Nome            | UC-01 Realizar Cadastro |
| Descrição       | Criar uma conta no app FitAI, afim de usar suas funcionalidades. |
| Ator            | Usuário Final |
| Pré-condição    |               |
| Pós-condição    | O usuário é cadastrado no sistema, podendo realizar o login e utilizar as funcionalidades do app. |
| Fluxo principal | 1. O usuário pressiona o botão de cadastro.<br>2. O sistema solicita os dados para o cadastro (Nome, email, senha).<br>3. O usuário envia os dados para o cadastro.<br>4. O sistema valida as informações.<br>5. O sistema informa que a conta foi criada com sucesso.<br>6. O sistema direciona o usuário para a tela inicial. |
| Fluxo alternativo ||

| Campo           | Valor                                                                                                                               |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Nome            | UC-02 Realizar Login                                                                                                                  |
| Descrição       | Entrar na conta cadastrada no app FitAI, afim de usar suas funcionalidades.                                                          |
| Ator            | Usuário Final                                                                                                                         |
| Pré-condição    | O usuário deve estar cadastrado no sistema.                                                                                         |
| Pós-condição    | O usuário é autenticado no sistema, possuindo o acesso à sua conta.                                                                  |
| Fluxo principal | 1. O usuário pressiona o botão de login.<br>2. O sistema solicita os dados para o acesso (Nome, email, senha).<br>3. O usuário envia os dados para o acesso.<br>4. O sistema valida as informações.<br>5. O sistema informa que a conta foi logada com sucesso.<br>6. O sistema direciona o usuário para a home do app. |
| Fluxo alternativo |


| Campo           | Valor                                                                                                                               |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Nome            | UC-03 Enviar Dados Pessoais                                                                                                             |
| Descrição       | Permite que o Usuário Final forneça suas informações pessoais, de saúde, preferências alimentares, nível de atividade física e objetivos. |
| Ator            | Usuário Final                                                                                                                         |
| Pré-condição    | O Usuário Final deve estar autenticado no sistema                                                                                         |
| Pós-condição    | Os dados pessoais do Usuário Final são recebidos, validados e armazenados pelo sistema.                                              |
| Fluxo principal | 1. Usuário acessa a funcionalidade de envio/atualização de dados.<br>2. Usuário preenche os dados solicitados.<br>3. Usuário confirma o envio.<br>4. Sistema valida os dados.<br>5. Sistema armazena os dados validados.<br>6. Sistema informa sucesso ao usuário. |
| Fluxo alternativo |         


| Campo           | Valor                                                                                             |
|-----------------|---------------------------------------------------------------------------------------------------|
| Nome            | UC-04 Criação do planejamento personalizado                                                          |
| Descrição       | O sistema utiliza os dados do usuário para gerar um plano personalizado por meio do Chat GPT.     |
| Ator            | Chat GPT                                                                                         |
| Pré-condição    | 1. Os dados pessoais do usuário foram coletados.<br>2. Integração com Chat GPT funcional.           |
| Pós-condição    | Um plano personalizado foi gerado, armazenado e está pronto para validação                          |
| Fluxo principal | 1. Sistema recupera os dados do usuário.<br>2. Sistema envia dados ao Chat GPT, solicitando o plano.<br>3. Sistema recebe e processa o plano gerado.<br>4. Sistema armazena o plano.<br>5. Plano pronto para validação |
| Fluxo alternativo |          

| Campo             | Valor                                                                                                                               |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Nome              | UC-05 Validação do planejamento personalizado                                                                                         |
| Descrição         | Permite que um Profissional da Saúde revise o planejamento gerado para garantir segurança e adequação antes de liberar ao Usuário Final. |
| Ator              | Profissional da Saúde                                                                                                                 |
| Pré-condição      | 1. Um plano foi gerado e está pendente de validação<br>2. Profissional da Saúde está autenticado e tem permissão                    |
| Pós-condição      | O plano é marcado como "Aprovado" (disponível ao usuário) ou "Rejeitado" (não disponível, com feedback).                             |
| Fluxo principal   | 1. Profissional seleciona um plano pendente.<br>2. Sistema exibe o plano e dados do usuário.<br>3. Profissional analisa e decide aprovar.<br>4. Profissional confirma a aprovação.<br>5. Sistema marca plano como "Aprovado". |
| Fluxo alternativo | Profissional analisa, rejeita o plano no sistema com feedback; Sistema marca plano como "Rejeitado".                                  |                                                                                       |                      

| Campo           | Valor                                                                                                                            |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------|
| Nome            | UC-06 Visualizar planejamento personalizado                                                                                        |
| Descrição       | Permite que o Usuário Final visualize o planejamento personalizado gerado.                                                        |
| Ator            | Usuário Final                                                                                                                    |
| Pré-condição    | 1. Um plano foi gerado e está pronto para a visualização.                                                                      |
| Pós-condição    |                                                                                                                                  |
| Fluxo principal | 1. Usuário acessa a pagina de visualização do plano personalizado.<br>2. Sistema informa o plano.<br>3. Usuário visualiza o plano. |
| Fluxo alternativo |                                                                                                                                  |                                                                                                                                                                                                                                               