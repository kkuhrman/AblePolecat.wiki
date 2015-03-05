Able Polecat projects can share a database, but it is often desirable to use a different database and user for each project. The database(s) and user(s) can have any permitted names and these must be defined in the `<locaters>` section of the local project configuration file.

To create the database user, the following SQL can be modified with the name of the database, user name, password etc.

    GRANT 
      SELECT, 
      INSERT, 
      UPDATE, 
      DELETE, 
      CREATE, 
      DROP, 
      INDEX, 
      ALTER, 
      LOCK TABLES, 
      CREATE TEMPORARY TABLES 
    ON `databasename`.* TO 'username'@'localhost' IDENTIFIED BY 'password';