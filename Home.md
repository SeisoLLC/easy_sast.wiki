Welcome to the `easy_sast` wiki!  `easy_sast` is a docker container for use in integration pipelines to submit an application's build artifacts to a static analysis tool. This has been developed in a way to serve as a build pattern for other containers meant to facilitate similar functionality, and natively integrates with Veracode's Static Analysis product.

## Features
This code base was developed in line with the <b>[Rugged Manifesto](https://ruggedsoftware.org)</b>.  As such, it is:
 - <b>Simple to use</b>: It contains intentionally limited dependencies and provides easy-to-use `make` commands for standard use cases.
 - <b>Easily configurable</b>: Practical defaults are in place, but configuration options include a config file, environment variables, and CLI arguments.
 - <b>Clear and understandable code</b>: Regular use of type hints, keyword arguments, and a normalized code style make understanding the code intent easy.
 - <b>Engineered to be robust</b>: Error handling, automated security validation, and pervasive validation.
 - <b>100% tested</b>: 100% code coverage for unit tests on all commits.
 - <b>100% consistently formatted</b>: Linting of Docker, make, YAML, git commits, and Python on all commits.

## Getting Started
See the [Quickstart](https://github.com/SeisoLLC/easy_sast/blob/master/README.md#quickstart) for more information on how to get started.