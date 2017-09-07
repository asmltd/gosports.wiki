### Run the following commands to create Database and User 

Login to MySQL terminal as root : 

`$ mysql -uroot -p`

Create Database : 

`MySQL [(none)]> create database gosports;`



Create User : 

`MySQL [(none)]> CREATE USER 'gosports'@'localhost' IDENTIFIED BY 'g05ports';`



Grant permissions to user : 

`MySQL [(none)]> GRANT ALL PRIVILEGES ON gosports.* TO 'gosports'@'localhost' WITH GRANT OPTION;`



Login as new user and view database : 

`$ mysql -ugosports -p gosports`

`Enter password: `

`MySQL [gosports]> show tables;`

`MySQL [gosports]> exit`


### Add this on settings page

`DATABASES = {`

    `'default': {`

        `'ENGINE': 'django.db.backends.mysql',`

        `'NAME': 'gosports',`

        `'USER': 'gosports',`

        `'PASSWORD': 'g05ports',`

        `'HOST': '',  # Or an IP Address that your DB is hosted on ( default localhost )`

        `'PORT': '',  `

    `}`

`}`