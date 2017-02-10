This page describes the deployment of Stream4Flow using Ansible on your own cluster.

1.  Collect public ssh host keys for machines in your cluster.
    
   Use tool ssh-keyscan 
  `ssh-keyscan <list of cluster machines> >> .ssh/known_hosts`

2. Go to ansible folder and create inventory file