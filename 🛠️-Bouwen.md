In de bouwfase zal ik het hebben over de belangrijkste regels code.

# Server-side
Met de server side code word alles geschreven wat achter de schermen gebeurd en niet lokaal. Je zou het bijna kunnen zien/noemen als het back-end gedeelte van dit project.

## GET
Voor het renderen van views met data van de API gebruik je de GET method. Ik heb deze ook gebruikt in mijn code. Met de GET Method kan je doormiddel van een url vertellen wat er uitgevoerd moet worden op het moment dat de gebruiker een request stuurt met die url. Bijvoorbeeld in mijn code voor de index wordt er geluisterd wanneer er een request is met de url "/". Wanneer deze request wordt gedaan dan geeft de server als response om de index te renderen en daarbij de API data mee te geven. 

### Waar ik tegen aan liep
Ik liep tegen het renderen van een detail page aan op basis van een id van een object in de API. Ik snapte het wat er in grote lijnen nodig was om dit te realiseren maar niet hoe ik het in code moest doen. Ik heb hier en daar om wat hulp gevraagd en ben uiteindelijk verder geholpen door Suus en Tolga. Nu zij mij dit hebben uitgelegd begrijp ik het ook voor de volgende keer en snap ik weer iets beter hoe de server-side code werkt.

```js
// Maak een route voor de index
app.get("/", (request, response) => {
  let methodsUrl = url + "/methods?first=100";
  fetchJson(methodsUrl).then((data) => {
    response.render("index", data);
  });
});
// de route voor een geselecteerde method en daarvan de detail pagina
app.get("/method/:slug", (request, response) => {
  // pak de url variabele van de api + method/ + de meegegeven slug van de gekozen methode
  let detailPageUrl = url + "method/" + request.params.slug;
  fetchJson(detailPageUrl).then((data) => {
    //render de view detail-page en geef de data mee
    response.render("detail-page", data);
  });
});

app.get("/method/:slug/stappenplan", (request, response) => {
  let detailPageUrl = url + "method/" + request.params.slug;
  fetchJson(detailPageUrl).then((data) => {
    //render de view steps en geef de data mee
    response.render("stappenplan", data);
  });
});

app.get("/method/:slug/examples", (request, response) => {
  let detailPageUrl = url + "method/" + request.params.slug;
  fetchJson(detailPageUrl).then((data) => {
    //render de view examples en geef de data mee
    response.render("examples", data);
  });
});

app.get('/method/:slug/form', (request, response) => {

  const baseurl = "https://api.visualthinking.fdnd.nl/api/v1/"
  const commentUrl = `${baseurl}comments` + "?id=" + request.query.id

  let detailPageUrl = baseurl + "method/" + request.params.slug;

  fetchJson(detailPageUrl).then((data) => {
      fetchJson(commentUrl).then((data2) => {
          const newdata = { detail: data, form: data2, slug: request.params.slug }
          response.render('form', newdata)
      })
  })
})
```

## Post
Om data te kunnen versturen naar een API moet je de POST method gebruiken. Deze heb ik dan ook in de code gebruikt. Met de POST method kan je doormiddel van een url request bepaalde data meegeven naar de API. Ik heb dan als url request '/method/:slug/form'. Wanneer deze request aangemaakt wordt er een postJson uitgevoerd. PostJson is een methode om json te kunnen posten als je de juiste data mee geeft. Het is dan ook belangrijk dat je de documentatie leest van een API als je iets wilt versturen. Het was dan bij mij van belang dat ik bij het posten; 'author', 'text' & 'methodId' mee gaf. Wanneer de request succesvol is, wordt je redirect naar de pagina.

### Waar ik tegen aan liep
Net nadat ik de GET methode onder de knie had kregen we de taak om ook een POST te gebruiken in je code. Dit vond ik nog lastiger dan de GET method. Ik snapte er niet heel veel van en heb meerdere mensen om hulp gevraagd. Het was dan ook niet handig om de laatste week er mee te beginnen. Het is me uiteindelijk wel gelukt omdat ik naar Marco zijn code heb gekeken om te kijken hoe hij het deed. Ik snap het nu wel wat beter, maar ik zal er nog wel aan moeten werken in de toekomst om dit beter in de hand te kunnen krijgen.

