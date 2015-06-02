# Welcome to the FastLED_VU-Meter wiki!

## An Arduino UNO shall read the stereo signal of a home stereo system.

### MSGEQ7 Seven Band Equalizer 
Datasheet: https://www.sparkfun.com/datasheets/Components/General/MSGEQ7.pdf

The seven band graphic equalizer IC is a CMOS chip that divides the audio spectrum into seven bands, 63Hz, 160Hz, 400Hz, 1kHz, 2.5kHz, 6.25kHz and 16kHz. The seven frequencies are peak detected and multiplexed to the output to provide a DC representation of the amplitude of each band.

![msgeq7 pinout](https://cloud.githubusercontent.com/assets/5471090/7929140/d33c45d4-08fa-11e5-83d0-5c840cf3f884.jpg)
![circuit](https://cloud.githubusercontent.com/assets/5471090/7929187/6b71719e-08fb-11e5-8150-5f2832c59307.jpg)




The MSGEQ7 reads the frequency bands
of only one stereo channel. The schematics
shows how to connect both channels to get
the summed up result of Left and Right.
If Left and Right shall be displayed separately, two MSGEQ7 are needed.
However, Strobe and Reset can be in parallel to save pins (and processing time) on the µController side. 

A PC/Laptop soundcard provides a stereo signal of typical 600 mVpp. With this signal the MSGEQ7 works just fine. Just use a Y-adapter and a 3.5mm male cable.

Connecting the MSGEQ7 to a home stereo system is not so simple. Connecting it to the headphone output switches the main speakers off. Therefore the connection has to be made to the main speaker channels, which provides an output signal of 16 Vpp. 
To the circuit above an additional voltage divider had to be added. Please measure with an oscilloscope the values of your own system.
The necessary values of the stereo pot (Z1) and second Resistor (Z2) can be calculated here:
[http://www.sengpielaudio.com/calculator-voltagedivider.htm](http://www.sengpielaudio.com/calculator-voltagedivider.htm)

A dampening of around 29dB (= 95%) is needed and Z1 with 1 KOhm (had this stereo pot available) and Z2 with 39 Ohm was selected. Testing the circuit with 12V DC made with a little column of smoke an error obvious. Although the speaker signal would never be a DC (otherwise the same smoke would come out of your speakers), around 6 Watts were literally burned over the resistor. Anything that is parasitically taken from speaker signals should be high impedance. 
The right values were a 100KOhm stereo pot and two 3.9KOhm resistors.

Connecting it to the µController there were different levels between Left and Right channel. This could be compensated in the software but the circuit should compensate this at the source.
Reason was that the stereo pot (Piher) showed different values on each channel

![](https://cloud.githubusercontent.com/assets/5471090/7929290/7709dd06-08fc-11e5-9e82-c3fac93a4d37.jpg)

Two additional Trimmer Pots (Cermet) in series to Z1 did the trick. Please observe that these pots have to be inserted before the Z2 Resistors. Placing them behind the 22K resistor of the MSGEQ7 input (pin 5) has no effect.
Now the circuit can be balanced properly.
![](https://cloud.githubusercontent.com/assets/5471090/7929198/8511392c-08fb-11e5-9526-d98cae3be1a5.jpg)

## Layout of the components on a strip board

![](https://cloud.githubusercontent.com/assets/5471090/7929216/a7c84988-08fb-11e5-9421-ae07ec268ae1.jpg)

## Hardware

![](https://cloud.githubusercontent.com/assets/5471090/7929420/049d9eea-08fe-11e5-8805-2a4b4f04ceb2.jpg)


## Arduino Part

A Dotstar Strip from Adafruit with 144 LEDs /m shall virtually divided in the middle and the sound levels for left and right channel shall propagate to the outside, just like a VU-meter. 
The MSGEQ7 reading part was taken from
[http://tronixstuff.com/2013/01/31/tutorial-arduino-and-the-msgeq7-spectrum-analyzer/](http://tronixstuff.com/2013/01/31/tutorial-arduino-and-the-msgeq7-spectrum-analyzer/)

[The complete Arduino code can be retrieved here](https://gist.github.com/GyroGearloose/27fee187047758c767aa)

### A short walk-through the sketch:

## Read the analog values on A0 and A1

`void readMSGEQ7()              // Function to read 7 band equalizers`

`{`

 `digitalWrite(res, HIGH);`

 `digitalWrite(res, LOW);`

 `for(band=0; band <7; band++)`

 `{`

 `digitalWrite(strobe,LOW);     // strobe pin on the shield - kicks the IC up to the next band `

 `delayMicroseconds(30); `

 `left[band]  = analogRead(0);  // store left band reading`

 `right[band] = analogRead(1);  // ... and the right`

 `digitalWrite(strobe,HIGH); `

 `}`

`}`

### In the loop the values are read and then summed up:

`void loop() {`

  `readMSGEQ7();`

  `for (band = 0; band < 7; band++)`

 `{`

`LEFT = (left[0] + left[1] + left[2] + left[3] + left[4] + left[5] + left[6]);`

`RIGHT = (right[0] + right[1] + right[2] + right[3] + right[4] + right[5] + right[6]);`

`BASS = (left[0] + left[1] + right[0] + right[1])/5;`

`MID  = (left[2] + left[3] + right[2] + right[3]);`

`TREM = (left[4] + left[5] + right[4] + right[5]);`


### Then the values are converted in 0..255 and constrained

`LEFT  = constrain(map(LEFT,  500, 3800,  73, 144), 73, 144);`

`RIGHT = constrain(map(RIGHT, 500, 3800,  70,   1),  1,  70);`

`BASS  = constrain(map(BASS,    0,  350, 255,   0),  0, 255);`

`MID   = constrain(map(MID,   400, 1200,   0, 255),  0, 255);`

`TREM  = constrain(map(TREM,  500, 1600,   0, 255),  0, 255);`


### And finally the values are displayed on the stripe

`FastLED.clear();`

`for (int L = 73; L <= LEFT; L++) {`

`left_array[L] = left_array[L+1];`

`//leds [L] = CRGB(LEFT, BASS, 0);`

`leds [L] = CHSV(TREM, 187, BASS);`

`}`


`for (int R = 70; R >= RIGHT; R--) {`

`//leds [R] = CHSV(BASS, 187, 128 );`

`leds [R] = CHSV(TREM, 187, BASS );`

`}`

`LEDS.show();`

## For the desired effects please feel free to play with the values….
