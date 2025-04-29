# Objetivo do Documento

Este documento tem como objetivo apresentar os resultados da fase de análise do projeto de desenvolvimento de um aplicativo orientado a serviços, que integra inteligência artificial, por meio da API do ChatGPT, para oferecer aos usuários planos personalizados de dieta e exercícios físicos. Durante esta fase, serão definidos os serviços candidatos que irão compor a arquitetura do sistema, com base nas necessidades funcionais e não funcionais identificadas até o momento.

# Definição de Serviços Candidatos

## Identificação de Operações Candidatas

| Operação Candidata           | Modelo To Be                          | Casos de Uso                           |
| :--------------------------- | :------------------------------------ | :------------------------------------- |
| Verificar login              | Verificar login                       | UC-02 Realizar Login                   |
| Criar Login                  | Criar login                           | UC-02 Realizar Login                   |
| Informar login               | Informar login existente              | UC-02 Realizar Login                   |
| Informar Criado              | Informar que login já foi criado      | UC-02 Realizar Login                   |
| Enviar dados ao ChatGPT      | Enviar dados para o ChatGPT           | UC-03 Enviar dados pessoais            |
| Receber plano do ChatGPT     | Gerar resultado do planejamento personalizado | UC-03 Enviar dados pessoais            |
| Atualizar plano              | Atualizar plano personalizado         | UC-04 Criação do planejamento personalizado. |
| Solicitação de dados         |                                       | UC-01 Realizar Cadastro                |
| Valida informações           |                                       | UC-01 Realizar Cadastro                |
| Solicitação de dados         |                                       | UC-02 Realizar Login                   |
| Validação de dados(Validar)  |                                       | UC-03 Enviar dados pessoais            |
| Informa sucesso              |                                       | UC-03 Enviar dados pessoais            |
| Recuperar dados(criarPerfil) |                                       | UC-04 Criação do planejamento personalizado. |
| Armazenar plano              |                                       | UC-04 Criação do planejamento personalizado. |
| Exibir plano                 |                                       | UC-05 Validação do planejamento personalizado. |
| Informar Plano               |                                       | UC-06 Visualizar planejamento personalizado. |

## Serviços Candidatos Identificados

**Serviço: Autenticação (utility)**

*   `verificarLogin()`
*   `criarLogin()`

**Serviço: Perfil (Entidade)**

*   `criarPerfil()`

**Serviço: PlanejamentoPersonalizado (tarefa)**

*   `gerarPlano()`
*   `enviarDados()`
*   `receberPlano()`
*   `armazenarPlano()`

**Serviço: AnalisarPlano (tarefa)**

*   `exibirPlano()`

**Serviço: Notificar (Utility)**

*   `informarLogin()`
*   `informarCriado()`
*   `informaSucesso()`
*   `informarPlano()`

**Serviço: Validar (Utility)**

*   `validar()`

## Camada de Serviços

<!-- Espaço reservado para Camada de Serviços -->

## Análise de Gaps

| Serviço candidato         | Operação candidata       | Cenário de reuso |
| :------------------------ | :----------------------- | :--------------- |
| Autenticação              | VerificarLogin           | Desenvolvimento  |
| Autenticação              | CriarLogin               | Desenvolvimento  |
| Autenticação              | InformarLoginExistente   | Desenvolvimento  |
| PlanejamentoPersonalizado | EnviarDadosIA            | Desenvolvimento  |
| PlanejamentoPersonalizado | GerarPlano               | Desenvolvimento  |