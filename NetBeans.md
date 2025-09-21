1. Install a JDK of the correct Java version (https://adoptium.net/download). Don't forget to set the JavaSoft registry in the Installer.
2. Download NetBeans from https://netbeans.apache.org/
3. Install using default options unless you know what you're doing
4. Run NetBeans and select _Team / Git / Clone_
5. Put https://github.com/zapek/Xeres.git as the repository URL, then select _Next_
6. Make sure the `master` branch is selected and press _Next_, then _Finish_
7. After the cloning is done, click on _Open Project..._
8. Select `Xeres` in the list, then click on _Open_
9. Click on _Resolve Problems..._, click on _Resolve..._ (this is NetBeans' way of running Gradle...)
10. On the left panel, in `Projects`, select _Sub Projects / app_, then below on the Navigator, double click on _Application / bootRun_