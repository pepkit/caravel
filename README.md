# <img src="caravel/static/caravel.svg" alt="caravel logo" height="70" align="left"/> caravel

**Archived (January 2027).** This project is no longer maintained, and it no longer installs with current versions of Python and its dependencies. To run pipelines on PEP projects, use [looper](https://github.com/pepkit/looper) from the command line.

`caravel` was a local web page for [looper](https://pep.databio.org/looper/), built with `flask`. It let you submit jobs for your [PEP](https://pep.databio.org/) projects to any cluster resource manager, monitor them, and browse summaries of the results.

## How it worked

List your projects in a YAML file:

```yaml
projects:
  - path/to/project1_config.yaml
  - path/to/project2_config.yaml
```

Then start the server and open the link it prints:

```
caravel -c caravel.yaml
```

`caravel --demo` started it with an example project.

## Docs

- [Command-line usage](docs/usage.md)
- [How to configure caravel](docs/configure-caravel.md)
- [How to run on a remote server](docs/remote-server.md)
- [Changing computing options](docs/computing.md)
- [Access token and debug mode](docs/advanced.md)
- [FAQ](docs/faq.md)
- [Changelog](CHANGELOG.md)

The unfinished `dev` branch was a start on supporting newer versions of looper.
