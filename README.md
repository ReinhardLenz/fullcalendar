# FullCalendar Ajax Php Mysql

FullCalendar with insert, add, edit and delete options (Ajax/PHP/Mysql)

FullCalendar is a jQuery plugin that provides a full-sized, drag & drop calendar. It uses AJAX to fetch events on-the-fly for each month and is easily configured to use your own feed format (an extension is provided for Google Calendar). It is visually customizable and exposes hooks for user-triggered events (like clicking or dragging an event). It is open source licensed under an MIT license.

![Diagram](images/calendar.jpg)


## MySQL database creation
Install PHP, MySQL. Then run following mysql commands:

mysql> create database fullcalendar;

mysql> use calendar;

mysql> CREATE TABLE events (id INT NOT NULL PRIMARY KEY AUTO_INCREMENT, 
title VARCHAR(100),
start DATE,
end DATE);

### Structure of mysql database

![Diagram](images/mysql-structure-nakyma.jpg)

### content of mysql database

![Diagram](images/mysql-nakyma.jpg)



## changes to be made to code before you implement to your website

Copy connect_DB.example.php to connect_DB.php
and insert your database credentials. Create folder structure as descripbed below.

To increase safety, the structure of the folder arranged, that the connect_DB.php is in a config folder outside of fullcalendar folder.

## Directory structure

    ├── www/

        ├── templates/

                ├── header.php

                ├── footer.php

            └── calendar/

                ├── config/

                    ├── connect_DB.php

                └── fullcalendar/

                    ├── .git

                    ├── README.md

                    ├── calendar.php
                    
                    └── ...

Source code taken from https://github.com/ikr0m/fullcalendar and changed.


For correct git update, then in VS code, the directory is selected like this:


![Diagram](images/VS_code_calendar_folder.jpg)


Used http://fullcalendar.io/ fullcalendar javascript library.
