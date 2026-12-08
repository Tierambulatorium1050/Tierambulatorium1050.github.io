---
title: "Ratgeber für Hunde- und Katzenhalter"
description: "Rat zu Beschwerden, Vorsorge, Untersuchungen und der Zeit nach einer Operation. Mit Schokoladenrechner der Tierarztpraxis am Bacherplatz in 1050 Wien."
layout: single
permalink: /ratgeber/
canonical_url: https://vetcat.at/ratgeber/
author_profile: false
classes: wide
ratgeber_gruppen:
  - titel: "Akute Beschwerden und Vergiftungen"
    artikel:
      - slug: wann-zum-tierarzt
        titel: "Wann muss mein Tier zum Tierarzt?"
      - slug: giftige-pflanzen-lebensmittel-haushalt
        titel: "Giftige Pflanzen, Lebensmittel und andere Gefahren im Haushalt"
      - slug: theobromin-rechner
        bildbreite: 960
        bildhoehe: 640
        titel: "Schokoladenrechner für Hund und Katze"
      - slug: erbrechen-durchfall
        titel: "Erbrechen und Durchfall bei Hund und Katze"
      - slug: harnwegsprobleme
        titel: "Harnwegsprobleme bei Hund und Katze"
  - titel: "Erkrankungen erkennen und behandeln"
    artikel:
      - slug: nierenerkrankungen
        titel: "Nierenerkrankungen bei Hund und Katze"
      - slug: fip-bei-katzen
        titel: "FIP bei Katzen – Diagnose und Behandlung in Österreich"
      - slug: diabetes-hund-katze
        titel: "Diabetes bei Hund und Katze"
      - slug: arthrose-schmerztherapie
        titel: "Arthrose und Schmerzen bei Hund und Katze"
      - slug: ohrenentzuendung
        titel: "Ohrenentzündung bei Hund und Katze"
      - slug: knoten-haut
        titel: "Knoten und Umfangsvermehrungen bei Hund und Katze"
  - titel: "Untersuchungen und Eingriffe"
    artikel:
      - slug: zahnmedizin
        titel: "Zahnbehandlungen in 1050 Wien"
      - slug: augenuntersuchung
        titel: "Augenuntersuchung bei Hund und Katze"
      - slug: blutdruckmessung
        titel: "Blutdruckmessung bei Hund und Katze"
      - slug: narkose-vorbereitung
        titel: "Narkose bei Hund und Katze: gut vorbereitet"
      - slug: operationsnachsorge
        titel: "Nach der Operation: Pflege und Nachkontrolle"
  - titel: "Vorsorge und Praxisbesuch"
    artikel:
      - slug: welpen-kitten
        titel: "Der erste Tierarztbesuch mit Welpen und Kitten"
      - slug: seniorenvorsorge
        titel: "Seniorenvorsorge für Hund und Katze"
      - slug: stressarmer-tierarztbesuch
        titel: "Stressärmer zum Tierarzt mit Hund und Katze"
---

Welpen impfen lassen, eine Narkose vorbereiten oder einschätzen, wie dringend ein Anruf ist – hier finden Sie die Ratgeber unserer Tierarztpraxis in der Arbeitergasse 4/4, 1050 Wien.

{% for gruppe in page.ratgeber_gruppen %}
{% assign erste_gruppe = forloop.first %}
## {{ gruppe.titel }}

<ul class="ratgeber-grid">
{% for thema in gruppe.artikel %}
  <li>
    <a class="ratgeber-card" href="{{ thema.slug | prepend: '/' | append: '/' | relative_url }}">
      <img src="{{ thema.slug | prepend: '/assets/images/ratgeber/' | append: '.webp' | relative_url }}" alt="" width="{{ thema.bildbreite | default: 1536 }}" height="{{ thema.bildhoehe | default: 1024 }}" loading="{% if erste_gruppe and forloop.first %}eager{% else %}lazy{% endif %}" decoding="async">
      <span>{{ thema.titel | escape }}</span>
    </a>
  </li>
{% endfor %}
</ul>

{% endfor %}

Für einen regulären Besuch können Sie [online einen Termin vereinbaren](/buchungstool/). Bei akuten Beschwerden rufen Sie uns bitte während der Öffnungszeiten unter [+43 1 54 54 976](tel:+4315454976) an.
