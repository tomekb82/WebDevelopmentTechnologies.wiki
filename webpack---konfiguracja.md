
### konfiguracja

- plik webpack.config.js

- ma strukturę modułu  w nodejs

```
module.exports = {

   entry: './src/app.js', // punkty wejścia, nazwy plików, definiowane od folderu głównego
   output: {              // nazwa pliku do którego webpack będzie kompilował
	filename: 'app.bundle.js',
	path: './build'
   } 
}
```

- kompilacja

```
webpack --config config/webpack.config.js
```

- w package.json dodajemy skrypt uruchamiający webpacka

```
"scripts" :{
	"build" : "webpack --config config/webpack.config.js"
}
```

- uruchomienie

```
npm run build
```

- weryfikacja konfiguracji webpacka: paczka 'webpack-validator'

```
npm install webpack-validator --save-dev
```

- dodanie walidatora do projektu

```
var validator = require('webpack-validator');


module.exports = validator({

   entry: './src/app.js', // punkty wejścia, nazwy plików, definiowane od folderu głównego
   output: {              // nazwa pliku do którego webpack będzie kompilował
	filename: 'app.bundle.js',
	path: './build'
   } 
});

```

- parametryzacja ścieżki absolutnej w node

```
var path = require('path'); // wbudowane w node, mozna wykorzystac do budowania sciezek

__dirname // wbudowane w node

...
path: path.join(__dirname, '..', 'build')

```