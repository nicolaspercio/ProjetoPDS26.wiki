# Gestão do Projeto

## 1. Metodologia e Papéis

O projeto foi conduzido seguindo a metodologia ágil **Scrum**, com as adaptações propostas para o contexto da disciplina Processo de Desenvolvimento de Software:

* **Sprints iterativas e incrementais:** 4 sprints sequenciais (`s1`, `s2`, `s3` e `s4`), cada uma com cerimônias formais de **Planning** e **Review** documentadas em vídeo (até 3 minutos) e entregues no Teams.
* **Gestão no Jira (`SCRUM`):** backlog único vinculado ao Épico `SCRUM-5` (*Sistema de controle de empréstimos de equipamentos*), com todas as histórias quebradas em subtarefas e estimadas em **Story Points**.
* **Fluxo simplificado no Scrum Board:** `A fazer` -> `Em andamento` -> `Concluído`.

### Papéis Assumidos

Como o trabalho foi desenvolvido **individualmente**, **Nicolas Percio** acumulou os papéis de:

* **Product Owner (PO):** definição do tema, escrita e priorização do backlog inicial, refinamento dos critérios de aceitação das histórias `US01`–`US08`, definição do escopo de cada sprint e validação dos incrementos entregues.
* **Desenvolvedor (Dev):** modelagem orientada a objetos, implementação backend/frontend em Django, criação de testes automatizados, versionamento no GitHub, manutenção do quadro no Jira e documentação na Wiki.

---

## 2. Números do Projeto

* **Total de sprints:** 4 sprints (`s1`, `s2`, `s3`, `s4`) — todas concluídas.
* **Data de kick-off / definição inicial:** entrega inicial até `16/10`; workshop em `26/10`; início oficial da Sprint 1 em `28/10` (configuração detalhada do Jira em `02/11`).
* **Total de tickets no Jira:** **42 tickets**, sendo:
  * **1 Épico** (`SCRUM-5`)
  * **9 Histórias** (`SCRUM-2` de preparação + `US01` a `US08` funcionais)
  * **2 Tarefas** (`SCRUM-1` e `SCRUM-3`)
  * **30 Subtarefas** (`SCRUM-4`, `SCRUM-14` a `SCRUM-42`)
* **Total de Story Points:** **42 pontos planejados e 42 pontos concluídos (100%)**.

| Sprint | Objetivo | Período Previsto | Histórias / Tarefas | Subtarefas | Pontos |
| :--- | :--- | :---: | :--- | :---: | :---: |
| **s1 - Planejamento e preparação** | Escopo, backlog, tecnologias e repositório GitHub | 28/10 a 02/11 | `SCRUM-1`, `SCRUM-2`, `SCRUM-3` | 3 | **5** |
| **s2 - Cadastros e consultas** | `US01`, `US02`, `US03` | 04/11 a 11/11 | `SCRUM-6`, `SCRUM-7`, `SCRUM-8` | 11 | **13** |
| **s3 - Empréstimos e devoluções** | `US04`, `US05`, `US06` | 14/11 a 22/11 | `SCRUM-9`, `SCRUM-10`, `SCRUM-11` | 10 | **16** |
| **s4 - Histórico e revisão** | `US07`, `US08`, revisão e Wiki | 25/11 a 29/11 | `SCRUM-12`, `SCRUM-13` | 6 | **8** |
| **Total** | | | **11 itens principais** | **30** | **42** |

### Cerimônias e Entregáveis

| Data Prevista | Cerimônia | Entregável |
| :---: | :--- | :--- |
| Até 16/10 | Definição do grupo e tema | `[EInicial]` Documento inicial |
| 26/10 | Workshop de requisitos | Kick-off e alinhamento inicial |
| 28/10 – 02/11 | Sprint 1 + Fim da Sprint 1 | `[E1]` Vídeo (backlog, board, status) |
| 03/11 | Planning da Sprint 2 | `[E2-Planning]` Vídeo (backlog, US01–US03 estimadas) |
| 12/11 | Review da Sprint 2 | `[E2-Review]` Vídeo (board `s2` + sistema US01–US03) |
| 13/11 | Planning da Sprint 3 | `[E3-Planning]` Vídeo (backlog, US04–US06 estimadas) |
| 23/11 | Review da Sprint 3 | `[E3-Review]` Vídeo (board `s3` + sistema US04–US06) |
| 24/11 | Planning da Sprint 4 | `[E4-Planning]` Vídeo (backlog, US07–US08 estimadas) |
| 30/11 | Review da Sprint 4 | `[E4-Review]` Vídeo (board `s4` + sistema US07–US08) |
| 02/12 | Entrega do relatório e seminário | `[EFinal]` Repositório GitHub + Wiki + Seminário |

---

## 3. Gráfico de Burndown e Evolução de Pontos

![Burndown do Projeto](assets/burndown_projeto.png)

---

## 4. Transbordos e Ajustes de Cronograma

Não houve perda de escopo funcional entre as sprints: **todas as histórias planejadas para cada sprint foram concluídas dentro do escopo previsto**, sem transbordo de funcionalidades pendentes de uma sprint para outra.

Em termos operacionais de calendário e registro no Jira:
* Na **Sprint 1** e na **Sprint 2**, o desenvolvimento e os ajustes de interface/testes avançaram alguns dias após as datas nominais antes do encerramento formal das sprints no Jira (fechadas em `14/11`), o que foi corrigido já com o código funcionando e versionado antes de prosseguir para a Sprint 3.
* Na reta final (**23/11**), as entregas finais (`E3-Review`, `E4-Planning`, `E4-Review`, Wiki e preparação do seminário) foram executadas em sequência controlada para garantir envio completo sem risco de atraso até o prazo final de `02/12`.

---

## 5. Backlog Inicial vs. Backlog Final

* **Backlog Inicial:** composto pelas 8 histórias funcionais (`US01` a `US08`) mais a organização inicial do projeto (`SCRUM-1`, `SCRUM-2`, `SCRUM-3`), totalizando 42 Story Points.
* **Backlog Final:** todas as 8 histórias originais foram mantidas, detalhadas em 30 subtarefas e entregues integralmente (`100%` executado), sem necessidade de corte de requisitos.

---

## 6. Evidências do Jira

### Resumo Geral do Projeto
![Resumo do Jira](assets/jira_resumo.png)

### Backlog Planejado para Sprint 4 (antes da execução)
![Backlog no Jira](assets/jira_backlog.png)

### Quadro Scrum da Sprint 4 Concluída
![Quadro Scrum Sprint 4](assets/jira_quadro_s4.png)

### Cronograma das 4 Sprints no Jira
![Cronograma Jira](assets/jira_cronograma.png)
