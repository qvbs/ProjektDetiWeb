# ProjektDetiWeb 
Alicja Zdziech

4.6 Notatnik z wyszukiwarką
Aplikacja do tworzenia i przeszukiwania notatek.
Formularz: tytuł, treść ( textarea ), kategoria ( select : szkoła, dom, praca), przycisk „Zapisz”. Walidacja:
tytuł i treść niepuste, tytuł maks. 40 znaków.
Licznik znaków dla tytułu na żywo („12 / 40”), czerwony po przekroczeniu limitu; przycisk „Zapisz”
zablokowany, gdy limit jest przekroczony.
Notatki wyświetlane jako kafelki z kolorem zależnym od kategorii (klasa CSS) i przyciskami „Edytuj” i
„Usuń”.
„Edytuj” wczytuje notatkę do formularza; ponowne zapisanie aktualizuje ją zamiast tworzyć nową.
Wyszukiwarka na żywo ( input ): pokazuje tylko notatki, których tytuł lub treść zawiera wpisany tekst,
bez rozróżniania wielkości liter.
Filtr kategorii działający razem z wyszukiwarką.
Licznik „Znaleziono: 3 z 10 notatek”.
Kliknięcie kafelka rozwija lub zwija pełną treść notatki ( toggle() ).
