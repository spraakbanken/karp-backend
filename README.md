<!-- @format -->

# Karp backend

This is the backend of Karp, SBX:s tool for managing lexical data and other 
structured data.

The basic structure in Karp is a resource, which is a collection of entries.
Each resource may  be configured according to the format of the data and other needs.

The backend consists of two parts. The command-line interface (CLI), used to 
manage resources and the web API for modifying and querying the data.

There is also a frontend, contact SBX for more information.

## Installation

Follow the steps in [getting started](#getting-started).

## CLI

Use the CLI to create or modify resources, publish resources and do bulk editing.
To view the CLI documentation, use:

`(uv run) karp-cli --help`

The resource configuration is documented [here](docs/resource-config.md).

There is also a tutorial describing [creation of a resource](docs/add-resource.md).

See [CLI plugins](#cli-plugins) for information about how to extend the CLI.

## Web API

The API documentation for the latest version is available [here](https://ws.spraakbanken.gu.se/docs/karp).

Set the environment variable `API_VERSION` to `7` to use version `7` of the API, omit or set to
anything except `7`to use the latest version of the API which is `8` (still in development). Tests are
only compatible with the latest API version.

### Editing

Using the API (with credentials) one can:
- add an entry to a resource
- modify existing entries
- delete an entry from a resource (discard, actual data is retained) 

All edits are stored, along with time and the editor. The history of an entry is
also available through the API.

### Searching

Searching is done with our [custom query language](https://ws.spraakbanken.gu.se/docs/karp#tag/Searching).

Searching supports sorting and pagination.

## Dependencies

We use [MariaDB](https://mariadb.org/) for storage and [OpenSearch][opensearch-download] for search.

## Development

This project uses [uv](https://docs.astral.sh/uv/).

A Makefile is provided to simplify tasks. 

If `uv` is pre-installed, `make` will assume that everything is setup as the user wants and just invoke `uv`.

If `uv` is *not* pre-installed, but the user has activated a virtualenv, `make`-invokations will:
- install `uv`
- if env. variable `UV_PROJECT_ENVIRONMENT` is not set, will be set to `$VIRTUAL_ENV`
And then proceed as normally.

If neither `uv` is available or a virtual environment activated, the user must set up either manually to be able to use `make`.

### Getting started

1. First clone this repo: `git clone` or `gh repo clone` (if using github-cli).

2. Either create and activate a virtual environment or rely on a globally installed uv. Then install dependencies:

  `make dev` (or `make install-dev`)

  It is possible to use a flag `NO_SENTENCE_TRANSFORMERS=1`, to avoid installing the `sentence_transformers` library (with Numpy, CUDA, Torch etc.), for example:

  `NO_SENTENCE_TRANSFORMERS=1 make install-dev`, but since many other Makefile rules depend on install, make sure it remains configured always.

3. Install MariaDB and create a database

4. (Optional) Setup enviornment variable `BASE_PATH` - should point to this directory. Only needed when running Karp outside this directory.

5. Setup environment variables (can be placed in a `.env` file in this directory):
   ```
   DB_DATABASE=<name of database>
   DB_USER=<database user>
   DB_PASSWORD=<user's password>
   DB_HOST=localhost
   AUTH_JWT_PUBKEY_PATH=/path/to/pubkey # only neded to support SB AUTH JWT in header
   RESOURCE_UPDATE_HOOK=/path/to/script-for-update-events.sh # see description further down
   ```
6. Run `(uv run) karp-cli db up` to initialize database
7. Run `make serve` or `make serve-w-reload` or other method using the function `karp.api.main:create_app`.

8. Setup [OpenSearch](#opensearch)
9. Add environment variables (or add in `.env`)

```
OPENSEARCH_HOST=http://localhost:9200
```

## Web server

The default web server, is Gunicorn. Scripts for starting in different modes are in `bin/`. 

#### `bin/serve`

Production mode started with the flag `--preload`. This flag causes the master process to create the app 
before forking workers. This gives faster reload times, but makes it so that the master must be restarted 
more often, for example on code changes. It is especially important when using memory intensive resources,
such as a language model (currently only done in plugins).

The reason we want fast reload times is that the workers must be reloaded on every
`reindex` and `publish` to clear caches.

#### `bin/serve-w-reload`

Developement server that will watch for code changes.

#### `bin/reload`

Signals the server process to reload all workers, using `gunicorn.ctl`.

## OpenSearch

OpenSearch comes in two editions, normal and minimal. Usually minimal is enough, but
for vector search used in some plugins, normal is need.

[Download][opensearch-download] OpenSearch 3.7.x and run the following command in the `opensearch-3.7.x` directory:
```
bin/opensearch-plugin install analysis-icu
```

Then run `bin/opensearch` to start it. The minimal version should start without issue, but for normal
all plugins can be removed (except `opensearch-knn` and `analysis-icu`). After having removed
the plugins, it should start.

## Environment variable `RESOURCE_UPDATE_HOOK`

This variable should be set to an executable. The executable will be invoked every time the operations
`karp-cli resource reindex`, `karp-cli resource create` or `karp-cli resource update` is called.

The **default** update hook is to call `bin/reload`. If `RESOURCE_UPDATE_HOOK` is replaced by a custom script, do not
forget to somehow reload the current backend in this script.

`RESOURCE_UPDATE_HOOK` can be used for any tasks that might be neccessary after a create/update/reindex.
A single backend  has support to reload itself using [`bin/reload`](#binreload), but sometimes
multiple backends are using the same database, and then they all need to be reloaded after some 
changes to resources. To achieve this, `RESOURCE_UPDATE_HOOK` can be set to a script that will reload
all the backends.

The value of `RESOURCE_UPDATE_HOOK` must be a single executable. The command will run in the same directory as the main process (use an absolute path if needed).

## CLI plugins

`karp-cli` has support to run any script within Karp using `karp-cli repl <path-to-script>`. To send
options to the script simply affix `--` to avoid that `karp-cli` tries to process the options.

For more advanced use cases, for example if extra dependencies are needed, it is possible to
install a plugin. The plugin CLI must use Typer and define a subapp. Add the subapp as an entry point
to the plugin's `pyproject.toml`:

```
[project.entry-points."karp.cli.plugin"]
"name-of-plugin" = "<package>:<name-of-subapp>"
```

For example, if the subapp is located in `src/my_plugin/main.py` and defined as:
```
my_subapp = typer.Typer(name="my-plugin-subapp")
```

add: `"my-plugin" = "my_plugin.main:my_subapp"`

Then install it using uv: `uv pip install (-e) <path-to-plugin>`. This step
must be redone if calling `uv sync`, but it is also possible to call `uv sync --inexact`
to avoid removing unlisted dependencies.

Now you can invoke: `karp-cli my-plugin-subapp`.

For performance reasons, the plugins are not listed when calling `karp-cli --help`, but
`karp-cli my-plugin-subapp --help` works as expected.

## Create test resources

1. `(uv run) karp-cli resource create assets/testing/config/places.yaml`
2. `(uv run) karp-cli entries add places assets/testing/data/places.jsonl`
3. Do the same for `municipalities`
4. `(uv run) karp-cli resource publish places 1`
5. `(uv run) karp-cli resource publish municipalities 1`

## Technologies

### Python

- Python
- FastAPI
- SQLAlchemy
- Typer
- openSearch-py

### Databases

- MariaDB
- OpenSearch

### Type checking

Run type checking with `make type-check` or just `basedpyright`.

We use [basedpyright](https://docs.basedpyright.com/), but [Pyright](https://microsoft.github.io/pyright/) should work.

Currently actual type checking is only done on selected files, but basedpyright provides "syntax and sematic errors" for all files.

### Testing

The tests are organized in unit, integration and end-to-end tests.

#### Unit tests

These test should have no infrastructure dependencies and should run fast.

Run them by: `make test` (or `make unit-tests`)

#### Integration tests

These test have some infrastructure dependencies and should run slower.

Run them by: `make integration-tests`

#### End-to-end tests

These test have all infrastructure dependencies and should run slowest.

Run them by: `make e2e-tests`

#### All tests

These test have all infrastructure dependencies and should run slowest. They 
also start with a type checking pass.

Run them by: `make all-tests`

### Linting and formatting

Linting and formatting is done by [`ruff`](https://beta.ruff.rs/docs/). Settings are in `ruff.toml`.

Run linter with `make lint`.

Run formatter with `make fmt`.

### Version handling

Update version in the following files:
- [`pyproj.toml`](pyproject.toml)
- [`karp.main.config`](src/karp/main/config.py)

[opensearch-download]: https://opensearch.org/
