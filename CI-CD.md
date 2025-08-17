Wat is CI/CD en waar staat het voor.:
CI/CD staat voor Continuous Integration en Continuous Delivery/Deployment. Het is een aanpak binnen softwareontwikkeling waarbij je zoveel mogelijk stappen in het proces zoals code samenvoegen, testen automatisch laat verlopen.

Wat is nu precies CI?
Bij Continuous Integration (CI) voeg je als ontwikkelaar je code regelmatig samen met de code van anderen, meestal via een centrale repository zoals GitHub. Elke keer als iemand iets toevoegt, wordt er automatisch een proces gestart dat de code bouwt en test.
Zo’n proces checkt bijvoorbeeld of je geen fouten hebt gemaakt, of alles nog goed samenwerkt, en of bestaande functies niet stuk zijn gegaan. Doordat dit continu gebeurt, merk je snel als er iets mis is, en wordt het makkelijker om problemen op te lossen voordat ze groter worden.

En wat is dan Precies CD?
Na het automatisch testen van je code in het CI-proces volgt het CD-proces. CD oftewel Continuous Delivery/Deployment zorgt ervoor dat de code die door de tests komt, direct klaarstaat om live te gaan.Bij CD wordt je applicatie automatisch klaargezet voor release, bijvoorbeeld op een test of stagingomgeving. Je hebt dan nog zelf controle over wanneer het echt naar productie gaat. Ook is CD handig omdat zodra de code door de tests komt, wordt die zonder tussenkomst automatisch omgezet naar de live-omgeving. Dit betekent dat je sneller en vaker kunt releasen, zonder steeds handmatig dingen te doen.

Oke, maar wat zijn dan nu de voordelen hiervan?
CI/CD brengt veel voordelen met zich mee. Doordat code automatisch wordt getest en klaargemaakt voor release, kunnen fouten veel sneller worden opgespoord en opgelost. Dit zorgt ervoor dat de kwaliteit van de software hoger blijft, zelfs als meerdere mensen tegelijk aan een project werken.Ook is zeker snelheid belangrijk: je kunt nieuwe functies, verbeteringen veel sneller beschikbaar maken voor gebruikers, omdat het hele proces van code toevoegen tot het daadwerkelijk live zetten eigenlijk automatisch verloopt.

Voor dat ik kan kan uitleggen hoe we de pipeline moeten maken ga ik eerst zeggen hoe je een basis image maakt voor een applicatie:
ik gebruik hiervoor de link https://docs.docker.com/get-started/workshop/02_our_app/ wat je nu moet doen is de app git clonen. 

