# MYRTUS Healthcare use case: a TOSCA Designer example

This repository is a [Modelio](https://github.com/ModelioOpenSource/Modelio) project. It models the **MYRTUS
Healthcare use case**, VR telerehabilitation sessions, in TOSCA with
[TOSCA Designer](https://github.com/Modelio-R-D/ToscaDesigner). It also holds the attack tree of a session, made
with the Attack Tree Designer module.

Use it as learning material once you know the basics. It shows how to:

- split an application into **several TOSCA models**, one per deployment step, each exported as its own CSAR;
- describe **Kubernetes-style deployments** with node template properties: ports, CPU and memory, environment
  variables, target clusters;
- leave choices to the orchestrator with **placeholder** compute nodes and values.

| | |
| --- | --- |
| Modelio | Open Source 5.4.1 |
| TOSCA Designer | 0.6.01 (included in the project) |
| TOSCA output | TOSCA Simple Profile in YAML 1.3 (2.0 on request) |
| Other MYRTUS use cases | [Face Application](https://github.com/Modelio-R-D/MyrtusFaceAppToscaDesigner) (start there), [Safe Traffic Management](https://github.com/Modelio-R-D/SafeTraffic_TNO_02052025) (mobility) |

New to TOSCA Designer? Start with the tutorial
[Your first topology](https://github.com/Modelio-R-D/ToscaDesigner/blob/main/docs/Usage.md#your-first-topology),
then the [Face Application](https://github.com/Modelio-R-D/MyrtusFaceAppToscaDesigner), which explains node types,
node templates and the CSAR export step by step. This page builds on them.

## Contents

- [The application](#the-application)
- [Open the project](#open-the-project)
- [A tour of the Modelio window](#a-tour-of-the-modelio-window)
- [Step 1: the node types](#step-1-the-node-types)
- [Step 2: health service provider boot-up](#step-2-health-service-provider-boot-up)
- [Step 3: a new game session](#step-3-a-new-game-session)
- [Step 4: placeholders, what the orchestrator fills in](#step-4-placeholders-what-the-orchestrator-fills-in)
- [Step 5: export the CSARs](#step-5-export-the-csars)
- [The attack tree](#the-attack-tree)
- [Try it yourself](#try-it-yourself)
- [Repository structure](#repository-structure)
- [License](#license)

## The application

A patient does rehabilitation exercises in virtual reality, at home or at the clinic. The session runs on a game
server, and virtual agents (VAs) guide the patient: a Unity character, driven by a Python "brain".

The deployment happens in two steps, so the project has two TOSCA models:

| TOSCA model (package) | When | What it deploys |
| --- | --- | --- |
| `health_sp_bootup` | when the health service provider starts its service | the game server, on a fog or cloud cluster |
| `new_game_session` | each time a session starts | a virtual agent: its Unity character and its brain |

## Open the project

1. Install Modelio Open Source 5.4.1: see
   [TOSCA Designer installation](https://github.com/Modelio-R-D/ToscaDesigner/blob/main/docs/Installation.md#downloads).
   You do not need to install any module: the project brings its own copies of TOSCA Designer and Attack Tree
   Designer (in `data/backups/modules`), and Modelio loads them when it opens the project.
2. Clone this repository into your Modelio workspace folder (by default `modelio/workspace` in your home folder):

   ```sh
   cd ~/modelio/workspace
   git clone https://github.com/Modelio-R-D/Myrtus-Healthcare-Use-Case.git MyrtusHealthcareUseCase_2026
   ```

3. Start Modelio. **MyrtusHealthcareUseCase_2026** is listed in the workspace: double-click it to open it. If
   Modelio was already running, use **File > Switch workspace** on the same folder, or restart it.

If Modelio cannot open the project and reports an index error (for example "page header magic not OK"), close
Modelio, delete the `.runtime` folder and every `.index` folder under `data`, and open the project again. They are
caches: Modelio rebuilds them.

## A tour of the Modelio window

![The Modelio window on the VA allocation topology, with the node type Myrtus-Compute selected](docs/images/ui-va-allocation-topology.png)

- **The model browser** (left). Under `myrtushealthcareusecase` are the two deployment steps, `health_sp_bootup`
  and `new_game_session`, and `threat_model`, which holds the attack tree. Each step holds a TOSCA model, the
  package `example.eu.myrtus.nodetypes` (blue icon). Its name is the TOSCA namespace of what it contains:
  - a service template;
  - a topology template;
  - the node types it uses, `Myrtus-Compute` and `MyrtusSWComponent` (T icon);
  - its diagrams.
- **The diagram** (center), with its **palette** on its left: here the topology palette, with **Templates** (node
  and relationship templates), **Artifacts**, **Requirement**, **Parameters**, **Attributes** and
  **Capabilities**.
- **The TOSCA Properties view** (bottom) shows the TOSCA fields of the selected element. Here the node type
  `Myrtus-Compute` is selected: it is **derived from** `Compute`, the TOSCA normative type for a machine. To change
  a field that takes a model element, click its value and press **Ctrl+Space**.

## Step 1: the node types

Both TOSCA models use the same two node types, shown on the left of each topology diagram:

- `Myrtus-Compute`, derived from the TOSCA `Compute`: a machine of the continuum (edge, fog or cloud);
- `MyrtusSWComponent`, derived from the TOSCA `SoftwareComponent`: a containerized service. It can connect to
  other services (requirement `connects`) and offers a `service` endpoint (capability). Its properties describe
  how to run the container:

```yaml
node_types:
  example.eu.myrtus.nodetypes.MyrtusSWComponent:
    properties:
      dockerImage:
        type: string
      port:
        type: integer
      ports:
        type: string
        required: false
      cpu:
        type: string
        required: false
      memory:
        type: string
        required: false
      args:
        type: string
        required: false
      env:
        type: string
        required: false
      targetClusters:
        type: string
        required: false
    requirements:
      - connects:
          capability: tosca.capabilities.Endpoint
          relationship: tosca.relationships.ConnectsTo
          occurrences: [ 0, UNBOUNDED ]
    capabilities:
      service:
        occurrences: [ 1, UNBOUNDED ]
        type: tosca.capabilities.Endpoint
```

Each TOSCA model holds its own copy of the two node types, so that each CSAR is self-contained.

## Step 2: health service provider boot-up

The diagram **HealthServiceProvider topology** (in `health_sp_bootup`) deploys the game server:

![The HealthServiceProvider topology](docs/images/healthserviceprovider-topology.png)

- `game_server`, a `MyrtusSWComponent`, is **hosted on** (relationship `hostedOn`) `compute_fog_or_cloud_node_1`,
  a `Myrtus-Compute`.
- Its properties (**P** icon) say how to run it:

| Property | Value | Meaning |
| --- | --- | --- |
| `dockerImage` | `myrtus/game-server:latest` | the container image |
| `ports` | `game:UDP:7777:31777:NodePort` | port name, protocol, container port, exposed port, Kubernetes service type |
| `cpu`, `memory` | `2`, `2Gi` | the resources the container needs |
| `env` | `SERVER_NAME=<SERVER_NAME>; BACKEND_API_KEY=<secret:gs-backend-api-key>; ...` | the environment variables (see [Step 4](#step-4-placeholders-what-the-orchestrator-fills-in)) |
| `targetClusters` | `abi-cagliari,hiro-fmdc` | the clusters it may be deployed on |

In the CSAR:

```yaml
topology_template:
  node_templates:
    game_server:
      type: example.eu.myrtus.nodetypes.MyrtusSWComponent
      properties:
        dockerImage: "myrtus/game-server:latest"
        port: "7777"
        ports: "game:UDP:7777:31777:NodePort"
        cpu: "2"
        memory: "2Gi"
        env: "SERVER_NAME=<SERVER_NAME>; BACKEND_API_KEY=<secret:gs-backend-api-key>; MIRTO_ENDPOINT=<MIRTO_ENDPOINT>; ..."
        targetClusters: "abi-cagliari,hiro-fmdc"
      requirements:
        - host:
            node: compute_fog_or_cloud_node_1
            relationship: hostedOn
            capability: host
    compute_fog_or_cloud_node_1:
      type: example.eu.myrtus.nodetypes.Myrtus-Compute
  relationship_templates:
    hostedOn:
      type: tosca.relationships.HostedOn
```

The link `hostedOn` in the diagram became the `host` requirement of `game_server`, its source, and a relationship
template of type `tosca.relationships.HostedOn`.

## Step 3: a new game session

The diagram **VA_Allocation topology** (in `new_game_session`) deploys a virtual agent:

![The VA_Allocation topology](docs/images/va-allocation-topology.png)

- `python_va_brain` is the agent's brain (`myrtus/virtual-agent-brain:latest`). Its port
  `brain:TCP:5011:5011:ClusterIP` is only reachable inside the cluster.
- `unity_virtual_agent` is the character the patient sees (`myrtus/virtual-agent:latest`). It starts with the
  argument `--game-server <GAME_SERVER_PUBLIC_ADDRESS>`, so it joins the game server deployed in step 2.
- `unity_virtual_agent` **connects to** `python_va_brain` (relationship `connectsTo_brain`). This fills in the
  `connects` requirement of its node type, with the brain's `service` capability:

```yaml
    unity_virtual_agent:
      type: example.eu.myrtus.nodetypes.MyrtusSWComponent
      properties:
        port: "5001"
        dockerImage: "myrtus/virtual-agent:latest"
        args: "--game-server <GAME_SERVER_PUBLIC_ADDRESS>"
        cpu: "1"
        memory: "2Gi"
      requirements:
        - host:
            node: any_cluster_compute_node
            relationship: hostedOn_2
            capability: host
        - connects:
            node: python_va_brain
            relationship: connectsTo_brain
            capability: service
```

- Both are **hosted on** `any_cluster_compute_node`.

## Step 4: placeholders, what the orchestrator fills in

This model does not decide everything. It leaves what is only known at deployment time to the orchestrator (in
MYRTUS, MIRTO):

- **Placeholder compute nodes.** `compute_fog_or_cloud_node_1` and `any_cluster_compute_node` have no properties:
  they do not stand for a given machine. The orchestrator chooses one, among the `targetClusters` when they are
  given.
- **Placeholder values** in `<...>`, such as `<SERVER_NAME>` or `<GAME_SERVER_PUBLIC_ADDRESS>`, are filled in at
  deployment time.
- **Secrets** in `<secret:...>`, such as `<secret:gs-backend-api-key>`, name a secret that the orchestrator keeps.
  The model never contains the keys themselves.

This is a good practice for any TOSCA model: describe what the application needs, and let the platform decide
where it runs and provide what it alone knows.

## Step 5: export the CSARs

Each TOSCA model gives its own CSAR. For each step:

1. In the model browser, right-click the package `example.eu.myrtus.nodetypes` under `health_sp_bootup` (or under
   `new_game_session`) and choose **TOSCA Designer > Export**.
2. Choose a folder and a file name ending in `.csar`, and click **Save**.

TOSCA Designer shows **Success**. Each CSAR holds `TOSCA-Metadata/TOSCA.meta` and, in `_definitions/`, the
topology (`HealthServiceProvider_Topology_Template.tosca` or `VA_Allocation_Topology_Template.tosca`) and its two
node types. Open the `.csar` with any zip tool to read them.

The diagrams **HealthServiceProvider service template** and **VA_Allocation service template** hold only the
service template that contains each topology.

## The attack tree

An **attack tree** breaks an attacker's goal down into the ways to reach it. The package `threat_model` holds one,
made with Attack Tree Designer (not TOSCA Designer), for the goal *Disruption of a VR telerehabilitation session due
to cyberattack*:

![The attack tree](docs/images/attack-tree.png)

- The goal is at the top. The gates below each node combine its children: here, any one child is enough.
- Three attack surfaces: the **game server**, the **virtual agents** and the **patient devices**.
- Each leaf is a concrete attack (denial of service, session hijacking, health data leakage, rogue VA requests,
  sensor data spoofing, malicious actuator commands...), with a note naming its **countermeasure**.
- **Green** attacks are countered by one of the four countermeasures developed in MYRTUS (hash, encryption-decryption,
  key exchange, digital signature). **Beige** ones only have a proposed countermeasure (DDoS protection, malware
  detection by AI, side-channel secure library).

Attack Tree Designer has its own palette, with the **Attack Tree** tools (attacks, gates, countermeasures) and
**Notes**:

![The attack tree in Modelio, with the Attack Tree palette](docs/images/ui-attack-tree.png)

The countermeasures are not in the TOSCA topologies yet: see the exercise below, and the
[Mobility use case](https://github.com/Modelio-R-D/SafeTraffic_TNO_02052025#step-4-security-from-the-attack-tree-to-the-topology),
which models them.

## Try it yourself

1. **Scale the game server.** Give `game_server` 4 CPUs and `4Gi` of memory. Export `health_sp_bootup`, and find
   the new values in the CSAR.
2. **Add a cluster.** Add a cluster name to the `targetClusters` of `game_server`.
3. **Add a second agent.** In `new_game_session`, add a second Unity agent, `unity_virtual_agent_2`, that connects
   to the same brain. Export, and check its `connects` requirement.
4. **Model a countermeasure.** In `new_game_session`, add a node type `MyrtusSecurityCounterMeasure` and a node
   template `EncryptionDecryption` of that type, attached (**AttachesTo**) to `python_va_brain`: this answers the
   man-in-the-middle attack on the virtual agents.
5. **Audit a topology.** Right-click a TOSCA model package and choose **TOSCA Designer > Audit topology**. The
   report lists architectural risks. The placeholder compute nodes give no hardware details, so expect few
   findings.

Undo your changes before you pull a newer version of this repository, or work on a branch.

## Repository structure

```
.
├── project.conf                     the Modelio project descriptor
├── docs/images/                     the pictures of this page
└── data/
    ├── fragments/
    │   ├── MyrtusHealthcareUseCaseV2/ the model (.exml files)
    │   ├── MyrtusNodeTypes 2.0.00/  the MYRTUS node types
    │   ├── ToscaLibrary 0.0.05/     the TOSCA normative types
    │   └── ToscaDesigner/, AttackTreeDesigner/  the modules' own model content
    ├── backups/modules/             the modules the project uses
    └── .config/                     diagram styles and themes
```

Edit the model in Modelio, not the `.exml` files: they are Modelio's own XML format.

## License

GNU General Public License v3.0: see [LICENSE](LICENSE).

This work is part of the [MYRTUS Horizon Europe project](https://myrtus-project.eu/) (Grant No. 101135183).
