# Maandag 20 maart 2023

### Install Node

https://nodejs.org/en/docs/guides/getting-started-guide

***

### Create file with the name app.js and add this code in it

```JS
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

***

### Visit web server

http://localhost:3000

***

### Install express

https://expressjs.com/en/starter/installing.html

***

# Dinsdag 21 maart 2023

### Fetch

https://www.npmjs.com/package/node-fetch

```JS
import fetch from 'node-fetch';
```

***

### Create partials

https://dev.to/yogesnsamy/how-to-add-custom-css-javascript-files-to-an-expressjs-app-48cp

https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Single Page App</title>
  <link rel="stylesheet" href="./style/style.css">
</head>

<body>
```

```HTML
<footer>
    <p>© 2023 Tingting Li</p>
  </footer>
  </body>
  
  </html>
```

***

### Adding CSS to EJS

https://stackoverflow.com/questions/18629327/adding-css-file-to-ejs

```JS
app.use( express.static( "public" ) );
```

***

### Routes

https://stackoverflow.com/questions/15350025/express-js-single-routing-handler-for-multiple-routes-in-a-single-line

```JS
app.get('/', async function(req, res) {
  res.render('index', {data});
});

app.get('/1', async function(req, res) {
  res.render('next', {data});
});

app.get('/random', async function(req, res) {
  res.render('random', {data});
});
```