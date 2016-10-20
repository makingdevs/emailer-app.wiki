## Configuration for the app

```javascript
{
  "configMail.hostname" : "smtp.gmail.com",
  "configMail.port" : 587,
  "configMail.starttls" : "REQUIRED",
  "configMail.username" : "vonbertallanfylol@gmail.com",
  "configMail.password" : "Upiicsa2013",
  "mongo.uri" : "mongodb://localhost:27017",
  "mongo.db" : "emailerDevelop"
}
```

Run with:
`vertx run webserver.groovy -conf conf.json`