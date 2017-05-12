### Monitor 
serwer, REST api.

### Resource - inaczej host/komputer z którego odczytujemy dane.  

### Measurements - serie danych wysyłane przez Resource (hosta)

Powyżej widzimy jsona otrzymanego z Get  /resources

resources - lista hostów/komputerów podpiętych do danego monitora. 
measurements - lista adresów do serii danych. Serią danych może być %Cpu, temperatura itp. W celu odczytania pomiarów (np CPU) należy wykonać odpowiednie zapytanie get na adresie z listy. Szczegóły w Doc 3: measurements 
```json
{  
   "resources" : [  
      { 
         "id" : "bd122f4e-e7d8-44d3-821b-9e73dc81c8c7",  
         "name" : "MSI PC monitor",
         "description" : "PC (MSI, intel i7...)",
         "measurements": [
            "http://example.com/measurements/id/123",
            "http://example.com/measurements/id/124"
         ]
      }
   ],
  "page": {
    "size":"100",
    "number":"1",
    "totalCount":"1"
  }
}
```


### Pomiary złożone - complex
Z godnie z dokumentacją dostarczoną przez prowadzącego zajęcia jedyny typ złożony to: agregacja przez obliczanie średniej ruchomej. Z poziomu klienta webowego w celu tworzenia typu złożonego należy wybrać jedynie częstotliwość obliczania i przedstawiany zakres czasowy.



