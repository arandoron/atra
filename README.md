Telemetry and tracing of AI agents. Currently mainly for use with agents running with [OpenCode](https://opencode.ai/) and [Hermes](https://hermesagent.com/).

### Usage

Start the [OpenTelemetry](https://opentelemetry.io/) collector for collecting traces and the [Jaeger](https://www.jaegertracing.io/) observability backend for inspecting the traces inside docker containers:

```sh
docker compose up -d
```

#### Agent Harnesses

##### OpenCode

In order for traces to be sent to the collector, the config for OpenCode inside `opencode.json` has
to be placed in the root directory OpenCode is executed inside.

The plugin for getting the traces is [opencode-plugin-otel](https://github.com/DEVtheOPS/opencode-plugin-otel).

Changing the configuration for plugins of OpenCode requires any running instance of the background server to be stopped, because the config has to be consistent.

```sh
# find the running process
ps aux | grep "[o]pencode"

# stop the process
pkill -f "opencode serve"
```

##### Hermes

Hermes has tracing builtin through [NeMo
Relay](https://hermesagent.com/docs/integrations/nemo-relay). For tracing to work, the config
`relay-plugins.toml` has to be placed in the root directory Hermes is executed inside.

Before running Hermes, the path to the `relay-plugins.toml` file has to be specified in an
environment variable:

```sh
export HERMES_NEMO_RELAY_PLUGINS_TOML="$PWD/relay-plugins.toml"
hermes
```

If changes are made to `relay-plugins.toml`, it is important to first verify the validity of the
changed configuration with: `hermes doctor`, and then stop the current gateway before using Hermes
again to ensure the new configuration is loaded and used with: `hermes gateway stop`.

Currently, traces will be sent to both Jaeger (if it is up and running) and the file `events.jsonl`
inside `/tmp/hermes-relay`.
