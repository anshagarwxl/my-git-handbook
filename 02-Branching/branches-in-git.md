# Branches in Git

Because of branches, many developers can continue to work independently without waiting for each other.

Branches are alternate realities where different versions of the code co-exist.

There is only one main branch representing the stable reality.

## Check Current Branch

```bash
git branch
```

## Rename a Branch

```bash
git branch -M <new_name>
```

## Navigate to a Different Branch

```bash
git checkout <branch_name>
```

## Create a New Branch

```bash
git checkout -b <new_branch_name>
```

## Delete a Branch

```bash
git branch -d <branch_name>
```

We cannot delete the branch we are currently on. We first need to switch to another branch.

## Make Changes in a Branch

```bash
git add <file_name>
git commit -m "Updated UI/UX theme"
git push origin <branch_name>
```
