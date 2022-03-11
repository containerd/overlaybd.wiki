Welcome to the overlaybd wiki!

# Roadmap
- support using overlaybd standalone, users can use overlaybd in other scenes other than container image.
- writable layer support both sparse file and append-only. Sparse file writable layer can be used for container runtime and append-only writable layer can be used to build images.
- support using overlaybd writable layer as container layer by setting snapshot-label in ctr/containerd.