To install a LEAP Provider with Pixelated in the cloud (currently only AWS is supported) you need to go through these docs:

- [LEAP Single node email provider tutorial](https://leap.se/en/docs/platform/tutorials/single-node-email)
- [leap_cli AWS integration](https://leap.se/en/docs/platform/guide/virtual-machines)

For the impatient, here's a list of commands to start Pixelated on AWS.

# Precondition

You should have [leap command line](https://leap.se/en/docs/platform/tutorials/quick-start#prepare-your-workstation) installed

# Configure your provider

- leap new `<domain>`
- cd `<domain>`
- leap add-user `<username>` --self
- leap cert ca
- leap cert csr


# Add Pixelated to provider config

- mkdir -p files/puppet/modules/custom/manifests
- git clone https://github.com/pixelated/puppet-pixelated.git files/puppet/modules/pixelated
- echo '{}' > services/pixelated.json
- echo 'class custom { include ::pixelated}' > files/puppet/modules/custom/manifests/init.pp


# Configure AWS access

Add `cloud.json` with your AWS credentials to bootstrap an ec2 instance. See the [LEAP virtual machine guide](https://leap.se/en/docs/platform/guide/virtual-machines#configuration) for details

```
vi cloud.json  # Here you should configure your AWS credentials
```

```json
{
  "my_aws": {
    "api": "aws",
    "vendor": "aws",
    "auth": {
      "region": "us-west-2",
      "aws_access_key_id": "xxxx my key id xxxx",
      "aws_secret_access_key": "xxxx my access key xxxx"
    },
    "default_image": "ami-98e114f8",
    "default_options": {
      "InstanceType": "t2.small"
    }
  }
}
```

# Create virtual machine and deploy

- leap vm key-register
- leap vm add `<node-name>` services:webapp,couchdb,soledad,mx  (:coffee: :clock10:)
- leap node init `<node-name>`
- leap deploy (:coffee: :clock10:)
- leap test


# Set up DNS

See [how to setup DNS for a LEAP provider](https://leap.se/en/docs/platform/tutorials/quick-start#setup-dns).
For testing purposes, you can just modify your `/etc/hosts` file with the output of the following command:

```
leap compile hosts
```

After the installation you can access the LEAP webapp at `https://<domain>` and Pixelated `https://<domain>:8080`

Please be aware that until you setup proper DNS you will not be able to receive mail from external domains !

# References

* https://github.com/pixelated/pixelated-user-agent
* https://github.com/pixelated/puppet-pixelated#3-installing-pixelated-on-the-leap-provider-node
* https://leap.se/slides/platform-workshop