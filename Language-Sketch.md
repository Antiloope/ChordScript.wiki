# ChordScript sketch

## Sounds definition
* ### Sample (wav)
```
sound a = sample(bass);
sound b = sample("myGuitarSample.wav");
```

* ### Pre-defined function
```
sound c = squared;
```

* ### Function defined by user
```
sound c = myFunction;
```

## Sound modifications

* ### Envelope
```
a.decay(ratio).sustain(ratio);
```
* ### Filters
```
b.lowpassfiler(order,fc);
```
* ### Effects
```
b.reverb(hall);
```
* ### Apply your own effects!
```
b.effect((argv)myEffect);
```

## Notes nomenclature
```
1 whole = W
2 half = H
3 = 1+2 dotted whole
4 quarter = Q
..
6 = 2+4 dotted half
..
8 eighth = E
..
12 = 4+8 dotted quarter
..
16 sixteenth = S
32 thirty second = TS
64 sixty fourth = SF

.3 triplet
```
## Playing music

* ### A sound could play a loop
```
a.loop(
    ([S],4),
    ([C],4),
    ([S],4),
    ([C],4)
);
```

* ### Or a sequence of notes only once
```
a.play(
    ([A3,C3,E3,G3],6),
    ([S],2),
    ([D3],4)
);
```

* ### Stopping music
```
a.stop(); # This functionality has sense in live coding
```

## Grouping of sounds
Grouping is useful for setting parameters for several sounds at once
```
group myGroup = [a,b,snare,kick];

myGroup.bpm(110);
myGroup.reverb(hall);

```

### Single sections could be grouped in a `part` to use it later
```
part verse = [
    ([A3,C3,E2],Q),
    ([G3,D3,B3],Q),
    ([C3,E3,G3],Q),
    ([C3,E3,G3],E+TS), #This is the way to make a ligature of notes
    ([S],S+TS) # The same way for silences
];

part chorus = [
  ([F#3,B3,D#2],4).envelope([0.0,0.0],[0.2,1.0],[0.5,0.8],[0.7,0.4],[1.0,0.4]),
  ([G3,D3,B3],4).envelope(function), #Same as applying an LFO
  ([C3,E3,G3],4).attack(0.3).release(1.0),
  ([C3,E3,G3],4)
];
```
### Then, parts could be combined and/or played
```
part mySong = [verse * 2, chorus, verse];
a.play(song);
```
## Data types

 - sample
 - string
 - sound
 - real
 - number
 - argument ()
 - group
 - function
 - boolean
 - buffer

## Statements
 - if (else)
 - for
 - break
 - return

## Operators
 - Arithmetical `+ - * / `
 - Assignation `=`
 - Boolean `== < <= > >= != | & `
