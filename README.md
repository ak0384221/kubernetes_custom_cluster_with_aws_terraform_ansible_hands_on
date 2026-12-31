# Todo app on Kubernetes (Terraform + Ansible)

Terraform makes 3 servers, Ansible builds the cluster, Kubernetes runs the app.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ansible_key          # skip if you have it

cd terraform
echo "my_ip = \"$(curl -s https://checkip.amazonaws.com)/32\"" > terraform.tfvars
terraform init
terraform apply

cd ../ansible
ansible all -m ping          # wait a minute if the servers are still booting
ansible-playbook site.yml
```

Check on the control plane (`ssh -i ~/.ssh/ansible_key ubuntu@<CP_IP>`):

```bash
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf get nodes
sudo kubectl --kubeconfig /etc/kubernetes/admin.conf get pods -n kube-todo -o wide
```

The servers cost money. When finished: `cd terraform && terraform destroy`.

This uses your account's default VPC. It is a lab: no database password.
