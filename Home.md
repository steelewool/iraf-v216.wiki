Welcome to the iraf-v216 wiki!

This is my first whack at using the Wiki option in github.

After a 5 year pause I'm back to trying to make IRAF work on a Raspberry Pi 4.

Using the following set of commands I was able, on March 6, 2022 to get this to compile and run the test programs. The commands and
output:

  `510  ./install'

  '511  echo $PATH`

  `512  make linux`

  `513  make sysgen 2>&1 |tee build.log`

  `515  ./test/run_tests`

./test/run_tests 

ecl.e: README.md 

ecl.e: files.md ......

ecl.e: images.imcoords.md ...........

ecl.e: images.imfilter.md ..............

ecl.e: images.imfit.md ...

ecl.e: images.imgeom.md ........

ecl.e: images.immatch.md ..

ecl.e: lists.md .......

ecl.e: noao.astutil.md ........

ecl.e: noao.digiphot.photcal.md .

ecl.e: numerical-recipes.md ..........

ecl.e: programming.md ............

ecl.e: test-syntax.md ...xsa

ecl.e: testproc.md .........................

ecl.e: utilities.nttools.md ..............

Test summary:     124 passed
      2 skipped
      1 xfailed

