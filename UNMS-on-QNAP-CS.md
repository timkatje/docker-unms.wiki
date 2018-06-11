## How to setup UNMS & Docker on a QNAP NAS

This guide will show you how to run the [oznu/unms](https://hub.docker.com/r/oznu/unms/) docker image on a QNAP NAS running Container Station 1.8.

## Requirements 

* A [Docker compatible QNAP NAS](https://www.qnap.com/solution/container_station/en/)
* Container Station 1.8+

## Installing Docker on a QNAP NAS

Container Station comes installed, by default, in QTS (QNAP's OS).  However, if it has been removed or is for some reason missing, it can also be installed from the QNAP App Center.
Detailed instructions on installing and configuring Container Station can be found [HERE] (https://www.qnap.com/en-in/how-to/tutorial/article/how-to-use-container-station)

## 1. Install Docker Image

Open the Container Station app on your QNAP NAS, go to the `Create` section and then search for and Install the [oznu/unms](https://hub.docker.com/r/oznu/unms/) image.

![Install oznu/unms docker image](/images/10-unms-qnap-install-image.png)

Make sure you select the `latest` tag:

![Select latest tag](/images/20-unms-synology-select-tag.png)

Accept the warning about 3rd-party Docker images:
![Accept warning message] (/images/25-unms-qnap-warning-image.png)

## 2. Create Container

Launch a new container using the [oznu/unms](https://hub.docker.com/r/oznu/unms/) image.

![Create container](https://github.com/oznu/docker-unms/wiki/images/30-unms-synology-launch.png)

Name your container appropriately and then click ```Advanced Settings```:

![General settings](https://github.com/oznu/docker-unms/wiki/images/40-unms-synology-general-settings.png)

Check the box to ```Enable auto-restart```. This is recommended if you want your container to automatically restart after your Synology DSM reboots or if UNMS crashes.

Click the ```Volume``` tab and then ```Add Folder```.

![Volumes](https://github.com/oznu/docker-unms/wiki/images/45-unms-synology-volume-mapping.png)

Create a new empty folder to store your UNMS configuration in. This will allow you to update, delete and recreate the UNMS container without losing any configuration. The **Mount Path** must be `/config`.

Click the `Port Settings` tab. 

![Port Mapping](https://github.com/oznu/docker-unms/wiki/images/50-unms-synology-port-mapping.png)

Remove the entry for port 80, this is not required to run UNMS and will conflict with DSM. Change the **Local Port** for the 443 **Container Port** mapping to something not in use, for example, port 8443.

Click the ```Environment``` tab.

![Environment Variables](https://github.com/oznu/docker-unms/wiki/images/60-unms-synology-env-vars.png)

Change the `PUBLIC_HTTPS_PORT` and `PUBLIC_WS_PORT` variables to match the **Local Port** you chose in the previous step, for example, port 8443.

Click the `Apply` button then finish creating the container.

![Summary](https://github.com/oznu/docker-unms/wiki/images/70-unms-synology-summary.png)

## 3. Using UNMS

In your browser go to `https://<hostname or ip of dsm>:<public https port>`, for example, `https://dsm.local:8443`:

> Don't use a `.local` domain for the hostname like is shown in the screenshot. It's unlikely your Ubiquiti devices will be able to resolve these types of domains. Use the IP address of your NAS instead.

![UNMS Setup](https://github.com/oznu/docker-unms/wiki/images/80-unms-synology-setup.png)

Uncheck the box to use Let's Encrypt, this won't work unless you're port forwarding 80/443 from the internet to your NAS.

Once logged into UNMS check that the UNMS key contains the port you chose to access UNMS on:

![UNMS Key](https://github.com/oznu/docker-unms/wiki/images/90-unms-synology-unms-key-port.png)

## Updating UNMS

To update to the latest version of UNMS and the oznu/unms container:

1. [Download the latest version of the oznu/unms container](#1-download-docker-image)
2. On the `Container` tab stop the existing unms container
3. Edit the existing container and change it's name to `unms-old`
4. Remove all port mappings, take note of what they were, you'll need them in step 7
5. Select `unms-old` then click `Settings` then `Duplicate settings`
6. Name the container `unms`
7. Re-apply all port mappings
8. Start the `unms` container
9. Delete the `unms-old` container
