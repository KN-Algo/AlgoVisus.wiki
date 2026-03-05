Hook useTimer pozwala na odliczanie zawartej wartości czasu.
Hook zwraca wartość pozostałego czasu w milisekundach a także funkcje start stop reset pozwalające manipulować stanem timera.

Aby wywołać hook należy przekazać czas W formacie HH:MM:SS poprzez typ `Time`. Ponadto przyjmuje nazwę localStorage przechowującego wartość time mechanizm chroni funkcjonalność przed resetem w momencie odświerzenia ekranu.
```js
const { time, start, stop, reset } = useTimer(
  {
    hour: 0,
    minut: 0,
    second: 10,
  },
  "timerName",
);
```
**Należy zwrócić szczególną uwagę aby używać unikatowej nazwy localStorage!!!!**

Komponent ExampleTimerComponent jest przykładowym zastosowaniem hooka.
* uruchamia timer na 10s
* resetuje gdy `time == 0`
* tworzy przyciski pozwalające uruchamiać zatrzymywać i resetować licznik
* wyświetla wartość czasu w sekundach


