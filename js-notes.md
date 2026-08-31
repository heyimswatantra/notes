# JS Notes

### Closures:

- When a function is defined within another function, it retains access to the variables and parameters of the outer function, even after the outer function has finished executing. 
- That link, between the inner function and its scope inside the outer function is known as “closure”

- Lexical Scoping: A function's scope is set by where it is written in the code, not where it is called.
- State Retention: When an inner function uses a variable from an outer function, the runtime keeps that variable in memory instead of deleting it.
- Live References: Closures hold references to variables, not static values. If an outer variable changes later, the closure uses the newest value.

### Service workers:

- Service workers are scripts that run in the background of a web application, separate from the web page’s main thread, and provide features like offline caching, push notifications, and background synchronization.

- Register a service worker
    ```javascript
    if ('serviceWorker' in navigator) {
        navigator.serviceWorker.register('/sw.js');
    }
    ```
- Service Worker `(sw.js)`:

    ```javascript
    self.addEventListener('fetch', event => {
        event.respondWith(
            caches.match(event.request)
            .then(response => response || fetch(event.request))
            .catch(() => new Response('Offline', { status: 503 }))
        );
    });
    ```

- Common Use Case Examples
    1. Asset Caching: Store HTML, CSS, JavaScript, and images so the app loads when offline.
    2. Push Notifications: Receive updates from a server even when the web app is closed.
    3. Background Sync: Save user actions taken offline and send them to the server once connection returns.


### Dedouncing:

- Example: 
   ```js
    /**
     * @param {(...args: Array<unknown>) => unknown} func
     * @param {number} wait
     * @returns {(...args: Array<unknown>) => void}
     */
    export default function debounce(func, wait) {
        let timeoutId;

        return function (...args) {
            clearTimeout(timeoutId);

            timeoutId = setTimeout(() => {
            func.apply(args)
            }, wait)
        }
    }
    ```