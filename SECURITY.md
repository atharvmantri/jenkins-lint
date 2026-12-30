# Security Policy

jenkins-lint follows the security process of the Jenkins project.

## Reporting a vulnerability

Please do not open a public issue or pull request for a vulnerability.
Report it in the
[SECURITY project of the Jenkins issue tracker](https://issues.jenkins.io/secure/CreateIssueDetails!init.jspa?pid=10180&issuetype=10103),
with the component `other` and `jenkins-lint` in the summary. Only you and the
Jenkins security team can see the report. If you cannot use the issue tracker,
write to `jenkinsci-cert@googlegroups.com`.

[Reporting Security Vulnerabilities](https://www.jenkins.io/security/reporting/)
on jenkins.io describes how reports are handled and disclosed.

The
[security policy of the jenkinsci organization](https://github.com/jenkinsci/.github/blob/master/SECURITY.md)
applies to jenkins-lint as well, including its part on CRA stewardship.

## What is a vulnerability

A way to make jenkins-lint harm the machine or the person that runs it, for
example through the files of a repository it checks or the answer of a Jenkins
server with `--remote`.

A security problem in a pipeline that jenkins-lint does not report, or a
finding that is wrong, is a bug and not a vulnerability: please open an
[issue](https://github.com/jenkinsci/jenkins-lint/issues/new/choose).

## Supported versions

Only the latest release gets security fixes.
