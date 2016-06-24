# Bootstrap
Bootstrap is een techniek die een goede weergave op ook de mobiele mogelijk maakt. Om er gebruik van te maken neem je de volgende code op bovenaan de pagina:

`<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.3.1/css/bootstrap.min.css"/>`

Gebruik .container voor een vaste breedte responsive container.

`<div class="container">`
  `...`
`</div>`

Gebruik .container-fluid voor de volledige container die responsive is, die de hele breedte beslaat van het scherm(pje).

`<div class="container-fluid">`
  `...`
`</div>`

Automatisch schaalbaar kattenplaatje op pagina zetten:
`<img class="img-responsive" src="http://bit.ly/fcc-running-cats">`

Centeren van element tekst:
`<h2 class="red-text text-center">your text</h2>`

# Bootstrap buttons
Bootstrap heeft zijn eigen stijl button elementen, die zien er beter uit dan de eenvoudige HTML buttons. Ze kunnen aan class a (link), class input of class button toegevoeg worden. 

`<button type="submit" class="btn">Like</button>` De button krijgt de breedte van de tekst
`<button class="btn btn-block">Like</button>` Button die de volledige breedte van scherm inneemt

#Bootstrap button kleuren
De btn-primary class is de voornaamste kleur die je in je app gebruikt. Het is nuttig om hiermee te kunnen "highlighten".
Deze class heeft ook de class btn en btn-block nodig.

Button donkerblauw: 
`<button class="btn btn-block btn-primary">Like</button>`

Button lichtblauw
`<button class="btn btn-block btn-primary btn-info">Info</button>`

Button rood:
`<button class="btn btn-block btn-danger">Delete</button>`

3 bootstrap buttons naast elkaar plaatsen:

        <div class="col-xs-4">  <button class="btn btn-block btn-primary">Like</button></div>
        <div class="col-xs-4"> <button class="btn btn-block btn-info">Info</button></div>
        <div class="col-xs-4"> <button class="btn btn-block btn" >Delete</button></div>

col-xs-4 corresponderend met grid 4 (zie image hieronder), extra klein

[Buttons bootstrap](http://getbootstrap.com/css/#buttons)


![Grid](https://camo.githubusercontent.com/dde8b8329db4e732d8fc91a3fad4de9e6e2dd53e/68747470733a2f2f7777772e657665726e6f74652e636f6d2f73686172642f733131362f73682f66303934346439372d303862382d343631352d383237332d6133323762663431666230352f646531613361636263656566383961652f646565702f302f)

Je kunt elementen in een rij opnemen met `div class="row"` en dan binnen die rij de positie bepalen met gebruikmaking van bovenstaande grid:

     <div class="row">
     <div class="col-xs-4"><button class="btn btn-block btn-primary">Like</button></div>
     <div class="col-xs-4"><button class="btn btn-block btn-info">Info</button></div>
     <div class="col-xs-4"><button class="btn btn-block btn-danger">Delete</button></div>
     </div>

Je kunt een bibliotheek genaamd "Awesome Icons" toevoegen aan je app ([Awesome Icons](http://fontawesome.io/icons/)). Neem hiervoor de volgende regel op bovenaan je html:

     <link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/font-awesome/4.5.0/css/font-awesome.min.css"/>

"Like" duimpje op de knop laten weergeven:
    `<i class="fa fa-thumbs-up"><button class="btn btn-block btn-primary">Like</i></button>`

Delete button: "fa-trash"
Info knop: "fa-info"

Voorbeeld van een bootstrap rij:

    <div class="container-fluid">
    <h3 class="text-primary text-center">jQuery Playground</h3>
    <div class="row">
    </div>
    </div>





