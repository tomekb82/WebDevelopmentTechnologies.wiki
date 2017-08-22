### loadery


- np. transformacja es6 do es5

- mogą być uruchamiane jeden po drugim (w łańcuchu)

```
module: {
   preloaders: [],
   loaders:[
	{
		test: /\.js$/,   // pliki przetwarzane przez loader
		loader: 'nazwa_loadera',
		exclude: [],
		include: [],
		query: {}
	}
   ], 
   postloaders: []

}
```

- kolejkowanie loaderów - wykonywane od prawej do lewej (preloaderA!preloaderB), lub od dołu do góry

- przykład loadera dla babel (es6->es5) - należy go doinstalować

loaders: [
{
	test: /\.js$/,
	loader: 'babel',
	exclude: /(node_modules)/,
	query: {
		presets: 'es2015'
	}
}
]

- eslinter - pomoc przy tworzeniu plików js (składnia, struktura, utrzymanie czystego kodu)

```
npm install eslint --save-dev
npm install eslint-loader --save-dev
```

```
{
	test: /\.js$/,
	loader: 'eslint-loader',
	exclude: /(node_modules)/
}

eslint: {
  configFile: './config/eslintrc.json'
}
```

eslintrc.json:
```
{
	"parserOptions" : {
		"ecmaVersion": 6,
                "sourceType": "module"
	},
	"rules": {
		"semi": 2 // 2-błąd, 1-ostrzezenie
	}
}
```

### loadery stylów

- typy:

style(style-loader)

css(css-loader)

sass(saas-loader, node-sass)

- instalacja

```
npm install style-loader css-loader --save_dev
npm install sass-loader node-sass --save_dev
```

- konfiguracja webpack

```
loaders: [
	{
		test: /\.scss&/,
		loaders: ['style', 'css', 'sass'],
		exclude: /(node_modules)/
	}
]
```

- aby wykorzystac musimy dolaczyc plik stylow w pliku .js

```
require('./app.scss')
...
```

### oddzielenie js od css

- plugin extract-text-webpack-plugin: oddzielenie js od css

```
npm install extract-text-webpack-plugin --save_dev
```

- konfiguracja

```
const ExtractTextPlugin = require('extract-text-webpack-plugin');

plugins:[

	new ExtractTextPlugin('[name].[chunkhash].css')
]
...

loaders: [
	{
		test: /\.scss&/,
		loader: ExtractTextPlugin.extract('style', 'css!sass'),
		exclude: /(node_modules)/
	}
]

]
```