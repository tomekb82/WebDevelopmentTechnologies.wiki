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