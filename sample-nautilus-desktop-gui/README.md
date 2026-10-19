# Nautilus GUI desktop template

This template deploys a GPU desktop with Selkies, persistent storage, and an
HTTPS endpoint. Configure `kubectl` with access to your Nautilus namespace
before starting.

## Start your desktop

1. Copy this folder and replace every `cruzid` in the YAML files and setup
   scripts with your own identifier. Choose a unique hostname in
   `desktop-ingress.yml`.
2. Check your namespace with `kubectl config view --minify`. All commands use
   the current context and namespace.
3. If your namespace does not already have a `my-pass` secret, create it with
   your chosen desktop password:

   ```sh
   kubectl create secret generic my-pass --from-literal=my-pass='YOUR_DESKTOP_PASSWORD'
   ```

   The deployment reads the `my-pass` key from this secret. In a shared
   namespace, coordinate with its owner before changing an existing secret.
   A `turn-secret` key is not needed by this template.

4. Start or update the deployment:

   ```sh
   sh setup.sh 0
   ```

   On Windows, use `./setup.ps1 0` in PowerShell. Both scripts update existing
   resources and wait up to five minutes for the web port to become ready.
   The first image download and GPU scheduling may take longer; a timeout
   does not delete the deployment.

5. Open `https://cruzid.nrp-nautilus.io/` using your chosen hostname. Log in as
   `ubuntu` with the password from `my-pass`. Click **START** if the browser
   requires a click to play the stream.

## What makes this configuration work

- The desktop image is pinned to the exact digest verified with this
  configuration. It uses `x264enc` for CPU video encoding; `h264enc` is not
  supported by this image. The GPU remains available to desktop applications.
- The `turn-config` sidecar converts the NRP TURN API's
  `username/password/uris` response into the `iceServers` format this Selkies
  version expects. It also accepts responses already in `iceServers` format.
  It fetches fresh credentials for every request, passes through the TURN
  transport headers, and listens only on the pod's loopback interface.
- TURN uses TCP to support networks that restrict UDP.
- A readiness probe checks the desktop web port. Readiness alone does not
  verify that a browser can receive video.
- Updates use `Recreate` because the ReadWriteOnce disks cannot be attached
  to pods on two nodes simultaneously. Updating interrupts an active session.

The deployment requests one NVIDIA GPU, four CPU cores, and 8 GiB of memory.
The persistent volume claims request 500 GiB for saved files and 16 GiB for
cache using `rook-ceph-block`. Adjust these before first deployment as needed;
existing volume claims cannot be shrunk or freely switched to another storage
class.

## Save work and stop

Save files under `/home/ubuntu/persistent`. Files outside the persistent mount
can disappear when the pod is recreated.

```sh
sh setup.sh 1
```

This stops the desktop and removes its Service and Ingress while keeping both
volume claims. Restart with `sh setup.sh 0`. PowerShell supports the same modes.

**`sh setup.sh 2` deletes both persistent volume claims, including saved files.
Use it only when intentionally discarding the desktop's storage.**

## Troubleshooting

Replace `cruzid` in these commands with your identifier:

```sh
kubectl get pods -l app=cruzid-desktop -o wide
kubectl describe pods -l app=cruzid-desktop
kubectl logs deployment/cruzid-desktop -c cruzid-desktop --tail=100
kubectl logs deployment/cruzid-desktop -c turn-config --tail=100
kubectl exec deployment/cruzid-desktop -c cruzid-desktop -- tail -100 /tmp/selkies-gstreamer-entrypoint.log
```

- **Pending or ContainerCreating:** check scheduling, image download, and disk
  attachment events in `describe`. Also check `kubectl get pvc`.
- **HTTP 503:** the desktop web server may not be ready. Inspect startup logs
  and the readiness probe result.
- **Waiting for stream after signalling connects:** check the streaming log
  for TURN/ICE failures and the adapter log for HTTP errors. The streaming log
  should report `using TURN REST API RTC configuration`; falling back to
  another method indicates a relay configuration problem.
- **Clipboard NotAllowedError:** browser clipboard permissions are separate
  from the video connection and do not explain a stalled stream.

Retry configuration changes with `sh setup.sh 0`. Do not delete storage as a
routine troubleshooting step. When sharing logs, redact TURN credentials,
passwords, and other private connection details.

## CARLA

Run `carla_setup.sh` inside the desktop container to install the project's
CARLA dependencies. Specify `-c cruzid-desktop` for `kubectl exec`, since the
pod also contains the TURN adapter.
