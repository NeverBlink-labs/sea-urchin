# Tutorial 3: deploy a running mapping

In [Tutorial 2](2-author-a-mapping.md) you got a mapping script that works on one sample.
Here you turn it into a running pipeline: it reads every new message from a Kafka topic,
maps it to SAREF, checks it and writes the result to another topic. You also see where
its metrics are.

It takes about 10 minutes. It continues from the end of Tutorial 2: the service runs, and
the mapping creator shows **Mapping complete**.

## 1. Add a Kafka broker

The compose file can also start a Kafka broker for testing. Start it next to the running
service:

```bash
docker compose --profile kafka up -d
docker compose ps
```

`docker compose ps` lists two containers: `sea-urchin` and `kafka`. The service keeps
running.

## 2. Create the pipeline

On the mapping creator's page from Tutorial 2, click **Create a running pipeline**. If
you closed that page, make the mapping again as in Tutorial 2, steps 2 to 4.

![The Create pipeline dialog](images/deploy-1-dialog.png)

Fill it in:

- **Name**: `hub`. The pipeline, its script and its metrics are stored under
  `store/mapper/hub`.
- **Data comes from**: **Kafka**, topic `hub-readings`, broker host `kafka`, port `9092`.
  `kafka` is the broker's name inside the compose network.
- **Turtle goes to**: **Kafka topic**, `hub-saref`.
- Leave **Start it now** checked.

![The dialog filled in for Kafka](images/deploy-2-kafka.png)

Click **Create pipeline**. Before it saves anything, the service runs the stored script on
the sample once more and checks that it gives the same result as the run you saw.

![The pipeline is created and running](images/deploy-3-created.png)

The pipeline is **running**. The dialog repeats where messages go in and out, and the
name of its metrics.

## 3. Send a message

Open two terminals in this repository's folder.

In the first one, watch the output topic. The command waits and prints whatever arrives:

```bash
docker compose exec kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic hub-saref
```

In the second one, send a new message from the same sensor, fifteen minutes later than the
sample, with other values. Kafka takes one message per line:

```bash
echo '{"device": "env-sensor-01", "room": "HUB-1-01", "time": "2026-11-03T09:30:00Z", "readings": {"temperature_c": 21.6, "humidity_pct": 39, "co2_ppm": 655}}' | docker compose exec -T kafka /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic hub-readings
```

Here the console producer plays the sensor. In real use, configure your device, or the
gateway it reports to, to publish its messages to this topic, and they are mapped the
same way. The dialog also offers MQTT and HTTP for devices that speak those.

Both commands may print a warning with `UNKNOWN_TOPIC_OR_PARTITION` the first time. That
is Kafka creating the topic. It is harmless.

Within a second the first terminal shows the message as SAREF Turtle: temperature
21.6 °C, humidity 39 percent, CO2 655 PPM, at 09:30.

![The mapped message in the output topic](images/deploy-4-output.png)

The pipeline reads the topic from the start, so messages sent before it started are
mapped too.

## 4. Metrics

Each pipeline made this way counts what it does. The counters are on port 9090, in the
Prometheus text format, so Prometheus or Grafana can read them directly:

```bash
curl -s localhost:9090/metrics | grep store_mapper_hub
```

![The pipeline's metrics](images/deploy-5-metrics.png)

- `records_in_total`: messages received.
- `records_out_total`: messages delivered as checked RDF.
- `records_failed_total`: messages the script could not map, for example broken JSON.
- `validation_failed_total`: messages that were mapped but failed the schema or SHACL
  checks.
- `mapping_latency_seconds`: how long each message took from arrival to checked RDF, as a
  histogram.

Send a message that is not JSON, `echo 'hello' | docker compose exec -T kafka ...` with
the same producer command, and `records_failed_total` goes up by one. The pipeline goes on
with the next message.

## 5. The pipeline in the Studio

Open **Project** in the Studio, then **Pipelines**, and `store/mapper/hub`.

![The pipeline in the project editor](images/deploy-6-editor.png)

**Steps** lists every step in order: read from Kafka, count, parse JSON, run your script,
check against the schema, turn into RDF, check against SHACL, and so on to the output.
Under each `error.divertTo` are the steps for messages that fail: they are counted and
logged.

From here you can:

- **Stop** and **Restart** the pipeline.
- Change the steps in **Open graph editor**, then **Publish** the change. Each published
  version is kept, and **earlier versions** takes you back to one.
- Edit the mapping script itself: it is the model `store/mapper/hub` under **Models**.
  After changing it, restart the pipeline.

Stored pipelines are files in the `store/` folder next to the compose file, so they
survive a restart of the container and can be backed up or copied.

## Clean up

```bash
docker compose --profile kafka down
```

This stops and removes the service and the broker, with the messages in Kafka. `store/`
keeps the pipeline. Add `-v` to also remove the repository's volume, so the next start
begins from the copy in the image.

## Next

[Tutorial 4](4-connect-to-knowledge-engine.md) sends mapped observations to a Knowledge
Engine.
