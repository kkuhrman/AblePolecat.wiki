If you have root access to the database server on your local machine, Able Polecat can create the project database and user for your project.

Otherwise, the project database and user will need to be created manually by a database administrator.

To create the database user, the following SQL can be modified with the name of the database, user name, password etc.
    --
    -- polecat_user.sql
    -- Able Polecat user
    --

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
    ON `polecat`.* TO 'polecat'@'localhost' IDENTIFIED BY 'password';

    INSERT INTO `polecat`.`user` (`userId`, `userAlias`, `clientId`, `userName`) VALUES ('0', 'System', 'Able Polecat', 'System');
    INSERT INTO `polecat`.`user` (`userId`, `userAlias`, `clientId`, `userName`) VALUES ('1', 'Anonymous', 'Able Polecat', 'Anonymous');