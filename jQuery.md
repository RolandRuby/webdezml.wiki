#jQuery

Voeg bovenaan de pagina de volgende code toe: 

    <script> $(document).ready(function(){
    ...
    });</script>

De volgende code laat de buttons op en neer gaan en text-primary heen en weer gaan.
    <script>
    $(document).ready(function() {
    $("button").addClass("animated bounce");
    $(".text-primary").addClass("animated shake");
    });
    </script>

In de regel hieronder staat een id met naam "target1"

     <button class="btn btn-default target" id="target1">#target1</button>

Deze kun je dan zo aanroepen:

    $("#target1").addClass("animated fadeOut");

3 manier om in het script een element aan te roepen:
m.b.v type: 
* button: $("button")
* class:  $(".btn")
* id:     $("#target1")

Een class toevoegen heb je gezien, gaat met addClass, een class verwijderen gaat met removeClass:

    $("#target2").removeClass("btn-default");

Met JQuery kun je ook CSS dynamisch aanpassen:
JQuery heeft een functie .css() waarmee je de CSS kunt laten veranderen.

Op de volgende manier kun je de kleur van #target1 aan laten passen naar blauw:

    $("#target1").css("color", "blue");

"Disablen" van een element met gebruikmaking van jQuery
Je kunt óók de niet CSS eigenschappen van HTML met jQuerie aanpassen.
Je kunt bijvoorbeeld buttons "disablen". Dit houdt in dat de button "grayed-out" weergegeven wordt en dat deze niet reageert op klikken.

Zo kun je properties van een element "disablen":

    $("button").prop("disabled", true);

Tekst veranderen in een element met gebruikmaking van jQuery
jQuery has a function called .html() hiermee kun je element code totaal overschrijven.

Zo kun je de tekst van onze heading overschrijven en benadrukken:

    $("h3").html("<em>jQuery Playground</em>");

Gebruik in plaats van .html()
    .text()   ...

... wanneer je niet wilt dat de code geevalueerd wordt.

### Het verwijderen van een element met jQuery.

jQuery heeft een functie .remove() die een HTML element helemaal kan verwijderen.

     .remove()

voorbeeld:

    $("#target4").remove("#target4");

Verschuiven van elementen:

jQuery heeft de functie appendTo() die een HTML element selecteert en deze aan een ander element plakt.

    $("#target4").appendTo("#left-well");

Verschuift target4 van rechts naar links:

Element "clonen":
Een kopie maken van een element: clone()
Voorbeeld:

        $("#target2").clone().appendTo("#right-well");

Hiermee kopieren we target2 van de linker-well, naar de rechterwell.
De combinatie van zoals hierboven twee functies heet "function chaining". 
Hierboven kloon/kopieer je eerst iets en dan plak je het gekloonde/gekopieerde naar rechts.

De "Parent" van een element benaderen met jQuery
Ieder HTML element heeft een parent element waarin de eigenschappen vastgelegd zijn.

For example, your jQuery Playground h3 element has the parent element of `<div class="container-fluid">`, which itself has the parent body.

jQuery heeft de functie parent() waarmee je de parent van een element kunt selecteren. Elk element heeft een parent.

Voorbeeld:

    $("#left-well").parent().css("background-color", "blue")

Hiermee kun je de parent en alle opvolging een blauwe achtergrond geven (gebruik van inheritance).

### child eigenschappen van een element benaderen met behulp van jQuery

Many HTML elements have children which inherit their properties from their parent HTML elements.

For example, every HTML element is a child of your `body` element, and your "jQuery Playground" h3 element is a child of your `<div class="container-fluid">` element.

jQuery has a function called children() that allows you to access the children of whichever element you've selected.

Here's an example of how you would use the children() function to give the children of your left-well element the color of blue:

    $("#left-well").children().css("color", "blue")

Het zo aan elkaar knopen van twee functies heet "function chaining"

Je kunt een specifiek "child" aanspreken door een selector te gebruiken op de volgende manier: 

    nth-child(n). 

Hiermee kun je een specifiek(e) child-element of class aanspreken.

Op de volgende manier kun je een derde element in elke "well" de animeer/dans klasse geven
Here's how you would give the third element in each well the bounce class:

    $(".target:nth-child(3)").addClass("animated bounce");

Target Even Numbered Elements Using jQuery
You can also target all the even-numbered elements.

    $(".target:odd").addClass("animated shake");

: ... target all the odd-numbered elements with class target and give them classes "animated" and "shake"

Note that jQuery is zero-indexed, meaning that, counter-intuitively, :odd selects the second element, fourth element, and so on.

Pagina laten verdwijnen
jQuery can target the body element as well.

Here's how we would make the entire body fade out: 

    $("body").addClass("animated fadeOut");

De elementen geanimeerd schudden en dan verwijderen:

    $("body").addClass("animated hinge body");



