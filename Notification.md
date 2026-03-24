## useNotification.tsx
Aby stworzyć powiadomienie należy wykorzystać typ Notification z pliku useNotifications. zmienna typu składa się z tytułu oraz ocji w których można zapisać tekst powiadomienia
```js
import { type AppNotification } from "./useNotifications";

const testNotification: AppNotification = {
   title: "Cykliczne powiadomienie ⏰",
   options: { body: "To powiadomienie wysyła się cyklicznie co 30 sekund." },
};
```
Custom hook useNotifications zwraca 2 metody requestPermission do uzyskiwania pozwoleń na powiadomienia, sendNotification do wysyłania powiadomień. Ponadto zwraca wartość zmiennej permission przechowującej stan zezwoleń \n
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
.
.
.
```
