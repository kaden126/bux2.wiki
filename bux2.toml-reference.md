# bux2.toml reference
A guide to the keys and values of `bux2`'s configuration file.

## [package]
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

# Other fields TODO
