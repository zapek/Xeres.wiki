## Requirements

- Java 25 (see [[Java]])

## Terminal

If you want to quickly run the latest version

- [[Command line]]

## Integrated Development Environment

If you plan to check the code and possibly work on it

- [[IntelliJ Community Edition]]
- [[IntelliJ IDEA Ultimate]]
- [[Eclipse]]
- [[VS Code]]
- [[NetBeans]]

## Possible errors

If you get the following:

```
- Build file 'build.gradle': line 32: failed to compute value with custom source 'org.gradle.api.internal.provider.sources.process.ProcessOutputValueSource' (output of the external process 'git') with org.gradle.process.ProcessExecutionException: Process 'command 'git'' finished with non-zero exit value 128
```
then make sure you have the tags in your repository (unlikely if you did a fork on GitHub). If not, fix it with the following:

- add the official Xeres git repository as upstream: `git remote add upstream https://github.com/zapek/Xeres.git`
- fetch the upstream tags: `git fetch upstream --tags`
- push the tags to your repository: `git push origin --tags`

