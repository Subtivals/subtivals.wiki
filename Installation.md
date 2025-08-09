# Installation

## Ubuntu Installation

### Portable application

1. Download the `.AppImage` file from the [releases page](https://github.com/Subtivals/subtivals/releases)
2. Double-click on the file

### Using menus

1. Go **Ubuntu Software Centre** > **Edit** > **Software Sources** > **Other Software** and click **Add**.
2. Enter `ppa:mathieu.leplatre/subtivals` and click **Add source**
3. Search for *Subtivals* and install !

### Using the command-line

```bash
sudo add-apt-repository ppa:mathieu.leplatre/subtivals
sudo apt-get update && sudo apt-get install subtivals
```