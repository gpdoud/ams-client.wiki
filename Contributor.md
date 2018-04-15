# Being a contributor

This page explains how to contribute to the project. It should be read and understood by anyone wishing to work on this project.

## Prerequisite software required

To work on the project, there is a set of software that you'll need on your workstation. It is all free, but if you don't already have it, expect to spend some time downloading and installing it.
)
### SQL Server

The current database for AMS is SQL Server 2017 Express though any version of SQL Server 2017 will do. You can do the express install to get everything setup.

It is very helpful, but not required, that you also install SQL Server Management Studio (SSMS) 2017. Maintaining the data in SQL Server can be done within Visual Studio, but is easier with SSMS.

[SQL Server 2017 Express Download](https://go.microsoft.com/fwlink/?linkid=853017)  
[SQL Server Management Studio 2017 Download](https://go.microsoft.com/fwlink/?linkid=870039)  

#### Configuring SQL Server for SQL Authentication

While in development mode, it is fine to rely on the default Windows authentication mode, but in production, the application uses SQL authentication which is NOT turned on by the default installation. It is suggested that, at least for future development work, the SQL Server allow SQL authentication also.

1. Open **SQL Server Management Studio**
2. Right-click the top node in the **Object Explorer** and select **Properties**
3. In Server Properties, select **Security**
4. In Server Authentication, select **SQL Server and Windows Authentication Mode**
5. Click OK
6. Click OK to message about changes not taking effect until SQL Server is restarted
7. Win+R to open run dialog
8. Type `services.msc` and enter (services display)
9. Scroll down to **SQL Server (SQLEXPRESS)**
10. Right-click and click **Restart**
11. Close **services**
12. Restart SSMS and login
13. In Object Explorer, expand **Security**
14. Right-click on **Logins** and select **New Logins**
15. In Login name type `ams`
16. Click on **SQL Server authentication**
17. In **Password** and **Confirm Password** type `ams`
18. Uncheck **Enforce Password Policy**
19. Click **Server Roles** (select a page)
20. Check **sysadmin**
21. Click Ok

### Node.js

Node is required to develop with Angular. Generally, you should have the long-term support (LTS) version of node.

[Node](https://nodejs.org/dist/v8.11.1/node-v8.11.1-x64.msi)

### Typescript

Typescript is the language used to develop Angular the product and the language used to develop with Angular. It is not absolutely required to download Typescript separately for the project at this time, but it is likely that we'll want to upgrade the version of Typescript used in the application.

*Note: contributors should not upgrade components like Typescript without specific tasks specifying to do so.*

`npm install typescript -g`

### Angular
### Visual Studio

## Pulling the repos from GitHub

The first step is to clone the two repos from GitHub to your workstation