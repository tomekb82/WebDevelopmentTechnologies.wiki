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