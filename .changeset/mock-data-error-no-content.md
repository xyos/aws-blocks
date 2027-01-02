---
'@aws-cdk-blocks/core': patch
'@aws-cdk-blocks/bb-secret': patch
'aws-cdk-blocks': patch
---

In local development, the error for a `settings.json` or `secret-versions.json` that is not valid JSON names the file but does not quote it, because the file can hold secrets.
