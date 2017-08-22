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