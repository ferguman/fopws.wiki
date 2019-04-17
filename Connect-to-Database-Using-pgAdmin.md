# PgAdmin

Download and install PgAdmin

# Connect to fop Database (Mac OS X)

Note: These instructions are based upon [[https://www.linode.com/docs/databases/postgresql/securely-manage-remote-postgresql-servers-with-pgadmin-on-macos-x/ | securely manage remote postgresql servers

```ssh -L 8080:127.0.0.1:5432 [Your server account username]@[Your server URL]``` - Setup an SSH tunnel between your local machine and your Postgresql server.  Note that the local port 8080 can be whatever you want. The remote port 5432 is the Postgresql access port on the server.

Now open PgAdmin and create a new server.  Specify the following information on the new server panel:

![New Server General Settings](https://github.com/ferguman/fopws/blob/master/docs/New_Server_General.png)

![New Server General V2](https://github.com/ferguman/fopws/blob/0945ecf1b522a8400bae84e1f76c5a1470adfaee/docs/New_Server_General.png)

![New Server Connection Settings](https://github.com/ferguman/fopws/blob/master/docs/New_Server_Connection.png)



