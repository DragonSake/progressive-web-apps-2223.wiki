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
