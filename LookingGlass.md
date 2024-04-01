1. **Download Looking Glass:**
   - Download the Looking Glass package onto your KVM host. You can get the latest version from the official Looking Glass website.

2. **Make Installation Script Executable:**
   - If you have an installation script (e.g., `install-looking-glass.sh`), make it executable:
     ```
     chmod +x install-looking-glass.sh
     ```

3. **Run Installation Script:**
   - Execute the installation script to install Looking Glass:
     ```
     ./install-looking-glass.sh
     ```

4. **Launch Looking Glass:**
   - Find the Looking Glass application in your applications menu and launch it.
   - [Documentation on how to setup Looking Glass on a KVM ](https://github.com/Deathraymind/GPU-Passthrough/wiki)

5. **Configure KVM Host:**
   - Ensure your KVM host is configured properly to work with Looking Glass, including GPU passthrough and appropriate VM settings.


6. **Start KVM Host:**
   - Boot up your KVM host, ensuring the guest VM using Looking Glass is also started.

7. **Launch Looking Glass on KVM Host:**
   - Once the host and guest VM are running, launch Looking Glass on the host machine.

8. **Enjoy Looking Glass:**
   - You can now interact with your guest VM's desktop as if it were running directly on your host.

Feel free to add any additional steps or details as needed for your specific setup or preferences.