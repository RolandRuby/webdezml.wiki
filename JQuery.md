#jQuery

Inside your script element, add this code: 

    $(document).ready(function() { to your script. 

Then close it on the following line (still inside your script element) with: });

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

In de volgende regel staat een id met naam "target1"

     <button class="btn btn-default target" id="target1">#target1</button>

Deze kun je dan zo aanroepen:

    $("#target3").addClass("animated fadeOut");

3 manier om in het script een element aan te roepen:
m.b.v type: $("button"), class: $(".btn"), òf id $("#target1").


Een class toevoegen heb je gezien, gaat met addClass, een class verwijderen gaat met removeClass:

    $("#target2").removeClass("btn-default");

Met JQuery kun je ook CSS dynamisch aanpassen:
JQuery heeft een functie .css() waarmee je de CSS kunt laten veranderen.

Op de volgende manier kun je de kleur van #target1 aan laten passen naar blauw:

    $("#target1").css("color", "blue");

"Disablen" van een element met gebruikmaking van jQuery
Je kunt óók de niet CSS eigenschappen van HTML met jQuerie aanpassen
Je kunt bijvoorbeeld buttons "disablen". Dit houdt in dat de button "grayed-out" weergegeven wordt en dat deze niet reageert op klikken.

jQuery has a function called .prop() that allows you to adjust the properties of elements.
Zo kun je "disablen":

    $("button").prop("disabled", true);

Tekst veranderen in een element met gebruikmaking van jQuery
jQuery has a function called .html() that lets you add HTML tags and text within an element. Any content previously within the element will be completely replaced with the content you provide using this function.

Here's how you would rewrite and emphasize the text of our heading:

$("h3").html("<em>jQuery Playground</em>");   {vertaling volgt}

jQuery also has a similar function called .text() verandert tekst zonder tags toe te voegen. In other words, this function will not evaluate any HTML tags passed to it, but will instead treat it as the text you want to replace the existing content with.


### Remove an Element Using jQuery

jQuery has a function called .remove() that will remove an HTML element entirely

Remove element target4 from the page by using the .remove() function.

     .remove()

voorbeeld:

    $("#target4").remove("#target4");


Gebruik appendTo om elementen te verschuiven met jQuery
We gaan proberen om een element van de ene div naar de ander te laten verschuiven

jQuery heeft de functie appendTo() die HTML elements selecteert en deze aan een ander element plakt.

For example, if we wanted to move target4 from our right well to our left well, we would use:

    $("#target4").appendTo("#left-well");


Clone an Element Using jQuery
In addition to moving elements, you can also copy them from one place to another.

jQuery has a function called clone() that makes a copy of an element.

For example, if we wanted to copy target2 from our left-well to our right-well, we would use:

    $("#target2").clone().appendTo("#right-well");

de combinatie van twee functies heeft function chaining. Hier kloon je eerst iets en dan plak je het gekloonde naar rechts.

Target the Parent of an Element Using jQuery
Ieder HTML element heeft een parent element waarin de eigenschappen vastgelegd zijn.

For example, your jQuery Playground h3 element has the parent element of <div class="container-fluid">, which itself has the parent body.

jQuery has a function called parent() that allows you to access the parent of whichever element you've selected.

Here's an example of how you would use the parent() function if you wanted to give the parent element of the left-well element a background color of blue:

$("#left-well").parent().css("background-color", "blue")


### child eigenschappen van een element benaderen met behulp van jQuery

Many HTML elements have children which inherit their properties from their parent HTML elements.

For example, every HTML element is a child of your body element, and your "jQuery Playground" h3 element is a child of your <div class="container-fluid"> element.

jQuery has a function called children() that allows you to access the children of whichever element you've selected.

Here's an example of how you would use the children() function to give the children of your left-well element the color of blue:

$("#left-well").children().css("color", "blue")

Het zo aan elkaar knopen van twee functies heet "function chaining"

Je kunt een specifiek "child" aanspreken door een selector te gebruiken op de volgende manier:
target:nth-child(n). Hiermee kun je een specifiek(e) child-element of class aanspreken.

Op de volgende manier kun je een derde element in elke "well" de animeer/dans klasse geven
Here's how you would give the third element in each well the bounce class:

    $(".target:nth-child(3)").addClass("animated bounce");



