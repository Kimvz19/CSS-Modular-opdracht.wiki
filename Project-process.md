## Basis nintendo

Op 9 maart heb ik om hulp gevraagd bij Sanne met het opzetten van de basis van de Nintendo. Ik had problemen met het opzetten van juiste Html code omdat ik wilde buttons gebruiken. Maar op een 1 of andere manier had kon ik geen sections gebruiken omdat ik dan section had die ik niet gebruikte, niet bij nadenkende dat ik die op display:none; kon zetten. Daarnaast vond ik het lastig om te werken met vh & vw te werken, omdat het niet helemaal lekker liep bij de responsiveness. Voor responsiveness gebruikte ik altijd @media (min-width: ...), maar Sanne kwam met een andere oplossing : orientation: landscape en portrait. 
<br>
<br>
Dit is de html opzet van alleen de basis van de nintendo. Ik heb bij de huidige code een section erbij geplakt omdat als het formaat op het grootst is, wil ik dat er een bovenkant bijkomt als de "echte oude versie" van de nintendo.  

info over orientation : https://developer.mozilla.org/en-US/docs/Web/CSS/@media/orientation

<img width="300" alt="Scherm­afbeelding 2025-03-19 om 10 37 36" src="https://github.com/user-attachments/assets/4984805c-f5f0-4465-8cf5-a11cc75e61c3" />

<img width="300" alt="Scherm­afbeelding 2025-03-19 om 10 39 09" src="https://github.com/user-attachments/assets/46c65ea3-ddb4-48c1-94fc-87c949ddad5a" />

***

### 1ste & 2 poging Nintendo basis 

<details>
<summary>3 maart 2025 </summary>
Vandaag heb ik geprobeerd om de basis van de Nintendo switch lite te maken. Dit ging alleen zo makkelijk zodat ik had gehoopt!
Als eerst heb ik in Vscode een poging geprobeerd. Ik wilde in het begin geen divjes gebruiken, maar door de validatie voorwaarden van een section en article, heb ik het voor mijzelf wat moeilijker gemaakt dan moest. 


Mijn bedoeling was om het bovenste gedeelte van de ul onder de section te zetten. Later kwam ik erachter dat ik de ul in de section had geschreven waardoor het natuurlijk niet kan, STOM! Dus opnieuw proberen! 

<img width="552" alt="Scherm­afbeelding 2025-03-03 om 15 53 15" src="https://github.com/user-attachments/assets/7747d89e-bd87-43ea-b2f7-f83dd892e99a" />

<img width="850" alt="Scherm­afbeelding 2025-03-03 om 15 52 08" src="https://github.com/user-attachments/assets/9644a64e-7b34-4e4b-80d7-96942470e4b5" />

Ik vond het maken in Vscode met css wel minder fijn werken, dus ben ik overgestapt naar Codepen.
Deze poging ging iets beter. Het is mij gelukt om de divjes achter een div te zetten, werken met position: absolute; en positon:relative; moet ik nog leren want heb ik dit nooit gebruikt in desigsn. 

<img width="1215" alt="Scherm­afbeelding 2025-03-03 om 15 55 12" src="https://github.com/user-attachments/assets/33c5f392-9f33-4f3b-8e6a-82d370e4e459" />
</details>

<details>
<summary> 4 maart 2025</summary>
Vandaag ben ik begonnen met een nieuwe mindset & met de ervaringen van de dag ervoor. Het is mij gelukt om de eerste 2 button te stylen + responsive te maken. Maar toen ik de 2 button daarboven ging toevoegen, en later de responsiveness ging bekijken van iphone SE schrok ik! Het loopt nog steeds niet goed!!!

<img width="913" alt="Scherm­afbeelding 2025-03-04 om 14 22 00" src="https://github.com/user-attachments/assets/aa407b82-f531-42b4-b94a-78d77b6f79d4" />

<img width="535" alt="Scherm­afbeelding 2025-03-04 om 14 39 40" src="https://github.com/user-attachments/assets/885774b7-4b96-4ff2-986d-4a1f10c76f93" />

Er zat een breaking points in the responsiveness op de grootte van 450 
dus die heb ik opgelost door nog een stukje code toe te voegen. 

<img width="373" alt="Scherm­afbeelding 2025-03-04 om 14 38 41" src="https://github.com/user-attachments/assets/7ea569bd-59a3-441a-84b7-77b22115d462" />

<img width="900" alt="Scherm­afbeelding 2025-03-04 om 13 22 19" src="https://github.com/user-attachments/assets/9a1ab28c-56f8-4f39-be91-de44399502ff" />

<img width="366" alt="Scherm­afbeelding 2025-03-04 om 14 43 35" src="https://github.com/user-attachments/assets/ddd16bf9-799a-4c9b-ad55-70b3e2cd8402" />

