# Minerva 20B su UniNuvola

Immagine per usare [MinervaE-20B-A3B-Instruct](https://huggingface.co/sapienzanlp/MinervaE-20B-A3B-Instruct)
(Sapienza NLP, licenza Apache 2.0) a precisione piena su UniNuvola. L'immagine contiene solo il programma:
i pesi (41 GB) vengono scaricati da soli al primo uso.

## Avvio

1. Attivare la VPN di Ateneo e aprire https://compute.uninuvola.unipg.it/hub/spawn
2. Nel campo dell'immagine scrivere `ghcr.io/labemore/minerva20b-uninuvola:main`.
3. Scegliere 16 core, 64 GB di memoria e 1 GPU. La prima volta l'avvio può richiedere circa 5 minuti.

## Uso

- **Notebook:** nel terminale `cp /opt/minerva/minerva.ipynb ~/`, poi aprirlo con il kernel "Minerva 20B".
- **Terminale:** `minerva "La tua domanda"`
- **Codice:** `from minerva import Minerva; m = Minerva(); print(m.chiedi("Ciao!"))`

## Pesi

Al primo uso i pesi finiscono in `~/minerva/model`, nello spazio personale, e ci restano.
Se il download si interrompe, basta ripetere il comando. Per scaricarli in anticipo: `minerva-scarica`.
Per liberare spazio, cancellare quella cartella.

Se esiste la cartella comune `~/uniapps/minerva/model`, viene usata quella.
Per indicarne un'altra: variabile `MINERVA_MODEL`.

## Da sapere

- Velocità misurata su una NVIDIA A30 da 24 GB: circa 8-9 token al secondo.
- Dopo il primo download, il modello si carica in circa 1 minuto.
- Testo massimo, domanda e risposta comprese: 65.536 token.
- Ogni utente occupa una GPU intera. A fine lavoro: File → Hub Control Panel → Stop My Server.
- Il modello può sbagliare e riprodurre stereotipi: i risultati vanno verificati, e per usi
  di ricerca (per esempio il riconoscimento delle emozioni) va valutato su dati annotati.
- UniNuvola non fa backup: scaricare i propri risultati.

## Autrice e licenza

Immagine creata da Valentina Franzoni, EMORE Lab, Università degli Studi di Perugia.

La ricetta e il programma sono distribuiti con licenza [Apache 2.0](LICENSE), la stessa di Minerva.
Il modello è di Sapienza NLP, che non ha partecipato a questa immagine. Il software di terzi
incluso (immagine di base UniNuvola, PyTorch, librerie NVIDIA e altre) mantiene le proprie licenze.

Per citare Minerva 20B: Moroni et al., "MinervaE-20B-A3B: Training an Open-Data Multilingual MoE
with Two Pivot Languages", 2026, https://huggingface.co/papers/2612.27322
