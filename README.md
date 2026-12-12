<h1 align="center">Nebula</h1>
<div align="center">
    <a href="https://zen-browser.app/">
        <img width="120" alt="zen-badge-dark" src="https://github.com/user-attachments/assets/d6ab3ddf-6630-4062-92d0-22497d2a3f9a" />
    </a>
</div>

###

<div align="center">
  <img src="https://github.com/user-attachments/assets/7583b74a-b551-4f7a-8c14-43e45e8d6593" width="800" />
</div>

###

<h2 align="left">✨What is Nebula?</h2>

###

<p align="left">Nebula is a minimal theme made for Zen Browser which adds a lot of new animations, glass-like blur, UI changes, and more. It is inspired by glassmorphism and minimal gradients.<br><br>This is my personal userChrome which I made to personalize Zen to my own liking. ❤️<br>If some of you don't like the design choices I made, you can edit the userChrome yourself if you know how to code, and if you don't, you can use ChatGPT to customize it as per your preference.</p>

###

<h2 align="left">🪐Showcase :))</h2>

<div align="center">
  <img src="https://github.com/user-attachments/assets/6981d87f-8816-444b-a31e-7e12997c2bd6" width="400">
  <img src="https://github.com/user-attachments/assets/cc44bfda-c690-45b3-b147-1304b84ea07d" width="400">
  <img src="https://github.com/user-attachments/assets/b7065ad6-4162-4842-824a-79d4e5fcbd53" width="400">
  <img src="https://github.com/user-attachments/assets/2e8b2de9-747e-477a-ab51-71fc2198d9be" width="400">
  <img src="https://github.com/user-attachments/assets/8a5e3afd-e5f9-4f4a-8613-8c8843f68b9b" width="400">
  <img src="https://github.com/user-attachments/assets/78528ae5-f119-409b-b881-f69ade03d299" width="400">
</div>

###

<h2 align="left">🫶🏻Thanks for the support!</h2>
<p align="center">
  <a href="https://www.star-history.com/#JustAdumbPrsn/Zen-Nebula&greeeen-dev/natsumi-browser&Date">
    <img src="https://api.star-history.com/svg?repos=JustAdumbPrsn/Zen-Nebula,greeeen-dev/natsumi-browser&type=Date" alt="Star History Chart" width="800">
  </a>
</p>

<p align="center">It is so crazy to me that Nebula has become one of the biggest mods for Zen Browser in such a short period of time! really appreciate it</p>

###

## 💫 Nebula with Sine Installation Guide

Follow these steps to install and apply the **Nebula** theme to Zen Browser:

