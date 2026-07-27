<h1>Nextcloud Installation</h1>

Now that the Raspberry Pi is completely configured, we can start to install Nextcloud.

First, you need to install a service called "Snap", which will allow you to directly install Nextcloud. You can install Snap by using the <b>sudo apt install snapd -y</b> command. Next, you can install Nextcloud with the <b>sudo snap install nextcloud</b> command, which might take longer than the previous command. After that command is done running, you can double check that it installed correctly by running the <b>sudo snap services</b> command, which should display text like this:

<img width="456" height="141" alt="Screenshot_20260718_011429" src="https://github.com/user-attachments/assets/3857ff69-f4ac-415c-8652-e4169ad04c7a" />

Now that Nextcloud is running, you can initialize the web dashboard by looking up your Raspberry Pi's IP address in your browser. To find the IP address, use the <b>ifconfig</b> command, and look at the wlan0 section:

<img width="456" height="141" alt="Screenshot_20260726_214643" src="https://github.com/user-attachments/assets/bca4863b-c94d-4c3f-b1a2-fb2c4339314b" />

After putting the IP address in the browser, it should display a screen that'll allow you to create your administrator account:

<img width="536" height="290" alt="Screenshot_20260726_215135" src="https://github.com/user-attachments/assets/56fbe56c-22e1-4c95-9712-585411b036aa" />


