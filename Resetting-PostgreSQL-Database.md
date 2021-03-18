# Completely Reset PostgreSQL
This is the wiki page on how to completely reset your database inside the docker image.

## Step 1:
1. **DELETE ANY AND ALL MIGRATIONS FOLDERS IN THE PROJECT IF ANY EXIST**
2. Delete the running docker container using the docker UI or by using docker-compose down in the project ERP directory. (easier with the UI)
3. Delete any image of the docker container found in the "images" tab in the UI (we're starting from scratch here)

## Step 2:
Now you should be clean and ready to start a new docker image
1. Using the command line, go into the project directory and inside the ERP folder
2. Run the command < docker-compose build >
3. Wait for it to finish
4. Run the command < docker-compose up >

After this step, you should have a brand new container running with a brand new db. You'll know everything went well if inside the terminal it says "18 unapplied migrations" and it gives you the localhost address.

## Step 3:
Now the boring part is applying all the new migrations. Run the following commands **in the web CLI** in this order (I'm not sure if the order is necessary but this one worked for me)
1. python manage.py makemigrations
2. python manage.py migrate
3. python manage.py make migrations utils
4. python manage.py migrate utils
5. python manage.py make migrations inventory
6. python manage.py migrate inventory
7. python manage.py make migrations accounting
8. python manage.py migrate accounting
9. python manage.py make migrations manufacturing
10. python manage.py migrate manufacturing
11. python manage.py make migrations sales
12. python manage.py migrate sales

After this, your db should be up and running with the latest models. I'd recommend creating a superuser using the **web CLI** with the command < python manage.py createsuperuser > and following the instructions.

# Step 4:
The last step is setting up the groups/permissions so that you can see all the tabs using the admin user. 
1. Open up the web part and log in using the superuser account
2. Go to "localhost:8000/admin/"
3. Create 3 groups:
     - inventory_account
     - manufacturing_account
     - sales_account
4. Click on Users and on your user
5. In the groups section, move all the groups to your user.

Your user will now have every (current) access to the website.