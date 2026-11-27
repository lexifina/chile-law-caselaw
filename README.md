Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Chile's case law, which global-law reads at `chile/national/caselaw/`.

# Chile: court decisions

Decisions of the Tribunal Constitucional (from the Tribunal's own jurisprudence search, buscador.tcchile.cl), the Tribunal de Defensa de la Libre Competencia, the Segundo and Tercer Tribunal Ambiental, and the Corte Suprema rulings those tribunals publish on their own cases. One file per decision and one commit per decision, in decision-date order, dated the day of the decision. Protected cases (minors, family matters, sexual offences, reserved, anonymised or protected-identity matters) are left out.

Layout: `<court>/<year>/<rol>.md`, each with YAML front matter (`court`, `date`, `rol`, `url`, `source`). A second document of the same rol in the same year carries the court's document number after the rol.

Currently: 14,883 decisions (13,862 Tribunal Constitucional de Chile, 373 Tercer Tribunal Ambiental, 296 Tribunal de Defensa de la Libre Competencia, 249 Segundo Tribunal Ambiental, 103 Corte Suprema); 1,068 held back as protected. Coverage against the courts' own totals is 78.9% of 18,861 (Tribunal Constitucional 17,626 + TDLC 380 + Segundo/Tercer Tribunal Ambiental 855. The Corte Suprema and Cortes de Apelaciones are left out of this universe and this count because their jurisprudence site (juris.pjud.cl) sits behind reCAPTCHA).

For anything that matters, read the original at the `url` given in each file.
