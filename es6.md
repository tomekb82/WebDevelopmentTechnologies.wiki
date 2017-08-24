### Transpilacja kodu

- biblioteka bebel

### Budowanie projektu

### ES6

#### zmienne

- let - zmienna o zasiegu blokowym (jak w java) a nie o zasiegu funkcyjnym (jak var)

- const - podobnie jak let, jej wartosc nie moze byc zmieniana

#### funkcje i operatory

- domyślne wartości funkcji

```
function f1(name, age=18, country='Polska){
}
```

zamiast age = age || 18

- operator '...' - przekazanie nieograniczonej liczby argumentów

### destruktory: dekompozycja obiektów

```
let complexObj = {
	prop1:1,
	prop2:2,
	prop3:3
};

let {prop1, prop2: renamedProp} = complexObj

```

### funkcje lambda

- nie posiada swojego kontekstu, bierze kontekst z obiektu nadrzędnego

```
() => {return this.name};
name => {return name};
(name, surname) => {}return name + ' ' + surname};
(name, surname) => name + surname;
```

### Template Strings

- `(backtick) - przydatne w szablonach html

- interpolacja, umożliwia budowanie skompilkowanych łańcuchów znaków

```
let msg = "World";
let finalMsg = `Hello, ${msg}`; // backtick
```

### Moduły

- brak konfliktów, odseparowane konteksty

- importowanie i eskportowanie

```
//someModule.js
export const ENV='prod'
export function someFunction(){}

// app.js
import * as someModule from './someModule'
import {ENV, someFunction} from './someModule'
import {ENV, someFunction as f1} from './someModule'
```

- każdy moduł ma tylko jeden 'defaultowy' eksport

```
class SomeClass{
}
export default SomeClass

import Klasa from './someClass.js'
```

- ograniczenia: zaimportowane zmienne są tylko do odczytu, możliwe jest tylko nadpisywanie właściwości obiektów

### Klasy

```
class Company{
	constructor(name, address){
		this.name = name;
		this.address = address;
	}
	
	getName(){
		return this.name;
	}
	
	get address(){
		return this.address;
	}
}

let company = new Company('nazwa', 'adres')
```

### dziedziczenie

```
class MyCompany extends Company{
	constructor(name, address, number){
		super(name,address);
		this.number = number;
	}
}
```


### domknięcia (clousures)

- clousure - funkcja która posiada dostęp do zmiennych zadeklarowanych lokalnie w kontekście jej wywołania,
zmienne są jedynie dostepne przez daną funkcje

- pozwala ustawiac zmienne prywatne

```
class A {

	constructor(url){
		const _url = url; // "_" - zmienna prywatna w danym zakresie
		this.createSearchUrl = function(){  // funkcje tworząca clousure, tylko przez nia mozna sie odowlac do '_url'
			return _url + '/search/shows';
		}
		this.getUrl = function(){
			return _url;
		}
	}
	
	getSearchUrl(){
		return this.createSearchUrl();
	}
}
```

- pozwala tworzyc zmienne tylko do odczytu - metoda getUrl()