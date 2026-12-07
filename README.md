# Django

# Demo Django - Parte 5: Formulário Público (Create)
Guilherme Jesus Rios Silveira 22.2.4076

Entrega da **Parte 5** do roteiro `demo-django` para a disciplina de Programação Web (UFOP). Nesta etapa, foi implementado o formulário público em `/nova/` para criar mensagens com categoria e tags diretamente pela interface.

## O que foi feito nesta parte

* Criação do `MensagemForm` (`ModelForm`) em `home/forms.py` com validação e classes Tailwind
* Implementação da view `nova_mensagem` em `home/views.py` tratando `GET` e `POST`, convertendo tags em *slugs* com `Tag.objects.get_or_create` e aplicando o padrão Post/Redirect/Get
* Registro da rota `/nova/` em `home/urls.py`
* Criação do template `templates/home/nova.html` com `{% csrf_token %}` e exibição de erros de validação
* Adição do botão **+ Nova mensagem** e das mensagens temporárias (`messages`) em `templates/home/index.html`[cite: 11]

<img width="1537" height="880" alt="image" src="https://github.com/user-attachments/assets/563723fc-dcfa-49c9-97a2-eaa6d9dec083" />
<img width="1323" height="804" alt="image" src="https://github.com/user-attachments/assets/e31b9b8a-42f5-4769-a122-9541094638d1" />
<img width="1572" height="845" alt="image" src="https://github.com/user-attachments/assets/2e8079ca-48e5-44e0-813a-fd0e1a7660ad" />


