The following will eventually be a list of instructions on how to run the test server. These steps are tested and for Mac OS X.

## MySQL

The following list describes how to create a local MySQL instance on OS X to connect the test server to.

1. First, install MySQL with `brew install mysql`.
2. Run `mysql_secure_installation` to add a secure password.
3. Start the server with `mysql.server start`.
4. Connect to the server with `mysql -u root -p`.
5. Run `SET GLOBAL local_infile=1;` to allow local infile for data loading.
6. Run `ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password'` to allow Node.js to connect to database.
7. Follow up the previous command with `flush privileges;`
8. Exit MySql with `quit`.
9. Connect again with `mysql --local-infile=1 -u user -p` to allow local infile from the client side.
10. Create tables and load data as necessary.

