# Wren:DS Development Documentation

This wiki serves as a knowledge-base for development related topics.
The official project documentation can be found at https://docs.wrensecurity.org/wrends/latest/index.html.


## Releasing Wren:DS

A Wren:DS release can be created by executing the following commands:

```shell
mvn -Pman-pages,verify -DexcludedGroups= verify
mvn -Ppackages,opendj-rpm,opendj-svr4,opendj-msi,opendj-deb release:prepare -DpreparationGoals=
mvn -Psign,man-pages release:perform
```
