The system will run on the F2 server, as part of an exists Django project.

The user will access it via a laptop adjacent to the filling station. The laptop is set up in "kiosk" mode so it can be left unattended without the user having to sign in every time he takes a weight. The user name is PP30Kiosk, and it opens up the Django project home page. In Kiosk mode only MS Edge can be used.

The balance server software is also running on the server as a service. It knows the IP address of the balance, and on start up, it notifies the balances that it is present; the balance then knows to send data to it.

The user must press the "print" button on the balance, which sends the current reading to the service on the server, which then puts the data into a SQL Server database. The user must then click the button on the web page; this will tell the Django app to collect the data from the database. The user will see it on the webpage and can verify it is there before proceeding.