---
type: vendor
title: "BIZ Courier & Logistics"
aliases: [BIZ Courier, Biz, ebiz, BIZ Courier & Logistics S.A., bizcourier.eu, BIZ LiNK]
status: ενεργός
updated: 2026-12-18
---
# BIZ Courier & Logistics
> Courier και 3PL (αποθήκη/WMS) που έχει επιλέξει η [[tandem-concept]]. Η GROW συνδέει το WooCommerce e-shop της Tandem με τη BIZ μέσω API / BIZ LiNK και ετοιμάζει το BOX NOW.

## Σε μια ματιά
- **Ρόλος:** αποθήκη και αποστολές του e-shop tandemconcept.gr. Το e-shop εξυπηρετείται από την αποθήκη Biz Courier ([[2026-09-24-tandem-eshop-quantities]])· warehouse «BIZ GR Koropi» (προς επιβεβαίωση) ([[2026-10-12-bizcourier-woocommerce-admin-boxnow]]).
- **Τεχνικά:** API / Web Service (SOAP neworder), plugin BIZ LiNK για WooCommerce (1.1.28 → αναβαθμίστηκε σε **1.3.2** στις 2026-10-26· BIZ LiNK FF 1.3.0: ασαφές)· BOX NOW με service code **167** ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]]), BIZ LiNK Onboarding Questionnaire ([[2026-09-14-tandem-bizcourier-it-coordination]], [[2026-10-12-bizcourier-bizlink-fix-boxnow]], [[2026-10-12-bizcourier-woocommerce-admin-boxnow]]).
- **Επαφές:** [[aliki-theochari]] (Director of Customer Success· κύρια επαφή για integration και BOX NOW)· [[jose-fernando-trujillo-heron]] (Business Development and Marketing Specialist· εμπορικά, τιμοκατάλογος Box Now)· itsupport@ (BIZ IT Helpdesk· Markos Lesko, Application Support Rep, m.lesko@bizcourier.eu)· customersupport@, georgia@, i.gorobets@ ([[2026-09-14-tandem-bizcourier-it-coordination]], [[2026-10-12-bizcourier-bizlink-fix-boxnow]], [[2026-08-26-online-appointment-bizcourier-tandem]]).
- **Ομάδα GROW:** ο Δήμος.

## Τρέχουσα κατάσταση (στις 2026-11-20)
- 2026-11-19: η BIZ (Natalia Holdaway-Mela) εντόπισε το inbound **booking 810027890** της [[tandem-concept]] — accepted, ολοκλήρωση **έως 2026-11-25** — αλλά **δεν μπορεί να ξαναβγάλει το BIZ packing list** (βγαίνει μόνο από το WooCommerce στο booking, χωρίς αυτόματη αποθήκευση όπως στο EasyBiz)· ζητά να περαστούν τα είδη στο EasyBiz. Η Caroline ζήτησε από τον Δήμο να τους τηλεφωνήσει ([[2026-11-16-tandem-biz-packing-list-update-2026-11-20]], [[2026-11-19-tandem-easybiz-booking]], [[2026-11-19-tandem-cv-bags-biz-product]]).

*Νωρίτερα (στις 2026-11-19):*
- 2026-11-18: follow-up BIZ (Natalia) για packing list [[tandem-concept]] → ο Δήμος: booking 2026-10-21 μέσω BIZ LiNK, PDF δεν κρατήθηκε· ζητά επανέκδοση από το υπάρχον booking, όχι νέο ([[2026-11-16-tandem-biz-packing-list-update-2026-11-19]]).

*Νωρίτερα (στις 2026-11-17):*
- 2026-11-13/16: η αποθήκη GR παρέλαβε 3 κιβώτια [[tandem-concept]] (Christian Villa) 2026-11-11 χωρίς packing list· η Caroline ζητά από τον Δήμο να απαντήσει ([[2026-11-16-tandem-biz-packing-list]]).
- Automatic order sync ([[tandem-concept]]): η BIZ ζητά από 2026-11-05 (follow-up 2026-11-12) επιβεβαίωση ότι το Ready to Ship status είναι **Processing** + νέα test παραγγελία — αναμένει τον Δήμο ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-11-13]]).

