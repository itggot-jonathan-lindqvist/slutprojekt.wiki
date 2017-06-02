# IdeaWire
## Generates ideas for you!

### Basic Info
* Vad är det för typ av sida?

Min hemsida ska hjälpa användaren att "generera" ideer, till exempel skolarbeten, namn på företag eller dylikt. Man ska också kunna spara sin profil, alltså ska det finnas en inloggning som man kan använda. Eftersom att man har en inloggning är tanken att generatorn ska bli mer och mer personlig då man ger den mer och mer information. Man kan också spara sina gamla ideer.

* Vilka enheter/plattform kommer sidan att finnas på?

Tanken är i grunden för desktop (1600x900), sedan mobilen (Galaxy S5 360x640) och sist men inte minst ipad (768x1024). 

### Skisser
(Ligger i "misc" mappen)

# 2017-04-25
Template mappar och kod till github. Började skissa på de olika vyerna, blev klar med Desktop och Mobile men inte Ipad. Problemet var att skapa unika vyer för varje plattform. Nästa tillfälle ska jag jobba med att skapa hemsidan för mobilen, problem jag kan stöta på då är att det inte kommer se ut som jag vill. 

# 2017-05-02
Denna lektion började jag att arbeta på självaste koden till hemisidan, blev klar med att välja färg till headern. Försökte att använda mig utav parallax för att det skulle se snyggt ut men gav upp på den iden då det var alldeles för svårt.Började också att arbeta på logan till hemsidan, gick ganska bra men det svåra var att få den att se bra ut. Det jag satsar på att göra klart tills nästa tillfälle är logan och börja jobba mer på självaste sidan. Problem som kan uppstå är i koden då något går snett.

# 2017-05-09
Gjorde klart logotypen, problem fanns med att den inte blev snygg (pixlig) men löste det genom att skapa en kopia utav logotypen själv fast större. Sedan började att faktiskt designa första sidan för mobilen, gick bra dock var det några mindre problem som löstes snabbt genom att hantera flex på rätt sätt. Sedan ändrade jag lite från skissen hur mobilen kommer se ut, istället för att det kommer var allt på en sida är det utspritt i steg. Detta gör det smidigare och snyggare samt lättare att följa. Lite andra ändringar är jag skapade min egen "dropdown" meny och att jag tog bort några knappar som kommer flyttas till andra sidor. 
Nästa tillfälle ska jag lägga till en "Nästa Steg" knapp för att man ska komma till steg 2, detta känns som det kan bli svårt att få knappen på rätt plats. Men kan antagligen lösas ganska enkelt med olika divs. Jag ska också göra klart index sidan totalt (för mobil) sedan påbörja sida/steg 2. Vilket i princip kommer se likadant så kommer inte vara några större problem.

# 2017-05-10
Gjorde klart index sidan för mobil och step2 sidan också. Skapade lite simpla "next" och "back" knappar för att unna navigera sidorna. Att skapa dessa knappar och få dem på rätt ställe var inte lika svårt som jag trodde att det skulle vara, det var i princip som att göra en footer som alltid är längst ner. Kanske har lite väl många divs och klasser men kollar på det senare när jag ska optimera sidan. 

Det som jag ska göra nästa gång är att göra (förhoppningsvis) sista sidan för mobilen, det som kan vara svårt är att få det att se snyggt ut då jag inte vet hur det ska se ut. Jag vet inte detta för jag gick emot mina egna skisser, antigen kommer jag få skissa på en ny design eller så får jag testa mig fram.

# 2017-05-16
Denna lektion ska jag göra klart sista sidan för mobilen, och om jag har tid över ska jag göra en hamburgarmeny. Det som kan vara jobbigt är att få den sista sidan att se bra ut.

