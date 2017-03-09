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

## CasparCG Client

It's a funny beast, a mixture of direct commands to server and some level of automation.

Things you can't do:

  - Loop a group
  - Make non-media items (e.g. video or audio clips) part of an autoplaying group. Well, you can, but they'll play immediately, and not after previous media has finished.

As a result, it will be easiest to move all GFX sequencing into the templates themselves, rather than rely on CasparCG Client's ability to sequence events.

Learn the Fn key shortcuts as they're the only way to issue playout commands.

### Play, Stop, Next

Much of the terminology is confusing. TODO.

## Writing templates

  - The engine isn't current, and most CSS3 properties need `-webkit-` prefix.
  - You can't use default function arguments such as `function a(b=0) { ...`


