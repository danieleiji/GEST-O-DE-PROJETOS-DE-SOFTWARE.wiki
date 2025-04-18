## Modelo de Processo As Is
![{AE590B9B-AE38-4B3E-A3EC-39506E13DE89}](https://github.com/user-attachments/assets/4487b1bf-ac31-433e-8317-fb4d91475356)
![image](https://github.com/user-attachments/assets/7556701e-feb4-49a0-81f2-bd82266fe4d5)

## Modelo de Processo To Be
![{F2F9D8BA-8735-4693-B254-D20ED5BDF220}](https://github.com/user-attachments/assets/0ade8229-2e35-4654-abb2-2339153f52eb)
![image](https://github.com/user-attachments/assets/d33bc33c-b333-4496-bbb8-7d72d855e75e)

# Detalhamento dos processos.

## Criação de Login

| Campo                              | Valor                                                                                                |
|------------------------------------|------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Verificar Login                                                                                      |
| Dados de entrada                   | Cpf, nome, email                                                                                     |
| Detalhamento do passo a passo da tarefa | O sistema verifica se o login existe, consultando o banco, por meio dos dados preenchidos pelo cliente. |
| Dados de Saída:                    | Nenhum                                                                                               |

| Campo                              | Valor                                                                       |
|------------------------------------|-----------------------------------------------------------------------------|
| Nome da Tarefa                     | Solicita criação de um novo cadastro                                        |
| Dados de entrada                   | Cpf, nome, email                                                            |
| Detalhamento do passo a passo da tarefa | Usuario vai realizar a solicitação de cadastro ao sistema a partir de um botão. |
| Dados de Saída:                    | Nenhum                                                                      |

| Campo                              | Valor                                                                             |
|------------------------------------|-----------------------------------------------------------------------------------|
| Nome da Tarefa                     | Visualização de status                                                            |
| Dados de entrada                   | Nenhum                                                                            |
| Detalhamento do passo a passo da tarefa | Sistema envia uma mensagem na interface para o usuário, informando a criação do login. |
| Dados de Saída:                    | Mensagem de confirmação.                                                          |

| Campo                              | Valor                                                                                                                                                                  |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Criar login                                                                                                                                                            |
| Dados de entrada                   | Cpf, nome, email                                                                                                                                                       |
| Detalhamento do passo a passo da tarefa | Após o sistema realizar verificação de login, se não existir, realiza a inserção dos dados preenchidos, na solicitação de um novo cadastro, em um banco para armazenar as informações de login. |
| Dados de Saída:                    | Nenhum                                                                                                                                                                 |

| Campo                              | Valor                                                                                                                                                                    |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Informar Login existente                                                                                                                                                 |
| Dados de entrada                   | Nenhum                                                                                                                                                                   |
| Detalhamento do paso a paso da tarefa | O sistema após a validação no banco, a partir dos dados de usuário preenchido, verifca que o login já existe e dispara uma mensagem na interface do app, para o cliente, informando que o login já existe. |
| Dados de Saída:                    | Mensagem de login existente.                                                                                                                                             |

| Campo                              | Valor                                                                  |
|------------------------------------|------------------------------------------------------------------------|
| Nome da Tarefa                     | Informar que login já foi criado                                       |
| Dados de entrada                   | Nenhum                                                                 |
| Detalhamento do passo a passo da tarefa | O sistema exibe uma mensagem de que o login foi criado com sucesso. |
| Dados de Saída:                    | Mensagem de confirmação.                                               |

## Criação do plano personalizado

| Campo                              | Valor                                                                                                                            |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Solicita input para a entrada dos dados pessoais                                                                                 |
| Dados de entrada                   | Peso, Altura, Objetivo                                                                                                           |
| Detalhamento do passo a passo da tarefa | O sistema apresenta um chat para o envio dos dados pessoais que servirão como parâmetros iniciais para a personalização do plano. |
| Dados de Saída:                    | Nenhum                                                                                                                           |