*Από 2026-10-27:*
- Στις 2026-10-26, μετά από υπενθύμιση του Δήμου, η BIZ IT απάντησε ότι η νέα έκδοση έχει ήδη τη διόρθωση για το Add Supply, αναβάθμισε (με έγκριση του Δήμου) το BIZ LiNK σε 1.3.2 και το booking λειτουργεί. Επιβεβαίωσε ότι το BOX NOW («Biz FF Last Mile Locker (BOX NOW) GR») είναι εμπορικά ενεργό στον λογαριασμό της Tandem με είδος εργασίας 167· ο Δήμος πρέπει να προσθέσει Sender Profile (ίδιο sender CRM + 167) και να ακολουθήσει τον οδηγό της BIZ. Αντικαταβολή μόνο μέσω «Pay on the Go» της BOX NOW. Η αλληλογραφία πέρασε στο customer support ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]]).

*Από 2026-10-20:*
- Στις 2026-10-12 η GROW έφτιαξε compatibility layer για το Add Supply (κενά bookings χωρίς προϊόντα) και έστειλε 6 τεχνικές ερωτήσεις πριν την αναβάθμιση για BOX NOW. Η Aliki έβαλε στο thread την τεχνική ομάδα· απάντηση δεν φαίνεται ([[2026-10-12-bizcourier-bizlink-fix-boxnow]]).
- Ο Δήμος ζήτησε ενεργοποίηση του BOX NOW και τα αρχεία, αφού πήρε τον οδηγό Scribe (2026-10-12) ([[2026-10-12-bizcourier-woocommerce-admin-boxnow]]).

## Ανοιχτά & επόμενα βήματα
- [ ] Τηλέφωνο στη BIZ: τι χρειάζεται στο EasyBiz για το booking 810027890 — Δήμος (ζήτησε η Caroline) — από 2026-11-19 ([[2026-11-19-tandem-cv-bags-biz-product]])
- [ ] Ολοκλήρωση inbound booking 810027890 — BIZ — έως 2026-11-25 ([[2026-11-19-tandem-easybiz-booking]])
- [x] ✗ 2026-11-19: η BIZ δεν μπορεί να το ξαναβγάλει ([[2026-11-16-tandem-biz-packing-list-update-2026-11-20]]) — Επανέκδοση packing list Tandem από το υπάρχον booking (2026-10-21) — BIZ customer support — από 2026-11-18 ([[2026-11-16-tandem-biz-packing-list-update-2026-11-19]])
- [x] ✓ απάντηση Δήμου 2026-11-18 ([[2026-11-16-tandem-biz-packing-list-update-2026-11-19]]) — Packing list Tandem (3 κιβώτια) — Δήμος — από 2026-11-16 ([[2026-11-16-tandem-biz-packing-list]])
- [ ] Επιβεβαίωση status «Processing» + νέα test παραγγελία στο tandemconcept.gr — Δήμος → BIZ IT — από 2026-11-05 ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-11-13]])
- [x] Απάντηση στις ερωτήσεις αναβάθμισης: η νέα έκδοση περιέχει τη διόρθωση, δεν χρειάζεται ειδική προσαρμογή — BIZ itsupport@ — ✓ 2026-10-26 (οι ερωτήσεις για neworder, payload/SOAP, mapping δεν απαντήθηκαν ρητά) ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]])
- [x] Αναβάθμιση BIZ LiNK σε 1.3.2 — BIZ — ✓ 2026-10-26 ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]])
- [x] Ενεργοποίηση «Biz FF Last Mile Locker (BOX NOW) GR» και Service Code 167 — BIZ — ✓ 2026-10-26 ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]])
- [ ] Έλεγχος μετά την αναβάθμιση (booking/Add Supply) — Δήμος — υπόσχεση 2026-10-26 ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]])
- [ ] Ρύθμιση BOX NOW: Sender Profile (ίδιο sender CRM + 167) και βήματα του οδηγού BIZ — Δήμος — οδηγίες από 2026-10-26 ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]])
- [ ] BIZ LiNK FF 1.3.0, warehouse «BIZ GR Koropi», συμβατότητα WooCommerce & PHP 8.3, τύχη του compatibility layer της GROW — ασαφές ([[2026-10-12-bizcourier-woocommerce-admin-boxnow]], [[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]])
- [ ] Αν υπογράφηκε ο τιμοκατάλογος Box Now — ασαφές ([[2026-09-07-biz-courier-boxnow-codes]])
- [ ] Αλλαγή του admin κωδικού που στάλθηκε με απλό email στις 2026-09-18 — GROW — χωρίς ημερομηνία ([[2026-10-12-bizcourier-woocommerce-admin-boxnow]])
- [x] Onboarding Questionnaire — Δήμος — 2026-09-14 ([[2026-09-14-tandem-bizcourier-it-coordination]])
- [x] Admin λογαριασμός WooCommerce για τη BIZ — Δήμος — 2026-09-18 ([[2026-10-12-bizcourier-woocommerce-admin-boxnow]])

