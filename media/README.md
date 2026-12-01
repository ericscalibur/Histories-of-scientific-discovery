# Media sourcing notes

Policy for this project: **photographs of real historical objects and period artwork
only** — museum artifacts, period engravings and woodcuts, original book plates. No
AI-generated imagery, no modern reconstructions presented as period work, and no
mislabeled images (every caption is verified against the artwork itself).

All artwork used is old enough to be public domain as *artwork*. Practical notes for
redistribution:

1. **Images are embedded, not linked.** Lessons embed images as data URLs so each HTML
   file stays fully self-contained and offline-capable. To replace an image, re-embed
   it via `src/figs.py` + `src/build_all.py` (generated lessons) rather than adding
   external links. The Tycho lesson is hand-maintained; see its source for the pattern.
2. **Attribution.** Most embeds are public-domain period artwork or US-government
   photos (NASA/LOC). Two modern photographs of ancient/historic objects deserve
   credit before wide redistribution: the Karnak obelisk photo
   (`Obelisk_Hatschepsut.JPG`, Wikimedia Commons, CC license — credit the
   photographer) and the Woolsthorpe apple tree photo (`newtons_apple_tree_...jpg`).
   The reflecting-telescope and Rhind papyrus photos are museum photographs of
   public-domain objects.

## What's embedded where

- **Tycho & Kepler:** armillary sphere, sextant, four 1577-comet artworks, mural
  quadrant, Mysterium solids, Tycho & Kepler portraits, *De Nova Stella* nova map
  (clean Wikimedia scan), Rudolphine Tables frontispiece.
- **Newton:** Kneller portrait (1689), prism sketch, Woolsthorpe apple tree,
  *Principia* title page (1687), reflecting telescope.
- **Eratosthenes:** Rhind Mathematical Papyrus, Hatshepsut's obelisk at Karnak,
  Syene plate from the *Description de l'Égypte*.
- **1919 Eclipse:** Sobral eclipse plate (ESO re-scan), *The Times* Nov 7 1919,
  Einstein & Eddington (1930).
- **Le Gentil:** Fort Venus engraving (1773), Cook & Green's black-drop drawings (1769).
- **Pigeon Poop Nobel:** Holmdel horn antenna (NASA), the Smithsonian pigeon trap,
  Penzias & Wilson, Planck CMB map (ESA).
- **Leavitt:** her portrait, the Harvard computers workroom (~1891), a glass plate of
  Andromeda, Harvard Circular 173 p.3 (the 1912 period–luminosity figures).
- **Socrates, Plato & Aristotle:** Socrates bust (Louvre Ma 59), bronze Athenian juror
  ballots, David's *Death of Socrates* (Met original), Plato bust (Capitoline MC1377),
  the Pompeii Academy mosaic, Kepler's 1596 nested solids (shared with the Tycho
  lesson), nine of Leonardo's 1498 polyhedron plates, Saenredam's 1604 cave engraving,
  Raphael's *School of Athens*, Aristotle bust (Palazzo Altemps), the Pompeii marine
  mosaic, and a four-frame lunar eclipse. Twelve of thirteen slots filled; Chapter
  Seven's is deliberately empty (see below).

- **Pythagoras:** the Capitoline "Pythagoras" bust, the Pythagoras group cropped from
  Raphael's *School of Athens* (`Pythagoras_School_of_Athens_detail.jpg`, cut from
  the full painting already in this folder), the four-panel woodcut from Gaffurio's
  *Theorica musicae* (1492), Caravaggio's *Lute Player* (Hermitage, about 1596),
  Plimpton 322, YBC 7289 (obverse, cropped from the Yale
  Peabody obverse/reverse photograph), the *xian tu* from a printed *Zhoubi
  Suanjing*, Euclid I.47 in Vatican MS gr. 190, Garfield (Brady-Handy, Library of
  Congress), and Einstein at about fourteen. All ten came from Wikimedia Commons as
  public domain or CC0; the YBC 7289 photograph is CC0 by A. Urcia / Yale Peabody
  Museum and deserves a credit line on redistribution.
  Caption checks worth remembering: the woodcut's forge panel is labelled **IUBAL**
  (Jubal), not Pythagoras; the Commons description of the Capitoline bust file has
  been vandalised (the image itself is fine); and Commons' `Byrne-47.png` is *page*
  47 of Byrne's 1847 Euclid — Proposition **46**, constructing a square — so it was
  not used.

