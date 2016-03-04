#Git workflow
We use the *master* branch as our main working branch, and it is tagged for every release (that are made available on Nuget.org).

When submitting a pull request, please do it from *master*. We will test it in a branch on our side then merge it with *master* when it is considered reliable.

##CR-LF
We use Windows format carriage returns, the `.gitattributes` file is set up to handle carriage returns properly