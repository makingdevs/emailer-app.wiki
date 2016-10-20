## Configuration for the app

```javascript
{
  "configMail.hostname" : "smtp.gmail.com",
  "configMail.port" : 587,
  "configMail.starttls" : "REQUIRED",
  "configMail.username" : "youremail@domain.com",
  "configMail.password" : "password",
  "mongo.uri" : "mongodb://localhost:27017",
  "mongo.db" : "databaseName"
}
```

Run with:
`vertx run webserver.groovy -conf conf.json`