Denna lektionen blev jag klar med sista sidan för mobilen, började på menyn. Menyn var inte svår att skapa men har just nu problem att animera den så den åker in och ut. Det är vad jag ska göra nästa lektion och det som kommer vara svårt är att hitta ett bra sätt att animera den på. Sedan ska jag också börja jobba på Ipad sidorna och det som är svårt med det är att jag inte har en riktig design för de sidorna.

# 2017-05-20
Det jag har gjort idag är att göra klart naven för mobilen, det var svårt att göra faktiskt eftersom att jag ville förbättra animationen från gamla projekt. Detta gjorde att jag var tvungen att hitta ett nytt sätt, förut kunde jag nästan göra det enbart med CSS och lite javascript men nu krävdes det mer javascript. Jag är nöjd med resultatet för att det ser bättre ut nu men kan alltid förbättras så om jag har tid över kommer jag finslipa det ännu mer.
 
Skissade också iPad vyerna, de problem som jag stötte på var att skapa en unik design, något som skiljer sig från mobilen och desktop varianten. Jag löste det genom att försöka tänka helt annorlunda, resultatet blev en "card" baserad design för Ipaden med en sök funktion. (Skissen ligger nu också i misc mappen).

Andra problem som uppstod vara att när jag började skapa Ipad variationen mixades koden för mobil och Ipad, till exempel om jag ändrar höjden på headern ändrar till både Ipad och mobil, detta kan lösas genom att ändra media query. Gränsvärdena är självklart fel och det är  något jag får ändra nästa gång jag jobbar med detta projekt. Och dessutom ska jag göra klart minst den enda sidan för Ipaden.

Problem som kan uppstå då är media query som jag redan upptäckt men också att skapa bra cards. Ännu en sak som kan vara jobbigt att skapa är sökfunkktionen.  

# 2017-05-21
Det jag gjorde idag var att jobba på Ipad varianten, löste det med media query genom att lägga till fler attributer i css. Sedan skapade jag en footer som kommer användas i både Ipad och desktop, inga svårigheter med den. Dock ett problem som jag har stött på och inte löst är att ikonerna är för små för Ipaden. Mina ikoner är material design och får därför en bestämd storlek och om jag försöker ändra den storleken så går det inte. Om jag inte inte hittar ett sätt att ändra det i CCS:n får jag ladda ner bilder i olika storlekar och lägga dem i ett spritesheet. 

Det jag ska göra nästa gång är att designa raderna med cardsen sedan borde Ipad varianten vara klar. De problem som kan förekomma kan vara att allt inte hamnar på rätt plats, men kan lösas smidigt med fler boxat i HTML.

# 2017-05-24
Det jag gjorde detta datum var att jag gjorde klart Ipad vyn till 90%, det jag har kvar är att göra ikonerna till rätt storlek, just nu är de för små och sedan måste jag anpassa naven/hamburgare menyn till Ipad också, just när är den för liten. Problem som jag stötte på när jag skapade sidan för Ipaden vara att först och främst med text som finns på sidan. Inuti cardsen hade texten margin åt alla möjliga håll som gjorde att det inte såg särskilt bra ut men fixades snabbt med lite klasser och ids där jag tog bort margin. Sedan var det problem med att Ipad CSS:en mixades lite med CSS:en med mobilen men fixade det genom att sätta "display flex" på några divs för mobilen. 

Sedan nästa tillfälle ska jag hitta en lösning till ikonerna och naven, möjliga lösningar till det är bara att hitta rätt klass att ändra på eller så laddar jag ner SVG varianter av ikonerna och lägger dem i ett spritesheet. Och menyn får jag kolla in på mer om den kan ändras på genom javascript men i värsta fall får jag skapa en separat meny för ipaden. Och om jag har tid över skapar jag en halvt fungerande sökfunktion. 

