# Teensy MP3 Remote

App web per comandare il **Teensy MP3 Player** (Teensy 4.1 + Audio Board) da un telefono Android collegato via USB.

**Apri l'app:** https://daniele-v.github.io/teensy-mp3-remote/

- Funziona in **Chrome su Android** tramite Web MIDI. Al primo avvio Chrome chiede il permesso di usare i dispositivi MIDI.
- Il Teensy deve essere compilato con *USB Type* **Serial + MIDI + Audio** e collegato al telefono con un cavo USB-C OTG.
- Schede: riproduzione e spettro, libreria della SD, EQ e opzioni, **rete** (Ethernet, stream VBAN, microfono del secondo Teensy, ducking) e **console** per inviare qualunque comando e leggerne la risposta.
- Protocollo: messaggi SysEx `F0 7D 54 <testo ASCII> F7`. Il telefono invia comandi testuali (`v 60`, `play 3`, `src usb`…), il Teensy risponde con oggetti JSON.