- **Euclid (No Royal Road):** the bending geometer cropped from Raphael's *School of
  Athens* (`Euclid_School_of_Athens_detail.jpg`; traditionally Euclid, sometimes
  Archimedes; Vasari says the face is Bramante's, so the caption hedges both), the
  first page of Ratdolt's 1482 Venice printing (Campanus's Latin, definitions with
  margin diagrams), Vatican MS gr. 190 at I.47 (shared with the Pythagoras lesson),
  the Oxyrhynchus papyrus P.Oxy. I 29 with Book II Prop. 5 and its diagram (Penn
  Museum E2748; dating disputed, roughly AD 75 to 300), the woman teaching geometry
  from British Library Burney 275 f.293r (1309 to 1316, opening a Latin Elements
  attributed to Adelard of Bath; the BL suggests she personifies Geometry), Samuel
  Alschuler's photograph of Lincoln (April 25, 1858, Library of Congress), the title
  page of Oliver Byrne's 1847 colour Euclid (I.47), and a Book I page of the Arabic
  version printed in Rome in 1594 under al-Tusi's name (Houghton Library *56-1235;
  the caption claims nothing about what that particular page proves). All are public
  domain reproductions of public-domain works.
  Caption checks worth remembering: the Rome 1594 Arabic text is attributed by many
  historians to a follower of al-Tusi rather than al-Tusi himself, so the caption
  says "under the name of"; the Lincoln quotation ("studied and nearly mastered the
  six books of Euclid") is from his 1860 autobiographical sketch, written in the
  third person.

- **Descartes (I Think, Therefore I Am):** the Louvre portrait of Descartes "after Frans
  Hals" (`Descartes_after_Frans_Hals_Louvre.jpg`; Commons marks it public domain, and
  the caption says it is a copy after Hals, not Hals's own painting) and the title page
  of the 1637 Leiden first edition of the *Discours de la Methode*, with *La Geometrie*
  named on it (`Descartes_Discours_de_la_methode_1637_title_page.jpg`; Commons: public
  domain, 2321 x 3133 scan; it carries a round red royal-library stamp). Both fetched
  from the Commons API and direct upload.wikimedia.org links with a descriptive
  User-Agent. The caption reads the date off the page: CIↃ IↃ C XXXVII = 1637.
  Chapter Two adds Michiel van Mierevelt's full-length Maurice of Nassau in armour
  (`Maurice_of_Nassau_Mierevelt_Rijksmuseum.jpg`; Rijksmuseum SK-A-255, about 1613 to
  1620, signed "M. Miereveld" lower left; Commons: public domain, 960px thumb of the
  3744 x 5792 scan) and p. 35 of the 1650 Utrecht first printing of the *Compendium
  Musicae* (`Descartes_Compendium_Musicae_1650_p35.jpg`; Commons `Cartesio
  Compendium.jpg`, public domain, 625 x 750, the only size available). Caption checks:
  the rim numbers are read as string lengths with bigger numbers on lower notes; the
  caption claims nothing about which intervals they form.
  Chapter Three adds Saenredam's *Old Town Hall of Amsterdam* (`Saenredam_Old_Town_Hall_Amsterdam_1657.jpg`;
  Rijksmuseum SK-C-1409, painted 1657 from his 1641 drawing; the building burned in
  1652; Commons: public domain, 960px thumb), the title page of the 1641 Paris first
  edition of the *Meditationes* (`Descartes_Meditationes_1641_title_page.jpg`; BnF
  Gallica scan via Commons, public domain, printer Michel Soly "sub signo Phoenicis"),
  and the ink painting of Zhuangzi's butterfly dream attributed to Lu Zhi, mid-1500s
  (`Lu_Zhi_Zhuangzi_Butterfly_Dream.jpg`; Commons: public domain; the caption says
  "attributed to" since Commons gives a weak source, an asianart.com exhibition page).
  Chapters Four to Eight add: *The Conjurer* (`Bosch_workshop_The_Conjurer_Saint-Germain.jpg`;
  Musée de Saint-Germain-en-Laye, about 1496 to 1525, Commons credits Bosch and/or
  workshop/follower, so the caption hedges); the "ego cogito, ergo sum" passage of the
  1644 Amsterdam *Principia philosophiae* (`Descartes_Principia_1644_ego_cogito.jpg`;
  the yellow highlight is the uploader's, and the caption says so); Botticelli's
  Ognissanti fresco of Saint Augustine, about 1480 (`Botticelli_Saint_Augustine_Ognissanti.jpg`;
  the WGA scan, public domain; the in-church photo on Commons is CC BY 3.0 and was
  passed over); François de Poilly's engraved portrait of Fermat
  (`Fermat_Poilly_engraving.jpg`); Honthorst's 1636 Elisabeth of Bohemia
  (`Elisabeth_of_Bohemia_Honthorst_1636.jpg`); and Nils Forsberg's 1884 copy of
  Dumesnil's 18th-century imagined scene of Descartes at Queen Christina's court
  (`Descartes_Queen_Christina_Forsberg_after_Dumesnil.jpg`; the caption calls it
  imagined and later). All public domain on Commons. Chapter Four's text gained one
  sentence pointing to the conjurer. Chapter Six (the fly) has no margin art: its fly
  widget and three checkpoint diagrams carry it.
  Passed over: `DescartesLaGeometrieIntroPage.jpg` (CC BY-SA 4.0, would need a credit
  line and share-alike).

- **The Dark Lines in the Rainbow (Kirchhoff, Bunsen & Fraunhofer):** Carl Christian Vogel
  von Vogelstein's pencil profile of Fraunhofer, drawn from life on 10 Nov 1825
  (`Fraunhofer_portrait_Vogel_1825.jpg`; Austrian National Library, Commons: public
  domain); Fraunhofer's own 1817 solar-spectrum figure with the D line, as reproduced in
  Hufbauer's *Exploring the Sun* (`Fraunhofer_1817_solar_spectrum_D_line.jpg`; Commons:
  public domain); the Kirchhoff-Bunsen spectroscope engraving from Poggendorff's
  *Annalen* vol. 110, 1860 (`Kirchhoff_Bunsen_spectroscope_1860.jpg`; Commons: public
  domain); and the 1862 photograph of Bunsen, Kirchhoff and Roscoe, cropped from a
  Science History Institute scan of a book page (`Bunsen_Kirchhoff_Roscoe_1862.jpg`;
  Commons/DPLA: public domain). Caption checks worth remembering: the Commons record does
  not say which man is which in the 1862 photo, so the caption only lists the three names
  as printed; the third tube of the spectroscope is described as carrying a scale, from the
  1860 paper, not from the picture itself.
  Chapter Three: Richard Wimmer's 1897 painting of Fraunhofer demonstrating the
  spectroscope, as a photogravure in *Essays in Astronomy* (Appleton, 1900)
  (`Fraunhofer_demonstrating_spectroscope_Wimmer.jpg`; Commons: public domain). The
  caption calls it an imagined scene; Commons names Utzschneider (left, seated) and
  Reichenbach ("on right"), which does not settle whether Reichenbach is the man at the
  eyepiece, so the caption does not say.
  Chapter Four portraits: Bertall & Cie's carte de visite of Léon Foucault, taken before
  1868 (`Foucault_Bertall_carte_de_visite.jpg`; Gallica btv1b8449954m, Commons: public
  domain; the "3 Sept. 82" stamp on the back is later, not the sitting date); Anders
  Ångström seated, Uppsala University, Commons date 1862 though its description says
  "date unknown", so the caption says "about 1862" (`Angstrom_Uppsala_c1862.jpg`, resized
  to 1600 px; Commons: public domain); John Moffat's 1864 photograph of W. H. Fox Talbot,
  a 1948 carbon print by Harold White at the George Eastman Museum
  (`Talbot_Moffat_1864.jpg`, the Commons "(cropped)" version; public domain).

