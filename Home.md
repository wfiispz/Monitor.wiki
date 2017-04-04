### Monitor 
serwer, REST api.

### Sensor 
program zbierający dane i wysyłający je do monitora. Przy uruchamianiu sensora należy podać, login, password i domenę pod którą znajduje się monitor. Wówczas do monitora zostanie przypisany sensor i utworzony nowy typ zasobu (resource). Wysyłanie pojedynczych pomiarów zachodzi poprzez połączenie UDP.

### Resource
zasób, który jest wysyłany przez sensor. Obiekt Resource definiuje takie informacje jak 
- masurementType - np. zużycie CPU
- unit - jednostka, np. pkt. %
- description : opis zasobu, np. zużycie CPU na komputerze Mariana.

### Measurements
pomiary. Wysyłane przez sensor po UDP. Przeglądanie archiwalnych pomiarów realizowane jest poprzez stronicowanie i wykresy (w wybranym przedziale czasu)
