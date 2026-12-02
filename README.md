# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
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

<<<<<<< HEAD
## PROGRAM
=======
## PROGRAM - Views.py

```
from django.shortcuts import render, redirect
from .models import Student

# Read
def home(request):
    students = Student.objects.all()
    return render(request, 'home.html', {'students': students})

# Create
def add_student(request):
    if request.method == "POST":
        name = request.POST['name']
        age = request.POST['age']
        email = request.POST['email']
        course = request.POST['course']

        Student.objects.create(
            name=name,
            age=age,
            email=email,
            course=course
        )

        return redirect('/')

    return render(request, 'add.html')

# Update
def update_student(request, id):
    student = Student.objects.get(id=id)

    if request.method == "POST":
        student.name = request.POST['name']
        student.age = request.POST['age']
        student.email = request.POST['email']
        student.course = request.POST['course']

        student.save()
        return redirect('/')

    return render(request, 'update.html', {'student': student})

# Delete
def delete_student(request, id):
    student = Student.objects.get(id=id)
    student.delete()
    return redirect('/')


```


>>>>>>> 6bf836f (Abiram)



## OUTPUT

<<<<<<< HEAD
=======
<img src="123.png">
>>>>>>> 6bf836f (Abiram)


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


