# Welcome to the django_template wiki!
I pritty much just followed --> [this](https://docs.djangoproject.com/en/3.1/intro/tutorial01/) <--
## Step One: Creating the Project
```
django-admin startproject django_template
```
I entered this into the Command Prompt in the directory that I wanted the project to go in.
## Step Two: Test if it Works
```
python manage.py runserver
```
## Step Three: Creating a Virtual Environment
View --> [source](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/) <--
```
python -m venv env
```
You could argue this should have come earlier, but I kind of wanted to have it placed inside the project folder.
## Step Four: Creating your App
```
python manage.py startapp mysite
```