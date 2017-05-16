# Deprecated Pixelated debian repository

Our [Pixelated debian repository](http://packages.pixelated-project.org/debian/) has been discontinued.
Latest working packages can now be found at the [1.0_beta1 release](https://github.com/pixelated/pixelated-user-agent/releases/tag/1.0_beta1).

# Installing the useragent

 ```shell
cd /tmp
wget https://github.com/pixelated/pixelated-user-agent/releases/download/1.0_beta1/pixelated-user-agent_0.6.699.gbpc8f588_all.deb 
dpkg -i pixelated-user-agent_0.6.699.gbpc8f588_all.deb
apt-get install -f
```

# Installing pixelated-server, which runs the useragent in multi-user mode as a service

Please install the useragent as shown above, then:

```shell
wget https://github.com/pixelated/pixelated-user-agent/releases/download/1.0_beta1/pixelated-server_0.2.162.gbpba0081_all.deb
dpkg -i pixelated-server_0.2.162.gbpba0081_all.deb
apt-get install -f
```

# Unofficial builds

Can be found at https://0xacab.org/pixelated/pixelated-user-agent (click on the download syhmbol and choose "Download Artifacts").
This will download a file called `artifacts.zip` which can get extracted with:

```
unzip artifacts.zip
```

Then, you can install the useragent with:

```
dpkg -i pixelated-user-agent_..._all.deb
apt-get install -f
```


# Build debian packages locally

* Install [docker](https://www.docker.com/)
* Install [gitlab-runner](https://docs.gitlab.com/runner/#install-gitlab-runner) to run local debian package builds 

```shell
git clone https://github.com/pixelated/pixelated-user-agent.git
cd pixelated-user-agent
gitlab-runner exec docker --docker-volumes "/tmp/pixelated_buildpackage/pixelated-user-agent:/tmp/docker_volume:rw" package
```

Resulting package is located at `/tmp/pixelated_buildpackage/pixelated-user-agent/pixelated-user-agent/project-0/`.
