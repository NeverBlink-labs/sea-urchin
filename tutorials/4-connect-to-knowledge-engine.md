# Tutorial 4: connect to the Knowledge Engine

The [Knowledge Engine](https://github.com/TNO/knowledge-engine) (KE) is TNO's software that
HEDGE-IoT uses to exchange data between applications. Each application registers with it
as a *knowledge base* and says what data it sends or wants, as a graph pattern. When one
sends data, the KE passes it to every application whose pattern matches.

In this tutorial SEA-URCHIN registers with a KE as a sender of SAREF observations, a small
receiver registers as an application that wants them, and one sensor message goes from
SEA-URCHIN through the KE to the receiver.

It takes about 15 minutes. You need:

- This repository and Docker with Docker Compose, as in
  [Tutorial 1](1-the-repository.md). Run the commands from this repository's folder.
- `curl` and [`jq`](https://jqlang.org).

No LLM key is needed: the mapping used here is part of the service.

## 1. Start the service and a Knowledge Engine

The compose file can start a KE next to the service: TNO's smart connector 1.5.0, on its
own:

```bash
docker compose --profile ke up -d
docker compose ps
```

`docker compose ps` lists `sea-urchin` and `knowledge-engine`. If the service from
Tutorial 3 still runs, this adds the KE to it.

The KE's REST API is on port 8280. Ask it which knowledge bases it knows:

```bash
curl -s localhost:8280/rest/sc
```

`[]`: none yet. The KE keeps nothing across a restart, so after it restarts every
application registers again.

To use another KE, such as the one of your HEDGE-IoT pilot, see
[Using another Knowledge Engine](#using-another-knowledge-engine) at the end.

## 2. Register SEA-URCHIN

Registration has two parts. First the knowledge base: who SEA-URCHIN is.

```bash
curl -s -X POST localhost:8280/rest/sc -H 'Content-Type: application/json' -d '{
  "knowledgeBaseId": "https://neverblink.eu/sea-urchin",
  "knowledgeBaseName": "sea-urchin",
  "knowledgeBaseDescription": "SAREF observations mapped by sea-urchin"
}'
```

Then the knowledge interaction: what it sends. SEA-URCHIN writes this part itself, from
its observation model:

```bash
curl -s -X POST localhost:9091/meta/get-model-feature -H 'Content-Type: application/json' \
  -d '{"modelKey": "ke/observation", "feature": "keKnowledgeInteraction"}' > interaction.json
jq -r .argumentGraphPattern interaction.json
```

![The graph pattern SEA-URCHIN sends with](images/ke-1-pattern.png)

The pattern is SAREF: an observation with its feature of interest, the device that made
it, the property it observes, a timestamp and a result with a value and a unit. Each
`?name` is a variable. What SEA-URCHIN sends is a value for each variable, per
observation.

Register it as a *POST* interaction, one that sends data, named `post-observations`:

```bash
jq '. + {knowledgeInteractionName: "post-observations"}' interaction.json |
  curl -s -X POST localhost:8280/rest/sc/ki -H 'Content-Type: application/json' \
    -H 'Knowledge-Base-Id: https://neverblink.eu/sea-urchin' -d @-
```

The KE answers with the interaction's id,
`https://neverblink.eu/sea-urchin/interaction/post-observations`. The service posts with
this id.

![SEA-URCHIN registered](images/ke-2-register.png)

## 3. Start a receiver

The receiver stands for any application that wants the observations. It registers in the
same two parts, with the same pattern, as a *REACT* interaction: one that is called when
matching data arrives. Open a second terminal in the same folder:

```bash
curl -s -X POST localhost:8280/rest/sc -H 'Content-Type: application/json' -d '{
  "knowledgeBaseId": "https://example.org/receiver",
  "knowledgeBaseName": "receiver",
  "knowledgeBaseDescription": "Receives SAREF observations"
}'
jq '{knowledgeInteractionType: "ReactKnowledgeInteraction",
     knowledgeInteractionName: "receive-observations", argumentGraphPattern}' interaction.json |
  curl -s -X POST localhost:8280/rest/sc/ki -H 'Content-Type: application/json' \
    -H 'Knowledge-Base-Id: https://example.org/receiver' -d @-
```

Now let it wait for data. The loop below asks the KE for the next delivery (the KE holds
the request open for up to 30 seconds), prints each observation, and confirms receipt.
The KE waits 10 seconds for that confirmation, so this has to be a script, not commands
typed by hand.

```bash
kb=https://example.org/receiver
while true; do
  request=$(curl -s localhost:8280/rest/sc/handle -H "Knowledge-Base-Id: $kb")
  [ -n "$request" ] || continue
  echo "$request" | jq -r '.bindingSet[] | "\(.made_by) \(.observes): \(.result_value) \(.result_unit)"'
  echo "$request" | jq '{handleRequestId, bindingSet: []}' |
    curl -s -o /dev/null -X POST localhost:8280/rest/sc/handle -H 'Content-Type: application/json' \
      -H "Knowledge-Base-Id: $kb" -H "Knowledge-Interaction-Id: $(echo "$request" | jq -r .knowledgeInteractionId)" -d @-
done
```

It prints nothing until data comes. Leave it running.

Back in the first terminal, the KE now knows both:

```bash
curl -s localhost:8280/rest/sc | jq -r '.[].knowledgeBaseName'
```

The service shows the same list at `localhost:9091/ke/sc`, through its own connection to
the KE.

## 4. Send an observation

`POST /ke/observation` takes a message from the sample building's sensors, maps it to SAREF
with a mapping that comes with the service, checks it, turns each observation into values
for the pattern's variables and posts them to the KE. Send the message from Tutorial 2:

```bash
curl -s --data-binary @data/env-sensor-01.json \
  localhost:9091/ke/observation | jq '.exchangeInfo[] | {knowledgeBaseId, status}'
```

The KE's answer lists every application it delivered to: the receiver, `SUCCEEDED`.

![The KE delivered to the receiver](images/ke-3-post.png)

The receiver's terminal shows the three observations of the message, in any order:
temperature 21.4 °C, CO2 612 PPM and relative humidity 38 percent, each from the sensor
`env-sensor-01`.

![The receiver got three observations](images/ke-4-receiver.png)

If the receiver is registered but its loop is not running, the post takes 10 seconds and
the receiver's status is `FAILED` with a `TimeoutException`: the KE waited for it in vain.
With no receiver registered at all, `exchangeInfo` is empty: no application wanted the
data.

## Using another Knowledge Engine

The service reaches the KE at `http://knowledge-engine:8280`. To use another one, copy the
service's settings out of the running service:

```bash
docker compose cp sea-urchin:/project/rusalka.yml .
```

In that copy, find the module entry named `ke` and give it the addresses:

```yaml
  - path: modules/ke
    name: ke
    params:
      keScUrl: https://ke.example.org/rest/sc
      kePostUrl: https://ke.example.org/rest/sc/post
```

Put the file into the service with a `docker-compose.override.yml` next to
`docker-compose.yml`:

```yaml
services:
  sea-urchin:
    volumes:
      - ./rusalka.yml:/project/rusalka.yml
```

and start it again: `docker compose up -d`.

Register at that KE as in step 2, with its address in place of `localhost:8280`. If you
register under another knowledge base id or interaction name, set `keKnowledgeBaseId` and
`keKnowledgeInteractionId` under `params` too, to the ids the KE returns.

## If something is not right

- `"Only one connection per Knowledge-Base-Id is allowed"` when the receiver starts: an
  earlier receiver loop is still connected, or was stopped less than 30 seconds ago. Stop
  the other one, or wait 30 seconds.
- The post answers `422` with `"HTTP response has error status 404 Not Found"`: the KE
  does not know SEA-URCHIN, usually because it has restarted (`curl -s
  localhost:8280/rest/sc` gives `[]`). Register again, steps 2 and 3.

## Clean up

```bash
docker compose --profile ke --profile kafka down
```
