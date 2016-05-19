[Admin: Inserir logo e rodapé na tela de login e alterar texto][0]

Para alterar itens na tela de login é preciso **sobrescrever** o arquivo

[admin/login.html][1]

Isso mesmo, não vamos alterar o arquivo original. Então, para sobrescrever é necessário fazer o seguinte:

### Editando o `settings.py`

Em `settings.py` defina sua APP como primeiro em INSTALLED_APPS.

```python
INSTALLED_APPS = [
    'djexperience.core',
    'django.contrib.admin',
    ...
```

### Sobrescrevendo `login.html`

Na pasta `djexperience/core/` crie a pasta `templates/admin/`.

O arquivo [login.html][1] está dentro do seu ambiente virtual em

`/site-packages/django/contrib/admin/templates/admin/login.html`

Salve este arquivo dentro da sua nova pasta, ficando assim:

`djexperience/core/templates/admin/login.html`

A partir dai você pode alterar a vontade.

Veja as [minhas alterações][2].

Repare que eu alterei alguns trechos dentro `{% block extrastyle %}`.

```python
{% block extrastyle %}{{ block.super }}
    <link rel="stylesheet" type="text/css" href="{% static "admin/css/login.css" %}" />
    <link rel="stylesheet" type="text/css" href="{% static "css/login.css" %}" />
    {{ form.media }}
      <img id="logo" src="{% static "img/django-logo-experience.png" %}" alt="" width="200px">
    <footer>
      <p class="text-center">Django Experience &copy; 2016</p>
    </footer>
{% endblock %}
```

[0]: https://github.com/rg3915/django-experience/issues/1
[1]: https://github.com/django/django/blob/master/django/contrib/admin/templates/admin/login.html
[2]: https://github.com/rg3915/django-experience/commit/7724927d3ab1c7921eab1db258d5d3a28cbc1c39