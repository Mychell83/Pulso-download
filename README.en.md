[Português do Brasil](README.md) · **English**

![Pulso by Mysensoft, a touchscreen gamepad for Windows](assets/pulso.png)

# Play PC games with your Android phone

Pulso turns your phone into a touchscreen gamepad. Install the Windows receiver and the Android app, then pair them over your local network or USB tethering. You can play without Bluetooth or a Pulso account.

| Device | Download | What to open |
| --- | --- | --- |
| Windows, 64-bit | [Pulso 0.14 · EXE](https://github.com/Mychell83/Pulso-download/releases/download/v0.14-windows/Pulso_V0.14_x64.exe) | The receiver on your PC |
| Android 7 or later | [Pulso Lab 0.16 Beta · APK](https://github.com/Mychell83/Pulso-download/releases/download/v0.16-android/Pulso_Lab_V0.16.apk) | Pulso Lab on your phone |

<details>
<summary><strong>On a PC? Scan to download the Android app.</strong></summary>

<img src="assets/qr-android.png" width="200" alt="QR code linking directly to the Android 0.16 Beta APK">

This code downloads the APK. To pair your phone, scan the separate QR code in the Windows receiver.

</details>

Pulso Lab is a test build. It can run alongside the previous Pulso app and stores its own settings. The public release is marked Beta and the app may display **0.16 Alpha**. The Windows and Android apps have independent version numbers.

## Connect and play

The controls below use the Portuguese labels shown in the app.

1. **Open the Windows receiver.** For Wi-Fi, use the same local network on both devices. The PC can use Ethernet. For USB, connect a data cable, turn on USB tethering in Android settings, then select the USB network in the receiver.
2. **Launch Pulso Lab.** Choose **Conectar ao computador → Ler QR Code** and scan the code on the PC. You can also enter the address and PIN shown in the receiver.
3. **Test the controls.** Move a stick and watch the receiver. Release all buttons, activate the gamepad for games on the PC, then start a game that supports Xbox-style controllers.

To try the layout without connecting, tap **Testar sem computador**. If the receiver responds but the game does not, press **Win + R**, enter `joy.cpl` and check the controller in Windows.

## Make it yours

<p align="center">
  <img src="assets/app/minimal.png" width="48%" alt="Minimal controller with flat buttons">
  <img src="assets/app/neon.png" width="48%" alt="Neon controller with violet outlines">
</p>

- Open **Controle** to pick one of [six styles](guias/galeria.md), change colors and position the buttons. Calibrate each stick separately.
- In **Ajustes → Plano de fundo**, choose a preset or a photo and adjust its opacity. The wallpaper changes the menus and stays out of controller profile backups.
- In **Conexão**, star a recent computer to pin it to the home screen.

<details>
<summary><strong>Watch the local test with simulated touches</strong></summary>

![The thumbsticks move while A, B and the shoulder controls light up](assets/app/teste-local.gif)

</details>

## Privacy and support

The phone sends controller input to the PC over a local, unencrypted WebSocket connection. Use a trusted network. The app stores profiles and recent PC addresses locally and may remember a pairing key when authorized by the receiver.

Before posting a public report, hide pairing QR codes, PINs, network addresses and personal photos.

[Report a bug](https://github.com/Mychell83/Pulso-download/issues/new?template=erro.yml) · [Suggest a feature](https://github.com/Mychell83/Pulso-download/issues/new?template=ideia.yml) · [Share a game test](https://github.com/Mychell83/Pulso-download/issues/new?template=jogo.yml) · [Releases](https://github.com/Mychell83/Pulso-download/releases) · [File checksums](guias/versoes.md#conferência-dos-arquivos)

**Pulso · Mysensoft**
