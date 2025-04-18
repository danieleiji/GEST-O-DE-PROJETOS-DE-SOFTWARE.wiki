## Modelo de Processo As Is
![{AE590B9B-AE38-4B3E-A3EC-39506E13DE89}](https://github.com/user-attachments/assets/4487b1bf-ac31-433e-8317-fb4d91475356)
![image](https://github.com/user-attachments/assets/7556701e-feb4-49a0-81f2-bd82266fe4d5)

## Modelo de Processo To Be
![{F2F9D8BA-8735-4693-B254-D20ED5BDF220}](https://github.com/user-attachments/assets/0ade8229-2e35-4654-abb2-2339153f52eb)
![image](https://github.com/user-attachments/assets/d33bc33c-b333-4496-bbb8-7d72d855e75e)

# Detalhamento dos processos.

# Criação de Login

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


***


# Criação do plano personalizado

| Campo                              | Valor                                                                                                                            |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Solicita input para a entrada dos dados pessoais                                                                                 |
| Dados de entrada                   | Peso, Altura, Objetivo                                                                                                           |
| Detalhamento do passo a passo da tarefa | O sistema apresenta um chat para o envio dos dados pessoais que servirão como parâmetros iniciais para a personalização do plano. |
| Dados de Saída:                    | Nenhum                                                                                                                           |

| Campo                              | Valor                                                                                                                            |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Visualizar plano personalizado                                                                                |
| Dados de entrada                   | Plano personalizado atualizado com suas correções.                                                                                                         |
| Detalhamento do passo a passo da tarefa | O sistema exibe o plano personalizado aprovado, contendo as seguintes páginas e seus atributos: <br> •	Dados Pessoais : Nome, Idade, Sexo, Altura (cm), Peso atual (kg), Peso ideal (kg), IMC, Objetivo (ex: Emagrecer, ganhar massa), Nível de atividade física (ex: moderado, intenso), Tempo disponível por dia, Frequência semanal de treino, Preferência de horário, Restrição alimentar, Condições de saúde. <br>•	Plano Alimentar: tabela com as seguintes colunas: Refeição, Horário, Alimento, Quantidade. <br>•	Plano de Exercícios: tabela com as seguintes colunas: Dia, Grupo Muscular, Exercício, Série, Repetições, Carga (kg), Descanso (s), Duração (min).<br>•	Progresso: tabela com as seguintes colunas: Data, Peso (kg), Medida Cintura (cm), Medida Braço (cm). 
| Dados de Saída:                    | Visualização completa do plano para o usuário           |

| Campo                              | Valor                                                                                                                                                                                                                                                         |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Enviar dados para o ChatGPT                                                                                                                                                                                                                                   |
| Dados de entrada                   | Peso, Altura, Objetivo informados pelo usuário                                                                                                                                                                                                                |
| Detalhamento do passo a passo da tarefa | O sistema formata os dados do usuário em uma estrutura adequada para processamento pela API do ChatGPT, estabelece conexão segura e transmite as informações.                                                                                              |
| Dados de Saída:                    | Nenhum                                                                                                                                                                                                                                                        |

| Campo                              | Valor                                                                                                                                                                                                      |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Enviar plano personalizado                                                                                                                                                                                 |
| Dados de entrada                   | Plano estruturado recebido da IA                                                                                                                                                                           |
| Detalhamento do passo a passo da tarefa | O sistema envia o plano estruturado para a interface dos profissionais de saúde, possivelmente com alertas ou notificações para indicar que há um novo plano a ser revisado.                             |
| Dados de Saída:                    | Plano para análise do profissional de saúde                                                                                                                                                                |

| Campo                              | Valor                                                                                                                                                                                                                                                              |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Atualizar Plano Personalizado                                                                                                                                                                                                                                      |
| Dados de entrada                   | Plano personalizado revisado e flag indicando se houve alguma alteração ou não feita pelo profissional da saúde.                                                                                                                                                  |
| Detalhamento do passo a passo da tarefa | Realiza a formatação dos dados retornados para treinar o modelo e disponibilizar ao usuário final, agrupando as correções ao plano original feito pela IA caso necessário.                                                                                       |
| Dados de Saída:                    | Dados formatados para treinar o modelo e visualização ao usuário.                                                                                                                                                                                                  |

| Campo                              | Valor                                                                                                                            |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Gerar resultado do planejamento personalizado                                                                                |
| Dados de entrada                   | Peso, Altura, Objetivo do usuário                                                                                                         |
| Detalhamento do passo a passo da tarefa |  A IA analisa os dados recebidos e gera um plano completo com as seguintes páginas e seus atributos: <br> •	Dados Pessoais : Nome, Idade, Sexo, Altura (cm), Peso atual (kg), Peso ideal (kg), IMC, Objetivo (ex: Emagrecer, ganhar massa), Nível de atividade física (ex: moderado, intenso), Tempo disponível por dia, Frequência semanal de treino, Preferência de horário, Restrição alimentar, Condições de saúde. <br> •	Plano Alimentar: tabela com as seguintes colunas: Refeição, Horário, Alimento, Quantidade. <br> •	Plano de Exercícios: tabela com as seguintes colunas: Dia, Grupo Muscular, Exercício, Série, Repetições, Carga (kg), Descanso (s), Duração (min). <br> •	Progresso: tabela com as seguintes colunas: Data, Peso (kg), Medida Cintura (cm), Medida Braço (cm)
| Dados de Saída:                    | Plano detalhado contendo diversos parâmetros nutricionais e de atividade física           |

| Campo                              | Valor                                                                                                                            |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Gerar resultado do planejamento personalizado                                                                                |
| Dados de entrada                   | Peso, Altura, Objetivo do usuário                                                                                                         |
| Detalhamento do passo a passo da tarefa |  A IA analisa os dados recebidos e gera um plano completo com as seguintes páginas e seus atributos: <br> •	Dados Pessoais : Nome, Idade, Sexo, Altura (cm), Peso atual (kg), Peso ideal (kg), IMC, Objetivo (ex: Emagrecer, ganhar massa), Nível de atividade física (ex: moderado, intenso), Tempo disponível por dia, Frequência semanal de treino, Preferência de horário, Restrição alimentar, Condições de saúde. <br> •	Plano Alimentar: tabela com as seguintes colunas: Refeição, Horário, Alimento, Quantidade. <br> •	Plano de Exercícios: tabela com as seguintes colunas: Dia, Grupo Muscular, Exercício, Série, Repetições, Carga (kg), Descanso (s), Duração (min). <br> •	Progresso: tabela com as seguintes colunas: Data, Peso (kg), Medida Cintura (cm), Medida Braço (cm) |
| Dados de Saída:                    | Plano detalhado contendo diversos parâmetros nutricionais e de atividade física           |

| Campo                              | Valor                                                                                                                                                                                                                                                           |
|------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Validar o plano fornecido pela IA                                                                                                                                                                                                                               |
| Dados de entrada                   | Plano personalizado gerado pela IA                                                                                                                                                                                                                              |
| Detalhamento do passo a passo da tarefa | O profissional revisa detalhadamente o plano, verificando adequação às necessidades do usuário, segurança das recomendações e eficácia esperada para os objetivos declarados.                                                                               |
| Dados de Saída:                    | Avaliação inicial (correto/incorreto)                                                                                                                                                                                                                           |

| Campo                              | Valor                                                                                                                                                                                                                                                          |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Corrigir plano personalizado                                                                                                                                                                                                                                     |
| Dados de entrada                   | Plano considerado incorreto                                                                                                                                                                                                                                      |
| Detalhamento do passo a passo da tarefa | O profissional realiza ajustes específicos no plano (modificações nas recomendações alimentares, ajustes de volume/intensidade de exercícios, etc.) baseados em seu conhecimento técnico.                                                                |
| Dados de Saída:                    | Plano ajustado segundo conhecimento profissional                                                                                                                                                                                                                 |

| Campo                              | Valor                                                                                                                                                                                                                                                                                                                                                                                                                         |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome da Tarefa                     | Retornar verificação                                                                                                                                                                                                                                                                                                                                                                                                          |
| Dados de entrada                   | Plano aprovado ou corrigido                                                                                                                                                                                                                                                                                                                                                                                                   |
| Detalhamento do passo a passo da tarefa | O profissional confirma a adequação do plano (seja o original ou após correções) e autoriza sua liberação para o usuário, encerrando o ciclo de validação.                                                                                                                                                                                                                                                                 |
| Dados de Saída:                    | Status final do plano com aprovação para liberação ao usuário e flag indicando se houve alguma alteração ou não.                                                                                                                                                                                                                                                                                                              |