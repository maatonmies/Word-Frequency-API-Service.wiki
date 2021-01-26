**Prerequisites**

The API runs on .NET Core and it reads/writes to an MS SQL database on the local server (localdb)\mssqllocaldb
so you will need Visual Studio and optionally SQL Server Management Studio.

**To run the API Service**

Everything should work out of the box using IIS Express. The local database and table gets created automatically on start up if it doesn't exist and the app redirects straight to the Swagger UI which should be pretty self-explanatory. It also starts up using Docker Desktop without any issues, although I have not set up the local db for Docker yet so requests will fail, only IIS is supported for now. 