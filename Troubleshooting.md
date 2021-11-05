# Viewing container logs

This is the best place to start if the API is not functioning correctly. Following these instructions will allow you to view the console output of the R session of the current container (**pod** on OpenShift)

1. Log into OpenShift
2. Select the circular icon representing the API from the Topology tab. There will be a few icons on the main screen representing different containers. The right sidebar will expand. Make sure that the tab on the right sidebar is **Resources**.
3. Click **view logs** for the current pod

# Restarting the API container

Follow these steps if the API is not working and you want to restart it to see if the error occurs again. These instructions assume that you have already followed the instructions for `Viewing logs`.

1. After viewing the logs, click the **Details** tab within the right sidebar.
2. You will see a blue circle that says "1 pod" in the center. Click the **down arrow** directly to the right of the blue circle. This will remove the existing pod.
3. Once it says "0 pods", click the **up arrow once**. This will tell OpenShift to create a new pod, thus "rebooting" or "restarting" the API container using the latest build. 

If you need to edit the API code and re-deploy, see the [Deployment wiki page](https://github.com/SunnyD-Flood-Sensor-Network/SunnyD_photoAPI/wiki/Deployment).

# Viewing Google Drive Logs

Sometimes errors can occur with the Drive API (but hopefully not frequently!). We can view the logs by going to [Google Cloud Console](https://console.cloud.google.com/home), signing in with the project account, and clicking the `APIs` card on the main dashboard page. You can view info for each Google API by scrolling down and clicking on the API name.