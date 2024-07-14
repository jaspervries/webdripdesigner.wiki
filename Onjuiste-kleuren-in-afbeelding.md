Het kan voorkomen dat een afbeelding, die met de WebDRIP Designer gemaakt is, niet zuiver uit de kleuren zwart, wit, rood en/of geel bestaat. De afbeelding lijkt visueel correct, maar nadere inspectie laat zien dat er willekeurige pixels met een iets afwijkende kleur verspreid zijn over de afbeelding. 

## Symptomen
Op het oog lijkt de afbeelding correct. Toch meldt de DRIP-centrale dat er te veel kleuren in de afbeelding aanwezig zijn, waardoor deze niet gebruikt kan worden.

Onderstaande afbeelding illustreert het probleem. Linksboven staat een correcte afbeelding met de juiste kleuren. Rechtsboven lijkt dezelfde afbeelding te staan, maar toch is dit niet het geval. Dit wordt duidelijk wanneer in bijvoorbeeld Paint de zwarte achtergrond met het emmertje blauw wordt gemaakt. In geval van de correcte afbeelding linksboven kleurt, zoals verwacht, de hele aaneengesloten achtergrond blauw. Dit levert het resultaat linksonder. Wanneer dit wordt gedaan met de afbeelding rechtsboven, worden er willekeurige pixels onthuld die niet helemaal perfect zwart zijn. Zie de afbeelding rechtsonder.

![vergelijking](https://github.com/user-attachments/assets/19d7b8b1-3c9a-448b-9af7-270291c943bc)

## Oorzaak
De willekeurige pixels met onjuiste kleuren worden veroorzaakt door privacyinstellingen van de webbrowser. Om je te beschermen tegen volgen, worden afbeeldingen die gegenereerd worden middels de Canvas techniek voorzien van willekeurige pixels, om de identiteit van je browser te verhullen. Dit wordt anti-fingerprinting genoemd en is terug te vinden privacyinstellingen van je browser. WebDRIP Designer gebruikt de Canvas techniek voor het renderen van afbeeldingen en wordt hierdoor dus getroffen.
Zie https://fingerprint.com/blog/browser-anti-fingerprinting-techniques/#randomization voor achtergrondinformatie over deze anti-fingerprinting methode.

## Workaround
Om te voorkomen dat er willekeurige pixels in DRIP-afbeeldingen verschijnen, kunnen de privacy-instellingen in de browser worden aangepast. Geadviseerd wordt om enkel een uitzondering voor WebDRIP Designer toe te voegen. In Firefox kan dit door op het schildje voorin de adresbalk te klikken en daar _Verbeterde bescherming tegen volgen_ uit te schakelen. Zie onderstaande afbeelding.

Bij gebruik van WebDRIP Designer gehost op wdd.s200.nl heeft het wijzigen van deze instelling geen impact op je privacy. Er worden door het uitschakelen van deze instelling geen extra gegevens opgeslagen bij het gebruik van WebDRIP Designer. Welke gegevens worden opgeslagen, is aangegeven op de pagina _Over de WebDRIP Designer_.

![instelling](https://github.com/user-attachments/assets/42a8d12f-61e0-4f15-aa13-1308b9418797)
