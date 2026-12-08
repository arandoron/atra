Telemetry and tracing of AI agents. Configurations are provided for the following agent harnesses:
[OpenCode](https://opencode.ai/), [Hermes](https://hermesagent.com/) and
[OpenClaw](https://openclaw.ai/).

### Usage

Start the [OpenTelemetry](https://opentelemetry.io/) collector for collecting traces and the
[Jaeger](https://www.jaegertracing.io/) observability backend for inspecting the traces inside
docker containers:

```sh
docker compose up -d
```

After starting, the Jaeger Web Interface can be accessed at: `http://localhost:16686`.

#### Agent Harnesses

##### OpenCode

In order for traces to be sent to the collector, the config for OpenCode inside `opencode.json` has
to be placed in the root directory OpenCode is executed inside.

The plugin for getting the traces is
[opencode-plugin-otel](https://github.com/DEVtheOPS/opencode-plugin-otel).

Changing the configuration for plugins of OpenCode requires any running instance of the background
server to be stopped, because the config has to be consistent.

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

##### OpenClaw

In order for tracing to be possible the openclaw plugin `diagnostics-otel` has to be installed and
enabled:

```sh
openclaw plugins install @openclaw/diagnostics-otel
openclaw plugins enable diagnostics-otel
```

Tracing for OpenClaw can be enabled within `~/.openclaw/openclaw.json`.

The relevant additions to this configuration are:

```json
{
  "diagnostics": {
    "enabled": true,
    "otel": {
      "enabled": true,
      "endpoint": "http://localhost:4318",
      "tracesEndpoint": "http://localhost:4318/v1/traces",
      "metricsEndpoint": "http://localhost:4318/v1/metrics",
      "logsEndpoint": "http://localhost:4318/v1/logs",
      "protocol": "http/protobuf",
      "serviceName": "openclaw",
      "traces": true,
      "metrics": true,
      "logs": true,
      "logsExporter": "otlp",
      "flushIntervalMs": 10000,
      "captureContent": true
    }
  }
}
```

For changes in `~/.openclaw/openclaw.json` to take effect, currently running sessions have to be
restarted to use the updated configuration. This can be done using: `openclaw gateway restart`.

After using OpenClaw it can sometimes take some time until the spans are sent to Jaeger (at least
the amount of time specified in `flushIntervalMs`). To find the trace with the model executions and
tool calls inside a span tree, select the "table" view in the Jaeger web UI and sort by amount of
spans. The traces to look for are called `openclaw: openclaw.message.processed`.

### Traces

The subdirectory `traces` contains exported traces in the form of JSON files. The naming conventions
is as follow: `<AGENT_NAME>_<OPTIONAL_SHORT_NOTE>_<YYYYMMDD-HHMMSS>_<TRACE_ID>.json`.
