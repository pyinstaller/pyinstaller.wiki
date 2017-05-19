If somone tells you to "apply #(number)", execute the following commands:

```
git clone https://github.com/pyinstaller/pyinstaller.git
cd pyinstaller
git pull origin +refs/pull/(number)/merge
pip install .
```

You can apply multiple pull requests by repeating the pull command.