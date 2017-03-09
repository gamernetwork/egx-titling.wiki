A configuration:

```
TODO
```

To make it find system fonts

```
export FONTCONFIG=/etc/fonts/
```

To load template rezzed/slides.html on channel 1 layer 10 and auto-play (by calling `play()` in template)

```
CG 1 ADD 10 rezzed/SLIDES 1
```

To call a method:

```
CALL 1-10 "startSchedule()"
```

## Writing templates

  - The engine isn't current, and most CSS3 properties need `-webkit-` prefix.
