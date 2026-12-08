# Minutnik Pomodoro

## Uruchomienie

Z katalogu projektu uruchom:

```powershell
dotnet run --project minutnik/minutnik.csproj
```

## Rozbiór promptu z pokazu

Poniższy rozbiór opisuje zdania promptu z pokazu, które można rozpoznać po jego wymaganiach i zbudowanym interfejsie. Jeśli pełna, pierwotna lista promptu nie jest zachowana w repozytorium, oznacza to lukę w projekcie zamiast domyślania dalszych słów.

| Linia promptu / wymagania | Co ma powstać | Jak ma być zrobione | Po czym poznać ukończenie |
|---|---|---|---|
| Zbuduj aplikację desktopową minutnika Pomodoro. | Tak | Tak - środowisko i postać aplikacji | Nie |
| Użyj Avalonia i .NET. | Nie | Tak - Avalonia, .NET | Nie |
| Praca ma domyślnie trwać 25 minut, przerwa 5 minut. | Tak | Tak - wartości startowe | Tak - zobaczenie stanu początkowego |
| Zwiększ liczbę ukończonych cykli po zakończeniu przerwy. | Tak | Tak - logika licznika | Tak - wynik po zakończeniu przerwy |
| Po zakończeniu pracy uruchom przerwę automatycznie. | Tak | Tak - przejście faz | Tak - przerwa rusza bez klikania |
| Po zakończeniu przerwy wróć do pracy automatycznie. | Tak | Tak - przejście faz | Tak - praca rusza bez klikania |
| Dodaj przyciski Start/Pauza i Reset. | Tak | Tak - sterowanie timerem | Tak - zmiana stanu po kliknięciu |
| Dodaj suwaki lub pola zmiany czasu pracy i przerwy. | Tak | Tak - kontrole liczbowo | Tak - zmiana pozostałego czasu |
| Zapisz pliki w projekcie minutnika. | Nie | Tak - miejsce w repozytorium | Tak - pliki są widoczne |
| Zadanie jest ukończone, gdy `dotnet build` przechodzi bez błędów. | Nie | Nie | Tak - wynik komendy build |

Licząc główny charakter linii: liczba linii dotyczących **co ma powstać**: 6.  
Liczba linii dotyczących **jak**: 5.  
Liczba linii dotyczących **po czym poznać ukończenie**: 3.

Najmniej wyraźnej głównej klasy jest „po czym poznać, że skończone”: tylko trzy linie mówiły o sprawdzalnym końcu jako o osobnym warunku, reszta warunków końca wynikała z działania aplikacji.

## Licznik cykli przy resecie w środku przerwy

Program działa dziś tak: przy naciśnięciu Reset licznik ukończonych cykli jest ustawiany na zero, timer zostaje zatrzymany, faza wraca do pracy i pozostały czas zostaje ustawiony na pełny czas pracy. Nie jest to zasada zapisana wcześniej przez ucznia; decyzję o tym działaniu podjął model podczas budowy aplikacji.
