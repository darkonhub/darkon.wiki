# Issue driven git process for organizational people

## Care
- Don't rebase to master
- Don't push your commit to master directly
- Use pull request

## To keep our clean repository

1. Select issue

2. Get latest commits from Github
```bash
$ git checkout master && git pull origin master
```

or 
```bash
$ git clone git@github.com:darkonhub/darkon.git
```

3. Checkout new branch in your workspace (ex, issue-97)
```bash
$ git checkout -b issue-97
```

4. Coding & commit
```bash
$ git commit -m "change message"
```

5. Pull latest master code to your local master branch
```bash
$ git checkout master && git pull origin master
```

6. Comeback working branch
```bash
$ git checkout issue-97
```

7. Rebase from master
```bash
$ git rebase master
```

7-1. If you faced conflict, you have to solve it.
```bash
# solve conflicted part ...

$ git add {{ conflicted files }}
$ git rebase --continue
```

8. Push your code
```bash
$ git push origin issue-97
```

9. Make pull request in github

### Reference
[Git-Branching-Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)

