# Bad Temper ZMK Config — senza dongle

![Mappa dei tasti con tutti i layer e le combo](keymap_img/temper_mappa.png)

Config ZMK per la [Bad Temper](https://github.com/essFitt/Bad-Temper) che funziona come la mia Hillside
([zmk-config-hshs](https://github.com/3elle2o/zmk-config-hshs)), ma **senza dongle**:
la metà **sinistra** si collega al PC, la destra si collega alla sinistra.

## Da dove viene
- `config/temper.keymap` è la keymap della Hillside (`hshs46.keymap`) riportata sui 36 tasti della Temper:
  stessi layer, comportamenti, macro e combo.
- Griglia 3x5: le colonne esterne del mignolo della Hillside non ci sono (erano vuote, tranne F2 e F4 nel layer SIMBOLI, spostati come sotto).
- Pollici sinistri Temper (esterno → interno): `Win` · `Ctrl` · `schiftnum`.
- Pollici destri Temper (interno → esterno): `sl 3` (simboli) · `caps_word` · `Alt`.
- Rispetto alla Hillside: `Tab` nell'angolo in alto a sinistra e `nav_word` (frecce) nell'angolo in alto a destra del layer base.
- Layer SIMBOLI: `F2` nell'angolo basso sinistro, `F4` nell'angolo alto destro (sulla Hillside erano nelle colonne esterne).
- In più rispetto alla Hillside (servono senza dongle), nel layer SIMBOLI: `BT_CLR` (cancella associazione) in alto a sinistra,
  `BT_SEL 0/1/2` (dispositivi 1-2-3) in alto a destra, `OUT_TOG` (passa tra cavo USB e Bluetooth) sotto `BT_CLR`.
- Stessa versione di ZMK (`main`) e stessi moduli della Hillside (urob `zmk-auto-layer`, `zmk-leader-key`).

## Installazione
1. Scarica il firmware dalla scheda **Actions** di GitHub (ultima build del ramo `main`).
2. Su **entrambe** le metà flasha prima `settings_reset`, poi il firmware della metà giusta
   (`temper_left` a sinistra, `temper_right` a destra).
3. Accendi le due metà insieme, poi associa al PC la tastiera **Temper** (è la metà sinistra).
