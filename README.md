# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:07/12/2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM

## Models.py
```
from django.db import models

class Student(models.Model):
    Idno = models.AutoField(primary_key=True)
    Name = models.CharField(max_length=100)
    Email = models.EmailField()

```
## Views.py

```
from django.shortcuts import render, redirect
from .models import Student


def home(request):
    res = Student.objects.all()
    return render(request, 'curd.html', {'result': res})


def create(request):
    if request.method == "POST":
        na = request.POST.get("nam")
        em = request.POST.get("emai")

        Student.objects.create(Name=na, Email=em)

    return redirect("home")


def update(request):
    if request.method == "POST":
        di = request.POST.get("id")

        stud = Student.objects.get(Idno=di)
        stud.Name = request.POST.get("nam")
        stud.Email = request.POST.get("emai")
        stud.save()

    return redirect("home")


def delete(request):
    if request.method == "POST":
        di = request.POST.get("id")
        Student.objects.get(Idno=di).delete()

    return redirect("home")

```
## Urls.py
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('curdapp.urls')),
]

```



## OUTPUT
<img width="1917" height="1197" alt="image" src="https://github.com/user-attachments/assets/f0da726e-70e8-4584-84a7-9f91e2a0297d" />
<img width="1280" height="800" alt="Gemini_Generated_Image_msnjz8msnjz8msnj" src="https://github.com/user-attachments/assets/32f61e92-a1ef-498b-ab21-80235a294eaf" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


