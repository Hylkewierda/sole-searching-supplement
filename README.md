# Sole Searching — supplementary tables

Supplement to the BSc thesis *Sole Searching: Synthetic Blender Data for Object Detection and Re-identification
from a Low Camera Viewpoint* (Hylke Wierda, BSc Artificial Intelligence, University of Amsterdam, December 2026).

[`countable_tables.pdf`](countable_tables.pdf) repeats the detection tables of Appendix C (*All results*) for
**countable** shoes only: at least half visible, recognisable as a shoe in that single frame, at least 20 pixels
tall, and not on a bicycle. Countable labels exist for the four original test sets (Pavement, Garden A1, Garden A2,
Garden B1).

| Table | Content |
|---|---|
| S1 | Sub-question 1a: mAP50 per training source and size |
| S2 | Sub-question 1b: each generator variant minus the Final Pilot |
| S3–S5 | Sub-question 2a: renders + *k* real frames minus *k* real frames alone (Pavement, Garden A, Garden B) |
| S6–S8 | Sub-question 2b: share of renders in 1000 images, minus 0% renders (Pavement, Garden A, Garden B) |

Each cell is the mean mAP50 of five training seeds, with the 95% interval of a two-level bootstrap (seeds and test
frames) below it. [`countable_tables.tex`](countable_tables.tex) is the LaTeX source, generated from the result files
by the thesis's table script.
