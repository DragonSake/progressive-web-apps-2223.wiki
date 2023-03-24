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

### Create partials

https://dev.to/yogesnsamy/how-to-add-custom-css-javascript-files-to-an-expressjs-app-48cp

https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application

***

### Adding CSS to EJS

https://stackoverflow.com/questions/18629327/adding-css-file-to-ejs