(reference:configuration)=
# Configuration

You can configure *ab*TEM with a YAML configuration file (`abtem.yaml`), which controls a number of options and
feature flags.

## Configuration files

The configuration is specified by *any* YAML file in `~/.config/abtem/`, in `/etc/abtem/` (or the directory named by
the `ABTEM_ROOT_CONFIG` environment variable), in `etc/abtem/` of the Python environment, and in the file or directory
named by the `ABTEM_CONFIG` environment variable. *ab*TEM searches for all YAML files within each of these directories
and merges them together.

Single keys can also be set with environment variables prefixed with `ABTEM_`, which take precedence over the files.
A double underscore separates nested keys, for example `ABTEM_DEVICE=gpu` or `ABTEM_DASK__CHUNK_SIZE="256 MB"`.

```{note}
Before version `1.1.0`, *ab*TEM also read its keys from dask's configuration files (`~/.config/dask`,
`$DASK_CONFIG` and `$DASK_ROOT_CONFIG`). It no longer does, and a `FutureWarning` at import names any *ab*TEM keys
found there; move them to a file in `~/.config/abtem/`. `DASK_` environment variables for *ab*TEM keys still work,
with a `FutureWarning`.
```

Below is the full default configuration file. Anything you set in your own YAML will be merged into these
defaults before they are used to configure the build.

```{literalinclude} ./default_config.yaml
:language: yaml
:class: full-width
```

## Access configuration

```{autodoc2-summary}
:renderer: myst

abtem.core.config.get abtem.config.get
```

The *ab*TEM configuration system is usually accessed using the `abtem.config.get` function. You can use `.` for nested
access, for example:

```python
import abtem
abtem.config.get("dask.chunk-size") # use "." for nested access
```

## Specify configuration in Python

```{autodoc2-summary}
:renderer: myst

abtem.core.config.set abtem.config.set
```

The configuration is stored within a normal Python dictionary in `abtem.config.config` and can be modified using normal
Python operations.

Additionally, you can temporarily set a configuration value using the `abtem.config.set` function. This function accepts
a dictionary as an input and interprets "." as nested access:

```python
abtem.config.set({"dask.chunk-size": "256 MB"})
```

This function can also be used as a context manager for consistent cleanup:

```python
with abtem.config.set({"dask.chunk-size": "256 MB"}):
    exit_waves = probe.multislice(potential)
```
