### Testy kontrolera AngularJS


```
define('home ctrl', () =>{

    let $scope, $state, SearchService, homeCtrl;
	
    // inicjalizacja wstepnych wartosci dla kontrolera (np.zew.serwisy, wartosci itp.)
    beforeEach(()=>{
		//import modulow AJs z wykorzystanie angulat mock
		angular.mock.module('myApp');
		
		angular.mock.module(($provide) => {
			$provide.service('$state', function(){
				this.go = jasmine.createSpy('go'); // tworzy atrape metory go
			});
			
			$provide.service('SearchService', function(){
				this.search = jasmine.createSpy('search'); // tworzy atrape metory go
			});
		});
		
		// utworzenie obiektu kontrolera
		angular.mock.inject((_$controller_, _$rootScope_, _$state_, _SearchService_) => {
			$scope = _$rootScope_.$new();
			$state = _$state_;
			SearchService = _SearchService_;
			
			homeCtrl = _$controller_('HomeCtrl', {
				$scope,
				$scope,
				SearchService
			})
		});
	});
	
	if('shold exist', () => {
		expect(homeCtrl).toBeDefined();
	})
});
```

uwaga: trzeba w module dodać kontroler aby w testach byl widoczny
```
const HomeModule = angular
	.module('myApp.home', [])
	.controller('HomeCtrl', HomeCtrl)
	.config(...)
```

### testy serwisów

```
describe('serwis', ()=>{

    let Notofications;
	beforeEach(()=>{
		angular.mock.module('myApp');
		
		angular.mock.inject((_Notofications_) => {
			Notofications = _Notofications_;
		})
	});
	
	it('it should exist', () =>{
		expect(Notofications).toBeDefined();
	});

	if('should heve show method', () => {
		expect(angular.isFunction(Notofications.show)).toBe(true);
	}));
	
	if('should throw exception if msg is empty', () => {
		const methodWithoutParams = Notifications.show.bind(Notifications);
		
		expect(methodWithoutParams).toThrowError('some error message');
	});
});
```



### Testowanie promisow

- w testach promiseow trzeba recznie wywolac cykl digest,
bo normalnie wyniki sa dostepne dopiero po kolejnym cyklu
```
$scope.$apply();
```


### Testowanie dyrektyw

- wymagany pakiet: karma-ng-html2js-preprocessor

- dodajemy do plików oraz preprocesorow pliki html, beda
procesowane przez plugin ng-html2js

```
files:[
...
'**/*.html'
]

prepsocessors: {

...
'**/*.html': ['ng-html2js']
}

ngHtml2JsPrepsocessor:{
	stripPrefix: 'src',
	moduleName: 'myApp.htmlTemplates'
}
```

```
let #scope, searchInput;

beforeEach(()=>{
	
angular.mock.module('myApp');
angular.mock.module('myApp.htmlTemplates');

angular.mock.inject((_$compile_, _$rootScope_, _$timeout_) =>{
   $scope = _$rootScope_.$new();

   const element = `<search-movie-input></search-movie-input>`;
   searchInput = _$compile_(element)($scope);
   $scope.$apply(); 
});

});

if('shoud exist', () => {
	expect(searchInput).toBeDefined();
});

```

- izolowany scope: metoda udostepniania metod na zewnątrz w dyrektywach

```
beforeEach(()=>{
	...
	directiveScope = element.isolateScope();
});

it('...', ()=>{
	expect(angular.isFunction(directiveScope.onSearchChange)).toBe(true);
});
```

- pobieranie elementów z HTML - korzystamy z biblioteki jqLite w angularze
(jesli ktos cos wpisze w pole tekstowe to wywolujemy callback)

```
if('', () =>{

	const input = element.find('ipnut');

	spyOn(directiveScope, 'onSearchChange');

	const expectedResult = {
		...
	};

	input.val('test').triggerHandler('input');

	expect(directiveScope.onSearchChange).toHaveBeenCalledWith(expectedResult);
});
```

- tworzenie bloków testów jezeli mamy wspolne elementy w testach

```
describe('akcje', ()=>{

	beforEach(()=>{
	   // wspolne elementy testow
	};
	
	it(...)
});

```

#### testowanie z wykorzystaniem timeoutow

- wykorzystujemy serwis $timeout

```
angular.inject(...$timeout)

```
it('', ()=>{

	input.val('batman').triggerHandler('input');

	$timeout.flush(100); // ustawiamy czas opoznienia po jakim odpali sie callback

	expect(directiveScope.onSearchChange).not.toHaveBeenCalled();
});
```

kod dyrektywy

```
ng-model-options="{debounce:300}" // okresla po jakim czasie zmiany z input'a zostana naniesione na model
```




