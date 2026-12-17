# PCIM

DEV.PCIM is the repository for all artifacts related to the development of the IHE DEV PCIM Profile.

## Overview

The Point-of-Care Identity Management (PCIM) Profile defines transactions for reporting, managing and consuming device-patient association status. Accurate device-patient association status has numerous benefits, but key to the profile is ensuring that device data being transmitted can be stamped with accurate patient information. This not only increases patient safety, but also provides value to the caregiver as the alarm or other data has the patient and optional location attached to it. 

## Status

A handful of change proposals have been incorporated into the Trial Implementation based on feedback identified from the working group meetings, IHE Connectathon testing and HIMSS interoperability showcase demonstrations over the past few years.
The latest [PCIM specification](https://profiles.ihe.net/DEV/PCIM/index.html) is published and available online.

A work list is in place for review of additional CPs.

[CP Work List](https://github.com/IHE/DEV.PCIM/blob/master/asciidoc/index.adoc)

## Process

We are using AsciiDoc to author our CP documents and use a GitHub flow process. Create a PR branch and make your changes and then push and assign Eldon Metz and Kurt Elliason as approvers for review.

## Building

The documents are built into HTML and PDF with the `gen-html.sh` or `gen-html.bat` scripts, which run the Gradle build in `.ci/asciidoc-converter`. A Java Development Kit (JDK 17 or later) is required. The output is written to the `output` directory at the root of the repository; it is ignored by Git and not saved in the repository.

See [BUILDING.md](BUILDING.md) for prerequisites, script and Gradle commands, and the recommended editor setup.

## Contributing

Please contact [Eldon Metz](mailto:emetz@ctrlmedical.com) or [Kurt Elliason](mailto:kelliason@fifthhorse.com) if you wish to contribute to this profile.

Working Group meetings are held weekly on Thursday's at 11am Central Time.
