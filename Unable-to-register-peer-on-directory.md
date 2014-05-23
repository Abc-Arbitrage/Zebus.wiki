When starting, the Bus will try to register on one of the Directories that you provided. The reasons that would cause it to fail are the following:
- None of the Directories you provided is reachable (Are they started ? Are they reachable ?)
- You are not in the same [[environment|Directory]] as your Directory and are therefore dropped.
- You are trying to use a [[PeerId|Peer]] that is already in use.

Have a look at your Directory's logs, you should learn more details about what happened.