# 1. Fork the upstream repository into the soberaniadigital org.

See https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#forking-a-repository

# 2. Clone the fork 

```
git clone https://github.com/soberaniadigital/nome-do-projeto.git
cd nome-do-projeto
```

# 3. Add upstream remote 

```
git remote add upstream https://github.com/dono-original/nome-do-projeto.git
git remote update 
```

# 4. Create a new branch to start work

```
git switch -c feature/issue-id main 
git remote update 
git merge upstream/main
```

`feature` could be replaced with `fix`, `refactor`, `chore`, etc, depending on the type of issue.

# 5. Sync with upstream

```
git remote update 
git merge upstream/main
```

# 6. Create integration branch for internal pull request

```
git switch -c review/issue-id main 
git remote update 
git merge upstream/main 
git push -u origin review/issue-id 
```

## 6.1 [Optional] Clean-up branch before pull request

```
git switch -c tmp main 
git remote update 
git merge upstream/main 
git merge --squash feature/issue-id 
git commit # edit commit message 
git branch -D feature/issue-id 
git branch -M tmp feature/issue-id 
git push --force -u origin feature/issue-id 
```

# 7. Create internal pull request

- Project: https://github.com/soberaniadigital/nome-do-projeto.git (soberaniadigital fork)
- Base: review/issue-id (soberaniadigital fork) 
- Compare: feature/issue-id (soberaniadigital fork) 

See https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request#changing-the-branch-range-and-destination-repository

After PR approval, squash if not done before, and merge it. 

# 8. Create external pull request 

- Project: https://github.com/dono-do-projeto/nome-do-projeto.git (upstream project)
- Base: main (upstream project)
- Compare: feature/issue-id (soberaniadigital fork)
