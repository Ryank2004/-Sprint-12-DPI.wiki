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


