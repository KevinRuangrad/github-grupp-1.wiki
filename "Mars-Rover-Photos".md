# Mars Rover Photos  

NASA Explorer inkluderar en funktion där användaren kan bläddra bland bilder tagna av NASA:s **Mars-rovers**. 
Användaren kan välja en kamera för att hämta bilder från Curiosity, Perseverance och andra Mars-rovers.

---

## **Funktioner**  
- **Se bilder från Mars** – Utforska ytan på Mars genom autentiska NASA-bilder.  
- **Filtrera efter kamera** – Välj en specifik kamera (t.ex. Mast Camera, Navcam, ChemCam).  

---

## **Dark/Light Mode Funktionalitet**
Alla sidor innehåller en knapp som låter användaren växla mellan mörkt och ljust tema. Knappen sparar valet i localStorage, så att temat bevaras vid omladdning av sidan.

- **Dark mode** – Standardläge med en mörk bakgrund och ljus text.
- **Light mode** – Ljusschema med vit bakgrund och mörk text.

---

## **Viktiga filer**  
- **`subpages/mars.html`** – HTML-sidan där Mars Rover Photos visas.  
- **`css/style.css`** – Stilmallar för Mars-sektionen.  
- **`main.js`** – JavaScript för att hämta och visa Mars-bilder.  

---

## **API som används**  
Mars Rover Photos-funktionen hämtar data från **NASA:s Mars Rover Photos API**:  
[NASA Mars Rover Photos API](https://api.nasa.gov/)  

---

## **Arbetsgång**
- **HTML** - Ansvarig Kevin med support av Linn
- **CSS** - Ansvarig Linn med support av Kevin
- **JS** - Ansvarig Kevin med support av Linn och
- **Dark/light mode** - Younes med support av Kevin och Linn

---

## **Vidareutveckling & Möjliga förbättringar**
Möjliga framtida uppdateringar:

* Favoritmarkera bilder för att spara och jämföra Mars-bilder.
* Statistik om varje bild (datum, kamera, uppdrag).
* Timelapse-funktion – Visa bilder över tid för att se förändringar på Mars.
