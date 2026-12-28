# Tutorial 1: the repository

A sensor message says little on its own: a sensor name, a few values. To turn it into
useful SAREF data, the service has to know which sensor that is, which room it is in, what
it measures and in which units. That knowledge lives in the service's repository, as
*reference data*. The mappings in the next tutorials link every observation to it.

In this tutorial you look at what the repository holds, and add two new sensors to it
from an installer's note.

It takes about 10 minutes. You need:

- Docker with Docker Compose.
- This repository, cloned or downloaded. Run every command in these tutorials from its
  top folder. The container image comes from the [HEDGE-IoT App Store](https://store.haslab-dataspace.pt/#/apps/app-details/32292112-f49f-4770-83fd-b006ccf5395e). Docker downloads it
  on the first start, for amd64 or arm64, so a Raspberry Pi works too.
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey), for the
  import in step 3.

## 1. Start the service

Copy `.env-template` to `.env` and put your key after `LLM_API_KEY=`. Then:

```bash
docker compose up -d
```

The first start downloads the image. After that the service needs about a minute. Then
open <http://localhost:9091>. If the service runs on another machine, use its address, and
make sure both ports, 9090 and 9091, are reachable: the page on 9091 calls the service on
9090.

## 2. Look around

Open **Repositories**. There is one, `sea_urchin`.

![The repositories](images/repo-1-list.png)

Open it. The data is split into graphs:

![The graphs of sea_urchin](images/repo-2-graphs.png)

- **Installed devices**: the sensors.
- **Physical properties**: what can be measured, such as air temperature or CO2
  concentration.
- **Physical spaces**: the buildings, floors and rooms.
- **States**: values a device reports as a state rather than a number, such as on or off.
- **Units of measure**: degrees Celsius, percent, PPM and so on.

The devices and spaces are a sample building, the Seaside Innovation Hub: two floors, four
rooms and five sensors. Replace them with your own when you use the service for real.

Open **Installed devices**. The table shows each sensor with its room (`in_space`), the
installation date, how it connects (`link_type`), its maker and model. Each column is a
field of the device model. Open a sensor to see all of its fields.

![The installed devices](images/repo-3-devices.png)

Go back and open **Physical spaces**. The rooms are shown as a tree, building, floor and
room:

![The rooms of the sample building](images/repo-4-spaces.png)

**Physical properties** is a tree too: CO2 concentration is a kind of amount of substance
fraction, a heating setpoint a kind of air temperature.

![The physical properties](images/repo-5-properties.png)

Properties and units use [QUDT](https://qudt.org) terms where QUDT has them, so the data
means the same to other SAREF tools.

## 3. Add sensors from a note

New sensors usually arrive as a document from the installer, not as a clean data feed.
For a handful of records like that, the service can read the document with the LLM and
turn it into objects, which you review before they are saved.

Open **Installed devices** again, make sure **Sensor** is selected on the left, and click
**Import data**. Choose **Import from a document**.

![Ways to import into Sensor](images/repo-6-import.png)

The document can be a PDF, a Word file or a scan (**Upload**, which needs the Docling
service: `docker compose --profile docling up -d`), or plain text. Under **Source
document**, switch to **Paste text** and paste the installer's note from
`data/install-note.txt` into **Text to extract from**:

```
Installation note, Seaside Innovation Hub - 1 December 2026

Two more EnviroSense 3 climate sensors went up today:

- env-sensor-04, serial ES3-204814, in the kitchen (HUB-0-02). Measures temperature, humidity and CO2. Connected over Wi-Fi.
- env-sensor-05 (serial ES3-204815) is in the open office, HUB-1-02. Temperature and humidity only. LoRaWAN.

Both are made by Acme Sensors and were installed on 1 December 2026.
```

![The note pasted](images/repo-7-paste.png)

Click **Extract objects**. The service gives the LLM the note, the fields of a Sensor and
the rooms and properties already in the repository, so the sensors can point at them.
The answer is checked against the device model. If the check fails, the error goes back
to the LLM and it tries again.

![Two sensors extracted](images/repo-8-result.png)

The result is two sensors, each in its room from the note, with the installation date and
the connection.

Nothing is saved yet. Check the rows: each one can be edited or removed from the menu at
its right end. If something is wrong across the board, **Request corrections** lets you say so
in plain words. Then click **Import 2 objects**.

The two sensors are now in **Installed devices**, next to the others:

![The new sensors in the repository](images/repo-9-imported.png)

From now on, a mapping that gets a message from `env-sensor-04` can link it to its room
and check that what it measures is one of its properties.

This is meant for a few records at a time. A full device list, hundreds of rows from an
export, is better handled like any other data feed, with a mapping:
[Tutorial 2](2-author-a-mapping.md) shows how, and its **SAREF sensor** favorite targets
devices.

## 4. Keep the changes

The repository is kept in a Docker volume, so the new sensors survive a restart of the
service. `docker compose down -v` removes the volume, and the next start begins again from
the sample data that comes with the image.

## Next

[Tutorial 2](2-author-a-mapping.md) writes a mapping for a sensor's messages. The service
from this tutorial can stay running: skip Tutorial 2's first step.