## Wish list — Great Coincidence (Sun/Moon) lesson

- A total-eclipse corona photograph (NASA's are public domain).
- An annular "ring of fire" photograph.
- The "diamond ring" moment.
- An Apollo lunar retroreflector on the surface (NASA, public domain) — for the
  laser-ranging / 3.8 cm-per-year chapter.

## Wish list — Galileo lesson

- Justus Sustermans' portrait of Galileo (1636) — Uffizi; high-res on Wikimedia Commons.
- Galileo's two surviving telescopes (Museo Galileo, Florence).
- His wash drawings of the Moon from *Sidereus Nuncius* (1610), and the notebook
  pages tracking Jupiter's moons night by night (little stars beside a circle).
- The frontispiece of the *Dialogue* (1632) — the three philosophers arguing.
- His middle finger, preserved in a glass reliquary at the Museo Galileo (really).

## Wish list — Socrates, Plato & Aristotle lesson

Slots are already wired in `src/figs.py`; drop a file in with the exact name and
rebuild. Missing files are skipped with a printed warning, so partial sets build
fine. Captions in `figs.py` are drafted for the canonical artifact — **verify each
against the file you actually pull** before shipping.

| Save as | What to find |
|---|---|
| `socrates-bust.jpg` | Roman marble bust of Socrates (Louvre Ma 59, or the British Museum / Naples copy) |
| `juror-ballots.jpg` | Bronze Athenian juror ballots, 4th c. BC, Ancient Agora Museum (hollow vs. solid axle) |
| `death-of-socrates-david.jpg` | Jacques-Louis David, *The Death of Socrates*, 1787 (Met, open access) |
| `plato-bust.jpg` | Roman bust of Plato after Silanion (Capitoline MC1377, or Vatican / Munich copy) |
| `academy-mosaic-pompeii.jpg` | "Plato's Academy" mosaic from Pompeii, 1st c. BC (Naples Archaeological Museum) |
| `pacioli-polyhedra.jpg` | Leonardo's polyhedra plates from Pacioli, *De divina proportione*, 1509 |
| `saenredam-plato-cave-1604.jpg` | Jan Saenredam's 1604 engraving of the cave, after Cornelis van Haarlem |
| `school-of-athens-detail.jpg` | Raphael, *School of Athens* (1511) — central detail, Plato up / Aristotle down |
| `aristotle-bust.jpg` | Roman bust of Aristotle after Lysippos (Palazzo Altemps / Ludovisi) |
| `roman-marine-mosaic.jpg` | Roman marine-life mosaic from Pompeii (octopus, moray, lobster), Naples |
| `lunar-eclipse-sequence.jpg` | Composite/sequence photo of a lunar eclipse showing Earth's curved shadow |
| ~~`square-of-opposition.jpg`~~ | **Dropped on purpose.** The square of opposition is about contradiction among *all/none/some* statements — not about syllogisms, which is what Chapter Seven actually teaches. It is also not Aristotle's diagram (Apuleius, Boethius, then medieval scribes), and at margin width it is four Latin words and some lines. If Ch7 ever wants art: the Lyceum excavation site in Athens, or a page of the Aldine Greek Aristotle (Venice, 1495–98). |
| `galileo-dialogo-1632-frontispiece.jpg` | Frontispiece of Galileo's *Dialogo* (1632) — the three philosophers |
| `alexander-mosaic-pompeii.jpg` | The Alexander Mosaic, House of the Faun, Pompeii, c. 100 BC (Naples Archaeological Museum) — Alexander charging at Darius; full mosaic or the Alexander detail |

Attribution notes: the bust and mosaic photographs are museum photography of
public-domain objects — credit the photographer where Commons names one. The
lunar-eclipse composite is the one item likely to be a modern copyrighted
photograph; prefer a NASA/APOD public-domain image or a Commons CC file and
credit it.

Already embedded: Kepler's 1596 nested-solids engraving (`keplers-nested-solids.png`,
shared with the Tycho lesson — captioned honestly as Kepler's drawing of Plato's shapes).

