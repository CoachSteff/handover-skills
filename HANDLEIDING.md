# Handleiding — Sessiecontinuïteit bij Vibe Coding

Een praktische gids bij de skills `/handover` en `/resume`. Bedoeld voor wie met een AI-agent (Claude Code, Craft Agents) langere tijd aan code werkt en wil voorkomen dat de assistent vastloopt, gaat raden of zichzelf tegenspreekt.

## Het probleem

Een AI-codeerassistent werkt binnen een contextvenster: alles wat jullie samen besproken en gebouwd hebben, blijft als één lange transcriptie meelopen. Dat venster is eindig, en lange sessies lopen op twee manieren vast.

Ten eerste raakt het venster vol. Naarmate het gesprek groeit, wordt de oudste context weggeduwd of samengevat, en verschuift de aandacht van het model. Details die in het begin glashelder waren, vervagen.

Ten tweede, en dat is sluipender, gaat het model zijn eigen samenvatting méér vertrouwen dan de echte bestanden. Het bouwt een mentaal model op van "hoe de code eruitziet", en dat model wijkt langzaam af van de werkelijkheid op schijf. Het gevolg is hallucinatie: de assistent beweert met overtuiging dat iets werkt, verwijst naar een functie die niet meer bestaat, of heropent een beslissing die jullie allang genomen hadden. Hoe langer de sessie, hoe groter het risico.

De kern van de oplossing is een mentaliteitswissel. Behandel een sessiegrens als **overdracht van toestand, niet als samenvatting van een gesprek**. De waarheid hoort niet in de transcriptie te zitten, maar in expliciete artefacten: de code zelf, tests, en een gestructureerd statusbestand. Een verse sessie reconstrueert de toestand dan uit die bestanden, in plaats van te leunen op een vermoeide, ruisende transcriptie.

## De drie strategieën

Er zijn drie manieren om met een vollopend of afdrijvend contextvenster om te gaan. Ze sluiten elkaar niet uit; samen vormen ze een gelaagde aanpak.

**Compacting (samenvatten binnen dezelfde sessie).** De agent vat de oudere context samen en houdt het actieve venster gefocust. Dit is ingebouwd en gebeurt vaak automatisch. Compacting is gemaakt voor *continuïteit binnen één afgebakende werkdraad*: je zit nog in dezelfde feature, met dezelfde aannames, en je wil gewoon door zonder onderbreking. Het is de lichtste ingreep, maar het lost het afdrijfprobleem niet op — een samenvatting van een samenvatting wordt na verloop van tijd zelf onbetrouwbaar.

**Een nieuwe, schone sessie starten met een gestructureerde overdracht.** Hier sluit je de huidige sessie bewust af met een handover-document, en open je een verse sessie die zich opnieuw grondt op de bestanden. Dit is de krachtigste remedie tegen afdrijving en hallucinatie, want het verse venster draagt geen stoffige aannames mee. Het dwingt de volgende sessie om de huidige werkelijkheid te lezen in plaats van een oude samenvatting te geloven. Dit is precies wat `/handover` en `/resume` automatiseren.

**Persistent projectgeheugen.** Stabiele, blijvende regels — de stack, de conventies, wat "klaar" betekent — horen niet in een sessie thuis maar in een vast bestand zoals `CLAUDE.md` of een project-README. Dat is evergreen kennis die elke sessie automatisch meekrijgt, los van welke sessie dan ook. Dit vervangt de andere twee niet; het is de onderlaag waarop ze rusten.

De praktische vuistregel: **compact voor continuïteit binnen één draad; draag over bij faseovergangen en na grote beslismomenten.** En leg blijvende regels vast in projectgeheugen, niet in een sessie.

## Wanneer welke strategie

Blijf je in dezelfde afgebakende werkdraad en wil je met minimale onderbreking door, terwijl het venster gewoon voller wordt? Dan volstaat compacting. Je hoeft niets te doen; laat de agent samenvatten en werk verder.

Steek je een grens over? Dán is het tijd voor een overdracht. Zo'n grens herken je aan een paar duidelijke signalen. Je hebt een mijlpaal afgewerkt en een laag is stabiel. Je schakelt van fase — van plannen naar bouwen, of van bouwen naar afwerken. Je wisselt van feature-gebied. Of je merkt afdrijving: de assistent begint dingen te beweren die niet kloppen, verwijst naar code die niet meer bestaat, of wil een gesloten beslissing heropenen. Op dat moment is doorgaan in dezelfde sessie het slechtste wat je kan doen. Schrijf een handover, open een verse sessie, en hervat.

