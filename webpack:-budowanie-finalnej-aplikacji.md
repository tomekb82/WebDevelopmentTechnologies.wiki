### Budowanie finalnej aplikacji

- tworzymy kilka konfiguracji: do testów i produkcyjna

- webpack merge - pozwala na mergowanie istniejacego pliku konfiguracyjnego do nowego

```
npm install webpack-merge --save-dev
```

```
const config = require('./webpack.config');
const webpackMerge = require('webpack-merge');

//DEV
module.exports = webpackMerge(config, {
	debug: true,
	cache: true,
	devtool: '#cheap-eval-source-map' // sciezka tworzenia source mapy 

});

//PROD
module.exports = webpackMerge(config, {
	debug: true,
	cache: true,
	devtool: '#souce-map', // sciezka tworzenia source mapy (dla prod: souce-map - najbardziej dokladna)
	
	plugins: [
		new webpack.optimize.UglifyJsPlugin({
			compress: {
				warning: false
			}
		}
		)
	]

});
```

### dodawanie wtyczki adnotacji

- przydatna w trybie prod , bo po minifikacji jest problem ze zmiennymi

dodajemy adnotacje, nie trzeba dodawac nazw zmiennych jak ponizej
```
.config(/*ngInject*/($stateProvider, $urlRouterProvider}))
```
 zamiast
 ```
.config([sdfs,sdfds]($stateProvider, $urlRouterProvider}))
```

- instalacja
```
npm install ng-annotate-loader --save-dev
```

```
loaders:[
	{   
		test: /\.js$/,
		loaders:['ng-annotate']
	}
]
```

- kompilacja stylów (loadery styli) warto przeniesc ze wspolnej konfiguracji do konfiguacji produkcyjnej



### zmiana działania aplikacji w zależności od trybu (DEVEL<PROD)

- DefinePlugin

```
const DefinePlugin = require('webpack/lib/DefinePlugin');

plugins:[
	new DefinePlugin({
		'ENV': JSON.stringify('develop'),
		'API_URL': JSON.stringify('localhost:3000')
	})
]
```

- wykorzystanie zmiennej

```
  this.test = ENV;

```


