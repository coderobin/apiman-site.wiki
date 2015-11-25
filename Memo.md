# apiman

## To do:

1. apiman configuration need automate: including Organizations, Applications, Services etc.

## Notes:

```
diff standalone-apiman.xml standalone-apiman.xml.orig 
34,36c34,35
<             <!--keystore path="apiman.jks" relative-to="jboss.server.config.dir" keystore-password="secret"
<               alias="apimancert" key-password="secret" /-->
<             <keystore path="keystore.jks" relative-to="jboss.server.config.dir" keystore-password="password" />
---
>             <keystore path="apiman.jks" relative-to="jboss.server.config.dir" keystore-password="secret"
>               alias="apimancert" key-password="secret" />
420c419
<         <enabled>false</enabled>
---
>         <enabled>true</enabled>
426c425
<         <kc:auth-server-url>https://192.168.59.103:8443/auth</kc:auth-server-url>
---
>         <kc:auth-server-url>/auth</kc:auth-server-url>
```


```
diff apiman.properties apiman.properties.orig 
13,14c13,14
< apiman.es.host=elasticsearch
< apiman.es.port=9200
---
> apiman.es.host=localhost
> apiman.es.port=19200
22,23c22
< #apiman.hibernate.dialect=io.apiman.manager.api.jpa.ApimanH2Dialect
< apiman.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
---
> apiman.hibernate.dialect=io.apiman.manager.api.jpa.ApimanH2Dialect
155,158d153
< 
< # custom parts
< apiman-gateway.public-endpoint=https://192.168.59.103:9443/apiman-gateway/
< 

```

## Infra

1. Docker Swarm
2. K8
3. Nomad