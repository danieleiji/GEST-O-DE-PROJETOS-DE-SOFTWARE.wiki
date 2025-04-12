---
### 1. Riscos Identificados

Os riscos foram categorizados em Pessoas, Projeto e Tecnologia, conforme identificados anteriormente e refinados com base no contexto do projeto FitAI.

*   **Pessoas:**
    *   **P1:** Indisponibilidade ou demora dos profissionais da saúde para validação dos planos gerados pela IA.
    *   **P2:** Falta de experiência aprofundada da equipe com a API específica do ChatGPT ou tecnologias de IA generativa similares, impactando a qualidade ou prazo da integração.
    *   **P3:** Baixa adesão, engajamento ou alta taxa de abandono (retenção) dos usuários finais ao aplicativo após o lançamento.
*   **Projeto:**
    *   **J1:** Recursos financeiros insuficientes para completar todas as fases do desenvolvimento, lançamento e operação inicial.
    *   **J2:** Mudanças futuras em legislações ou regulamentações sobre o uso de Inteligência Artificial na área da saúde ou proteção de dados do usuário.
    *   **J3:** Aumento não controlado do escopo, com adição de funcionalidades não planejadas inicialmente, impactando prazo e custo.
*   **Tecnologia:**
    *   **T1:** Indisponibilidade, instabilidade ou mudanças significativas (breaking changes) na API do ChatGPT, da qual o sistema depende.
    *   **T2:** Problemas de incompatibilidade ou performance em uma gama muito ampla de dispositivos móveis (versões de Android/iOS, hardware específico).
    *   **T3:** Sobrecarga da infraestrutura (servidores, banco de dados) devido a um número de usuários simultâneos ou requisições à IA maior que o esperado ou planejado.

### 2. Tabela de Avaliação de Riscos

A tabela avalia a Probabilidade (Baixa, Média, Alta), o Impacto (Baixo, Médio, Alto) caso o risco ocorra, e a Importância resultante (calculada conforme matriz de exemplo: Alto\*Alto=Alta, Alto\*Médio=Alta, Médio\*Médio=Média, etc., ajustada pela criticidade).

| ID    | Risco                                                              | Probabilidade | Impacto | Importância |
| :---- | :----------------------------------------------------------------- | :------------ | :------ | :---------- |
| **P1** | Indisponibilidade/Demora dos profissionais da saúde para validação. | Média         | Alta    | **Alta**    |
| **P2** | Falta de experiência da equipe com API ChatGPT ou similar.          | Média         | Média   | Média       |
| **P3** | Baixa adesão/retenção de usuários ao aplicativo.                    | Baixa          | Alta    | Média      |
| **J1** | Recursos financeiros insuficientes para completar desenvolvimento.  | Baixa         | Alta    | Média       |
| **J2** | Alteração nas legislações sobre uso de IA na saúde.                 | Baixa         | Alta    | Média       |
| **J3** | Aumento não controlado do escopo.                                   | Média         | Média   | Média       |
| **T1** | Indisponibilidade ou instabilidade da API do ChatGPT.               | Média         | Alta    | **Alta**    |
| **T2** | Incompatibilidade com dispositivos móveis diversos/antigos.         | Média         | Média   | Média       |
| **T3** | Sobrecarga do servidor (alto tráfego ou requisições IA).            | Média         | Alta    | **Alta**    |

### 3. Planos de Mitigação (Prevenção/Redução) e Contingência (Alteração)

A seguir, são detalhadas as ações para os riscos de importância **Alta** e **Média**.

---

#### Mitigação

