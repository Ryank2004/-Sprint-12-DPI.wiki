## 📅 04/10/2024

### Server-side button functionaliteit

**Buttons**

Ik wil mijn svg hebben met daarop 5 buttons's zoals in het design. Deze button's maak ik door een ForEach loop te gebruiken. Ik heb 5 hoofdstukken/chapters gekregen, daarom zou ik ook 5 button's moeten krijgen. Dit schrijf ik als volgt:
 
```html
<div class="svg-container">
    <div class="svg-content">
        <img src="/assets/plaat_mobile_color.svg" alt="plaatje over uitstoot van schadelijke gassen">
        <% chapters.forEach(function(chapter) { %>
            <a href="/chapter/<%= chapter.id %>" class="plus-button" data-id="<%= chapter.id %>"></a>
        <% }) %>
    </div>
</div>
```

De button krijgt een dynamische link. Voor elke button word je naar een ander hoofdstuk gestuurd. Ik geef ook een eigen HTML attribuut mee die ik later in JavaScript ga gebruiken.

**GET route**

Ik moet een GET route schrijven voor de link van de button. Deze link moet de data van het specifieke hoofdstuk ophalen en daarna een pagina laden. Dit ziet er zo uit:

```Javascript

// GET-route voor een specifieke hoofdstukpagina
app.get('/chapter/:id', async (req, res) => {
  try {
    const chapterId = req.params.id;
    const chapterData = await fetchData(`${chaptersApiUrl}/${chapterId}`);

    // Render de 'chapter' template met de specifieke hoofdstuk data
    res.render('chapter', { chapter: chapterData });
  } catch (error) {
    console.error('Error in GET /chapter/:id route:', error);
    res.status(500).send('Server Error');
  }
});

```

Ik moet nu een partial maken die dan gerenderd word wanneer er op een knop word geklikt. Deze partial ga ik ook voor mijn client-side functie gebruiken. 

```html


<div class="chapter-container">
    <a href="/" class="close-button">
        <span class="material-symbols-outlined">close</span>
    </a>
    <img class="chapter-image" src="/assets/island_color_<%= chapter.id %>.svg" alt="Island Image <%= chapter.id %>">
    <h2><%= chapter.title %></h2>
    <div class="chapter-info"><%- chapter.content %></div>
    <a href="/" class="video-button">Bekijk de video<span class="material-symbols-outlined">
        arrow_forward
        </span></a>
</div>

```

## 📅 04/12/2024

### Client-side button functionality

Ik ga met de client-side ervoor zorgen dat het hoofdstuk zoals in het Figma design onder de SVG word geladen zonder refreinen. Ik voeg ook wat pleasurable functies toe, zoals een automatische scroll naar beneden met een max-width van 1000px. Dit doe ik zodat de functie niet werkt op desktop, want dat design heeft een pop-up. Zo ziet mijn JavaScript er nu uit:

``` javascript
// Wacht tot de gehele HTML pagina is geladen voordat het script wordt uitgevoerd
document.addEventListener("DOMContentLoaded", function() {
    
    // Selecteer alle knoppen met de class 'plus-button'
    const buttons = document.querySelectorAll('.plus-button');
    // Selecteer het element waar de hoofdstukinhoud in weergegeven zal worden
    const chapterDisplay = document.getElementById('chapter-display');

    // Voeg een click-eventlistener toe aan elke 'plus-button'
    buttons.forEach(button => {
        button.addEventListener('click', function(event) {
            event.preventDefault(); // Voorkom de standaard actie van de knop (bijv. navigatie)
            const id = this.getAttribute('data-id'); // Haal het data-id attribuut op van de geklikte knop
            fetchChapterData(id); // Roep de functie aan om de data op te halen voor het hoofdstuk met deze id
        });
    });

    // Functie om hoofdstukdata op te halen van de server
    function fetchChapterData(id) {
        fetch(`/chapter/${id}`) // Maak een HTTP GET verzoek naar de server met de hoofdstuk id
            .then(response => response.text()) // Zet de respons om naar tekst
            .then(html => {
                chapterDisplay.innerHTML = html; // Voeg de opgehaalde HTML toe aan het display element
                chapterDisplay.style.display = 'block'; // Maak het display element zichtbaar
                
                // Controleer of het scherm smaller is dan 1000 pixels
                if (window.matchMedia("(max-width: 1000px)").matches) {
                    // Scroll soepel naar het hoofdstukdisplay element
                    window.scroll({
                        top: chapterDisplay.offsetTop,
                        behavior: 'smooth'
                    });
                }

                // Selecteer de knop om het hoofdstukdisplay te sluiten
                const closeButton = chapterDisplay.querySelector('.close-button');
                closeButton.addEventListener('click', function(event) {
                    event.preventDefault(); // Voorkom de standaard actie van de knop
                    chapterDisplay.style.display = 'none'; // Verberg het hoofdstukdisplay
                });
            })
            .catch(error => {
                console.error('Error fetching chapter data:', error); // Log de fout als er iets misgaat bij het ophalen van data
            });
    }
```


<img width="383" alt="Screenshot 2024-06-19 at 11 09 27" src="https://github.com/Ryank2004/-Sprint-12-DPI/assets/25478764/c52d920d-2766-4efd-95b2-2b93a9bd0319">

Om te zorgen dat het een pop-up wordt op desktop heb ik deze CSS geschreven in de media querie:


```css
  .chapter-display {
        position: absolute;
        top: 600px;
        margin-top: 0px;
        padding: 20px;
        display: none;
        max-width: 685px;
        max-height: 450px;
        animation: fadeIn 0.25s forwards; /* Fade-in animatie */
}
```
Nu ziet het er zo uit:

<img width="1094" alt="Screenshot 2024-06-19 at 11 11 16" src="https://github.com/Ryank2004/-Sprint-12-DPI/assets/25478764/9fc58d8b-30a7-4b2c-8497-0fedf1dc1a6f">

## 📅 04/17/2024 SVG hover

Nu de data goed word geladen zowel server als client-side ga ik verder aan de hover functie. 
Ik ga gebruik maken van de greyscale filter, want de opdrachtgever heeft niet alles aangeleverd



