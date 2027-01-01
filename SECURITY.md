# Security Policy

Please report suspected vulnerabilities privately through GitHub's private
vulnerability reporting: open the repository's **Security** tab and choose
**Report a vulnerability**. Please do not open public issues for security
problems, and do not include real customer data or credentials in a report.

## Supported versions

Only the latest release receives fixes.

## Scope

`integration-contract-tester` reads contract files from the local file system,
compares them and writes a report. Issues of particular interest:

- a breaking change reported as non-breaking, or not reported at all, outside
  the documented [limitations](README.md#limitations);
- fetching an external reference, or opening any other network connection;
- reading files other than the named contracts, or replacing files other than
  the requested report;
- a contract that makes the tool crash or use memory or time out of proportion
  to its size;
- any way to make the tool execute a command.

The tool is a structural checker and does not prove that two versions work
together at run time.
