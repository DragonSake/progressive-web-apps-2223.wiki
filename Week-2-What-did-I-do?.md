# Maandag 27 maart 2023

### Random quote

```JS
app.get('/random', async function(req, res) {
  const counter = Math.floor(Math.random() * data.length);
  res.render('random', {data, counter});
});
```

### Service Worker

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

# Dinsdag 28 maart 2023
