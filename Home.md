I'm listing here some system calls I'd like to transform automatically into commands

## Preventing pip from downgrading packages

See [stackoverflow](https://stackoverflow.com/questions/43121005/can-i-prevent-pip-from-downgrading-packages-implicitly)

```
pip freeze | grep == | sed 's/==/>=/' > <constraints_filepath=__tmp_pip_constraints.txt>
pip install -c __tmp_pip_constraints.txt <package_name>
```

Where `<constraints_filepath=__tmp_pip_constraints.txt>` means that `constraints_filepath` should be an optional (i.e. has a default) argument that defaults to `"__tmp_pip_constraints.txt"`. In fact, I'd like it better if it could default to a temp file with that default name, which might require an extra (but reusable) mechanism to specify when to use a temp file. For example, we could use url protocols, like such: `tmpfile://__tmp_pip_constraints.txt`. 
