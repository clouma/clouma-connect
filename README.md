# clouma-connect

The setup files a Clouma customer runs in their own cloud account to connect it to Clouma. Everything here grants read-only access: nothing in these files can create, change or delete a resource in your cloud, and Clouma never receives a password or a long-lived key from you.

## Oracle Cloud

The Deploy to Oracle Cloud button in Clouma opens Oracle Resource Manager with the stack attached to a release of this repository (for example clouma-oracle-stack-staging.zip). Clouma fills in your connection's values, so you only click Next, Next and Create.

The stack creates, in your tenancy: one policy that admits Clouma's scanner group to inspect and read your resources (not object or secret contents); one read-only user with an API key whose private key only Clouma holds, in its own group with a read-only policy; and a tag carrying your connection's verification code. When it finishes it tells Clouma your tenancy and user IDs, and Clouma proves the connection itself before using it. Delete the stack to remove everything it created.

## Google Cloud

The Connect Google Cloud button in Clouma opens Google Cloud Shell in your own sign-in, with Google's Cloud Shell image plus one file from this repository, `google/cloudshell_open`. After you tick "Trust repo and image" and authorize Cloud Shell, it downloads your connection's setup script from Clouma and runs it in your session. The file holds no secret and contacts only Clouma's API.

The script creates, in the one project you choose: a service account with the Viewer and Security Reviewer roles, and a workload identity pool that lets only Clouma sign in as that account. It turns on the four free Google services that sign-in needs, and creates no key. Delete that service account and that pool to remove the access.

Each release lists the SHA-256 of its files.

Clouma is a DBA of Medical Brothers LLC. Questions: hello@clouma.com
