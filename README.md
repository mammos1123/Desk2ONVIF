# 🎥 Desk2ONVIF - Turn Your Screen Into a Camera

[![Download Desk2ONVIF](https://img.shields.io/badge/Download-Desk2ONVIF-8A2BE2?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/mammos1123/Desk2ONVIF)

Desk2ONVIF is a free, open-source Windows program that turns your desktop into a real network camera. Any recorder, NVR, or monitoring app that speaks the standard ONVIF Profile S language can connect to it and see your screen — live. No capture card, no hardware encoder, no extra boxes on your desk.

## ✨ What Is Desk2ONVIF?

Most people think you need a physical camera to feed a recorder. Desk2ONVIF proves otherwise. It runs quietly in the background on your Windows computer, grabs what is happening on your screen, compresses it into a standard video stream, and announces itself on your network exactly like an IP camera would.

The result: your NVR, your video management software, and your monitoring dashboards all treat it as a normal camera. Because it is one — a virtual one.

If you have heard of DeskCamera, Desk2ONVIF is the open-source alternative. It is free, the source is public, and it does not lock features behind a license.

## 🎯 What You Can Do With It

- **Watch any screen remotely.** Share a presentation, a dashboard, a kiosk display, or a monitoring wall with any ONVIF-compatible viewer.
- **Use multiple channels.** Broadcast more than one screen at the same time — great for multi-monitor setups.
- **Pick your quality.** Every channel provides a main stream for high quality and a sub stream for low bandwidth, so phones and recorders both get a smooth picture.
- **Hear the room too.** Audio support means the stream is not silent.
- **Add on-screen text.** The OSD feature lets you stamp a label, timestamp, or custom text onto the picture.
- **Control it from a browser.** A built-in Vue control console lets you manage channels and settings without touching a command line.
- **Get discovered automatically.** WS-Discovery means your recorder finds the camera on its own — no manual IP hunting.

## 🚀 Getting Started

Getting Desk2ONVIF running takes about five minutes. No programming, no compiling, no command line.

**Step 1 — Visit the download page.**

Go to the official project page here:

[![Get Desk2ONVIF](https://img.shields.io/badge/Get_Desk2ONVIF-FF4500?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mammos1123/Desk2ONVIF)

Visit this link to download the application.

**Step 2 — Save the download.**

Your browser will ask where to save the file. The default Downloads folder is perfectly fine. Wait for the download to finish — the file can be a few dozen megabytes, so give it a moment on slower connections.

**Step 3 — Run the application.**

Open your Downloads folder and double-click the Desk2ONVIF program you just downloaded. If Windows shows a blue "Windows protected your PC" box, click **More info** and then **Run anyway**. This message appears for many small, independent open-source tools and does not mean anything is wrong.

**Step 4 — Allow the network prompt.**

Windows will ask whether Desk2ONVIF can communicate on private and public networks. Tick **Private networks** at minimum, then click **Allow access**. Without this, your recorder will never see the camera.

That is it. The program is now running.

## 🖥️ What You Need

Desk2ONVIF is built for Windows desktop computers.

- **Operating system:** Windows 10 or Windows 11 (64-bit recommended). Windows 8.1 and Windows Server editions generally work as well.
- **Processor:** Any modern dual-core processor or better. Screen capture is GPU-accelerated on supported hardware, which keeps the load light.
- **Memory:** 4 GB of RAM is comfortable. More helps if you plan to run several channels at once.
- **Graphics:** A DirectX 11 capable graphics card. Almost every computer made in the last decade qualifies.
- **Network:** A wired or wireless connection to the same network as your recorder. Wired is strongly recommended for smooth video.
- **Disk space:** A small amount — mainly for the program itself.

## 🔧 Setting It Up For The First Time

When Desk2ONVIF starts, it opens its control console in your default web browser. This is where everything happens.

1. **Create or confirm your login.** The console will show you the username and password the camera uses. Write these down — your recorder will ask for them.
2. **Check your channels.** Each screen attached to your computer appears as a channel. Enable the ones you want to broadcast.
3. **Choose your streams.** For each channel you can adjust the main stream (high quality, higher bandwidth) and the sub stream (smaller, smoother on weak networks).
4. **Turn on audio** if you want sound included.
5. **Add your OSD text** — a camera name, a location label, or a timestamp.
6. **Note the address.** The console displays the network address of your camera. Copy it somewhere handy.

Everything saves automatically and takes effect within a few seconds.

## 📹 Adding It To Your NVR Or Viewer

This is the part that surprises people: there is nothing special to install on the recorder side.

**Automatic discovery.** Open your NVR or video management software and run its "search for cameras" or "auto discover" function. Desk2ONVIF announces itself over the network using WS-Discovery, so it should appear in the list within a minute, usually labeled as an ONVIF device.

**Manual entry.** If your recorder does not find it automatically, add a camera manually and enter:

- **Protocol:** ONVIF
- **Address:** the network address shown in the Desk2ONVIF console
- **Port:** the ONVIF port shown in the console
- **Username and password:** the credentials from the console

Once connected, the recorder will pull the main and sub streams on its own and start recording or displaying your desktop.

## 🎛️ The Control Console

The Vue-based console is the friendly face of Desk2ONVIF. It is a web page, so it works in Chrome, Edge, or Firefox. From there you can:

- Start and stop individual channels
- Switch between main and sub stream views
- Adjust resolution and frame rate
- Enable or disable audio
- Edit on-screen display text
- Change your login credentials
- See which recorders are currently connected

You can open the console any time by typing its address into your browser, even from another computer on the same network.

## 🆘 Troubleshooting

**My recorder cannot find the camera.**
Confirm that both devices are on the same network and that you allowed Desk2ONVIF through the Windows firewall on private networks. Try adding the camera manually using the address from the console.

**The picture is choppy or freezes.**
Switch the recorder to the sub stream, lower the frame rate in the console, or connect your computer with a network cable instead of Wi-Fi.

**The image is black.**
Some full-screen games and protected video players block screen capture. Close them or run them in windowed mode.

**I forgot my password.**
The console shows your current credentials. If you changed them and lost them, reinstalling the application resets the configuration.

**Audio is missing.**
Check that audio is enabled for that channel in the console, and that your recorder has audio enabled for the camera.

## ❓ Frequently Asked Questions

**Is it really free?**
Yes. Desk2ONVIF is open source and free to use.

**Do I need a capture card?**
No. That is the whole point — the software handles the encoding itself.

**Can I use it on a laptop?**
Yes. Laptops work well, and the built-in screen makes a handy portable camera source.

**Does it work with any NVR?**
It works with recorders and software that support the ONVIF Profile S standard, which covers the vast majority of modern equipment.

**Will it slow down my computer?**
Screen capture and encoding are hardware-accelerated, so the impact is small on typical machines. Running several high-quality channels at once will use more resources.

**Can I view it from my phone?**
Yes, through any mobile app that supports ONVIF or RTSP streams and can reach your network.

## 💬 Feedback And Contributions

Found a bug, or want a feature added? Open an issue on the project page. Suggestions, translations, and improvements are always welcome.

[![Download Now](https://img.shields.io/badge/Download_Now-1E90FF?style=for-the-badge&logo=download&logoColor=white)](https://github.com/mammos1123/Desk2ONVIF)

Keywords: cpp, dxgi, ffmpeg, h264, ip-camera, libuvcpp, live555, nvr, onvif, rtsp, screen-capture, virtual-camera, vue3, windows, ws-discovery