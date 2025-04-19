| UC | Tipo de interação | Regras de negócio | Entidades | Tipo de manipulação | Total de PNAs | Coeficientes | PA | DA | PUC |
|----|:-----------------:|:-----------------:|:---------:|:-------------------:|:-------------:|:------------:|:--:|:--:|:---:|
| UC-01: Realizar login |3|1|1|3|6|1|6|18|3|
| UC-02: Enviar dados pessoais |4|1|2|3|10|1|10|18|5|
| UC-03: Criação do planejamento personalizado
| UC-04: Validação do planejamento personalizado |4|1|2|4|11|1|11|18|5,5|
| UC-05: Visualização do planejamento personalizado |3|1|2|3|9|1|9|18|4,5|

**Total PUC = 3 + 5 + 5,5 + 4,5 = 18** <br>
**Esforço (horas) = 18 PUC * 20 horas = 360 horas** <br>
**Dias Trabalhados = 360 horas / (4 pessoas * 8 horas/dia) = 11,25 dias ≈ 12 dias** <br>
**Dias Trabalhados + Riscos = 12 dias + 20% ≈ 15 dias** <br>

## Custo
Custo total = 15 dias * 8 horas * 4 recursos * R$70,00 = R$33.600,00

## 📌 Detalhamento dos Casos de Uso

* **UC-01: Realizar login**
  * **Tipo de interação:** Complexa (Um usuário interagindo através de interface gráfica)
  * **Regras de negócio:**
    * RN01 – O usuário final só poderá criar um plano personalizado após ter realizado o login.
  * **Entidades:** Usuário Final
  * **Tipo de manipulação:** Ler, Criar

* **UC-02: Enviar dados pessoais**
  * **Tipo de interação:** Complexa e Simples (Um usuário interagindo através de interface gráfica e API Chat GPT)
  * **Regras de negócio:**
    * RN06 – O chat de interação iniciará a conversa para geração do plano personalizado informando quais os dados que o mesmo precisa e ficará disponível para um bate-papo em linguagem natural.
  * **Entidades:** Usuário Final, Dados Pessoais
  * **Tipo de manipulação:** Ler, Criar

* **UC-03: Criação do planejamento personalizado**
  * **Tipo de interação:** Complexa e Simples (Um usuário interagindo através de interface gráfica e API Chat GPT)
  * **Regras de negócio:**
     * RN03 – O histórico dos planos personalizados deve ficar armazenado por até 6 meses para serem utilizados como base para o Chat GPT.
     * RN05 – O plano personalizado deve conter as seguintes páginas com seus respectivos atributos:
       * **Dados Pessoais:** Nome, Idade, Sexo, Altura (cm), Peso atual (kg), Peso ideal (kg), IMC, Objetivo (ex: Emagrecer, ganhar massa), Nível de atividade física (ex: moderado, intenso), Tempo disponível por dia, Frequência semanal de treino, Preferência de horário, Restrição alimentar, Condições de saúde.
       * **Plano Alimentar:** Tabela com as seguintes colunas: Refeição, Horário, Alimento, Quantidade.
       * **Plano de Exercícios:** Tabela com as seguintes colunas: Dia, Grupo Muscular, Exercício, Série, Repetições, Carga (kg), Descanso (s), Duração (min).
  * **Entidades:** Dados Pessoais, Plano Personalizado
  * **Tipo de manipulação:** Ler, Criar

* **UC-04: Validação do planejamento personalizado**
  * **Tipo de interação:** Complexa e Simples (Um usuário interagindo através de interface gráfica e API Chat GPT)
  * **Regras de negócio:**
    * RN02 – O plano personalizado deve ser revisado por um profissional da saúde.
  * **Entidades:** Plano Personalizado, Profissional da Saúde
  * **Tipo de manipulação:** Ler, Atualizar

* **UC-05: Visualização do planejamento personalizado**
  * **Tipo de interação:** Complexa (Um usuário interagindo através de interface gráfica)
  * **Regras de negócio:**
    * RN05 – O plano personalizado deve conter as seguintes páginas com seus respectivos atributos:
      * **Dados Pessoais:** Nome, Idade, Sexo, Altura (cm), Peso atual (kg), Peso ideal (kg), IMC, Objetivo (ex: Emagrecer, ganhar massa), Nível de atividade física (ex: moderado, intenso), Tempo disponível por dia, Frequência semanal de treino, Preferência de horário, Restrição alimentar, Condições de saúde.
      * **Plano Alimentar:** Tabela com as seguintes colunas: Refeição, Horário, Alimento, Quantidade.
      * **Plano de Exercícios:** Tabela com as seguintes colunas: Dia, Grupo Muscular, Exercício, Série, Repetições, Carga (kg), Descanso (s), Duração (min).
    * RN04 – O histórico dos planos personalizados gerados devem ficar disponíveis para a visualização do usuário final durante 6 meses.
  * **Entidades:** Usuário Final, Plano Personalizado
  * **Tipo de manipulação:** Atualizar

