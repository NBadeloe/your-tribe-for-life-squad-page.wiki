# Analyseren  

Tijdens deze sprint hebben wij voor het eerst kennis gemaakt met svelte en prismic.io. Individueel hebben we allemaal de tutorial [“How to Make a Website with SvelteKit”](https://prismic.io/blog/svelte-sveltekit-tutorial)  om kennis te maken met de werkwijze van svelte in combinatie met prismic.io als headless cms systeem.  Met deze basiskennis zijn wij begonnen met het maken van een datamodel. 


## Datamodel 

Het maken van een datamodel kan helpen bij het bedenken van een structuur die werk met jouw datagegevens. In ons geval bestaat een tribe(leerjaar) uit een aantal squads(klassen) en binnen die squads zijn er members(studenten). Dus wij waren op dit uitgekomen qua structuur: 

![data model](https://github.com/Finnvb/your-tribe-for-life-squad-page/blob/main/docs/data%20model.jpg)

Na feedback van Daan hebben wij ook de startjaar toegevoegd bij de tribe. 

Wij hebben ook met de hele squad een datamodel gemaakt voor de FDND prismic repo.  

![datamodel](https://github.com/Finnvb/your-tribe-for-life-squad-page/blob/main/docs/squad%20datamodel.png)

 

# Ontwerpen  

## Huidig design 

Ons huidig design is gemaakt door [Daan](https://github.com/DaanKorver) die ons heeft geholpen als team lead. In verband met tijd zijn wij met dit design gegaan inplaats van onze eerste idee.  

![sketch of a website ](https://github.com/Finnvb/your-tribe-for-life-squad-page/blob/main/docs/huidig%20design.PNG)

## Eerste idee 

Na lang brainstormen waren wij op het idee gekomen om een soort van metro systeem te maken voor de members binnen de founders tribe/squad. Dit omdat iedereen naar school komt met het openbaar vervoer en dit meestal een structuur heeft die later uitgebreid kan worden. Omdat wij nu een kleine opleiding zijn past dit ontwerp bij het idee van een algemene social website waar (oud) studenten hun voortgang bij gehouden kan worden.  

![](https://github.com/Finnvb/your-tribe-for-life-squad-page/blob/main/docs/sketches.jpg)


De inspiratie kwam van de display bordjes in de Japanse treinen en metro’s 

[ [Train Announcement] JR Yamanote Line with Takanawa Gateway sta.](https://www.youtube.com/watch?v=KHr2n4neEy8&ab_channel=MusashinoCh.%2F%E3%82%80%E3%81%95%E3%81%97%E3%81%AE%E3%83%81%E3%83%A3%E3%83%B3%E3%83%8D%E3%83%AB)

[Adventures in Japanese UI Design: Railway Information Systems](http://designmadeinjapan.com/magazine/adventures-in-japanese-ui-design-railway-information-systems/)

 

# Bouwen  

Het bouwen van dit project is voornamelijk gedaan met prismic.io als headless cms, svelte.  

Een van de leertaken is het vertalen van een datamodel naar een content strucutuur in een Headless CMS. Dit hebben wij gedaan door samen met de hele squad in prismic het datamodel te vetalen. Het datamodel is terug te zien in de analyse fase. 

De volgende stap was om dit te tonen op een website. Wij hebben de data gerenderd met behulp van svelte die de data van prismic op haalt en daarna verwerkt/renderd. 

## projectboard 

Wij hebben gebruik gemaakt van github’s projectboards om overzicht en prioriteit te houden. Als eerst hebben wij per losse pagina’s de feature opschreven. Op basis van alle pages en hun feature hebben wij prioriteiten gesteld met behulp van de Moscow methode. De hoogste prioriteit is een must have, should have is voor dingen met een middelhoge prioriteit en een could have is iets wat we wel willen maar die niet per se er hoeft te zijn. 

# Integreren 
to be updated
# Testen 
to be updated