```js
// Stel afhandeling van formulieren inzx
app.use(express.json())
app.use(express.urlencoded({ extended: true }))

app.post('/method/:slug/form', (request, response) => {

  const baseurl = "https://api.visualthinking.fdnd.nl/api/v1/"
  const url = `${baseurl}comments`

  postJson(url, request.body).then((data) => {
      let newComment = { ...request.body }

      console.log(newComment);

      if (data.success) {
          response.redirect("/method/" + request.params.slug + "/form?id=" + request.body.methodId)
      } else {
          const errormessage = `${data.message}: Werkt niet:(`
          const newdata = { error: errormessage, values: newComment }

          response.render('form', newdata)
      }
  })
})

export async function postJson(url, body) {
  return await fetch(url, {
      method: 'post',
      body: JSON.stringify(body),
      headers: { 'Content-Type': 'application/json' },
  })
      .then((response) => response.json())
      .catch((error) => error)
}
```

# Client-side
De client-side code is alle styling en alles wat er vanaf de client/gebruiker wordt meegegeven.

## Mobile first aanpak
Voor het bouwen van de site ben ik begonnen met de mobile first aanpak. De mobile first aanpak houdt in dat je je site bouwt vanaf telefoonscherm breedte en daarna breakpoints maakt voor bredere schermen. Ik heb voor mijn css code de volgende breakpoints gemaakt.

```css
/* Tablet screens */
@media (min-width: 31em) {

}

/* Laptop screens and bigger */
@media (min-width: 45em) {

}

@media (min-width: 68em) {

}
```

Een mobile first aanpak is dan ook te herkennen door media queries waarbij staat: "min-width:...".

## API data gebruiken
Om de data van een API te kunnen gebruiken in mijn views heb ik een EJS syntax gebruikt. Ook is het belangrijk dat je in de server-side code wel de data mee geeft naar de view zodat je daar mee te werk kan. Hieronder zijn een paar voorbeelden van EJS syntax in mijn code
### index.ejs
```ejs
<% methods.forEach((method) => { %>
    <a href="/method/<%= method.slug %>">
      <article class="method-card">
        <section class="method-img">
        <% if (method.template && method.template.url) { %>
          <img src="<%= method.template.url %>" alt="example of <%= method.title %>">
        <% } else { %>
          <img src="/assets/placeholder.jpg" alt="coming soon">
          <% } %>
        </section>
        <section class="method-info">
          <% if (method.slug != 'studieloopbaanbegeleidingsgesprek') { %>
            <h2><%= method.title %></h2>
          <% } else { %>
            <h2>Studieloopbaanbegeleiding gesprek</h2>
          <% } %>
        </section>  
      </article>
    </a>
  <% }); %>
```

### overview-nav.ejs (partial)
```ejs
<section class="detail-smallnavbar">
    <h1><%= method.title %></h1>
    <ul>
        <a href="/method/<%= method.slug %>"><li>Beschrijving</li></a>
        <a href="/method/<%= method.slug %>/stappenplan"><li>Stappenplan</li></a>
        <a href="/method/<%= method.slug %>/examples"><li>Voorbeelden</li></a>
        <a href="/method/<%= method.slug %>/form?id=<%= method.id %>"><li>Comments</li></a>
    </ul>
</section>
```

```ejs
<h2>Comment section</h2>
        <% form.comments.forEach(comment=> { %>
            <div class="comment">
                <h3 class="comment-name"><%= comment.author %></h3>
                <span class="comment-text"><%= comment.text %></span>
            </div>
        <% }) %>
```

## Form
Voor het posten van data naar de API van visual thinking heb ik gebruik gemaakt van een form. Het is van belang dat als je dit doet dat je action overeenkomt met de url die je geschreven hebt in de server. Als dit niet zo is zal hij de request niet uitvoeren na het submitten. Ook moet je de juiste method schrijven bij de form. Bij mij is de method=post. Als dit op orde is moet je kijken welke data de API verwacht. In de documentatie van de [API van visual thinking](https://api.visualthinking.fdnd.nl/docs/comments#get) staat dat de route verwacht dat er de meegestuurde JSON object de volgende structuur heeft:
```json
{
	"author": "De naam van de auteur",
	"text": "De tekst van de comment",
	"methodId": "clbm2lst10kxy0aw1lnu15898" // De roadmap methode
}
```
Wat ik daarvoor heb gedaan is inputs aanmaken met als id's de 'author', 'text' & 'methodId'. Om het formulier op te kunnen sturen heb ik nog een input aangemaakt met als type=submit.

### Waar ik tegen aan liep
Net als de POST method op de server was dit iets nieuws voor mij. Dit hoort dan ook bij die POST method van de server. Het was nogal moeilijk in het begin. Ik heb hiervoor ook allerlei mensen om hulp gevraagd. Uiteindelijk heb ik ook voor dit in Marco zijn code gekeken. Deze heb ik bestudeerd en overgenomen (niet klakkeloos zonder iets te leren). De form vond ik wel makkelijker om te begrijpen dan de POST op de server.