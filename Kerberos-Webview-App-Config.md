## Configuration

### 1 Dependencies

The Kerberos Webview Sample needs JKS keystores. If you are using a web server to handle SSL, then you won't need one, otherwise you need at least 1. Please see the [[Keystores|Keystores]] page for instructions.

### 2 Application Properties

Please see [[Editing Application Properties|Edit-App-Props]] for general instructions regarding editing and the location of the `application.properties` file, and the common Spring Boot properties set across all applications.

#### 2.1 System Properties

If you are not using your machine's default Kerberos configuration, set the `java.security.krb5.conf` system property to point to the full path of your configuration on the command line or in the launcher script.

If you want to capture debug output from the JVM's Kerberos and JGSS subsystems, set the `sun.security.jgss.debug` and `sun.security.krb5.debug` system properties to `true` on the command line or in the launcher script.

#### 2.2 Logger Settings

The table below shows the recommended logger settings. These are [common properties to Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html) but with recommended values for this sample application.

Setting | Description | Sample Value
:------ | :---------- | :-----------
`logging.file` | File name for the log file | `spring-security-kerberos-webview-sample.log`
`logging.path` | Directory to store log files in | `${user.dir}/logs`

Individual loggers can be tuned to a specific level. Prefix all logger names with `logging.level.` and use the logger name given below.

Logger Name | Description | Recommended Value
:---------- | :---------- | :----------------
`com.github.argherna` | Base logger for this sample application | `debug`
`org.springframework` | Base logger for the Spring framework; can be 'noisy' | `warn`
`org.springframework.security.kerberos` | Base logger for the Spring Security Kerberos library | `info`
