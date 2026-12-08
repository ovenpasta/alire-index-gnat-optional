# Alire index: GNAT with optional objects

An Alire index with one toolchain crate, `gnat_optional`: GNAT 16.1.0 with
the experimental implementation of the Ada proposal for optional objects
(`null or T`) and `'Move`. Linux x86-64 only.

```sh
alr index --add git+https://github.com/ovenpasta/alire-index-gnat-optional --name gnat_optional
alr toolchain --select gnat_optional gprbuild
```

Compile with `-gnatX0` or `pragma Extensions_Allowed (All_Extensions)`.
Project, documentation and sources:
https://github.com/ovenpasta/gnat-optional-objects
