# Maandg 26 februari
## Aantekeningen
### User generated content
**EJS, post a message:**

`<ul>`
`<% messagees.forEach( => { % >`
`<li><%= message %>`
`</ul>`

`<form method="POST" action="/">`
`<label>`
`Berichtje`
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

## Bouwen
Ik heb de repository van Misah gecloned en mijn eigen branch aangemaakt. Mijn plan is om de mobile version te maken.

# Dinsdag 27 februari
## Bouwen en testen
Ik ben begonnen met de background te verwijderen en het venster te gebruiken als het volledige scherm. 
Verder ben ik de buttons gaan maken voor in de aside. Die moet te zien als je om de menu button klikt.

<img src= "https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/7eab4d0a-db94-47c4-9e91-173516a5314d" width="300px">
<img src= "https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/905bfa1e-8414-4f58-80a8-376dee6b38bf" width="300px">

# Woensdag 28 februari'
## Analyseren
Samen met mijn team heb ik een taakverdeling gemaakt.

<img src="https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/05d93d07-e23a-4ff5-bcfc-352d378fc22d" width= "300px">

## Bouwen en testen
Ik ben begonnen aan het maken van een dialog. Donderdag wil ik het werkend krijgen.

<img src= "https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/4c62a840-0839-4f06-be3f-d510aa8ac9b0" width="500px">
<img src= "https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/2692ae4b-42a1-4713-8841-08910becfe4d" width="300px">

## Ontwerpen
Ik liep tegen een aantal dingen aan bij het bouwen. Ik ben daarom weer gaan schetsen, een simpele versie van een breakdownschets om me te helpen met het bouwen.

<img src="https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/0fd4aded-52b3-4682-89cc-e0cafc6064ab" height="300px">

# Donderdag 29 februari 
## Ontwerpen 
Ik kreeg het idee om een grid te gebruiken voor de dialog en heb een lay-out geschetst.

<img src="https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/0278df61-1e31-473b-809b-8d98f20c358b" width= "300px">

Ik heb vervolgens de javascript aangepast.

<img src= "https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/2f0d3715-227d-464d-9919-386bc1bb8b2f" width= "300px"> 

# Vrijdag 1 maart
## Reflectie methodisch handelen
Ik heb in een gedetailleerde roadmap mijn werkproces geschetst.

<img src="https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/97711705-f425-4ed7-89fa-a59170ef02cb" width= "500px">
<img src="https://github.com/Hadil24A/connect-your-tribe-squad-page/assets/144008714/3cce4a82-b56b-4385-a93b-80c42c794435" width= "500px">
