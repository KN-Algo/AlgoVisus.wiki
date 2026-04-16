Żeby umożliwić nawigację po aplikacji zostało zaimplementowane menu w postaci Side Baru. Żeby side bar i cała nawigacja poprawnie działała wymagane jest odpowiednie nazewnictwo podstron. Wszystkie nowe jak i aktualne podstrony powinny się znajdować w folderze pages i ich nazwy powinny być opatrzone odpowiednim przedrostkiem.

![Menu](https://github.com/user-attachments/assets/51343c63-9439-437b-be9a-49365f6fac7b)

Strona główna to App.tsx .

Strony z ćwiczeniami powinny zawierać przedrostek exercises_ , wszystko co znajduje się po "_" będzie nazwą wyświetlaną w menu.

Strony z kategorii inne np. Autorzy, Artykuły itd. powinny zawierać przedrostek other_ .

Na dole menu powinny znajdować się podstrony z przedrostkiem footer_ np. Ustawiania lub opcja wyloguj.

Jeżeli w nazwie podstrony dodamy znaki "_" (po przedrostku) to wszystkie tego typu znaki zamienią się na spacje żeby były lepiej czytelne w menu
