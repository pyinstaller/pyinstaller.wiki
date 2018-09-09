If someone tells you to "apply #($NUMBER)", execute the following commands:

```
git clone https://github.com/pyinstaller/pyinstaller.git
cd pyinstaller
git pull origin +refs/pull/$NUMBER/merge
pip install .
```

You can apply multiple pull requests by repeating the pull command.

For fetching the pull-request on a different branch without merging use
```
git fetch origin +refs/pull/$NUMBER/merge
git checkout -b $NUMBER FETCH_HEAD
```