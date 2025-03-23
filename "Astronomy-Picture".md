# Astronomy Picture of the Day (APOD)  

NASA Explorer inkluderar en funktion där användaren kan se **NASA:s dagliga astronomibild**, känd som **Astronomy Picture of the Day (APOD)**. Varje dag hämtas en ny bild tillsammans med en beskrivning från NASA:s öppna API.  

---

## **Funktioner**  
- **Dagens astronomibild** – Visar en ny rymdbild varje dag.  
- **Beskrivning från NASA** – Information om bilden och dess betydelse.  
- **Välj datum** – Användaren kan välja ett tidigare datum för att se äldre APOD-bilder.  

---

## **Viktiga filer**  
- **`subpages/apod.html`** – HTML-sidan som visar Astronomy Picture of the Day.  
- **`css/style.css`** – Stilmallar för APOD-sektionen.  
- **`main.js`** – Hämtar och visar APOD-data från NASA:s API.  

---

## **API som används**  
APOD-funktionen hämtar data från **NASA:s APOD API**:  
 [NASA APOD API](https://api.nasa.gov/)  

**Exempel på API-anrop:**  
```bash
GET https://api.nasa.gov/planetary/apod?api_key=DIN_API_NYCKEL





vad som finns, vem som gjort vad, hur det fungerar, vilket API för varje sida, dark/light mode
html, css, js, api, funktioner
