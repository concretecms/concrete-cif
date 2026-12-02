## Instruction for the maintainers

There are two ways to publish a new version:

- run the [Build workflow](https://github.com/concretecms/concrete-cif/actions/workflows/build.yml) on the `main` branch, entering the new version (eg `1.2.3`): once the tests have passed, it creates the tag and the release
- push a version-like tag (eg `1.2.3`)

Running the Build workflow without entering a version only runs the tests.
