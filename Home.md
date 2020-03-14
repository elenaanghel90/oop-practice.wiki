in case of introducing a typo in the commit message you have to follow the next steps:
1. git commit --amend
2. press "i" to enter in the insert mode
3. make the changes followed by ESC (used to exit from the insert mode)
4. press ":wq" (write-quit)

In case of you wish to exit without any changes you can't quit using only :q, it is mandatory to press ":q!"