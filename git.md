- weryfikacja komend git www: onlywei.github.io/explain-git-with-d3/#zen

### polecenia

git init - tworzy nowe repo

git add - dodaje wskazane pliki  

git commit - zapisuje zmiany w repo

git status - wyświetla status drzewa

git push - odświeża status zdalnego repo

git pull - pobiera zmiany z zewnętrznego repo lub lokalnej galezi

git branch - tworzy, listuje lub usuwa galezie

git merge - laczy dwa lub wiecej galezi

git rebase

### konfiguracja

```
git config --global user.name "Adam Nowak"
git config --global user.email "adam.nowak@pw.pl"
```   

### inicjalizacja repozytorium

- nowe repozytorium

```
git init
```

- istniejące repozytorium

```
git clone
```
	
- ignorowanie: .gitignore

- pokaz logi komitów

```
git log	
```


### wycofywanie zmian

- cofnięcie sie w repozytorium

```
git checkout <hash>

git checkout master
```

- wycofanie zmian w repozytorium

```
git reset <hash> --soft/mixed/hard
```

### zdalne repozytorium

- wypchniecie zmiany na zdalny serwer

```
git push
```

- pobieranie danych z serwerwa

git fetch - pobierz wszystkie komity ze zdalengo serwera

```
git fetch --all
```

git pull - zaciaga wszystkie komity z danego brancha na serwerze