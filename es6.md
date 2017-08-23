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