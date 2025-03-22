# 1 História do usuário
# História de Usuário 1: Criação de Conta no FitAI
# Prioridade: Alta

Funcionalidade: Criação de Conta

  Como um novo usuário
  Quero criar uma conta no FitAI
  Para que eu possa acessar os serviços personalizados de dieta e exercícios

  Cenário: Criação de conta com sucesso

    Dado que estou na tela de cadastro
    Quando eu preencher o campo "Nome completo" com "João da Silva"
    E preencher o campo "CPF" com "12345678900"
    E preencher o campo "E-mail" com "joao.silva@email.com"
    E clicar no botão "Criar Login"
    Então o aplicativo deve verificar se já existe uma conta com o mesmo CPF ou e-mail
    E se não houver conta existente
    Então o aplicativo deve criar a nova conta
    E exibir a mensagem "Conta criada com sucesso!"
    E deve dar a opção do usuário prosseguir para a tela de "detalhamento do processo"

  Cenário: Tentativa de criação de conta com dados inválidos

    Dado que estou na tela de cadastro
    Quando eu preencher o campo "Nome completo" com ""
    E preencher o campo "CPF" com "123"
    E preencher o campo "E-mail" com "joao.silva"
    E clicar no botão "Criar Login"
    Então o aplicativo deve exibir mensagens de erro indicando:
      | Campo         | Mensagem de Erro          |
      | Nome completo | "Campo obrigatório"        |
      | CPF           | "CPF inválido"             |
      | E-mail        | "Formato de e-mail inválido" |
      E o aplicativo deve permanecer na tela atual

 Cenário: Tentativa de criação de conta com CPF/email já existente
    Dado que estou na tela de cadastro
    Quando eu preencher o campo "Nome completo" com "Maria da Silva"
    E preencher o campo "CPF" com "11122233344"
    E preencher o campo "Email" com "maria.silva@email.com"
    E clicar no botão "Criar Login"
    Então o aplicativo deve verificar se já existe uma conta com o mesmo CPF ou e-mail
    E se houver uma conta existente, exibir a mensagem "Já existe uma conta com este CPF/e-mail".
    E o aplicativo deve permanecer na tela atual

# --------------------------------------------------

# História de Usuário 2: Entrada de Dados de Peso, Altura e Objetivo
# Prioridade: Alta

Funcionalidade: Inserção de Dados Iniciais

  Como um novo usuário
  Quero inserir meu peso, altura e objetivo
  Para que o aplicativo possa fornecer recomendações personalizadas

  Cenário: Inserção de dados válida

    Dado que estou na tela de inserção de dados iniciais
    Quando eu preencher o campo "Peso" com "75.5"
    E preencher o campo "Altura" com "1.80"
    E selecionar o objetivo "Emagrecimento"
    E clicar no botão "Salvar"
    Então o aplicativo deve armazenar os dados no meu perfil
    E exibir uma mensagem de confirmação

  Cenário: Inserção de dados inválida
    Dado que estou na tela de inserção de dados iniciais
    Quando eu preencher o campo "Peso" com ""
    E preencher o campo "Altura" com "abc"
    E não selecionar um objetivo
    E Clicar no botão "Salvar"
    Então o aplicativo deve exibir mensagens de erro indicando:
      | Campo   | Mensagem de Erro             |
      | Peso    | "Campo obrigatório"           |
      | Altura  | "Insira um número válido"     |
      | Objetivo | "Selecione um objetivo" |

# --------------------------------------------------

# História de Usuário 3: Geração dos Planos de Dieta
# Prioridade: Alta

Funcionalidade: Geração de Plano de Dieta

  Como um usuário registrado
  Quero que o aplicativo gere um plano de dieta
  Para que eu tenha um acompanhamento personalizado

  Cenário: Geração de plano de dieta para emagrecimento

    Dado que inseri meus dados (peso: 80, altura: 1.75, objetivo: Emagrecimento)
    Quando eu solicitar a geração do plano de dieta
    Então o aplicativo deve gerar um plano com:
      | Item                               | Detalhes                                   |
      | Quantidade de calorias diárias     | Reduzida (ex: 1800 kcal)                    |
      | Divisão de macronutrientes         | Balanceada (ex: 40% proteína, 40% carb, 20% gord) |
      | Exemplos de refeições               | Opções de baixa caloria                       |

  Cenário: Geração de plano de dieta para ganho de massa

    Dado que inseri meus dados (peso: 70, altura: 1.80, objetivo: Ganho de Massa)
    Quando eu solicitar a geração do plano de dieta
    Então o aplicativo deve gerar um plano com:
      | Item                               | Detalhes                                 |
      | Quantidade de calorias diárias     | Aumentada (ex: 2800 kcal)                  |
      | Divisão de macronutrientes         | Alta em proteína (ex: 50% proteína, 30% carb, 20% gord) |
      | Exemplos de refeições               | Opções ricas em proteína e calorias         |

# --------------------------------------------------
# História de Usuário 4: Verificação de resultados pelo profissional de saúde
# Prioridade: Alta
Funcionalidade: Acompanhamento por Profissional

Como um profissional de saúde,
Quero ter acesso aos dados dos meus pacientes que usam o FitAI,
Para poder monitorar sua evolução e intervir se necessário.
  Cenário: Acesso do profissional aos dados do paciente.

    Dado que sou um profissional de saúde cadastrado
    E o meu paciente "João" me autorizou a acompanhar seus dados.
    Quando eu acessar a área de pacientes.
    E selecionar o paciente "João"
    Então devo ver o nome completo de "João".
    E o peso, altura e o objetivo de "João".
    E devo ver um histórico do progresso (peso, medidas corporais) de "João"
    E Devo conseguir acessar os planos de treino e dieta que o FitAI gerou pra João.
      
 Cenário: Profissional sugere alterações no plano.
    Dado que estou vendo o plano de dieta/treino atual do meu paciente "João"
    E identifiquei a necessidade de aumentar a ingestão de proteínas de "João"
    Quando eu clico em "Sugerir Alterações"
    E modifico o plano para incluir mais fontes de proteína nas refeições.
    E clico em "Enviar Sugestões"
    Então o aplicativo deve registrar a minha sugestão.
    E o paciente "João" deve receber uma notificação informando que há uma sugestão do seu profissional de saúde.

# 1.1 Modelo de Processo As Is
![{AE590B9B-AE38-4B3E-A3EC-39506E13DE89}](https://github.com/user-attachments/assets/4487b1bf-ac31-433e-8317-fb4d91475356)

Novo
![image](https://github.com/user-attachments/assets/7556701e-feb4-49a0-81f2-bd82266fe4d5)


Velho
![{1E7ABC85-EE87-41B8-9050-29DA3D157A1E}](https://github.com/user-attachments/assets/cc59dc2f-832d-4c8a-bdd1-d60919ab6ba5)


# 1.2 Modelo de Processo To Be
![{F2F9D8BA-8735-4693-B254-D20ED5BDF220}](https://github.com/user-attachments/assets/0ade8229-2e35-4654-abb2-2339153f52eb)

# 1.3 Diagrama de Casos de uso
![Diagramacaso drawio](https://github.com/user-attachments/assets/cf05a1d0-a4c6-4741-ac8e-ba219a38dd39)
