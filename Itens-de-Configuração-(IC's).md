# 1. Lista dos IC's

## 📄 Documentação

* Modelo de Negócio (Canvas)
* Casos de Uso
* Modelo de Processo As-Is
* Modelo de Processo To-Be
* Documentação Técnica (estrutura dos módulos, API, etc.)
* Manual do Usuário

## 💻 Scripts

* Código-fonte do Projeto (lógica do FitAI)
* Serviço da API (ex: envio do plano personalizado)
* Scripts de Treinamento de Modelo
* Scripts do processamento de Dados

## 📦 Dependências Externas

* requirements.txt (Python)
* Versão dos modelos pré-treinados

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
* 〖 Plano de Gestão de Configuração de Software - GCS 〗-> Organização padrão do projeto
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