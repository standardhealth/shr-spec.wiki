# Overview

Currently, every CIMPL project must fully contain all other CIMPL definitions it depends on.  For example, CIMPL projects _must_ have local files with definitions for `CodeableConcept`, `Quantity`, `Entry`, etc., for the toolchain to work at all.  This is annoying for users and raises the barrier to entry.  In addition, this can lead to many problems, including unnecessary duplication of data, stale or conflicting definitions, and more.

CIMPL needs a packaging mechanism to allow dependencies to be declared in a simple configuration file and automatically downloaded and used during the import and export process.  This should work in much the same way as NPM does for Node.js, Gradle/Maven does for Java, Bundler does for Ruby, etc.

# Desired Features:

- Simple declaration of dependencies in a text file (that can be version controlled)
- Support for resolutions of dependency versions using semantic versioning
- Some level of version deconfliction for transitive dependencies (e.g., A depends on X v1.1 and B depends on X v1.2).
- Simple to use with minimal-to-no extra software installation needed
- Leverage existing software as much as possible (i.e., we probably don't need to invent something)
- Leverage existing repositories as much as possible (i.e., we probably don't need to maintain a repository server)
