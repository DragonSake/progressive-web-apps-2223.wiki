# Maandag 27 maart 2023

### Random quote

Give the quotes in the array a number and give counter a random number

```JS
app.get('/random', async function(req, res) {
  const counter = Math.floor(Math.random() * data.length);
  res.render('random', {data, counter});
});
```

### Service Worker

https://web.dev/learn/pwa/service-workers/

https://www.youtube.com/watch?v=6s697AJdlB8

Save the style.css and main.js in the cache

```JS
self.addEventListener('install', function(event) { 
    console.log('Service worker installing...');
    event.waitUntil(
        caches.open('cash').then(function(cache) {
            return cache.addAll([
                '/',
                '/style/style.css',
                '/scripts/main.js'
            ]);
        })
    );
});

self.addEventListener('activate', function(event) {
    console.log('Service worker activating...');
});
```

```JS
if ('serviceWorker' in navigator) {
  window.addEventListener('load', function() {
      navigator.serviceWorker.register('/sw.js')
          .then(function(registration) {
              console.log('Service worker registered:', registration);
          })
          .catch(function(error) {
              console.error('Service worker registration failed:', error);
          });
  });
}
```

***

# Dinsdag 28 maart 2023

### Filtering of the array (with help of Janno)

It deletes every quote that has more than 99 characters and makes a new array of it.

```JS
function filterData(data) {
  const filtered = data.filter(quote => quote.text.length < 100);
  let counter = Math.floor(Math.random() * filtered.length);
  return filtered[counter];
}
```

***

### Every author that has null, change it to 'Onbekend' (with help of Jeffrey)

I found out that you can use an if else in EJS.

https://stackoverflow.com/questions/8216918/can-i-use-conditional-statements-with-ejs-templates-in-jmvc

```EJS
<figcaption>~ <% if(result.author){  %>
        <%= result.author %>
        <% }else{ %>
          Onbekend
        <% } %></figcaption>
```

***

### 10 quotes

Makes a list of quotes in the array, starting with the second quote

```HTML
<ul>
        <li><h2>
          <%= data[1].text %>
        </h2>
        <p>~ <%= data[1].author %></p>
        </li>
        <li><h2>
          <%= data[2].text %>
        </h2>
        <p>~ <%= data[2].author %></p>
        </li>
        <li><h2>
          <%= data[3].text %>
        </h2>
        <p>~ <%= data[3].author %></p>
        </li>
        <li><h2>
          <%= data[4].text %>
        </h2>
        <p>~ <%= data[4].author %></p>
        </li>
        <li><h2>
          <%= data[5].text %>
        </h2>
        <p>~ <%= data[5].author %></p>
        </li>
        <li><h2>
          <%= data[6].text %>
        </h2>
        <p>~ <%= data[6].author %></p>
        </li>
        <li><h2>
          <%= data[7].text %>
        </h2>
        <p>~ <%= data[7].author %></p>
        </li>
        <li><h2>
          <%= data[8].text %>
        </h2>
        <p>~ <%= data[8].author %></p>
        </li>
        <li><h2>
          <%= data[9].text %>
        </h2>
        <p>~ <%= data[9].author %></p>
        </li>
        <li><h2>
          <%= data[10].text %>
        </h2>
        <p>~ <%= data[10].author %></p>
        </li>
      </ul>
```

***

### Manifest


A manifest provides information to a web browser or a web app about the application's metadata. It is used to define the web's appearance when it is downloaded as a standalone app.

https://app-manifest.firebaseapp.com/

https://www.simicart.com/manifest-generator.html/

https://manifest-gen.netlify.app/

```JSON
{
  "name": "Single Page App",
  "short_name": "SPA",
  "start_url": "/",
  "display" : "standalone",
  "theme_color" : "#ffed00",
  "background_color" : "#ffffff",

  "icons": [
  {
    "src": "/images/icon-192x192.png",
    "type": "image/png",
    "sizes": "192x192"
  },
  {
    "src": "/images/icon-256x256.png",
    "type": "image/png",
    "sizes": "256x256"
  },
  {
    "src": "/images/icon-384x384.png",
    "type": "image/png",
    "sizes": "384x384"
  }
  ,
  {
    "src": "/images/icon-512x512.png",
    "type": "image/png",
    "sizes": "512x512"
  }
]
}
```