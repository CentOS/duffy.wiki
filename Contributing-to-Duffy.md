# Duffy Components

Duffy contains several “runnable“ components with differing sets of dependencies, which are encoded as [package extras](Running_Duffy#package-extras) of the `duffy` Python package.

## Core

The Duffy core contains the code to run the CLI program `duffy` and to read and validate YAML-encoded configuration files.

The core encompasses these Python packages and modules:

* `duffy.api_models`: Pydantic models specifying API valid requests and responses
* `duffy.cli`: The `duffy` CLI program
* `duffy.configuration`: Code to read and validate YAML configuration files
* `duffy.exceptions`: Custom exception types
* `duffy.misc`: Custom Pydantic types used in configuration and the API
* `duffy.util`: Miscellaneous helper code
* `duffy.version`: Extract the Duffy version from Python package metadata

Other than Python 3.8 or later (and its packages and modules), the Duffy core needs these Python packages:

- `PyYAML`: To read YAML configuration files
- `click`: To define the CLI commands and options/arguments
- `pydantic`: To specify the configuration file and API structures

## The Duffy API Web App

The Duffy API app encompasses these packages and modules:

* `duffy.app`: The web app
* `duffy.database`: The SQLAlchemy database model
* `duffy.tasks`: The backend tasks called from the web app

Other than core dependencies, the Duffy API app needs these Python packages (those only needed via `duffy.tasks` marked with asterisks):

* `SQLAlchemy`: To actually talk to the database
* `alembic`: To migrate database schemas and contents
* `bcrypt`: To store only hashes of API keys and validate them
* `fastapi`: High performance asynchronous web framework
* `uvicorn`: ASGI web server
* `celery`: To communicate with backend task workers
* `aiodns` \*: To asynchronously look up host names from DNS
* `ansible-runner` \*: To run Ansible playbooks
* `Jinja2` \*: To expand templates in configuration
* `jmespath` \*: To enable JSON queries in Ansible playbooks
* `pottery` \*: To lock critical sections of backend tasks