Belangrijk nuanceverschil: een overdracht maak je op een natuurlijke grens, niet midden in een gedachte en ook niet pas wanneer het venster bijna vol is. Wachten tot het laatste moment betekent dat je de overdracht laat schrijven door precies de vermoeide, afgedreven sessie die je wilde ontvluchten.

## Hoe de skills dit afdwingen

De twee skills vormen samen een lus die alleen werkt over een sessiegrens heen.

`/handover` roep je aan op een grens. De skill stelt eerst de échte toestand vast — niet uit het geheugen, maar door `git status` te draaien, tests of de app daadwerkelijk uit te voeren, en de kernbestanden opnieuw te lezen. Alles wat niet geverifieerd is, belandt expliciet in een aparte sectie `unknowns_and_do_not_assume`, en níet bij de geverifieerde stand van zaken. Vervolgens schrijft de skill drie artefacten in je projectmap: een doorlopend `PROGRESS.md`-logboek, een zelfstandig leesbaar `HANDOVER.md` met XML-secties, en een zichtbare gearchiveerde kopie in de map `handover/`. De skill sluit af met de instructie om een nieuwe sessie te openen — want het verse venster ís de hele bedoeling.

`/resume` roep je aan in die nieuwe, schone sessie. De skill leest het handover-document, maar vertrouwt het niet blind. Ze verifieert elke bewering tegen de levende bestanden en tegen git, lost de open `unknowns` op door ze na te kijken, en signaleert expliciet elke afwijking ("drift") tussen wat het document beweert en wat de code werkelijk doet. Pas daarna herformuleert ze het plan, en pas daarna mag er bewerkt worden. Twee ontwerpkeuzes maken dit waterdicht: een vaste waarheidsrangorde waarin *werkende code het wint van het document*, en het feit dat `/resume` geen schrijfrechten vooraf krijgt — eerst grondig kijken, dan pas handelen.

## Beslisschema

```mermaid
graph TD
    A[Sessie loopt vol of drijft af] --> B{Zit je nog in<br/>dezelfde werkdraad?}
    B -->|Ja, gewoon doorwerken| C[Compacting<br/>laat de agent samenvatten]
    C --> A
    B -->|Nee, je steekt een grens over| D{Welk soort grens?}
    D -->|Mijlpaal af / fase wissel /<br/>nieuw feature-gebied / drift| E[/handover<br/>schrijf de artefacten/]
    E --> F[Open een NIEUWE schone sessie]
    F --> G[/resume<br/>lees, verifieer, herstel drift/]
    G --> H[Plan herformuleren,<br/>dan pas bewerken]
    H --> A
    A -.stabiele regels.-> I[Persistent projectgeheugen<br/>CLAUDE.md / README]
    I -.elke sessie automatisch.-> A
```

De korte versie: blijf je binnen één draad, dan compact je. Steek je een grens over, dan draag je over naar een verse sessie. En de blijvende projectregels staan los van dit alles in een vast geheugenbestand.

## Snelle naslag

| Situatie | Strategie |
|---|---|
| Zelfde feature, venster wordt voller | Compacting |
| Mijlpaal af, laag stabiel | `/handover` → nieuwe sessie → `/resume` |
| Van plannen naar bouwen, of bouwen naar afwerken | `/handover` → nieuwe sessie → `/resume` |
| Wissel van feature-gebied | `/handover` → nieuwe sessie → `/resume` |
| Assistent begint te hallucineren of dwaalt af | `/handover` → nieuwe sessie → `/resume` |
| Stabiele regels: stack, conventies, "klaar"-definitie | Persistent geheugen (`CLAUDE.md` / README) |

## Wat je niet moet doen

Draai `/resume` niet in dezelfde sessie meteen na een handover — die context is al vervuild, en dan mis je net het voordeel. Schrijf geen handover voor een triviale tussentijdse opslag; daarvoor werk je gewoon door. En laat de assistent nooit een bewering uit het handover-document als feit overnemen wanneer de code iets anders zegt: werkende code wint altijd.
