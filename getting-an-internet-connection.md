# Getting an internet connection (Wi-Fi users only) 🌳

If you didn't read the header properly this is only for a Wi-Fi users only, if you got an ethernet cable, congratulations you already have wifi and you can skip this section.

### Iwctl 🌳

When you are in the live iso, you need to have an internet connection for doing stuff, and this is where iwctl comes in.

The real first step is to type `iwctl` to your command prompt.

<img width="319" height="112" alt="image" src="https://github.com/user-attachments/assets/6139f78e-ede9-4ab4-b0e1-dac8894cc08a" />

After that, write `device list` you should find something called `wlan0` or any other device name.

Seeing that, we will run `station <device> scan` and `station <device> get-networks` to see the networks near you

**TIP!**: Use the first network on the list. (obvious tip) or just choose what you are comfortable with.

Now, we see the network lists and we need to connect to a certain network.

The final step is connecting to the network, to do that, we will again run `station wlan0 connect <Your-SSID>` and it will give out a prompt
saying **'Passphrase:'** and you need to type the password to connect to the Wi-Fi

Congratulations, you connected to the wifi. Go on to the next step!

[<---Previous](https://github.com/realv1sta/visnux/wiki/Booting-into-the-iso)|[Next--->](https://github.com/realv1sta/visnux/wiki/cloning-the-repo)