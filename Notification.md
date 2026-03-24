## useNotification.tsx
Aby stworzyć powiadomienie należy wykorzystać typ `Notification` z pliku `useNotifications`. Zmienna typu składa się z tytułu oraz opcji w których można zapisać tekst powiadomienia:
```js
import { type AppNotification } from "./useNotifications";

const testNotification: AppNotification = {
   title: "Cykliczne powiadomienie ⏰",
   options: { body: "To powiadomienie wysyła się cyklicznie co 30 sekund." },
};
```
Custom hook `useNotifications` zwraca 2 metody:
- requestPermission do uzyskiwania pozwoleń na powiadomienia,
- sendNotification do wysyłania powiadomień. 

Ponadto zwraca wartość zmiennej `permission` przechowującej stan zezwoleń.

_przykładowe użycie tych metod w pliku exercises_TestPushApi.tsx_
```js
  return (
    <div className="min-h-screen bg-gray-50 p-10 flex flex-col items-center gap-4">
      <h1 className="text-3xl font-bold">Tester Powiadomień ⏳</h1>

      {permission !== "granted" ? (
        <button
          onClick={requestPermission}
          className="bg-blue-500 text-white px-6 py-2 rounded"
        >
          Zezwól na powiadomienia
        </button>
      ) : (
        <div className="flex flex-col gap-4">
          <button
            onClick={() => sendNotification(testNotification)}
            className="bg-green-500 text-white px-6 py-2 rounded"
          >
            Wyślij raz (Teraz)
          </button>
[...]
```
## useTimeNotification.tsx
Celem tego custom hooka jest wykorzystanie możliwości hooków `useTimer` i `useNotifications`. Hook pozwala wysyłać powiadomienia po określonym czasie. Hook pozwala na wykorzystywanie metod timera: start, stop, reset. Jako przykład pokażemy komponent cyklicznego timera wysyłający powiadomienia po określonej liczbie sekund:

```js
import { useEffect } from "react";
import { useTimeNotification } from "../hooks/useTimeNotification";
import {
  useNotifications,
  type AppNotification,
} from "../hooks/useNotifications";
import type { Time } from "../hooks/useTimer";

//wykorzystanie typu Time
const DEFAULT_TIME: Time = { hour: 0, minut: 0, second: 30 }; 

export function ExampleNotification() {
//użycie useNotification
  const { permission, requestPermission, sendNotification } = 
    useNotifications();

//Stworzenie stosownej wiadomości
  const testNotification: AppNotification = {
    title: "Cykliczne powiadomienie ⏰",
    options: { body: "To powiadomienie wysyła się cyklicznie co 30 sekund." },
  };

//Deklaracja useTimeNotification z potrzebnymi parametrami!!!
  const timer = useTimeNotification(
    sendNotification,
    testNotification,
    DEFAULT_TIME,
  );

//Sprawdzanie pozwolenia brak prosimy jest uruchamiamy timer
  useEffect(() => {
    if (permission !== "granted") {
      requestPermission();
    } else {
      timer.start();
    }
  }, [permission]);

//cykliczne uruchamianie
  useEffect(() => {
    if (timer.time === 0 && permission === "granted") {
      timer.reset();
      timer.start();
    }
  }, [timer.time, permission]);

  return null;
}

```
### Uwagi
Jeśli chcesz aby twój komponent zawierający useTimeNotification działał na każdej stronie aplikacji możesz wywołać go w main 

