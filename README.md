# Django REST Mini Project (Day 1)

## 📌 Project Setup

```bash
mkdir django_rest_mini
cd django_rest_mini
python -m venv venv
venv\Scripts\activate
pip install django
django-admin startproject django_rest_mini .
python manage.py startapp students
pip install djangorestframework
======================================================
(settings.py)
INSTALLED_APPS = [
    'rest_framework',
    'students',
]
==========================================================
Project URLs (django_rest_mini/urls.py)
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('students/', include('students.urls')),
]
========================================================
Students View (students/views.py)
from django.http import HttpResponse

def students(req):
    return HttpResponse('<h1>Hi this is abhi</h1>')
======================================================

Students URLs (students/urls.py)
from django.urls import path
from . import views

urlpatterns = [
    path('', views.students),
]
====================================================
python manage.py runserver
http://127.0.0.1:8000/students/
====================================================
























