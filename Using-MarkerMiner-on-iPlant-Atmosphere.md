Using MarkerMiner on iPlant
---
** **

####SECTION 1: Spawn a MarkerMiner instance on the iPlant Atmosphere

The MarkerMiner pipeline and its required dependencies have been encapsulated into a single machine image and are made available via the iPlant Atmosphere infrastructure, allowing users to easily spin up an instance based on this image for their use. Once an instance is started up, it exposes a lightweight web application with a user interface allowing for easy submission of jobs and retrieval of results.

Please follow the step-by-step instructions outlined below to start a new machine instance. For advanced usage information, refer to the official [Atmosphere Manual](https://pods.iplantcollaborative.org/wiki/x/Iaxm)

 

**1.** Visit [https://atmo.iplantcollaborative.org](https://atmo.iplantcollaborative.org) (Figure 1.1.) and **Click** *Log in with your iPlant I*D.

![image alt text](https://bitbucket.org/srikarchamala/markerminer/raw/master/Media/image_0.png)

**Figure 1.1.** iPlant Atmosphere login screen

 

**2.** Fill out your iPlant login credentials and **Click** *Login* (Figure 1.2). If you donâ€™t have an account, please visit[ https://user.iplantcollaborative.org](https://user.iplantcollaborative.org) to register for one. First-time users of iPlant Atmosphere need to request access by following the steps outlined here:[ https://pods.iplantcollaborative.org/wiki/x/mIly](https://pods.iplantcollaborative.org/wiki/x/mIly).

![image alt text](https://bitbucket.org/srikarchamala/markerminer/raw/master/Media/image_1.png)

**Figure 1.2.** Login form requesting user to provide iPlant credentials


**3.** On successful login, you will be redirected to your iPlant Atmosphere control panel. On this page, **Click** *Launch New Instance*.

 
**4.** In the *Select an Image* panel (Figure 1.3), **Search** for the "MarkerMiner" image (result should show up under *Other Images*).

![image alt text](https://bitbucket.org/srikarchamala/markerminer/raw/master/Media/image_2.png)

 

**Figure 1.3.** Customizing the machine configuration prior to launching the instance.

 
 4.1.         **Click** on the image name to open the panel on the right

 4.2.         **Enter** a *Name* for your instance

 4.3.         **Choose** an *Instance size* based on your requirements (combination of CPUs and RAM). For more information, refer to[ About Instances and Instance Size](https://pods.iplantcollaborative.org/wiki/x/Blm).
 
 4.4.         **Click** *Launch Instance* to start the instance spawning process

Note: This process can take anywhere up to 30 minutes.


**5.** Use the *My Instances* panel (Figure 1.4) on the left hand side of the Atmosphere control panel to keep track of the status.

![image alt text](https://bitbucket.org/srikarchamala/markerminer/raw/master/Media/image_3.png)

 

![image alt text](https://bitbucket.org/srikarchamala/markerminer/raw/master/Media/image_4.png)

**Figure 1.4.** Progress bar showing the current status during (top) and after (bottom) successful deployment of your personal MarkerMiner machine instance.

 
**6.** On successful activation, you should receive an email message with the following content (Figure 1.5).

![image alt text](https://bitbucket.org/srikarchamala/markerminer/raw/master/Media/image_5.png)

**Figure 1.5.** Email notification on successful instance deployment from iPlant Atmosphere Admin

**7.** In your web browser, type in the Instance **IP Address** (available in the email or on the Atmosphere control panel) into the browser URL bar and hit **Enter**.

**8.** This will display the **MarkerMiner WebApp** online job submission interface. Please refer to the next section for more information or how to configure and run the pipeline, retrieve and examine the results.

**9.** When done with the instance, you may[ terminate](https://pods.iplantcollaborative.org/wiki/display/atmman/Terminating+an+Instance),[ suspend](https://pods.iplantcollaborative.org/wiki/display/atmman/Suspending+and+Resuming+an+Instance), or[ stop](https://pods.iplantcollaborative.org/wiki/display/atmman/Stopping+and+Starting+an+Instance) it. We recommend suspending the instance, as this will place the instance in a state that does not count towards the usersâ€™ monthly computational resource quota allocation.

** **