# Installing PodDash

PodDash is a desktop animation for the Flipper Zero: a 16-second podrace, in a loop. It needs **Momentum** firmware, because it is a Momentum asset pack. It was tested on **mntm-012**.

![PodDash](PodDash.gif)

1. Download `PodDash_v1.0.zip` from the [releases](https://github.com/banquii/commtech-reader-1999/releases) and unzip it. You get a folder called `PodDash`.
2. Copy the whole `PodDash` folder into the `asset_packs` folder on the Flipper's SD card. Make `asset_packs` if it isn't there. If you have an older `PodDash`, delete it first: don't mix the two.
3. On the Flipper, open **Momentum Settings → Interface → Graphics** and choose **PodDash** as the asset pack.
4. In the same place, set **Anim Speed** to 100% and **Cycle Anims** to Meta.txt.
5. Go back to the desktop, the screen the Flipper starts on.

**To remove it:** choose **Default** as the asset pack, then delete the `PodDash` folder.

## Memory
The animation is held in memory while the desktop is on: 34,436 bytes of pictures. With it on, I measured 108.8 KB free at the desktop on mntm-012. The CommTech Reader app was tested with PodDash on, and both fit.
