# 1 História do usuário
# Funcionalidades do FitAI

## História de Usuário 1: Criação de Conta no FitAI (Prioridade Alta)

Funcionalidade: Criação de Conta

  Como um novo usuário
  Quero criar uma conta no FitAI
  Para que eu possa acessar os serviços personalizados de dieta e exercícios

  Cenário: Criação de conta com sucesso
    Dado que estou na tela de cadastro
    Quando eu preencho os campos "Nome completo", "CPF" e "E-mail" com dados válidos
    E clico no botão "Criar Login"
    Então o sistema verifica se já existe uma conta com o mesmo CPF ou e-mail
    E se não existir
    Então o sistema cria a minha conta
    E exibe a mensagem "Conta criada com sucesso!"
    E me da a opção de prosseguir

  Cenário: Tentativa de criação de conta com dados inválidos
    Dado que estou na tela de cadastro
    Quando eu deixo um ou mais campos obrigatórios em branco
    Ou preencho o "CPF" ou "E-mail" com um formato inválido
    E clico no botão "Criar Login"
    Então o sistema exibe mensagens de erro indicando os campos inválidos
    E a conta não é criada

  Cenário: Tentativa de criação de conta com CPF/E-mail já existente
    Dado que estou na tela de cadastro
    Quando eu preencho os campos com um CPF ou E-mail que já está cadastrado
    E clico no botão "Criar Login"
    Então o sistema exibe a mensagem "Já existe uma conta com este CPF/e-mail."
    E a conta não é criada

## História de Usuário 2: Entrada de Dados de Peso, Altura e Objetivo (Prioridade Alta)

Funcionalidade: Inserção de Dados Iniciais

  Como um novo usuário
  Quero inserir meu peso, altura e objetivo
  Para que o aplicativo possa fornecer recomendações personalizadas

  Cenário: Inserção de dados com sucesso
    Dado que estou na tela de inserção de dados iniciais
    Quando eu preencho os campos "Peso" e "Altura" com números válidos
    E seleciono uma opção no campo "Objetivo"
    E clico no botão para salvar os dados
    Então o sistema armazena as informações no meu perfil

## História de Usuário 3: Geração dos Planos de Dieta (Prioridade Alta)

Funcionalidade: Geração de Plano de Dieta

  Como um usuário registrado
  Quero que o aplicativo gere um plano de dieta
  Para que eu tenha um acompanhamento personalizado

  Cenário: Geração de plano de dieta
    Dado que já inseri meus dados de peso, altura e objetivo
    Quando o aplicativo processa minhas informações
    Então o sistema gera um plano de dieta personalizado
    E exibe o plano detalhado com calorias, macronutrientes e exemplos de refeições

## História de Usuário 4: Verificação de Resultados pelo Profissional de Saúde (Prioridade Média)

Funcionalidade: Acompanhamento por Profissional de Saúde

  Como um profissional de saúde
  Quero acessar os dados do usuário
  Para monitorar e ajustar o plano de saúde do paciente

  Cenário: Acesso aos dados do paciente
    Dado que estou logado como profissional de saúde
    E tenho permissão para acessar os dados do paciente
    Quando eu seleciono um paciente na lista
    Então o sistema exibe o perfil do paciente
    Com peso, altura, objetivo, histórico de progresso e planos gerados

  Cenário: Ajuste do plano do paciente
    Dado que estou visualizando o perfil de um paciente
    Quando eu identifico a necessidade de ajuste no plano
    E faço as alterações no plano de dieta ou treino
    Então o sistema registra as alterações
    E notifica o paciente sobre as mudanças



# 1.1 Modelo de Processo As Is
![{AE590B9B-AE38-4B3E-A3EC-39506E13DE89}](https://github.com/user-attachments/assets/4487b1bf-ac31-433e-8317-fb4d91475356)
![{1E7ABC85-EE87-41B8-9050-29DA3D157A1E}](https://github.com/user-attachments/assets/cc59dc2f-832d-4c8a-bdd1-d60919ab6ba5)


# 1.2 Modelo de Processo To Be
![{F2F9D8BA-8735-4693-B254-D20ED5BDF220}](https://github.com/user-attachments/assets/0ade8229-2e35-4654-abb2-2339153f52eb)

# 1.3 Diagrama de Casos de uso
![Diagramacaso drawio](https://github.com/user-attachments/assets/cf05a1d0-a4c6-4741-ac8e-ba219a38dd39)
