Na aanleiding van deze opdracht wil ik graag reflecteren en kijken wat ik kan meenemen naar de volgende opdrachten.

# Bekijk de feedback die je hebt gekregen op 2.4.3 en schrijf wat je de volgende keer beter kan doen.
Voor deze opdracht werd er door een docent en een tweedejaars gekeken naar je code en wat je de volgende keer anders kan doen. Hierbij heb ik feedback gekregen van Dorien (docent) en [David](https://github.com/SamaraFellaDina/connect-your-tribe-profile-card/issues/6) (Tweedejaars).
## Dorien
Dorien heeft het volgende gezegd over mijn project.

_"Goede reflectie op het criterium geschreven Sammy. Ik zie wel dat je nog de analyse fase mist in je wiki. Daarnaast kleine tip met console.log definieer je niks maar output je een waarde ;)_

_Qua code: Je gebruikt teveel divs. Let op structuur en semantiek. Ik zie nog wat 'spul' in je project dat je niet gebruikt zoals commented code, logo dat je niet gebruikt. Haal dit weg, dan houd je het netjes."_

### Wat ga je de volgende keer anders doen?
* Mijn code iets netter maken door oude code weg te halen. Die staan dan als comment in mijn code. 

![image](https://github.com/SamaraFellaDina/connect-your-tribe-profile-card/assets/144009778/70b1048b-a388-4bb5-aec8-0bd16a6d7157)

* Minder gebruik maken van divs
  * Kijk naar een artikel over `section`, `div` en `article`.
  * Ik doe dit nog veel te vaak, maar ik moet dus kijken naar een manier om dit minder te doen.
* Maak de wiki meer een geheel door ook meer te schrijven in de analyse en andere pagina's waar je dit project niet naar hebt gekeken. 


## David
David had een [issue](https://github.com/SamaraFellaDina/connect-your-tribe-profile-card/issues/6) gemaakt waarin hij erg positieve feedback liet zien. 

![image](https://github.com/SamaraFellaDina/connect-your-tribe-profile-card/assets/144009778/21963819-f616-4ad1-b62c-9714935428a5)


# Schrijf welke interessante dingen je bent tegengekomen tijdens de code review 
Ik heb naar verschillende code gekeken van verschillende mensen. Ik heb ook de link erbij genoteerd waar je de originele code kan vinden

## interessante code van anderen
> Wanneer je op de naam klikt, zie je de originele code waarover ik ga vertellen.

### [@Koeenm](https://github.com/koeenm/connect-your-tribe-profile-card/blob/5f6aa9f2f98164a179a371c5bd0568a0cfc86766/public/style/style.css#L113)
Koen heeft voor zijn `img` een `object-fit:cover;` gebruikt, waarbij de afmetingen van de afbeelding op een goede manier wordt aangepast. Zo stretched de afbeelding niet 

```css
  object-fit: cover;
```

Anders komt die er zo uit te zien, yikes! Zelf maakte ik geen gebruik van deze waarde. Ik deed dit:

![image](https://github.com/SamaraFellaDina/connect-your-tribe-profile-card/assets/144009778/91f54684-357f-44a8-9456-a1205e10cdca)


```css
width: 10em;
height: auto;
```

Maar daardoor is de afbeelding niet helemaal egaal, het kan dus beter zo:

```css
width: 10em;
height: auto;
object-fit: cover;
```
Zo wordt de afbeelding ook op een juiste manier geschaald en gemaskeerd.

### [@itsValyria](https://github.com/itsValyria/connect-your-tribe-profile-card/blob/ad2aa71d54aabaf96cb2c8eec524de6c803067c1/public/script.js#L1-L8)
Eva heeft een interessante code gebruikt waarbij het kaartje van haar "flipped". Zij voegt simpelweg een `class` toe waardoor het kaartje dmv de css omdraaid. 

```js
var cards = document.querySelectorAll('.main__card--positioning');


cards.forEach((card) => {
  card.addEventListener('click', function() {
    console.log(card)
    card.classList.toggle('main__card--flip');
  });
});
```

### [@BibekMA](https://github.com/BibekMA/connect-your-tribe-profile-card/blob/2728cf776335561ff348947ee8999304d662cef0/views/index.ejs#L27-L33)
Bibek heeft op een andere manier de `.js` genoteerd. Hierbij gebruikt hij een andere manier van een taak noteren dan ik heb geleerd. 
```js
   <script>
        let squareone = document.querySelector(".square-one");
        
        squareone.onclick = function () {
          squareone.classList.toggle("active");
        };        
   </script>
```

### [@christoph3r3w](https://github.com/christoph3r3w/connect-your-tribe-profile-card/blob/ce1c972070c13a85f295644914ad537ffbe66b85/public/scripts/date.js#L2-L17)
Christopher heeft hele interessante code gebruikt, waarbij er op zijn website de huidige tijd wordt weergeven

```js
const CT = document.querySelector('.current_T');

function taskbar_time() {
    const now = new Date();
    const T_hour = String(now.getHours()).padStart(2, '0');
    const T_minute = String(now.getMinutes()).padStart(2, '0'); 
    const T_time = T_hour + ':' + T_minute;
    CT.innerHTML = T_time;
}

setInterval(taskbar_time, 1000);
taskbar_time();
```
Tijdens dat ik naar zijn website keek viel het mij al op. Echt een leuk iets dat je de tijd actief kan laten veranderen dmv het te laten baseren op de tijd van je taskbar.

## wat jij daarvan mee naar een volgende opdracht?
Er is verschillende code waarbij ik iets aan heb, alleen weet ik niet zeker of ik het allemaal ga gebruiken. 
1. Ik vind het sowieso handig om `object-fit: cover;` die ik bij [Koen](https://github.com/SamaraFellaDina/connect-your-tribe-profile-card/wiki/%F0%9F%92%ADReflectie#koeenm) zag. Deze hou ik graag in mijn achterhoofd, aangezien het voor de weergave erg goed van pas komt.
2. Misschien wil ik met de volgende opdracht ook iets flippen, of de class te veranderen. Dus is het goed om te kijken hoe [Eva](https://github.com/SamaraFellaDina/connect-your-tribe-profile-card/wiki/%F0%9F%92%ADReflectie#itsvalyria) Dit heeft aangepakt in haar code.
3. Ik vond het bijzonder hoe [Bibek](https://github.com/SamaraFellaDina/connect-your-tribe-profile-card/wiki/%F0%9F%92%ADReflectie#bibekma) zijn code had genoteerd, maar ik vind het zelf niet nodig om dit mee te nemen aangezien ik deze stappen net op een andere manier volg. Ik vind het onnodig om een andere manier te leren terwijl ik al weet hoe ik deze stappen moet navolgen.
4. Ik vind het leuk om te zien dat [Christopher](https://github.com/SamaraFellaDina/connect-your-tribe-profile-card/wiki/%F0%9F%92%ADReflectie#christoph3r3w) een manier heeft gevonden om code te laten basseren op informatie die uit het systeem van de computer komt. Ik weet zelf nog niet of dit van pas gaat komen, maar het is goed om te weten hoe je dit kan handteren en dat het mogelijk is. 

