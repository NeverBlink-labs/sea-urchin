# SEA-URCHIN

SEA-URCHIN turns energy and IoT data, in whatever format it arrives, into data that follows
[SAREF](https://saref.etsi.org/), the ETSI ontology for smart appliances and energy. An AI
writes a mapping script from one sample message. The service runs the script, checks the
result against SAREF, and can then run it on live data arriving over HTTP, MQTT or Kafka.
The result can be passed on to other applications through TNO's Knowledge Engine.

SEA-URCHIN runs on the NeverBlink Platform. It was built in the HEDGE-IoT open call.

## What is here

```
tutorials/           four step-by-step tutorials
docker-compose.yml   starts the service from its image, with Kafka, Docling and a Knowledge Engine
.env-template        the LLM key the mapping creator needs
data/                example sensor messages for the tutorials
store/               pipelines you make in the Studio are saved here
```

The container image is in the
[HEDGE-IoT App Store](https://store.haslab-dataspace.pt/#/apps/app-details/32292112-f49f-4770-83fd-b006ccf5395e)
as
`registry.haslab-dataspace.pt/sea-urchin/sea-urchin:1.0.0`. It is built for amd64 and
arm64, so it also runs on a Raspberry Pi.

The examples use a sample building, the Seaside Innovation Hub, with four rooms and five
sensors. The image comes with them already loaded, so the Studio shows them from the first
start.

## Quick start

You need Docker with Docker Compose, and a Gemini API key from Google AI Studio for the
mapping creator.

```bash
cp .env-template .env      # then put your key in .env
docker compose up -d
```

The first start downloads the image. Then open <http://localhost:9091>. The documentation
of the platform opens from there, under **Documentation**.

## Tutorials

1. [The repository](tutorials/1-the-repository.md): the reference data the service links
   every observation to, and adding a sensor from an installer's note.
2. [Author a mapping](tutorials/2-author-a-mapping.md): get a mapping script for one sensor
   message and check that its output is valid SAREF.
3. [Deploy a running mapping](tutorials/3-deploy-a-running-mapping.md): run that script on
   every message from a Kafka topic, and look at its metrics.
4. [Connect to the Knowledge Engine](tutorials/4-connect-to-knowledge-engine.md): register
   SEA-URCHIN with a Knowledge Engine and send observations to another application.

Each tutorial carries on from the one before.
