Vistas de clase
===============

Hay dos tipos de vistas de clase, las que consultan a la base de datos, y las que no. 

## Vistas sin datos

Estas vistas son útiles para renderizar una plantilla que no require información de la base de datos, como mostrar una pantalla de bienvenida. En este caso solo hay que especificar el nombre de la plantilla en el atributo `template_name`:

```python
# some_app/views.py
from django.views.generic import TemplateView

class AboutView(TemplateView):
    template_name = "about.html"
```

La ruta quedaría así:

```python
# urls.py
from django.urls import path
from some_app.views import AboutView

urlpatterns = [
    path('about/', AboutView.as_view()),
]
```

## Vistas con datos

Estas vistas nos permiten interactuar de una forma sencilla con la BD y de manera automática, ya que la vista nos regresa los datos en base al modelo de la vista. Hay dos tipos vistas, las que regresan un __QuerySet__ con uno o más registros, y las que regresan un solo registro. Cabe mencionar que cada vista de datos está ligada únicamente a un modelo, por lo que los datos que regresa la vista por default, corresponden a ese modelo. Se mencionó que los datos se obtienen de forma automática, y el criterio que se usa para obtenerlos es:

* Uno o más datos: regresa **todos** los elementos de la tabla, lo que es equivalente a `alumnos.objects.all()`.
* Un solo dato: regresa únicamente el dato que coincida con el id, y si no lo encuentra genera una excepción, es equivalente a `alumnos.objects.get(id=4)`.

Para especificar el modelo a usar por la clase se usa la variable de clase `model`:

```python
# views.py
from django.views.generic import ListView
from books.models import Publisher

class PublisherList(ListView):
    model = Publisher
```

Cuando se crea la ruta hay que especificar el método `as_view()` de la vista:

```python
# urls.py
from django.urls import path
from books.views import PublisherList

urlpatterns = [
    path('publishers/', PublisherList.as_view()),
]
```

### Vistas de un solo dato

A estas vistas también se les conoce como vistas de detalle, por que la url suele ser `/mi_modelo/detail/5/` y son usadas para obtener un único registro que concuerde con el ID especificado. Estas vistas heradan de la clase DetailView:

```python
class PublisherDetail(DetailView):
    template_name = 'vista_detalle.html'
    model = Publisher
```

Cabe mencionar que este código es `todo` lo que se necesita para que los datos del registro obtenido puedan ser consultados en la plantilla. En este caso el resultado está en una variable y los datos se pueden accesar con la notición __punto__: `variable.nombre_campo`.

### Vistas de uno o más datos

Estas vistas siempre regresan un QuerySet, y en caso de que no existan datos, se regresa un QuerySet vacío. Para crear estas vistas es necesario heredar de `ListView`:

```python
# views.py
from django.views.generic import ListView
from books.models import Publisher

class PublisherList(ListView):
    template_name = 'vista_lista.html'
    model = Publisher
```

Django almacena el resultado en dos variables que son accesibles desde la vista: `object_list` y `nombremodelo_list`. Al igual que con las vistas detalle se usa la notación punto para obtener los campos, pero hay que recordar que el resultado es un iterable por lo que hay que crear un ciclo o usar índices para obtener todos los datos:

```html
{% extends "base.html" %}

{% block content %}
    <h2>Publishers</h2>
    <ul>
        {% for publisher in object_list %}
            <li>{{ publisher.name }}</li>
        {% endfor %}
    </ul>
{% endblock %}
```

### Creando contextos amigables

Ya se comentó que el resultado se almancena en la variable `object_list` o `modelo_list`, django llama a esto __**contexto**__. Podemos personalizar el nombre del contexto para hacerlo más amigable y también más representativo de los datos. Por ejemplo, si nuestra consulta regresa los 5 editores con más publicaciones, el contexto sería `top_5_publishers` en lugar de `object_list` o `publishers_list`. Para esto solo tenemos que usar la variable `context_object_name`:

```python
# views.py
from django.views.generic import ListView
from books.models import Publisher

class PublisherList(ListView):
    model = Publisher
    context_object_name = 'top_5_publishers'
```

### Modificar el resultado de la vista

Como se vio en la sección anterior, django utiliza una consulta por default sobre un modelo para generar los datos, pero también nos da las herramientas para personalizar esta consulta. En el caso de las clases __ListView__ vimos que se regresan **todos** los registros, y si tenemos muchos datos esto no es funcional. Podemos definir nuestra propia consulta usando la varible `queryset`:

```python
from django.views.generic import ListView
from books.models import Book

class AcmeBookList(ListView):

    context_object_name = 'book_list'
    queryset = Book.objects.filter(publisher__name='ACME Publishing')
    template_name = 'books/acme_list.html'
```

En este caso, el resultado no serán todos los libros registrados, sino únicamente todos los libres que su editor sea __ACME Publishing__. También podemos especificar consultas más complejas reimplementando el método `get_queryset`:

```python
# views.py
from django.shortcuts import get_object_or_404
from django.views.generic import ListView
from books.models import Book, Publisher

class PublisherBookList(ListView):

    template_name = 'books/books_by_publisher.html'

    def get_queryset(self):
        self.publisher = get_object_or_404(Publisher, name=self.kwargs['publisher'])
        return Book.objects.filter(publisher=self.publisher)
```

Como mencionamos, si la consulta no contiene datos regresará un QuerySet vacío, y en este ejemplo estamos forzando una excepción en caso de que no existan registros. Dentro de `get_queryset` podemos usar la lógica que querramos, el requisito es regresar un iterable, por lo que podemos incluso obtener los datos desde un archivo, si así lo deseamos. También podemos usar más de un modelo en la consulta o hacer un __raw query__.

### Añadir contexto extra

También podemos regrasar más de un __dato__ en el contexto. Por default se regresa el QuerySet con el resultado de la consulta, pero si lo necesitamos podemos regresar más datos como el nombre de usario, la fecha de última modificación de un registro, o un QuerySet totalmente diferente. Para esto tenemos que reimplementar el método `get_context_data`:

```python
from django.views.generic import DetailView
from books.models import Book, Publisher
from datetime import datetime

class PublisherDetail(DetailView):

    model = Publisher

    def get_context_data(self, **kwargs):
        # Call the base implementation first to get a context
        context = super().get_context_data(**kwargs)
        # Add in a QuerySet of all the books
        context['book_list'] = Book.objects.all()
	# Add the current date
	context['date'] = datetime.now()
        return context
```

Al hacer esto, en nuestra vista tendremos las variables `book_list` y `date`.

## Manejo de formularios

El manejo de formularios tiene tres rutas:

1. GET inicial (en blanco o con campos pre-llenados).
1. POST con datos inválidos (generalmente muestra nuevamente el formulario con los errores).
1. POST con datos válidos (procesa los dátos y típicamente hace un __redirect__).

Implementar esto uno mismo es muy repetitivo, a continuación un ejemplo con funciones:

```python
# views.py

from django.http import HttpResponseRedirect
from django.shortcuts import render

from .forms import NameForm

def get_name(request):
    # if this is a POST request we need to process the form data
    if request.method == 'POST':
        # create a form instance and populate it with data from the request:
        form = NameForm(request.POST)
        # check whether it's valid:
        if form.is_valid():
            # process the data in form.cleaned_data as required
            # ...
            # redirect to a new URL:
            return HttpResponseRedirect('/thanks/')

    # if a GET (or any other method) we'll create a blank form
    else:
        form = NameForm()

    return render(request, 'name.html', {'form': form})
```

Django simplifica este proceso usando las vistas de clase. Como ya hemos visto, generalmente tenemos más de una forma de hacer las cosas, y en el caso de los formularios no es la excepción: tenemos los formularios __básicos__ y los formularios basados en modelos.

### Formularios básicos