## Not embedded (kept for reference only)

These files sit in this folder but are deliberately **not** used in any lesson:

- `Lute_Tieffenbrucker_Padua_Met_1989.13.jpg` (Met open access, CC0): a real Padua
  lute of the late 1500s, but the photograph shows only the back, and the pegbox
  looks like a later alteration. The Caravaggio shows a lute being played instead.

- `lunar-eclipses.webp` — stock composite; the shadow edges do not run in one
  consistent direction, so it cannot carry the round-shadow claim
- `partial-lunar-eclipse.jpg` — signed, copyrighted astrophotograph, and half the
  frame is deliberately blown out (replaced by `partial-lunar-eclipse-nasa.jpg`)
- `pacioli-polyhedra.jpg` — labelled *Ycocedron Abscisus Vacuus*: the truncated
  icosahedron, an Archimedean solid, **not** one of Plato's five
- `Part-of-a-Roman-mosaic...webp` supersedes `roman-marine-mosaic.jpeg` (larger,
  and the filename carries the full findspot)
- `David_and_studio,_...The_Death_of_Socrates,_after_1787.jpg` — workshop version;
  replaced by `The_Death_of_Socrates.jpg`, the Metropolitan Museum original

- `obelisk.jpg` — 19th-c. engraving, stock-agency watermark (replaced by
  `Obelisk_Hatschepsut.JPG`)
