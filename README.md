# GRIDS_Arduino_port
MI Grids drum sequencer vibe-ported to arduino IDE


// GRIDS_Arduino_port: Mutable Instruments Grids on an Arduino Nano
// Tested on MIAW GRIS board.
// (ATmega328P @ 16 MHz, upload with "Old Bootloader").
//
// A port of grids/grids.cc keeping its structure: a Timer2 interrupt at
// ~8 kHz handles the clock/reset inputs, the tap button, the trigger shift
// register and the LEDs; the main loop scans the pots.
//
// Pin map (from grids/hardware_config.h, "pin compatible" Grids/Gris):
//   D0  : free (original: MIDI in; MIDI is NOT ported here)
//   D1  : clock input      (active-low, as in the original)
//   D2  : reset input      (active-low)
//   D3  : tap / reset button (pressed = low)
//   D4  : clock LED   D5 : HH LED   D6 : SD LED   D7 : BD LED
//   D10 : shift-register latch, D11 : data (MOSI), D13 : shift clock
//   A0..A5 : X, Y, randomness, BD density, SD density, HH density
//   A6  : tempo
//   A7  : free
//
// FLASHING: D0/D1 are the Nano's USB serial pins. Flash with the module
// powered off / nothing patched into the clock jack.
