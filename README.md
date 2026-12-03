# TITAN Books

## v100
- Version label in the app header now v100 (was "v0.2 trial").
- Service worker: caches only successful GET responses, falls back to the cached app shell offline, takes control immediately, cache renamed titan-books-v100.
- Headless load check: no script errors (only a file:// manifest CORS notice that does not happen on https).
