# Análise e Projeto do Software

## 1. Projeto Arquitetural

O sistema segue a arquitetura **MVT (Model-View-Template)** do Django, estendida por uma **Camada de Serviços (`services.py`)** para isolar regras de negócio, consultas compostas e transações atômicas das views HTTP. A persistência utiliza **SQLite 3** por meio do ORM do Django.

Essa organização garante que:
* As **Views (`views.py`)** lidem apenas com o ciclo HTTP (receber parâmetros GET/POST, acionar formulários/serviços e renderizar templates ou redirecionar).
* Os **Serviços (`services.py`)** coordenem casos de uso completos (ex.: registrar empréstimo e marcar equipamento como indisponível dentro da mesma transação).
* Os **Modelos (`models.py`)** encapsulem o estado e as invariantes de domínio de cada entidade (`Equipamento`, `Pessoa`, `Emprestimo`).

![Arquitetura do Sistema](assets/arquitetura_sistema.png)

---

## 2. Projeto de Componentes e Diagramas UML

O repositório está organizado em dois pacotes principais:
* **`config/`:** configuração global do projeto Django (`settings.py`, `urls.py`, `wsgi.py`).
* **`controle/`:** aplicativo de domínio responsável pelo controle do laboratório:
  * `models.py`: entidades orientadas a objetos e validações de integridade.
  * `services.py`: serviços de catálogo, cadastro de pessoas e fluxo de empréstimos/devoluções/atrasos/histórico.
  * `forms.py`: formulários Django com normalização de campos e mensagens de erro sem duplicação.
  * `views.py`: Class-Based Views (`ListView`, `CreateView`, `FormView`) para as 9 rotas do sistema.
  * `templates/controle/` e `static/controle/css/style.css`: interface web leve e responsiva.
  * `management/commands/popular_exemplo.py`: comando idempotente para carga inicial de dados de demonstração.
  * `tests.py`: 16 testes automatizados cobrindo todas as histórias (`US01`–`US08`).

### Diagrama de Componentes / Módulos
![Diagrama de Componentes UML](assets/diagrama_componentes_uml.png)

### Diagrama de Classes UML (Domínio e Serviços)
![Diagrama de Classes UML](assets/diagrama_classes_uml.png)

---

## 3. Propriedades de Projeto Aplicadas (com trechos do código)

1. **Encapsulamento e Invariantes no Domínio (`controle/models.py`):**
   As entidades validam suas próprias regras em `clean()` e normalizam chaves únicas em `save()`. Além disso, `Emprestimo` define métodos de domínio como `esta_em_andamento()`, `esta_atrasado()` e `dias_em_atraso()`, evitando lógica duplicada em templates ou views.

```python
class Emprestimo(models.Model):
    ...
    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["equipamento"],
                condition=Q(data_devolucao__isnull=True),
                name="uniq_emprestimo_aberto_por_equipamento",
            )
        ]

    def esta_em_andamento(self) -> bool:
        return self.data_devolucao is None

    def esta_atrasado(self, referencia: date | None = None) -> bool:
        hoje = referencia or timezone.localdate()
        return self.esta_em_andamento() and self.prazo_devolucao < hoje
```

2. **Atomicidade e Baixo Acoplamento na Camada de Serviços (`controle/services.py`):**
   O método `registrar_emprestimo` utiliza `@transaction.atomic` e `select_for_update()` para garantir que a criação do empréstimo e a atualização de `equipamento.disponivel = False` ocorram de forma indivisível.

```python
    @transaction.atomic
    def registrar_emprestimo(
        self,
        equipamento: Equipamento,
        pessoa: Pessoa,
        data_retirada: date,
        prazo_devolucao: date,
    ) -> Emprestimo:
        equipamento_atual = Equipamento.objects.select_for_update().get(pk=equipamento.pk)
        pessoa_atual = Pessoa.objects.get(pk=pessoa.pk)
        emprestimo = Emprestimo(
            equipamento=equipamento_atual,
            pessoa=pessoa_atual,
            data_retirada=data_retirada,
            prazo_devolucao=prazo_devolucao,
        )
        emprestimo.full_clean()
        emprestimo.save()
        equipamento_atual.disponivel = False
        equipamento_atual.save(update_fields=["disponivel"])
        return emprestimo
```

3. **Reaproveitamento via Mixin (`controle/forms.py`):**
   O mixin `SemErrosDuplicadosMixin` evita que a validação automática de `ModelForm` duplique mensagens de erro em campos que já falharam na etapa de formulário, mantendo o feedback limpo ao usuário.
