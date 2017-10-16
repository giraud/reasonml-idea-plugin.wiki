# How to build the plugin

1. clone the plugin project
1. install the plugin prerequisites (from [intellij documentation](http://www.jetbrains.org/intellij/sdk/docs/tutorials/custom_language_support/prerequisites.html))
   1. `git clone https://github.com/JetBrains/intellij-community.git`
   1. install grammar-kit and psiviewer plugins
   1. configure an IntelliJ Platform SDK
   1. attach the Community Edition source files to the SDK
1. Set project sdk to intellij platform sdk
1. Add 2 new libraries from maven: in the search dialog, use `com.fasterxml.jackson.core:jackson-databind:2.9.2` and `io.reactivex.rxjava2:rxjava:2.1.5`