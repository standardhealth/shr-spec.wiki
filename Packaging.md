# Overview

Currently, every CIMPL project must fully contain all other CIMPL definitions it depends on.  For example, CIMPL projects _must_ have local files with definitions for `CodeableConcept`, `Quantity`, `Entry`, etc., for the toolchain to work at all.  This is annoying for users and raises the barrier to entry.  In addition, this can lead to many problems, including unnecessary duplication of data, stale or conflicting definitions, and more.

CIMPL needs a packaging mechanism to allow dependencies to be declared in a simple configuration file and automatically downloaded and used during the import and export process.  This should work in much the same way as NPM does for Node.js, Gradle/Maven does for Java, Bundler does for Ruby, etc.

_NOTE: Also see [Versioning](../Versioning)_

# Desired Features:

- Simple declaration of dependencies in a text file (that can be version controlled)
- Support for resolutions of dependency versions using semantic versioning
- Some level of version deconfliction for transitive dependencies (e.g., A depends on X v1.1 and B depends on X v1.2).
- Simple to use with minimal-to-no extra software installation needed
- Leverage existing software as much as possible (i.e., we probably don't need to invent something)
- Leverage existing repositories as much as possible (i.e., we probably don't need to maintain a repository server)

# Proposed Approach

Adopting the NPM packaging mechanism best addresses the requirements:
- NPM dependencies are declared in a simple `package.json` file
- NPM has robust support for semantic versioning and using wildcards to identify versions
- NPM/Yarn have capabilities for resolving conflicting transitive dependencies in smart ways
- Since authors already need NPM/Yarn to run the tools, no additional software is needed
- The NPM repository can be used for publishing/retrieving

In addition to fulfilling requirements, there are additional advantages:
- A cimpl-builder can be easily setup and run from the package.json, potentially avoiding the need to separately install shr-cli
- A cimpl-tester can be easily setup and run from the package.json, allowing for simple testing
- FHIR has also moved to NPM packaging for IGs, so there is consistency (but note we can't/shouldn't share the same package name between IG and CIMPL)

## Potential Project Structure

```
- cimpl-oncology
  - src/
    - oncology.txt
    - oncology-vs.txt
    - oncology-map.txt
  - doc/
    - index.html
  - config.json
  - package.json
  - README.md
```

## Potential Dependency Declaration in CIMPL

```
Grammar:      DataElement 6.1
Namespace:    oncology
Description:  "SHR implementation of oncology data elements."
Dependencies: cimpl-fhir-r3-types // NOTE: cimpl-core is always implied
```

_Note that `Dependencies` replaces what used to be `Uses`._

## Potential NPM package.json File

```json
{
  "name": "cimpl-oncology",
  "version": "1.0.0",
  "description": "CIMPL Module for Oncology Definitions",
  "dependencies": {
    "cimpl-core": "^1.1.0",
    "cimpl-fhir-r3-types": "^1.0.0",
  },
  "devDependencies": {
    "cimpl-builder": "^1.0.0",
    "cimpl-tester": "^1.0.0"
  },
  "scripts": {
    "build": "./node_modules/simpl-tester/bin/build ./src",
    "test": "./node_modules/simpl-tester/bin/test ./src"
  }
}
```

## How It Works (High Level)

- Author runs npm/yarn to download dependencies
- Author runs `yarn build` to start the build process (formerly `shr-cli`)
- CLI enumerates dependencies and imports each one as SHR models
  - resulting models are stored in a map w/ dependency name as the key
- CLI builds current project passing in built dependency map

This means that the importers/exporters need to be updated to know how to find and use dependency definitions -- and potentially to treat them differently (e.g., don't necessarily _export_ the dependencies).

# Open Questions

- Should packages contain CIMPL, CIMCORE, or both?
  - Related: What is CIMCORE's place in this world?
- Should packages support/allow multiple namespaces?
- How do exporters work re: dependencies (e.g., how/when should they export them?)
  - For example, ES6 classes are no good if they don't also have the exported ES6 classes they depend on
  - But you don't want the Oncology IG to contain all the profiles from its dependencies
- How should we handle potential conflicts/mismatches between transient dependencies w/ different versions?
- At what granularity should we split packages? For example, do all "base classes" (like Condition, Observation, etc) go in one base classes package?  Or do we have packages for cimpl-conditions, cimpl-observations, etc?
