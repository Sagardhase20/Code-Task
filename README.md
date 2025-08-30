# Code-Task

#Installation

Setup Python version along with django for phpmyadmin

# Creating virtual environment named as provenv

bash
python -m venv venv_name


Install all the required libraries from requirements.txt


bash
pip install -r requirements.txt


# Created a project in the designated folder named project101

bash
django-admin startproject project_name


# create an app in the project folder

bash
django-admin startapp app_name


Then added these app in the projects settings.py installed_apps section

Created a urls.py manually in the app and these urls.py file is mapped in the projects urls.py

Then written all the views along with the mapped urls with the views

# Authenticate username and password

bash
username: abc@gmail.com
password: 123456


# Check in Postman 

bash
curl --location 'http://127.0.0.1:8000/task1/blogs' \
--header 'Authorization: Basic YWJjQGdtYWlsLmNvbToxMjM0NTY=' \
--form 'title="One Piece"' \
--form 'content="gvfbksdnksnvdf"' \
--form 'author_id="8"' \
--form 'documents="[{\"documentType\":0,\"documentFile\":{}}]"' \
--form 'documentFile00=@"postman-cloud:///1f046c54-797f-4cd0-ab6d-fdfff3745488"'



bash
curl --location 'http://127.0.0.1:8000/task1/blogs' \
--data ''


bash
curl --location --request PUT 'http://127.0.0.1:8000/task1/blogs' \
--header 'Content-Type: text/plain' \
--header 'Authorization: Basic YWJjQGdtYWlsLmNvbToxMjM0NTY=' \
--data '{
    "id":"5",
    "title":"supreme ruler",
    "content":"dsfgdsghjfhhjfdhdhfjydhguthffg",
    "published_date":"2025-02-24",
    "author":1

}'


bash
curl --location --request DELETE 'http://127.0.0.1:8000/task1/blogs' \
--header 'Content-Type: text/plain' \
--header 'Authorization: Basic YWJjQGdtYWlsLmNvbToxMjM0NTY=' \
--data '{
    "id":5,
    "author":1
}'


bash
curl --location --request GET 'http://127.0.0.1:8000/task1/blogs' \
--header 'Content-Type: application/json' \
--header 'Authorization: Basic YWJjQGdtYWlsLmNvbToxMjM0NTY=' \
--data '{
    "id":1
}'


bash
curl --location 'http://127.0.0.1:8000/task1/author' \
--data-raw '{
    "userName":"KISHIMOTO",
    "email":"ninja@gmail.com"
}'


bash
curl --location 'http://127.0.0.1:8000/task1/author' \
--data ''



bash
curl --location --request PUT 'http://127.0.0.1:8000/task1/author' \
--form 'id="1"' \
--form 'userName="Vikir Baskerville"' \
--form 'email="vikir@gmail.com"' \
--form 'author_photo="[{\"documentType\":0,\"documentFile\":{}}]"' \
--form 'documentFile00=@"postman-cloud:///1f04763d-59ee-44a0-bede-b0072c890262"'
