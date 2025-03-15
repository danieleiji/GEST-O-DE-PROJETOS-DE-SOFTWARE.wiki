# 1 História do usuário
# Épico: Onboarding e Personalização de Planos FitAI

## Funcionalidade: Criação de Conta (História de Usuário 1)
  **Prioridade:** Alta

  **Cenário:** Criação de conta com sucesso

    **Dado** que o usuário é novo no aplicativo FitAI
    **E** está na tela de início
    **Quando** o usuário seleciona a opção "Cadastre-se"
    **Então** o aplicativo exibe um formulário solicitando:
      *  Nome completo
      *  CPF (com validação de formato)
      *  E-mail (com validação de formato)
    **E** o usuário preenche todos os campos corretamente
    **E** o usuário clica em "Criar Conta"
    **Então** o aplicativo verifica se já existe uma conta com o mesmo CPF ou e-mail
    **E** se não houver conta existente
    **Então** o aplicativo cria a nova conta
    **E** exibe uma mensagem de sucesso
    **E** oferece ao usuário prosseguir para "detalhamento do processo"
    **E** se o usuário clicar em prosseguir
    **Então** ele será direcionado para tela de detalhamento

  **Cenário:** Criação de conta com dados inválidos

    **Dado** que o usuário está na tela de cadastro
    **Quando** o usuário preenche o formulário com dados inválidos (ex: CPF inválido, e-mail sem "@")
    **E** clica em "Criar Conta"
    **Então** o aplicativo exibe mensagens de erro para os campos inválidos
    **E** a conta não é criada
    **E** permanece na tela de cadastro

   **Cenário:** Criação de conta com CPF ou e-mail já existente

    **Dado** que o usuário está na tela de cadastro
    **Quando** o usuário preenche o formulário com um CPF ou e-mail já cadastrado
    **E** clica em "Criar Conta"
    **Então** o aplicativo verifica a existência da conta
    **E** exibe uma mensagem informando que o CPF ou e-mail já está em uso
    **E** a conta não é criada
    **E** permanece na tela atual


## Funcionalidade: Inserção de Dados Físicos e Objetivo (História de Usuário 2)
  **Prioridade:** Alta

  **Cenário:** Inserção de dados com sucesso

    **Dado** que o usuário está logado no aplicativo
    **E** acessa a tela de perfil ou configuração inicial
    **Quando** o usuário preenche os campos:
      *  Peso (em kg, com validação numérica)
      *  Altura (em metros, com validação numérica)
      *  Objetivo (selecionando uma opção entre "Emagrecimento", "Ganho de Massa Muscular", "Manutenção")
    **E** clica em "Salvar"
    **Então** o aplicativo valida os dados
    **E** armazena as informações no perfil do usuário
    **E** exibe uma mensagem de confirmação

  **Cenário:** Inserção de dados com campos inválidos

    **Dado** que o usuário está na tela de inserção de dados
    **Quando** o usuário deixa campos em branco ou insere valores inválidos (ex: texto no campo de peso)
    **E** clica em "Salvar"
    **Então** o aplicativo exibe mensagens de erro para os campos inválidos
    **E** os dados não são salvos

## Funcionalidade: Geração de Plano de Dieta (História de Usuário 3)
   **Prioridade:** Alta

  **Cenário:** Geração de plano de dieta

    **Dado** que o usuário inseriu seus dados (peso, altura, objetivo)
    **Quando** o usuário acessa a seção de "Dieta" ou equivalente
    **Então** o aplicativo gera automaticamente um plano de dieta personalizado, mostrando:
      *  Quantidade de calorias diárias recomendadas
      *  Divisão de macronutrientes (proteínas, carboidratos, gorduras)
      *  Exemplos de refeições para cada dia, ajustadas ao objetivo do usuário

## Funcionalidade: Verificação de Resultados por Profissional (História de Usuário 4)
  **Prioridade:** Média

  **Cenário:** Acesso e análise de dados do paciente

    **Dado** que o profissional de saúde está logado no aplicativo com credenciais válidas
    **E** o paciente está sob seu acompanhamento
    **Quando** o profissional seleciona o perfil do paciente
    **Então** o aplicativo exibe:
      *  Dados do paciente (peso, altura, objetivo)
      *  Histórico de progresso (se houver)
      *  Planos de dieta e treino gerados
      *  Ajustes feitos pelo paciente
    **E** o profissional pode visualizar gráficos de evolução
    **E** Se houver necessidade, sugere alterações ao plano, via interface.
    **E** o sistema Notifica o paciente da sugestão.
# 1.1 Modelo de Processo As Is
![{AE590B9B-AE38-4B3E-A3EC-39506E13DE89}](https://github.com/user-attachments/assets/4487b1bf-ac31-433e-8317-fb4d91475356)
![{1E7ABC85-EE87-41B8-9050-29DA3D157A1E}](https://github.com/user-attachments/assets/cc59dc2f-832d-4c8a-bdd1-d60919ab6ba5)


# 1.2 Modelo de Processo To Be
![{F2F9D8BA-8735-4693-B254-D20ED5BDF220}](https://github.com/user-attachments/assets/0ade8229-2e35-4654-abb2-2339153f52eb)

# 1.3 Diagrama de Casos de uso
![Diagramacaso drawio](https://github.com/user-attachments/assets/cf05a1d0-a4c6-4741-ac8e-ba219a38dd39)
