# Senegal: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Senegal's case law, which global-law reads at `senegal/national/caselaw/`.

Decisions of the courts of Senegal and of the international courts that judge its cases, one file per decision and one commit per decision, in decision-date order, dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `conseil-constitutionnel/<année>/<n>-<C|E>-<année>.md` | Décisions du Conseil constitutionnel (C : matière constitutionnelle, E : électorale) | conseilconstitutionnel.sn (PDF text layer); Journal officiel web edition jo.gouv.sn (Internet Archive copies, 2001-2018); Vie Publique Sénégal copies (secondary, `source_status`) |
| `cour-supreme/`, `cour-appel-ziguinchor/` | Arrêts (electoral matters) | Vie Publique Sénégal copies (secondary, `source_status`) |
| `ccja/<année>/` | OHADA Cour commune de justice et d'arbitrage judgments on appeals from Senegalese courts | Juricaf (AHJUCAF), ODbL 1.0 |
| `cour-de-justice-cedeao/<année>/` | ECOWAS Court of Justice judgments in cases involving Senegal | courtecowas.org (judgment PDFs, text layer) |
| `arcop-crd/<année>/` | Décisions du Comité de règlement des différends de l'ARCOP (public procurement disputes) | arcop.sn (PDF text layer) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published (PDF text layer; Juricaf's pseudonymised text for the CCJA). 100 decisions published only as scans without a text layer are read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`); OCR text is checked (vocabulary of the courts' typed decisions, the decision's own number, a date that fits its year) and held when it fails.

Currently: 424 decisions from 2001-12-11 to 2026-10-27, 4.24% of 10,000 (conseil_constitutionnel 120; conseil_site_listed 100; ccja_from_senegal 86; ohada_read 1323; ecowas_cases 12; arcop_crd 209; cour_supreme_and_appeal_copies 15; sources_total 442; floor_default 10000); 16 held back (no text layer 16). By court: ARCOP, Comité de règlement des différends 209, Conseil constitutionnel du Sénégal 108, Cour commune de justice et d'arbitrage (OHADA) 86, Cour de justice de la Communauté (CEDEAO) 12, Cour suprême du Sénégal 7, Cour d'appel de Ziguinchor 2.

Not here yet: the Cour suprême's own arrêts (coursupreme.sn refuses automated requests; Juricaf's Senegal collection awaits a decision on how its decision list may be read) and decisions published only as image scans whose OCR text has not yet been read or has not passed its checks. The universe above keeps the documented 10,000-decision floor until the Cour suprême's published total can be read.

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.
