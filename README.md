# Django# Demo Django - Parte 6: Editar e Remover (CRUD Completo)
Guilherme Jesus Rios Silveira 22.2.4076

Entrega da **Parte 6** do roteiro de evolução do projeto `demo-django` para a disciplina de Programação Web (UFOP). Nesta etapa, o ciclo **CRUD** (Create, Read, Update, Delete) é concluído na interface pública, permitindo editar e remover mensagens sem acessar o painel administrativo.

## O que foi feito nesta parte

* Extração da lógica de processamento e associação de tags para a função auxiliar `_aplicar_tags` em `home/views.py`, evitando duplicação de código (DRY)
* Implementação da view `editar_mensagem` usando `get_object_or_404` e reaproveitando o `MensagemForm` com `instance` e valor inicial (`initial`) para as tags
* Implementação da view `remover_mensagem` exigindo confirmação via `POST` (`{% csrf_token %}`) antes de excluir o registro
* Registro das rotas parametrizadas `/mensagens/<int:id>/editar/` e `/mensagens/<int:id>/remover/` em `home/urls.py`
* Criação dos templates `templates/home/editar.html` e `templates/home/remover.html`
* Inclusão dos links **editar** e **remover** em cada mensagem na página inicial (`templates/home/index.html`)

* <img width="1565" height="864" alt="image" src="https://github.com/user-attachments/assets/93b7d044-f5a1-422f-b208-ee725ff8be0e" />
