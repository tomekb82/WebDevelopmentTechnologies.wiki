### loadery


- np. transformacja es6 do es5

- mogą być uruchamiane jeden po drugim (w łańcuchu)

```
module: {
   preloaders: [],
   loaders:[
	{
		test: /\.js$/,   // pliki przetwarzane przez loader
		loader: 'nazwa_loadera',
		exclude: [],
		include: [],
		query: {}
	}
   ], 
   postloaders: []

}
```