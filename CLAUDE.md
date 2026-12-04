# Arbeitsweise für Shaida / AURA

- Fertige, freigegebene Dateien (v. a. Videos/Reels) ohne Rückfrage direkt als Download-Link liefern.
  Weg: Datei per Higgsfield `media_upload` (PUT mit curl) hochladen, `media_confirm` aufrufen und die
  `d2ol7oe51mr4n9.cloudfront.net/...`-URL als Download-Link schicken. Videos vorher unkomprimiert
  zippen (`zip -0`) und als .zip hochladen – nur so lädt das Handy die Datei herunter, statt sie abzuspielen. Der Drive-Konnektor schafft nur ≤10 MB.
- Rohmaterial liegt im Drive-Ordner „Aura Reels Sub“ (ID 1kUkODTa0MG8xpwJlvWt3yB0k1UrAeRR3, per Link
  freigegeben) – Dateien mit `gdown <file-id>` herunterladen.
- Reel-Stil: 1080×1920, oben/unten geteilt, bei längeren Passagen Vollbild der sprechenden Person,
  Untertitel Inter Bold weiss mit weichem Schatten mittig, „AURA“ in Bodoni Moda; Schweizer Schreibweise (ss statt ß).
- Instagram-Account der Marke: @aura_switzerland.
