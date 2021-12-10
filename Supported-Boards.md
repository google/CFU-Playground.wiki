## Arty A7 35T/100T

The first and still best supported board.   There's plenty of fabric for your CFU and plenty of memory for your software.
Because the 35T is the default board, you don't need to specify `TARGET`:

```
cd proj/proj_template
make prog
make load
```


## ULX3S

## OrangeCrab

You need to hold the button down when you plug it in to put it in loading mode.



## Fomu

It took a bit of hacking to get CFU Playground to fit onto Fomu.   [The full story is here.](https://github.com/google/CFU-Playground/blob/main/proj/kws_micro_accel/DESIGN.md).

Of the real accelerators, only `kws_micro_accel` fits.   If you want to try CFU Playground on Fomu, do this:

```
# make sure your Fomu is ready for bootloading; power cycle if necessary
cd proj/kws_micro_accel
make TARGET=kosagi_fomu TTY=/dev/ttyACM0 clean prog load
```

You can also run `proj/proj_template` or `proj/proj_template_v`, which have trivial (and unused) CFUs.


## iCEBreaker

iCEBreaker also uses the "Fomu" RISC-V variant.  It is limited as to what projects and models that it can run, same as Fomu above.

Often you will need to hit \<enter\> to see the interactive menu.

