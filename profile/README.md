<img src="./assets/banner.svg" width="100%" alt="Bewox Playground: a tiny cloud I can break on purpose. A git push goes to Argo CD, which deploys it to a Raspberry Pi running k3s.">

**Kulo nuwun!** That's Javanese for knocking on someone's door. Come in, mind the cables.

I'm Bewox 🧔, an SRE with about ten years of infrastructure behind me. This is where I keep what I build at home, mostly a Kubernetes cluster on a single Raspberry Pi 4. At work the cluster is huge, shared and slightly scary to touch. This one I can break whenever I like, and I write about it on [my blog](https://bewox.icipicip.com).

## Start with a story

- ☁️ [**I put a tiny cloud in my house**](https://bewox.icipicip.com/i-put-a-tiny-cloud-in-my-house/): Kubernetes on one Raspberry Pi 4, the four mistakes in my first install, and whether I can get it back after I break it.
- 🛠️ [**k3s-on-pi**](https://github.com/bwx-playground/k3s-on-pi): the playbooks and scripts from that story, to install, back up, upgrade and restore your own.

More stories are being rewritten and will be back.

## What fits on one Raspberry Pi

More than I expected. It has 8 GB of RAM, an SD card and a noisy little fan, and it runs:

| Job | Tools |
| :-- | :-- |
| Deploy from Git | Argo CD, Helm, OpenTofu |
| Let traffic in | Gateway API, NGINX Gateway Fabric, MetalLB, Cloudflare Tunnel |
| Encrypt traffic between apps | Istio in ambient mode |
| Look after secrets and certificates | Vault, Sealed Secrets, cert-manager |
| Store images and charts | zot |

## Take something home

[**bwx-tools**](https://github.com/bwx-playground/bwx-tools) is a small collection of standalone shell tools, MIT licensed.

- [`aws-profile-switcher`](https://github.com/bwx-playground/bwx-tools/tree/main/aws-profile-switcher) changes the AWS profile in your current shell, with no AWS CLI needed.
- [`ssh-tunnel-resources`](https://github.com/bwx-playground/bwx-tools/tree/main/ssh-tunnel-resources) opens a background tunnel to a database, Redis or internal API behind a bastion host.

---

Want to hear what breaks next? Follow along by [RSS](https://bewox.icipicip.com/feed.xml).
