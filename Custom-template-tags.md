## crypto_tags.py

```python
from django import template

register = template.Library()


@register.filter
def crypto(text):
    vogal = {'a': '4', 'e': '3', 'i': '1', 'o': '0', 'u': '9'}
    for v in text:
        if v in vogal:
            text = text.replace(v, vogal[v])
    return text
```

## active_tags.py

```python
from django import template
from django.utils.html import mark_safe

register = template.Library()


@register.filter
def active_tag(context):
    if context:
        span = 'glyphicon-ok-sign green'
    else:
        span = 'glyphicon-minus-sign red'
    return mark_safe('<span class="glyphicon {}"></span>'.format(span))
```

## customer_list.html

```html
{% extends "base_bookstore.html" %}
{% load crypto_tags %}
{% load active_tags %}

    ...
    <td><a href="{{ customer.get_absolute_url }}">{{ customer.full_name|crypto }}</a></td>
    <td class="text-center">{{ customer.active|active_tag }}</td>
    ...
```