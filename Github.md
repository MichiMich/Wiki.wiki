# Push Local repository
Pushing to a local **bare** repository by creating a bare repository:
```
git init --bare yourNameForTheRepo.git
```
Add repo to git:
```
git remote add YourWantedNameOfThisRepo \Path\To\Your\Repo
```
Push it:
```
git push YourWantedNameOfThisRepo 
```

# submodules
used submodules in the wanted hardhat project to get always the latest versions. so the tests and updates of single projects are done in the project itself, but included in the wanted hardhat repo.

add submodule:
```
git submodule add https://github.com/abc/repo123
```
update submodule:
get current update from remote submodule with:
```
git submodule update --remote
```