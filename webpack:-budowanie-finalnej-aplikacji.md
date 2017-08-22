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