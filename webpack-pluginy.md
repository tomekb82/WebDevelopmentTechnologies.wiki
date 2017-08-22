### plugin html

- instalacja pluginów

```
npm install webpack --save-dev // wymagany bo pluginy go potrzebuja
npm install html-webpack-plugin --save-dev
```

- dodanie do pliku konfiguracyjnego webpacka

```
const HtmlWebpackPlugin = require('html-webpack-plugin');

...

plugins: [
	new HtmlWebpackPlugin({
		template: './src/index.html', // referencja pliku do którego wstrzykujemy
		inject: 'body' // w ktorym miejscu wstrzykujemy
	})
]
```