<img width="300" alt="Scherm­afbeelding 2025-03-11 om 09 35 23" src="https://github.com/user-attachments/assets/17b9ace0-740f-4815-9a53-3e4291f99d0d" />

<img width="300" alt="Scherm­afbeelding 2025-03-11 om 09 35 33" src="https://github.com/user-attachments/assets/5972aca4-d31c-4c98-9c47-30b409ce13ff" />
</details>

---
Nadat ik samen met Sanne heb gezeten, heb ik de codepen verwerkt in de code die ik daarvoor had opgesteld. Wat heb ik toegevoegd:
* het scherm
* L-button & R-button > deze heb ik uiteindelijk wel weer weggehaald

<img width="300" alt="Scherm­afbeelding 2025-03-11 om 09 36 13" src="https://github.com/user-attachments/assets/fe069756-cf06-4612-b79f-e579d8ebe54e" />
<img width="300" alt="Scherm­afbeelding 2025-03-11 om 09 36 27" src="https://github.com/user-attachments/assets/53e9e47f-f16b-4b53-b1e2-54d181d2531d" />
<img width= "200" alt="Scherm­afbeelding 2025-03-11 om 09 36 34" src="https://github.com/user-attachments/assets/3f1c027e-6a65-4fde-b726-b79728b2be8f" />

---
## Kirby pixel art & animatie  

Op de website "Pixel Art CSS" heb ik Kirby nagemaakt in Pixel variant. Ik heb nog niet de juiste kleuren gebruikt, want hier wilde ik custom properties gebruiken. De link naar de website : https://pixelartcss.com/ 
Uiteindelijk heb ik er toch voor gekozen om mijn pixel kirby niet op de website te zetten. Ik had de kirby pixel art te groot gemaakt en het leidde te veel af van het console, namelijk de nintendo. Wel heb ik veel geleerd van het proces van het maken van de kirby

### Code Kirby
Codepen eigen gemaakte Kirby : https://codepen.io/kimvz/pen/qEBorZM

<img width="400" alt="Scherm­afbeelding 2025-03-11 om 09 42 18" src="https://github.com/user-attachments/assets/ab7975e5-fe1a-4c70-b9e5-ee9a0236d5eb" />

<img width="200" alt="Scherm­afbeelding 2025-03-11 om 09 46 52" src="https://github.com/user-attachments/assets/d16bcdf1-1ea4-4360-b1f2-919d43d49fed" />
<img width="200" alt="Scherm­afbeelding 2025-03-11 om 09 47 19" src="https://github.com/user-attachments/assets/ee5f01ff-4164-40a3-8ce7-6a13bb0be4dd" />

***

## Buttons & plaatsing 

Vanaf het begin van het project wist ik dat het stylen en de plaatsing van de buttons het moeilijkste zou vinden. Ik heb nooit gewerkt met position:absolute of relative, right, left enzv. , ook heb ik nooit button moeten stijlen als console buttons met ::before, ::after, box-shadows of met gradients. Dit was allemaal voor mij erg nieuw, maar dat houdt niet in dat ik het niet leuk vond om te doen. Wel heeft het mij veel tijd en concentratie gekost!🥲

<img width="350" alt="Scherm­afbeelding 2025-03-19 om 12 46 59" src="https://github.com/user-attachments/assets/935160fd-bb73-4a94-bd00-4fff410e8402" />

<img width="500" alt="Scherm­afbeelding 2025-03-16 om 09 42 27" src="https://github.com/user-attachments/assets/37012e21-3dda-4541-83b4-e80a74280c67" />


<details>
<summary> Opzet buttons</summary>
Ik gaf al aan hierboven dat ik het lastig vond om de buttons te stijlen. Ik ben eerst gaan werken met wat ik wist: ul's en li's. Achteraf gezien was dit de beste manier om het aan te pakken want later ben ik van de ul een container query gaan maken en was het niet te veel sleutelen aan de opzet. 

<img width="400" alt="Scherm­afbeelding 2025-03-16 om 22 15 00" src="https://github.com/user-attachments/assets/db71cea1-e897-4531-9fca-53e72ec3e093" />

Door de ul's was het overzichtelijk voor mij om te zien wat de volgorde ging zijn en ook hoe ik ze dan ging positioneren. Ik kwam vaak in de knoop dat iets al relative was waardoor ik het positioneren opeens niet meer kon, maar door gebruik te maken van ul's en de container query met daarin gebruik van grid, kon ik de buttons op de juiste plaats zetten!

<img width="200" alt="Scherm­afbeelding 2025-03-19 om 12 38 44" src="https://github.com/user-attachments/assets/a9c41c52-e9c6-4afa-ada1-e41b2e878bb3" />

</details>

