## Building an IEEE standard document

### Build script configuration

The build logic is based on a Gradle script, which can be executed
on any Windows or Unix-like operating system.

In the example project, the main Asciidoc file is named
`good_practice.adoc`. In the same directory, there is a file named
`good_practice.json`, which contains the build configuration. It
looks like the following:

```json
{
  "inputFile": "",
  "backend": "ieee_word",
  "strictPadding": 4,
  "strictCategory": true,
  "strictSdcRole": true,
  "showStackTraceOnError": false,
  "requirements": {
    "numbers": [
      1,
      2,
      3
    ]
  }
}
```

- `inputFile`: path to the Asciidoc input file, which can be left empty if the
  entry point Asciidoc file has the same name.
- `backend`: `ieee_word` for Word output, alternatively `pdf` or `word` for
  other output options (may be used to distribute informal drafts).
- `strictPadding`: integer that designates the zero padding of requirement 
  numbers. If omitted, pads to the maximum number of digits of existing 
  requirements.
- `strictCategory`: true to enforce presence of requirement categories, false
  to make them optional.
- `strictSdcRole`: true to enforce presence of the SDC role attribute, false to
  make them optional.
- `showStackTraceOnError`: For better debugging purposes, this flag allows to
  detailed error information in case something goes wrong.
- `requirements`: This field needs to be edited regularly when adding or
  removing requirements to or from the document. It lists all available
  requirement numbers and need to be updated accordingly. This helps the tool
  to verify if all expected requirements are in the document. It also gives
  some visual overview to the authors as to what requirement numbers exist
  already.

### Build locally on your machine

In order to build the document on your local machine, you can run the Gradle
script from a command line window. Navigate to the build script folder and
perform the following command (making sure the Gradle file is executable):

```bash
./gradlew run --args="--asciidoc --config-file ../specification/good_practice.json"
```

For Windows users, there is a batch file (`run_asciidoc_converter.bat`) that can
be used to perform the same operation without opening a command line window. It
may need path adaptions as the JSON file will likely be named differently on a
custom project.

### Build remotely in the Continuous Integration of GitHub

Each push to the GitHub servers automatically triggers a build of the
document, accessible for download for 90 days. Look at the _Actions_ tab to
download the generated artifact. Each successfully built branch of a
[pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
contains a link to the generated artifacts.