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

#### testy serwisów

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