When you're working on giter8 locally you probably want to try out your changes before you open a pull request. This is how you do it. 

## Installing local version

- Change `g8version` in `project/build.scala` by adding `"-SNAPSHOT"`. 
- Run `publish-local` from sbt.
- From a shell session run `cs --local foundweekends/giter8/0.5.0-SNAPSHOT`. Use the version number you just wrote in `build.scala`

## To refresh:

- `publish-local` from sbt again. 
- From a shell session run `cs --clean-boot`.

## To get back to normal version:

- From a shell session run `cs foundweekends/g8`