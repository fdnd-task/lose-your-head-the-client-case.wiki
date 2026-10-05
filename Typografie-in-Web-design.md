# Lose Your Head - The Client Case

## Typografie in Web design

Waarin je (meer) leert over lettertypes, hierarchie, schaal, font-pairing en toegankelijkheid


### Aanpak
In deze workshop krijg je een quiz met 9 vragen over web typografie. Weet jij de basisregels voor goede leesbare teksten nog? Hoe werkt de font-stack, en hoeveel font, text en fragmentation properties ken je al?

Daarna gaan we in de les experimenteren met _variable fonts_. Daarna ga je met je team experimenteren met de Modular Scale en toepassen op de opdracht van de opdrachtgever. 



## Variable fonts
Met variable fonts is het mogelijk om verschillende variaties van een lettertype in één enkel bestand te integreren. In plaats van een apart lettertypebestand voor elke breedte, het gewicht of elke stijl.

Een goede uitleg en voorbeelden staan beschreven op de website [A Variable Fonts Primer](https://variablefonts.io)

<video loop>
  <source src="https://github-production-user-asset-6210df.s3.amazonaws.com/1391509/665755814-05950efd-ec27-4466-8be5-28c917083561.mov?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20261005%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261005T160858Z&X-Amz-Expires=300&X-Amz-Signature=f8fb51fe360135591bb3ac0beb58027cafde6d2864ab34422898aabab11b56bf&X-Amz-SignedHeaders=host&response-content-type=video%2Fquicktime" />
</video>



### Variable fonts animeren met CSS

1. Check de fonts die je nu in je project hebt met [wakamaifondue.com](https://wakamaifondue.com). Bestudeer de eigenschappen van de fonts: Wat voor fonts gebruik jij in je project? WOFF? WOFF2? Hoeveel KB? 
2. Is een van de fonts een variable font? Zo niet, zoek dan een variable font om mee te animeren. Bv op fonts.google.com
3. Analyseer de variable axes van het variable font.
4. Maak de HTML, laad het font en gebruik de font-variation-settings in CSS om het font te animeren.

Gebruik de tutorial [Interactivity and Animation with Variable Fonts van Mandy Michael](https://24ways.org/2019/interactivity-and-animation-with-variable-fonts/) om te leren hoe je een variable font kan animeren. 



## Modular scale
Een Modular scale is een getal dat de verhouding weergeeft van de typografische hiërarchie. 

<img width="940" height="593" alt="image" src="https://github.com/user-attachments/assets/660e3110-907a-4e00-abd5-81372aa43726" />


In het artikel [More Meaningful Typography](https://alistapart.com/article/more-meaningful-typography/) staat een uitgebreide uitleg, en hoe je een modular scale kan toepassen op web design. 

### Opdracht: Varieren met hiërarchie en de Modular Scale voor jullie opdracht


1. Maak met je team 3 variaties waarbij je verschillende modular scales toepast op jullie opdracht. Gebruik hiervoor de website [Typescale.com](https://typescale.com).
Tip: Niet te voorzichtig, laat heel verschillende uitwerkingen zien, dan krijg je weer nieuwe ideeen, en wordt je goed in ontwerpkeuzes overbrengen …
2. Zet de variaties naast elkaar in Figma en noteer de scale. 
3. Bespreek de variaties en bedenk met je team wat je wil toevoegen aan jullie styleguide, en/of aan de opdrachtgever wil presenteren. 
4. Verwerk de modular scale in de global stylesheet 
Tip: je kan `clamp()` gebruiken om een minimale, optimale en maximale waarde mee te geven

