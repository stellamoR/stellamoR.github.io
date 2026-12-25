---
layout: post
title: Zwischenrufe im Bundestag
date: 2026-12-25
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

  .bundestag-embed--controls-open iframe {
    min-height: 900px;
  }

  .bundestag-embed--current iframe {
    min-height: 420px;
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

Dass der Ton politischer Debatten in den letzten Jahren rauer wurde, konnte wohl jeder halbwegs aufmerksame Beobachter feststellen.
Gerade in den deutschen Parlamenten scheint sich dieser Trend immer stärker niederzuschlagen, wie beispielsweise in diesem Beitrag der Tagesschau thematisiert wird.
<https://www.tagesschau.de/inland/baerbel-bas-debattenkultur-100.html>

Hier beschwerte sich die damalige Parlamentspräsidentin Bärbel Bas (SPD) darüber, dass Ordnungsrufe mittlerweile teilweise als "Trophähen" gesammelt würden.
Zu Ordnungsrufen gibt es offizielle [Statistiken](https://fragdenstaat.de/anfrage/statistik-ueber-die-erteilten-ordnungsrufe-im-plenarsaal/), die zeigen allerdings nicht das gesamte Bild.
Wer hin und wieder bei [BestofBundestag](https://www.youtube.com/@BestofBundestag) vorbeischaut, weiß nämlich, dass Rednerinnen und Redner auch oft aus dem Plenum heraus unterbrochen werden.

Jetzt ist man als Informatiker dann aber doch eher Zahlengetrieben und will wissen, ob sich anhand der Zwischenrufe und den Mustern dieser Unterbrechungen wirklich eine verrohung der Debattenkultur feststellen lässt.

Glücklicherweise sind diese “Zwischenrufe” aber in den Plenarprotokollen der Sitzungen vermerkt.
Das bedeutet, sie lassen sich - zugegeben, mit ein bisschen Bastelarbeit - aus den Protokollen extrahieren.[^protokolle]

Sehen wir uns also erst einmal den allgemeinen Trend der Zwischenrufe an. Haben diese denn wirklich zugenommen?

<div class="bundestag-embed">
  <iframe
    src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=timeline&amp;plot=interruptions-total&amp;start_year=1991&amp;end_year=2026&amp;controls=hidden&amp;__theme=light"
    title="Gesamtzahl der Zwischenrufe pro Jahr"
    allow="clipboard-write"
  ></iframe>
</div>

_Die relative Anzahl, normalisiert nach insgesamt gesprochenen Sätzen wird [hier](#zwischenrufe-pro-1000-saetze) besprochen_

// TODO nimmt zu sagen

Wir konnten jetzt sehen, dass die Gesamtanzahl der Zwischenrufe gestiegen ist, aber welche Partei ist denn jetzt für diese verantwortlich?

<div class="bundestag-embed">
  <iframe
    src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=timeline&amp;plot=interruptions-by-party&amp;start_year=1991&amp;end_year=2026&amp;controls=hidden&amp;__theme=light"
    title="Zwischenrufe nach Fraktion und Jahr"
    allow="clipboard-write"
  ></iframe>
</div>

War während der Ampelkoalition noch die Unionsfraktion Spitzenreiter in Sachen Zwischenrufe, so wurde sie spätestens 2025 von der AfD abgelöst.

Ich will bei dieser Grafik auch noch einmal darauf hinweisen, wie stark die Zwischenrufe daran gekoppelt sind, ob die jeweilige Partei aktuell in der Opposition sitzt. So haben die Zwischenrufe der Union mit dem Wiedereinsetzen der großen Koalition 2025 stark eingebrochen, während die der Grünen 2026 einen starken Sprung gemacht haben.

\*Sehr ähnliche Phänomene lassen sich auch im gesamten betrachteten Zeitraum betrachten, so beispielsweise der Sprung an Zwischenrufen aus der Unionsfraktion von 1998 auf 1999, als auf einmal Rot-Grün regierte, oder der Anstieg der Zwischenrufe aus der SPD in den Jahren 2010-2012, als die GroKo für eine Wahlperiode durch Schwarz-Gelb ersetzt wurde.

## Aktuelle Bundestagsperiode:

<div class="bundestag-embed bundestag-embed--controls-open">
  <iframe
    src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=relationships&amp;plot=interruptions-by-party&amp;period=21&amp;normalize_seats=0&amp;controls=open&amp;options=seats&amp;toggle=0&amp;__theme=light"
    title="Zwischenrufe nach Fraktion in der 21. Wahlperiode"
    allow="clipboard-write"
  ></iframe>
</div>

Bei der Betrachtung der Zwischenrufe nach Fraktion in der aktuellen Legislaturperiode lässt sich sofort ein klarer Spitzenreiter erkennen. Mit über 27.000 Zwischenrufen hat die AfD bislang beinahe doppelt so häufig dazwischengerufen als die zweitplatzierten Grünen und ist damit allein für rund 42 Prozent aller Zwischenrufe verantwortlich.

Interessant wird es allerdings auch hier, wenn man die Zwischenrufe pro Sitz der unterbrechenden Partei ansieht.

<div class="bundestag-embed">
  <iframe
    src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=relationships&amp;plot=interruptions-by-party&amp;period=21&amp;normalize_seats=1&amp;controls=hidden&amp;__theme=light"
    title="Zwischenrufe pro Sitz nach Fraktion in der 21. Wahlperiode"
    allow="clipboard-write"
  ></iframe>
</div>

Jetzt schließen die Grünen beinahe auf die AfD auf und man erkennt insgesamt die klare Abgrenzung von Opposition zur Regierung. Der durchschnitts-Grüne oder AfD abgeordnete sammelt beinahe drei mal mehr Zwischenrufe, als der durchschnitts-SPD-abgeordnete.

Bei solchen Aufschlüsselungen fehlt allerdings noch eine entscheidende Information. Wer ruft eigentlich wem dazwischen? Um diese Frage zu beantworten, habe ich die folgende – in meinen Augen interessanteste – Darstellung dieses Blogs erstellt. Die Zeilen geben an, aus welcher Fraktion der Zwischenruf stammt, während die Spalten anzeigen, welcher Fraktion die unterbrochenen Redner angehören. Je dunkler das jeweilige Feld, desto häufiger wurde in dieser Konstellation dazwischengerufen.

<div class="bundestag-embed bundestag-embed--controls-open">
  <iframe
    src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=relationships&amp;plot=heatmap&amp;period=21&amp;parties=CDU%2FCSU%2CSPD%2CGR%C3%9CNE%2CAfD%2CDIE%20LINKE&amp;show_values=1&amp;controls=open&amp;options=period%2Cseats%2Csentences&amp;toggle=0&amp;__theme=light"
    title="Wer ruft wem dazwischen? Interaktive Heatmap nach Wahlperiode"
    allow="clipboard-write"
  ></iframe>
</div>

Unterhalb der Grafik lassen sich sowohl die Bundestagsperiode als auch die Art der Normalisierung auswählen (nach der Anzahl der Sitze der dazwischenrufenden Fraktion oder der Anzahl der gesprochenen Sätze der unterbrochenen Fraktion).

Auch in der vergangenen Legislaturperiode (20. BT) lässt sich eine gegenseitige „Verschonung“ der Koalitionspartner erkennen. Besonders auffällig ist hier das helle 3×3-Quadrat aus SPD, Grünen und FDP. 

## Welche Abgeordneten sind besonders laut?

### In der aktuellen Bundestagsperiode

<div class="bundestag-embed">
  <iframe
    src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=people&amp;plot=ranking&amp;period=21&amp;controls=hidden&amp;__theme=light"
    title="Abgeordnete mit den meisten Zwischenrufen in der 21. Wahlperiode"
    allow="clipboard-write"
  ></iframe>
</div>

### In der gesamten Auswertung

<div class="bundestag-embed">
  <iframe
    src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=people&amp;plot=ranking&amp;start=1991-03-12&amp;controls=hidden&amp;__theme=light"
    title="Abgeordnete mit den meisten Zwischenrufen seit März 1991"
    allow="clipboard-write"
  ></iframe>
</div>

## Randnotizen

### Für technisch versierte Leser:

Seit Beginn der 19. Wahlperiode (Oktober 2017) sind Zwischenrufe (und z. B. auch Beifall) in den XML-Protokollen durch eigene `<kommentar>`-Tags gekennzeichnet. Davor waren sie einfach Teil des Fließtextes. Um trotzdem einen längeren Zeitraum abzudecken, werden die Zwischenrufe aus den älteren Protokollen mit einem etwas (in der Komplexität etwas ausgearteten) RegEx extrahiert und anschließend noch einmal durch einen Namensabgleich überprüft.

Vor 1991 wurde leider ein deutlich anderes Format verwendet, weshalb sich die Analyse auf die Daten ab 1991 beschränkt.

### Zur Entstehung :

Diese Auswertung ist ursprünglich im Rahmen eines Uniprojekts im Jahr 2024 entstanden, wobei ich die Veröffentlichung leider immer wieder aufgeschoben habe. Mittlerweile wurde auch von „politik&kommunikation“ eine ähnliche Auswertung veröffentlicht. Diese beschränkt sich allerdings auf eine Wahlperiode (deren Auswertung aufgrund der zusätzlichen Metadaten etwas einfacher ist) und lässt einige in meinen Augen interessante Aspekte, wie beispielsweise die Frage „Wer ruft wem dazwischen?“, offen.

<div id="zwischenrufe-pro-1000-saetze"></div>

## Appendix

Als Vollblut-Datenanalyst muss man sich hier allerdings noch eine andere Frage stellen. Werden Redner wirklich öfter unterbrochen, oder sind die Sitzungen vielleicht länger geworden, was zu einer gleichen Unterbrechungsrate, aber mit größeren absoluten Zahlen führen könnte? Um diesen Trend anzusehen, ist die Gesamtanzahl der Zwischenrufe im nächsten Plot durch die anzahl der gesprochenen Sätze geteilt worden. Hier sieht man, dass es durchaus auch in der Vergangenheit sehr laute Abschnitte gab, wie beispielsweise...

<div class="bundestag-embed">
  <iframe
    src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=timeline&amp;plot=interruptions-total&amp;start_year=1991&amp;end_year=2026&amp;normalize=1&amp;controls=hidden&amp;__theme=light"
    title="Zwischenrufe pro 1.000 gesprochene Sätze und Jahr"
    allow="clipboard-write"
  ></iframe>
</div>

## Letzte 30 Tage im Bundestag

<div class="bundestag-embed bundestag-embed--current">
  <iframe
    src="https://stellamo-bundestag-stats.hf.space/?embed=1&amp;view=current&amp;plot=daily&amp;examples=1&amp;controls=hidden&amp;__theme=light"
    title="Zwischenrufe pro Protokolltag und Fraktion in den letzten 30 Tagen und ausgewählte Zwischenrufe"
    allow="clipboard-write"
  ></iframe>
</div>

<script>
  (() => {
    const spaceOrigin = "https://stellamo-bundestag-stats.hf.space";

    window.addEventListener("message", (event) => {
      if (event.origin !== spaceOrigin || event.data?.type !== "bundestag-embed-height") return;

      const height = Number(event.data.height);
      if (!Number.isFinite(height) || height < 300) return;

      const iframe = [...document.querySelectorAll(".bundestag-embed iframe")].find(
        (candidate) => candidate.contentWindow === event.source,
      );
      if (!iframe) return;

      iframe.style.minHeight = "0";
      iframe.style.height = `${Math.min(height, 2200)}px`;
    });
  })();
</script>
