### Monitor 
serwer, REST api.

### Sensor 
program zbierający dane i wysyłający je do monitora. Przy uruchamianiu sensora należy podać, email, password i domenę pod którą znajduje się monitor. Wówczas do monitora zostanie przypisany sensor i utworzony nowy typ zasobu (resource). Wysyłanie pojedynczych pomiarów zachodzi poprzez połączenie UDP.

### Resource
zasób, który jest wysyłany przez sensor. Obiekt Resource definiuje takie informacje jak 
- measurementType - np. zużycie CPU
- unit - jednostka, np. pkt. %
- description : opis zasobu, np. zużycie CPU na komputerze Mariana.

### Measurements
pomiary. Wysyłane przez sensor po UDP. Przeglądanie archiwalnych pomiarów realizowane jest poprzez stronicowanie i wykresy (w wybranym przedziale czasu)

### Pomiary złożone - complex
Z godnie z dokumentacją dostarczoną przez prowadzącego zajęcia jedyny typ złożony to: agregacja przez obliczanie średniej ruchomej. Z poziomu klienta webowego w celu tworzenia typu złożonego należy wybrać jedynie częstotliwość obliczania i przedstawiany zakres czasowy.

#### Przykład
Średnie obciążenie CPU z ostatnich 5 minut, obliczane co 1 minutę.
- Długość ruchomego okna czasowego = 5 minut
- częstotliwość obliczania = 1 minuta

W tym wypadku klient przedstawi wynik w formie 5 elementowej listy, gdzie każdy element to średnia z danej minuty.


### Token autoryzacyjny
zakodowane hasło i email usera, wysyłane w nagłówku 

### Format daty i godziny
yyyy-MM-ddTHH:mm:ss
