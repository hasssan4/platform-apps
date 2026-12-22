Phases

Phase 1: Ansible on the Ubuntu admin VM

Role admin-tools: install talosctl, kubectl, helm, terraform, sops, age, and the Vault CLI, pinned to versions and verified by checksum.
Idempotent: running the playbook twice changes nothing the second time.
Repo layout: ansible/inventory.ini, ansible/site.yml, ansible/roles/admin-tools/.

Phase 2: Terraform for the new cluster (Windows host)

Module hyperv-vms: two VMs from the Talos disk image, with fixed MAC addresses so the router reservations stay valid.
Module talos-cluster: machine secrets, machine configs, bootstrap, and kubeconfig output, using the Talos provider.
State is sensitive, so keep it out of Git and encrypt it with SOPS and age. Never commit secrets.yaml.

Phase 3: CI for the Terraform code

terraform fmt -check, terraform validate, tflint, and Checkov, on every PR.

Phase 4: Verify the new cluster

terraform plan must show no changes right after apply. That proves the code matches reality.
talosctl health and kubectl get nodes against the new endpoint.

Phase 5: Move the platform

Install Traefik, cert-manager, Argo CD, Vault, and Kafka on pipewright through GitOps from main.
Keep the lab cluster running as a test bed until the new one is proven.
