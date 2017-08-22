


### optymalizacja procesu budowanie projektu

- dodajemy nowy punkt wejścia w webpack - aby zewnętrzne biblioteki były ładowane poza aplikacja

(np. usuniecie importu angulara z aplikacji)

```
entry: {
	app: './src/app.js',
	vendor: './src/vendor.js'
},

output: {
  filename: '[name].[chunkhash].js', // parametryzujemy pliki wynikowe zgodnie z nazwami plikow w entry (app,vendor)
 ...
}

```

- dodawanie usuwania plików wynikowych

```
npm install clean-webpack-plugin --save-dev
```

```
const ClearWebpackPlugin = require('clean-webpack-plugin');

...

plugins: {

  new ClearWebpackPlugin(['build'],{
	root: helpers.absolutePath(''),
	verbose: true
  })
}
```

### optymalizacja procesu kompilacji projektu

- wykorzystywane w przypadku gdy wspoldzielimy pewien fragment kodow (np.serwisy wiele razy importowane w kodzie)

```
const webpack = rewuire('webpack');
...

plugins:[
...
new webpack.optimize.CommonsChunkPlugin({
	name: ['vendor']   // zostanie dolaczony tylko import z pliku vendor
}),
...
]
```