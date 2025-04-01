Deze wiki is gemaakt met liefde door Joaquin Smits :).

Hier ga ik verschillende opdrachten documenteren wat ik heb geleerd tijdens de lessen.

1. HOOFDSTUK 3 DOCKER
Ik kan het beste beginnen met het uitleggen wat Docker nu precies is.
-Docker is een software die gemaakt is voor systeembeheerders en ontwikkelaars. Hier kunnen developers eenvoudig applicaties bouwen, verpakken, verzenden en uitvoeren als lichtgewicht, draagbare, onafhankelijke containers, die vrijwel overal kunnen worden uitgevoerd. Voor dat Docker er was gebruikten bedrijven vaak virtuele machines om applicaties in een afgesloten omgevingen te draaien, maar omdat deze VM's vaak ook een heel besturingssysteem hadden waren ze vaak traag wat niet heel fijn is. Docker gebruikt het host-besturingssysteem en draait alleen de applicatie in een container, wat lichter en sneller is. Waarom traag als het ook snel kan (zolang het wel goed is). Netflix, Uber en Spotify gebruiken Docker om hun gebruikers te bedienen met containers en databanken.

![1_2QYim4bJ9LyO1pziQNJXMA](https://github.com/user-attachments/assets/98ccd40a-8227-440a-b480-39de7b7d189a)

De vraag is nu hoe installeer je Docker desktop nou dat kan volgens deze link:[Docker Desktop](https://www.docker.com/101-tutorial/)
Dan zou je normaal gezien dit scherm moeten zien: 
![image](https://github.com/user-attachments/assets/99d4ba18-3e63-47d7-bc9d-3c24916620d8)

Als eerste druk je op de installeer Docker Desktop knop, en niet de beta versie.
![image](https://github.com/user-attachments/assets/d282d5a3-b06a-4ab3-a2c2-5626cd117038)

Oke Prima! Dan zou je nu normaal gezien een plaats kunnen kiezen waar je de docker installer exe wilt plaatsen en zo niet dan zou de exe file waarschijnlijk bij downloads staan. Wanneer dit helemaal is geinstalleerd dubbbel klik je op de exe file en dan zou er een scherm moeten opkomen dit kan of te wel updating zijn of unpacking the files: 
![image](https://github.com/user-attachments/assets/b7e8840b-38e0-4305-840e-3ae4b04473d5)
Dit kan even duuren maar dat is normaal.
Wanneer je dit krijgt mag je gewoon op close drukken.: 
![image](https://github.com/user-attachments/assets/2191cc40-b91f-4235-9e0a-2b1c337539f0)
Vervolgens mag je Docker Dekstop runnen en dan zal je op de beginpagina terecht komen. Je zal zoeist als dit bijvoorbeeld zien: 
<img width="947" alt="image" src="https://github.com/user-attachments/assets/914cee19-9571-49d4-bd3b-e39279e6c08b" />
Nu zal je op sign in moeten drukken om in te loggen!
Nu dat dit allemaal gedaan is wordt het tijd voor de eerste basiccommando's. Dit doen we in de cmd promp van je computer zelf dit doen we niet in de terminal van Docker Desktop zelf.
-Detach mode:
Je zal eerst deze commando uit moeten voeren "docker run -dp 80:80 docker/getting-started"