## Αποφάσεις
- 2026-10-26: αναβάθμιση σε BIZ LiNK 1.3.2 (έγκριση Δήμου)· BOX NOW με service code 167 και το ίδιο sender CRM· αντικαταβολή μόνο «Pay on the Go» ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]]).
- [[2026-10-12-bizlink-compatibility-layer]]: compatibility layer της GROW χωρίς αλλαγή στον κώδικα του BIZ LiNK· κανένα BOX NOW πριν τις οδηγίες· κανένα credential ή δεδομένο πελάτη με email.
- Η διασύνδεση γίνεται μέσω API / BIZ LiNK για WooCommerce ([[2026-09-14-tandem-bizcourier-it-coordination]]).
- Το Box Now μπαίνει στα sender profiles του WooCommerce μόνο αφού ολοκληρωθεί το integration (θέση BIZ, 2026-09-07) ([[2026-09-07-biz-courier-boxnow-codes]]).
- Τα χαμένα δέματα αποζημιώνονται με βάση το τιμολόγιο αγοράς του προϊόντος (θέση BIZ) ([[2026-08-26-online-appointment-bizcourier-tandem]]).

## Χρονολόγιο
- **2026-12-17** — Το επίσημο plugin BIZ LiNK ξαναδουλεύει· δοκιμαστική κράτηση Tandem φάνηκε στο σύστημα και ακυρώθηκε (Αλίκη) ([[2026-12-17-tandem-biz-popup-shopping]]).
- **2026-11-26** — Δήμος: υπενθύμιση για παραλαβή Christian Villa FW 2026 στο stock ([[2026-11-16-tandem-biz-packing-list-update-2026-11-27]]).
- 2026-11-19 — 10:34 BIZ → Δήμος: booking 810027890, packing list δεν παράγεται από τη BIZ· 16:47 → Caroline: accepted, ολοκλήρωση έως 25/11, ζητά EasyBiz ([[2026-11-16-tandem-biz-packing-list-update-2026-11-20]], [[2026-11-19-tandem-easybiz-booking]]).
- 2026-11-18 — Packing list Tandem: follow-up BIZ 11:54 · απάντηση Δήμου 23:53 ([[2026-11-16-tandem-biz-packing-list-update-2026-11-19]]).
- 2026-11-12 — Follow-up BIZ IT (Markos Lesko) για status + test παραγγελία· 2026-11-05 το αρχικό αίτημα ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-11-13]]).
- 2026-10-26 — 13:24 υπενθύμιση του Δήμου· 18:20 BIZ IT: η νέα έκδοση έχει τη διόρθωση· 18:24 ο Δήμος εγκρίνει την αναβάθμιση· 19:47 αναβάθμιση σε 1.3.2, το booking λειτουργεί· 20:27 ο Δήμος ρωτά για BOX NOW (υπηρεσία, service code 166/167, sender CRM, αντικαταβολή)· 20:37 BIZ: ενεργό με 167, οδηγός, «Pay on the Go» ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]]).
- 2026-10-12 — Fix στο Add Supply και ερωτήσεις για BOX NOW ([[2026-10-12-bizcourier-bizlink-fix-boxnow]])· οδηγός Scribe για BOX NOW Locker Delivery ([[2026-10-12-bizcourier-woocommerce-admin-boxnow]]).
- 2026-09-18 — Η BIZ ζητά admin στο WordPress/WooCommerce· η πρόσκληση δεν δουλεύει και ο Δήμος στέλνει password reset και στοιχεία σύνδεσης [διαπιστευτήρια παραλείφθηκαν] ([[2026-10-12-bizcourier-woocommerce-admin-boxnow]]).
- 2026-09-14 — Το store είναι έτοιμο· το questionnaire έγραφε Shopify, ο Δήμος πήρε το σωστό link για WooCommerce και απάντησε «Finished» ([[2026-09-14-tandem-bizcourier-it-coordination]]).
- 2026-09-08 — Call Δήμου–Aliki 14:00 («Αλίκη biz courier call») ([[2026-09-07-biz-courier-boxnow-codes]], [[2026-07-20_2026-11-03]]).
- 2026-09-07 — Ο Δήμος: «Now is everything ready can we have the codes from box now» ([[2026-09-07-biz-courier-boxnow-codes]]).
- 2026-09-01 — Ο Δήμος λέει στην Tandem ότι το 3PL Bridge είναι έτοιμο και θα πάρει διευκρινίσεις από την Aliki ([[2026-09-01-tandem-epsilon-eshop-bridge]]).
- 2026-08-28 — Online meeting με Tandem και λογιστή: πωλήσεις εκτός ΕΕ, χαμένα δέματα, αποστολές & επιστροφές ([[2026-08-26-online-appointment-bizcourier-tandem]], [[2026-07-20_2026-11-03]]).
- 2026-06-04 — Ο George ζητά κωδικούς Box Now και διαδικασία επίσπευσης για προϊόντα από το φυσικό κατάστημα ([[2026-09-07-biz-courier-boxnow-codes]]).
- 2026-05-22 → 2026-05-29 — Account, Client Activation Letter, Web Service Integration Guide. Ο Δήμος είχε ζητήσει docs, credentials (sandbox → production), λίστα services, rate limits και technical contact ([[2026-09-14-tandem-bizcourier-it-coordination]]).
- 2026-04-27 — Ο George συστήνει τον Δήμο στη BIZ ([[2026-09-14-tandem-bizcourier-it-coordination]]).

