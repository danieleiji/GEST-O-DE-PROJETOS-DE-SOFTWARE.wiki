# Especificação de Casos de Uso

## UC-01: Cadastrar Login
**Tipo de interação:** Complexa e média (interação do usuário final com interface gráfica e banco de dados)

**Regras de Negócio:**
1. Usuário deve fornecer dados pessoais válidos
2. Sistema deve validar a unicidade do email/username
3. Senha deve seguir padrões de segurança estabelecidos

**Entidades:** Usuário Final, Credenciais

**Tipo de manipulação:** Criação de novo registro de usuário no sistema

## UC-02: Realizar Login
**Tipo de interação:** Simples e rápida (interação do usuário com interface gráfica e autenticação)

**Regras de Negócio:**
1. Usuário deve estar previamente cadastrado na base de dados
2. Credenciais fornecidas devem ser validadas pelo sistema
3. Sistema deve registrar data/hora do acesso

**Entidades:** Usuário Final, Credenciais

**Tipo de manipulação:** Autenticação e acesso ao sistema

## UC-03: Enviar dados pessoais
**Tipo de interação:** Complexa e média (interação do usuário final com interface gráfica e banco de dados)

**Regras de Negócio:**
1. Usuário deve estar autenticado no sistema
2. Dados sensíveis devem ser transmitidos de forma segura
3. Sistema deve validar consistência dos dados fornecidos

**Entidades:** Usuário Final, Dados Pessoais

**Tipo de manipulação:** Criação/atualização de informações do usuário no sistema

## UC-04: Criação do planejamento personalizado
**Tipo de interação:** Complexa e demorada (interação do profissional da saúde com algoritmos de planejamento e banco de dados)

**Regras de Negócio:**
1. Profissional da saúde deve estar autenticado no sistema
2. Dados do usuário devem estar completos e disponíveis
3. Chat GPT deve ter acesso às informações necessárias
4. Deve considerar as preferências e necessidades específicas do usuário

**Entidades:** Profissional da Saúde, Chat GPT, Usuário Final, Plano Personalizado

**Tipo de manipulação:** Criação de plano personalizado baseado nos dados do usuário

## UC-05: Validação do planejamento personalizado
**Tipo de interação:** Complexa e média (interação do profissional da saúde com interface gráfica e plano gerado)

**Regras de Negócio:**
1. Profissional da saúde deve estar autenticado no sistema
2. Plano personalizado deve estar previamente criado
3. Profissional deve avaliar a adequação do plano às necessidades do usuário
4. Feedback deve ser registrado no sistema

**Entidades:** Profissional da Saúde, Plano Personalizado

**Tipo de manipulação:** Avaliação e aprovação/rejeição do plano personalizado