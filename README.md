![banner](banner.png)
# data-studio-cibo-obesita
# Consumi alimentari e obesità nel mondo — Looker Studio (ex Data Studio)

**Dashboard interattiva:** [apri su Looker Studio](https://datastudio.google.com/reporting/9e049928-e0ba-4dfd-9f07-0300fda125e3)

Progetto del modulo Data Studio del Master in Data Science, Analytics e Agenti AI di [start2impact](https://www.start2impact.it/).

## Obiettivi
- Analizzare come si distribuiscono 11 categorie di alimenti in 170 Paesi.
- Capire come cambiano le abitudini alimentari da un Paese all'altro.
- Verificare se esiste un legame tra le categorie di cibi e la percentuale di obesità.

## Dati
Foglio di calcolo fornito dal master, con due fogli:
- **Quantità Cibo**: 170 Paesi e 11 categorie di alimenti. Ogni valore è la quota della categoria sul consumo totale (0,082 = 8,2%).
- **Informazioni Paese**: tasso di obesità e popolazione di ogni Paese.

Alcuni Paesi (es. Taiwan, Nuova Caledonia) hanno obesità = 0: l'ho considerato un dato mancante e ho escluso questi Paesi dal grafico della popolazione obesa.

## Funzioni utilizzate
Connettore Google Sheets · unione dati (blend) · campi calcolati · mappa geografica · tabella con mappa termica · grafico a barre (Top 10) · grafico combinato · filtri.

## Risultati principali
- Le diete del Nord Europa sono ricche di derivati animali, soprattutto di latte (Finlandia: 26,3% di derivati animali, di cui 20,8% latte).
- Le diete di Paesi come Niger, Afghanistan e Bangladesh sono basate sui cereali.
- Rispetto ai 50 Paesi meno obesi, i 50 più obesi consumano in media più derivati animali (14,0% vs 6,8%) e zuccheri (3,4% vs 1,6%) e meno cereali (9,5% vs 16,0%) (confronto calcolato sul file Excel).
- È un'associazione, non una causa: per capire le cause servono altri dati.

## Limiti e prossimi passi
- Le 11 categorie non coprono tutta la dieta: la somma per Paese va dal 19% al 48%. I confronti tra Paesi restano validi, ma le quote non sono "% della dieta completa". Prossimo passo: includere tutti i gruppi alimentari.
- Integrare altre variabili, soprattutto il reddito pro capite, poi stile di vita, attività fisica e quota di alimenti ultraprocessati.
