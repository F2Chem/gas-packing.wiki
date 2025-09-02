The system will run on the F2 server, as part of an exists Django project.

The user will access it via a laptop adjacent to the filling station. The laptop is set up in "kiosk" mode so it can be left unattended without the user having to sign in every time he takes a weight. The user name is PP30Kiosk, and it opens up the Django project home page. In Kiosk mode only MS Edge can be used.

The balance server software is also running on the laptop. I have tested it, and this runs fine in kiosk mode, as it is running as a service.

The user must press the "print" button on the balance, which sends the current reading to the service on the laptop, which then puts the data into a SQL Server database on the server. The user must then click the button on the web page on the laptop to proceed; this will tell the Django app to collect the data from the database.