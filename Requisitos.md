# Requisitos do Sistema

O backlog do produto foi estruturado com **8 histórias de usuário funcionais (`US01` a `US08`)**, além de uma história inicial de organização e planejamento (`SCRUM-2`) e tarefas preparatórias da Sprint 1. Todas as histórias foram planejadas no Jira, quebradas em subtarefas com estimativa em Story Points e efetivamente implementadas e testadas.

---

## 1. Histórias de Usuário (Requisitos Funcionais)

| Código | História de Usuário | Sprint | Pontos | Status de Entrega |
| :--- | :--- | :---: | :---: | :---: |
| **US01** | Cadastrar equipamentos | `s2` | 5 | **Entregue** |
| **US02** | Cadastrar pessoas | `s2` | 5 | **Entregue** |
| **US03** | Consultar equipamentos disponíveis | `s2` | 3 | **Entregue** |
| **US04** | Registrar empréstimo | `s3` | 8 | **Entregue** |
| **US05** | Registrar devolução | `s3` | 5 | **Entregue** |
| **US06** | Consultar empréstimos em andamento | `s3` | 3 | **Entregue** |
| **US07** | Identificar empréstimos atrasados | `s4` | 3 | **Entregue** |
| **US08** | Consultar histórico de empréstimos | `s4` | 5 | **Entregue** |

### Detalhamento e Critérios de Aceitação

#### US01 — Cadastrar equipamentos (`SCRUM-6` · 5 pts · Entregue)
* **Descrição:** Como responsável pelo laboratório, quero cadastrar os equipamentos para controlar os materiais que podem ser emprestados.
* **Critérios de aceitação:**
  * Informar nome, código de identificação e descrição (opcional).
  * Impedir códigos duplicados (com normalização de espaços e maiúsculas).
  * Mostrar o equipamento salvo na consulta.

#### US02 — Cadastrar pessoas (`SCRUM-7` · 5 pts · Entregue)
* **Descrição:** Como responsável pelo laboratório, quero cadastrar as pessoas que podem pegar equipamentos emprestados para identificar os responsáveis pelas retiradas.
* **Critérios de aceitação:**
  * Informar nome, matrícula/identificador e contato.
  * Impedir identificadores duplicados (com normalização).
  * Disponibilizar a pessoa para seleção no empréstimo.

#### US03 — Consultar equipamentos disponíveis (`SCRUM-8` · 3 pts · Entregue)
* **Descrição:** Como responsável pelo laboratório, quero consultar os equipamentos disponíveis para saber quais materiais podem ser emprestados.
* **Critérios de aceitação:**
  * Listar nome, código, descrição e situação (`Disponível` / `Emprestado`).
  * Pesquisar por nome ou código.
  * Diferenciar e filtrar disponíveis e emprestados.

#### US04 — Registrar empréstimo (`SCRUM-9` · 8 pts · Entregue)
* **Descrição:** Como responsável pelo laboratório, quero registrar o empréstimo de um equipamento para saber quem retirou o item e quando deverá devolvê-lo.
* **Critérios de aceitação:**
  * Selecionar uma pessoa cadastrada e um equipamento disponível.
  * Registrar data de retirada e prazo de devolução (`prazo >= retirada`).
  * Impedir novo empréstimo de equipamento que ainda não foi devolvido.

#### US05 — Registrar devolução (`SCRUM-10` · 5 pts · Entregue)
* **Descrição:** Como responsável pelo laboratório, quero registrar a devolução para atualizar a disponibilidade do equipamento.
* **Critérios de aceitação:**
  * Selecionar empréstimo em aberto e informar data da devolução (`devolução >= retirada`).
  * Disponibilizar novamente o equipamento (`disponivel = True`).
  * Manter o registro do empréstimo salvo no histórico.

#### US06 — Consultar empréstimos em andamento (`SCRUM-11` · 3 pts · Entregue)
* **Descrição:** Como responsável pelo laboratório, quero consultar os empréstimos em andamento para acompanhar os equipamentos que ainda não foram devolvidos.
* **Critérios de aceitação:**
  * Mostrar equipamento, pessoa, data de retirada e prazo.
  * Exibir somente empréstimos sem data de devolução.
  * Permitir pesquisa por pessoa ou equipamento.

#### US07 — Identificar empréstimos atrasados (`SCRUM-12` · 3 pts · Entregue)
* **Descrição:** Como responsável pelo laboratório, quero identificar os empréstimos atrasados para verificar quais equipamentos precisam ser devolvidos.
* **Critérios de aceitação:**
  * Considerar atrasado apenas o empréstimo sem devolução cujo prazo já passou (`prazo < hoje`, não considerando prazo de hoje como atrasado).
  * Mostrar responsável, contato, equipamento, prazo vencido e dias em atraso.
  * Retirar da lista de atrasados após registrar a devolução.

#### US08 — Consultar histórico de empréstimos (`SCRUM-13` · 5 pts · Entregue)
* **Descrição:** Como responsável pelo laboratório, quero consultar o histórico de empréstimos para acompanhar a utilização dos equipamentos.
* **Critérios de aceitação:**
  * Mostrar empréstimos em andamento, atrasados e finalizados.
  * Exibir retirada, prazo e devolução quando houver.
  * Permitir filtrar por equipamento, pessoa, texto e situação.

---

## 2. Requisitos Não-Funcionais

* **RNF01 — Arquitetura Orientada a Objetos:** Backend estruturado em Python/Django com modelos de domínio (`Equipamento`, `Pessoa`, `Emprestimo`), camada de serviços (`CatalogoEquipamentosService`, `CadastroPessoasService`, `EmprestimoService`) e Class-Based Views (CBVs).
* **RNF02 — Integridade e Concorrência:** Operações de empréstimo e devolução executadas em transações atômicas (`@transaction.atomic` com `select_for_update`), reforçadas por `UniqueConstraint` condicional no banco para impedir dois empréstimos em aberto para o mesmo equipamento.
* **RNF03 — Interface Gráfica Simples e Responsiva:** Frontend web limpo em HTML5 e CSS3 puro, com navegação direta entre seções, feedbacks claros de erro e sucesso, e compatibilidade com telas menores (`overflow-x: auto` nas tabelas).
* **RNF04 — Persistência Local Confiável:** Banco relacional SQLite (`db.sqlite3`) gerenciado via migrações versionadas do Django (`0001_initial`, `0002_emprestimo`).
* **RNF05 — Verificação Automatizada:** Suíte de testes unitários e de integração (`controle/tests.py`) cobrindo regras de domínio, formulários, rotas e critérios de aceitação das 8 histórias (16 testes passando).
* **RNF06 — Idioma e Localização:** Interface, mensagens de validação, datas (`dd/mm/aaaa`) e fuso horário configurados para `pt-br` / `America/Sao_Paulo`.
