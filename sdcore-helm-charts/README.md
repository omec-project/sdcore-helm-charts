<!--
SPDX-FileCopyrightText: 2026-present Aether Project (Part of Linux Foundation) <dev@lists.aetherproject.org>
SPDX-License-Identifier: Apache-2.0
-->

# Aether SD-Core

[Aether SD-Core](https://docs.sd-core.aetherproject.org/) is an open source,
cloud native 5G core for private 5G networks. It is based on 3GPP Release 18 and
is part of the [Aether project](https://aetherproject.org/), hosted by the Linux
Foundation.

This umbrella chart installs SD-Core on Kubernetes:

| Chart | What it deploys | Enabled by default |
|---|---|---|
| `5g-control-plane` | 5G control plane: AMF, SMF, NRF, AUSF, UDM, UDR, PCF, NSSF, AF, web console | Yes |
| `omec-user-plane` (`bess-upf`) | User plane function (UPF) based on BESS | Yes |
| `omec-sub-provision` | SimApp, which provisions subscribers and network slices | Yes |
| `omec-control-plane` | 4G control plane | No |
| `5g-ran-sim` | gNBSim, a gNB and UE simulator | No |

## Try it with Aether OnRamp

The easiest way to get a working network is
[Aether OnRamp](https://docs.aetherproject.org/onramp/overview.html). It installs
Kubernetes and this chart, and sets up the networking the UPF needs.

## Prerequisites

- A Kubernetes cluster with a default StorageClass, and Helm
- The [MongoDB operator](https://github.com/mongodb/mongodb-kubernetes), or an
  external MongoDB
- For the UPF: [Multus](https://github.com/k8snetworkplumbingwg/multus-cni), and
  network interfaces for N3 (access) and N6 (core)
- Only if you enable Kafka: the [Strimzi operator](https://strimzi.io)

## Install the control plane

Install the MongoDB operator, watching the namespace SD-Core will use:

```bash
helm repo add mongodb https://mongodb.github.io/helm-charts
helm install mongodb-kubernetes mongodb/mongodb-kubernetes \
  --namespace sdcore-5g --create-namespace \
  --set operator.watchNamespace=sdcore-5g
```

Create `myvalues.yaml`. This example is for a small test cluster: it leaves the
UPF out and turns off the production-sized resource requests.

```yaml
5g-control-plane:
  resources:
    enabled: false
  mongodb:
    password: <choose-a-password>
    resources:
      mongod:
        requests:
          cpu: 250m
          memory: 512Mi

omec-sub-provision:
  resources:
    enabled: false

omec-user-plane:
  enable: false
```

Then install the chart:

```bash
helm install sdcore-5g oci://ghcr.io/omec-project/sd-core \
  --namespace sdcore-5g -f myvalues.yaml
```

Check that the pods are running:

```bash
kubectl get pods -n sdcore-5g
```

## Add the UPF

Set `omec-user-plane.enable` to `true` and configure its interfaces, addresses and
routes for your network. See the
[UPF deployment guide](https://docs.sd-core.aetherproject.org/deployment/deploymentupf.html).

## Configuration

`5g-control-plane.mongodb.password` is the only value without a default that the
control plane needs. To use an external MongoDB instead, set
`5g-control-plane.mongodb.enabled` to `false`, and set `url` and `authUrl` under
`5g-control-plane.config.mongodb`.

The [5G deployment guide](https://docs.sd-core.aetherproject.org/deployment/deployment5G.html)
covers the other values, and the resource requests to keep in production.

## Learn more

- [SD-Core documentation](https://docs.sd-core.aetherproject.org/)
- [Source code](https://github.com/omec-project)
- [Report an issue](https://github.com/omec-project/sdcore-helm-charts/issues)
- [Aether Community Slack](https://aether5g-project.slack.com), channel `#sdcore-dev`
