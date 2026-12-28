# Tutorial 2: author a mapping

In this tutorial you take one message from a climate sensor and get a mapping script that
turns it into SAREF data. The AI writes the script, the service runs it and checks the
result. At the end you have a script that passed every check.

It takes about 10 minutes. You need:

- Docker with Docker Compose.
- This repository, cloned or downloaded. Run every command in these tutorials from its
  top folder. The container image comes from the [HEDGE-IoT App Store](https://store.haslab-dataspace.pt/#/apps/app-details/32292112-f49f-4770-83fd-b006ccf5395e). Docker downloads it
  on the first start, for amd64 or arm64, so a Raspberry Pi works too.
- An API key for an LLM. The service uses Google Gemini unless told otherwise, so a
  Gemini key from [Google AI Studio](https://aistudio.google.com/apikey) works as it is.
  Any other service with an OpenAI-compatible API works too: OpenAI, Mistral, or a model
  you run yourself with vLLM or Ollama. See [Using another LLM](#using-another-llm).
  The mapping creator sends the sample to the LLM to write the script, so use only data
  you are allowed to send there.

## 1. Start the service

If the service from [Tutorial 1](1-the-repository.md) still runs, skip to step 2.

Copy `.env-template` to `.env` and put your key after `LLM_API_KEY=`. Then:

```bash
docker compose up -d
```

The first start downloads the image. The service then needs about a minute.
`docker compose logs -f sea-urchin` shows its progress.

Open <http://localhost:9091> in a browser. If the service runs on another machine, use
its address instead of `localhost`, and make sure both ports, 9090 and 9091, are reachable:
the page on 9091 calls the service on 9090.

![The Studio home page](images/mapping-1-home.png)

Open **Mapping creator**.

## 2. Pick the target

The mapping creator has three steps. The first is the target: what kind of data the
script should produce.

Under **Favorites**, click **SAREF observation**. It fills in everything for this step:

- **Target ontology** `urchin/local/observation` and **Target class** `Observation`:
  every reading in the message becomes one SAREF observation.
- **Repository from which to pull instances** `sea_urchin`: the place where the sensors,
  rooms, properties and units already are ([Tutorial 1](1-the-repository.md) shows them).
  The script links each observation to them instead of making new ones.
- **Extra validation** `urchin/saref/saref-core`: the result is also checked against the
  official SAREF rules.

![Step 1 with the SAREF observation favorite](images/mapping-2-target.png)

Click **Next**.

## 3. Add the sample

The second step is the input. The sample is `data/env-sensor-01.json`. It is one message
from the climate sensor in the meeting room of the sample building: temperature, humidity
and CO2 at one moment. Print it and copy it:

```bash
cat data/env-sensor-01.json
```

```json
{
  "device": "env-sensor-01",
  "room": "HUB-1-01",
  "time": "2026-11-03T09:15:00Z",
  "readings": {
    "temperature_c": 21.4,
    "humidity_pct": 38,
    "co2_ppm": 612
  }
}
```

Leave **A data source (API)** and **JSON** selected, and paste the message into **Sample
input**.

The sample is enough on its own, but a sentence about your data helps the AI where the
field names leave room for guessing. Add **Instructions and context** and paste:

```
Each key under readings is one reading, so this message gives three observations. device and room are the names of the sensor and the room in the repository.
```

![Step 2 with the sample and the instructions](images/mapping-3-input.png)

Click **Create mapping**.

## 4. Run it

The third step shows each stage of the run:

1. The AI writes a script and the service runs it on the sample.
2. The records the script produced are collected.
3. They are checked against the target's schema.
4. They are built as graph objects (RDF).
5. They are checked against the target ontology's rules (SHACL).
6. They are also checked against the extra ontology, SAREF core.

![The run in progress](images/mapping-4-progress.png)

If a stage fails, the error goes back to the AI and it tries again, up to five attempts.
This sample usually passes at the first attempt, in under a minute.

## 5. Check the result

**Mapping complete** means the script passed every check. The table shows what it made
from the sample: three observations, one per reading, each linked to the sensor
`EnviroSense 3 env-sensor-01`, to the room `HUB-1-01` and to the property it measured.
Each value has its unit: 612 PPM, 38 percent relative humidity, 21.4 °C.

![The finished mapping](images/mapping-5-result.png)

Open **Attempt 1** to see every check with its time:

![All checks passed](images/mapping-6-checks.png)

Open **Script and data (advanced)** at the bottom. **Generated mapping script** is the
script itself, in [Jsonnet](https://jsonnet.org). It is plain text: you can read it, and
it does exactly the same on every message of this shape.

![The generated script](images/mapping-7-script.png)

**Knowledge graph** is the result as RDF (Turtle), in SAREF terms: `saref:Observation`,
`saref:hasResult`, `saref:isMeasuredIn` and so on.

![The result as RDF](images/mapping-8-graph.png)

## If something is not right

- **Request corrections**: say in plain words what is wrong ("the temperature unit should
  be Kelvin"), and the AI changes the script and runs the checks again.
- **Back to inputs**: change the sample or the instructions and run again.

## Using another LLM

The service reaches the LLM through a model block: the address of an OpenAI-compatible
API, the model's name and the key. To use another one, write a block next to the compose
file, for example `my-llm.yml` for OpenAI:

```yaml
type: llm
llmModel: gpt-4.1-mini
baseUrl: https://api.openai.com/v1/
apiKey: !secret llm/apiKey
```

`llm/apiKey` is the key you put in `.env` as `LLM_API_KEY`. For a model you run yourself,
put its address in `baseUrl`, for example `http://ollama:11434/v1/` for Ollama, and its
name in `llmModel`.

Then tell the mapping creator, and the document import of the Studio, to use it. Their
settings are in the service's `rusalka.yml`. Copy it out of the running service:

```bash
docker compose cp sea-urchin:/project/rusalka.yml .
```

In that copy, find the module entries named `mapper` and `ie`. Each has a `model` under
`params`. Set both to `myLlm`:

```yaml
    name: mapper
    credentials: !secret rusalkaToken
    params:
      model: myLlm
```

Then put both files into the service, with a `docker-compose.override.yml` next to
`docker-compose.yml`:

```yaml
services:
  sea-urchin:
    volumes:
      - ./rusalka.yml:/project/rusalka.yml
      - ./my-llm.yml:/project/model/myLlm.yml
```

and start it again: `docker compose up -d`.

## Next

The script works on the sample. To run it on live data from MQTT, Kafka or HTTP, click
**Create a running pipeline** and follow [Tutorial 3](3-deploy-a-running-mapping.md).
