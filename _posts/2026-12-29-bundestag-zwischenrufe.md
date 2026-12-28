---
layout: post
title: Zwischenrufe im Bundestag
date: 2026-12-29
---

<style>
  .bundestag-embed {
    margin: 1.25rem 0 2rem;
  }

  .bundestag-embed iframe {
    display: block;
    width: 100%;
    min-height: 630px;
    border: 0;
    transition: height 180ms ease;
  }

  .bundestag-chart {
    box-sizing: content-box;
    overflow: hidden;
    border: 1px solid #e4e4e7;
    border-radius: 4px;
    background: #fff;
  }

  .bundestag-embed--controls-open iframe {
    min-height: 900px;
  }

  .bundestag-embed--current iframe {
    min-height: 420px;
  }

  .bundestag-embed--collapsed .bundestag-embed-preview {
    max-height: 135px;
    overflow: hidden;
    -webkit-mask-image: linear-gradient(#000 45%, transparent);
    mask-image: linear-gradient(#000 45%, transparent);
  }

  .bundestag-embed-toggle {
    display: block;
    margin: 0.5rem auto 0;
    padding: 0.3rem 0.9rem;
    border: 1px solid #d5d9df;
    border-radius: 999px;
    background: transparent;
    color: inherit;
    font-size: 0.85rem;
    cursor: pointer;
  }

  .bundestag-embed-pair {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }

  .bundestag-embed-pair .bundestag-embed iframe {
    min-height: 380px;
  }

  .bundestag-embed-pair figcaption {
    text-align: center;
  }

  @media (max-width: 768px) {
    .bundestag-embed-pair {
      grid-template-columns: 1fr;
      gap: 0;
    }
  }

  @media (max-width: 576px) {
    .bundestag-embed iframe {
      min-height: 700px;
    }

    .bundestag-embed--controls-open iframe {
      min-height: 940px;
    }

    .bundestag-embed--current iframe {
      min-height: 450px;
    }
  }
</style>


Dass man den Plenarprotokollen des Deutschen Bundestags entnehmen kann, wann die Ampelkoalition zerbrochen ist, dürfte die wenigsten überraschen.
Dass das allerdings auch dann noch gut funktioniert, wenn man sämtliche Redebeiträge entfernt und nur die Zwischenrufe der FDP übrig lässt, ist doch noch etwas überraschender.
Dabei muss man sich noch nicht einmal ansehen, was die FDP dazwischengerufen hat. Es reicht schon zu wissen, _wem_.

Als ich 2024 im Rahmen eines Uniprojekts mit dieser Auswertung angefangen habe, hat mich allerdings zunächst weniger interessiert, wem die Abgeordneten dazwischenrufen, als vielmehr, wie häufig sie das tun.
Ich wollte der Frage nachgehen, ob sich die unter anderem von der [damaligen Bundestagspräsidentin Bärbel Bas beklagte Verrohung der Debattenkultur](https://www.tagesschau.de/inland/baerbel-bas-debattenkultur-100.html) im Bundestag auch anhand der Häufigkeit messen lässt, mit der sich die Abgeordneten gegenseitig ins Wort fallen.

Glücklicherweise wird jedes Wort im Bundestag akribisch festgehalten, und das nicht nur, wenn es am Rednerpult gesprochen wird.
So lassen sich auch Zwischenrufe - also Unterbrechungen aus dem Plenum - aus den Plenarprotokollen extrahieren.
In meinen Analysen sind so mittlerweile über 700.000 Zwischenrufe aus mehr als 35 Jahren Bundestagsgeschichte zusammengekommen.

## Zwischenrufe im Zeitverlauf

Die erste und vermutlich naheliegendste Frage, die sich mit diesen Daten beantworten lässt, ist, ob im Bundestag heute eigentlich häufiger dazwischengerufen wird als noch vor 20 oder 30 Jahren.

<div class="bundestag-embed">
  <iframe
    data-plot="total"
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=timeline&amp;plot=interruptions-total&amp;start_year=1991&amp;end_year=2026&amp;controls=hidden&amp;__theme=light"
    title="Gesamtzahl der Zwischenrufe pro Jahr"
    allow="clipboard-write"
  ></iframe>
</div>

Zumindest für die letzten Jahre scheint sich diese Vermutung recht eindeutig zu bestätigen. Besonders auffällig ist dabei der Anstieg der Zwischenrufe seit Beginn der Ampelkoalition Ende 2021.


Nun könnte es allerdings auch sein, dass im Bundestag mittlerweile einfach mehr geredet wird. Eine Verdopplung der gesamten Redezeit würde bei gleichbleibendem Zwischenrufverhalten der Abgeordneten schließlich auch eine Verdopplung der Zwischenrufe erwarten lassen.

Um diesen Effekt zumindest näherungsweise herauszurechnen, ist im nächsten Plot die Anzahl der Zwischenrufe ins Verhältnis zur Anzahl der im jeweiligen Jahr gesprochenen Sätze gesetzt.

<div class="bundestag-embed">
  <iframe
    data-plot="total-per-sentences"
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=timeline&amp;plot=interruptions-total&amp;start_year=1991&amp;end_year=2026&amp;normalize=1&amp;controls=hidden&amp;__theme=light"
    title="Zwischenrufe pro 1.000 gesprochene Sätze und Jahr"
    allow="clipboard-write"
  ></iframe>
</div>

Aus diesem Plot lässt sich erkennen, dass es im Bundestag offenbar auch Anfang der 2000er-Jahre schon lebhaft zuging.
Mit circa 107 Zwischenrufen pro 1.000 gesprochenen Sätzen im Jahr 2002 kam man dem heutigen Niveau schon recht nahe.

Der Anstieg in den letzten Jahren bleibt allerdings auch nach dieser Normalisierung bestehen.
Während 2021 noch etwa 69 Zwischenrufe auf 1.000 gesprochene Sätze kamen, waren es 2024 mit rund 130 beinahe doppelt so viele.

## Wer ruft dazwischen?

Ich vermute, dass der ein oder andere Leser an dieser Stelle bereits eine recht konkrete Vorstellung davon hat, welcher Fraktion wir diese Entwicklung zu verdanken haben.


<div class="bundestag-embed">
  <iframe
    data-plot="parties"
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=timeline&amp;plot=interruptions-by-party&amp;start_year=1991&amp;end_year=2026&amp;controls=hidden&amp;__theme=light"
    title="Zwischenrufe nach Partei und Jahr"
    allow="clipboard-write"
  ></iframe>
</div>

Zumindest für die Jahre 2022 bis 2024 war es allerdings die Unionsfraktion, die die Redebeiträge anderer Fraktionen am meisten störte.

Wie eingangs bereits erwähnt, hat die Begeisterung der Union für diese Form der parlamentarischen Beteiligung mit dem Regierungswechsel 2025 allerdings erheblich nachgelassen.
Bei den Grünen lässt sich ungefähr zur selben Zeit die gegenteilige Entwicklung beobachten.

## Macht Regieren leise?

Es ist also naheliegend, dass Parteien in der Opposition eher etwas lauter sind als die Regierungsparteien. 
Geht man in der obigen Grafik ein paar Regierungswechsel zurück, so lässt sich dieses Phänomen durchaus öfter erkennen.
So steigt beispielsweise der Anteil der Union an den Zwischenrufen mit dem Regierungsantritt von Rot-Grün 1998 deutlich an und geht mit ihrer Rückkehr in die Bundesregierung 2005 wieder zurück.
Ähnliches lässt sich für die SPD während ihrer Zeit in der Opposition zwischen 2009 und 2013 beobachten.

Da sich mit Bundestagswahlen allerdings auch die Größen der einzelnen Fraktionen ändern, lohnt sich hier noch ein Blick auf die Anzahl der Zwischenrufe pro Abgeordnetem.

<div class="bundestag-embed">
  <iframe
    data-plot="parties-per-seat"
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=timeline&amp;plot=interruptions-by-party&amp;start_year=1991&amp;end_year=2026&amp;normalize=1&amp;controls=hidden&amp;__theme=light"
    title="Zwischenrufe pro Sitz nach Partei und Jahr"
    allow="clipboard-write"
  ></iframe>
</div>

Auch nach Berücksichtigung der Fraktionsgrößen lässt sich dieser Zusammenhang noch recht gut erkennen.

Wie viel die Fraktionsgröße bei einem solchen Vergleich ausmacht, zeigt sich besonders schön am Beispiel der aktuellen Legislaturperiode.

<div class="bundestag-embed">
  <iframe
    data-plot="period-parties"
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=relationships&amp;plot=interruptions-by-party&amp;period=21&amp;controls=hidden&amp;__theme=light"
    title="Zwischenrufe nach Partei in der 21. Wahlperiode"
    allow="clipboard-write"
  ></iframe>
</div>



Mit über 27.000 Zwischenrufen in der aktuellen Wahlperiode ist die AfD bislang für rund 42 Prozent aller Zwischenrufe verantwortlich und ruft damit beinahe doppelt so häufig dazwischen wie die zweitplatzierten Grünen. (Dezember 2026)

Allerdings hat die AfD auch beinahe doppelt so viele Abgeordnete wie die Grünen.

<div class="bundestag-embed">
  <iframe
    data-plot="period-parties-per-seat"
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=relationships&amp;plot=interruptions-by-party&amp;period=21&amp;normalize_seats=1&amp;controls=hidden&amp;__theme=light"
    title="Zwischenrufe pro Sitz nach Partei in der 21. Wahlperiode"
    allow="clipboard-write"
  ></iframe>
</div>

Pro Abgeordnetem liegen die Grünen und die AfD nun recht nah beieinander. Deutlich größer fällt hingegen der Abstand zwischen den drei Oppositionsfraktionen und den beiden Regierungsfraktionen aus.


## Wer ruft eigentlich wem dazwischen?

Bisher waren alle Analysen darauf beschränkt, wer wie häufig dazwischenruft. Dabei kann man aus den Protokollen allerdings auch herauslesen, wer aktuell am Rednerpult steht und damit unterbrochen wird.


Um dieser Frage nachzugehen, folgt hier die in meinen Augen interessanteste Grafik dieser Auswertung. Die Zeilen geben an, aus welcher Fraktion ein Zwischenruf stammt, die Spalten, welcher Fraktion der unterbrochene Redner angehört.

<div class="bundestag-embed bundestag-embed--controls-open">
  <iframe
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=relationships&amp;plot=heatmap&amp;period=21&amp;show_values=1&amp;controls=open&amp;options=period%2Cseats%2Csentences&amp;toggle=0&amp;__theme=light"
    title="Wer ruft wem dazwischen? Interaktive Heatmap nach Wahlperiode"
    allow="clipboard-write"
  ></iframe>
</div>

Auffällig ist hier unter anderem, wie selten sich die beiden Regierungsfraktionen gegenseitig unterbrechen. Besonders anschaulich wird das Ganze, wenn man unterhalb der Grafik einmal von der aktuellen (_2025-2029 (20. Bundestag)_) zur vergangenen Legislaturperiode wechselt (_2021-2025 (20. Bundestag)_). Hier lässt sich die damalige Ampelkoalition recht gut an dem hellen 3×3-Quadrat aus SPD, Grünen und FDP erkennen.


Während beispielsweise die Union in der vergangenen Legislaturperiode der SPD noch häufiger dazwischengerufen hat als jeder anderen Fraktion, ist die SPD mittlerweile diejenige Fraktion, der die Union am seltensten dazwischenruft.


## Das Ende der Ampel

Was man der vorigen Grafik allerdings nicht ansieht, ist, dass die FDP die letzten Monate der 20. Legislaturperiode bereits in der Opposition verbracht hat.


Für unsere Auswertung ist das allerdings ein Glückstreffer.
Während ein Regierungswechsel üblicherweise mit einer Veränderung der personellen Zusammensetzung und Größe der einzelnen Fraktionen einhergeht, können wir hier beobachten, wie sich das Zwischenrufverhalten einer Fraktion verändert, die von der Regierung in die Opposition wechselt, ohne dass zwischenzeitlich eine Bundestagswahl stattgefunden hat.

<div class="bundestag-embed">
  <iframe
    data-plot="fdp-relations"
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=relationships&amp;plot=relations-over-time&amp;direction=from&amp;focus=FDP&amp;parties=CDU%2FCSU%2CSPD%2CGR%C3%9CNE&amp;aggregation=week&amp;chart=area&amp;metric=share&amp;start=2024-09-01&amp;end=2024-12-31&amp;events=1&amp;controls=hidden&amp;__theme=light"
    title="Wem ruft die FDP dazwischen? September bis Dezember 2024"
    allow="clipboard-write"
  ></iframe>
</div>

Hier kann man erkennen, wie schnell sich die FDP mit ihrer neuen parlamentarischen Rolle arrangiert hat.
Wenn die FDP in den vier betrachteten Sitzungswochen vor dem Ampelbruch dazwischengerufen hat, stand insgesamt in mehr als der Hälfte der Fälle jemand von der Union am Rednerpult. An den ersten beiden Sitzungstagen nach dem Ampelbruch hat die FDP insgesamt allerdings 30 ihrer 44 Zwischenrufe bei der SPD und Grünen abgelassen, und nur einen einzigen Zwischenruf bei einem Redebeitrag der Union getätigt.

Interessanterweise lässt sich diese Entwicklung auch in die andere Richtung beobachten.

<div class="bundestag-embed-pair">
  <figure class="bundestag-embed">
    <figcaption>01.09.2024–05.11.2024</figcaption>
    <iframe
      data-plot="heatmap-before"
      data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=relationships&amp;plot=heatmap&amp;start=2024-09-01&amp;end=2024-11-05&amp;parties=CDU%2FCSU%2CSPD%2CGR%C3%9CNE%2CFDP%2CAfD&amp;normalize_sentences=1&amp;show_values=1&amp;color_max=90&amp;controls=hidden&amp;__theme=light"
      title="Wer unterbricht wen? 01.09.2024–05.11.2024"
      allow="clipboard-write"
    ></iframe>
  </figure>
  <figure class="bundestag-embed">
    <figcaption>07.11.2024–31.12.2024</figcaption>
    <iframe
      data-plot="heatmap-after"
      data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=relationships&amp;plot=heatmap&amp;start=2024-11-07&amp;end=2024-12-31&amp;parties=CDU%2FCSU%2CSPD%2CGR%C3%9CNE%2CFDP%2CAfD&amp;normalize_sentences=1&amp;show_values=1&amp;color_max=90&amp;controls=hidden&amp;__theme=light"
      title="Wer unterbricht wen? 07.11.2024–31.12.2024"
      allow="clipboard-write"
    ></iframe>
  </figure>
</div>

Auch SPD und Grüne halten sich bei Redebeiträgen ihrer ehemaligen Koalitionspartner nun deutlich weniger zurück, während die Union der FDP gegenüber auf einmal wesentlich wohlgesinnter geworden ist.


Wie sich das im Einzelnen anhört, lässt sich beispielsweise im Plenarprotokoll der Sitzung vom 19. Dezember 2024 nachlesen. Während Frauke Heiligenstadt (SPD) einige Errungenschaften der vergangenen drei Regierungsjahre aufzählt und dabei unter anderem auf den Ausgleich der kalten Progression zu sprechen kommt, ergänzt der ehemalige Koalitionspartner:

> Christian Dürr (FDP): Weil wir euch gezwungen haben! Natürlich! Im November noch! Weil wir euch dauernd gezwungen haben!

[Plenarprotokoll 20/207, S. 82](https://dserver.bundestag.de/btp/20/20207.pdf#page=82)


## Wer ruft eigentlich in dieser Bundestagsperiode am häufigsten dazwischen?

Jetzt haben wir uns angesehen, wie häufig der durchschnittliche Abgeordnete einer Fraktion dazwischenruft, haben aber noch nicht untersucht, wie repräsentativ dieser Durchschnitt für die einzelnen Abgeordneten der jeweiligen Fraktion ist.
Glücklicherweise werden Zwischenrufe in den Plenarprotokollen, sofern sich der Urheber identifizieren lässt, auch namentlich zugeordnet.

<div class="bundestag-embed">
  <iframe
    data-plot="ranking-period"
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=people&amp;plot=lollipop&amp;period=21&amp;controls=hidden&amp;__theme=light"
    title="Abgeordnete mit den meisten Zwischenrufen in der 21. Wahlperiode"
    allow="clipboard-write"
  ></iframe>
</div>

<div class="bundestag-embed bundestag-embed--controls-open bundestag-embed--collapsed">
  <div class="bundestag-embed-preview">
    <iframe
      inert
      data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=people&amp;plot=examples&amp;period=21&amp;controls=open&amp;options=person&amp;toggle=0&amp;__theme=light"
      title="Zwischenrufe einzelner Abgeordneter in der 21. Wahlperiode"
      allow="clipboard-write"
    ></iframe>
  </div>
  <button type="button" class="bundestag-embed-toggle" aria-expanded="false">Mehr anzeigen</button>
</div>

Wir sehen, dass Stephan Brandner (AfD) das Ranking unangefochten anführt. Auch Plätze zwei bis sechs gehen an seine Fraktionskollegen, bevor mit Britta Haßelmann (Grüne) auf Platz sieben die erste Abgeordnete einer anderen Fraktion folgt. (Stand 29.12.2026; die Abbildung wird fortlaufend aktualisiert, das angezeigte Ranking kann sich also ändern)


Aus gegebenem Anlass habe ich außerdem noch eine **ewige** Bestenliste erstellt, wobei sich die Ewigkeit in diesem Fall aus technischen Gründen auf den Zeitraum seit März 1991 beschränkt.

<div class="bundestag-embed">
  <iframe
    data-plot="ranking-all"
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=people&amp;plot=lollipop&amp;start=1991-03-12&amp;controls=hidden&amp;__theme=light"
    title="Abgeordnete mit den meisten Zwischenrufen seit März 1991"
    allow="clipboard-write"
  ></iframe>
</div>

<div class="bundestag-embed bundestag-embed--controls-open bundestag-embed--collapsed">
  <div class="bundestag-embed-preview">
    <iframe
      inert
      data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=people&amp;plot=examples&amp;start=1991-03-12&amp;controls=open&amp;options=person&amp;toggle=0&amp;__theme=light"
      title="Zwischenrufe einzelner Abgeordneter seit März 1991"
      allow="clipboard-write"
    ></iframe>
  </div>
  <button type="button" class="bundestag-embed-toggle" aria-expanded="false">Mehr anzeigen</button>
</div>

Fairerweise sollte man hier anmerken, dass eine langjährige Mitgliedschaft im Bundestag natürlich eine hohe Platzierung in dieser Liste erleichtert.
Nichtsdestotrotz ist Stephan Brandner (AfD) mit weitem Abstand auf dem ersten Platz, obwohl er erst seit 2017 Teil des Bundestags ist und damit im betrachteten Zeitraum nur etwa ein Drittel so viel Zeit zum Dazwischenrufen hatte wie einige der Bundestags-Veteranen, wie beispielsweise Wolfgang Schäuble (CDU) oder Gregor Gysi (Die Linke), die jeweils schon über 30 Jahre im Parlament verbrachten.


## Was sagt das jetzt über die Debattenkultur aus?

Dass im Bundestag in den letzten Jahren deutlich häufiger dazwischengerufen wurde, lässt sich anhand der Plenarprotokolle recht gut belegen. Inwieweit die Häufigkeit von Zwischenrufen allerdings ein geeignetes Maß für die Qualität parlamentarischer Debatten ist, überlasse ich dem Leser.

Persönlich fand ich an der Auswertung ohnehin wesentlich interessanter, wie gut sich allein anhand der Zwischenrufe die politischen Mehrheitsverhältnisse und Koalitionen nachvollziehen lassen.



--- 
---
---

# Randnotizen

## Zum Selbststöbern
Wer sich die Entwicklung der Zwischenrufe für eine bestimmte Legislaturperiode ansehen, die parlamentarischen Aktivitäten seines Lieblingsabgeordneten näher untersuchen oder einfach ein paar Zwischenrufe nachlesen möchte, kann das [hier](https://huggingface.co/spaces/stellamo/bundestag_stats) tun.
Dort lassen sich alle hier gezeigten Grafiken (und noch ein paar zusätzliche) selbst konfigurieren.
Je nach Darstellung können unter anderem der betrachtete Zeitraum, die Auswahl der Fraktionen und die Art der Normalisierung angepasst werden.


## Für technisch versierte Leser:

Seit Beginn der 19. Wahlperiode (Oktober 2017) sind Zwischenrufe (und z. B. auch Beifall) in den XML-Protokollen durch eigene `<kommentar>`-Tags gekennzeichnet. Das macht die Auswertung ungemein einfacher. Davor waren sie einfach Teil des Fließtextes. Um trotzdem einen längeren Zeitraum abzudecken, werden die Zwischenrufe aus den älteren Protokollen mit einem (in der Komplexität etwas ausgearteten) RegEx direkt aus dem Fließtext extrahiert und anschließend noch einmal durch einen Namensabgleich überprüft.
Neu veröffentlichte Fließtexte werden tagesaktuell (jeweils nach Bereitstellung per API) und automatisiert eingearbeitet.

Vor 1991 wurde allerdings im Fließtext ein deutlich anderes Format verwendet, weshalb sich die Analyse auf die Daten ab 1991 beschränkt.

## Zur Entstehung:

Diese Auswertung ist ursprünglich im Rahmen eines Uniprojekts im Jahr 2024 entstanden, wobei ich die Veröffentlichung leider immer wieder aufgeschoben habe. Mittlerweile wurde auch von „politik&kommunikation“ eine [ähnliche Auswertung](https://www.politik-kommunikation.de/stoeren-spotten-klatschen-strafen/) veröffentlicht. Diese beschränkt sich allerdings nur auf die aktuellste Wahlperiode (deren Auswertung aufgrund der zusätzlichen Metadaten einfacher ist) und lässt einige in meinen Augen interessante Aspekte, wie beispielsweise die Frage „Wer ruft wem dazwischen?“, offen.

<div id="zwischenrufe-pro-1000-saetze"></div>

## Fehlerquellen

Die Zwischenrufe werden aus den Volltexten des DIP (Dokumentations- und Informationssystem für Parlamentsmaterialien) extrahiert. Ihre Qualität hängt daher von der Vollständigkeit und Korrektheit dieser Texte ab. Während der Entwicklung sind unter anderem folgende Fehler aufgefallen:

- fehlerhaft eingescannte Dokumente
- fehlende Klammern um Parteinamen
- vollständig fehlende Zwischenrufe im Fließtext

Die fehlenden Zwischenrufe zeigten sich im Vergleich mit der angereicherten XML-Version, die erst ab der 19. Wahlperiode verfügbar ist. 
Der weitaus größte Teil der Dokumente ist allerdings nicht mit Fehlern behaftet, und wo Fehler auftreten, betreffen sie meist nur einzelne Passagen. Die allgemeinen Trends bleiben also bestehen.

## Letzte 30 Tage im Bundestag

Wer sich selbst ein Bild vom aktuellen Umgangston im Bundestag machen möchte, findet hier eine automatisch zusammengestellte Auswahl an Zwischenrufen der letzten 30 Tage sowie eine bildliche Aufschlüsselung der Zwischenrufe nach Sitzungstag und Fraktion.

<div class="bundestag-embed bundestag-embed--current">
  <iframe
    data-src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=current&amp;plot=daily&amp;examples=1&amp;controls=hidden&amp;__theme=light"
    title="Zwischenrufe pro Protokolltag und Fraktion in den letzten 30 Tagen und ausgewählte Zwischenrufe"
    allow="clipboard-write"
  ></iframe>
</div>

## Lizenz

Text und Grafiken dieses Beitrags sowie die aufbereiteten Daten stehen unter der Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.de) (Robin Sternberg). 
Nicht davon betroffen sind (offensichtlich) die zitierten Zwischenrufe und die zugrunde liegenden Plenarprotokolle des Deutschen Bundestags.

<script>
  (() => {
    const spaceOrigin = "https://stellamo-bundestag-stats.hf.space";
    const staticCharts = "https://stellamor.github.io/bundestag_zwischenrufe/embeds.js";

    // Load the interactive embeds from top to bottom, a few at a time, once the page is visible.
    const parallelLoads = 2;
    const maxWait = 8000;
    const waiting = [...document.querySelectorAll(".bundestag-embed iframe[data-src]:not([data-plot])")];
    const loading = new Map();

    const loadNext = () => {
      while (loading.size < parallelLoads && waiting.length) {
        const iframe = waiting.shift();
        loading.set(
          iframe,
          setTimeout(() => finishLoading(iframe), maxWait),
        );
        iframe.src = iframe.dataset.src;
      }
    };

    const finishLoading = (iframe) => {
      if (!loading.has(iframe)) return;
      clearTimeout(loading.get(iframe));
      loading.delete(iframe);
      loadNext();
    };

    // Charts without controls are prerendered. Without those files, their embeds are used instead.
    const loadStaticCharts = async () => {
      await new Promise((resolve, reject) => {
        const script = document.createElement("script");
        script.src = staticCharts;
        script.onload = resolve;
        script.onerror = reject;
        document.head.append(script);
      });
      return window.bundestagCharts.load();
    };

    const showStaticCharts = async () => {
      const iframes = [...document.querySelectorAll(".bundestag-embed iframe[data-plot]")];
      let charts;
      try {
        charts = await Promise.race([
          loadStaticCharts(),
          new Promise((_, reject) => setTimeout(reject, 10000)),
        ]);
      } catch {
        charts = { has: () => false };
      }
      const missing = iframes.filter((iframe) => !charts.has(iframe.dataset.plot));
      iframes.forEach((iframe) => {
        if (missing.includes(iframe)) return;
        const chart = document.createElement("div");
        chart.className = "bundestag-chart";
        chart.setAttribute("role", "group");
        chart.setAttribute("aria-label", iframe.title);
        iframe.replaceWith(chart);
        charts.show(chart, iframe.dataset.plot);
      });
      waiting.unshift(...missing);
      if (document.visibilityState === "visible") loadNext();
    };

    const startWhenVisible = () => {
      if (document.visibilityState !== "visible") return;
      document.removeEventListener("visibilitychange", startWhenVisible);
      loadNext();
    };

    document.querySelectorAll(".bundestag-embed-toggle").forEach((button) => {
      button.addEventListener("click", () => {
        const embed = button.closest(".bundestag-embed");
        const collapsed = embed.classList.toggle("bundestag-embed--collapsed");
        embed.querySelector("iframe").inert = collapsed;
        button.textContent = collapsed ? "Mehr anzeigen" : "Weniger anzeigen";
        button.setAttribute("aria-expanded", String(!collapsed));
        if (collapsed) embed.scrollIntoView({ block: "nearest" });
      });
    });

    window.addEventListener("message", (event) => {
      if (event.origin !== spaceOrigin || event.data?.type !== "bundestag-embed-height") return;

      const height = Number(event.data.height);
      if (!Number.isFinite(height) || height < 300) return;

      const iframe = [...document.querySelectorAll(".bundestag-embed iframe")].find(
        (candidate) => candidate.contentWindow === event.source,
      );
      if (!iframe) return;

      finishLoading(iframe);
      iframe.style.minHeight = "0";
      iframe.style.height = `${Math.min(height, 2200)}px`;
    });

    document.addEventListener("visibilitychange", startWhenVisible);
    startWhenVisible();
    showStaticCharts();
  })();
</script>
