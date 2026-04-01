# bux2.toml reference
A guide to the keys and values of `bux2`'s configuration file.

## [package]
The `[package]` table contains project metadata. This table is required.

- `name: String`
The name of your project (required). 

- `version: Version`
Major, minor, patch, prerelease, build, version tag for your project (required). 
Struct [`Version`](https://docs.rs/semver/latest/semver/struct.Version.html).

- `summary: String`
A brief description of your project (required).

- `license: Spdx Expression`
The spdx license your project in licensed under (required).
Struct [SpdxExpression](https://docs.rs/spdx-expression/latest/spdx_expression/struct.SpdxExpression.html).

- `keywords: Vector of String`
Single word descriptors of your project (optional).

- `categories: Vector of String`
Multi-word descriptors of your project (optional).

- `readme: Path`
Path to the project README, relative to the project root (optional).

- `homepage: Url`
Url to project homepage (optional). Struct [Url](https://docs.rs/url/latest/url/struct.Url.html).

- `repository: Url`
Url to project repository (optional). Struct [Url](https://docs.rs/url/latest/url/struct.Url.html).

- `documentation: Url`
Url to project documentation (optional). Struct [Url](https://docs.rs/url/latest/url/struct.Url.html).

## [extensions]
The `[extensions]` table contains file extensions. This table keeps extensions stable across the package. This table and all of it's keys are optional.

- `sources: String`
The file extension that source files use.

- `header: String`
The file extension that header files use.

- `modules: String`
The file extension that module files use.

## [ [ target ] ]
Defines a target to be built. At least one `[[target]]` table must be present. All fields are required.

- `name: String`
The name of the target.

- `type: TargetType`
The type of target to build. Accepted values are: "exe", "Exe", "EXE", "lib", "Lib", "LIB".

- `src: Path`
Path to the root of the target source directory.

## [profile.NAME]
Profiles are reusable build configurations. The NAME placeholder should be replaced with the desired profile name. At least one profile must be specified. All the fields of this table are optional.

- `compiler: String`
The compiler program to use to compile the project.

- `std: String`
The C++ standard to set when compiling the project. 
> Use standard values such as "c++17", "gnu++14", or "latest". NOT values like "11" or "23".

- `coptions: Vector of String`
Flags passed at *c*ompile time.

- `poptions: Vector of String`
Flags passed at *p*reprocess time.

- `loptions: Vector of String`
Flags passed at *l*ink time.

- `modules: Boolean`
Enable C++20 modules. (Disabled by default)

## [dependencies]
Specify dependencies to be fetched from [cppget.org](https://cppget.org), version control, or a local path (optional).

- `channels: Vector of Channel`
Accepted channels are "stable", "testing", "alpha", "beta", and "legacy".

The rest of the keys are considered dependency declarations, which contain different keys depending on where they are fetched from. They all share the `version` and `targets` keys (which are required):

- `version: VersionReq`
A semver string to specify dependency version requirement.
Struct [`VersionReq`](https://docs.rs/semver/latest/semver/struct.VersionReq.html).

- `targets: Vector of String`
The name of the targets produced by the dependency to link to.

- `repo: Url`
A url to the repository where the dependency source code is found.
**Version control dependencies ONLY.**

- `path: Path`
A path to the project root of a dependency on the local machine.
**Local machine dependencies ONLY.**

## [build-dependencies]
The [build-dependencies table uses the same format as the above [dependencies] table. 

However, build time dependencies ***are not yet fully supported by bux2***.