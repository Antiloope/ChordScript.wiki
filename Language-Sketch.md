# ChordScript sketch

## First, sounds are defined
* ### Could be a sample (wav)
```
a = sample(bass)
b = sample('myGuitarSample.wav')
```

* ### Or a function defined by user
```
c = myFunction
```

## Sound modifications

```
# Your sounds could be modified with effects, envelopes, filters, etc

a.decay(ratio).sustain(ratio)
b.lowpassfiler(order,fc)
```

## Grouping of sounds

```
myGroup = group([a,b,snare,kick])

# Grouping is useful for setting parameters for several sounds at once

myGroup.bpm(110)
myGroup.reverb(hall)

```

## Setting what to do

* ### A sound could play a loop
```
a.loop(
    {<S>,4},{<>,4},{<S>,4},{<>,4}
)
```

* ### Or a sequence of notes only once
```
a.play(
    {<A3,C3,E3,G3>,6},
    {<S>,2},
    {<D3>,4}
)
```

### Single parts could be grouped in a `part` to use it later
```
part verse = [
    {<A3,C3,E2>,Q},
    {<G3,D3,B3>,Q},
    {<C3,E3,G3>,Q},
    {<C3,E3,G3>,E+TS}, #This is the way to make a ligature of notes
    {<S>,S+TS} # The same way for silences
]
```
### At the same time, parts could be joined in a `musicSheet`
```
musicSheet mySong = [verse * 2, chorus, verse]
a.play(song)
```