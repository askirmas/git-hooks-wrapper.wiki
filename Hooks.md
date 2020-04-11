|      | commit             | pull/merge | pull/rebase |
| ---- | ------------------ | ---------- | ----------- |
|      | pre-commit         |            |             |
|      | prepare-commit-msg |            |             |
|      | commit-msg         |            |             |




| action   | step | hook               | source | args                                                         | exit 1 |
| -------- | ---- | ------------------ | ------ | ------------------------------------------------------------ | ------ |
| commit   | 0    | pre-commit         | local  | -                                                            | abort  |
| commit   | 1    | prepare-commit-msg | local  | 1.  message file path<br />2. type<br />- message: -m \| -F<br />- template: -t<br />- merge<br />- squash<br />3. sha? for -c -C --amend | abort  |
| commit   | 2    | commit-msg         | local  | 1. message file path                                         | abort  |
| commit   | 3    | post-commit        | local  |                                                              | -      |
| checkout |      | post-checkout      | local  | 1. ref old<br />2. ref new<br />3. isBranch: boolean         | -      |
| rebase   |      | pre-rebase         | local  | 1. upsteram<br />2. rebasing branch                          | abort  |
| push     | 0    | pre-receive        | remote |                                                              |        |
| push     | 1    | update             | remote |                                                              |        |
| push     | 2    | post-receive       | remote |                                                              |        |



andrii@andrii-kirmas:~/code/private/git-shells$ git pull
No prepare-commit-msg hook 'git-hooks/prepare-commit-msg'- skipped
No commit-msg hook 'git-hooks/commit-msg'- skipped
Merge made by the 'recursive' strategy.
No post-merge hook 'git-hooks/post-merge'- skipped

andrii@andrii-kirmas:~/code/private/git-shells$ git pull --rebase
No pre-rebase hook 'git-hooks/pre-rebase'- skipped
No post-checkout hook 'git-hooks/post-checkout'- skipped
No applypatch-msg hook 'git-hooks/applypatch-msg'- skipped
No pre-applypatch hook 'git-hooks/pre-applypatch'- skipped
No post-applypatch hook 'git-hooks/post-applypatch'- skipped
No post-rewrite hook 'git-hooks/post-rewrite'- skipped