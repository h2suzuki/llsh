# Security

A weakness is a way for a command in llsh to

- change a file outside the writable directories, read a hidden one, or connect to a service that the configuration does not name, in a way that is not listed in [What the sandbox does not stop](docs/design.md#what-the-sandbox-does-not-stop)
- give a program outside more than its rule lists
- run although the sandbox could not be set up
- gain rights through llsh or its library that the user does not have

Report it privately: *Security* → *Report a vulnerability* in this repository. Say which kernel, distribution and version of llsh you use, and how to repeat it.

What is on the list is a limit, not a weakness. A missing or wrong explanation is an ordinary defect.
