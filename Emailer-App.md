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
    "connection_string" : "mongodb://localhost:27017",
    "db_name" : "emailerDevelop"
  },
  "server": {
    "baseUrl" : "http://localhost:8000",
    "fromEmail" : "user@gmail.com"
  }
}

```

Run with:
`vertx run webserver.groovy -conf conf.json`