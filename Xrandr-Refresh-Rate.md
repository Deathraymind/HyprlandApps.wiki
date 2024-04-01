

---

## Setting Monitor Refresh Rate in hyprland.conf

### Introduction

In some cases, certain applications may default to using Xorg, necessitating the manual configuration of monitor refresh rates. This documentation outlines the process of setting the refresh rate of monitors through `xrandr` and incorporating these settings into the `~/.config/hypr/hyprland.conf` file.

### Steps

1. **Identifying the Monitor:**

    Before configuring the refresh rate, it's crucial to identify the correct monitor. Run the following command to determine the available monitors:

    ```
    hyprctl monitors
    ```

    Note down the identifier for the monitor you wish to configure.

2. **Setting the Refresh Rate:**

    Open the terminal and execute the following commands to set the desired refresh rate. Replace `DP-3` with the identifier of your monitor:

    ```bash
    xrandr --output DP-3 --mode 1920x1080 --rate 240
    ```

    This command sets the resolution to `1920x1080` and the refresh rate to `240Hz`.

3. **Setting Primary Monitor (Optional):**

    If necessary, set the monitor as the primary display using:

    ```bash
    xrandr --output DP-3 --primary
    ```

    This command designates the specified monitor as the primary display.

4. **Updating hyprland.conf:**

    To ensure that these settings persist across system reboots, incorporate the `xrandr` commands into the `~/.config/hypr/hyprland.conf` configuration file. Open the file with a text editor and add the following lines:

    ```bash
    # Set monitor refresh rate and primary display
    exec-once = xrandr --output DP-3 --mode 1920x1080 --rate 240
    exec-once = xrandr --output DP-3 --primary
    ```

    Save the changes to the file.

### Conclusion

By following these steps, you can configure the refresh rate of your monitors through `xrandr` and ensure that these settings persist by integrating them into the `hyprland.conf` configuration file.

---

