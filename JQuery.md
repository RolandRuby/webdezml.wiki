#JQuery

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