# 2017-05-25
Idag jobbade jagintr på att fixa ikonerna eller naven utan började jobba på desktop varianten istället. Jag kollade snabbt på ikonerna och naven men det var inga snabba lösningar så började jobba på desktop som sagt. Fick en bra början till grunden men allt är inte där än. Det som gick bra vara att skapa en grundlig struktur i HTML men problem som jag stötte på var att knapparna som jag anävnder är helt i CSS. Och först ville de inte animeras rätt och sedan hamnade de inte på rätt plats. Detta löstes genom att testa mig fram i CSS med olika värden och sedan för att få rätt plats ändra jag och la till saker i "Inspektera".

Det som jag ska jobba på nästa gång är att få alla saker som saknas för desktopen sedan finslipa det. Problem som kan uppså är att det inte ser rätt ut eller att jag inte blir nöjd med designen, så fall får jag skissa en ny design eller göra små justeringar för att det ska bli rätt. Om jag blir klar med det då kollar jag på ikonerna och naven och samma problem kan uppstå som nämnt innan.

# 2017-05-30
Idag gjorde jag en hel del, blev klar med desktop varianten. Valet med knapparna gjorde jag klart la till knappen för att "generera iden", sedan la jag till "searchbaren" (med animation). Jag fixade också menyn så att den har en skugga när den är ute sedan tas den bort när man inte har menyn uppe. Jag fixade även ikonerna till rätt storlek för ikonerna, gjorde det genom att använda "!important" i media query. 

Problem/utmaningar som jag stötte på när jag fixade allt detta var först och främst att knapparna var inte på samma höjd som texten till knapparna men det var för att texten hade lite margin som jag hade glömt av. Sedan använder jag mig utav wrap för att höjden kan variera för desktopen. Men när de skulle åka upp till höger när de inte fick plats längre ner så hamna de jätte långt ut till höger men löstes med att sätta en bestämd längd på knapparna och texten. Sedan såg inte sökfunktionen ut som jag ville ibörjan men efter att testat mig fram med olika värden i CSS:en. Dock ser det inte bra ut för ipaden.

Nästa tillfälle ska jag fixa en favicon, fixa sökfunktionen till ipaden sedan ska jag optimera hela koden. Kolla om CSS:en innehåller dubbletter eller om jag behöver skapa spritesheet. 

#2017-06-01
Har återigen ändrat en ganska stor del av sidan, inte visuellt men har ändrat koden ganska drastiskt. Förts och främst la jag till faviconen. Inget svårt med det. Andra saken jag ändra var att jag tog bort onödiga bilder från "img" mappen, sedan la jag också till mer förklarande kommentarer i index koden men även i javascript och css. Sedan skapa jag en funktion som faktiskt genererar idéer för användaren. Detta gjorde jag med javascript och eftersom att jag nu kan ha två sidor i en sida kunde jag ta bort "step3.html", alltså är koden ganska mycket mindre och effektivare. Använde mig lite utav jquery också så var tvungen att lägga till jquery filen. Jag förbättrade även error sidan, inte mycket med den ser bättre ut och är mycket enklare att förstå. Sista saken jag gjorde var att validera alla html sidor och CSS:n, hade massa errors på index, inte lika många på step2and3.html. Sedan var det lite varningar på CSS:n och fanns lite dubletter som fixades. 

Problem som jag stötte på när jag skulle validera var att mina switch knappar, jag fick inte ha divs inuti labels. Vet inte varför för det funkade men det gav errors så var tvungen att fixa det och blev antagligen bättre. Jag löste det genom att söka upp hur man gjorde switch knappar på ett annorlunda sätt. Sedan hade jag även ett problem på min andra html sida, "step2and3.hmtl", med i princip samma sak som förra problemet. Jag kunde inte ha attributen "button" inuti attributen "a", detta gav errors men löste genom att ta bort button. Ännu ett problem so uppstod var att när jag skapade javascriptet för att random ide generator. Men löste det med att bara testa olika lösningar.

Nästa gång ska jag se om det finns fler saker jag kan optimera och jag måste kolla min dokumentering om den är rätt genomförd annars får jag fixa till det. Och om jag har tid över ska jag fixa switch knapparna så de inte är lika långa.   