| Risco    | Descrição | Ação de Mitigação (probabilidade)|
| :---- | :----------------------------------------------------------------- | :------------ |
| **P1** | Indisponibilidade/Demora dos profissionais da saúde para validação. | * Implementar um sistema de notificação e lembretes para validações pendentes. <br> * Criar um pool diversificado de profissionais validadores para não depender de poucos indivíduos. <br> * Estabelecer acordos formais (SLAs) com os profissionais de saúde definindo prazos de resposta. |
| **P2** | Falta de experiência da equipe com API ChatGPT ou similar.          | * Investir em treinamento específico para a equipe sobre a API do ChatGPT e boas práticas de IA. <br> * Realizar Provas de Conceito (PoCs) focadas na integração para identificar desafios cedo. <br> * Contratar consultoria especializada para revisões de código ou orientação inicial. <br> * Documentar extensivamente o processo de integração e as soluções encontradas.|
| **P3** | Baixa adesão/retenção de usuários ao aplicativo.                    | * Realizar pesquisa de mercado e validação com usuários-alvo antes e durante o desenvolvimento. <br> * Focar intensamente na Experiência do Usuário (UX) e Interface do Usuário (UI), tornando o app intuitivo e agradável. <br> * Desenvolver um plano de marketing e comunicação focado nos benefícios claros do app. <br> * Realizar testes beta com usuários reais para coletar feedback antes do lançamento massivo. |
| **J1** | Recursos financeiros insuficientes para completar desenvolvimento.  | * Monitorar os custos do projeto rigorosamente. <br> * Buscar possíveis patrocínios relacionados a área da saúde. <br> * Verificar viabilidade da utilização de incentivos públicos.|
| **J2** | Alteração nas legislações sobre uso de IA na saúde.                 |  * Consultar especialistas jurídicos em privacidade de dados (LGPD) e regulamentação de saúde/IA. <br> * Projetar o sistema com flexibilidade para se adaptar a novas exigências (ex: granularidade no consentimento do usuário). <br> * Manter-se atualizado sobre discussões e projetos de lei relevantes. <br> * Documentar todas as práticas de tratamento de dados e conformidade. |
| **J3** | Aumento não controlado do escopo.                     | * Implementar um processo formal de controle de mudanças. <br> * Comunicar claramente aos stakeholders o impacto de novas solicitações no prazo e custo. <br> * Realizar reuniões regulares de alinhamento de escopo. |
| **T1** | Indisponibilidade ou instabilidade da API do ChatGPT.               | * Monitorar continuamente o status da API do ChatGPT. <br> * Implementar mecanismos de retry (tentar novamente) com backoff exponencial para requisições falhas. <br> * Desenvolver o sistema para lidar com falhas da API (ex: exibir mensagens informativas ao usuário, não travar o app). <br> * Implementar caching de respostas da IA para dados de usuário que não mudam frequentemente (com cuidado para não fornecer informação desatualizada).|
| **T2** | Incompatibilidade com dispositivos móveis diversos/antigos.         | * Considerar o desenvolvimento de uma versão Web (PWA) como alternativa para usuários com dispositivos não suportados. <br> * Utilizar frameworks de desenvolvimento cross-platform maduros (React Native, Flutter) que ajudam a mitigar problemas de compatibilidade. <br> * Realizar testes abrangentes em uma variedade de dispositivos físicos e emuladores. |
| **T3** | Sobrecarga do servidor (alto tráfego ou requisições IA).            | * Realizar testes de carga e estresse para identificar gargalos antes do lançamento. <br> * Otimizar consultas ao banco de dados e o código da aplicação para performance. <br> * Implementar estratégias de caching em diferentes níveis (aplicação, banco de dados, CDN). <br> * Monitorar continuamente a performance da infraestrutura. |

#### Contingência

| Risco    | Descrição | Ação de Contingência|
| :---- | :----------------------------------------------------------------- | :------------ |
| **P1** | Indisponibilidade/Demora dos profissionais da saúde para validação. |* Comunicar proativamente aos usuários sobre possíveis atrasos na validação em períodos críticos. <br> * Implementar um sistema de "validação preliminar" automatizada com regras básicas, deixando claro ao usuário que a validação final profissional está pendente. |
| **P2** | Falta de experiência da equipe com API ChatGPT ou similar.          | * Alocar mais tempo no cronograma para as tarefas de integração com a IA. <br> * Contratar equipe terceira para avanço do projeto. |
| **P3** | Baixa adesão/retenção de usuários ao aplicativo.                    | * Analisar métricas de uso e feedback de forma contínua para identificar pontos de atrito. <br> * Implementar rapidamente melhorias e novas funcionalidades com base no feedback dos usuários ativos. <br> * Criar programas de engajamento (gamificação, desafios, conteúdo exclusivo). |
| **J1** | Recursos financeiros insuficientes para completar desenvolvimento.  | * Buscar investimento adicional ou financiamento emergencial. <br> * Reduzir o escopo do projeto focando no Produto Mínimo Viável (MVP) essencial. <br> * Otimizar custos operacionais (infraestrutura, ferramentas). |
| **J2** | Alteração nas legislações sobre uso de IA na saúde.                 | * Ajustar as funcionalidades e políticas de privacidade do aplicativo para garantir a conformidade. <br> * Se necessário, suspender temporariamente funcionalidades específicas até a adequação. |
| **J3** | Aumento não controlado do escopo.                                   | * Avaliar cada solicitação de mudança em relação aos objetivos do projeto e impacto no cronograma/orçamento. <br> * Priorizar a nova funcionalidade removendo outra de menor valor ou ajustar prazo/custo. <br>* Manter o foco no MVP se os recursos ficarem apertados. | 
| **T1** | Indisponibilidade ou instabilidade da API do ChatGPT.               | * Comunicar aos usuários sobre a instabilidade e o impacto nas funcionalidades. <br> * Utilizar uma API de backup ligada a uma outra IA |
| **T2** | Incompatibilidade com dispositivos móveis diversos/antigos.         | * Priorizar a correção de bugs de compatibilidade com base no número de usuários afetados e na popularidade dos dispositivos. <br> * Oferecer canais de suporte para que usuários reportem problemas em dispositivos específicos. |
| **T3** | Sobrecarga do servidor (alto tráfego ou requisições IA).            | * Implementar rate limiting (limitação de requisições por usuário/IP) para proteger a API e os recursos de IA. <br> * Comunicar aos usuários sobre possíveis lentidões ou instabilidades temporárias. <br> * Desativar temporariamente funcionalidades não essenciais e muito custosas em termos de recursos.|
