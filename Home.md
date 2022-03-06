Welcome to the iraf-v216 wiki!

This is my first whack at using the Wiki option in github.

After a 5 year pause I'm back to trying to make IRAF work on a Raspberry Pi 4.

Using the following set of commands I was able, on March 6, 2022 to get this to compile and run the test programs. The output

`  510  ./install`
  `511  echo $PATH`
  `512  make linux`
  `513  make sysgen 2>&1 |tee build.log`
  `514  ls`
  `515  ./test/run_tests`
