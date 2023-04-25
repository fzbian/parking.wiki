To deploy this code it is necessary to have installed some packages in our computer

Requirements
* MySQL
* Go
* Fyne

**Database**

After having everything installed, we will open **mysql** and we will have to create a database with the name we want, in my case I will use `parking`.

```sql
CREATE DATABASE parking;
```

After creating the database we will use it in the command line: 

```sql
USE database_name;
```

In the [db.sql](https://github.com/fzbian/parking/blob/main/db.sql) file we can see how the database is composed, so we will have to import this database line by line for the installation of this one.

**Code**

For the installation of Fyne we must follow the steps from its documentation at [https://developer.fyne.io/started/](https://developer.fyne.io/started/).

Then we will have to have Go, clearly, in our project we developed it in **Go 1.20.3** for what it is recommended to use this one to deploy the application.

Windows:
```bash
go build -ldflags "-H=windowsgui"
```

Linux:
```bash
go build
```

In each of the commands will create an executable for each of the operating systems respectively, remember that when compiling the **.env** configuration is saved from the point at which it was compiled, so if this information needs to be changed a new compilation is needed.