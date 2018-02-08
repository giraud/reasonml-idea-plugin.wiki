# How to build the plugin

## Prepare your environment

1. install the plugin prerequisites (from [intellij documentation](http://www.jetbrains.org/intellij/sdk/docs/tutorials/custom_language_support/prerequisites.html))
   1. `git clone https://github.com/JetBrains/intellij-community.git`
   1. install grammar-kit and psiviewer plugins
   1. configure an IntelliJ Platform SDK
   1. attach the Community Edition source files to the SDK
1. Set project sdk to intellij platform sdk

## Import

1. clone the plugin project
1. import project from external model, choose gradle
1. select ```use gradle 'wrapper' task configuration``` for easier setup
