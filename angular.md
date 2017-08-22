## routing

- instalacja
```
npm install angular-ui-router --save
```

- dodanie zależnosci
```
angular.module(''HelloWorld', ['ui.router'])
```

- dodawanie routingu w modułach 

```
import HomeCtrl from './home.controller';
'
const HomeModule = angular.module(''HelloWorld.home', [])
	.config(($stateProvider, $urlRouterProvider) => {
		$stateProvider
			.state('home', {
				url: '/home',
				template: 'hello',
				controller: HomeCtrl,
				controllerAs: 'home'
			});
	});
	
export default HomeModule;
	
```

- kontroler
```
class HomeCtrl {
	constructor(){
	}
}

export default HomeCtrl;
```


- dodanie zależnosci do modułu w aplikacji
```
function getModuleName(module){
  return module.name || module.default.name;
}

let appDependencies = [
  'ui.router'
];
let appModule = [
  require('./home/home.module')
];
angular.module(''HelloWorld', appDependencies.concat(appModule.map(getModuleName)))
	.config($stateProvider, $urlRouterProvider) => {
		$urlRouterProvider.otherwise('/home')	
	})
```

### ładowanie szablonów html

- importowanie szablonów html w róznych miejscach (routing, przejscia miedzy stanami)
```
template: require ('./home/home.html')
```

- instalacja
```
npm install raw-loader
```

- konfiguracja
```
loaders: [
	{
		test: /\.html$/,
		loader: 'raw-loader',
		exclude: /helpers.absolutePath('src/index.html')/
	}
]
```