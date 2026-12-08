# Co mial robic - opis z pamieci

## Co robi

- Program pozwala uruchomic minutnik pracy i przerwy.
- Program pokazuje pozostal czas, obecną fazę oraz liczbę ukończonych cykli.
- Program domyślnie ma 25 minut pracy i 5 minut przerwy.
- Program po zakończeniu pracy automatycznie przechodzi do przerwy.
- Program po zakończeniu przerwy zwiększa liczbę ukończonych cykli i wraca do pracy.
- Program ma przyciski Start/Pauza i Reset.
- Program pozwala zmieniać długość pracy i przerwy.

## Czego nie robi

- Nie zapisuje historii sesji ani liczby cykli po zamknięciu.
- Nie odtwarza dźwięku ani nie wysyła powiadomień.
- Nie synchronizuje czasu z innymi urządzeniami.
- Nie ma wielu nazwanych profili ustawień.

## Po czym poznam

- Kiedy uruchomię aplikację, to zobaczę fazę pracy, 25:00 i zero ukończonych cykli.
- Kiedy naciśnę Start, to licznik zacznie odliczać sekundy.
- Kiedy skończy się dwadzieścia pięć minut pracy, to przerwa zacznie się bez klikania.
- Kiedy skończy się przerwa, to licznik cykli zwiększy się o jeden i zacznie się praca.
- Kiedy naciśnę Reset, to licznik wróci do pracy, ustawień domyślnych minut i liczba cykli wyniesie zero.

## Do ustalenia

- Czy czas pracy i przerwy można zmieniać podczas ich działania.
- Co ma się stać z licznikiem cykli po resecie w środku pracy lub przerwy.
- Czy po zakończeniu pracy i przerwy powinien grać dźwięk.
- Czy pomiar powinien uwzględniać czas, gdy okno aplikacji jest nieaktywne.

## Porównanie z siedmioma zasadami

Z pamięci udało się odtworzyć: domyślny czas 25 minut pracy i 5 minut przerwy, automatyczne przejście z pracy do przerwy, automatyczne przejście z przerwy z powrotem do pracy, przyciski Start/Pauza i Reset, licznik ukończonych cykli oraz możliwość zmiany długości sesji. Nie udało się odtworzyć jednej z siedmiu zasad w jednoznacznej postaci: zakresów zmiany długości czasu pracy i przerwy.

Najciekawsza sytuacja, o której żadna z siedmiu zasad nie mówiła: Reset po odliczaniu przerwy kończy przerwę, zatrzymuje timer, zeruje ukończone cykle i natychmiast wraca do trybu pracy z pełnym czasem pracy. To jest decyzja modelu pozostawiona w kodzie, nie uzupełnienie wypowiedziane wcześniej w zasadach.
