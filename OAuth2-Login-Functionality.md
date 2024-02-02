Handling Logins:  https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/config/annotation/web/builders/HttpSecurity.html#oauth2Login(org.springframework.security.config.Customizer) 
<br><br>
Handling Logouts: https://docs.spring.io/spring-security/reference/servlet/authentication/logout.html
<br><br>

## SecurityConfig.java
Sets HTTP parameters
- Set pro.html to require authentication while every other endpoint is available
- Use OAuth2 for login authentication
- Uses the default "/logout" endpoint and, when successful, redirect back to the main site
<br><br>
