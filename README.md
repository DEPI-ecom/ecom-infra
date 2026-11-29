# ecom-infra

Terraform provisions the isolated `db-worker` in `subnet-isolated` and attaches an encrypted EBS data volume. The Ansible inventory generator includes that worker and volume ID; the first play mounts the volume at `/mnt/postgres-data`, then the standard cluster setup joins and labels the node `marketly.io/role=database`.

The isolated subnet has no internet route. `db_ami_id` must refer to a prepared AMI containing containerd, kubelet, kubeadm, kubectl, Kubernetes prerequisites, filesystem tools, and the `postgres:17.12-alpine` image. The Helm local PV in `ecom-deploy` uses that mounted EBS path and requires its capacity to match `db_volume_size`.

The `Provision Infrastructure and Kubernetes` workflow plans Terraform and, when `execute` is enabled, applies the plan, generates inventory, and runs Ansible in the same job. Add the matching EC2 private key as the `ANSIBLE_SSH_PRIVATE_KEY` secret in the `infra-dev` environment. Before Ansible runs, it temporarily allows the GitHub runner's IPv4 `/32` to SSH to the bastion, then revokes that rule afterward. The AWS role needs permission to describe security groups and authorize/revoke this ingress rule. If a runner is forcibly terminated before cleanup, remove its temporary ingress rule from the bastion security group. The separate Apply and Configure Kubernetes workflows remain available.

The workflow also needs the `BASTION_KNOWN_HOSTS` variable in `infra-dev`: the bastion's line from a `known_hosts` file whose fingerprint you have checked (`ssh-keygen -F <bastion-ip>`). Update it whenever the bastion is replaced.