En este caso se tiene que definir una plantilla con el formulario y la vista que gestionará el formulario, por ejemplo:

```python
# forms.py

from django import forms

class ContactForm(forms.Form):
    name = forms.CharField()
    message = forms.CharField(widget=forms.Textarea)

    def send_email(self):
        # send email using the self.cleaned_data dictionary
        pass

# views.py

from myapp.forms import ContactForm
from django.views.generic.edit import FormView

class ContactView(FormView):
    template_name = 'contact.html'
    form_class = ContactForm
    success_url = '/thanks/'

    def form_valid(self, form):
        # This method is called when valid form data has been POSTed.
        # It should return an HttpResponse.
        form.send_email()
        return super().form_valid(form)
```

#### Notas

* `FormView` hereda de `TemplateResponseMixin` por lo que `template_name` está disponible.
* La implementación por default de `form_valid()` redirecciona hacia `success_url`

### Formularios basados en modelos

Las vistas genéricas destacan cuando se trabaja con modelos. Estas vistas genéricas automáticamente crearan un `ModelForm`, siempre y cuando puedan resolver el nombre del modelo:

* Si el atributo `model` se define, entonces la clase de ese modelo será usado.
* Si `get_object()` regresa un objecto, la clase de ese objeto será usada.
* Si se usa un queryset, el modelo de ese queryset será usado.

En los casos de `CreateView` o `UpdateView` ni siquiera es necesario proveer un `success_url`, si existe un `get_absolute_url()` disponible en el objeto del modelo, se usará. Los formularios basados en modelos proveen una implementación de `form_valid()` que guardan el modelo **automáticamente**. Se puede anular esto si se tienen requerimientos muy particulares. También podemos crear un `ModelForm` a medida (para crear validaciones extra, por ejemplo):

```python
# models.py

from django.db import models
from django.urls import reverse

class Author(models.Model):
    name = models.CharField(max_length=200)

    def get_absolute_url(self):
        return reverse('author-detail', kwargs={'pk': self.pk})
```

Ahora podemos usar `CreateView` y sus varientes para realizar el trabajo. Hay que notar que simplemente estamos configurando las vistas basadas en clase, no es necesario escribir ninguna lógica.

```python
# views.py

from django.urls import reverse_lazy
from django.views.generic.edit import CreateView, DeleteView, UpdateView
from myapp.models import Author

class AuthorCreate(CreateView):
    model = Author
    fields = ['name']

class AuthorUpdate(UpdateView):
    model = Author
    fields = ['name']

class AuthorDelete(DeleteView):
    model = Author
    success_url = reverse_lazy('author-list')
```

> Se tiene que usar `reverse_lazy()` y no simplemente `reverse()` ya que las __urls__ aun no se cargan cuando el archivo es importado.

El atributo `fields` trabaja igual que el atributo `fields` en la clase anidada `Meta` de `ModelForm`, por lo que este atributo es requerido.

Si especificas los atributos `fields` y `form_class` al mismo tiempo, se generará la excepción `ImproperlyConfigured`.

Por último, hay que especificar las rutas:

```python
# urls.py

from django.urls import path
from myapp.views import AuthorCreate, AuthorDelete, AuthorUpdate

urlpatterns = [
    # ...
    url(r'author/add/$', AuthorCreate.as_view(), name='author-add'),
    url(r'author/(?P<pk>[0-9]+)/$', AuthorUpdate.as_view(), name='author-update'),
    url(r'author/(?P<pk>[0-9]+)/delete/$', AuthorDelete.as_view(), name='author-delete'),
]
```

## Modelos y request.user

Para registrar quien creó un usuario usando una vista `CreateView`, se tiene que usar un `ModelForm` a medida. Primero hay que agregar la llave foranea al modelo:

```python
# models.py

from django.contrib.auth.models import User
from django.db import models

class Author(models.Model):
    name = models.CharField(max_length=200)
    created_by = models.ForeignKey(User, on_delete=models.CASCADE)

    # ...
```

