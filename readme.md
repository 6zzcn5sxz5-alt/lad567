Challenge 5: Toy Theremin

Description

The Toy Theremin is a sound-generating circuit that changes pitch depending on light intensity. It uses a 555 timer in astable mode to generate a continuous oscillating signal.

Key Components

555 Timer 

Resistors (1K, 10K) 

Capacitor (100 nF) 

Potentiometer (10K) 

LDR (Light Dependent Resistor) 

Buzzer / Speaker 

How It Works

The 555 timer generates a square wave signal. 

The frequency of this signal determines the pitch of the sound. 

A voltage divider controls the timing of the oscillation. 

The LDR changes resistance based on light, which alters the frequency. 

As shown in the slides (pages 3–13), moving your hand closer changes light exposure, which changes the sound frequency.

Result

A continuous tone is produced. 

Pitch changes when light conditions change (hand movement). 

Challenge 6: Toy Piano

Description

The Toy Piano extends the previous circuit by adding push buttons to simulate piano keys, each producing a different tone.

Key Components

555 Timer (astable mode) 

Resistors (1K each key) 

Capacitor (1 µF) 

Potentiometer (10K) 

Push buttons 

Buzzer 

How It Works

The base circuit is the same as the astable 555 timer oscillator. 

Each button adds different resistance into the circuit. 

Different resistances result in different output frequencies (notes). 

According to pages 20–23 of the slides:

Pressing a button connects a resistor path to the circuit. 

More resistors → higher total resistance → different pitch. 

Result

Sound is only produced when a button is pressed. 

Each button generates a unique tone (like piano keys).

Challenge 7: Atari Punk Console

Description

The Atari Punk Console (APC) is a simple sound synthesizer using two 555 timers.

Key Components

Two 555 Timers 

Resistors (10K, others) 

Potentiometers (100K) 

Capacitors (100 nF) 

Buzzer 

How It Works

First 555 timer (astable mode): generates a continuous frequency. 

Second 555 timer (monostable mode): shapes the signal into audible tones. 

Two potentiometers control different aspects of the sound: One controls frequency 

One controls pulse width / tone texture 

As explained in pages 25–34:

The interaction between the two timers creates complex, retro-style sounds. 

Result

Produces “lo-fi” electronic sounds similar to old video games. 

Adjustable sound using two knobs (potentiometers).

