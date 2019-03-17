# Build
!! Before you can start you need to have on your PC:
* `Java 1.8` or higher
* `Maven`
* `NPM`
* `Tomcat` (tested on version 8.5)
* `MySql`/`MariaDB` server

## Build
`cd sources`
`mvn clean install`
This sequence creates `war` file `sources/imiger-core/target/imiger.war` which can be deployed directly to Tomcat

# Initialize Database
Environment variables:
* JDBC_DATABASE_PASSWORD
* JDBC_DATABASE_USERNAME
* JDBC_DATABASE_URL (example: `jdbc:mysql://localhost/db_name?useUnicode=true&characterEncoding=UTF-8&serverTimezone=UTC`
* (optional) INIT_DB=true – will automatically execute db init script `sources/imiger-core/src/main/resources/create_table.sql`

# Optional Configuration
When application is not running on localhost you need to change `APP_HOME_URL` in `sources/imiger-core/src/main/webapp/WEB-INF/web.xml`
Database configuration is in  `sources/imiger-core/src/main/resources/mybatis-config.xml` where you can change:
* schema
* creadentials
* database url
# Get started in IntelliJ IDEA
This manual was written for IntelliJ IDEA 2018.3.3 (Ultimate Edition)
1. Open `sources` directory in IntelliJ
2. Build configuration:
   a. Open `Run -> Edit Configurations`
   b. Add new configuration: `+ button -> Tomcat Server -> Local`
   c. On Server tab `Configue` Application Server
   ![IntelliJ application server configuration](https://github.com/ReliSA/IMiGEr/blob/ec5ec4d71f3cb89bf2a5869997d8664ca1295761/documents/wiki%20images/application_server_config.png)

   d. On Server tab `Open browser -> URL -> http://localhost:8080/imiger`

   e. On Server tab `Before launch` remove Build Goal

   f. On Server tab `Before launch -> + button -> Run maven goal -> Command Line -> Install` 

   e. On Deployment tab `+ button -> External Source -> Path to imiger.war`
   g. On Deployment tab `+ button -> External Source -> Path to imiger.war`

   f. On Deployment tab `Application context` = `/imiger`
   h. On Deployment tab `Application context` = `/imiger`