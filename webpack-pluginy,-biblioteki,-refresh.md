### pluginy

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

### dołączenie zewnetrznych bibliotek

```
npm install --save
```

import 'angular';

angular.module('HelloWorld', [])
	.controller('Hello', function(){
		this.test = 'Hello World';
	});
	
index.html	
ng-app = "HelloWorld"
ng-controller="Hello as hello"
{{hello.test}}

### automatyczne odświeżanie

- rekompilacja po edycji plików

```
webpack --watch
```

- webpack-dev-server : lokalny serwer serwujacy pliki wynikowe (index.html) oraz inne pliki statyczne

```
npm install webpack-dev-server@2.1.0-beta.0
```

uruchomienie
```
webpack-dev-server --condif config/webpack.config.js --watch
```

musimy podać konfogiracje serwera:
```
devServer: {
	port: 3000,
	host: 'localhost',
	historyApiFallback: true,
	watchOptions: {
		aggregateTimeout: 300
	},
	stats: 'errors-only'
}

"scripts": {
  ...
  "develop" : "webpack-dev-server --config config/webpack.config.js --watch --inline"
}