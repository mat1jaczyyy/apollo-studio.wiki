In some cases, Microsoft's default USB audio driver can stay as the preferred driver for a Launchpad device, even after [Novation's USB driver](https://raw.githubusercontent.com/mat1jaczyyy/apollo-studio/master/Publish/novationusbmidi.exe) has been reinstalled over. Using Apollo Studio is much better with Novation's USB driver (and is required for use with a DAW), so Apollo Studio will require it to be installed, but it is not possible for Apollo Studio to check whether it's active for any specific MIDI device.

After having installed it regularly, you can double-check if it's actively being used for your device by opening the Device Manager:

![image](https://user-images.githubusercontent.com/13300194/209409440-7c29ff5b-4828-4cf7-9c67-d6c8c9a5aa22.png)

You should see your Launchpad device under `Sound, video and game controllers`. Right-click it to open the Properties dialog.

![](https://cdn.discordapp.com/attachments/433987864091426817/667555362911813632/unknown.png)

Navigate to the `Driver` tab, and check the Digital Signer of your Launchpad. If it reads `Focusrite Audio Engineering Ltd`, you're using Novation's USB driver and the version can be seen above. If it reads `Microsoft Windows`, you're using the undesirable Microsoft USB audio driver.

![](https://user-images.githubusercontent.com/13300194/209408967-88aeeca9-1918-49d6-a03c-527238da6954.png)
![](https://cdn.discordapp.com/attachments/433987864091426817/667555619045376010/unknown.png)

Within the same `Driver` tab, follow these steps to manually update your Launchpad's driver to Novation's USB driver:

1. Select `Update Driver`.
2. Select `Browse my computer for drivers`.
3. Select `Let me pick from a list of available drivers on my computer`.
4. Select `Have Disk...`.
5. Select `Browse...`.
6. Browse to and select `C:\Program Files\NovationUsbMidi\NovationUsbMidi.inf`. Some older versions of the driver may instead be found at `C:\Program Files\Novation\USB Audio Driver\nvnusbaudio.inf`.
7. Select `OK`.
8. Select your Launchpad model from the now populated list of device drivers.
9. Finish the installation.

Updating your device driver this way only requires a physical reconnect of your Launchpad device to take effect. Restarting your computer is not required.