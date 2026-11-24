# Conclusão

## 1. Lições Aprendidas

### Práticas de Processo (Scrum e Gestão)
* **Quebra em histórias pequenas e subtarefas estimadas:** dividir cada história em subtarefas técnicas (modelo, regra/serviço, interface e verificação) tornou o avanço visível no quadro do Jira e facilitou identificar rapidamente o que faltava para concluir cada sprint.
* **Alinhamento entre código real e Scrum Board:** manter a regra de só mover um cartão para `Concluído` após implementação e testes rodando evitou discrepâncias entre o planejamento no Jira e o que podia ser demonstrado nas Reviews.
* **Importância das cerimônias de Planning e Review:** mesmo em um projeto individual, parar para planejar a sprint seguinte e revisar o incremento entregue ajudou a manter o foco nas funcionalidades prioritárias primeiro (cadastros -> empréstimos/devoluções -> atrasos/histórico).

### Práticas de Desenvolvimento e Engenharia de Software
* **Separação em camadas (Views -> Services -> Models):** manter as views enxutas e concentrar regras transacionais no `EmprestimoService` facilitou muito a evolução incremental da Sprint 2 até a Sprint 4 sem quebrar funcionalidades já entregues.
* **Testes automatizados como rede de segurança:** os 16 testes em `controle/tests.py` garantiram que mudanças novas (como a inclusão do modelo `Emprestimo` e dos filtros de histórico) não quebrassem validações antigas de normalização de códigos e identificadores.
* **Integridade no banco além da interface:** além de validar no formulário, bloquear duplicidade de empréstimo aberto no `clean()`, no serviço transacional e em uma `UniqueConstraint` parcial no SQLite garantiu consistência real dos dados.

---

## 2. Dificuldades Encontradas

1. **Acúmulo de papéis em trabalho individual:** atuar simultaneamente como Product Owner, desenvolvedor, testador e responsável pelas gravações/documentação exigiu disciplina redobrada para manter o quadro do Jira, os commits e o sistema sempre sincronizados.
2. **Prazos curtos entre Planning, execução e Review:** conciliar a janela entre sprints da disciplina com outras demandas acadêmicas gerou pequenos desvios de data no fechamento formal das primeiras sprints no Jira, exigindo replanejamento do ritmo de execução na reta final.
3. **Consistência de mensagens de validação no Django:** ao integrar `ModelForm` com validações no método `clean()` dos modelos e na camada de serviço, inicialmente surgiam mensagens duplicadas em campos inválidos — problema resolvido com o mixin `SemErrosDuplicadosMixin` e cobertura específica nos testes.
4. **Produção dos vídeos dentro do limite de 3 minutos:** organizar capturas limpas do Jira e do sistema funcionando, sem sobras de tempo e mantendo explicação clara em linguagem natural, demandou planejamento prévio de roteiros curtos para cada entrega.
