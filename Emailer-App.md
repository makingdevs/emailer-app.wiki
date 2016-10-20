## Configuration for the app

```javascript
{
  "mail" : {
    "hostname" : "smtp.gmail.com",
    "port" : 587,
    "starttls" : "REQUIRED",
    "username" : "vonbertallanfylol@gmail.com",
    "password" : "Upiicsa2013"
  },
  "mongo" : {
    "uri" : "mongodb://localhost:27017",
    "db" : "emailerDevelop"
  }
}
```

Run with:
`vertx run webserver.groovy -conf conf.json`