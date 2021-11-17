# Groovy Capella for Capella:

This addons allows to run [Apache Groovy](http://groovy-lang.org/documentation.html) scripts on Capella. Create Capella elements, Export CSV...

## Installation
Because of [this bug](https://bugs.eclipse.org/bugs/show_bug.cgi?id=453708), you have to install Groovy-Eclipse and Capella-Groovy separately, both via Help->Install new Software, adding new update sites and using the site URLs below:

### Capella 5.x
1. Install Groovy-Eclipse from https://dist.springsource.org/release/GRECLIPSE/3.8.0/e4.16
2. Install Capella-Groovy from https://download.eclipse.org/capella/addons/capella-tools/updates/nightly/felix-v5.0.x/5.0.0.202106110807

### Capella 1.4.1
1. Install Groovy-Eclipse from https://dist.springsource.org/release/GRECLIPSE/e4.12
2. Install Capella-Groovy from https://download.eclipse.org/capella/addons/capella-tools/updates/nightly/felix-v1.4.x/1.4.1.202005141321/

## Start with scripts

You can import the sample scripts using `File > New > Groovy Example Project`.

Those scripts are defined here: [Script samples](https://github.com/eclipse/capella-tools/tree/master/plugins/org.polarsys.capella.groovy.ui/examples/capella.groovy.example/src/capella/groovy/example)

# Other Capella Tools (inactive)

## Capella Resourceset Viewer
A resourceset viewer for Capella.

## Capella Command Recorder
A command recorder tool for Capella.

## Capella OCL Requestor
An OCL interpreter to build requests on Capella models.

## Model2Ecore transformation
An ecore file generator based on Capella data packages.
