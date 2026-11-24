![Logo do Sistema](assets/logo_sistema.png)

# Sistema de Controle de Empréstimos de Equipamentos

> **Disciplina:** Processo de Desenvolvimento de Software (BSI — UFU)
> **Professora:** Profa. Fabíola S. F. Pereira
> **Integrante (PO e Desenvolvedor):** Nicolas Percio
> **Repositório:** [github.com/nicolaspercio/ProjetoPDS26](https://github.com/nicolaspercio/ProjetoPDS26)
> **Quadro Scrum (Jira):** [nicolaspercio-ufu.atlassian.net](https://nicolaspercio-ufu.atlassian.net)

---

## O que é o sistema e o que ele faz

O **Sistema de Controle de Empréstimos de Equipamentos** é uma aplicação web desenvolvida em **Python com Django** (arquitetura MVT + camada de serviços orientada a objetos), **HTML/CSS** no frontend e banco relacional **SQLite**, destinada ao gerenciamento de empréstimos de materiais em um laboratório de informática (como notebooks, projetores, teclados e kits Arduino).

Com o sistema, o responsável pelo laboratório consegue:

1. **Cadastrar e consultar equipamentos** com código de identificação único normalizado e controle automático de disponibilidade (`Disponível` / `Emprestado`).
2. **Cadastrar pessoas autorizadas** com matrícula/identificador único e contato.
3. **Registrar empréstimos** vinculando equipamento disponível, pessoa responsável, data de retirada e prazo de devolução — bloqueando simultaneidade em itens ainda não devolvidos.
4. **Registrar devoluções**, liberando automaticamente o equipamento para novo uso sem apagar o histórico.
5. **Acompanhar empréstimos em andamento**, **identificar empréstimos atrasados** (com contagem de dias de atraso e contato do responsável) e **consultar o histórico completo** com filtros por equipamento, pessoa e situação.

---

## Motivação

No dia a dia de laboratórios acadêmicos e espaços compartilhados, o controle de retirada e devolução de equipamentos feito em papel ou planilhas isoladas gera falhas frequentes: registros incompletos, dificuldade para saber rapidamente se um item está livre, perda de prazos e falta de rastreabilidade sobre quem retirou cada equipamento.

A escolha desse tema surgiu da necessidade prática de substituir esse controle manual por um sistema web simples, centralizado e confiável, que reúna cadastros, movimentações, alertas de atraso e histórico em um único lugar — servindo ao mesmo tempo como um projeto completo para aplicar o processo **Scrum** do início ao fim da disciplina.

---

## Telas do Sistema Funcionando

### Consulta e Situação de Equipamentos (US01 e US03)
![Tela de Equipamentos](assets/tela_01_equipamentos.png)

### Registro de Empréstimo (US04)
![Tela de Registrar Empréstimo](assets/tela_04_registrar_emprestimo.png)

### Identificação de Empréstimos Atrasados (US07)
![Tela de Empréstimos Atrasados](assets/tela_02_atrasados.png)

### Histórico Completo com Filtros (US08)
![Tela de Histórico de Empréstimos](assets/tela_03_historico.png)
