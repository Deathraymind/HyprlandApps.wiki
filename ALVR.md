Here's the documentation for setting up ALVR on Arch Linux along with the AMD driver fix:

1. **Download ALVRApp:**
   - Clone this repository repository or download the package onto your Arch Linux system.

2. **Navigate to ALVR Directory:**
   - Change into the ALVR directory:
     ```
     cd alvr
     ```

3. **Make Installation Script Executable:**
   - If there's an installation script (e.g., `install-alvr.sh`), make it executable:
     ```
     chmod +x install-alvr.sh
     ```

4. **Run ALVR Installation Script:**
   - Execute the ALVR installation script:
     ```
     ./install-alvr.sh
     ```

5. **Verify Installation:**
   - ALVR app image and adbforwarder should be installed in `~/.local/bin/alvr/`.

6. **Check Application List:**
   - Check your application list, you should see ALVR listed.

7. **Install AMD Driver Fix:**
   - Run `AMD-Driver-Fix.sh` to install Vulkan Radeon drivers and remove `amdvlk`.

8. **Additional Configuration for Hyprland:**
   - If you're on Hyprland, add the following line to your SteamVR startup options:
     ```
     RADV_DEBUG=zerovram QT_QPA_PLATFORM=xcb %command%
     ```

9. **SteamVR Installation:**
   - Install SteamVR without compatibility layers.

Following these steps should set up ALVR and AMD drivers correctly on your Arch Linux system. Remember to consult the official documentation or community resources for any specific troubleshooting or configuration details.

### Credits:
   - [ALVR](https://github.com/alvr-org/ALVR)
   - [ADB Forwarder ](https://github.com/alvr-org/ADBForwarder)