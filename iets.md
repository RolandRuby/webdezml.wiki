CSS

zet de volgende regel in je pagina om te linken naar het centrale CSS bestand genaamd "stijlen.css":
<link rel="stylesheet" href="stijlen.css">.

bladwijzer maken pagina 116

118 "lees meer" tekstje die link is

178 basis van formulier <form>
met action kan een ingevuld formulier naar een cgi of php script gestuurd worden ter verwerking.
voorbeeld: <orm action="/verwerk.cgi"> of <form action='http://www.domein.nl/verwerk.php>

browser verzendt aanvraag naar webadres en geeft eigen identiteit weer in header, informatie verzoek aan server in body

<form method GET : formuliergegevens worden toegevoegd aan de URL waarmee het formulier wordt verstuurd. dit vindt echter ongecodeerd plaats. limiet op lengte vanuit URL kan worden overschreden. is ook niet bedoeld voor verzenden grote hoeveelheden data

< form method POST: formuliergegevens worden niet in URL maar in body van de HTTP-aanvraag geplaatst: kan meer data in, kunnen ook bestanden in mee worden gepost
enctype moet ingesteld worden wanneer er bestanden mee moeten kunnen worden gestuurd
autocomplete staat standaard aan maar kan uitgezet worden door "autocomplete="off" (bijvoorbeeld bij captcha)

tussentijds opslaan ingevulde gegevens en opslaan ingevulde gegevens:
<input type="submit" formnovalidate name="verzenden" value="Opslaan en later doorgaan">
<input type="submit" name="verzenden" value = "Verzenden, het formulier is ingevuld">

hierna moeten de tussentijds opgeslagen gegevens ook weer opgehaald worden

autofocus: direct de cursor op het goede invoerveld zetten





