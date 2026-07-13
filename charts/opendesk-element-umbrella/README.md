<!--
SPDX-FileCopyrightText: 2024 Zentrum für Digitale Souveränität der Öffentlichen Verwaltung (ZenDiS) GmbH
SPDX-License-Identifier: Apache-2.0
-->
# opendesk-element-umbrella

Deploy all Element Components

## Installing the Chart

To install the chart with the release name `my-release`, you have two options:

### Install via Repository
```console
helm repo add opendesk-element https://gitlab.opencode.de/api/v4/projects/2291/packages/helm/stable
helm install my-release --version 6.2.2 opendesk-element/opendesk-element-umbrella
```

### Install via OCI Registry
```console
helm repo add opendesk-element oci://registry.opencode.de/bmi/opendesk/components/platform-development/charts/opendesk-element
helm install my-release --version 6.2.2 opendesk-element/opendesk-element-umbrella
```

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| file://../opendesk-element | opendesk-element | x.x.x |
| file://../opendesk-matrix-user-verification-service | opendesk-matrix-user-verification-service | x.x.x |
| file://../opendesk-synapse-admin | opendesk-synapse-admin | x.x.x |
| file://../opendesk-synapse-adminbot-web | opendesk-synapse-adminbot-web | x.x.x |
| file://../opendesk-synapse-create-account | opendesk-synapse-adminbot-bootstrap(opendesk-synapse-create-account) | x.x.x |
| file://../opendesk-synapse-create-account | opendesk-matrix-user-verification-service-bootstrap(opendesk-synapse-create-account) | x.x.x |
| file://../opendesk-synapse-create-account | matrix-neodatefix-bot-bootstrap(opendesk-synapse-create-account) | x.x.x |
| file://../opendesk-synapse-create-account | opendesk-synapse-auditbot-bootstrap(opendesk-synapse-create-account) | x.x.x |
| file://../opendesk-synapse-groupsync | opendesk-synapse-groupsync | x.x.x |
| file://../opendesk-synapse-pipe | opendesk-synapse-adminbot-pipe(opendesk-synapse-pipe) | x.x.x |
| file://../opendesk-synapse-pipe | opendesk-synapse-auditbot-pipe(opendesk-synapse-pipe) | x.x.x |
| file://../opendesk-synapse-web | opendesk-synapse-web | x.x.x |
| file://../opendesk-synapse | opendesk-synapse | x.x.x |
| file://../opendesk-well-known | opendesk-well-known | x.x.x |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| global.domain | string | `"example.com"` | The Top-Level-Domain (TLD) name which is used in f.e. in Ingress component. |
| global.hosts.adminBot | string | `"adminbot"` | Subdomain for adminbot, results in "https://{{ adminbot }}.{{ domain}}" |
| global.hosts.element | string | `"element"` | Subdomain for element, results in "https://{{ element }}.{{ domain }}". |
| global.hosts.jitsi | string | `"jitsi"` | Subdomain for jitsi, results in "https://{{ jitsi }}.{{ domain }}". |
| global.hosts.synapse | string | `"synapse"` | Subdomain for synapse, results in "https://{{ synapse }}.{{ domain }}". |
| global.hosts.synapseAdmin | string | `"synapse-admin"` | Subdomain for synapse admin, results in "https://{{ synapse-admin }}.{{ domain}}" |
| global.hosts.synapseFederation | string | `"synapse-federation"` | Subdomain for synapse federation, results in "https://{{ synapseFederation }}.{{ domain }}". |
| global.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| global.registry | string | `"registry.opencode.de"` | Container registry address. |
| matrix-neodatefix-bot-bootstrap | object | `{}` | All available config options can be found in the subchart opendesk-synapse-create-account. |
| opendesk-element | object | `{}` | All available config options can be found in the subchart opendesk-element. |
| opendesk-matrix-user-verification-service | object | `{}` | All available config options can be found in the subchart opendesk-matrix-user-verification-service. |
| opendesk-matrix-user-verification-service-bootstrap | object | `{}` | All available config options can be found in the subchart opendesk-synapse-create-account. |
| opendesk-synapse | object | `{}` | All available config options can be found in the subchart opendesk-synapse. |
| opendesk-synapse-admin | object | `{}` | All available config options can be found in the subchart opendesk-synapse-admin. |
| opendesk-synapse-adminbot-bootstrap | object | `{}` | All available config options can be found in the subchart opendesk-synapse-create-account. |
| opendesk-synapse-adminbot-pipe | object | `{}` | All available config options can be found in the subchart opendesk-synapse-pipe. |
| opendesk-synapse-adminbot-web | object | `{}` | All available config options can be found in the subchart opendesk-synapse-adminbot-web. |
| opendesk-synapse-auditbot-bootstrap | object | `{}` | All available config options can be found in the subchart opendesk-synapse-create-account. |
| opendesk-synapse-auditbot-pipe | object | `{}` | All available config options can be found in the subchart opendesk-synapse-pipe. |
| opendesk-synapse-groupsync | object | `{}` | All available config options can be found in the subchart opendesk-synapse-groupsync. |
| opendesk-synapse-web | object | `{}` | All available config options can be found in the subchart opendesk-synapse-web. |
| opendesk-well-known | object | `{}` | All available config options can be found in the subchart opendesk-well-known. |
| tags.enterprise | bool | `false` | Whether to deploy enterprise components. |
| matrix-neodatefix-bot-bootstrap.cleanup.deletePodsOnSuccess | bool | `true` | Keep Pods/Job logs after successful run. |
| matrix-neodatefix-bot-bootstrap.cleanup.deletePodsOnSuccessTimeout | int | `3600` | When deletePodsOnSuccess is enabled, the pod will be deleted after configured seconds. |
| matrix-neodatefix-bot-bootstrap.configuration.deviceId | string | `"DEFAULT"` | device id of the session that should be used |
| matrix-neodatefix-bot-bootstrap.configuration.password | string | `""` | password of the user that should be created. Ignored when `passwordExistingSecret.name` is set. |
| matrix-neodatefix-bot-bootstrap.configuration.passwordExistingSecret | object | `{"key":"password","name":""}` | source the account password from an existing Secret instead of `password`. When `name` is set the chart does not create its own password Secret; the job reads MATRIX_PASSWORD from this Secret/key. |
| matrix-neodatefix-bot-bootstrap.configuration.pipeConfig.asToken | string | `""` | application service token |
| matrix-neodatefix-bot-bootstrap.configuration.pipeConfig.backupPassphrase | string | `""` | backup passphrase |
| matrix-neodatefix-bot-bootstrap.configuration.pipeConfig.enabled | bool | `false` | wether to create a secret for the adminbot/auditbot pipconfig |
| matrix-neodatefix-bot-bootstrap.configuration.pipeConfig.homeserverName | string | `""` | Name of synapse server. As default the name of synapse will be used. |
| matrix-neodatefix-bot-bootstrap.configuration.pipeConfig.hsToken | string | `""` | homeserver token |
| matrix-neodatefix-bot-bootstrap.configuration.pipeConfig.secretName | string | `""` | name of the secret that will be created for the pipe config |
| matrix-neodatefix-bot-bootstrap.configuration.pipeConfig.serviceUrl | string | `""` | service url |
| matrix-neodatefix-bot-bootstrap.configuration.pipeConfig.type | string | `"admin"` | type of pipeconfig (only "admin" or "audit" are supported) |
| matrix-neodatefix-bot-bootstrap.configuration.pod | string | `"opendesk-synapse-0"` | name of the pod where the synapse is running |
| matrix-neodatefix-bot-bootstrap.configuration.secretName | string | `""` | name of the secret that will be created for the user |
| matrix-neodatefix-bot-bootstrap.configuration.username | string | `""` | name of the user that should be created |
| matrix-neodatefix-bot-bootstrap.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| matrix-neodatefix-bot-bootstrap.image.digest | string | `""` | use digest instead of image tag, has precedence over tag! |
| matrix-neodatefix-bot-bootstrap.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| matrix-neodatefix-bot-bootstrap.image.registry | string | `"docker.io"` | Container registry address. This setting has higher precedence than global.registry. |
| matrix-neodatefix-bot-bootstrap.image.repository | string | `"alpine/k8s"` | Container repository string. |
| matrix-neodatefix-bot-bootstrap.image.tag | string | `"1.27.4"` | Overrides the image tag whose default is the chart appVersion. Has no effect if digest is used! |
| matrix-neodatefix-bot-bootstrap.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| matrix-neodatefix-bot-bootstrap.nameOverride | string | `""` | String to partially override release name. |
| matrix-neodatefix-bot-bootstrap.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| matrix-neodatefix-bot-bootstrap.resources.limits.cpu | int | `1` | The max amount of CPUs to consume. |
| matrix-neodatefix-bot-bootstrap.resources.limits.memory | string | `"1Gi"` | The max amount of RAM to consume. |
| matrix-neodatefix-bot-bootstrap.resources.requests.cpu | string | `"500m"` | The amount of CPUs which has to be available on the scheduled node. |
| matrix-neodatefix-bot-bootstrap.resources.requests.memory | string | `"256Mi"` | The amount of RAM which has to be available on the scheduled node. |
| matrix-neodatefix-bot-bootstrap.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-element.affinity | object | `{}` | Affinity for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and  nodeAffinityPreset will be ignored when it's set |
| opendesk-element.commonAnnotations | object | `{}` | Additional custom annotations to add to all deployed objects. |
| opendesk-element.commonLabels | object | `{}` | Additional custom labels to add to all deployed objects. |
| opendesk-element.configuration.additionalConfiguration | object | `{}` | Additional configuration to place into config.json |
| opendesk-element.configuration.endToEndEncryption | bool | `true` | Toggle end-to-end encryption support in element, users would still need to enable it on their account. Ensure that is aligned with `configuration.e2ee.forceDisable` of the `opendesk-well-known` deployment. |
| opendesk-element.configuration.homeserver.baseUrl | string | `""` | URL of matrix deployment. As default the url of synapse will be used. |
| opendesk-element.configuration.homeserver.serverName | string | `""` | Name of matrix server. As default the name of synapse will be used. |
| opendesk-element.configuration.welcomeLinktextToPlanner | string | `"Terminplaner öffnen"` | Default text for "Open meeting planner" |
| opendesk-element.configuration.welcomeText | string | `"Willkommen"` | Default text for "Welcome" |
| opendesk-element.configuration.welcomeUserId | string | `""` | An optional user ID to show in the custom home page. |
| opendesk-element.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-element.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Additional capabilities. |
| opendesk-element.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-element.containerSecurityContext.privileged | bool | `false` | Run container in privileged mode. |
| opendesk-element.containerSecurityContext.readOnlyRootFilesystem | bool | `true` | Mounts the container's root filesystem as read-only. |
| opendesk-element.containerSecurityContext.runAsGroup | int | `101` | Process group id. |
| opendesk-element.containerSecurityContext.runAsNonRoot | bool | `true` | Run container as user. |
| opendesk-element.containerSecurityContext.runAsUser | int | `101` | Process user id. |
| opendesk-element.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-element.extraEnvVars | list | `[]` | Array with extra environment variables to add to containers.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-element.extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts. |
| opendesk-element.extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| opendesk-element.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-element.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-element.image.registry | string | `""` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-element.image.repository | string | `"vectorim/element-web"` | Container repository string. |
| opendesk-element.image.tag | string | `"v1.11.35"` | Define image tag. |
| opendesk-element.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-element.ingress.annotations | object | `{}` | Define custom ingress annotations.  annotations:   nginx.ingress.kubernetes.io/rewrite-target: /  |
| opendesk-element.ingress.enabled | bool | `true` | Enable create of Ingress. |
| opendesk-element.ingress.host | string | `""` | Define the Fully Qualified Domain Name (FQDN) where UCS Portal should be reachable. This setting has higher precedence than global.registry. |
| opendesk-element.ingress.ingressClassName | string | `"nginx"` | The Ingress controller class name. |
| opendesk-element.ingress.path | string | `"/"` | Define the Ingress path. |
| opendesk-element.ingress.pathType | string | `"Prefix"` | Each path in an Ingress is required to have a corresponding path type. Paths that do not include an explicit pathType will fail validation. There are three supported path types:  "ImplementationSpecific" => With this path type, matching is up to the IngressClass. Implementations can treat this                             as a separate pathType or treat it identically to Prefix or Exact path types. "Exact" => Matches the URL path exactly and with case sensitivity. "Prefix" => Matches based on a URL path prefix split by /.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#path-types  |
| opendesk-element.ingress.tls | object | `{"enabled":true,"secretName":""}` | Secure an Ingress by specifying a Secret that contains a TLS private key and certificate.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#tls  |
| opendesk-element.ingress.tls.enabled | bool | `true` | Enable TLS/SSL/HTTPS for Ingress.  |
| opendesk-element.ingress.tls.secretName | string | `""` | The name of the kubernetes secret which contains a TLS private key and certificate. Hint: This secret is not created by this chart and must be provided. |
| opendesk-element.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup |
| opendesk-element.livenessProbe.enabled | bool | `true` | Enables kubernetes LivenessProbe. |
| opendesk-element.livenessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-element.livenessProbe.initialDelaySeconds | int | `1` | Delay after container start until LivenessProbe is executed. |
| opendesk-element.livenessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-element.livenessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-element.livenessProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-element.nameOverride | string | `""` | String to partially override release name. |
| opendesk-element.nodeSelector | object | `{}` | Node labels for pod assignment Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-element.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-element.podLabels | object | `{}` | Pod Labels. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| opendesk-element.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-element.podSecurityContext.fsGroup | int | `101` | If specified, all processes of the container are also part of the supplementary group |
| opendesk-element.readinessProbe.enabled | bool | `true` | Enables kubernetes ReadinessProbe. |
| opendesk-element.readinessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-element.readinessProbe.initialDelaySeconds | int | `1` | Delay after container start until ReadinessProbe is executed. |
| opendesk-element.readinessProbe.periodSeconds | int | `3` | Time between probe executions. |
| opendesk-element.readinessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-element.readinessProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-element.replicaCount | int | `2` | Set the amount of replicas of deployment. |
| opendesk-element.resources.limits.cpu | int | `1` | The max amount of CPUs to consume. |
| opendesk-element.resources.limits.memory | string | `"200Mi"` | The max amount of RAM to consume. |
| opendesk-element.resources.requests.cpu | string | `"100m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-element.resources.requests.memory | string | `"50Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-element.service.annotations | object | `{}` | Additional custom annotations |
| opendesk-element.service.enabled | bool | `true` | Enable kubernetes service creation. |
| opendesk-element.service.ports.element.containerPort | int | `8080` | Internal port. |
| opendesk-element.service.ports.element.port | int | `8080` | Accessible port. |
| opendesk-element.service.ports.element.protocol | string | `"TCP"` | Service protocol. |
| opendesk-element.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-element.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-element.serviceAccount.automountServiceAccountToken | bool | `false` | Allows auto mount of ServiceAccountToken on the serviceAccount created. Can be set to false if pods using this serviceAccount do not need to use K8s API. |
| opendesk-element.serviceAccount.create | bool | `true` | Enable creation of ServiceAccount for pod. |
| opendesk-element.serviceAccount.labels | object | `{}` | Additional custom labels for the ServiceAccount. |
| opendesk-element.startupProbe.enabled | bool | `true` | Enables kubernetes StartupProbe. |
| opendesk-element.startupProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-element.startupProbe.initialDelaySeconds | int | `2` | Delay after container start until StartupProbe is executed. |
| opendesk-element.startupProbe.periodSeconds | int | `3` | Time between probe executions. |
| opendesk-element.startupProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-element.startupProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-element.terminationGracePeriodSeconds | int | `30` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-element.theme.colors | object | `{}` | Color settings. |
| opendesk-element.theme.imagery | object | `{}` | Images. |
| opendesk-element.theme.texts | object | `{}` | Text settings. |
| opendesk-element.theme.title | string | `"Chat | openDesk"` | The HTML title also used for the browser tab name. |
| opendesk-element.tolerations | list | `[]` | Tolerations for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-element.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-element.updateStrategy.rollingUpdate.maxSurge | int | `2` | Specifies the maximum number of Pods that can be created over the desired number of Pods. |
| opendesk-element.updateStrategy.rollingUpdate.maxUnavailable | int | `1` | Specifies the maximum number of Pods that can be unavailable during the update process |
| opendesk-element.updateStrategy.type | string | `"RollingUpdate"` | Set to Recreate if you use persistent volume that cannot be mounted by more than one pods to make sure the pods is destroyed first. |
| opendesk-matrix-user-verification-service.additionalAnnotations | object | `{}` | Additional custom annotations to add to all deployed objects. |
| opendesk-matrix-user-verification-service.additionalLabels | object | `{}` | Additional custom labels to add to all deployed objects. |
| opendesk-matrix-user-verification-service.affinity | object | `{}` | Affinity for pod assignment. Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and nodeAffinityPreset will be ignored when it's set. |
| opendesk-matrix-user-verification-service.configuration.homeserver.baseUrl | string | `""` | URL of matrix deployment. If not provided, it defaults to https://{{ .Values.global.synapse }}.{{ .Values.global.domain }} |
| opendesk-matrix-user-verification-service.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-matrix-user-verification-service.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Security capabilities for container. |
| opendesk-matrix-user-verification-service.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-matrix-user-verification-service.containerSecurityContext.readOnlyRootFilesystem | bool | `false` | Mounts the container's root filesystem as read-only. |
| opendesk-matrix-user-verification-service.containerSecurityContext.runAsNonRoot | bool | `false` | Run container as a user. |
| opendesk-matrix-user-verification-service.containerSecurityContext.seccompProfile | object | `{"type":"RuntimeDefault"}` | Process group id. runAsGroup: 1000 Set Seccomp profile. |
| opendesk-matrix-user-verification-service.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-matrix-user-verification-service.extraEnvVars | list | `[]` | Array with extra environment variables to add to containers.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-matrix-user-verification-service.extraVolumeMounts | list | `[]` | Optionally specify an extra list of additional volumeMounts. |
| opendesk-matrix-user-verification-service.extraVolumes | list | `[]` | Optionally specify an extra list of additional volumes. |
| opendesk-matrix-user-verification-service.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-matrix-user-verification-service.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails.  |
| opendesk-matrix-user-verification-service.image.registry | string | `""` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-matrix-user-verification-service.image.repository | string | `"matrixdotorg/matrix-user-verification-service"` | Container repository string. |
| opendesk-matrix-user-verification-service.image.tag | string | `"v3.0.0"` | Define image tag. |
| opendesk-matrix-user-verification-service.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry. Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-matrix-user-verification-service.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup. |
| opendesk-matrix-user-verification-service.livenessProbe.enabled | bool | `true` | Enables kubernetes LivenessProbe. |
| opendesk-matrix-user-verification-service.livenessProbe.failureThreshold | int | `10` | Number of failed executions until container is terminated. |
| opendesk-matrix-user-verification-service.livenessProbe.initialDelaySeconds | int | `15` | Delay after container start until LivenessProbe is executed. |
| opendesk-matrix-user-verification-service.livenessProbe.periodSeconds | int | `20` | Time between probe executions. |
| opendesk-matrix-user-verification-service.livenessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-matrix-user-verification-service.livenessProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-matrix-user-verification-service.nameOverride | string | `""` | String to partially override release name. |
| opendesk-matrix-user-verification-service.nodeSelector | object | `{}` | Node labels for pod assignment. Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-matrix-user-verification-service.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-matrix-user-verification-service.podLabels | object | `{}` | Pod Labels. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| opendesk-matrix-user-verification-service.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-matrix-user-verification-service.podSecurityContext.fsGroup | int | `1000` | If specified, all processes of the container are also part of the supplementary group. |
| opendesk-matrix-user-verification-service.podSecurityContext.fsGroupChangePolicy | string | `"Always"` | Change ownership and permission of the volume before being exposed inside a Pod. |
| opendesk-matrix-user-verification-service.readinessProbe.enabled | bool | `true` | Enables kubernetes ReadinessProbe. |
| opendesk-matrix-user-verification-service.readinessProbe.failureThreshold | int | `10` | Number of failed executions until container is terminated. |
| opendesk-matrix-user-verification-service.readinessProbe.initialDelaySeconds | int | `15` | Delay after container start until ReadinessProbe is executed. |
| opendesk-matrix-user-verification-service.readinessProbe.periodSeconds | int | `20` | Time between probe executions. |
| opendesk-matrix-user-verification-service.readinessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-matrix-user-verification-service.readinessProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-matrix-user-verification-service.replicaCount | int | `1` | Set the amount of replicas of deployment. |
| opendesk-matrix-user-verification-service.resources.limits.cpu | int | `1` | The max number of CPUs to consume. |
| opendesk-matrix-user-verification-service.resources.limits.memory | string | `"1Gi"` | The max number of RAM to consume. |
| opendesk-matrix-user-verification-service.resources.requests.cpu | string | `"100m"` | The number of CPUs which has to be available on the scheduled node. |
| opendesk-matrix-user-verification-service.resources.requests.memory | string | `"512Mi"` | The number of RAM which has to be available on the scheduled node. |
| opendesk-matrix-user-verification-service.service.annotations | object | `{}` | Additional custom annotations. |
| opendesk-matrix-user-verification-service.service.enabled | bool | `true` | Enable kubernetes service creation. |
| opendesk-matrix-user-verification-service.service.ports.http.containerPort | int | `3000` | Internal port. |
| opendesk-matrix-user-verification-service.service.ports.http.port | int | `80` | Accessible port. |
| opendesk-matrix-user-verification-service.service.ports.http.protocol | string | `"TCP"` | service protocol. |
| opendesk-matrix-user-verification-service.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-matrix-user-verification-service.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-matrix-user-verification-service.serviceAccount.automountServiceAccountToken | bool | `false` | Allows auto mount of ServiceAccountToken on the serviceAccount created. Can be set to false if pods using this serviceAccount do not need to use K8s API. |
| opendesk-matrix-user-verification-service.serviceAccount.create | bool | `true` | Enable creation of ServiceAccount for pod. |
| opendesk-matrix-user-verification-service.serviceAccount.labels | object | `{}` | Additional custom labels for the ServiceAccount. |
| opendesk-matrix-user-verification-service.startupProbe.enabled | bool | `false` | Enables kubernetes StartupProbe. |
| opendesk-matrix-user-verification-service.startupProbe.failureThreshold | int | `10` | Number of failed executions until container is terminated. |
| opendesk-matrix-user-verification-service.startupProbe.initialDelaySeconds | int | `15` | Delay after container start until StartupProbe is executed. |
| opendesk-matrix-user-verification-service.startupProbe.periodSeconds | int | `20` | Time between probe executions. |
| opendesk-matrix-user-verification-service.startupProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-matrix-user-verification-service.startupProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-matrix-user-verification-service.terminationGracePeriodSeconds | string | `""` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-matrix-user-verification-service.tolerations | list | `[]` | Tolerations for pod assignment. Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-matrix-user-verification-service.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-matrix-user-verification-service.updateStrategy.type | string | `"RollingUpdate"` | Set to Recreate if you use persistent volume that cannot be mounted by more than one pods to make sure the pods are destroyed first. |
| opendesk-matrix-user-verification-service-bootstrap.cleanup.deletePodsOnSuccess | bool | `true` | Keep Pods/Job logs after successful run. |
| opendesk-matrix-user-verification-service-bootstrap.cleanup.deletePodsOnSuccessTimeout | int | `3600` | When deletePodsOnSuccess is enabled, the pod will be deleted after configured seconds. |
| opendesk-matrix-user-verification-service-bootstrap.configuration.deviceId | string | `"DEFAULT"` | device id of the session that should be used |
| opendesk-matrix-user-verification-service-bootstrap.configuration.password | string | `""` | password of the user that should be created. Ignored when `passwordExistingSecret.name` is set. |
| opendesk-matrix-user-verification-service-bootstrap.configuration.passwordExistingSecret | object | `{"key":"password","name":""}` | source the account password from an existing Secret instead of `password`. When `name` is set the chart does not create its own password Secret; the job reads MATRIX_PASSWORD from this Secret/key. |
| opendesk-matrix-user-verification-service-bootstrap.configuration.pipeConfig.asToken | string | `""` | application service token |
| opendesk-matrix-user-verification-service-bootstrap.configuration.pipeConfig.backupPassphrase | string | `""` | backup passphrase |
| opendesk-matrix-user-verification-service-bootstrap.configuration.pipeConfig.enabled | bool | `false` | wether to create a secret for the adminbot/auditbot pipconfig |
| opendesk-matrix-user-verification-service-bootstrap.configuration.pipeConfig.homeserverName | string | `""` | Name of synapse server. As default the name of synapse will be used. |
| opendesk-matrix-user-verification-service-bootstrap.configuration.pipeConfig.hsToken | string | `""` | homeserver token |
| opendesk-matrix-user-verification-service-bootstrap.configuration.pipeConfig.secretName | string | `""` | name of the secret that will be created for the pipe config |
| opendesk-matrix-user-verification-service-bootstrap.configuration.pipeConfig.serviceUrl | string | `""` | service url |
| opendesk-matrix-user-verification-service-bootstrap.configuration.pipeConfig.type | string | `"admin"` | type of pipeconfig (only "admin" or "audit" are supported) |
| opendesk-matrix-user-verification-service-bootstrap.configuration.pod | string | `"opendesk-synapse-0"` | name of the pod where the synapse is running |
| opendesk-matrix-user-verification-service-bootstrap.configuration.secretName | string | `""` | name of the secret that will be created for the user |
| opendesk-matrix-user-verification-service-bootstrap.configuration.username | string | `""` | name of the user that should be created |
| opendesk-matrix-user-verification-service-bootstrap.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-matrix-user-verification-service-bootstrap.image.digest | string | `""` | use digest instead of image tag, has precedence over tag! |
| opendesk-matrix-user-verification-service-bootstrap.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-matrix-user-verification-service-bootstrap.image.registry | string | `"docker.io"` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-matrix-user-verification-service-bootstrap.image.repository | string | `"alpine/k8s"` | Container repository string. |
| opendesk-matrix-user-verification-service-bootstrap.image.tag | string | `"1.27.4"` | Overrides the image tag whose default is the chart appVersion. Has no effect if digest is used! |
| opendesk-matrix-user-verification-service-bootstrap.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-matrix-user-verification-service-bootstrap.nameOverride | string | `""` | String to partially override release name. |
| opendesk-matrix-user-verification-service-bootstrap.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-matrix-user-verification-service-bootstrap.resources.limits.cpu | int | `1` | The max amount of CPUs to consume. |
| opendesk-matrix-user-verification-service-bootstrap.resources.limits.memory | string | `"1Gi"` | The max amount of RAM to consume. |
| opendesk-matrix-user-verification-service-bootstrap.resources.requests.cpu | string | `"500m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-matrix-user-verification-service-bootstrap.resources.requests.memory | string | `"256Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-matrix-user-verification-service-bootstrap.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-synapse.affinity | object | `{}` | Affinity for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and  nodeAffinityPreset will be ignored when it's set |
| opendesk-synapse.commonAnnotations | object | `{}` | Additional custom annotations to add to all deployed objects. |
| opendesk-synapse.commonLabels | object | `{}` | Additional custom labels to add to all deployed objects. |
| opendesk-synapse.configuration.additionalConfiguration | object | `{}` | Additional configuration to place into homeserver.yaml |
| opendesk-synapse.configuration.database.channelBinding | string | `"prefer"` | This option controls the client's use of channel binding. |
| opendesk-synapse.configuration.database.clientEncoding | string | `"auto"` | This sets the client_encoding configuration parameter for this connection. |
| opendesk-synapse.configuration.database.connectTimeout | int | `10` | Maximum time to wait while connecting, in seconds. |
| opendesk-synapse.configuration.database.connectionPoolMax | string | `"5"` | The minimum number of connections in pool. |
| opendesk-synapse.configuration.database.connectionPoolMin | string | `"3"` | The minimum number of connections in pool. |
| opendesk-synapse.configuration.database.gssencmode | string | `"prefer"` | This option determines whether or with what priority a secure GSS TCP/IP connection will be negotiated with the server. |
| opendesk-synapse.configuration.database.host | string | `"postgresql"` | External database host address. |
| opendesk-synapse.configuration.database.keepalives | int | `1` | Controls whether client-side TCP keepalives are used. |
| opendesk-synapse.configuration.database.keepalivesCount | int | `3` | Controls the number of TCP keepalives that can be lost before the client's connection to the server is considered dead |
| opendesk-synapse.configuration.database.keepalivesIdle | int | `10` | Controls the number of seconds of inactivity after which TCP should send a keepalive message to the server. |
| opendesk-synapse.configuration.database.keepalivesInterval | int | `10` | Controls the number of seconds after which a TCP keepalive message that is not acknowledged by the server should be retransmitted. |
| opendesk-synapse.configuration.database.name | string | `"matrix"` | External database name. |
| opendesk-synapse.configuration.database.password.existingSecret.key | string | `""` | Key in secret containing the password. |
| opendesk-synapse.configuration.database.password.existingSecret.name | string | `""` | Secret name containing password (higher precedence than plain value). |
| opendesk-synapse.configuration.database.password.value | string | `""` | External database password key as plain value. |
| opendesk-synapse.configuration.database.port | int | `5432` | External database port. |
| opendesk-synapse.configuration.database.replication | bool | `false` | This option determines whether the connection should use the replication protocol instead of the normal protocol. |
| opendesk-synapse.configuration.database.requireAuth | list | `[]` | Specifies the authentication method that the client requires from the server. |
| opendesk-synapse.configuration.database.sslMinProtocolVersion | string | `"TLSv1.2"` | This parameter specifies the minimum SSL/TLS protocol version to allow for the connection |
| opendesk-synapse.configuration.database.sslcompression | int | `0` | If set to 1, data sent over SSL connections will be compressed. |
| opendesk-synapse.configuration.database.sslmode | string | `"prefer"` | This option determines whether or with what priority a secure SSL TCP/IP connection will be negotiated with the server. |
| opendesk-synapse.configuration.database.user | string | `"matrix_user"` | External database user. |
| opendesk-synapse.configuration.homeserver.appServiceConfigs | list | `[]` | A list of app service registration files that should be enabled in the homeserver Ref.: https://matrix-org.github.io/synapse/latest/application_services.html |
| opendesk-synapse.configuration.homeserver.baseUrl | string | `""` | URL of synapse deployment. As default the url of synapse will be used. |
| opendesk-synapse.configuration.homeserver.default_room_version | string | `nil` |  |
| opendesk-synapse.configuration.homeserver.guestModule.configuration | object | `{"display_name_suffix":" (Gast)"}` | Configurations for the guest module. https://github.com/nordeck/element-web-modules/tree/main/packages/synapse-guest-module#module-configuration |
| opendesk-synapse.configuration.homeserver.guestModule.enabled | bool | `false` | Enable the guest module. |
| opendesk-synapse.configuration.homeserver.guestModule.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest             cached locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the             resolved digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse.configuration.homeserver.guestModule.image.registry | string | `"ghcr.io"` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse.configuration.homeserver.guestModule.image.repository | string | `"nordeck/synapse-guest-module"` | Container repository string. |
| opendesk-synapse.configuration.homeserver.guestModule.image.tag | string | `"latest"` | Define image tag. |
| opendesk-synapse.configuration.homeserver.macaroonSecretKey | string | `""` | Macaroon Secret Key. Ref.: https://matrix-org.github.io/synapse/latest/usage/configuration/config_documentation.html |
| opendesk-synapse.configuration.homeserver.oidc.clientId | string | `"matrix"` | OAUTH2 client id to use. |
| opendesk-synapse.configuration.homeserver.oidc.clientSecret | string | `""` | OAUTH2 client secret to use. |
| opendesk-synapse.configuration.homeserver.oidc.enabled | bool | `true` | Enable keycloak OIDC client. |
| opendesk-synapse.configuration.homeserver.oidc.issuer | string | `""` | The OIDC issuer. Used to validate tokens and (if discovery is enabled) to discover the provider's endpoints. |
| opendesk-synapse.configuration.homeserver.oidc.matrixIdLocalpart | string | `"opendesk_useruuid"` | Which OIDC `user` claim to use as localpart for the MatrixIDs. The localpart is only set on account creation. Afterwards the user is identified by the `subject_template` (see `matrixIdSubject`). So changes to the username will not affect the account, as the localpart of the MatrixID stays as it is (or was). |
| opendesk-synapse.configuration.homeserver.oidc.matrixIdSubject | string | `"opendesk_objectid"` | Which OIDC `user` claim to use as the stable subject that identifies the account across logins (Synapse `subject_template`). |
| opendesk-synapse.configuration.homeserver.oidc.scopes | list | `["openid","profile","email"]` | List of scopes to request. This should normally include the "openid" scope. |
| opendesk-synapse.configuration.homeserver.presence.enabled | bool | `false` |  |
| opendesk-synapse.configuration.homeserver.profile.allowUsersToUpdateDisplayname | bool | `false` | Set to true if you want to allow users to update their own display name. |
| opendesk-synapse.configuration.homeserver.registrationSharedSecret | string | `""` | Registration Shared Secret. Ref.: https://matrix-org.github.io/synapse/latest/usage/configuration/config_documentation.html |
| opendesk-synapse.configuration.homeserver.serverName | string | `""` | Name of synapse server. As default the name of synapse will be used. |
| opendesk-synapse.configuration.homeserver.signingKey | string | `""` | Signing Key. Ref.: https://matrix-org.github.io/synapse/latest/usage/configuration/config_documentation.html |
| opendesk-synapse.configuration.homeserver.smtp.enabled | bool | `true` | Enable sending of mails for Synapse. If it is not enabled the user still has the option to set notification preferences in the Element frontend, but notifications will not be sent. Ensure you set the other required properties as well. |
| opendesk-synapse.configuration.homeserver.smtp.host | string | `""` | The SMTP relay host. |
| opendesk-synapse.configuration.homeserver.smtp.password | string | `""` | The password for SMTP authentication at the relay host. |
| opendesk-synapse.configuration.homeserver.smtp.port | int | `587` | The SMTP relay host's port. |
| opendesk-synapse.configuration.homeserver.smtp.senderAddress | string | `nil` | The mail address notifications are sent from. |
| opendesk-synapse.configuration.homeserver.smtp.starttls | bool | `true` | Use StartTLS for traffic encryption. |
| opendesk-synapse.configuration.homeserver.smtp.tls | bool | `false` | Require SSL/TLS encryption for connection. |
| opendesk-synapse.configuration.homeserver.smtp.username | string | `""` | The username for SMTP authentication at the relay host. |
| opendesk-synapse.configuration.homeserver.turn.allowGuests | bool | `true` | Whether guests should be allowed to use the TURN server. This defaults to true, otherwise VoIP will be unreliable for guests |
| opendesk-synapse.configuration.homeserver.turn.credentials | object | `{"password":"","username":""}` | The Username and password if the TURN server needs them and does not use a token. |
| opendesk-synapse.configuration.homeserver.turn.enabled | bool | `true` | Enable custom turn server. |
| opendesk-synapse.configuration.homeserver.turn.servers | list | `[{"port":3478,"server":"turn.matrix.org","transport":"udp"},{"port":3478,"server":"turn.matrix.org","transport":"tcp"}]` | The public URIs of the TURN server to give to clients |
| opendesk-synapse.configuration.homeserver.turn.sharedSecret | string | `""` | The shared secret used to compute passwords for the TURN server. |
| opendesk-synapse.configuration.homeserver.turn.userLifetime | string | `"1h"` | How long generated TURN credentials last. |
| opendesk-synapse.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-synapse.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Additional capabilities. |
| opendesk-synapse.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse.containerSecurityContext.privileged | bool | `false` | Run container in privileged mode. |
| opendesk-synapse.containerSecurityContext.readOnlyRootFilesystem | bool | `true` | Mounts the container's root filesystem as read-only. |
| opendesk-synapse.containerSecurityContext.runAsNonRoot | bool | `true` | Run container as user. |
| opendesk-synapse.containerSecurityContext.runAsUser | int | `10991` | Process user id. |
| opendesk-synapse.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-synapse.extraEnvVars | list | `[]` | Array with extra environment variables to add to containers.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-synapse.extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts. |
| opendesk-synapse.extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| opendesk-synapse.federation.domainAllowList | list | `[]` | Allow list for domains of Matrix homeservers to federate with.  Ref.: https://element-hq.github.io/synapse/latest/usage/configuration/config_documentation.html#federation_domain_whitelist |
| opendesk-synapse.federation.enabled | bool | `true` | Enable matrix federation service and ingress. |
| opendesk-synapse.federation.ingress.annotations | object | `{}` | Define custom ingress annotations.  annotations:   nginx.ingress.kubernetes.io/rewrite-target: /  |
| opendesk-synapse.federation.ingress.enabled | bool | `true` | Enable creation of Ingress. |
| opendesk-synapse.federation.ingress.host | string | `""` | Define the Fully Qualified Domain Name (FQDN) where UCS Portal should be reachable. This setting has higher precedence than global.registry. |
| opendesk-synapse.federation.ingress.ingressClassName | string | `"nginx"` | The Ingress controller class name. |
| opendesk-synapse.federation.ingress.pathType | string | `"Prefix"` | Each path in an Ingress is required to have a corresponding path type. Paths that do not include an explicit pathType will fail validation. There are three supported path types:  "ImplementationSpecific" => With this path type, matching is up to the IngressClass. Implementations can treat                             this as a separate pathType or treat it identically to Prefix or Exact path types. "Exact" => Matches the URL path exactly and with case sensitivity. "Prefix" => Matches based on a URL path prefix split by /.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#path-types  |
| opendesk-synapse.federation.ingress.tls | object | `{"enabled":true,"secretName":""}` | Secure an Ingress by specifying a Secret that contains a TLS private key and certificate.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#tls  |
| opendesk-synapse.federation.ingress.tls.enabled | bool | `true` | Enable TLS/SSL/HTTPS for Ingress.  |
| opendesk-synapse.federation.ingress.tls.secretName | string | `""` | The name of the kubernetes secret which contains a TLS private key and certificate. Hint: This secret is not created by this chart and must be provided. |
| opendesk-synapse.federation.service.annotations | object | `{}` | Additional custom annotations |
| opendesk-synapse.federation.service.ports.federation.containerPort | int | `8448` | Internal port. |
| opendesk-synapse.federation.service.ports.federation.port | int | `8448` | Accessible port. |
| opendesk-synapse.federation.service.ports.federation.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse.federation.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-synapse.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-synapse.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse.image.registry | string | `""` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse.image.repository | string | `"matrixdotorg/synapse"` | Container repository string. |
| opendesk-synapse.image.tag | string | `"v1.116.0@sha256:2d5c371f32694401734a8a7dccffaaf89aadee645df4f23e48bab48223cba5ea"` | Define image tag. |
| opendesk-synapse.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-synapse.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup |
| opendesk-synapse.livenessProbe.enabled | bool | `true` | Enables kubernetes LivenessProbe. |
| opendesk-synapse.livenessProbe.failureThreshold | int | `8` | Number of failed executions until container is terminated. |
| opendesk-synapse.livenessProbe.initialDelaySeconds | int | `1` | Delay after container start until LivenessProbe is executed. |
| opendesk-synapse.livenessProbe.periodSeconds | int | `6` | Time between probe executions. |
| opendesk-synapse.livenessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse.livenessProbe.timeoutSeconds | int | `2` | Timeout for command return. |
| opendesk-synapse.nameOverride | string | `""` | String to partially override release name. |
| opendesk-synapse.nodeSelector | object | `{}` | Node labels for pod assignment Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-synapse.persistence.accessModes | list | `["ReadWriteOnce"]` | The volume access modes, some of "ReadWriteOnce", "ReadOnlyMany", "ReadWriteMany", "ReadWriteOncePod".  "ReadWriteOnce" => The volume can be mounted as read-write by a single node. ReadWriteOnce access mode still can                    allow multiple pods to access the volume when the pods are running on the same node. "ReadOnlyMany" => The volume can be mounted as read-only by many nodes. "ReadWriteMany" => The volume can be mounted as read-write by many nodes. "ReadWriteOncePod" => The volume can be mounted as read-write by a single Pod. Use ReadWriteOncePod access mode if                       you want to ensure that only one pod across whole cluster can read that PVC or write to it.  |
| opendesk-synapse.persistence.annotations | object | `{}` | Annotations for the PVC. |
| opendesk-synapse.persistence.dataSource | object | `{}` | Custom PVC data source. |
| opendesk-synapse.persistence.enabled | bool | `true` | Enable data persistence (true) or use temporary storage (false). |
| opendesk-synapse.persistence.existingClaim | string | `""` | Use an already existing claim. |
| opendesk-synapse.persistence.labels | object | `{}` | Labels for the PVC. |
| opendesk-synapse.persistence.selector | object | `{}` | Selector to match an existing Persistent Volume (this value is evaluated as a template)  selector:   matchLabels:     app: my-app  |
| opendesk-synapse.persistence.size | string | `"1Gi"` | The volume size with unit. |
| opendesk-synapse.persistence.storageClass | string | `""` | The (storage) class of PV. |
| opendesk-synapse.persistence.temporaryDirectory.size | string | `"50Mi"` | Size limit of emptyDir volume. |
| opendesk-synapse.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-synapse.podLabels | object | `{}` | Pod Labels. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| opendesk-synapse.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse.podSecurityContext.fsGroup | int | `10991` | If specified, all processes of the container are also part of the supplementary group |
| opendesk-synapse.readinessProbe.enabled | bool | `true` | Enables kubernetes ReadinessProbe. |
| opendesk-synapse.readinessProbe.failureThreshold | int | `8` | Number of failed executions until container is terminated. |
| opendesk-synapse.readinessProbe.initialDelaySeconds | int | `1` | Delay after container start until ReadinessProbe is executed. |
| opendesk-synapse.readinessProbe.periodSeconds | int | `2` | Time between probe executions. |
| opendesk-synapse.readinessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse.readinessProbe.timeoutSeconds | int | `2` | Timeout for command return. |
| opendesk-synapse.replicaCount | int | `1` | Set the amount of replicas of statefulset. |
| opendesk-synapse.resources.limits.cpu | int | `4` | The max amount of CPUs to consume. |
| opendesk-synapse.resources.limits.memory | string | `"4Gi"` | The max amount of RAM to consume. |
| opendesk-synapse.resources.requests.cpu | int | `1` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-synapse.resources.requests.memory | string | `"2Gi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-synapse.service.annotations | object | `{}` | Additional custom annotations |
| opendesk-synapse.service.clusterIP | string | `"None"` | Set the clusterIP to None to create a Headless Service. |
| opendesk-synapse.service.enabled | bool | `true` | Enable kubernetes service creation. |
| opendesk-synapse.service.ports.synapse-health.containerPort | int | `8080` | Internal port. |
| opendesk-synapse.service.ports.synapse-health.port | int | `8080` | Accessible port. |
| opendesk-synapse.service.ports.synapse-health.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse.service.ports.synapse-http.containerPort | int | `8008` | Internal port. |
| opendesk-synapse.service.ports.synapse-http.port | int | `8008` | Accessible port. |
| opendesk-synapse.service.ports.synapse-http.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse.service.ports.synapse-metrics.containerPort | int | `9001` | Internal port. |
| opendesk-synapse.service.ports.synapse-metrics.port | int | `9001` | Accessible port. |
| opendesk-synapse.service.ports.synapse-metrics.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse.service.ports.synapse-repl.containerPort | int | `9093` | Internal port. |
| opendesk-synapse.service.ports.synapse-repl.port | int | `9093` | Accessible port. |
| opendesk-synapse.service.ports.synapse-repl.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-synapse.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-synapse.serviceAccount.automountServiceAccountToken | bool | `false` | Allows auto mount of ServiceAccountToken on the serviceAccount created. Can be set to false if pods using this serviceAccount do not need to use K8s API. |
| opendesk-synapse.serviceAccount.create | bool | `true` | Enable creation of ServiceAccount for pod. |
| opendesk-synapse.serviceAccount.labels | object | `{}` | Additional custom labels for the ServiceAccount. |
| opendesk-synapse.startupProbe.enabled | bool | `true` | Enables kubernetes StartupProbe. |
| opendesk-synapse.startupProbe.failureThreshold | int | `10` | Number of failed executions until container is terminated. |
| opendesk-synapse.startupProbe.initialDelaySeconds | int | `5` | Delay after container start until StartupProbe is executed. |
| opendesk-synapse.startupProbe.periodSeconds | int | `2` | Time between probe executions. |
| opendesk-synapse.startupProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse.startupProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse.terminationGracePeriodSeconds | int | `30` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-synapse.tolerations | list | `[]` | Tolerations for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-synapse.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-synapse.updateStrategy.type | string | `"RollingUpdate"` | Set to Recreate if you use persistent volume that cannot be mounted by more than one pods to make sure the pods is destroyed first. |
| opendesk-synapse-admin.affinity | object | `{}` | Affinity for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and  nodeAffinityPreset will be ignored when it's set |
| opendesk-synapse-admin.cleanup.deletePodsOnSuccess | bool | `true` | Keep Pods/Job logs after successful run. |
| opendesk-synapse-admin.cleanup.deletePodsOnSuccessTimeout | int | `180` | When deletePodsOnSuccess is enabled, the pod will be deleted after configured seconds. |
| opendesk-synapse-admin.commonAnnotations | object | `{}` | Additional custom annotations to add to all deployed objects. |
| opendesk-synapse-admin.commonLabels | object | `{}` | Additional custom labels to add to all deployed objects. |
| opendesk-synapse-admin.configuration.adminBot.backupPhrase | string | `""` | Backup Passphrase for adminbot |
| opendesk-synapse-admin.configuration.adminBot.name | string | `"adminbot"` | Name of adminbot user |
| opendesk-synapse-admin.configuration.adminBot.secretKey | string | `"access_token"` | Key of secret where adminbot access token is stored |
| opendesk-synapse-admin.configuration.adminBot.secretName | string | `"matrix-adminbot-account"` | Secret name where adminbot access token is stored |
| opendesk-synapse-admin.configuration.auditBot.backupPhrase | string | `""` |  |
| opendesk-synapse-admin.configuration.auditBot.name | string | `"auditbot"` | Name of auditbot user |
| opendesk-synapse-admin.configuration.database.channelBinding | string | `"prefer"` | This option controls the client's use of channel binding. |
| opendesk-synapse-admin.configuration.database.clientEncoding | string | `"auto"` | This sets the client_encoding configuration parameter for this connection. |
| opendesk-synapse-admin.configuration.database.connectTimeout | int | `10` | Maximum time to wait while connecting, in seconds. |
| opendesk-synapse-admin.configuration.database.connectionPoolMax | string | `"5"` | The minimum number of connections in pool. |
| opendesk-synapse-admin.configuration.database.connectionPoolMin | string | `"3"` | The minimum number of connections in pool. |
| opendesk-synapse-admin.configuration.database.gssencmode | string | `"prefer"` | This option determines whether or with what priority a secure GSS TCP/IP connection will be negotiated with the server. |
| opendesk-synapse-admin.configuration.database.host | string | `"postgresql"` | External database host address. |
| opendesk-synapse-admin.configuration.database.keepalives | int | `1` | Controls whether client-side TCP keepalives are used. |
| opendesk-synapse-admin.configuration.database.keepalivesCount | int | `3` | Controls the number of TCP keepalives that can be lost before the client's connection to the server is considered dead |
| opendesk-synapse-admin.configuration.database.keepalivesIdle | int | `10` | Controls the number of seconds of inactivity after which TCP should send a keepalive message to the server. |
| opendesk-synapse-admin.configuration.database.keepalivesInterval | int | `10` | Controls the number of seconds after which a TCP keepalive message that is not acknowledged by the server should be retransmitted. |
| opendesk-synapse-admin.configuration.database.name | string | `"matrix"` | External database name. |
| opendesk-synapse-admin.configuration.database.password.existingSecret.key | string | `""` | Key in secret containing the password. |
| opendesk-synapse-admin.configuration.database.password.existingSecret.name | string | `""` | Secret name containing password (higher precedence than plain value). |
| opendesk-synapse-admin.configuration.database.password.value | string | `""` | External database password key as plain value. |
| opendesk-synapse-admin.configuration.database.port | int | `5432` | External database port. |
| opendesk-synapse-admin.configuration.database.replication | bool | `false` | This option determines whether the connection should use the replication protocol instead of the normal protocol. |
| opendesk-synapse-admin.configuration.database.requireAuth | list | `[]` | Specifies the authentication method that the client requires from the server. |
| opendesk-synapse-admin.configuration.database.sslMinProtocolVersion | string | `"TLSv1.2"` | This parameter specifies the minimum SSL/TLS protocol version to allow for the connection |
| opendesk-synapse-admin.configuration.database.sslcompression | int | `0` | If set to 1, data sent over SSL connections will be compressed. |
| opendesk-synapse-admin.configuration.database.sslmode | string | `"prefer"` | This option determines whether or with what priority a secure SSL TCP/IP connection will be negotiated with the server. |
| opendesk-synapse-admin.configuration.database.user | string | `"matrix_user"` | External database user. |
| opendesk-synapse-admin.configuration.homeserver.baseUrl | string | `""` | URL of synapse deployment. As default the url of synapse will be used. |
| opendesk-synapse-admin.configuration.homeserver.serverName | string | `""` | Name of synapse server. As default the value of global.domain will be used. |
| opendesk-synapse-admin.configuration.ldap | object | `{"attributes":{"name":"description","uid":"cn"},"base":"dc=example,dc=localhost","bind_dn":"cn=readonly,dc=example,dc=localhost","bind_password":"","filter":"(memberOf=cn=managed-by-attribute-LivecollaborationAdmin,cn=groups,dc=swp-ldap,dc=internal)","uri":"ldaps://ldap.example.localhost:636"}` | LDAP config |
| opendesk-synapse-admin.configuration.ldap.attributes.name | string | `"description"` | Use LDAP description as name. |
| opendesk-synapse-admin.configuration.ldap.attributes.uid | string | `"cn"` | Use LDAP cn as UID. |
| opendesk-synapse-admin.configuration.ldap.base | string | `"dc=example,dc=localhost"` | LDAP base. |
| opendesk-synapse-admin.configuration.ldap.bind_dn | string | `"cn=readonly,dc=example,dc=localhost"` | LDAP DN. |
| opendesk-synapse-admin.configuration.ldap.bind_password | string | `""` | LDAP password. |
| opendesk-synapse-admin.configuration.ldap.filter | string | `"(memberOf=cn=managed-by-attribute-LivecollaborationAdmin,cn=groups,dc=swp-ldap,dc=internal)"` | LDAP filter to find all admins |
| opendesk-synapse-admin.configuration.ldap.uri | string | `"ldaps://ldap.example.localhost:636"` | LDAP URI. |
| opendesk-synapse-admin.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-synapse-admin.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Additional capabilities. |
| opendesk-synapse-admin.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-admin.containerSecurityContext.privileged | bool | `false` | Run container in privileged mode. |
| opendesk-synapse-admin.containerSecurityContext.readOnlyRootFilesystem | bool | `true` | Mounts the container's root filesystem as read-only. |
| opendesk-synapse-admin.containerSecurityContext.runAsNonRoot | bool | `true` | Run container as user. |
| opendesk-synapse-admin.containerSecurityContext.runAsUser | int | `10019` | Process user id. |
| opendesk-synapse-admin.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-synapse-admin.cron.activeDeadlineSeconds | int | `60` | Specify the max execution time of a cron pod. |
| opendesk-synapse-admin.cron.affinity | object | `{}` | Affinity for pod assignment. Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and nodeAffinityPreset will be ignored when it's set. |
| opendesk-synapse-admin.cron.concurrencyPolicy | string | `"Forbid"` | It specifies how to treat concurrent executions of a job that is created by this CronJob. The spec may specify only one of the following concurrency policies: "Allow", "Forbid", "Replace". |
| opendesk-synapse-admin.cron.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-synapse-admin.cron.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Security capabilities for container. |
| opendesk-synapse-admin.cron.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-admin.cron.containerSecurityContext.readOnlyRootFilesystem | bool | `true` | Mounts the container's root filesystem as read-only. |
| opendesk-synapse-admin.cron.containerSecurityContext.runAsGroup | int | `123` | Process group id. |
| opendesk-synapse-admin.cron.containerSecurityContext.runAsNonRoot | bool | `true` | Run container as a user. |
| opendesk-synapse-admin.cron.containerSecurityContext.runAsUser | int | `123` | Process user id. |
| opendesk-synapse-admin.cron.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-synapse-admin.cron.enabled | bool | `true` | Enable cron job. |
| opendesk-synapse-admin.cron.extraEnvVars | list | `[]` | Array with extra environment variables to add to cron container.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-synapse-admin.cron.extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts. |
| opendesk-synapse-admin.cron.extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| opendesk-synapse-admin.cron.failedJobsHistoryLimit | int | `1` | These fields specify how many failed jobs should be kept. Setting a limit to 0 corresponds to keeping none of the jobs after they finish. |
| opendesk-synapse-admin.cron.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse-admin.cron.image.registry | string | `""` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse-admin.cron.image.repository | string | `"bmi/opendesk/components/platform-development/images/opendesk-element-syncadmins"` | Container repository string. |
| opendesk-synapse-admin.cron.image.tag | string | `"1.0.3@sha256:1dea24d5f65a6f9ac63b402c772dd81dcd07a847d24845901c8a039461043097"` | Define image tag. |
| opendesk-synapse-admin.cron.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-synapse-admin.cron.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup |
| opendesk-synapse-admin.cron.nodeSelector | object | `{}` | Node labels for pod assignment. Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-synapse-admin.cron.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-synapse-admin.cron.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-admin.cron.podSecurityContext.fsGroup | int | `65532` | If specified, all processes of the container are also part of the supplementary group. |
| opendesk-synapse-admin.cron.podSecurityContext.fsGroupChangePolicy | string | `"Always"` | Change ownership and permission of the volume before being exposed inside a Pod. |
| opendesk-synapse-admin.cron.resources.limits.cpu | int | `1` | The max amount of CPUs to consume. |
| opendesk-synapse-admin.cron.resources.limits.memory | string | `"50Mi"` | The max amount of RAM to consume. |
| opendesk-synapse-admin.cron.resources.requests.cpu | string | `"50m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-synapse-admin.cron.resources.requests.memory | string | `"50Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-synapse-admin.cron.restartPolicy | string | `"Never"` | Container restart policy. |
| opendesk-synapse-admin.cron.schedule | string | `"*/5 * * * *"` | Cron schedule. |
| opendesk-synapse-admin.cron.successfulJobsHistoryLimit | int | `0` | These fields specify how many successful jobs should be kept. Setting a limit to 0 corresponds to keeping none of the jobs after they finish. |
| opendesk-synapse-admin.cron.terminationGracePeriodSeconds | int | `30` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-synapse-admin.cron.tolerations | list | `[]` | Tolerations for pod assignment. Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-synapse-admin.cron.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-synapse-admin.extraEnvVars | list | `[]` | Array with extra environment variables to add to containers.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-synapse-admin.extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts. |
| opendesk-synapse-admin.extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| opendesk-synapse-admin.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-synapse-admin.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse-admin.image.registry | string | `""` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse-admin.image.repository | string | `"zendis/opendesk-enterprise/components/supplier/element/images-mirror/synapse_admin"` | Container repository string. |
| opendesk-synapse-admin.image.tag | string | `"v16.105.4@sha256:ad5fc0484715ff3ee0d00837b66241647ced77af05396661ca552847d12babb6"` | Define image tag. |
| opendesk-synapse-admin.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-synapse-admin.ingress.annotations | object | `{}` | Define custom ingress annotations.  annotations:   nginx.ingress.kubernetes.io/rewrite-target: /  |
| opendesk-synapse-admin.ingress.enabled | bool | `true` | Enable create of Ingress. |
| opendesk-synapse-admin.ingress.host | string | `""` | Define the Fully Qualified Domain Name (FQDN) where adminbot should be reachable. This setting has higher precedence than global.registry. |
| opendesk-synapse-admin.ingress.ingressClassName | string | `"nginx"` | The Ingress controller class name. |
| opendesk-synapse-admin.ingress.path | string | `"/"` | Define the Ingress path. |
| opendesk-synapse-admin.ingress.pathType | string | `"Prefix"` | Each path in an Ingress is required to have a corresponding path type. Paths that do not include an explicit pathType will fail validation. There are three supported path types:  "ImplementationSpecific" => With this path type, matching is up to the IngressClass. Implementations can treat this                             as a separate pathType or treat it identically to Prefix or Exact path types. "Exact" => Matches the URL path exactly and with case sensitivity. "Prefix" => Matches based on a URL path prefix split by /.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#path-types  |
| opendesk-synapse-admin.ingress.tls | object | `{"enabled":true,"secretName":""}` | Secure an Ingress by specifying a Secret that contains a TLS private key and certificate.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#tls  |
| opendesk-synapse-admin.ingress.tls.enabled | bool | `true` | Enable TLS/SSL/HTTPS for Ingress.  |
| opendesk-synapse-admin.ingress.tls.secretName | string | `""` | The name of the kubernetes secret which contains a TLS private key and certificate. Hint: This secret is not created by this chart and must be provided. |
| opendesk-synapse-admin.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup |
| opendesk-synapse-admin.livenessProbe.enabled | bool | `true` | Enables kubernetes LivenessProbe. |
| opendesk-synapse-admin.livenessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-admin.livenessProbe.initialDelaySeconds | int | `1` | Delay after container start until LivenessProbe is executed. |
| opendesk-synapse-admin.livenessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-admin.livenessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-admin.livenessProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse-admin.nameOverride | string | `""` | String to partially override release name. |
| opendesk-synapse-admin.nodeSelector | object | `{}` | Node labels for pod assignment Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-synapse-admin.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-synapse-admin.podLabels | object | `{}` | Pod Labels. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| opendesk-synapse-admin.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-admin.podSecurityContext.fsGroup | int | `10019` | If specified, all processes of the container are also part of the supplementary group |
| opendesk-synapse-admin.readinessProbe.enabled | bool | `true` | Enables kubernetes ReadinessProbe. |
| opendesk-synapse-admin.readinessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-admin.readinessProbe.initialDelaySeconds | int | `1` | Delay after container start until ReadinessProbe is executed. |
| opendesk-synapse-admin.readinessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-admin.readinessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-admin.readinessProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse-admin.replicaCount | int | `1` | Set the amount of replicas of statefulset. |
| opendesk-synapse-admin.resources.limits.cpu | int | `4` | The max amount of CPUs to consume. |
| opendesk-synapse-admin.resources.limits.memory | string | `"500Mi"` | The max amount of RAM to consume. |
| opendesk-synapse-admin.resources.requests.cpu | string | `"50m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-synapse-admin.resources.requests.memory | string | `"50Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-synapse-admin.service.annotations | object | `{}` | Additional custom annotations |
| opendesk-synapse-admin.service.clusterIP | string | `"None"` | Set the clusterIP to None to create a Headless Service. |
| opendesk-synapse-admin.service.enabled | bool | `true` | Enable kubernetes service creation. |
| opendesk-synapse-admin.service.ports.web.containerPort | int | `3000` | Internal port. |
| opendesk-synapse-admin.service.ports.web.port | int | `80` | Accessible port. |
| opendesk-synapse-admin.service.ports.web.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse-admin.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-synapse-admin.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-synapse-admin.serviceAccount.automountServiceAccountToken | bool | `false` | Allows auto mount of ServiceAccountToken on the serviceAccount created. Can be set to false if pods using this serviceAccount do not need to use K8s API. |
| opendesk-synapse-admin.serviceAccount.create | bool | `true` | Enable creation of ServiceAccount for pod. |
| opendesk-synapse-admin.serviceAccount.labels | object | `{}` | Additional custom labels for the ServiceAccount. |
| opendesk-synapse-admin.startupProbe.enabled | bool | `true` | Enables kubernetes StartupProbe. |
| opendesk-synapse-admin.startupProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-admin.startupProbe.initialDelaySeconds | int | `5` | Delay after container start until StartupProbe is executed. |
| opendesk-synapse-admin.startupProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-admin.startupProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-admin.startupProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse-admin.terminationGracePeriodSeconds | int | `30` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-synapse-admin.tolerations | list | `[]` | Tolerations for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-synapse-admin.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-synapse-admin.updateStrategy.type | string | `"RollingUpdate"` | Set to Recreate if you use persistent volume that cannot be mounted by more than one pods to make sure the pods is destroyed first. |
| opendesk-synapse-adminbot-bootstrap.cleanup.deletePodsOnSuccess | bool | `true` | Keep Pods/Job logs after successful run. |
| opendesk-synapse-adminbot-bootstrap.cleanup.deletePodsOnSuccessTimeout | int | `3600` | When deletePodsOnSuccess is enabled, the pod will be deleted after configured seconds. |
| opendesk-synapse-adminbot-bootstrap.configuration.deviceId | string | `"DEFAULT"` | device id of the session that should be used |
| opendesk-synapse-adminbot-bootstrap.configuration.password | string | `""` | password of the user that should be created. Ignored when `passwordExistingSecret.name` is set. |
| opendesk-synapse-adminbot-bootstrap.configuration.passwordExistingSecret | object | `{"key":"password","name":""}` | source the account password from an existing Secret instead of `password`. When `name` is set the chart does not create its own password Secret; the job reads MATRIX_PASSWORD from this Secret/key. |
| opendesk-synapse-adminbot-bootstrap.configuration.pipeConfig.asToken | string | `""` | application service token |
| opendesk-synapse-adminbot-bootstrap.configuration.pipeConfig.backupPassphrase | string | `""` | backup passphrase |
| opendesk-synapse-adminbot-bootstrap.configuration.pipeConfig.enabled | bool | `false` | wether to create a secret for the adminbot/auditbot pipconfig |
| opendesk-synapse-adminbot-bootstrap.configuration.pipeConfig.homeserverName | string | `""` | Name of synapse server. As default the name of synapse will be used. |
| opendesk-synapse-adminbot-bootstrap.configuration.pipeConfig.hsToken | string | `""` | homeserver token |
| opendesk-synapse-adminbot-bootstrap.configuration.pipeConfig.secretName | string | `""` | name of the secret that will be created for the pipe config |
| opendesk-synapse-adminbot-bootstrap.configuration.pipeConfig.serviceUrl | string | `""` | service url |
| opendesk-synapse-adminbot-bootstrap.configuration.pipeConfig.type | string | `"admin"` | type of pipeconfig (only "admin" or "audit" are supported) |
| opendesk-synapse-adminbot-bootstrap.configuration.pod | string | `"opendesk-synapse-0"` | name of the pod where the synapse is running |
| opendesk-synapse-adminbot-bootstrap.configuration.secretName | string | `""` | name of the secret that will be created for the user |
| opendesk-synapse-adminbot-bootstrap.configuration.username | string | `""` | name of the user that should be created |
| opendesk-synapse-adminbot-bootstrap.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-synapse-adminbot-bootstrap.image.digest | string | `""` | use digest instead of image tag, has precedence over tag! |
| opendesk-synapse-adminbot-bootstrap.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse-adminbot-bootstrap.image.registry | string | `"docker.io"` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse-adminbot-bootstrap.image.repository | string | `"alpine/k8s"` | Container repository string. |
| opendesk-synapse-adminbot-bootstrap.image.tag | string | `"1.27.4"` | Overrides the image tag whose default is the chart appVersion. Has no effect if digest is used! |
| opendesk-synapse-adminbot-bootstrap.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-synapse-adminbot-bootstrap.nameOverride | string | `""` | String to partially override release name. |
| opendesk-synapse-adminbot-bootstrap.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-synapse-adminbot-bootstrap.resources.limits.cpu | int | `1` | The max amount of CPUs to consume. |
| opendesk-synapse-adminbot-bootstrap.resources.limits.memory | string | `"1Gi"` | The max amount of RAM to consume. |
| opendesk-synapse-adminbot-bootstrap.resources.requests.cpu | string | `"500m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-synapse-adminbot-bootstrap.resources.requests.memory | string | `"256Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-synapse-adminbot-bootstrap.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-synapse-adminbot-pipe.affinity | object | `{}` | Affinity for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and  nodeAffinityPreset will be ignored when it's set |
| opendesk-synapse-adminbot-pipe.cleanup.keepPVCOnDelete | bool | `false` | Keep persistence on delete of this release. |
| opendesk-synapse-adminbot-pipe.commonAnnotations | object | `{}` | Additional custom annotations to add to all deployed objects. |
| opendesk-synapse-adminbot-pipe.commonLabels | object | `{}` | Additional custom labels to add to all deployed objects. |
| opendesk-synapse-adminbot-pipe.configuration.secretName | string | `""` | Secret where adminbot/auditbot config is stored (created with opendesk-synapse-create-account) |
| opendesk-synapse-adminbot-pipe.configuration.serviceName | string | `""` | Service name |
| opendesk-synapse-adminbot-pipe.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-synapse-adminbot-pipe.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Additional capabilities. |
| opendesk-synapse-adminbot-pipe.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-adminbot-pipe.containerSecurityContext.privileged | bool | `false` | Run container in privileged mode. |
| opendesk-synapse-adminbot-pipe.containerSecurityContext.readOnlyRootFilesystem | bool | `true` | Mounts the container's root filesystem as read-only. |
| opendesk-synapse-adminbot-pipe.containerSecurityContext.runAsNonRoot | bool | `true` | Run container as user. |
| opendesk-synapse-adminbot-pipe.containerSecurityContext.runAsUser | int | `10006` | Process user id. |
| opendesk-synapse-adminbot-pipe.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-synapse-adminbot-pipe.extraEnvVars | list | `[]` | Array with extra environment variables to add to containers.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-synapse-adminbot-pipe.extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts. |
| opendesk-synapse-adminbot-pipe.extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| opendesk-synapse-adminbot-pipe.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-synapse-adminbot-pipe.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse-adminbot-pipe.image.registry | string | `""` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse-adminbot-pipe.image.repository | string | `"zendis/opendesk-enterprise/components/supplier/element/images-mirror/pipe"` | Container repository string. |
| opendesk-synapse-adminbot-pipe.image.tag | string | `"6.3.1@sha256:7f487af25f220d31aa987665f9d1393b42e925c6b1a7e0458daaa91e8e7bf0c4"` | Define image tag. |
| opendesk-synapse-adminbot-pipe.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-synapse-adminbot-pipe.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup |
| opendesk-synapse-adminbot-pipe.livenessProbe.enabled | bool | `true` | Enables kubernetes LivenessProbe. |
| opendesk-synapse-adminbot-pipe.livenessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-adminbot-pipe.livenessProbe.initialDelaySeconds | int | `1` | Delay after container start until LivenessProbe is executed. |
| opendesk-synapse-adminbot-pipe.livenessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-adminbot-pipe.livenessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-adminbot-pipe.livenessProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-synapse-adminbot-pipe.nameOverride | string | `""` | String to partially override release name. |
| opendesk-synapse-adminbot-pipe.nodeSelector | object | `{}` | Node labels for pod assignment Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-synapse-adminbot-pipe.persistence.accessModes | list | `["ReadWriteOnce"]` | The volume access modes, some of "ReadWriteOnce", "ReadOnlyMany", "ReadWriteMany", "ReadWriteOncePod".  "ReadWriteOnce" => The volume can be mounted as read-write by a single node. ReadWriteOnce access mode still can                    allow multiple pods to access the volume when the pods are running on the same node. "ReadOnlyMany" => The volume can be mounted as read-only by many nodes. "ReadWriteMany" => The volume can be mounted as read-write by many nodes. "ReadWriteOncePod" => The volume can be mounted as read-write by a single Pod. Use ReadWriteOncePod access mode if                       you want to ensure that only one pod across whole cluster can read that PVC or write to it.  |
| opendesk-synapse-adminbot-pipe.persistence.annotations | object | `{}` | Annotations for the PVC. |
| opendesk-synapse-adminbot-pipe.persistence.dataSource | object | `{}` | Custom PVC data source. |
| opendesk-synapse-adminbot-pipe.persistence.enabled | bool | `true` | Enable data persistence (true) or use temporary storage (false). |
| opendesk-synapse-adminbot-pipe.persistence.existingClaim | string | `""` | Use an already existing claim. |
| opendesk-synapse-adminbot-pipe.persistence.labels | object | `{}` | Labels for the PVC. |
| opendesk-synapse-adminbot-pipe.persistence.selector | object | `{}` | Selector to match an existing Persistent Volume (this value is evaluated as a template)  selector:   matchLabels:     app: my-app  |
| opendesk-synapse-adminbot-pipe.persistence.size | string | `"100Mi"` | The volume size with unit. |
| opendesk-synapse-adminbot-pipe.persistence.storageClass | string | `""` | The (storage) class of PV. |
| opendesk-synapse-adminbot-pipe.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-synapse-adminbot-pipe.podLabels | object | `{}` | Pod Labels. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| opendesk-synapse-adminbot-pipe.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-adminbot-pipe.podSecurityContext.fsGroup | int | `10006` | If specified, all processes of the container are also part of the supplementary group |
| opendesk-synapse-adminbot-pipe.podSecurityContext.runAsUser | int | `10006` |  |
| opendesk-synapse-adminbot-pipe.podSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` |  |
| opendesk-synapse-adminbot-pipe.readinessProbe.enabled | bool | `true` | Enables kubernetes ReadinessProbe. |
| opendesk-synapse-adminbot-pipe.readinessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-adminbot-pipe.readinessProbe.initialDelaySeconds | int | `1` | Delay after container start until ReadinessProbe is executed. |
| opendesk-synapse-adminbot-pipe.readinessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-adminbot-pipe.readinessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-adminbot-pipe.readinessProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-synapse-adminbot-pipe.replicaCount | int | `1` | Set the amount of replicas of statefulset. |
| opendesk-synapse-adminbot-pipe.resources.limits.cpu | int | `4` | The max amount of CPUs to consume. |
| opendesk-synapse-adminbot-pipe.resources.limits.memory | string | `"1Gi"` | The max amount of RAM to consume. |
| opendesk-synapse-adminbot-pipe.resources.requests.cpu | string | `"10m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-synapse-adminbot-pipe.resources.requests.memory | string | `"100Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-synapse-adminbot-pipe.service.annotations | object | `{}` | Additional custom annotations |
| opendesk-synapse-adminbot-pipe.service.clusterIP | string | `"None"` | Set the clusterIP to None to create a Headless Service. |
| opendesk-synapse-adminbot-pipe.service.enabled | bool | `true` | Enable kubernetes service creation. |
| opendesk-synapse-adminbot-pipe.service.ports.as-9995.containerPort | int | `9995` | Internal port. |
| opendesk-synapse-adminbot-pipe.service.ports.as-9995.port | int | `9995` | Accessible port. |
| opendesk-synapse-adminbot-pipe.service.ports.as-9995.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse-adminbot-pipe.service.ports.metrics.containerPort | int | `8080` | Internal port. |
| opendesk-synapse-adminbot-pipe.service.ports.metrics.port | int | `8080` | Accessible port. |
| opendesk-synapse-adminbot-pipe.service.ports.metrics.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse-adminbot-pipe.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-synapse-adminbot-pipe.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-synapse-adminbot-pipe.serviceAccount.automountServiceAccountToken | bool | `false` | Allows auto mount of ServiceAccountToken on the serviceAccount created. Can be set to false if pods using this serviceAccount do not need to use K8s API. |
| opendesk-synapse-adminbot-pipe.serviceAccount.create | bool | `true` | Enable creation of ServiceAccount for pod. |
| opendesk-synapse-adminbot-pipe.serviceAccount.labels | object | `{}` | Additional custom labels for the ServiceAccount. |
| opendesk-synapse-adminbot-pipe.startupProbe.enabled | bool | `true` | Enables kubernetes StartupProbe. |
| opendesk-synapse-adminbot-pipe.startupProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-adminbot-pipe.startupProbe.initialDelaySeconds | int | `1` | Delay after container start until StartupProbe is executed. |
| opendesk-synapse-adminbot-pipe.startupProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-adminbot-pipe.startupProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-adminbot-pipe.startupProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-synapse-adminbot-pipe.terminationGracePeriodSeconds | int | `30` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-synapse-adminbot-pipe.tolerations | list | `[]` | Tolerations for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-synapse-adminbot-pipe.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-synapse-adminbot-pipe.updateStrategy.type | string | `"RollingUpdate"` | Set to Recreate if you use persistent volume that cannot be mounted by more than one pods to make sure the pods is destroyed first. |
| opendesk-synapse-adminbot-web.affinity | object | `{}` | Affinity for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and  nodeAffinityPreset will be ignored when it's set |
| opendesk-synapse-adminbot-web.commonAnnotations | object | `{}` | Additional custom annotations to add to all deployed objects. |
| opendesk-synapse-adminbot-web.commonLabels | object | `{}` | Additional custom labels to add to all deployed objects. |
| opendesk-synapse-adminbot-web.configuration.homeserver.baseUrl | string | `""` | URL of synapse deployment. As default the url of synapse will be used. |
| opendesk-synapse-adminbot-web.configuration.homeserver.serverName | string | `""` | Name of synapse server. As default the name of synapse will be used. |
| opendesk-synapse-adminbot-web.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-synapse-adminbot-web.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Additional capabilities. |
| opendesk-synapse-adminbot-web.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-adminbot-web.containerSecurityContext.privileged | bool | `false` | Run container in privileged mode. |
| opendesk-synapse-adminbot-web.containerSecurityContext.readOnlyRootFilesystem | bool | `true` | Mounts the container's root filesystem as read-only. |
| opendesk-synapse-adminbot-web.containerSecurityContext.runAsNonRoot | bool | `true` | Run container as user. |
| opendesk-synapse-adminbot-web.containerSecurityContext.runAsUser | int | `10004` | Process user id. |
| opendesk-synapse-adminbot-web.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-synapse-adminbot-web.extraEnvVars | list | `[]` | Array with extra environment variables to add to containers.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-synapse-adminbot-web.extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts. |
| opendesk-synapse-adminbot-web.extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| opendesk-synapse-adminbot-web.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-synapse-adminbot-web.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse-adminbot-web.image.registry | string | `""` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse-adminbot-web.image.repository | string | `"zendis/opendesk-enterprise/components/supplier/element/images-mirror/access_element_web"` | Container repository string. |
| opendesk-synapse-adminbot-web.image.tag | string | `"v1.11.85@sha256:0e36121cbaab5a8146ef8561d8e77b38f711f855f1a353df3bb96a8d13303812"` | Define image tag. |
| opendesk-synapse-adminbot-web.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-synapse-adminbot-web.ingress.annotations | object | `{}` | Define custom ingress annotations.  annotations:   nginx.ingress.kubernetes.io/rewrite-target: /  |
| opendesk-synapse-adminbot-web.ingress.enabled | bool | `true` | Enable create of Ingress. |
| opendesk-synapse-adminbot-web.ingress.host | string | `""` | Define the Fully Qualified Domain Name (FQDN) where adminbot should be reachable. This setting has higher precedence than global.registry. |
| opendesk-synapse-adminbot-web.ingress.ingressClassName | string | `"nginx"` | The Ingress controller class name. |
| opendesk-synapse-adminbot-web.ingress.path | string | `"/"` | Define the Ingress path. |
| opendesk-synapse-adminbot-web.ingress.pathType | string | `"Prefix"` | Each path in an Ingress is required to have a corresponding path type. Paths that do not include an explicit pathType will fail validation. There are three supported path types:  "ImplementationSpecific" => With this path type, matching is up to the IngressClass. Implementations can treat this                             as a separate pathType or treat it identically to Prefix or Exact path types. "Exact" => Matches the URL path exactly and with case sensitivity. "Prefix" => Matches based on a URL path prefix split by /.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#path-types  |
| opendesk-synapse-adminbot-web.ingress.tls | object | `{"enabled":true,"secretName":""}` | Secure an Ingress by specifying a Secret that contains a TLS private key and certificate.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#tls  |
| opendesk-synapse-adminbot-web.ingress.tls.enabled | bool | `true` | Enable TLS/SSL/HTTPS for Ingress.  |
| opendesk-synapse-adminbot-web.ingress.tls.secretName | string | `""` | The name of the kubernetes secret which contains a TLS private key and certificate. Hint: This secret is not created by this chart and must be provided. |
| opendesk-synapse-adminbot-web.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup |
| opendesk-synapse-adminbot-web.livenessProbe.enabled | bool | `true` | Enables kubernetes LivenessProbe. |
| opendesk-synapse-adminbot-web.livenessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-adminbot-web.livenessProbe.initialDelaySeconds | int | `1` | Delay after container start until LivenessProbe is executed. |
| opendesk-synapse-adminbot-web.livenessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-adminbot-web.livenessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-adminbot-web.livenessProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse-adminbot-web.nameOverride | string | `""` | String to partially override release name. |
| opendesk-synapse-adminbot-web.nodeSelector | object | `{}` | Node labels for pod assignment Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-synapse-adminbot-web.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-synapse-adminbot-web.podLabels | object | `{}` | Pod Labels. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| opendesk-synapse-adminbot-web.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-adminbot-web.podSecurityContext.fsGroup | int | `10004` | If specified, all processes of the container are also part of the supplementary group |
| opendesk-synapse-adminbot-web.readinessProbe.enabled | bool | `true` | Enables kubernetes ReadinessProbe. |
| opendesk-synapse-adminbot-web.readinessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-adminbot-web.readinessProbe.initialDelaySeconds | int | `1` | Delay after container start until ReadinessProbe is executed. |
| opendesk-synapse-adminbot-web.readinessProbe.periodSeconds | int | `3` | Time between probe executions. |
| opendesk-synapse-adminbot-web.readinessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-adminbot-web.readinessProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse-adminbot-web.replicaCount | int | `1` | Set the amount of replicas of statefulset. |
| opendesk-synapse-adminbot-web.resources.limits.cpu | int | `1` | The max amount of CPUs to consume. |
| opendesk-synapse-adminbot-web.resources.limits.memory | string | `"200Mi"` | The max amount of RAM to consume. |
| opendesk-synapse-adminbot-web.resources.requests.cpu | string | `"50m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-synapse-adminbot-web.resources.requests.memory | string | `"50Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-synapse-adminbot-web.service.annotations | object | `{}` | Additional custom annotations |
| opendesk-synapse-adminbot-web.service.clusterIP | string | `"None"` | Set the clusterIP to None to create a Headless Service. |
| opendesk-synapse-adminbot-web.service.enabled | bool | `true` | Enable kubernetes service creation. |
| opendesk-synapse-adminbot-web.service.ports.web.containerPort | int | `8080` | Internal port. |
| opendesk-synapse-adminbot-web.service.ports.web.port | int | `80` | Accessible port. |
| opendesk-synapse-adminbot-web.service.ports.web.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse-adminbot-web.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-synapse-adminbot-web.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-synapse-adminbot-web.serviceAccount.automountServiceAccountToken | bool | `false` | Allows auto mount of ServiceAccountToken on the serviceAccount created. Can be set to false if pods using this serviceAccount do not need to use K8s API. |
| opendesk-synapse-adminbot-web.serviceAccount.create | bool | `true` | Enable creation of ServiceAccount for pod. |
| opendesk-synapse-adminbot-web.serviceAccount.labels | object | `{}` | Additional custom labels for the ServiceAccount. |
| opendesk-synapse-adminbot-web.startupProbe.enabled | bool | `true` | Enables kubernetes StartupProbe. |
| opendesk-synapse-adminbot-web.startupProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-adminbot-web.startupProbe.initialDelaySeconds | int | `2` | Delay after container start until StartupProbe is executed. |
| opendesk-synapse-adminbot-web.startupProbe.periodSeconds | int | `3` | Time between probe executions. |
| opendesk-synapse-adminbot-web.startupProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-adminbot-web.startupProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse-adminbot-web.terminationGracePeriodSeconds | int | `30` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-synapse-adminbot-web.tolerations | list | `[]` | Tolerations for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-synapse-adminbot-web.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-synapse-adminbot-web.updateStrategy.type | string | `"RollingUpdate"` | Set to Recreate if you use persistent volume that cannot be mounted by more than one pods to make sure the pods is destroyed first. |
| opendesk-synapse-auditbot-bootstrap.cleanup.deletePodsOnSuccess | bool | `true` | Keep Pods/Job logs after successful run. |
| opendesk-synapse-auditbot-bootstrap.cleanup.deletePodsOnSuccessTimeout | int | `3600` | When deletePodsOnSuccess is enabled, the pod will be deleted after configured seconds. |
| opendesk-synapse-auditbot-bootstrap.configuration.deviceId | string | `"DEFAULT"` | device id of the session that should be used |
| opendesk-synapse-auditbot-bootstrap.configuration.password | string | `""` | password of the user that should be created. Ignored when `passwordExistingSecret.name` is set. |
| opendesk-synapse-auditbot-bootstrap.configuration.passwordExistingSecret | object | `{"key":"password","name":""}` | source the account password from an existing Secret instead of `password`. When `name` is set the chart does not create its own password Secret; the job reads MATRIX_PASSWORD from this Secret/key. |
| opendesk-synapse-auditbot-bootstrap.configuration.pipeConfig.asToken | string | `""` | application service token |
| opendesk-synapse-auditbot-bootstrap.configuration.pipeConfig.backupPassphrase | string | `""` | backup passphrase |
| opendesk-synapse-auditbot-bootstrap.configuration.pipeConfig.enabled | bool | `false` | wether to create a secret for the adminbot/auditbot pipconfig |
| opendesk-synapse-auditbot-bootstrap.configuration.pipeConfig.homeserverName | string | `""` | Name of synapse server. As default the name of synapse will be used. |
| opendesk-synapse-auditbot-bootstrap.configuration.pipeConfig.hsToken | string | `""` | homeserver token |
| opendesk-synapse-auditbot-bootstrap.configuration.pipeConfig.secretName | string | `""` | name of the secret that will be created for the pipe config |
| opendesk-synapse-auditbot-bootstrap.configuration.pipeConfig.serviceUrl | string | `""` | service url |
| opendesk-synapse-auditbot-bootstrap.configuration.pipeConfig.type | string | `"admin"` | type of pipeconfig (only "admin" or "audit" are supported) |
| opendesk-synapse-auditbot-bootstrap.configuration.pod | string | `"opendesk-synapse-0"` | name of the pod where the synapse is running |
| opendesk-synapse-auditbot-bootstrap.configuration.secretName | string | `""` | name of the secret that will be created for the user |
| opendesk-synapse-auditbot-bootstrap.configuration.username | string | `""` | name of the user that should be created |
| opendesk-synapse-auditbot-bootstrap.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-synapse-auditbot-bootstrap.image.digest | string | `""` | use digest instead of image tag, has precedence over tag! |
| opendesk-synapse-auditbot-bootstrap.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse-auditbot-bootstrap.image.registry | string | `"docker.io"` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse-auditbot-bootstrap.image.repository | string | `"alpine/k8s"` | Container repository string. |
| opendesk-synapse-auditbot-bootstrap.image.tag | string | `"1.27.4"` | Overrides the image tag whose default is the chart appVersion. Has no effect if digest is used! |
| opendesk-synapse-auditbot-bootstrap.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-synapse-auditbot-bootstrap.nameOverride | string | `""` | String to partially override release name. |
| opendesk-synapse-auditbot-bootstrap.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-synapse-auditbot-bootstrap.resources.limits.cpu | int | `1` | The max amount of CPUs to consume. |
| opendesk-synapse-auditbot-bootstrap.resources.limits.memory | string | `"1Gi"` | The max amount of RAM to consume. |
| opendesk-synapse-auditbot-bootstrap.resources.requests.cpu | string | `"500m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-synapse-auditbot-bootstrap.resources.requests.memory | string | `"256Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-synapse-auditbot-bootstrap.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-synapse-auditbot-pipe.affinity | object | `{}` | Affinity for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and  nodeAffinityPreset will be ignored when it's set |
| opendesk-synapse-auditbot-pipe.cleanup.keepPVCOnDelete | bool | `false` | Keep persistence on delete of this release. |
| opendesk-synapse-auditbot-pipe.commonAnnotations | object | `{}` | Additional custom annotations to add to all deployed objects. |
| opendesk-synapse-auditbot-pipe.commonLabels | object | `{}` | Additional custom labels to add to all deployed objects. |
| opendesk-synapse-auditbot-pipe.configuration.secretName | string | `""` | Secret where adminbot/auditbot config is stored (created with opendesk-synapse-create-account) |
| opendesk-synapse-auditbot-pipe.configuration.serviceName | string | `""` | Service name |
| opendesk-synapse-auditbot-pipe.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-synapse-auditbot-pipe.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Additional capabilities. |
| opendesk-synapse-auditbot-pipe.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-auditbot-pipe.containerSecurityContext.privileged | bool | `false` | Run container in privileged mode. |
| opendesk-synapse-auditbot-pipe.containerSecurityContext.readOnlyRootFilesystem | bool | `true` | Mounts the container's root filesystem as read-only. |
| opendesk-synapse-auditbot-pipe.containerSecurityContext.runAsNonRoot | bool | `true` | Run container as user. |
| opendesk-synapse-auditbot-pipe.containerSecurityContext.runAsUser | int | `10006` | Process user id. |
| opendesk-synapse-auditbot-pipe.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-synapse-auditbot-pipe.extraEnvVars | list | `[]` | Array with extra environment variables to add to containers.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-synapse-auditbot-pipe.extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts. |
| opendesk-synapse-auditbot-pipe.extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| opendesk-synapse-auditbot-pipe.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-synapse-auditbot-pipe.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse-auditbot-pipe.image.registry | string | `""` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse-auditbot-pipe.image.repository | string | `"zendis/opendesk-enterprise/components/supplier/element/images-mirror/pipe"` | Container repository string. |
| opendesk-synapse-auditbot-pipe.image.tag | string | `"6.3.1@sha256:7f487af25f220d31aa987665f9d1393b42e925c6b1a7e0458daaa91e8e7bf0c4"` | Define image tag. |
| opendesk-synapse-auditbot-pipe.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-synapse-auditbot-pipe.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup |
| opendesk-synapse-auditbot-pipe.livenessProbe.enabled | bool | `true` | Enables kubernetes LivenessProbe. |
| opendesk-synapse-auditbot-pipe.livenessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-auditbot-pipe.livenessProbe.initialDelaySeconds | int | `1` | Delay after container start until LivenessProbe is executed. |
| opendesk-synapse-auditbot-pipe.livenessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-auditbot-pipe.livenessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-auditbot-pipe.livenessProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-synapse-auditbot-pipe.nameOverride | string | `""` | String to partially override release name. |
| opendesk-synapse-auditbot-pipe.nodeSelector | object | `{}` | Node labels for pod assignment Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-synapse-auditbot-pipe.persistence.accessModes | list | `["ReadWriteOnce"]` | The volume access modes, some of "ReadWriteOnce", "ReadOnlyMany", "ReadWriteMany", "ReadWriteOncePod".  "ReadWriteOnce" => The volume can be mounted as read-write by a single node. ReadWriteOnce access mode still can                    allow multiple pods to access the volume when the pods are running on the same node. "ReadOnlyMany" => The volume can be mounted as read-only by many nodes. "ReadWriteMany" => The volume can be mounted as read-write by many nodes. "ReadWriteOncePod" => The volume can be mounted as read-write by a single Pod. Use ReadWriteOncePod access mode if                       you want to ensure that only one pod across whole cluster can read that PVC or write to it.  |
| opendesk-synapse-auditbot-pipe.persistence.annotations | object | `{}` | Annotations for the PVC. |
| opendesk-synapse-auditbot-pipe.persistence.dataSource | object | `{}` | Custom PVC data source. |
| opendesk-synapse-auditbot-pipe.persistence.enabled | bool | `true` | Enable data persistence (true) or use temporary storage (false). |
| opendesk-synapse-auditbot-pipe.persistence.existingClaim | string | `""` | Use an already existing claim. |
| opendesk-synapse-auditbot-pipe.persistence.labels | object | `{}` | Labels for the PVC. |
| opendesk-synapse-auditbot-pipe.persistence.selector | object | `{}` | Selector to match an existing Persistent Volume (this value is evaluated as a template)  selector:   matchLabels:     app: my-app  |
| opendesk-synapse-auditbot-pipe.persistence.size | string | `"100Mi"` | The volume size with unit. |
| opendesk-synapse-auditbot-pipe.persistence.storageClass | string | `""` | The (storage) class of PV. |
| opendesk-synapse-auditbot-pipe.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-synapse-auditbot-pipe.podLabels | object | `{}` | Pod Labels. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| opendesk-synapse-auditbot-pipe.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-auditbot-pipe.podSecurityContext.fsGroup | int | `10006` | If specified, all processes of the container are also part of the supplementary group |
| opendesk-synapse-auditbot-pipe.podSecurityContext.runAsUser | int | `10006` |  |
| opendesk-synapse-auditbot-pipe.podSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` |  |
| opendesk-synapse-auditbot-pipe.readinessProbe.enabled | bool | `true` | Enables kubernetes ReadinessProbe. |
| opendesk-synapse-auditbot-pipe.readinessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-auditbot-pipe.readinessProbe.initialDelaySeconds | int | `1` | Delay after container start until ReadinessProbe is executed. |
| opendesk-synapse-auditbot-pipe.readinessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-auditbot-pipe.readinessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-auditbot-pipe.readinessProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-synapse-auditbot-pipe.replicaCount | int | `1` | Set the amount of replicas of statefulset. |
| opendesk-synapse-auditbot-pipe.resources.limits.cpu | int | `4` | The max amount of CPUs to consume. |
| opendesk-synapse-auditbot-pipe.resources.limits.memory | string | `"1Gi"` | The max amount of RAM to consume. |
| opendesk-synapse-auditbot-pipe.resources.requests.cpu | string | `"10m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-synapse-auditbot-pipe.resources.requests.memory | string | `"100Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-synapse-auditbot-pipe.service.annotations | object | `{}` | Additional custom annotations |
| opendesk-synapse-auditbot-pipe.service.clusterIP | string | `"None"` | Set the clusterIP to None to create a Headless Service. |
| opendesk-synapse-auditbot-pipe.service.enabled | bool | `true` | Enable kubernetes service creation. |
| opendesk-synapse-auditbot-pipe.service.ports.as-9995.containerPort | int | `9995` | Internal port. |
| opendesk-synapse-auditbot-pipe.service.ports.as-9995.port | int | `9995` | Accessible port. |
| opendesk-synapse-auditbot-pipe.service.ports.as-9995.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse-auditbot-pipe.service.ports.metrics.containerPort | int | `8080` | Internal port. |
| opendesk-synapse-auditbot-pipe.service.ports.metrics.port | int | `8080` | Accessible port. |
| opendesk-synapse-auditbot-pipe.service.ports.metrics.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse-auditbot-pipe.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-synapse-auditbot-pipe.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-synapse-auditbot-pipe.serviceAccount.automountServiceAccountToken | bool | `false` | Allows auto mount of ServiceAccountToken on the serviceAccount created. Can be set to false if pods using this serviceAccount do not need to use K8s API. |
| opendesk-synapse-auditbot-pipe.serviceAccount.create | bool | `true` | Enable creation of ServiceAccount for pod. |
| opendesk-synapse-auditbot-pipe.serviceAccount.labels | object | `{}` | Additional custom labels for the ServiceAccount. |
| opendesk-synapse-auditbot-pipe.startupProbe.enabled | bool | `true` | Enables kubernetes StartupProbe. |
| opendesk-synapse-auditbot-pipe.startupProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-auditbot-pipe.startupProbe.initialDelaySeconds | int | `1` | Delay after container start until StartupProbe is executed. |
| opendesk-synapse-auditbot-pipe.startupProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-auditbot-pipe.startupProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-auditbot-pipe.startupProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-synapse-auditbot-pipe.terminationGracePeriodSeconds | int | `30` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-synapse-auditbot-pipe.tolerations | list | `[]` | Tolerations for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-synapse-auditbot-pipe.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-synapse-auditbot-pipe.updateStrategy.type | string | `"RollingUpdate"` | Set to Recreate if you use persistent volume that cannot be mounted by more than one pods to make sure the pods is destroyed first. |
| opendesk-synapse-groupsync.affinity | object | `{}` | Affinity for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and  nodeAffinityPreset will be ignored when it's set |
| opendesk-synapse-groupsync.commonAnnotations | object | `{}` | Additional custom annotations to add to all deployed objects. |
| opendesk-synapse-groupsync.commonLabels | object | `{}` | Additional custom labels to add to all deployed objects. |
| opendesk-synapse-groupsync.configuration.asToken | string | `""` | Application Service Token for groupsync |
| opendesk-synapse-groupsync.configuration.dryRun | bool | `false` | Set to true to only show what would be done instead of actually changing the database |
| opendesk-synapse-groupsync.configuration.groupSyncService | string | `"opendesk-synapse-groupsync"` | Name of group sync service (default opendesk-synapse-groupsync) |
| opendesk-synapse-groupsync.configuration.homeserverName | string | `""` | Name of homeserver |
| opendesk-synapse-groupsync.configuration.hsToken | string | `""` | Appservice Homeserver Token for groupsync |
| opendesk-synapse-groupsync.configuration.id | string | `"gps"` | Appservice id for groupsync |
| opendesk-synapse-groupsync.configuration.ldap | object | `{"attributes":{"name":"description","uid":"cn"},"base":"dc=example,dc=localhost","bind_dn":"cn=readonly,dc=example,dc=localhost","bind_password":"","check_interval_seconds":60,"type":"mapped-ldap","uri":"ldaps://ldap.example.localhost:636"}` | LDAP config |
| opendesk-synapse-groupsync.configuration.ldap.attributes.name | string | `"description"` | Use LDAP description as name. |
| opendesk-synapse-groupsync.configuration.ldap.attributes.uid | string | `"cn"` | Use LDAP cn as UID. |
| opendesk-synapse-groupsync.configuration.ldap.base | string | `"dc=example,dc=localhost"` | LDAP base. |
| opendesk-synapse-groupsync.configuration.ldap.bind_dn | string | `"cn=readonly,dc=example,dc=localhost"` | LDAP DN. |
| opendesk-synapse-groupsync.configuration.ldap.bind_password | string | `""` | LDAP password. |
| opendesk-synapse-groupsync.configuration.ldap.check_interval_seconds | int | `60` | In which intervals to check LDAP. |
| opendesk-synapse-groupsync.configuration.ldap.type | string | `"mapped-ldap"` | Type is mapped-ldap |
| opendesk-synapse-groupsync.configuration.ldap.uri | string | `"ldaps://ldap.example.localhost:636"` | LDAP URI. |
| opendesk-synapse-groupsync.configuration.provisionerDefaultRooms | string | `nil` | Define default rooms. |
| opendesk-synapse-groupsync.configuration.provisionerInviteToPublicRooms | bool | `true` | Whether if provisioner should invite to public rooms. |
| opendesk-synapse-groupsync.configuration.registrationSecret | string | `"opendesk-synapse"` | Secret used by synapse for registered components |
| opendesk-synapse-groupsync.configuration.registrationSecretKey | string | `"app-service-gps.yaml"` | Key where Group Sync registration is stored |
| opendesk-synapse-groupsync.configuration.registrationSharedSecret | string | `""` | Registration Shared Secret value. Ref.: https://matrix-org.github.io/synapse/latest/usage/configuration/config_documentation.html |
| opendesk-synapse-groupsync.configuration.runOnce | bool | `false` | Set to true to only run once (e.g. for debugging) |
| opendesk-synapse-groupsync.configuration.spaces | string | `nil` | Space mapping Ref.: https://ems-docs.element.io/books/element-on-premise-documentation-lts-2310/page/setting-up-group-sync-with-the-installer |
| opendesk-synapse-groupsync.configuration.synapseWebService | string | `"opendesk-synapse-web"` | Service name of synapse web component |
| opendesk-synapse-groupsync.configuration.username | string | `"groupsyncbot"` | matrix username of groupsyncbot |
| opendesk-synapse-groupsync.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-synapse-groupsync.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Additional capabilities. |
| opendesk-synapse-groupsync.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-groupsync.containerSecurityContext.privileged | bool | `false` | Run container in privileged mode. |
| opendesk-synapse-groupsync.containerSecurityContext.readOnlyRootFilesystem | bool | `true` | Mounts the container's root filesystem as read-only. |
| opendesk-synapse-groupsync.containerSecurityContext.runAsNonRoot | bool | `true` | Run container as user. |
| opendesk-synapse-groupsync.containerSecurityContext.runAsUser | int | `10010` | Process user id. |
| opendesk-synapse-groupsync.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-synapse-groupsync.extraEnvVars | list | `[]` | Array with extra environment variables to add to containers.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-synapse-groupsync.extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts. |
| opendesk-synapse-groupsync.extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| opendesk-synapse-groupsync.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-synapse-groupsync.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse-groupsync.image.registry | string | `"registry.opencode.de"` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse-groupsync.image.repository | string | `"zendis/opendesk-enterprise/components/supplier/element/images-mirror/groupsync"` | Container repository string. |
| opendesk-synapse-groupsync.image.tag | string | `"v0.14.0@sha256:a8cee92b9035d8cc80cc13194e4e0118c7dfbfcbc4c0ee5ac173582d0cd55846"` | Define image tag. |
| opendesk-synapse-groupsync.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-synapse-groupsync.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup |
| opendesk-synapse-groupsync.livenessProbe.enabled | bool | `true` | Enables kubernetes LivenessProbe. |
| opendesk-synapse-groupsync.livenessProbe.failureThreshold | int | `8` | Number of failed executions until container is terminated. |
| opendesk-synapse-groupsync.livenessProbe.initialDelaySeconds | int | `1` | Delay after container start until LivenessProbe is executed. |
| opendesk-synapse-groupsync.livenessProbe.periodSeconds | int | `6` | Time between probe executions. |
| opendesk-synapse-groupsync.livenessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-groupsync.livenessProbe.timeoutSeconds | int | `2` | Timeout for command return. |
| opendesk-synapse-groupsync.nameOverride | string | `""` | String to partially override release name. |
| opendesk-synapse-groupsync.nodeSelector | object | `{}` | Node labels for pod assignment Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-synapse-groupsync.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-synapse-groupsync.podLabels | object | `{}` | Pod Labels. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| opendesk-synapse-groupsync.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-groupsync.podSecurityContext.fsGroup | int | `10010` | If specified, all processes of the container are also part of the supplementary group |
| opendesk-synapse-groupsync.readinessProbe.enabled | bool | `true` | Enables kubernetes ReadinessProbe. |
| opendesk-synapse-groupsync.readinessProbe.failureThreshold | int | `8` | Number of failed executions until container is terminated. |
| opendesk-synapse-groupsync.readinessProbe.initialDelaySeconds | int | `1` | Delay after container start until ReadinessProbe is executed. |
| opendesk-synapse-groupsync.readinessProbe.periodSeconds | int | `2` | Time between probe executions. |
| opendesk-synapse-groupsync.readinessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-groupsync.readinessProbe.timeoutSeconds | int | `2` | Timeout for command return. |
| opendesk-synapse-groupsync.replicaCount | int | `1` | Set the amount of replicas of statefulset. |
| opendesk-synapse-groupsync.resources.limits.cpu | int | `1` | The max amount of CPUs to consume. |
| opendesk-synapse-groupsync.resources.limits.memory | string | `"1000Mi"` | The max amount of RAM to consume. |
| opendesk-synapse-groupsync.resources.requests.cpu | string | `"100m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-synapse-groupsync.resources.requests.memory | string | `"150Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-synapse-groupsync.service.annotations | object | `{}` | Additional custom annotations |
| opendesk-synapse-groupsync.service.clusterIP | string | `"None"` | Set the clusterIP to None to create a Headless Service. |
| opendesk-synapse-groupsync.service.enabled | bool | `true` | Enable kubernetes service creation. |
| opendesk-synapse-groupsync.service.ports.appservice.containerPort | int | `10010` | Internal port. |
| opendesk-synapse-groupsync.service.ports.appservice.port | int | `10010` | Accessible port. |
| opendesk-synapse-groupsync.service.ports.appservice.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse-groupsync.service.ports.metrics.containerPort | int | `3131` | Internal port. |
| opendesk-synapse-groupsync.service.ports.metrics.port | int | `3131` | Accessible port. |
| opendesk-synapse-groupsync.service.ports.metrics.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse-groupsync.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-synapse-groupsync.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-synapse-groupsync.serviceAccount.automountServiceAccountToken | bool | `false` | Allows auto mount of ServiceAccountToken on the serviceAccount created. Can be set to false if pods using this serviceAccount do not need to use K8s API. |
| opendesk-synapse-groupsync.serviceAccount.create | bool | `true` | Enable creation of ServiceAccount for pod. |
| opendesk-synapse-groupsync.serviceAccount.labels | object | `{}` | Additional custom labels for the ServiceAccount. |
| opendesk-synapse-groupsync.startupProbe.enabled | bool | `true` | Enables kubernetes StartupProbe. |
| opendesk-synapse-groupsync.startupProbe.failureThreshold | int | `10` | Number of failed executions until container is terminated. |
| opendesk-synapse-groupsync.startupProbe.initialDelaySeconds | int | `5` | Delay after container start until StartupProbe is executed. |
| opendesk-synapse-groupsync.startupProbe.periodSeconds | int | `2` | Time between probe executions. |
| opendesk-synapse-groupsync.startupProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-groupsync.startupProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse-groupsync.terminationGracePeriodSeconds | int | `30` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-synapse-groupsync.tolerations | list | `[]` | Tolerations for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-synapse-groupsync.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-synapse-groupsync.updateStrategy.type | string | `"RollingUpdate"` | Set to Recreate if you use persistent volume that cannot be mounted by more than one pods to make sure the pods is destroyed first. |
| opendesk-synapse-web.affinity | object | `{}` | Affinity for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and  nodeAffinityPreset will be ignored when it's set |
| opendesk-synapse-web.clusterDomain | string | `"cluster.local"` | Kubernetes internal base domain name. |
| opendesk-synapse-web.commonAnnotations | object | `{}` | Additional custom annotations to add to all deployed objects. |
| opendesk-synapse-web.commonLabels | object | `{}` | Additional custom labels to add to all deployed objects. |
| opendesk-synapse-web.configuration.synapse.uri | string | `"opendesk-synapse"` | Internal synapse kubernetes service address. |
| opendesk-synapse-web.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-synapse-web.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Additional capabilities. |
| opendesk-synapse-web.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-web.containerSecurityContext.privileged | bool | `false` | Run container in privileged mode. |
| opendesk-synapse-web.containerSecurityContext.readOnlyRootFilesystem | bool | `true` | Mounts the container's root filesystem as read-only. |
| opendesk-synapse-web.containerSecurityContext.runAsGroup | int | `101` | Process group id. |
| opendesk-synapse-web.containerSecurityContext.runAsNonRoot | bool | `true` | Run container as user. |
| opendesk-synapse-web.containerSecurityContext.runAsUser | int | `101` | Process user id. |
| opendesk-synapse-web.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-synapse-web.extraEnvVars | list | `[]` | Array with extra environment variables to add to containers.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-synapse-web.extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts. |
| opendesk-synapse-web.extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| opendesk-synapse-web.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-synapse-web.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-synapse-web.image.registry | string | `""` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-synapse-web.image.repository | string | `"library/haproxy"` | Container repository string. |
| opendesk-synapse-web.image.tag | string | `"2.4"` | Define image tag. |
| opendesk-synapse-web.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-synapse-web.ingress.annotations | object | `{}` | Define custom ingress annotations.  annotations:   nginx.ingress.kubernetes.io/rewrite-target: /  |
| opendesk-synapse-web.ingress.enabled | bool | `true` | Enable create of Ingress. |
| opendesk-synapse-web.ingress.host | string | `""` | Define the Fully Qualified Domain Name (FQDN) where UCS Portal should be reachable. This setting has higher precedence than global.registry. |
| opendesk-synapse-web.ingress.ingressClassName | string | `"nginx"` | The Ingress controller class name. |
| opendesk-synapse-web.ingress.pathType | string | `"Prefix"` | Each path in an Ingress is required to have a corresponding path type. Paths that do not include an explicit pathType will fail validation. There are three supported path types:  "ImplementationSpecific" => With this path type, matching is up to the IngressClass. Implementations can treat this                             as a separate pathType or treat it identically to Prefix or Exact path types. "Exact" => Matches the URL path exactly and with case sensitivity. "Prefix" => Matches based on a URL path prefix split by /.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#path-types  |
| opendesk-synapse-web.ingress.tls | object | `{"enabled":true,"secretName":""}` | Secure an Ingress by specifying a Secret that contains a TLS private key and certificate.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#tls  |
| opendesk-synapse-web.ingress.tls.enabled | bool | `true` | Enable TLS/SSL/HTTPS for Ingress.  |
| opendesk-synapse-web.ingress.tls.secretName | string | `""` | The name of the kubernetes secret which contains a TLS private key and certificate. Hint: This secret is not created by this chart and must be provided. |
| opendesk-synapse-web.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup |
| opendesk-synapse-web.livenessProbe.enabled | bool | `true` | Enables kubernetes LivenessProbe. |
| opendesk-synapse-web.livenessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-web.livenessProbe.initialDelaySeconds | int | `1` | Delay after container start until LivenessProbe is executed. |
| opendesk-synapse-web.livenessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-synapse-web.livenessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-web.livenessProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse-web.nameOverride | string | `""` | String to partially override release name. |
| opendesk-synapse-web.nodeSelector | object | `{}` | Node labels for pod assignment Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-synapse-web.persistence.temporaryDirectory.size | string | `"50Mi"` | Size limit of emptyDir volume. |
| opendesk-synapse-web.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-synapse-web.podLabels | object | `{}` | Pod Labels. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| opendesk-synapse-web.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-synapse-web.podSecurityContext.fsGroup | int | `101` | If specified, all processes of the container are also part of the supplementary group |
| opendesk-synapse-web.readinessProbe.enabled | bool | `true` | Enables kubernetes ReadinessProbe. |
| opendesk-synapse-web.readinessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-web.readinessProbe.initialDelaySeconds | int | `1` | Delay after container start until ReadinessProbe is executed. |
| opendesk-synapse-web.readinessProbe.periodSeconds | int | `3` | Time between probe executions. |
| opendesk-synapse-web.readinessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-web.readinessProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse-web.replicaCount | int | `2` | Set the amount of replicas of deployment. |
| opendesk-synapse-web.resources.limits.cpu | int | `1` | The max amount of CPUs to consume. |
| opendesk-synapse-web.resources.limits.memory | string | `"200Mi"` | The max amount of RAM to consume. |
| opendesk-synapse-web.resources.requests.cpu | string | `"100m"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-synapse-web.resources.requests.memory | string | `"50Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-synapse-web.service.annotations | object | `{}` | Additional custom annotations |
| opendesk-synapse-web.service.enabled | bool | `true` | Enable kubernetes service creation. |
| opendesk-synapse-web.service.ports.web.containerPort | int | `8008` | Internal port. |
| opendesk-synapse-web.service.ports.web.port | int | `8008` | Accessible port. |
| opendesk-synapse-web.service.ports.web.protocol | string | `"TCP"` | Service protocol. |
| opendesk-synapse-web.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-synapse-web.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-synapse-web.serviceAccount.automountServiceAccountToken | bool | `false` | Allows auto mount of ServiceAccountToken on the serviceAccount created. Can be set to false if pods using this serviceAccount do not need to use K8s API. |
| opendesk-synapse-web.serviceAccount.create | bool | `true` | Enable creation of ServiceAccount for pod. |
| opendesk-synapse-web.serviceAccount.labels | object | `{}` | Additional custom labels for the ServiceAccount. |
| opendesk-synapse-web.startupProbe.enabled | bool | `true` | Enables kubernetes StartupProbe. |
| opendesk-synapse-web.startupProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-synapse-web.startupProbe.initialDelaySeconds | int | `2` | Delay after container start until StartupProbe is executed. |
| opendesk-synapse-web.startupProbe.periodSeconds | int | `3` | Time between probe executions. |
| opendesk-synapse-web.startupProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-synapse-web.startupProbe.timeoutSeconds | int | `1` | Timeout for command return. |
| opendesk-synapse-web.terminationGracePeriodSeconds | int | `30` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-synapse-web.tolerations | list | `[]` | Tolerations for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-synapse-web.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-synapse-web.updateStrategy.rollingUpdate.maxSurge | int | `2` | Specifies the maximum number of Pods that can be created over the desired number of Pods. |
| opendesk-synapse-web.updateStrategy.rollingUpdate.maxUnavailable | int | `1` | Specifies the maximum number of Pods that can be unavailable during the update process |
| opendesk-synapse-web.updateStrategy.type | string | `"RollingUpdate"` | Set to Recreate if you use persistent volume that cannot be mounted by more than one pods to make sure the pods is destroyed first. |
| opendesk-well-known.affinity | object | `{}` | Affinity for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#affinity-and-anti-affinity Note: podAffinityPreset, podAntiAffinityPreset, and  nodeAffinityPreset will be ignored when it's set |
| opendesk-well-known.commonAnnotations | object | `{}` | Additional custom annotations to add to all deployed objects. |
| opendesk-well-known.commonLabels | object | `{}` | Additional custom labels to add to all deployed objects. |
| opendesk-well-known.configuration.e2ee.forceDisable | bool | `false` | Disable all encryption settings in Element so users can't configure encrypted rooms. Ensure that is aligned with `configuration.endToEndEncryption` of the `opendesk-element` deployment. |
| opendesk-well-known.configuration.homeserver.baseUrl | string | `""` | URL of matrix deployment. |
| opendesk-well-known.configuration.homeserver.serverName | string | `""` | Name of matrix server. |
| opendesk-well-known.containerSecurityContext.allowPrivilegeEscalation | bool | `false` | Enable container privileged escalation. |
| opendesk-well-known.containerSecurityContext.capabilities | object | `{"drop":["ALL"]}` | Additional capabilities. |
| opendesk-well-known.containerSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-well-known.containerSecurityContext.privileged | bool | `false` | Run container in privileged mode. |
| opendesk-well-known.containerSecurityContext.readOnlyRootFilesystem | bool | `true` | Mounts the container's root filesystem as read-only. |
| opendesk-well-known.containerSecurityContext.runAsGroup | int | `101` | Process group id. |
| opendesk-well-known.containerSecurityContext.runAsNonRoot | bool | `true` | Run container as user. |
| opendesk-well-known.containerSecurityContext.runAsUser | int | `101` | Process user id. |
| opendesk-well-known.containerSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` | Disallow custom Seccomp profile by setting it to RuntimeDefault. |
| opendesk-well-known.extraEnvVars | list | `[]` | Array with extra environment variables to add to containers.  extraEnvVars:   - name: FOO     value: "bar"  |
| opendesk-well-known.extraVolumeMounts | list | `[]` | Optionally specify extra list of additional volumeMounts. |
| opendesk-well-known.extraVolumes | list | `[]` | Optionally specify extra list of additional volumes |
| opendesk-well-known.fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| opendesk-well-known.image.imagePullPolicy | string | `"IfNotPresent"` | Define an ImagePullPolicy.  Ref.: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy  "IfNotPresent" => The image is pulled only if it is not already present locally. "Always" => Every time the kubelet launches a container, the kubelet queries the container image registry to             resolve the name to an image digest. If the kubelet has a container image with that exact digest cached             locally, the kubelet uses its cached image; otherwise, the kubelet pulls the image with the resolved             digest, and uses that image to launch the container. "Never" => The kubelet does not try fetching the image. If the image is somehow already present locally, the            kubelet attempts to start the container; otherwise, startup fails  |
| opendesk-well-known.image.registry | string | `""` | Container registry address. This setting has higher precedence than global.registry. |
| opendesk-well-known.image.repository | string | `"library/nginx"` | Container repository string. |
| opendesk-well-known.image.tag | string | `"1.23"` | Define image tag. |
| opendesk-well-known.imagePullSecrets | list | `[]` | Credentials to fetch images from private registry Ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/  imagePullSecrets:   - "docker-registry"  |
| opendesk-well-known.ingress.annotations | object | `{}` | Define custom ingress annotations.  annotations:   nginx.ingress.kubernetes.io/rewrite-target: /  |
| opendesk-well-known.ingress.enabled | bool | `true` | Enable create of Ingress. |
| opendesk-well-known.ingress.host | string | `""` | Define the Fully Qualified Domain Name (FQDN) where UCS Portal should be reachable. This setting has higher precedence than global.registry. |
| opendesk-well-known.ingress.ingressClassName | string | `"nginx"` | The Ingress controller class name. |
| opendesk-well-known.ingress.path | string | `"/.well-known/matrix"` | Define the Ingress path. |
| opendesk-well-known.ingress.pathType | string | `"ImplementationSpecific"` | Each path in an Ingress is required to have a corresponding path type. Paths that do not include an explicit pathType will fail validation. There are three supported path types:  "ImplementationSpecific" => With this path type, matching is up to the IngressClass. Implementations can treat this                             as a separate pathType or treat it identically to Prefix or Exact path types. "Exact" => Matches the URL path exactly and with case sensitivity. "Prefix" => Matches based on a URL path prefix split by /.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#path-types  |
| opendesk-well-known.ingress.tls | object | `{"enabled":true,"secretName":""}` | Secure an Ingress by specifying a Secret that contains a TLS private key and certificate.  Ref.: https://kubernetes.io/docs/concepts/services-networking/ingress/#tls  |
| opendesk-well-known.ingress.tls.enabled | bool | `true` | Enable TLS/SSL/HTTPS for Ingress.  |
| opendesk-well-known.ingress.tls.secretName | string | `""` | The name of the kubernetes secret which contains a TLS private key and certificate. Hint: This secret is not created by this chart and must be provided. |
| opendesk-well-known.lifecycleHooks | object | `{}` | Lifecycle to automate configuration before or after startup |
| opendesk-well-known.livenessProbe.enabled | bool | `true` | Enables kubernetes LivenessProbe. |
| opendesk-well-known.livenessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-well-known.livenessProbe.initialDelaySeconds | int | `10` | Delay after container start until LivenessProbe is executed. |
| opendesk-well-known.livenessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-well-known.livenessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-well-known.livenessProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-well-known.nameOverride | string | `""` | String to partially override release name. |
| opendesk-well-known.nodeSelector | object | `{}` | Node labels for pod assignment Ref: https://kubernetes.io/docs/user-guide/node-selection/ |
| opendesk-well-known.persistence.temporaryDirectory.size | string | `"50Mi"` | Size limit of emptyDir volume. |
| opendesk-well-known.podAnnotations | object | `{}` | Pod Annotations. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| opendesk-well-known.podLabels | object | `{}` | Pod Labels. Ref: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| opendesk-well-known.podSecurityContext.enabled | bool | `true` | Enable security context. |
| opendesk-well-known.podSecurityContext.fsGroup | int | `101` | If specified, all processes of the container are also part of the supplementary group |
| opendesk-well-known.readinessProbe.enabled | bool | `true` | Enables kubernetes ReadinessProbe. |
| opendesk-well-known.readinessProbe.failureThreshold | int | `3` | Number of failed executions until container is terminated. |
| opendesk-well-known.readinessProbe.initialDelaySeconds | int | `20` | Delay after container start until ReadinessProbe is executed. |
| opendesk-well-known.readinessProbe.periodSeconds | int | `10` | Time between probe executions. |
| opendesk-well-known.readinessProbe.successThreshold | int | `1` | Number of successful executions after failed ones until container is marked healthy. |
| opendesk-well-known.readinessProbe.timeoutSeconds | int | `5` | Timeout for command return. |
| opendesk-well-known.replicaCount | int | `2` | Set the amount of replicas of deployment. |
| opendesk-well-known.resources.limits.cpu | int | `1` | The max amount of CPUs to consume. |
| opendesk-well-known.resources.limits.memory | string | `"200Mi"` | The max amount of RAM to consume. |
| opendesk-well-known.resources.requests.cpu | string | `"100Mi"` | The amount of CPUs which has to be available on the scheduled node. |
| opendesk-well-known.resources.requests.memory | string | `"100Mi"` | The amount of RAM which has to be available on the scheduled node. |
| opendesk-well-known.service.annotations | object | `{}` | Additional custom annotations |
| opendesk-well-known.service.enabled | bool | `true` | Enable kubernetes service creation. |
| opendesk-well-known.service.ports.well-known.containerPort | int | `8080` | Internal port. |
| opendesk-well-known.service.ports.well-known.port | int | `8080` | Accessible port. |
| opendesk-well-known.service.ports.well-known.protocol | string | `"TCP"` | Service protocol. |
| opendesk-well-known.service.type | string | `"ClusterIP"` | Choose the kind of Service, one of "ClusterIP", "NodePort" or "LoadBalancer". |
| opendesk-well-known.serviceAccount.annotations | object | `{}` | Additional custom annotations for the ServiceAccount. |
| opendesk-well-known.serviceAccount.automountServiceAccountToken | bool | `false` | Allows auto mount of ServiceAccountToken on the serviceAccount created. Can be set to false if pods using this serviceAccount do not need to use K8s API. |
| opendesk-well-known.serviceAccount.create | bool | `true` | Enable creation of ServiceAccount for pod. |
| opendesk-well-known.serviceAccount.labels | object | `{}` | Additional custom labels for the ServiceAccount. |
| opendesk-well-known.terminationGracePeriodSeconds | int | `30` | In seconds, time the given to the pod needs to terminate gracefully. Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod/#termination-of-pods |
| opendesk-well-known.tolerations | list | `[]` | Tolerations for pod assignment Ref: https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/ |
| opendesk-well-known.topologySpreadConstraints | list | `[]` | Topology spread constraints rely on node labels to identify the topology domain(s) that each Node is in Ref: https://kubernetes.io/docs/concepts/workloads/pods/pod-topology-spread-constraints/  topologySpreadConstraints:   - maxSkew: 1     topologyKey: failure-domain.beta.kubernetes.io/zone     whenUnsatisfiable: DoNotSchedule |
| opendesk-well-known.updateStrategy.rollingUpdate.maxSurge | int | `2` | Specifies the maximum number of Pods that can be created over the desired number of Pods. |
| opendesk-well-known.updateStrategy.rollingUpdate.maxUnavailable | int | `1` | Specifies the maximum number of Pods that can be unavailable during the update process |
| opendesk-well-known.updateStrategy.type | string | `"RollingUpdate"` | Set to Recreate if you use persistent volume that cannot be mounted by more than one pods to make sure the pods is destroyed first. |

## Uninstalling the Chart

To install the release with name `my-release`:

```bash
helm uninstall my-release
```

## Signing

Helm charts are signed with helm native signing method.

You can verify the chart against [the public GPG key](../../files/gpg-pubkeys/opendesk.gpg).

## License

This project uses the following license: Apache-2.0

## Copyright

Copyright (C) 2024 Zentrum für Digitale Souveränität der Öffentlichen Verwaltung (ZenDiS) GmbH
