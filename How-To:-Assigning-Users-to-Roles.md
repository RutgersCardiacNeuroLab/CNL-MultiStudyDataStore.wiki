Below are are sql scripts that you can theoretically run as-is in the Rutgers CNL database. 

**!!!NOTE THAT THESE SCRIPTS REPRESENT SETUP TASKS AND SHOULD NOT BE RUN BLINDLY ON AN ALREADY POPULATED DATABASE!!!**

Consider yourselves warned!

# Creating Roles

## ViewStudyData
```
CREATE ROLE IF NOT EXISTS 'ViewStudyData'@'localhost';
GRANT Select ON *.* TO 'ViewStudyData';
GRANT Show view ON *.* TO 'ViewStudyData';
```

## InsertStudyData
```
CREATE ROLE IF NOT EXISTS 'InsertStudyData'@'localhost';
GRANT Select ON *.* TO 'InsertStudyData';
GRANT Execute ON *.* TO 'InsertStudyData';
GRANT Show view ON *.* TO 'InsertStudyData';
```

## AdministerStudyStructure

```
CREATE ROLE IF NOT EXISTS 'AdministerStudyStructure'@'localhost';
GRANT ALL PRIVILEGES ON *.* TO 'AdministerStudyStructure';
GRANT Grant option ON *.* TO 'AdministerStudyStructure';
```

# Creating User Accounts
**NOTE: The password listed here is arbitrary. It is an exemplar of the kind of strong password I recommend for this system. Also including the PASSWORD EXPIRE directive forces the user to change their password immediately on their first login.**
```
CREATE USER IF NOT EXISTS 'matt'@'localhost' IDENTIFIED BY '//12-draw-HUMAN-chile-97//' PASSWORD EXPIRE;
CREATE USER IF NOT EXISTS 'anthony'@'localhost'   IDENTIFIED BY '//12-draw-HUMAN-chile-97//' PASSWORD EXPIRE;
CREATE USER IF NOT EXISTS 'jennifer'@'localhost'  IDENTIFIED BY '//12-draw-HUMAN-chile-97//' PASSWORD EXPIRE;
CREATE USER IF NOT EXISTS 'marsha'@'localhost'    IDENTIFIED BY '//12-draw-HUMAN-chile-97//' PASSWORD EXPIRE;
CREATE USER IF NOT EXISTS 'sabrina'@'localhost'   IDENTIFIED BY '//12-draw-HUMAN-chile-97//' PASSWORD EXPIRE;
```
# Assigning Users to Roles
```
/* Tony and Matt are granted administrator priviledges. They can add and maintain user accounts and create/modify study data in addition to everything other users can do. */
GRANT 'AdministerStudyStructure'@'localhost' TO 'matt'@'localhost';
GRANT 'AdministerStudyStructure'@'localhost' TO 'anthony'@'localhost';

/* grants Jen and Marsha role of InsertStudyData. In practice, they'll get the admin level access, but for illustrative purposes,  they fill the role of managing the data ingestion process as well as being able to use the data in stats programs */
GRANT 'InsertStudyData'@'localhost' TO 'jennifer'@'localhost';
GRANT 'InsertStudyData'@'localhost' TO 'marsha'@'localhost';

/* grants sabrina the base level role of ViewStudyData. assumes she will only be reading data from the database for analysis and not inserting data */
GRANT 'ViewStudyData'@'localhost' TO 'sabrina'@'localhost';

SHOW GRANTS FOR 'matt'@'localhost';
SHOW GRANTS FOR 'anthony'@'localhost';

SHOW GRANTS FOR 'jennifer'@'localhost'; 
SHOW GRANTS FOR 'marsha'@'localhost';  

SHOW GRANTS FOR 'sabrina'@'localhost';  
```