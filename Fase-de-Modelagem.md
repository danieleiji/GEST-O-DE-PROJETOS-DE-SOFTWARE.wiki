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
![image](https://github.com/user-attachments/assets/7556701e-feb4-49a0-81f2-bd82266fe4d5)


# 1.2 Modelo de Processo To Be
![{F2F9D8BA-8735-4693-B254-D20ED5BDF220}](https://github.com/user-attachments/assets/0ade8229-2e35-4654-abb2-2339153f52eb)
![image](https://github.com/user-attachments/assets/3aaf2f65-a6fc-4e65-8c79-17bdecb16574)

## 1.2.1 Detalhamento dos processos.
![image](https://github.com/user-attachments/assets/f615fedf-9d2c-4678-846b-1c9f0785bdbc)

![image](https://github.com/user-attachments/assets/7ec86efa-1e3e-4eab-9f31-e160465e215b)

![image](https://github.com/user-attachments/assets/fb7b4235-894e-496a-ad31-bfed86cf7d73)

![image](https://github.com/user-attachments/assets/cb57bc72-e3fc-407b-8854-ed6832c08386)

![image](https://github.com/user-attachments/assets/f440343a-5085-45a2-8935-91b3376f9047)

![image](https://github.com/user-attachments/assets/45bb5fd4-dbc2-4dda-a055-f517a8456af5)

![image](https://github.com/user-attachments/assets/7b12f771-7f91-44bb-900c-4f8b0f99aff6)

# 1.3 Diagrama de Casos de uso
tinha que ter uma linha entre o uc 2 e o 3 
![image](https://github.com/user-attachments/assets/e2ca5b82-ec6b-47c8-933a-6851a5b8271b)

## 1.3.1 Especificação dos casos de uso
![image](https://github.com/user-attachments/assets/816b6a5d-c676-4488-a7f9-ff8986f8bb54)

![image](https://github.com/user-attachments/assets/b25541c3-399f-4dae-96e9-745da96c8c42)

![image](https://github.com/user-attachments/assets/dabf31de-67d6-4f14-8b63-60981602ed4b)

![image](https://github.com/user-attachments/assets/11aa4558-91f1-478f-9744-191d2c4e5501)

# 1.4 Especificação das regras de negócio.
* RN01 – O usuário final só poderá criar um plano personalizado após ter realizado o login.
* RN02 – O planejamento personalizado deve ser revisado por um profissional da saúde.
* RN03 – O histórico dos planos personalizados deve ficar armazenado por até 6 meses para serem utilizados como base para o Chat GPT.
* RN04 – O nível de dificuldade dos treinos deve ser ajustado de acordo com a experiência do usuário.
* RN05 - O plano de treino e dieta deve ser personalizado com base nos objetivos informados pelo usuário (ex: perda de peso, ganho de massa muscular, manutenção).

# 1.5 Especificação de Requisitos não funcionais 
* RNF01 - O aplicativo deve garantir que os dados do usuário sejam tratados de forma segura e conforme normas de proteção de dados.
* RNF02 - O tempo de resposta da IA para gerar um plano personalizado não deve exceder 10 segundos.
* RNF03 - Toda comunicação entre o app e os servidores deve ser criptografada.
* RNF04 - O app deve estar disponível nos idiomas português, inglês e espanhol.
* RNF05 - O aplicativo deve ser compatível com Android e iOS.
* RNF06 - O aplicativo deve suportar pelo menos 1.000 usuários simultâneos sem degradação no desempenho.