![afbeelding](https://github.com/user-attachments/assets/6dc65c86-80de-42c4-a398-9120830af2d0)

Eerst zorg je ervoor dat je in een nieuwe window zit en dan voer je deze command gewoon uit bij vsCode zoals dit:

![afbeelding](https://github.com/user-attachments/assets/e311b50f-fa6b-4885-90f3-2462eec32c37)

je drukt op Clone git repository en je paste de link

![afbeelding](https://github.com/user-attachments/assets/bf0dd2ce-2205-4dd1-a645-00b7f441c722)

je makt vervolgens een nieuwe folder aan of je gebruikt een bestaande folder zoals dit:

![afbeelding](https://github.com/user-attachments/assets/73cd4ee3-11e5-4847-a11f-9b0903f336c8)

je ziet nu ook dat je alles gecloned hebt 

![afbeelding](https://github.com/user-attachments/assets/6ebd1beb-ef89-4048-b7fb-93d61cba4be0)

Hoe koppelen we nu dan onze code aan een github repository?
in je terminalvan je vs code type je dit als eerste
<img width="984" height="97" alt="afbeelding" src="https://github.com/user-attachments/assets/c098c7db-b840-4a40-9cc5-4ac98ff260c9" />
 dan type je dit
<img width="799" height="62" alt="afbeelding" src="https://github.com/user-attachments/assets/77ee9069-b4e0-447a-9c05-7c4c969a3641" />
hiermee voeg je alle bestanden toe

Verolgens commiten we het: 
<img width="775" height="129" alt="afbeelding" src="https://github.com/user-attachments/assets/9041a306-30b9-462c-a908-05cd58535685" />
 Nu zetten we alles op de main branch 
<img width="790" height="80" alt="afbeelding" src="https://github.com/user-attachments/assets/cc07b673-d84d-4737-9826-c2720eea1656" />
Nu voegen we de origin toe
<img width="836" height="28" alt="afbeelding" src="https://github.com/user-attachments/assets/eced3f01-b351-4382-bb9b-b10eea4ab58e" />

en nu pushen we de code naar github
<img width="846" height="253" alt="afbeelding" src="https://github.com/user-attachments/assets/adc6f24b-646c-4b75-9274-6d3e82563154" />

je ziet nu ook dat de eerste commit is toegevoegd 
<img width="1908" height="825" alt="afbeelding" src="https://github.com/user-attachments/assets/3d25129b-aa95-4340-94d0-88648a3d8917" />



Het enige wat nu nog gedaan moet worden is de pipeline opzetten.

Nu we alle basis klaar hebben, is het tijd om een volgende stap te zetten. We willen namelijk dat er automatisch een Docker image wordt aangemaakt in onze GitHub repository, telkens wanneer we een wijziging doorvoeren en pushen. Hiervoor gaan we gebruikmaken van GitHub Actions.
We maken een .github folder aan en daarin een workflows folder.
het moet er zo uitzien
<img width="257" height="74" alt="afbeelding" src="https://github.com/user-attachments/assets/06c25d8f-46c2-4207-9ddf-5c23e70607e8" />

Weet ook zeker dat je deze extension download 
<img width="1905" height="655" alt="afbeelding" src="https://github.com/user-attachments/assets/913b1d93-b227-41ad-8129-bb45029ce89c" />

Dit is de inhoud wat ik heb toegevoegd
<img width="722" height="766" alt="afbeelding" src="https://github.com/user-attachments/assets/f229c17f-cf21-4eb3-ba5b-9e05d8412495" />
IK zal nu ook de code stuk voor stuk uitleggen
name: Build and Push Docker Image
Dit is de naam van de workflow, verschijnt in GitHub Actions tab.

on:
  push:
    branches: [ "main" ]
'on' bepaalt wanneer de workflow start.
Hier: bij elke push naar de branch 'main'.

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}
'env' = omgevingsvariabelen die later in de code gebruikt worden.
REGISTRY = container registry (GitHub Container Registry = ghcr.io).
IMAGE_NAME = repo naam (bv. gebruiker/project), automatisch ingevuld.

permissions:
  contents: read
  packages: write
  id-token: write
'permissions' geeft rechten aan de workflow.
contents: read → mag code uit de repo lezen.
packages: write → mag Docker images pushen naar registry.
id-token: write → nodig voor authenticatie bij GitHub.

jobs:
  build-and-push:
    runs-on: ubuntu-latest
'jobs' = taken die de workflow uitvoert.
build-and-push = job naam.
runs-on: ubuntu-latest → de job draait op een Ubuntu machine.

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
Stap 1: code uit de repository binnenhalen.
Zonder dit kan Docker niks bouwen, want de code moet lokaal aanwezig zijn.

      - name: Log in to registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
Stap 2: inloggen bij de container registry.
registry = ghcr.io
username = de gebruiker die de workflow uitvoert.
password = GitHub token (automatisch gegenereerd geheim).

      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
Stap 3: metadata maken (tags, labels).
id: meta → hiermee kan je outputs later terugvinden.
images = volledige naam van het Docker image: ghcr.io/user/repo.

      - name: Build and Push Docker image
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
Stap 4: Docker image bouwen en pushen.
context: . → map waar de Dockerfile staat (huidige map).
push: true → image wordt niet alleen gebouwd, maar ook naar registry gestuurd.
tags → labels voor image-versies (bv. latest of commit hash).
labels → extra metadata over de build.

We kunnen dit vervolgens ook commiten
<img width="427" height="67" alt="afbeelding" src="https://github.com/user-attachments/assets/802d2a8d-bb06-4895-a047-eccc5a19019c" />

Nu kan je ook op github de commmit zien. 
<img width="1324" height="76" alt="afbeelding" src="https://github.com/user-attachments/assets/69207abc-0b6a-4d7a-a7d6-9e0fa5ffd445" />

