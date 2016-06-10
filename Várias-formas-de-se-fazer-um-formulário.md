## Desmembrando o default de forms do Django

Veja o uso do [widget_tweaks](https://github.com/kmike/django-widget-tweaks).

```html
{% extends "base.html" %}

{% load widget_tweaks %}

{% block title %}Registration{% endblock title %}
{% block content %}

<div class="page-header">
  <h2>Cadastre-se</h2>
</div>

<form class="form-horizontal" action="." method="POST">
  {% csrf_token %}
  <ul class="errorlist nonfield"></ul>
  {{ form.non_fields_errors }}
  <div class="form-group">
    <label class="control-label col-sm-2 col-lg-2">
      {{ form.username.label }}
    </label>
    <div class="col-sm-4 col-lg-4">
      {{ form.username|attr:"class:form-control" }} {{ form.username.errors }}
    </div>
  </div>
  <div class="form-group">
    <label class="control-label col-sm-2 col-lg-2">
      {{ form.email.label }}
    </label>
    <div class="col-sm-4 col-lg-4">
      {{ form.email|attr:"class:form-control" }} {{ form.email.errors }}
    </div>
  </div>
  <div class="form-group">
    <label class="control-label col-sm-2 col-lg-2">
      {{ form.password.label }}
    </label>
    <div class="col-sm-4 col-lg-4 controls">
      {{ form.password|attr:"class:form-control" }} {{ form.password.errors }}
    </div>
  </div>

  <div class="form-group">
      <div class="col-sm-2 col-sm-offset-2">
        <button type="submit" class="btn btn-primary">Cadastrar-se</button>
      </div>
    </div>
</form>

{% endblock content %}
```

## Usando o [django-bootstrap-form](https://github.com/tzangms/django-bootstrap-form)

```html
{% extends "base_bookstore.html" %}
{% load bootstrap %}

{% block content %}

  <form class="form-horizontal col-sm-6" method="POST" action=".">
    <legend>Cadastrar fornecedor</legend>
    {% csrf_token %}
    {{ form.gender|bootstrap_horizontal }}
    {{ form.treatment|bootstrap_horizontal }}
    {{ form.first_name|bootstrap_horizontal }}
    {{ form.last_name|bootstrap_horizontal }}
    {{ form.email|bootstrap_horizontal }}
    {{ form.slug|bootstrap_horizontal }}
    {{ form.photo|bootstrap_horizontal }}
    {{ form.birthday|bootstrap_horizontal }}
    {{ form.occupation|bootstrap_horizontal }}
    {{ form.company|bootstrap_horizontal }}
    {{ form.department|bootstrap_horizontal }}
    {{ form.cpf|bootstrap_horizontal }}
    {{ form.rg|bootstrap_horizontal }}
    {{ form.cnpj|bootstrap_horizontal }}
    {{ form.ie|bootstrap_horizontal }}
    {{ form.address|bootstrap_horizontal }}
    {{ form.complement|bootstrap_horizontal }}
    {{ form.district|bootstrap_horizontal }}
    {{ form.city|bootstrap_horizontal }}
    {{ form.uf|bootstrap_horizontal }}
    {{ form.cep|bootstrap_horizontal }}
    <div class="form-group">
      <div class="col-sm-10 col-sm-offset-2">
        <button type="submit" id="id_submit" class="btn btn-primary">Salvar</button>
      </div>
    </div>
  </form>

{% endblock content %}
```