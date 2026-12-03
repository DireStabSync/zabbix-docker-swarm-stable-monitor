# zabbix-docker-swarm-stable-monitor
Zabbix + Docker Swarm monitoring with persistent history. Solves container recreation/migration data loss using native LLD, stable keys, and Portainer API. Includes Grafana dashboards.

[![Zabbix Version](https://img.shields.io/badge/Zabbix-6.2%2B-red)]()
[![Grafana](https://img.shields.io/badge/Grafana-13.0.2%2B-orange)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)]()

A ready-to-use solution for continuous Docker Swarm monitoring in Zabbix. Eliminates the issue of metric history (`itemid`) loss during container restarts and migrations. Built exclusively on native Zabbix features and the Portainer API.

## 🏗️ Architecture

![Architecture Diagram](images/final_1.png)
*Item prototype. The "Key" field uses the stable macro `{#STABLE.KEY.METR}` (history is not broken). The "URL" field contains the dynamic `{#ID}`. The "Headers" field contains `X-PortainerAgent-Target` to proxy the request to the correct node.*

---

The project is built on the **"Holy Trinity of Swarm Monitoring"** — three Zabbix mechanisms that work together to solve the broken graphs issue:

1. **Stable Key (`{#STABLE.KEY.METR}` / `{#STABLE.KEY.ORCH}`)**
   Using JavaScript preprocessing, only the stable parts (service name and slot number) are extracted from the container name (which contains the volatile `task.id`). This key **is stored in the Zabbix database as an immutable `itemid`**. As a result, Zabbix always appends new data to the same history, even if the container is recreated.
2. **Routing Header (`X-PortainerAgent-Target`)**
   Since a container can migrate, the Zabbix Server does not know which physical node it is on. The `X-PortainerAgent-Target` header passes the current node name to the Portainer API, forcing it to proxy the request to the correct Docker Daemon.
3. **Data Aggregation (`host/key`)**
   Zabbix Agent 2 runs on every physical node, locally collecting a JSON list of containers. Using a Calculated item and the `concat` function, these JSON arrays are gathered from all nodes into a single virtual orchestrator host. This allows LLD to see containers from the entire cluster in one place.

---
![Architecture Diagram](images/arch.png)
*Full architecture diagram. The orchestrator node queries the Portainer API and creates virtual hosts for each stack via `LLD_HOST`. Inside each stack host, two channels run from the `LLD_STACK` template: orchestration (tracks tasks) and metric (aggregates data via `host/key`). Ultimately, the stable key preserves continuous history, and Grafana renders the graphs.*

## 📊 Examples

![](images/pruf.png)
*Result: A stack dashboard in Grafana. Metric lines (CPU, memory, network) are continuous, despite container migration between nodes (visible on the `Node location` panel). Red dotted lines are event annotations from Zabbix (restarts and migrations).*

---
![](images/all_1.png)
*The "Memory Overview" dashboard for related services. The top panel shows the TOP-10 containers by memory consumption. The bottom panels show consumption graphs for each service. This format allows you to identify long-term trends and find slow memory leaks that are invisible over short time intervals.*

## 🛡️ Security & Native Mechanisms

The project **does not use** third-party scripts, binaries, or dangerous Zabbix functions.

**What is NOT used:**
* ❌ `UserParameter` — no custom commands via Zabbix Agent.
* ❌ `External checks` — no scripts in `externalscripts` on the Zabbix Server.
* ❌ `system.run` and `ssh.run` — dangerous keys.
* ❌ Privileged C-modules.
* ❌ Custom plugins.

**What IS used:**
* ✅ **Zabbix Agent 2** (Docker plugin) — collecting raw data on nodes.
* ✅ **Portainer Agent** on each node — routing stats requests (`X-PortainerAgent-Target`).
* ✅ **HTTP Agent** — querying the Portainer API.
* ✅ Inside Zabbix: LLD, Dependent, and Calculated items — data normalization.
* ✅ **Grafana** (Zabbix plugin) — visualization.

## 📂 Repository Structure

*   **[`/templates`](templates/)** — Ready-to-import export file (Docker Cluster LLD.yml). Contains three templates in the Docker Cluster LLD group and imports in one go.
*   **[`/grafana-dashboards`](grafana-dashboards/)** — JSON files of ready-to-use Grafana dashboards (stack-detail, memory-overview, cpu-overview).
*   **[`/docs`](docs/)** — Detailed documentation. Start with **[SETUP_GUIDE.md](docs/SETUP_GUIDE.md)**.

## ⚙️ Requirements

*   **Zabbix Server:** 6.2+ (tested on 6.2.9)
*   **Zabbix Agent 2:** 6.0.42+ (tested on 6.0.42)
*   **Docker Engine:** 26.1+ (tested on 26.1.3)
*   **Docker API:** 1.45+
*   **Portainer:** API access enabled (tested on 2.20.3)
*   **Grafana:** 13.0.2+ (tested on 13.0.2)
*   **Zabbix Plugin for Grafana:** `alexanderzobnin-zabbix-app` 6.12.0+ (tested on 6.12.0)
*   **Permissions:** `zabbix` user in the `docker` group on each node. `root`/`sudo` privileges for initial setup.
*   **Network:** Zabbix Server must have access to the Portainer API; Portainer must have access to the Portainer Agent on each node (standard overlay network).

## 🚀 Quick Start

The entire setup takes about 15 minutes. Here is a quick checklist.

📖 **For a detailed step-by-step guide (with screenshots, environment checks, and commands), refer to [SETUP_GUIDE.md](docs/SETUP_GUIDE.md).**

### 1. Preparation
- Ensure that **Zabbix Agent 2** is running on all Swarm nodes and the `zabbix` user is added to the `docker` group.
- In Portainer, create a service user and generate an **API key** (`ptr_...`).

### 2. Import
- Download the [`Docker Cluster LLD.yml`](templates/Docker%20Cluster%20LLD.yml) file.
- Import it into Zabbix (**Configuration → Templates → Import**).

### 3. Macro Configuration
Go to **Administration → General → Macros** and set the global variables:
- `{$PORTAINER_URL}` — your Portainer URL.
- `{$PORTAINER_ENDPOINT_ID}` — the environment ID.
- `{$PORTAINER_GLOBAL_API_KEY}` — your API key (must be of `Secret text` type).

Generate the `{$NODES.HOSTNAMES}`, `{$NODES.MAP}` macros and the `concat` formula (generation commands are in [SETUP_GUIDE.md](docs/SETUP_GUIDE.md)) and paste them into the `Docker Cluster LLD_STACK` template.

### 4. Linking and Launch
- Link the **`Docker Cluster LLD_NODE`** template to your physical nodes.
- Create a virtual host `Docker_Swarm_Orchestrator` (without an interface) and link the **`Docker Cluster LLD_HOST`** template to it.
- Wait a couple of minutes or click "Execute now" on the `Get Swarm Tasks (raw)` item. Stack hosts will appear in the `Docker Cluster Stacks` group.

## 💡 Alternative: Cluster-only Version (Only Portainer)

The current template relies on a static node list: `{$NODES.HOSTNAMES}` and `{$NODES.MAP}` macros, as well as the `concat` formula for JSON assembly.
Architecturally, a variant that works only with cluster-level Portainer endpoints is possible — without a manual list and without `concat`.
The concept remains the same: a stable key decoupled from the delivery channel.

**What's the difference?**

In both cases, metrics and orchestration (Swarm tasks, migration and Task ID change triggers) go through the Portainer API. This means if Portainer goes down, both metrics and events stop flowing in both variants.

- **Hybrid (current).** Container discovery works via Zabbix Agent 2 on the nodes, so during a short Portainer downtime the system still "sees" the containers. *Cost:* the node list must be maintained manually.
- **Cluster-only.** No need to edit the list when scaling; simpler setup. *Cost:* if Portainer goes down, everything disappears — metrics, events, and the container inventory.

If you have many nodes that change frequently and Portainer downtime is not critical for you, the cluster-only version makes sense.
If it's more important for the system to keep tracking containers during Portainer outages, the current template is more reliable in this specific scenario.

*I will develop the cluster-only version only if there is a real need — if you need it, please open an issue describing your environment. Otherwise, it will remain as is.*

## 📚 Publications

![Zabbix vs Docker Swarm](images/ring.png)
*The architecture and the story behind this project are described in a series of articles on Habr (in Russian). The image below is the visual metaphor used in the series: Zabbix (Balrog) reaching Docker Swarm (Gandalf) via the X-PortainerAgent-Target header.*

The architecture and the story behind the creation of this project are described in a series of articles on Habr (in Russian):
* [Circle One: Pain and the Lost Anchor](https://habr.com/ru/articles/1109542/)
* [Circle Two: Six Attempts, One Key](https://habr.com/ru/articles/1110414/)
* [Circle Three: Divide and Conquer](https://habr.com/ru/articles/1111128/)
* [Purgatory: How to Do It Right](https://habr.com/ru/articles/1112152/)
* [Gates of Paradise: Visualization and Dashboards](https://habr.com/ru/articles/1112998/)

---
*If this solution helped you set up stable monitoring, please star the repository.*
