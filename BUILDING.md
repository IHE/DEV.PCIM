# Building the PCIM documents

The PCIM supplement and change proposals are written in AsciiDoc and built into
HTML and PDF with [Asciidoctor](https://asciidoctor.org/) through a Gradle
build in `.ci/asciidoc-converter`. The Gradle wrapper is checked in, so Gradle
does not need to be installed separately.

## Prerequisites

- **Git**, to clone the repository.
- **A Java Development Kit (JDK), version 17 or later.** The Gradle build and
  AsciidoctorJ run on the JVM. Continuous integration builds with JDK 17. Make
  sure `java -version` works from your terminal, or set `JAVA_HOME` to the JDK.
- **Internet access on the first build.** The Gradle wrapper downloads Gradle
  and the Asciidoctor and diagram dependencies, then caches them for later
  builds.

PlantUML diagrams embedded in the AsciiDoc sources are rendered during the
build by Asciidoctor Diagram; no separate PlantUML installation is needed for
the build.

## Building with the scripts

The scripts at the root of the repository run the Gradle build for you.

macOS and Linux:

```sh
./gen-html.sh
```

Windows: double-click `gen-html.bat`, or run it from Command Prompt or
PowerShell:

```bat
gen-html.bat
```

Despite the name, the scripts produce both HTML and PDF.

## Building with Gradle directly

From the `.ci/asciidoc-converter` directory:

```sh
cd .ci/asciidoc-converter
./gradlew asciidoctor        # macOS and Linux
gradlew.bat asciidoctor      # Windows
```

Or from the root of the repository without changing directory:

```sh
./.ci/asciidoc-converter/gradlew -p .ci/asciidoc-converter asciidoctor
```

Useful options:

- `--rerun-tasks` forces a full rebuild even if Gradle considers the output up
  to date.
- `--info` shows more detail, including Asciidoctor warnings about references.
- `./gradlew tasks --all` lists the available tasks.

## Output

The build writes to the `output` directory at the root of the repository:

- `output/html/` contains the HTML documents, for example
  `output/html/IHE_DEV_Suppl_PCIM.html`.
- `output/pdf/` contains the PDF documents.

The `output` directory is ignored by Git and is not saved in the repository.

## Editor setup

Any text editor can be used to edit the AsciiDoc sources. The work to date has
been done in [Visual Studio Code](https://code.visualstudio.com/) with these
extensions:

| Extension | Publisher | Used for |
|---|---|---|
| [AsciiDoc](https://marketplace.visualstudio.com/items?itemName=asciidoctor.asciidoctor-vscode) | asciidoctor | Syntax highlighting and live preview of `.adoc` files |
| [PlantUML](https://marketplace.visualstudio.com/items?itemName=jebbs.plantuml) | jebbs | Previewing and editing PlantUML diagrams |
| [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) | Ritwick Dey | Serving the built HTML locally with automatic reload |

A typical loop is to edit the `.adoc` source with the AsciiDoc preview open,
run the build, and keep `output/html/IHE_DEV_Suppl_PCIM.html` open with Live
Server ("Open with Live Server") so the page reloads after each build.

The AsciiDoc preview in VS Code is a convenience and can differ from the Gradle
build output; the Gradle build is the reference rendering. The PlantUML
extension renders diagrams locally with Java, and some diagram types also need
[Graphviz](https://graphviz.org/).