- `papyrus.jpeg` — Rhind papyrus, stock-agency watermark (replaced by
  `Rhind_Mathematical_Papyrus.jpg`)
- `aswan.webp` — modern travel photo, unclear copyright (replaced by the
  *Description de l'Égypte* plate)
- `Point_Venus_Lighthouse...jpg` — lighthouse built 1867, a century after Cook
  (replaced by the Fort Venus engraving)
- `Appearance of Venus.jpeg` — correct 1769 plate but tiny file
  (`black-drop-effect.png` is the better copy, which is embedded)
- `tycho-brahes-drawing-of-the-supernova.jpg` — the watermarked working copy the
  clean `Tycho_Cassiopeia.jpg` scan replaced

  Chapter Seven adds a modern photograph of hydrogen glowing in a discharge tube
  (`Hydrogen_discharge_tube_Pniok.jpg`; Commons `Hydrogen discharge tube cropped.jpg`
  by Heinrich Pniok, **Free Art License**: the credit is printed in the caption and must
  stay). It breaks the period-only rule on purpose, since students need to see the glow;
  the caption says it is modern. A period alternative is the small Meyers (c. 1885)
  engraving of a Geissler tube on a stand, `Meyers b7 s0029 b1.png`, 382 x 215.
- **Spectroscopy lab (spectroscopy2.html):** two images embedded as data URLs in the
  pop-ups over the induction coil and cells. `Ruhmkorff_coil_photo_Rama.jpg` is a
  museum photograph of a 19th-century Ruhmkorff coil (Commons `Ruhmkorff induction
  coil-MHS 75-P5200134-black.jpg`, photo by Rama, **CC BY-SA 3.0 FR**: the credit is
  printed in the pop-up and must stay). `Bunsen_cell_Figuier.png` is the engraving of a
  single Bunsen cell from Louis Figuier, *Les Merveilles de la science*, vol. 1 (Commons
  `T1- d696 - Fig. 367. — Couple de la pile de Bunsen.png`, public domain). The coil
  caption says only "a museum collection", since the Commons record does not name the
  museum (the accession number MHS 75 suggests Geneva's Musée d'histoire des sciences).

- **Franck–Hertz lab (franck_hertz.html):** three photographs embedded as data URLs.
  `James_Franck_Nobel_1925.jpg` and `Gustav_Hertz_Nobel_1925.jpg` are the Nobel
  Foundation portraits (Commons `James Franck 1925.jpg`, `Gustav Hertz.jpg`; public
  domain; AIP credits the Hertz photo to AB Lagrelius & Westphal).
  `Berlin_physicists_chemists_1920.jpg` is the 1920 group photograph (Commons `Berliner
  Physiker u Chemiker 1920.jpg`, unknown photographer, public domain). Caption checks:
  Commons lists the back row left to right as Grotrian, Westphal, von Baeyer,
  Pringsheim, Hertz, and the front row as Sponer, Einstein, Ingrid Franck, James Franck,
  Meitner, Haber, Hahn; the image matches (Hertz far right at the back, bald; Franck in
  the centre of the front row with a buttonhole flower).
- **Franck–Hertz lab, real-tube photos** (embedded as data URLs, resized/cropped):
  `Franck_Hertz_mercury_tube_Easchiff.jpg` (Commons `FranckHertzHgTube.jpg`, by Easchiff,
  CC BY-SA 3.0; a 3B Scientific teaching tube with C, G, A labelled) and
  `Franck_Hertz_glowing_layers_Kirsch.jpg` (Commons `Franck-Hertz-Versuch durchgeführt an der
  Hebbelschule Kiel.jpg`, by Benno Kirsch, CC0; cropped to the glowing layers and cathode).
  No freely licensed photo of the original 1914 tube was found.
- **Stern–Gerlach lab (stern_gerlach.html):** four images embedded as data URLs (resized).
  `Otto_Stern_ETH_c1940.jpg` (Commons `ETH-BIB-Stern, Otto (1888-1969)-Portrait-Portr 03534.tif`,
  ETH Library, photographer unknown, public domain); `Otto_Stern_cigar_laboratory_AIP.jpg`
  (Commons `Otto Stern smoking a cigar while in laboratory.jpg`, AIP Emilio Segrè Visual Archives,
  Segrè Collection, CC BY 4.0; converted to grayscale); `Stern_Gerlach_plaque_Frankfurt_Behnsen.jpg`
  (Commons `FFM Physikalischer Verein Stern-Gerlach-Tafel.jpg`, by Frank Behnsen, CC BY-SA 3.0),
  used whole and also cropped to the Gerlach relief, since no freely licensed photograph of
  Gerlach was found. The 1922 postcard to Bohr is not reproduced; the lab redraws it from the
  student's own plates.
- **Hubble lab (hubble.html):** seven images embedded as data URLs (resized, grayscale).
  `Edwin_Hubble_Hagemeyer_1931.jpg` (Commons `Studio portrait photograph of Edwin Powell Hubble.JPG`,
  Johan Hagemeyer 1931, Huntington Library, public domain); `Hubble_at_100-inch_NOIRLab.jpg`
  (Commons `Hubble at 100-inch (19950424 cd3 07-CC).jpg`, International Gemini Observatory/NOIRLab/NSF/AURA,
  CC BY 4.0); `Hubble_VAR_plate_M31_1923_opo1115d.jpg` (Commons `Snapshots of the star that changed the
  Universe (opo1115d).jpg`, NASA, ESA and the Hubble Heritage Team, CC BY 4.0; cropped to Hubble's
  plate H335H, credited on the plate to Carnegie Observatories); `Hubble_1929_velocity_distance.png`
  (Commons `Edwin Hubble velocity-distance relation 1929.png`, PNAS 1929, public domain);
  `Vesto_Slipher_c1905.jpg` (Commons, AIP, public domain); `Georges_Lemaitre_1933.jpg` (Commons
  `Lemaitre.jpg`, Caltech 1933, public domain); `Henrietta_Leavitt_c1898.jpg` (Commons
  `Leavitt aavso.jpg`, unknown photographer about 1898, public domain). No freely licensed photograph of Milton Humason was
  found, so he appears in text only.
