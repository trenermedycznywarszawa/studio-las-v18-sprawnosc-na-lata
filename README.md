# Studio Las V18 — Sprawność na lata

Prywatny, statyczny prototyp strony Studio Las. Damian zaakceptował kierunek wizualny do dalszych prac. Publikacja strony, treść oferty i uruchomienie usług wymagają odrębnej decyzji. Przy dalszych pracach obowiązują dokumenty nadrzędne Studio Las.

## Podgląd lokalny

W katalogu głównym projektu uruchom w PowerShellu serwer dostarczany z Pythonem 3.

```powershell
py -3 -B -m http.server 8818 --bind 127.0.0.1
```

- [Strona główna](http://127.0.0.1:8818/) dostosowuje się do szerokości okna.
- [Podgląd telefonu](http://127.0.0.1:8818/mobile.html) wyświetla tę samą stronę w ramce o szerokości 390 px.

Serwer jest dostępny wyłącznie na tym komputerze. Aby zatrzymać go w terminalu, naciśnij `Ctrl+C`. Projekt nie wymaga kompilacji, instalacji pakietów ani logowania. Zachowaj strukturę katalogu `assets/`. Oryginalna krótka instrukcja znajduje się w `START.txt`.

## Co można sprawdzić

1. Otwórz 17-sekundowy film z pierwszego ekranu. Przełącznik dźwięku w nagłówku steruje osobnym tłem dźwiękowym generowanym w przeglądarce.
2. Wybierz jeden z trzech celów i przejdź przez przykładowe 12 tygodni. Od czwartego tygodnia zmieniaj scenariusz i porównuj decyzje trenera.
3. Porównaj prezentacje na papierze, w aplikacji i w podsumowaniu Review.

Scenariusze są przykładowe. Demonstracja nie obsługuje rzeczywistych klientów ani rezerwacji i nie łączy się ze Studio Las OS czy bazą danych.

## Pochodzenie materiałów

Źródłem plików pierwszego commita jest archiwum `Studio-Las-Sprawnosc-na-lata.zip` przekazane przez Damiana, zawierające [prototyp przygotowany przez ChatGPT](https://studio-las-sprawnosc-na-lata.paulina-damian-krawi.chatgpt.site). Fotografie i sceny ruchu pochodzą z materiałów Studio Las. Archiwum zawiera także film MP4, lokalne czcionki Inter i Newsreader, kod HTML, CSS i JavaScript oraz instrukcję.

Suma SHA-256 archiwum wynosi `6ac477fea4908c04881b4205b271c477bc006a1f1eb9f7fd1b61a4ffc18b6e4a`.

W pierwszym imporcie zachowano wszystkie 21 plików archiwum w oryginalnej postaci. Jedynym dodanym plikiem jest ten README.
