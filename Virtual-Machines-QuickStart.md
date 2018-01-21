# Launching instance on CyVerse Atmosphere or XSEDE Jetstream

[Cyverse Atmosphere](http://www.cyverse.org/atmosphere) and [XSEDE Jetstream](https://www.jetstream-cloud.org/)

# Install Docker

Once the instance is `active` you can install additional software.

Follow the `ezd` installation instructions and [install Docker](https://cyverse-ez-quickstart.readthedocs-hosted.com/en/latest/#ez-install-docker)  using the provided Ansible playbook.

Open the emulated `Web Shell` from the UI or a terminal and `ssh` into the instance.

Type:

```
ezd
```

To run Docker without `sudo` privileges ([full instructions](https://cyverse-ez-quickstart.readthedocs-hosted.com/en/latest/docker.html))

```
sudo usermod -aG docker $USER
```

exit the terminal and reconnect.

check installation

```
docker run hello-world
```

## Accessing the clipboard

When using the Atmosphere 'Web Shell' emulated terminal on either Atmosphere or Jetstream, there is a sort of secret key command to open the clipboard:

`⌘ command` + `control` + `shift` on a Mac

`alt` + `control` + `shift` on a PC

## Install Jupyter Notebooks and Lab (with Anaconda3)

```
ezj
```

After the installation completes, a Jupyter Notebook will be running on port `8888` you can exit the notebook by depressing `control` + `c` twice.

change user permissions to install new programs in the Anaconda directory

```
sudo chown $USER:root /home/anaconda3/ -R
```

Install [Jupyter Lab](https://github.com/jupyterlab/jupyterlab)

```
conda install -c conda-forge jupyterlab
```

Start Jupyter Lab

```
jupyter lab
```

