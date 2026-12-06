# EX.NO: 03 Develop a Django-Based CRUD Application
## Date: 30-11-2026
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

### 1. models.py

    from django.db import models

    class Student(models.Model):
        name = models.CharField(max_length=100)
        email = models.EmailField()

        def __str__(self):
            return self.name

### 2. views.py

    from django.shortcuts import render, redirect, get_object_or_404
    from .models import Student

    def home(request):
        students = Student.objects.all()
        return render(request, 'home.html', {'students': students})

    def add(request):
        if request.method == 'POST':
            name = request.POST['name']
            email = request.POST['email']
            Student.objects.create(name=name, email=email)
            return redirect('home')

    def update(request, id):
        student = get_object_or_404(Student, id=id)

        if request.method == 'POST':
            student.name = request.POST['name']
            student.email = request.POST['email']
            student.save()
            return redirect('home')

        return render(request, 'home.html', {'student': student})

    def delete(request, id):
        student = get_object_or_404(Student, id=id)

        if request.method == 'POST':
            student.delete()

        return redirect('home')

### 3. students/urls.py

    from django.urls import path
    from . import views

    urlpatterns = [
        path('', views.home, name='home'),
        path('add/', views.add, name='add'),
        path('update/<int:id>/', views.update, name='update'),
        path('delete/<int:id>/', views.delete, name='delete'),
    ]

### 4. StudentCRUD/urls.py

    from django.contrib import admin
    from django.urls import path, include

    urlpatterns = [
        path('admin/', admin.site.urls),
        path('', include('students.urls')),
    ]

### 5. home.html

The HTML template contains:
- Student name and email input fields.
- Add Student form.
- Student records table.
- Edit button for updating records.
- Delete button for removing records.

### 6. Database Migration

    python manage.py makemigrations
    python manage.py migrate

### 7. Run the Application

    python manage.py runserver

Open http://127.0.0.1:8000/ in the browser.

## OUTPUT

### 1. Home Page
<img width="840" height="546" alt="image" src="https://github.com/user-attachments/assets/043c3e8f-fa34-4e18-b053-cdfc715a1182" />


### 2. Create – Add Student
<img width="845" height="667" alt="image" src="https://github.com/user-attachments/assets/21b9de35-7e69-45ba-ac11-7b094d96d066" />


### 3. Read – View Student Details
<img width="842" height="672" alt="image" src="https://github.com/user-attachments/assets/1638fc58-e4bc-49d6-b505-96172fae9afa" />


### 4. Update – Edit Student
<img width="838" height="512" alt="image" src="https://github.com/user-attachments/assets/9ab0935c-fa23-4bb6-83c9-1a484d753f4f" />


### 5. Delete – Remove Student
![Uploading image.png…]()


## RESULT
A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


