# 1. Lista dos IC's

## 📄 Documentação

| IC's | Justificativa |
|:----:|:-------------|
| Modelo de Negócio (Canvas)  | É um artefato estratégico que guia todas as decisões do projeto. Mudanças nesse modelo impactam diretamente os requisitos e o escopo. Deve ser controlado para garantir alinhamento entre equipe técnica e objetivos de negócio. |
| Casos de Uso   | Define as funcionalidades do sistema e serve de base para o desenvolvimento e testes. Qualquer alteração precisa ser registrada, pois afeta o comportamento esperado da aplicação. |
| Modelo de Processo As-Is | Representa o estado atual do processo do cliente. É essencial manter sob controle para comparar com o processo futuro (To-Be) e avaliar os ganhos gerados pela solução. |
| Modelo de Processo To-Be | Guia o desenvolvimento da solução com base no processo desejado. Mudanças nesse modelo impactam diretamente na implementação. Por isso, deve ser versionado e validado com os stakeholders. |
| Documentação Técnica (estrutura dos módulos, API, etc.) |  É a base para manutenção, evolução e integração da solução. Deve ser controlada para garantir que o sistema possa ser compreendido e reproduzido por outros desenvolvedores no futuro. |

## 💻 Scripts

| IC's | Justificativa |
|:----:|:-------------|
| Código-fonte do Projeto (lógica do FitAI)  | É o principal produto técnico do projeto. Deve ser rigidamente versionado e controlado para garantir integridade, rastreabilidade de mudanças e possibilidade de rollback em caso de erros. |
| Scripts de Treinamento de Modelo | Reproduzem o comportamento da inteligência do sistema (IA). Alterações nesses scripts impactam diretamente os resultados dos modelos. Controle é essencial para garantir reprodutibilidade e confiabilidade. |
| Scripts do processamento de Dados | São responsáveis pela preparação dos dados utilizados nos modelos. Qualquer erro ou alteração pode comprometer a qualidade do sistema. O controle garante consistência nos dados de entrada. |

## 📦 Dependências Externas

| IC's | Justificativa |
|:----:|:-------------|
| requirements.txt (Python)  |  Define o ambiente de execução do projeto. Sem esse controle, o sistema pode funcionar de forma diferente em máquinas distintas, comprometendo a estabilidade e a reprodutibilidade. |
| Versão dos modelos pré-treinados | O comportamento da IA depende diretamente desses modelos. Versionar e controlar permite rastrear quais resultados estão associados a quais versões, garantindo confiabilidade nas entregas. |

# 2. Diretrizes para identificação dos IC's
📂 Categorias e Prefixos Oficiais

| Categoria | Prefixo | Status |
|:---------:|:-------:|:------:|
| Documentação  | DOC | Documentos do projeto, requisitos, manuais, modelos de processo |
| Scripts   | SCR | Scripts do código-fonte, API, processamento de dados, etc. |
| Dependências | DEP | Arquivos que descrevem ou integram dependências externas |

# 3. Regras para organização dos IC's

## 📄 Documentação
### Pasta do projeto
* Formato padrão: Markdown (WIKI) e PDF (Pastas do projeto)
* Versionamento: Utilizar controle de versões claro (ex: v1.0.0, v1.1.0)
* Armazenamento: Adicionar na pasta 'DOC' disponibilizada no diretório do GitHub, seguido pelo padrão para cada IC (ex: Modelo de Negócio, Casos de Uso...)
* Nomenclatura: nome_documento_vX.X.X.ext

### WIKI
* 〖 Home 〗-> Descrição do Projeto
* 〖 CANVAS de Projeto 〗-> Modelo Canvas 
* 〖 Itens de configuração (IC's) 〗-> Organização padrão do projeto

* 〖 Backlog 〗
* 〖 PUC 〗
* 〖 Analise de Riscos 〗
* 〖 Quadro Kanban 〗
Modelo de Processo de Negócio As Is/toBe
Casos de Uso

* 〖 Planejamento de Projeto 〗-> PUC, Backlog e análise de riscos.
* 〖 Fase de Modelagem 〗-> Modelo As Is/toBe, casos de uso, regras de negócio e requisitos.

* Versão final deve ficar disponível na WIKI do repositório.

## 💻 Scripts

* Diretórios separados: Organizar por tipo: src/...

## 📦 Dependências Externas

* Modelos pré-treinados devem seguir controle de versões (ex: v1.0.0, v1.1.0).
* Diretórios separados: Organizar por tipo: DEP/modelos/.

# 4. Regras para o controle de mudanças
* Cada alteração feita no código é registrada como um commit.
* O número da versão do IC deve ser atualizado.

| versão | Descrição |
|:---------:|:-------:|
|v1.0.0 | Versão inicial de um IC.|
|v1.1.0 | Pequena melhoria ou adição de funcionalidade.|
|v1.1.1 | Correção de erro sem alteração funcional.|