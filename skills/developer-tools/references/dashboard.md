# Referência: Dashboard do Cliente

O dashboard do cliente é **completamente separado** do Django Admin (`/admin/`).
Reside em `/painel/` com login, layout e permissões próprias.

---

## Estrutura do app (apps/dashboard/)

```
apps/dashboard/
├── __init__.py
├── views.py
├── urls.py
├── decorators.py        # @client_login_required
├── forms.py             # LoginForm customizado
└── templates/
    └── dashboard/
        ├── base.html
        ├── login.html
        ├── home.html        # visão geral / resumo
        ├── leads.html       # lista de contatos recebidos
        ├── lead_detail.html
        ├── seo.html         # edição de SEO (se autorizado)
        └── partials/
            ├── sidebar.html
            ├── stats_card.html
            └── lead_row.html
```

---

## URLs (apps/dashboard/urls.py)

```python
from django.urls import path
from . import views

app_name = 'dashboard'

urlpatterns = [
    path('', views.DashboardHomeView.as_view(), name='home'),
    path('login/', views.DashboardLoginView.as_view(), name='login'),
    path('logout/', views.DashboardLogoutView.as_view(), name='logout'),
    path('leads/', views.LeadListView.as_view(), name='leads'),
    path('leads/<uuid:pk>/', views.LeadDetailView.as_view(), name='lead_detail'),
    path('leads/<uuid:pk>/mark-read/', views.mark_lead_read, name='lead_mark_read'),
    path('seo/', views.SEOEditView.as_view(), name='seo'),          # opcional, conforme permissão
]
```

`config/urls.py`:
```python
path('painel/', include('apps.dashboard.urls', namespace='dashboard')),
```

---

## Controle de acesso

Crie um grupo Django chamado `"clientes"` e adicione permissões granulares.
Use um decorator simples para proteger as views:

```python
# apps/dashboard/decorators.py
from functools import wraps
from django.shortcuts import redirect

def client_login_required(view_func):
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        if not request.user.is_authenticated:
            return redirect('dashboard:login')
        if not request.user.groups.filter(name='clientes').exists():
            return redirect('dashboard:login')
        return view_func(request, *args, **kwargs)
    return wrapper
```

Mixin para CBVs:
```python
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin
from django.urls import reverse_lazy

class ClientRequiredMixin(LoginRequiredMixin, UserPassesTestMixin):
    login_url = reverse_lazy('dashboard:login')

    def test_func(self):
        return self.request.user.groups.filter(name='clientes').exists()
```

---

## Views principais

```python
# apps/dashboard/views.py
from django.views.generic import TemplateView, ListView, DetailView, UpdateView
from django.contrib.auth.views import LoginView, LogoutView
from apps.contacts.models import Lead
from apps.pages.models import SEOPage
from .decorators import ClientRequiredMixin

class DashboardLoginView(LoginView):
    template_name = 'dashboard/login.html'
    redirect_authenticated_user = True

    def get_success_url(self):
        return reverse_lazy('dashboard:home')


class DashboardLogoutView(LogoutView):
    next_page = reverse_lazy('dashboard:login')


class DashboardHomeView(ClientRequiredMixin, TemplateView):
    template_name = 'dashboard/home.html'

    def get_context_data(self, **kwargs):
        ctx = super().get_context_data(**kwargs)
        ctx['total_leads'] = Lead.objects.count()
        ctx['unread_leads'] = Lead.objects.filter(read=False).count()
        ctx['recent_leads'] = Lead.objects.order_by('-created_at')[:5]
        return ctx


class LeadListView(ClientRequiredMixin, ListView):
    model = Lead
    template_name = 'dashboard/leads.html'
    context_object_name = 'leads'
    paginate_by = 20
    ordering = ['-created_at']


class LeadDetailView(ClientRequiredMixin, DetailView):
    model = Lead
    template_name = 'dashboard/lead_detail.html'

    def get(self, request, *args, **kwargs):
        response = super().get(request, *args, **kwargs)
        self.object.read = True
        self.object.save(update_fields=['read'])
        return response
```

