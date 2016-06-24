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
Now let's remove an HTML element from your page using jQuery.

jQuery has a function called .remove() that will remove an HTML element entirely

Remove element target4 from the page by using the .remove() function.
