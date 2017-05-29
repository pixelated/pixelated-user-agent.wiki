To install a LEAP Provider with Pixelated in the cloud (currently only AWS is supported) you need to go through these docs:

- [LEAP Single node email provider tutorial](https://leap.se/en/docs/platform/tutorials/single-node-email)
- [leap_cli AWS integration](https://leap.se/en/docs/platform/guide/virtual-machines)

For the impatient, here's a list of commands to start Pixelated on AWS:

```
leap new <domain>
cd <domain>
leap add-user <username> --self
leap cert ca
leap cert csr
vi cloud.json  # Here you should configure your AWS credentials following https://leap.se/en/docs/platform/guide/virtual-machines#configuration
leap vm key-register
leap vm add <node-name> services:webapp,couchdb,soledad,mx
mkdir -p files/puppet/modules/custom/manifests
git clone https://github.com/pixelated/puppet-pixelated.git files/puppet/modules/pixelated
echo '{}' > services/pixelated.json
echo 'class custom { include ::pixelated}' > files/puppet/modules/custom/manifests/init.pp
leap node init <node-name>
leap deploy

```

# Set up DNS

See [how to setup DNS for a LEAP provider](https://leap.se/en/docs/platform/tutorials/quick-start#setup-dns).
For testing purposes, you can just modify your `/etc/hosts` file with the output of the following command:

```
leap compile hosts
```

After the installation you can access the LEAP webapp at `https://<domain>` and Pixelated `https://<domain>:8080`


References:

* https://github.com/pixelated/pixelated-user-agent
* https://github.com/pixelated/puppet-pixelated#3-installing-pixelated-on-the-leap-provider-node
* https://leap.se/slides/platform-workshop