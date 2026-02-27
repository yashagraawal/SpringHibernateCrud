# SpringHibernateCrud (POC/Reproducer)

Traditional Spring MVC application using **Hibernate Session API** (no JPA repository layer) for CRUD on `users`, packaged as a WAR for JBoss EAP.

## What this app does
- Shows all users
- Creates a user
- Updates a user
- Deletes a user

Main endpoint: `/SpringHibernateCrud/users`

## Key files and purpose

- `src/main/java/org/springhibernatecrud/Users.java`  
  Entity/model mapped to `users` table.

- `src/main/java/org/springhibernatecrud/CrudController.java`  
  Spring MVC controller for list/create/update/delete HTTP endpoints.

- `src/main/java/org/springhibernatecrud/UserService.java`  
  Business + DB logic using Hibernate `Session` with **manual transaction handling** (`begin/commit/rollback`).

- `src/main/webapp/WEB-INF/web.xml`  
  Web app deployment descriptor.
  - `servlet` (`DispatcherServlet`): front controller.
  - `servlet-mapping` (`/`): routes all requests through Spring MVC.

- `src/main/webapp/WEB-INF/dispatch-servlet.xml`  
  Spring MVC + Hibernate wiring.
  - `mvc:annotation-driven`: enables `@Controller`, `@RequestMapping`, binding, etc.
  - `context:component-scan`: finds controller/service classes.
  - `dataSource` (`JndiObjectFactoryBean`): looks up JBoss datasource.
  - `sessionFactory` (`LocalSessionFactoryBean`): creates Hibernate `SessionFactory` from `hibernate.cfg.xml`.
  - `InternalResourceViewResolver`: resolves JSP views from `/WEB-INF/views/*.jsp`.

- `src/main/resources/hibernate.cfg.xml`  
  Hibernate core config.
  - `hibernate.dialect`: SQL dialect (MySQL).
  - `hibernate.show_sql`: prints SQL in logs.
  - `hibernate.format_sql`: pretty SQL logs.
  - `mapping class`: entity mapping (`Users`).

- `src/main/webapp/WEB-INF/jboss-web.xml`  
  JBoss-specific WAR config.
  - `context-root`: app URL base (`/SpringHibernateCrud`).

- `src/main/webapp/WEB-INF/views/index.jsp`  
  Simple JSP UI for CRUD form + users table.

- `pom.xml`  
  Maven build + dependencies, WAR packaging.

## About `persistence.xml`
- This project is configured for **direct Hibernate SessionFactory**, so `persistence.xml` is **not used**.
- If someone wants JPA-style bootstrap, they can reintroduce `persistence.xml` and switch to `EntityManagerFactory`.

## Required changes on your machine

1. Configure JBoss datasource JNDI name used by app:
   - `java:jboss/datasources/MysqlDS`
2. Ensure MySQL schema/table exists (SQL below).
3. If your datasource/JNDI name differs, update:
   - `src/main/webapp/WEB-INF/dispatch-servlet.xml`
4. If you want different app URL, update:
   - `src/main/webapp/WEB-INF/jboss-web.xml` (`context-root`)
5. Build/deploy:
   - `mvn clean package`
   - Deploy `target/SpringHibernateCrud.war` to JBoss EAP 8.1

## DB SQL (minimum)

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    age INT,
    email VARCHAR(255) NOT NULL UNIQUE,
    location VARCHAR(255)
);
```
