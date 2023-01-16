The SN76489 is a programmable sound generator chip from Texas Instruments that was used to generate music and sound effects in game consoles, arcade games, and home computers. It was originally designed to be used in the TI-99/4 computer. The chip has three tone generators and one noise generator. The frequency of the square waves produced by the tone generators is determined by the external clock and a 10-bit value provided in a control register for that channel. The noise generator produces pseudorandom noise. The chip has a range of frequencies from 122 Hz to 125 kHz, and it was competing with the similar General Instrument AY-3-8910 chip.

## snippet of Arduino code that demonstrates how you might send it a byte:
```
void SendByte(byte b)
{
 digitalWrite(PIN_D0, (b&1)?HIGH:LOW);
 digitalWrite(PIN_D1, (b&2)?HIGH:LOW);
 digitalWrite(PIN_D2, (b&4)?HIGH:LOW);
 digitalWrite(PIN_D3, (b&8)?HIGH:LOW);
 digitalWrite(PIN_D4, (b&16)?HIGH:LOW);
 digitalWrite(PIN_D5, (b&32)?HIGH:LOW);
 digitalWrite(PIN_D6, (b&64)?HIGH:LOW);
 digitalWrite(PIN_D7, (b&128)?HIGH:LOW);
 digitalWrite(PIN_NotWE, HIGH);
 digitalWrite(PIN_NotWE, LOW);
 digitalWrite(PIN_NotWE, HIGH);
}
```

## convert to code 
`sb.code`
- sudo
- forth




## Ref
- https://en.wikipedia.org/wiki/VGM_(file_format)
- https://arduinoplusplus.wordpress.com/2019/10/05/making-noise-with-a-sn76489-digital-sound-generator-part-1/
- https://arduinoplusplus.wordpress.com/2019/10/05/making-noise-with-a-sn76489-digital-sound-generator-part-1/  and and 3

