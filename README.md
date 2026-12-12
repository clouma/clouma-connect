# clouma-connect

The setup files a Clouma customer runs in their own cloud account to connect it to Clouma. Everything here grants read-only access: nothing in these files can create, change or delete a resource in your cloud, and Clouma never receives a password or a long-lived key from you.

## Oracle Cloud

The Deploy to Oracle Cloud button in Clouma opens Oracle Resource Manager with the stack attached to a release of this repository (for example clouma-oracle-stack-staging.zip). Clouma fills in your connection's values, so you only click Next, Next and Create.

The stack creates, in your tenancy: one policy that admits Clouma's scanner group to inspect and read your resources (not object or secret contents); one read-only user with an API key whose private key only Clouma holds, in its own group with a read-only policy; and a tag carrying your connection's verification code. When it finishes it tells Clouma your tenancy and user IDs, and Clouma proves the connection itself before using it. Delete the stack to remove everything it created.

Each release lists the SHA-256 of its files.

Clouma is a DBA of Medical Brothers LLC. Questions: hello@clouma.com
