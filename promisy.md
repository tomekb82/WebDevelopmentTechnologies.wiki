### promisy

- pozwalaja tworzyc aynchroniczne zapytania

- w angularze do promisów służy serwis $http

- promise może być w 3 stanach: pending, rejected, full-filled(spełniony)

then() - zwraca promise

```
search(param){
    let configObj = {...}
	return this.$http(configObj).
		.then((response) => response.data)
		.then()
		...
		.catch((response) => console.log(response));
}
```

- zwracanie nieobsłużonych promise'ów - korzystamy z $q

```
constructor($http,$q){
  angular.extend(this,{
	$http,
	$q
  });
}

search(term){
	if(term == "notlike"){
		return this.$q.reject('nic chce tego');
	}
	...
}
```

#### serwis $q

- umożliwia wykonanie kilku promisów i połączenie ich w jeden aby otrzymać jedną wartość

- Object.assign() - kopiowanie obiektów, dobry do płaskich struktur (nie dziala dobrze dla zagniezdzonych obiektow), kopiowanie przez referencje

```
let obj2 = Object.assign({},obj1);
obj2.params.q = 'b';

let obj3 = Object.assign({},obj1);
obj3.params.q = 'b';

// tworzymy liste promisow
let promiseList = [
	this.$http(obj1),
	this.$http(obj2),
	this.$http(obj3)
];

return this.$q.all(promiseList).
	.then(([resp1,resp2,resp3]) => resp2.data) // przejdziemy jezeli wszystkie promisy pozytywanie
	.catch((response) => console.log(response)) // wywolany jak ktorys z promisow nie zadziala
```

- glebokie kopiowanie - z wykorzystaniem JSON 

```
let obj2 = JSON.parse(JSON.stringify(obj1));
obj2.params.q = 'b';
let obj3 = JSON.parse(JSON.stringify(obj1));
obj3.params.q = 'c';
```
**kopiowanie plaskich obiektow Object.assign({},obj1)**

**kopiowanie glebokie obiektow: JSON.parse(JSON.stringify(obj1))**