En la vista, hay que asegurarse de **no** incluir `created_by` en la lista de campos a editar, así como reimplementar `form_valid()` para agregar al usuario:

```python
# views.py

from django.views.generic.edit import CreateView
from myapp.models import Author

class AuthorCreate(CreateView):
    model = Author
    fields = ['name']

    def form_valid(self, form):
        form.instance.created_by = self.request.user
        return super().form_valid(form)
```

Esta técnica nos sirve para agregar o medificar los campos del modelo a guardar. Hay que tener en cuenta que este método se invoca antes del método `save()`, el cual es el encargado de realizar el grabado de los datos. Si `valid_form()` refresa `False`, el método `save()` no se invoca.

## El método save()

Este método es el que hace la tarea de escribir en la base de datos la información, y es ejecutado si el método `form_valid` regresa `True`, es decir, si todos los datos cumplen las reglas de validación. El método `save()` puede ser reimplementado para definir una logica compleja en los datos, como crear nuevos registros en base a la información de los formularios, o guardar modelos asociados que requieran el id del modelo dependiente de la vista. A continuación se muestra un ejemplo de la implementación de este método:

```python
    def save(self, *args, **kwargs):
        if self.request:
            username = self.request.user.username.upper()
        else:
            username = ''
        motivo_string = ''
        historia_exists = HistoriaAgenda.objects.filter(
            agenda_id=self.pk).order_by('-id')[:1]
        try:
            agenda_original = Agenda.objects.get(pk=self.id)
        except Agenda.DoesNotExist:
            agenda_original = None

        super(Agenda, self).save(*args, **kwargs)

        if self.pk and self.estado == 2 and agenda_original.estado == 1 and not self.realizada:
            agenda = ReprogramaAgenda.objects.filter(
                agenda_id=self.id).order_by('-id')[:1]

            if agenda:
                motivo_string = agenda[0].motivo
                fecha_original = agenda[0].fecha_caminata_original
            else:
                reprograma = ReprogramaAgenda(
                    fecha_caminata_original=agenda_original.fecha_caminata,
                    vencimiento_original=agenda_original.vencimiento,
                    motivo='REPROGRAMADA POR {0}'.format(username),
                    agenda_id=self.id)
                reprograma.save()
                motivo_string = reprograma.motivo
                fecha_original = reprograma.fecha_caminata_original

            self.send_msg(fecha_original, motivo_string)

        if not motivo_string:
            if not historia_exists:
                motivo_string = 'SE AGREGÓ LA AGENDA'
            else:
                historia_item = historia_exists[0]
                motivo_string_items = []
                if historia_item.sucursal_id != self.sucursal.id:
                    motivo_string_items.append('SUCURSAL')
                if historia_item.fecha_caminata != self.fecha_caminata:
                    motivo_string_items.append('FECHA CAMINATA')
                if historia_item.vencimiento != self.vencimiento:
                    motivo_string_items.append('VENCIMIENTO')
                if historia_item.realizada != self.realizada:
                    motivo_string_items.append('REALIZADA')
                if historia_item.estado != self.estado:
                    motivo_string_items.append('ESTADO')
                if historia_item.resultado != self.resultado:
                    motivo_string_items.append('RESULTADO')
                if len(motivo_string_items) > 0:
                    """if hasattr(self, 'user'):
                        nombre = self.user.username.upper()
                    else:
                        user = kwargs.get('user')
                        try:
                            nombre = user.username.upper()
                        except AttributeError:
                            nombre = ''"""
                    motivo_string = 'SE MODIFICARON: {0}; MODIFICADO POR {1}'.format(
                        ', '.join(motivo_string_items), username)
        if motivo_string:
            historia = HistoriaAgenda(
                agenda_id=self.pk,
                sucursal=self.sucursal,
                fecha_caminata=self.fecha_caminata,
                vencimiento=self.vencimiento,
                realizada=self.realizada,
                estado=self.estado,
                resultado=self.resultado,
                motivo=motivo_string)
            historia.save()
```