<details>
<summary> Styling buttons</summary>
<br>
Het stijlen van de buttons vond ik super leuk, maar ook erg lastig. Wederom moest ik weer met elementen werken waar ik nog weinig kennis van had, dus ben ik maar wat dingen gaan uitproberen totdat het werkte. Was zeker niet makkelijk, maar alles kost tijd! Hier is in foto's te zien hoe het proces verliep. Kijk bij "onderzoeken voor project" voor meer informatie. 
<br>

<img width="126" alt="Scherm­afbeelding 2025-03-19 om 12 51 25" src="https://github.com/user-attachments/assets/c9d0bba5-5bc3-47b8-b748-7adb2d1c5fad" />

<img width="155" alt="Scherm­afbeelding 2025-03-19 om 12 51 40" src="https://github.com/user-attachments/assets/7a68eb7e-85ed-4a0f-8a75-476d74427e75" />

<img width="155" alt="Scherm­afbeelding 2025-03-19 om 12 51 55" src="https://github.com/user-attachments/assets/49232718-91df-417e-b93b-9af6d225ef18" />

<img width="149" alt="Scherm­afbeelding 2025-03-19 om 12 52 30" src="https://github.com/user-attachments/assets/c27240f3-0a3c-4aa2-b06b-1ecb2dc50ce8" />

<img width="300" alt="Scherm­afbeelding 2025-03-19 om 12 52 45" src="https://github.com/user-attachments/assets/7eb65ae2-50ae-4de1-9fd0-b534f1e9d4e0" />

<img width="450" alt="Scherm­afbeelding 2025-03-18 om 10 03 48" src="https://github.com/user-attachments/assets/c7dc6310-4048-4d7c-876b-151b12650fee" />

<img width="303" alt="Scherm­afbeelding 2025-03-19 om 12 53 26" src="https://github.com/user-attachments/assets/6d2ab13a-f230-46f4-92af-b511efaa004b" />
</details>

***

## Nesting & container queries

<details>
<summary> Onderzoek: wat is het?</summary>
Bij mijn tweede voortgangsgesprek kwam het naar boven dat ik voor mijn project wel gebruik kan maken van container queries. Destijds wist ik niet wat het was, dus ben ik het gaan opzoeken gaan onderzoeken. Kijk bij "onderzoeken voor project" voor meer informatie. 

</details>

<details>
<summary> Waar ga ik het voor gebruiken?</summary>
Ik heb de container query gebruikt voor de ul van de buttons. Ik merkte dat ik moeite had met het plaatsen van de buttons. Aangezien container queries meeschalen en dit ook nog een probleem was voor mij, leek het mij een goede oplossing om de container hier te gebruiken. Bij de bron van mdn over container queries kon ik veel informatie en heb ik het toe kunnen voegen aan mijn project. Hierdoor is de positie van mijn buttons nu op de juiste plek! Kijk bij "onderzoeken voor project" voor meer informatie. 

<img width="1355" alt="Scherm­afbeelding 2025-03-16 om 22 15 00" src="https://github.com/user-attachments/assets/5a1aa50e-87a8-4c1d-98ea-f5b593d66553" />

</details>


***

## Form & inputvelden
<img width="1200" alt="Scherm­afbeelding 2025-03-18 om 20 30 18" src="https://github.com/user-attachments/assets/9ea1c807-e4e5-4da7-ba7b-18d3b3fa8db4" />

<details>
<summary> Choose backgrounds - option </summary>
Ik heb deze optie later toegevoegd aan mijn project. In eerste instantie was er alleen de forest, maar ik wilde de gebruiker meer controle geven over het design. Ik heb 1 background op checked staan als default, maar als zij voor een andere kiezen, wordt die weergegeven. Kijk bij "onderzoeken voor project" voor meer informatie. 

<img width="299" alt="Scherm­afbeelding 2025-03-19 om 13 44 42" src="https://github.com/user-attachments/assets/c5baea58-6155-4809-a23e-97867fd6a701" />

</details>

<details>
<summary> Choose color - option </summary>
Ik heb deze optie toegevoegd nadat Sanne zei dat hij het niet roze genoeg vond. Vroeger plakte ik altijd stickers op mijn "oude" nintendo, dus ik had bedacht om een sticker optie toe te voegen. Ik heb een achtergrond gemaakt met pixelstickers erop. Als je op de radio button "stickers" klikt verandert de kleur van de nintendo in de image met stickers!

<img width="150" alt="backgroundStickers" src="https://github.com/user-attachments/assets/0e6cc505-9cf0-4a80-a33f-506b2b85401b" />

<img width="370" alt="Scherm­afbeelding 2025-03-19 om 14 01 00" src="https://github.com/user-attachments/assets/4fe4535b-8202-4eca-9255-193f01ece257" />

<img width="271" alt="Scherm­afbeelding 2025-03-19 om 14 00 11" src="https://github.com/user-attachments/assets/f00aeb7d-d250-4d3d-a893-39c4dc1a8d17" />

