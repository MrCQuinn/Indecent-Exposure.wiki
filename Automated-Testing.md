This game includes some automated testing. To run it, pipe standard out to a text file when running the game (e.g. "IndecentExposure.exe > testResults.txt" and then press d (for "debug") during the start screen. The game will generate a game environment without rendering it, and run some tests. It will then exit.

Things currently checked in the automated test:
* Whether angles are measured correctly
* Whether lines are determined to be in the correct octant
* Whether line of sight works
* Whether collision detection works

If a test fails, it will say what result was unexpected, and print something like "X TEST FAILED!!!". Otherwise it will say the test succeeded.