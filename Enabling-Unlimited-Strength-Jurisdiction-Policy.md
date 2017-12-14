## Oracle Java

### Before Java 8 Update 151

### Java 8 Update 151 and higher
The Unlimited Strength Jurisdiction Policy is included but not used by default. To enable it, you need to edit the `java.security` file in `<java_home>/jre/lib/security` (for JDK) or `<java_home>/lib/security` (for JRE). Uncomment (or include) the line:
```bash
crypto.policy=unlimited
```

### Java 9
Should be enabled by default.

## OpenJDK
Should be enabled by default.