</details>


***

## Animaties
Een nintendo werkt alleen als er iets gebeurd als je op de buttons klikt, dus ik heb animaties gemaakt voor de buttons.
Dit is de eerste keer dat ik een animatie maak voor een button, dus het was wel een try, error, try again proces, maar het is gelukt. Ik heb verschillende voorbeelden bekeken, op MDN opgezocht wat je er allemaal bij moet zetten en ben uiteindelijk op een paar animaties uitgekomen.

<img width="321" alt="Scherm­afbeelding 2025-03-19 om 14 04 04" src="https://github.com/user-attachments/assets/9e09039c-24f3-4001-a60d-a5b33550caed" />

<details>
<summary> Wat vond ik moeilijk? </summary>
Wat ik moeilijk vond aan animaties is dat je per 0% - 100% moet bepalen wat er gebeurd. Wil je smooth animaties? Je moet alles zelf bepalen en als je nog nooit animaties hebt gemaakt, is dit wel een beetje overweldigend. Ook het linken van de juiste selectors was ook een dingetje, want op een gegeven moment ging de hele Nintendo spinnen, dus moest ik alles weer uit elkaar trekken om te kijken waar het foutje zat.

<img width="894" alt="Scherm­afbeelding 2025-03-19 om 14 05 53" src="https://github.com/user-attachments/assets/09b4f102-019d-4ba9-b33e-ca493d9cbaf7" />

</details>

***

## Extra's styling

<details>
<summary> Achtergrond image vergroten </summary>
Dit is de foto die ik heb gebruikt als achtergrond voor mijn website. De oorspronkelijke image was kleiner en korter. Samen met Stijn hebben wij in photoshop de image vergroot en de bloemen wegge-edit! 

<img width="500" alt="Scherm­afbeelding 2025-03-19 om 13 47 36" src="https://github.com/user-attachments/assets/3395e59d-89ee-46b4-93f9-7561affa4ce5" />

<img width="500" alt="Scherm­afbeelding 2025-03-19 om 13 47 44" src="https://github.com/user-attachments/assets/fecab6d6-6cb7-4192-9436-7c5fad632a46" />

</details>

<details>
<summary> Titel extra stijlen </summary>
Voor de fonts had ik pixelsans gebruikt aangezien de style van mijn website op pixel art gebaseerd is. Om de titel interessanter te maken, heb ik h1 een animatie gegeven zodat het meer opvalt en in roze natuurlijk!

<img width="591" alt="Scherm­afbeelding 2025-03-19 om 13 55 13" src="https://github.com/user-attachments/assets/089b03a8-1b71-4e12-838a-685b4550b2df" />

<img width="300" alt="Scherm­afbeelding 2025-03-19 om 13 55 30" src="https://github.com/user-attachments/assets/0a0729c1-8f03-44c2-9b15-b28cbcd4ca7e" />

<img width="988" alt="Scherm­afbeelding 2025-03-18 om 20 40 12" src="https://github.com/user-attachments/assets/e0685e4c-02ba-43ab-8212-8482ba6f798e" />
</details>

<details>
<summary> Radio buttons customizen </summary>
Ik vond de ratio buttons niet passen bij de stijl die ik nu aanhield dus heb ik de appearance :none; gezet en ben ik de radio buttons opnieuw gaan stijlen. Elke input heeft zijn eigen value. De value is gekoppeld background-color : var(custom property)
<br>

<img width="196" alt="Scherm­afbeelding 2025-03-19 om 13 58 52" src="https://github.com/user-attachments/assets/1a8b6c0e-df06-45b5-8d1a-348c1e8c8f9d" />

<img width="238" alt="Scherm­afbeelding 2025-03-19 om 13 56 51" src="https://github.com/user-attachments/assets/32955ca6-0e9f-48ac-9174-f5319da45569" />

<img width="353" alt="Scherm­afbeelding 2025-03-19 om 13 57 19" src="https://github.com/user-attachments/assets/09c78060-1e0e-48b7-9206-39987bbd0d9d" />

</details>

***

## Final touches  

<details>
<summary> probleem met images </summary>
Na alle aanpassingen ben ik de website url op Github gaan controleren. Ik schrok toen ik zag dat alle images niet te zien waren! Ik wist wel meteen waardoor het kwam, want ik had een in de url een / voor het mapje gezet. Heel stom, want in Github herkend de image dan niet meer als de nesting anders is dan vscode. Ik heb dit aangepast en toen deden images het meteen. Ook fijn dat ik de images als custom properties had geschreven want dan hoefde ik niet alle code langs om te checken, scheelt weer tijd en werk :)

<img width="1200" alt="Scherm­afbeelding 2025-03-19 om 10 48 44" src="https://github.com/user-attachments/assets/d51e76c4-1e70-40cf-adf2-b788f4029907" />

</details>
 
