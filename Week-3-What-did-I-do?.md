# Maandag 3 april 2023

### Icon in browser

https://www.w3schools.com/howto/howto_html_favicon.asp#:~:text=A%20favicon%20is%20a%20small,like%20https%3A%2F%2Ffavicon.cc.

![image](https://user-images.githubusercontent.com/40611000/229531765-96e46eee-de80-462c-8807-2e03b8a1b29d.png)

![image](https://user-images.githubusercontent.com/40611000/229532267-56189052-3372-48cd-98de-4f9284d15889.png)

```HTML
<link rel="icon" type="image/png" href="/images/q.png">
```

### Downloadable

![dl](https://user-images.githubusercontent.com/40611000/230221710-1a37aaeb-2c7d-43f8-857e-e615b3da6325.PNG)

### Server worker changes

```JS
const CACHE_NAME = 'cash';

self.addEventListener('install', function(event) { 
    console.log('Service worker installing...');
    event.waitUntil(
        caches.open(CACHE_NAME).then(function(cache) {
            return cache.addAll([
                '/',
                '/images/bg.png',
                '/images/icon-192x192.png',
                '/images/q.png',
                '/manifest.json',
                '/style/style.css',
                '/scripts/main.js',
                '/offline'
            ]);
        })
    );
});

self.addEventListener('activate', function(event) {
    console.log('Service worker activating...');
    event.waitUntil(
        caches.keys().then(function(cacheNames) {
            return Promise.all(
                cacheNames.filter(function(cacheName) {
                    return cacheName.startsWith('cash-') && cacheName !== CACHE_NAME;
                }).map(function(cacheName) {
                    return caches.delete(cacheName);
                })
            );
        })
    );
});

self.addEventListener("fetch", (event) => {
  console.log("[Service Worker] Fetching...");

  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      if (cachedResponse) {
        const fetchPromise = fetch(event.request)
        .then((fetchedResponse) => {
          const cacheCopy = fetchedResponse.clone();
          caches.open(CACHE_NAME).then((cache) => cache.put(event.request, cacheCopy));
          return fetchedResponse;
        });
        return cachedResponse || fetchPromise;
      } else {
        return fetch(event.request)
          .then((fetchedResponse) => {
            const cacheCopy = fetchedResponse.clone();
            caches.open(CACHE_NAME).then((cache) => cache.put(event.request, cacheCopy));
            return fetchedResponse;
          })
          .catch(() => {
            return caches.match("/offline");
          });
      }
    })
  );
});


```