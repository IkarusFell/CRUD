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
<img width="837" height="540" alt="image" src="https://github.com/user-attachments/assets/d427a131-4432-4717-b5d7-2806f82b21d9" />


### 2. Create – Add Student
<img width="852" height="596" alt="image" src="https://github.com/user-attachments/assets/7312f658-14da-4ec0-b2ff-1146eb0dfdb2" />


### 3. Read – View Student Details
<img width="843" height="683" alt="image" src="https://github.com/user-attachments/assets/a74ed7ac-ba2a-42b8-9ca8-182b6e93d5f2" />


### 4. Update – Edit Student
<img width="826" height="488" alt="image" src="https://github.com/user-attachments/assets/f7f207fe-f291-402a-bc03-dfdca09e467e" />


### 5. Delete – Remove Student
<img width="845" height="518" alt="image" src="https://github.com/user-attachments/assets/9c3e26e7-2e13-4e2a-a0aa-0b564820f1d4" />



## RESULT
A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


