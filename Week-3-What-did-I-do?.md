# Maandag 3 april 2023

### Icon in browser

https://www.w3schools.com/howto/howto_html_favicon.asp#:~:text=A%20favicon%20is%20a%20small,like%20https%3A%2F%2Ffavicon.cc.

![image](https://user-images.githubusercontent.com/40611000/229531765-96e46eee-de80-462c-8807-2e03b8a1b29d.png)

![image](https://user-images.githubusercontent.com/40611000/229532267-56189052-3372-48cd-98de-4f9284d15889.png)

```HTML
<link rel="icon" type="image/png" href="/images/q.png">
```

***

### Downloadable

![dl](https://user-images.githubusercontent.com/40611000/230221710-1a37aaeb-2c7d-43f8-857e-e615b3da6325.PNG)

***

### Server worker changes (with help of Jeffrey)

If you are offline, check if there is a cache saved else show the offline page.

When you are going from offline to online on the random page, then reload the quotes.

![offline](https://user-images.githubusercontent.com/40611000/230223696-6ec62b78-0699-4a20-aa22-3ac389cddabb.PNG)

https://developer.chrome.com/docs/workbox/caching-strategies-overview/

https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Offline_Service_workers#lifecycle_of_a_service_worker

https://stackoverflow.com/questions/64483524/service-worker-not-returning-custom-offline-page-it-is-instead-returning-the-def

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

***

### Activity diagram

***

### Minify using gulp

https://gulpjs.com/docs/en/getting-started/quick-start/

```JS
import gulp from 'gulp';
import { uglify } from 'gulp-uglify';
import { rename } from 'gulp-rename';
import { cssnano } from 'gulp-cssnano';

gulp.task('minify-js', function() {
    return gulp.src('src/*.js')
      .pipe(uglify())
      .pipe(rename({ suffix: '.min' }))
      .pipe(gulp.dest('dist'));
  });

gulp.task('minify-css', function() {
  return gulp.src('src/*.css')
    .pipe(cssnano())
    .pipe(rename({ suffix: '.min' }))
    .pipe(gulp.dest('dist'));
});

gulp.task('default', gulp.series('minify-js', 'minify-css'));
```

Before

![before](https://user-images.githubusercontent.com/40611000/230232485-d9f953e6-352e-477b-90d6-c013a32dcffb.PNG)

After

![after](https://user-images.githubusercontent.com/40611000/230232511-a8eb5a05-9359-45f9-87ea-09abc03eac3d.PNG)

***

### Server online

https://progressive-web-apps-2223-us7g.onrender.com