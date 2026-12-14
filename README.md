# example-achatina-monitor
![](https://img.shields.io/github/license/open-horizon-services/example-achatina-monitor)
![](https://img.shields.io/badge/architecture-arm64%2C%20amd64%2C%20arm-green)
![](https://img.shields.io/github/contributors/open-horizon-services/example-achatina-monitor)

This is an Open Horizon service configuration for the achatina monitor: a small debugging/visualisation service that subscribes to the achatina object-detection MQTT topic and renders the latest detection result in a web page. It was originally a debugging utility for achatina, but is also useful on its own whenever a publisher is sending achatina-format detection messages.

The monitor (`monitor.py`) runs a background thread that repeatedly calls `mosquitto_sub` for the `/detect` topic, keeps the most recent JSON payload, and serves it with Flask on port 5200 (bound to all interfaces, so it can be viewed locally or remotely):

* `/` - last detection summary (device, entity count, camera/inference times, source)
* `/images/detect.jpg` - annotated detection image (a dummy image until the first message arrives)
* `/json` - the raw last `/detect` payload

## Prerequisites

**Management Hub:** [Install the Open Horizon Management Hub](https://open-horizon.github.io/quick-start) or have access to an existing hub in order to publish this service and register your edge node.

**Edge Node:** A Linux edge node (amd64, arm or arm64; Dockerfiles are provided for all three) with Docker and the Open Horizon agent (anax) installed and registered with a hub.

**MQTT broker:** The monitor subscribes to `/detect` on an MQTT broker reachable at host name `mqtt` (overridable with the `MQTT_HOST`/`MQTT_PORT` environment variables). `service.json` declares a required service with url `mqtt` in your organization, so publish your broker service under that name in the same organization (note that `service-mqtt` publishes its service as `ibm.mqtt` by default, so either publish/alias it as `mqtt` or adjust `requiredServices` to match what you published). If the broker requires authentication, as `service-mqtt` does by default, set `MQTT_USERNAME` and `MQTT_PASSWORD` in the monitor's environment to match the broker credentials.

**Build note:** The `Makefile` was inherited from the achatina monorepo layout: it includes `../../checks.mk` and calls `../../helper -a` to detect the architecture. From a standalone clone of this repository, either build from a checkout that provides those files or invoke `docker build` directly with the appropriate Dockerfile for your architecture.

## Installation

Clone this repository and enter the folder:

``` shell
git clone https://github.com/open-horizon-services/example-achatina-monitor.git
cd example-achatina-monitor
```

Build the container (the Makefile defaults `DOCKER_HUB_ID` to `ibmosquito`; override it with your own DockerHub ID to push the image yourself):

``` shell
make build
```

To publish to a hub, run `make publish-service` (publishes `service.json`) and `make publish-pattern` (publishes `pattern.json`), then `make agent-run` to register a node with the `pattern-monitor` pattern and `make agent-stop` to unregister.

## Usage

Run the container locally for a test:

``` shell
make run
```

This joins the `mqtt-net` Docker network (creating it if needed) as alias `monitor` and publishes the web UI on port 5200 on all host interfaces. Open `http://localhost:5200/` (or the edge node's address on port 5200) in a browser. Until a detection message arrives on `/detect`, the page shows a "No data yet" error and `/images/detect.jpg` serves the bundled `dummy_detect.jpg`.

## Advanced details

The detection payload the monitor parses contains `deviceid`, `source`, `source-url`, and a `detect` object with `entities`, a base64 `image`, `camtime` and `time`; an optional `kafka-sub` field is rendered as EventStreams/Kafka subscription instructions. All Makefile targets are: `build`, `run`, `dev` (run with a shell in the container), `stop`, `clean`, `publish-service`, `publish-pattern`, `agent-run` and `agent-stop`.

### Authors

See [MAINTAINERS.md](MAINTAINERS.md).
