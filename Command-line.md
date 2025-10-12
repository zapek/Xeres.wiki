Building with the command line is really easy. You just need to have Java 25 installed then type:

Windows:
```shell
.\gradlew.bat bootRun
```

Linux/MacOS:
```shell
./gradlew bootRun
```

And a user interface to create your profile should show up.

To pass arguments to Xeres, just use the args feature, for example:

	./gradlew bootRun --args="--no-gui --fast-shutdown"

(Use ``--args="--help"`` to know all arguments)