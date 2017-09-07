example: https://github.com/illarionvk/warsawjs-find-duplicates-in-array

### _.map()

```
1 _.map([1, 2, 3], function(value) {
2   return value * 3;
3 });
4 // → [3, 6, 9]

1 _.map('Hello World', function(x) {
2   return x.charCodeAt(0);
3 });
4 // → [ 72, 101, 108, 108, 111, 32, 87, 111, 114, 108, 100 ]

```

### _.reduce()

```
1 _.reduce(
2   [1, 2, 3],
3   function(accumulator, value) {
4     return accumulator + value;
5   },
6   0
7 );
8 // → 6
```

### _.filter() / _.reject()

```
1 _.filter([1, 2, 3, 4, 5, 6], function(value) {
2   return value > 3;
3 });
4 // → [4, 5, 6]

1 _.reject([1, 2, 3, 4, 5, 6], function(value) {
2   return value > 3;
3 });
4 // → [1, 2, 3]
```

### _.chain()

```
1 _.chain([1, 2, 3, 4, 5, 6])
2   .filter(function(value) { return value > 3; }) // → [4, 5, 6]
3   .map(function(value) { return value * 5; }) // → [20, 25, 30]
4   .reduce(function(accumulator, value) {
5     return accumulator + value;
6   }, 0)
7   .value();
8 // → 75
```

### Object Manipulation

```
1 var item = {"a":{"b":{"c":3}}};
 2 
 3 _.get(item, 'a.b.c', 3);
 4 // → 3
 5 
 6 _.set(item, 'a.b.c', 5);
 7 // → {"a":{"b":{"c":5}}}
 8 
 9 _.has(item, 'a.b.c.d');
10 // → false
```

