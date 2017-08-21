### historia

2009 nodejs + commonjs  - import bibliotek z poziomu node (require, exports)

2011 browserify

2011 AMD,Asynchronous Module Definition - ładowanie modułow z poziomu przeglądarki (wykorzystane w requirejs - doładowywanie po załadowanie aplikacji)

2012 webpack - ładuje nie tylko pliki .js, ale css, zdjęcia, html

2015 ES6 - zaproponowano nowy system do importowania plików modułów

     webpack ver2
	 
### ogólne info

- narzedzie budujace projekt (nie tylko .js)	 

- umozliwia przetwarzenia plików styli, czcionek, plików statycznych

### instalacja

- zainstaluj nodejs

- zainstaluj wersję v2 (domyslnie sciagana v1)

```
npm install webpack@2.1.0-beta.15 -g
```

### użycie webpack - HelloWorld

```
webpack app.js app.bundle.js

node app.bundle.js

```