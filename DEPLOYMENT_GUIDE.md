# Deployment Guide - 404 Error Fix

## Problem
Your Spring Boot application was showing **404 errors** on Vercel because Vercel doesn't support Java/JVM runtime.

## Solution
Deploy to **Heroku** or **Render** (platforms that support Java).

---

## Option 1: Deploy to Heroku (Recommended)

### Prerequisites
- Heroku account (create at https://www.heroku.com)
- Heroku CLI installed (https://devcenter.heroku.com/articles/heroku-cli)
- Git installed

### Steps

1. **Login to Heroku**
   ```bash
   heroku login
   ```

2. **Create a new Heroku app**
   ```bash
   heroku create your-business-app
   ```
   Replace `your-business-app` with your desired app name.

3. **Add PostgreSQL Database**
   ```bash
   heroku addons:create heroku-postgresql:hobby-dev
   ```

4. **Set environment variables** (if needed)
   ```bash
   heroku config:set SPRING_DATASOURCE_URL=your_database_url
   heroku config:set SPRING_DATASOURCE_USERNAME=your_username
   heroku config:set SPRING_DATASOURCE_PASSWORD=your_password
   ```

5. **Deploy your application**
   ```bash
   git push heroku main
   ```

6. **View logs**
   ```bash
   heroku logs --tail
   ```

7. **Open your app**
   ```bash
   heroku open
   ```

---

## Option 2: Deploy to Render

### Prerequisites
- Render account (create at https://render.com)
- GitHub repository connected

### Steps

1. Go to https://render.com and sign up
2. Click **New +** → **Web Service**
3. Connect your GitHub repository
4. Select this repository: `Business_Management_Web_Application`
5. Configure:
   - **Name**: your-business-app
   - **Environment**: Java
   - **Region**: Choose closest region
   - **Branch**: main
   - **Build Command**: `mvn clean package -DskipTests`
   - **Start Command**: `java -Dserver.port=$PORT -jar target/BusinessProject-0.0.1-SNAPSHOT.jar`

6. Add environment variables:
   - `SPRING_DATASOURCE_URL`: your_database_url
   - `SPRING_DATASOURCE_USERNAME`: your_username
   - `SPRING_DATASOURCE_PASSWORD`: your_password

7. Click **Create Web Service** and wait for deployment

---

## Files Added

### 1. `Procfile`
- Tells Heroku how to run your Spring Boot application
- Configures the JVM arguments and JAR file location

### 2. `system.properties`
- Specifies Java 17 runtime
- Specifies Maven version for building

### 3. `vercel.json`
- Configuration for Vercel (if you still want to use it as a proxy)
- Note: Vercel still won't run Java directly, but this helps if using it with rewrites

---

## Database Configuration

Make sure your `application.properties` or `application.yml` is set up correctly:

```properties
spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
```

---

## Troubleshooting

### Application won't start
```bash
heroku logs --tail
```
Check the logs for errors related to:
- Database connection
- Missing environment variables
- Port configuration

### Port Issues
The `Procfile` automatically configures the port from the `$PORT` environment variable. No manual configuration needed.

### Database Connection Failed
- Verify database credentials in environment variables
- Check if database URL is correct
- Ensure PostgreSQL driver is in `pom.xml` (it is)

---

## Verify Deployment

Once deployed, visit your app URL and you should see:
- ✅ No 404 errors
- ✅ Home page loads successfully
- ✅ Database operations work
- ✅ Thymeleaf templates render correctly

---

## Next Steps

1. Choose Heroku or Render
2. Follow the deployment steps above
3. Test your application
4. Update your homepage URL in GitHub settings if needed

**Questions?** Check Heroku or Render documentation for more details.
