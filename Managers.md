## models.py

```python
from .managers import PublishedManager

class Book(models.Model):
    name = models.CharField('nome', max_length=50)
    authors = models.ManyToManyField('Author', verbose_name='autores')
    published = models.BooleanField('publicado', default=True)
    # add our custom model manager
    objects = PublishedManager()
```

## managers.py

```python
from django.db import models


class PublishedManager(models.Manager):

    def published(self):
        return self.filter(published=True)
```

## views.py

```python
def book_list(request):
    books = Book.objects.all()
    context = {'books': books}
    context['count_published'] = Book.objects.published().count()
    return render(request, 'bookstore/book_list.html', context)
```

ou

```python
class BookList(NameSearchMixin, ListView):
    model = Book
    context_object_name = 'books'
    paginate_by = 10

    def get_context_data(self, **kwargs):
        context = super(BookList, self).get_context_data(**kwargs)
        context['count_published'] = Book.objects.published().count()
        return context
```

## book_list.html

```html
<p>Livros publicados: {{ count_published }}</p>
```