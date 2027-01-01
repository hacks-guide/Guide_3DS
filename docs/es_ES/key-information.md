# Información Importante

::: info

Si esta es la primera vez que modificas una 3DS (o no estás familiarizado con la tecnología en general), ¡sigue leyendo! Otherwise, if you have prior experience and know what you're doing, continue to [Get Started](get-started).

:::

This page covers some of the base computer terminology and 3DS-specific information that you should know before following this guide.

Each section is collapsed by default. Click or tap on the name of the section to open it.

## Compatibility

:::: details What consoles is this guide compatible with?

::: info

![](/images/screenshots/onboarding/compatible.png)

:::

This guide works with every retail console in the Nintendo 3DS family of consoles (including the 3DS, 3DS XL/LL, 2DS, New 3DS, New 3DS XL/LL, and New 2DS XL/LL), regardless of region or firmware. It is NOT compatible with the DSi family of consoles (DSi, DSi XL/LL). For DSi-family consoles, consult [this guide](https://dsi.cfw.guide) instead.

::::

:::: details What kind of computer / hardware do I need to follow this guide?

::: info

![](/images/screenshots/onboarding/os.jpg)

:::

In most cases, you can follow this guide as long as you are able to download files from the Internet and copy them to your SD card. This includes most consumer electronic devices, such as computers running Windows, macOS, Linux (including SteamOS), and ChromeOS (Chromebooks), as well as phones and tablets running Android and iOS. Depending on your electronic device, you may need to purchase an SD card adapter to allow it to read your SD card.

::::

:::: details What kind of SD card does my console use/need?

::: info

![](/images/screenshots/onboarding/sdcard.jpg)

:::

The location of the SD card slot and the type of SD card that is accepted depends on the model of your 3DS. More information can be found on [Nintendo's official support page](https://en-americas-support.nintendo.com/app/answers/detail/a_id/271/~/how-to-insert-an-sd-card-or-microsd-card). Note that on New 3DS and New 3DS XL consoles, you will need a screwdriver (JIS 00) to access the microSD card, which is located under the backplate.

Your (micro)SD card should conform to the following requirements:

- **Brand**: Any name brand (Samsung, Kingston, Lexar, etc.)
  - Beware of fake or illegitimate SD cards (e.g. Memory SD, PRO PLUS, SanDian, Extreme Pro), particularly those purchased from online marketplaces like AliExpress. See [here](https://www.flashcarts.net/microsd-fakes) for a guide on spotting fake SD cards. Using a fake or illegitimate SD card is very likely to result in things not working, or even **data loss**!
  - **SanDisk** SD cards are currently not recommended for new purchases due to ongoing quality concerns, but are still preferable to fake SD cards.
- **Capacity**: Between 2GB and 128GB (inclusive)
  - These cards will be labelled SD (<=2GB), SDHC (4GB-32GB), or SDXC (64GB+)
  - Cards smaller than 2GB are insufficient due to the minimum size of a NAND dump (around 1GB), which is made at the end of this guide as a safety measure
  - Cards 200GB or larger will still work, but are not recommended due to possible issues with DS/GBA graphics and custom themes
- **Speed**: Any
  - Currently, the cheapest cards on the market are **Class 10** (e.g. Samsung Evo). Faster cards are acceptable, but the 3DS cannot take advantage of their speed
- **Format**: FAT32 with MBR
  - Cards that are 32GB or smaller should already be formatted in this way, while larger SD cards will have to be manually formatted: [Windows](formatting-sd-(windows)), [macOS](formatting-sd-(mac)), [Linux](formatting-sd-(linux)), [Linux (KDE)](formatting-sd-(kde))

For consoles that use a full-size SD card, a microSD card in an SD card adapter will work identically.

::: info

It is highly recommended to **only use one SD card** with a console at any given time, as you cannot merge the contents of two SD cards later on. So, if your console already has an SD card, you should use that SD card to mod your console, or copy everything to a larger SD card before or after you mod it.

:::

::: info

If you want, you can check your SD card for errors/legitimacy before following this guide using [H2testw](h2testw-(windows))/[ValiDrive](https://www.grc.com/validrive.htm) (Windows), [F3 (Linux)](f3-(linux)), or [F3XSwift (Mac)](f3xswift-(mac)).

:::

::::

:::: warning

:::details Potential risks (Disclaimer)

By modding your console, you subject it to the remote (but non-zero) possibility of the console being bricked (rendered non-functional). _**Incorrect file placement will NOT brick your console**_, but purposely skipping instructions might.

In short: Modding your console is safe, but it's _**your responsibility**_ if something goes wrong.

:::

::::

## Important terminology

::: warning

Following this guide alone should not result in data loss, but SD card corruption is always a possibility. You should make a backup of your SD card contents (especially the `Nintendo 3DS` folder) if you have important data.

:::

:::: details What does "root of SD" or "/luma/" mean?

::: info

![](/images/screenshots/onboarding/sdroot.png)

:::

When copying files to the SD card, it is important to copy them to the right location - otherwise, the console will not detect the file and the exploit or software you are trying to use will not work. A term you will see frequently on this guide is **root of the SD card**, which means you are not inside any folder on your SD card. The directory that appears when you first open your SD card on your computer is called the 'root'.

You may also see folder names indicated like this: `/folder/`. The slashes are used to indicate directories and are not part of the name of the folder. For example, `/folder1/folder2/` would refer to `folder2` inside of `folder1`:

::: info

![](/images/screenshots/onboarding/folders.png)

:::

**Angle brackets** (\< and \>) are also occasionally used to refer to system-specific identifiers. For example, if the guide says `<ID0>`, it is referring to the system-specific identifier inside of the `Nintendo 3DS` folder, rather than a folder literally named "ID0":

::: info

![](/images/screenshots/onboarding/anglebrackets.png)

:::

::::

:::: details How do I download files from GitHub?

::: info

![](/images/screenshots/onboarding/github.png)

:::

In this guide, you will copy files that are downloaded on your computer/phone to your console's SD card. Many of these files come from GitHub, which is a website used by developers to publish their open-source releases. When downloading files from GitHub, you should download the file that _isn't_ source code.

::::

:::: details How do I extract/open a ZIP file?

::: info

![](/images/screenshots/onboarding/zipfiles.png)

:::

Some of the files that you will be asked to download come in the `.zip` file format, which is used to package multiple files into one file.

When you are told to "copy (file) from (file).zip", that means that you need to open (or "extract") the ZIP file. Inside the ZIP file will be the file you're looking for, after which you can copy it to the specified location on your SD card.

On most operating systems, you can extract files by double-clicking the file. If this doesn't work, you can install a reputable third-party extraction tool like [7-Zip](https://7-zip.org/) instead.

::: warning

La aplicación de Windows "WinRAR" es específicamente conocida por causar problemas de compatibilidad con la 3DS, particularmente con los exploits de instalación de custom firmware. If you are on a Windows computer, you should use either the default File Explorer or 7-Zip to extract files.

:::

::::

:::: details What are file extensions?

::: info

![](/images/screenshots/onboarding/fileext.png)

:::

If your computer is running Windows, file extensions may be hidden by default, which may make it harder to find the files you're looking for. To enable file extensions, follow [these instructions](file-extensions-(windows)).

::::

:::: details What does it mean to "eject" an SD card?

::: info

![](/images/screenshots/onboarding/eject-windows.png)

:::

On most devices, your file manager will have an Eject (⏏️) button for your SD card. Using this option safely stops all activity and unmounts the card so it can be removed.

This is **very** important because removing the SD card while it is in use can cause corruption and may negatively affect the outcome of exploits when modding your 3DS.

::::

## Getting help

If you experience an issue while following this guide, there are many ways that you can get help!

- If you have any questions that haven't been answered on this page, their answers might be in the [Pre-Installation FAQ](faq#pre-installation-faq).
- If you experience an issue while following this guide, you can check the [Troubleshooting](troubleshooting) page for a solution.
- If the resources we've provided here aren't helping, you can get one-on-one support over at [Nintendo Homebrew on Discord](https://discord.gg/MWxPgEp).

::: tip

Continúa a [Comencemos](get-started)

:::