---

## Model Lead (apps/contacts/models.py)

```python
import uuid
from django.db import models

class Lead(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    name = models.CharField('Nome', max_length=255)
    email = models.EmailField('E-mail')
    phone = models.CharField('Telefone', max_length=20, blank=True)
    message = models.TextField('Mensagem')
    read = models.BooleanField('Lido', default=False)
    ip_address = models.GenericIPAddressField(blank=True, null=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        verbose_name = 'Lead'
        verbose_name_plural = 'Leads'
        ordering = ['-created_at']

    def __str__(self):
        return f"{self.name} — {self.email}"
```

---

## Template base do dashboard

O dashboard **deve seguir a identidade visual do site** — mesmas variáveis CSS de cor, mesma
tipografia e mesmo estilo visual definidos no protótipo aprovado na Fase 1.
Use variáveis CSS para garantir consistência:

```css
/* static/dashboard/css/dashboard.css */
/* Importa as mesmas variáveis do site principal */
@import url('/static/css/variables.css');

/* Layout do painel */
.dashboard-layout { ... }
```

`templates/dashboard/base.html`:
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}Painel{% endblock %} — {{ SITE_NAME }}</title>
    <meta name="robots" content="noindex, nofollow">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5/css/all.min.css" rel="stylesheet">
    <link rel="stylesheet" href="{% static 'dashboard/css/dashboard.css' %}">
</head>
<body class="dashboard-layout">
    <nav class="sidebar">
        {% include 'dashboard/partials/sidebar.html' %}
    </nav>
    <main class="main-content">
        <div class="topbar">
            <span>Olá, {{ request.user.get_full_name|default:request.user.username }}</span>
            <a href="{% url 'dashboard:logout' %}" class="btn btn-sm btn-outline-secondary">Sair</a>
        </div>
        <div class="content-area p-4">
            {% if messages %}
                {% for message in messages %}
                <div class="alert alert-{{ message.tags }}">{{ message }}</div>
                {% endfor %}
            {% endif %}
            {% block content %}{% endblock %}
        </div>
    </main>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

---

## Cloudflare Turnstile no formulário de contato

```python
# apps/contacts/forms.py
import requests
from django import forms
from django.conf import settings

class ContactForm(forms.Form):
    name = forms.CharField(max_length=255, label='Nome')
    email = forms.EmailField(label='E-mail')
    phone = forms.CharField(max_length=20, required=False, label='Telefone')
    message = forms.CharField(widget=forms.Textarea, label='Mensagem')
    cf_turnstile_response = forms.CharField(widget=forms.HiddenInput)

    def clean_cf_turnstile_response(self):
        token = self.cleaned_data.get('cf_turnstile_response')
        resp = requests.post(
            'https://challenges.cloudflare.com/turnstile/v0/siteverify',
            data={
                'secret': settings.TURNSTILE_SECRET_KEY,
                'response': token,
            },
            timeout=5
        )
        result = resp.json()
        if not result.get('success'):
            raise forms.ValidationError('Verificação de segurança falhou. Tente novamente.')
        return token
```

Template do formulário (incluir widget Turnstile):
```html
<script src="https://challenges.cloudflare.com/turnstile/v0/api.js" async defer></script>

<form method="post" id="contact-form">
    {% csrf_token %}
    {{ form.as_p }}
    <div class="cf-turnstile" data-sitekey="{{ TURNSTILE_SITE_KEY }}"></div>
    <button type="submit">Enviar</button>
</form>
```

Context processor para injetar `TURNSTILE_SITE_KEY`:
```python
def site_settings(request):
    return {
        'TURNSTILE_SITE_KEY': settings.TURNSTILE_SITE_KEY,
    }
```
