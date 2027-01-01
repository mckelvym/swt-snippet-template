# SWT Snippet Template

## About

Eclipse plug-in project with an empty SWT shell, as a starting point for SWT snippets.

## Context

[`Snippet.java`](src/snippet_template/Snippet.java) opens an empty window with the title "Snippet" and a size of 500 × 150 pixels. It runs the SWT event loop until you close the window. [`Activator.java`](src/snippet_template/Activator.java) is the plug-in activator from the plug-in project wizard.

## Run the snippet on macOS

These steps use macOS on Apple silicon and the SWT library of the latest [Eclipse platform](https://download.eclipse.org/eclipse/downloads/) release. Do all the steps in the same terminal window.

1. Clone the repository:

   ```sh
   git clone https://github.com/mckelvym/swt-snippet-template.git
   cd swt-snippet-template
   ```

2. Find the name of the latest Eclipse release:

   ```sh
   ECLIPSE_BUILD=$(curl -s https://download.eclipse.org/eclipse/downloads/data.json | grep -oE 'R-[0-9.]+-[0-9]{12}' | head -1)
   ECLIPSE_VERSION=$(echo "$ECLIPSE_BUILD" | cut -d- -f2)
   echo "$ECLIPSE_BUILD"
   ```

3. Download the SWT library for macOS and extract it:

   ```sh
   curl -L -o swt.zip "https://download.eclipse.org/eclipse/downloads/drops4/$ECLIPSE_BUILD/swt-$ECLIPSE_VERSION-cocoa-macosx-aarch64.zip"
   mkdir -p swt
   unzip -o -q swt.zip swt.jar -d swt
   ```

4. Compile the snippet:

   ```sh
   javac -d bin -cp swt/swt.jar src/snippet_template/Snippet.java
   ```

   You must have a JDK for the Java version that the SWT release needs. SWT 4.42 needs Java 21 or later.

5. Start the snippet:

   ```sh
   java -XstartOnFirstThread -cp bin:swt/swt.jar snippet_template.Snippet
   ```

   On macOS, SWT must run on the first thread, so use the option `-XstartOnFirstThread`.

These steps were tested on macOS 26.7 with SWT 4.42 and Temurin JDK 25.0.5.

## Credits

- The activator is from the Eclipse plug-in project wizard.
