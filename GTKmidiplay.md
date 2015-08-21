## GTKmidiplay
![GTKmidiplay icon](https://github.com/ThomasTheSpaceFox/GTKtools/blob/master/GTKmidiplay/icon48.png?raw=true)

plays all midi files in the chosen directory.

**instructions:**

**1:** enter the path of the DIRECTORY in the form: `/this/is/an/example/` NOT /this/is/an/example (note the missing slash)*

**2:** change terminal emulator (if desired) (to change the default terminal emulator in GTKtools use the settings utility)

**3:** enter midi player/synthesizer  (such as `timidity`) saved automatically *

**4:** enter any additional options to send to the chosen midi player/synthesizer *

**5:** click "OK" to play all midi files in the chosen directory

*saved automatically when you click "OK"


# Troubleshooting
**1.** **DEBUG0.txt** debugging info, including the midi player/synthesizer output is written to `/root/GTKtools/GTKmidiplay/DEBUG0.txt`
any errors related to the midi player/synthesizer can be found there.

**2.** if no files are found in the chosen directory with the extension .mid (i.e. wrong path, directory entered wrong, no .mid files are in the chosen directory) then no output will be found in DEBUG0.txt nor will any midi files play.