> Fork patches live on [`main`](https://github.com/npv12/Zen-Nebula/tree/main). The marketplace steps below install upstream Nebula, not this fork. Download the macOS update package from the [shared installers release](https://github.com/npv12/Sine/releases/tag/macos-2026.12.1). Keep automatic updates disabled for patched installs. The opaque-page configuration in step 3 applies after installing this fork.

For macOS, the native **Nebula Update.pkg** builder is maintained with the [shared installer source in npv12/Sine](https://github.com/npv12/Sine/tree/main/scripts/macos). It updates an existing Sine-managed Nebula installation and preserves your theme configuration.

This fork follows Zen's native gradient picker and media-card player. It does not patch the retired gradient-opacity API or add custom media cover art.

Essential tabs use Dia-style tiles (grey selected tile over Zen's blurred favicon colour) by default, switchable back to Zen's native favicon-colored selection edge under **Essentials Style**. The media card gets a hover glow tinted from the track artwork's colours without changing Zen's displayed icon, and the address bar shows a blue loading line while pages load (both switchable in Nebula settings). The standalone settings window stays opaque, and expanded workspace buttons use tighter spacing.

1. 📝 **Install Sine**
   - Go to [Sine's Github](https://github.com/CosmoCreeper/Sine/tree/main) and follow its installation process.
   - This includes downloading and setting up FX-Autoconfig using the auto installer or manual installation.
   - Then setting up Sine.
2. 💎 **Installing Nebula through Sine's Marketplace**
   - Go to settings and click **Sine**, from there a Marketplace will load where Nebula will be shown as a mod to install.
   - Click the install button and Nebula should be installed as a mod.

   ![image](https://github.com/user-attachments/assets/a6a88c52-011f-46aa-b4be-1f8fd147ac8c)

3. **Keep web pages opaque**
   - Go to `about:config` in Zen.
   - Search for `browser.tabs.allow_transparent_browser`.
   - Set it to `false`, including when upgrading from upstream Nebula, then restart Zen.
   - This fork styles browser UI only. It does not load Nebula's website, settings-page, or PDF styles.
   - Sidebar glass and Zen's empty workspace view remain transparent. Ordinary blank/new-tab pages use Zen's normal page background.

4. 🖼️ **Install Wallpapers (Optional)**
   - Download `wallpapers.zip` from this [Link](https://github.com/JustAdumbPrsn/Zen-Nebula/releases/download/v3.1/Wallpapers.rar).

   - Extract and use them as desired.

###

<h3 align="left">2. Customize Nebula through configs</h3>

###

- Nebula features a `nebula/config.css` file for customizing its appearance.
- Animation and feature preferences are available through Sine's mod settings.
- There are lots of inbuilt mods which Nebula has baked in — for example, the `nogaps` mod removes the gap/border from the website window.
- Here is a list of configs which you can change through `about:config`
- **Note:** If you are on Sine version of Nebula, you can click this settings icon on Nebula mod to change its preferences ![image](https://github.com/user-attachments/assets/bad610a8-fc19-454d-acd3-6eb325e11959)

<div align="center">
    <img width="800" src="https://github.com/user-attachments/assets/19fa0fad-5d05-46d0-a517-e7f0ee3b8549" />
</div>

###

<h3 align="left">3. Install Mica For Everyone (ONLY FOR WINDOWS 11 USERS)</h3>

###

<p align="left">
• To get real backdrop filter transparency (note: that this method provides a better blur effect than the transparent zen extension by sameerasw), go to "https://github.com/MicaForEveryone/MicaForEveryone" and install the app.<br><br>
• Click the "+ Add new Rule" at the bottom left and "Add process rule" for "zen".<br><br>
• NOTE: If you have "Show Accent color on title bars and window borders" enabled in Windows 11 settings, please disable it for transparency to work.
</p>
<img width="900" src="https://github.com/user-attachments/assets/e867a04e-a8ba-4795-bada-e22ca92fc657" />
<br><br>
<p align="left">
• Also, please make sure your Zen theme color contrast is set to 0 for it to look transparent.
</p>
<img width="250" src="https://github.com/user-attachments/assets/aff8398c-9457-4842-bb44-32932cb99e23" />

###

<div align="left">
  <img height="400" src="https://github.com/user-attachments/assets/34f6965c-1bdc-4ea1-8605-efde3b898d23"  />
</div>

###

<p align="left">• Change the Backdrop type to Acrylic and enable blur behind in advanced options.<br><br>• Restart Zen and see how it looks.</p>

###

<h3 align="left">3. Install kwin-effects-better-blur-dx (ONLY FOR KDE LINUX)</h3>

###

<p align="left">• To get real backdrop filter transparency, go to "https://github.com/xarblu/kwin-effects-better-blur-dx" and install the app through the method specified for your distribution.<br><br>• Once you install 'kwin-effects-better-blur-dx' using your package manager, go to System Settings -> Windows -> Desktop Effecs, disable Blur and enable Better Blur DX. Then in Better Blur DX, settings go to 'Force blur' tab and add 'zen' to list of classes of windows.<br><br>• NOTE: If Zen was installed from AUR as "zen-browser-bin", then in Better Blur DX put the name "zen-browser" for blur Here is the blur configuration: </p>

###

<div align="center">
  <img height="500" src="https://github.com/user-attachments/assets/8a19fcdd-acf9-4540-9833-ae0be3cce363"  />
</div>

###

<h3 align="left">3. Install BlurMyShell (FOR GNOME LINUX)</h3>

<p align="left">• First, make Zen transparent by setting <code>zen.widget.linux.transparency</code> to <code>true</code> in <code>about:config</code>.<br><br>• Next, install the <b>Blur My Shell</b> extension, open its settings, go to the <b>Application</b> tab, and enable <b>Application Blur</b>.<br><br>• Turn off <b>Opaque focused window</b> and set the <b>Opacity</b> slider to maximum to avoid weird artifacts.<br><br>• Add <code>zen</code> to the whitelist and you’re done — you now have a smooth, blurred Zen interface!<br><br>• (Optional) If you want the same look as my setup, you can copy my Blur My Shell configuration shown in the screenshot.</p>

###

<div align="center">
  <img height="500" src="https://github.com/user-attachments/assets/9c624537-9612-4373-9d36-a558000ef8e6"  />
</div>

###

<h3 align="left">4. Using pinned extensions</h3>

###

Pin extensions using Zen's extension menu. Zen controls their position for the current toolbar layout; Nebula styles the pinned buttons without moving the address bar or Essentials. Older instructions to drag those browser elements above Essentials do not apply to Zen 1.25b.

<div align="center">

<img height="400" src="https://github.com/user-attachments/assets/8121a9a4-e8ed-4c4e-8ed0-92bd775438bb" />

</div>

<h2 align="left">Re-distribution info:</h2>

<p align="left">You are totally free to make forks of this or put this in your chrome file and create or modify it according to yourself. It is suggested to credit me if you use my theme. Thanks for using Nebula 🫶🏻</p>

## 🙌 Credits

Here are some awesome projects that inspired or contributed to this project:

- 🔗 [Lacuna by Tanay-Kar](https://github.com/Tanay-Kar/Lacuna)
- 🌐 [Natsumi Browser by greeeen-dev](https://github.com/greeeen-dev/natsumi-browser)
- 🧠 [My Internet by sameerasw](https://github.com/sameerasw/my-internet)
- 🍍 [Pineapple Fried by TheBigWazz](https://github.com/TheBigWazz/Pineapple-Fried)
- 🧩 [Advanced Tab Groups by TFFC-Anoms12](https://github.com/TFFC-Anoms12/Advanced-Tab-Groups)
- 💻 [NoGaps by Comp-Tech-Guy](https://github.com/Comp-Tech-Guy/No-Gaps)

---

If I missed anyone, kindly let me know! 😊

###

> [!NOTE]
> There might be some issues with this theme, please report them to me if you experience something unusual, i will try to fix/clarify it. Also this mod has only been tested by me on a windows 11 computer so if Linux and MacOS versions are not working properly then i can't really do anything about it :(
