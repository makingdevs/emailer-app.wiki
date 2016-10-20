## Configuration for the app

Should be exist a file named _conf.json_, and should be ignored.

```javascript
{
  "mail" : {
    "hostname" : "smtp.gmail.com",
    "port" : 587,
    "starttls" : "REQUIRED",
    "username" : "user@gmail.com",
    "password" : "password"
  },
  "mongo" : {
    "uri" : "mongodb://localhost:27017",
    "db" : "db_name"
  }
}
```

Run with:
`vertx run webserver.groovy -conf conf.json`