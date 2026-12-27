# Kubetail Helm Charts

<a href="https://discord.gg/pXHXaUqt"><img src="https://img.shields.io/discord/1212031524216770650?logo=Discord&style=flat-square&logoColor=FFFFFF&labelColor=5B65F0&label=Discord&color=64B73A"></a>
[![slack](https://img.shields.io/badge/Slack-kubetail-364954?logo=slack&labelColor=4D1C51)](https://join.slack.com/t/kubetail/shared_invite/zt-2cq01cbm8-e1kbLT3EmcLPpHSeoFYm1w)
[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/kubetail)](https://artifacthub.io/packages/search?repo=kubetail)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](CODE_OF_CONDUCT.md) 

## Quickstart

The chart is published to GitHub Container Registry as an OCI artifact:

```console
# install into the default namespace
helm install kubetail oci://ghcr.io/kubetail-org/helm-charts/kubetail

# install into a new namespace
helm install kubetail oci://ghcr.io/kubetail-org/helm-charts/kubetail --namespace kubetail --create-namespace

# install a specific version
helm install kubetail oci://ghcr.io/kubetail-org/helm-charts/kubetail --version 0.26.0 --namespace kubetail --create-namespace

# install using custom values
helm install kubetail oci://ghcr.io/kubetail-org/helm-charts/kubetail --namespace kubetail --create-namespace --values ~/path/to/values.yaml

# upgrade an existing installation
helm upgrade kubetail oci://ghcr.io/kubetail-org/helm-charts/kubetail --namespace kubetail

# uninstall
helm uninstall kubetail --namespace kubetail
```

## Classic chart repository

The chart is also published to a classic Helm chart repository:

```console
helm repo add kubetail https://kubetail-org.github.io/helm-charts/
helm repo update
helm install kubetail kubetail/kubetail --namespace kubetail --create-namespace
```
