### testy jednostkowe

#### cechy:

- niezależność - każdy z testów powinien być niezależny od pozostałych testów, 
można uruchamiać w dowolnej kolejności, 
testowana część kodu niezależna od pozostałych komponentów(testujemy tylko 1 rzecz)

- szybkość

- rozstrzygalność - jednoznaczne rezultaty

- pojedyncza odpwiedzialność - sprawdza tylko jeden aspekt który weryfikujemy

- asercja - test powinien wywolywac przynajmniej jedną asercję, idealnie jak tylko jedną (puryści:))

- czytelność - jasno określamy co testuja dane metody

- zaufanie - powinniśmy mieć zaufanie do testów

###

describe('nazwa testi'), () => {
	if('co testujemy', () => {
	
	
	});
});


- jasmine, angular-mock, karma(test runner, wiele przegladarek), webpack

### konfiguracja

- narzedzia:

 - angular-mocks
 - jasmine-core
 - karma - test tunner

- konfiguracja karma

```
karma init
```

dodanie plików

test.bundle.js
```
import angular from 'angular';

import mocks from 'angular-mocks';

import app from './app/app.js';

let context = require.context('.', true, /\.spec\.js/); // zwraca obiekt

context.keys().forEach(context);
```

karma.conf:
```
files: [
	'src/tests.bundle.js'
],

// przeprocesowanie plikow ES6 przez webpacka
preprocessors: {
	'src/tests.bundle.js': ['webpack', 'sourcemap']
}

webpack: require('./config/webpack.test.js')

```

- package.json
```
"test": karma start"
"test-watch": "karma start --auto-watch --no-single-run"
```