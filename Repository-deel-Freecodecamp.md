# Bootstrap
Bootstrap is een techniek die een goede weergave op ook de mobiele mogelijk maakt. Om er gebruik van te maken neem je de volgende code op in bovenaan de pagina:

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
Bootstrap heeft zijn eigen stijl button elementen, die zien er beter uit dan de eenvoudige HTML buttons.

`<button type="submit" class="btn">Like</button>` De button krijgt de breedte van de tekst
`<button class="btn btn-block">Like</button>` Button die de volledige breedte van scherm inneemt
