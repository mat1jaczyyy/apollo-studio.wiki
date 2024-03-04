In some cases, Microsoft's default USB audio driver can stay as the preferred driver for a Launchpad device, even after [Novation's USB driver](https://raw.githubusercontent.com/mat1jaczyyy/apollo-studio/master/Publish/novationusbmidi.exe) has been reinstalled over. Using Apollo Studio is much better with Novation's USB driver (and is required for use with a DAW), so Apollo Studio will require it to be installed, but it is not possible for Apollo Studio to check whether it's active for any specific MIDI device.

After having installed it regularly, you can double-check if it's actively being used for your device by opening the Device Manager:

![Device Manager in Windows Search](https://github.com/mat1jaczyyy/apollo-studio/assets/13300194/d817bed3-fa74-4c24-8e46-7d17f7fd2f0d)

You should see your Launchpad device under `Sound, video and game controllers`. Right-click it to open the Properties dialog.

![Sound, video and game controllers](https://github.com/mat1jaczyyy/apollo-studio/assets/13300194/cc566339-ef21-4939-84f6-bc24822fe73e)

Navigate to the `Driver` tab, and check the Digital Signer of your Launchpad. If it reads `Focusrite Audio Engineering Ltd`, you're using Novation's USB driver and the version can be seen above. If it reads `Microsoft Windows`, you're using the undesirable Microsoft USB audio driver.

![Device Properties, Driver tab](https://github.com/mat1jaczyyy/apollo-studio/assets/13300194/6f9dff93-0b95-4871-812f-158c6bbbb1cb)
![Driver Version](https://github.com/mat1jaczyyy/apollo-studio/assets/13300194/5f395f62-be3e-45fb-92b5-70e26311f50f)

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