## Οικονομικά
- Τιμοκατάλογος Box Now: αναφέρεται, ποσά δεν φαίνονται ([[2026-09-07-biz-courier-boxnow-codes]]).
- Τη σύμβαση με τη BIZ την έχει η Tandem, όχι η GROW ([[2026-09-14-tandem-bizcourier-it-coordination]]).

## Σημειώσεις
- Τα τεχνικά emails του Δήμου προς τη BIZ είναι τυπικά και πλήρως δομημένα, με επικεφαλίδες και λίστες ([[2026-10-12-bizcourier-bizlink-fix-boxnow]]).
- Το BIZ packing list ενός booking μέσω BIZ LiNK/WooCommerce **δεν αποθηκεύεται** πουθενά και η BIZ δεν μπορεί να το ξαναβγάλει — να κατεβαίνει και να κρατιέται τη στιγμή του booking (2026-11-19) ([[2026-11-16-tandem-biz-packing-list-update-2026-11-20]]).
- Η αποθήκη παρέλαβε τα κιβώτια 2026-11-11 και το booking εντοπίστηκε μόνο 2026-11-19, μετά από email ([[2026-11-19-tandem-easybiz-booking]]).
- Η BIZ αργεί: οι κωδικοί Box Now εκκρεμούσαν από τον Ιούνιο ([[2026-09-07-biz-courier-boxnow-codes]])· οι ερωτήσεις της 2026-10-12 απαντήθηκαν μόνο μετά από υπενθύμιση (2026-10-26), αλλά τότε η IT απάντησε μέσα σε λίγες ώρες ([[2026-10-12-bizcourier-bizlink-fix-boxnow-update-2026-10-27]]).
- Από παλαιότερες συνομιλίες: emails για BIZ Courier WMS/API ([[2026-10-20-prohgoumenes-synomilies-claude]]).
