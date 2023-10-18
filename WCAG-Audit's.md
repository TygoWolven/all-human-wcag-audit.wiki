Voor de website van _Restaurant De Krokodil_ ga ik 2 WCAG Audit's doen. De reden dat ik voor deze website is gekozen, is omdat dit de website is van mijn werkgever. Ik werk hier momenteel 2 keer in de week als barman.

Één van de tests die ik ga doen is geautomatiseerd met Lightouse, en de andere test is handmatig.

## Lighthouse Audit

Dit is de geautomatiseerde test. Als resultaat uit de test komt het volgende:

![image](https://github.com/TygoWolven/all-human-wcag-audit/assets/144010858/cdbb74f3-aac5-4304-b9b6-87a9633e1e7a)

![image](https://github.com/TygoWolven/all-human-wcag-audit/assets/144010858/7bf3e317-d526-4e57-bffe-e6dad175f141)

Over het algemeen een goede score, we gaan nu alleen kijken naar de Accesibility.

Met een score van 94 is de website van _Restaurant de Krokodil_ goed onderweg. Er zijn wel aan paar aandachtspuntjes waardoor de site nog beter toegankelijk kan worden voor iedereen. De eerste opmerking is het contrast: "Background and foreground colors do not have a sufficient contrast ratio.". Dit is ook iets wat mij gelijk opviel toen ik aan kwam op de site. Naast het feit dat het een slechte keuze is geweest, zijn ze we 

![image](https://github.com/TygoWolven/all-human-wcag-audit/assets/144010858/48316c7c-d1b0-4979-aa21-7cbafddbb39d)

Het volgende aandachtspunt gaat om dat er geen beschrijving staat bij de link. Nu denk ik dat het in dit geval niet heel erg op te lossen is, omdat het gewoon het logo van het bedrijf is. Hier hoort geen tekst of iets dergelijks bij te staan in de layout  die gebruikt wordt.

![image](https://github.com/TygoWolven/all-human-wcag-audit/assets/144010858/f4daef62-32e8-4b4c-bf0e-351628d11359)

Dit waren de enige 2 aandachtspunten die bij de website de toegankelijkheid omlaag halen, dus nu gaan we door met de handmatige test.


## Handmatige Audit

![image](https://github.com/TygoWolven/all-human-wcag-audit/assets/144010858/513cfc1d-b205-4d63-b0a4-b40784eeb59a)

De eerste handmatige test die we gaan doen is met onze TAB-toets. Om te kijken of we op een logische manier door de website geleid worden.

![image](https://github.com/TygoWolven/all-human-wcag-audit/assets/144010858/207c1935-2807-43fe-8af0-3eabb660dc41)

Als eerste word ik van links naar rechts door de navigatiebalk geleid. Dit lijkt mij het beste wat er kan gebeuren, omdat je zo gelijk een beeld hebt wat er allemaal te vinden is op de website.

Waar mijn TAB daarna heen ging zou ik niet weten. Ik raakte een beetje verdwaald en het was niet meer duidelijk waar mijn TAB stond. Ik denk dat daar mogelijk nog wel wat extra tijd aan besteed kan worden om te zorgen dat het duidelijker is hoe je door de site geleid wordt.

![image](https://github.com/TygoWolven/all-human-wcag-audit/assets/144010858/e4c54207-b84e-43e5-a41a-285a744d66af)

De tweede handmatige test heeft te maken met de visuele volgorde op de website.

De visuele volgorde heeft te maken met de DOM tree (Document Object Model). Dit heeft te maken met hoe de elementen genest zijn in je code, en of je hiervoor de juiste code gebruikt. In de geteste website zie ik vrijwel alleen maar divs, divs hebben geen semantische waarde en zijn daarom niet de beste optie om te gebruiken. Naast het feit dat het geen goede keuze is geweest, zijn ze wel goed genest. Alles komt overeen met hoe het op de website weergegeven wordt.

## Kleur en Contrast Test

Bij deze test ga ik verschillende onderdelen van de website testen op kleuren en contrast. Dit ga ik doen aan de hand van de _Colour Contrast Analyser (CCA)_ software. Deze software test op 3 contrastvlakken, op A, AA en AAA. Hoe meer A's er door de test komen, hoe beter je contrast is van de website. 

Om te beginnen bij de navigatiebalk.

![image](https://github.com/TygoWolven/all-human-wcag-audit/assets/144010858/e4c54207-b84e-43e5-a41a-285a744d66af)

De tekstkleur heeft HEX: #F8F3EF. Deze tekst staat op de achtergrondkleur HEX: 1B1B1B. Dit heeft een groot contrast van 15,6 : 1 en is daarom geslaagd voor alle 3 de contrast testen. In de onderstaande afbeelding is het volledige overzicht van deze test te zien.

![image](https://github.com/TygoWolven/all-human-wcag-audit/assets/144010858/ac769300-002b-425e-be66-2f2ae1e83205)

Bij deze website staat alle normale tekst, boven afbeeldingen die vrij donker zijn en een blur hebben. Hierdoor zijn ze beter leesbaar dan zonder blur, maar kan het contrast heel erg verschillen per regel. Voor een goed contrast voor normale tekst moet er minimaal 4,5 : 1 uit de test komen. Ik heb op een aantal plekken van de achterliggende afbeeldingen de kleur gepakt om te testen, en dit zijn de contrast resultaten:

- 13,2 : 1
- 11,8 : 1
- 16,4 : 1

Zoals uit de resultaten blijkt, is er overal een heel goed contrast aanwezig. Waardoor alle tekst toegankelijk is voor vrijwel iedereen.

Dan gaan we nu door naar de grote teksten. Deze hebben minimaal een contrast nodig van 3,1 : 1 om door de testen te komen. Ik merk ook bij het testen dat de contrasten al veel lager liggen dan bij mijn voorgaande testen. In de onderstaande afbeelding bij het kopje "Speciale verzoeken" is het contrast 4,1 : 1. Dit gaat er mee door, kijkende naar de richtlijnen, maar het zou beter nog wat meer contrast kunnen zijn.

![image](https://github.com/TygoWolven/all-human-wcag-audit/assets/144010858/ea1f145c-22ff-4e06-84a3-c968501fb805)
