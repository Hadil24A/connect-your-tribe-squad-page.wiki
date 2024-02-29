# Maandg 26 februari
## Aantekeningen
### User generated content
**EJS, post a message:**
`<ul>`
`<% messagees.forEach( => { % >`
`<li><%= message %>`
`</ul>`

`<form method="POST" action="/">`
`                <label>`
`Berichtje                    `
`<textarea required name="bericht"></textarea>`
`</label>`
`<button type="submit">vertuur</button>`
`</form>`

**Server.js, post a message:**
`const messages = []`
`response.render`
`messages:messages`
`POST`
`messages.push(request.body.bericht)`

## Ontwerpen
**De ideeën voor de "POST" die we bedacht hebben:**
* Like button
* Contact (via e-mail)

We hebben een breakdown gemaakt met de data die we gaan POSTen en we hebben de routes benoemd.

<img src="https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/9eeafc1a-0953-44e2-a07c-a94bfae0e2a0" width="300px"> 
<img src="https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/2f7aec22-cd3e-47c8-a806-a117f1bf16c2" width="300px"> 
<img src="https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/d945d9e6-2188-4178-8d9f-66ecad891c2e" width="300px"> 

