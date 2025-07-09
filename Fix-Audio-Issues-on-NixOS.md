
# Solved: Microphone Not Working on NixOS with Intel Tiger Lake (ThinkPad)

**Frustration Solved\!** For anyone struggling to get their microphone working on NixOS, especially with newer Intel Tiger Lake (or similar) audio controllers, and specifically when the "Analog Stereo Duplex" profile seemed to be the culprit, this post outlines the solution\!

My specific setup involves a **ThinkPad laptop** with an **Intel Corporation Tiger Lake-LP Smart Sound Technology Audio Controller**.

### The Initial Problem

Initially, my microphone was completely silent, even though speakers and headphone output functioned correctly. When attempting to select the "Analog Stereo Duplex" profile in `pavucontrol` (PulseAudio Volume Control), the microphone simply wouldn't register any input.

### Misleading "Fix" and Why it Failed

A common troubleshooting step for audio issues on Linux, especially with Intel hardware, involves adding `boot.kernelParams = ["snd_intel_dspcfg.dsp_driver=1"];` to the NixOS configuration. While this parameter *can* sometimes resolve "dummy output" issues by forcing the older `snd_hda_intel` driver to be used, it was the root cause of the microphone not working in this case.

**Crucially, this parameter cripples digital microphone support** on modern Intel DSP-based audio hardware like Tiger Lake. It effectively bypasses the necessary Sound Open Firmware (SOF) drivers, which are essential for these newer digital microphones.

### The Solution: Enabling Sound Open Firmware (SOF)

The key to resolving the issue was to properly enable the **Sound Open Firmware (SOF)** stack. SOF is specifically designed for these modern Intel audio controllers and provides the necessary support for digital microphones.

Here are the specific changes made in `configuration.nix`:

#### 1\. Remove the Problematic Kernel Parameter

The most critical step was to **remove or comment out** the line that was forcing the older driver:

```nix
# In your configuration.nix, find and remove or comment out this line:
# boot.kernelParams = ["snd_intel_dspcfg.dsp_driver=1"];
```

#### 2\. Ensure Essential Firmware and Kernel Modules are Loaded

The system needs to be explicitly told to load the correct SOF-related kernel modules and ensure the necessary firmware is available.

```nix
# In your configuration.nix:

sound.enable = true; # Basic sound enabling, ensure this is present and true

hardware.enableAllFirmware = true; # ABSOLUTELY ESSENTIAL for SOF firmware on modern Intel platforms

boot.kernelModules = [
  "snd_sof"             # Sound Open Firmware core module
  "snd_sof_intel_hda_common" # Common Intel HDA SOF module (needed for HDA-Link with SOF)
  "snd_hda_intel"       # Still useful, works in conjunction with SOF
];

# Ensure no other conflicting 'boot.extraModprobeConfig' options are present
# if you were experimenting with 'snd_hda_intel model=...' settings previously.

# Your PipeWire setup (standard and recommended for NixOS):
services.pipewire = {
  enable = true;
  audio.enable = true;
  alsa.enable = true;
  alsa.support32Bit = true;
  pulse.enable = true;
  wireplumber.enable = true; # Ensures WirePlumber session manager is used
};

# Also important: ensure your user is in the 'audio' group for proper permissions:
users.users.yourusername = { # Replace 'yourusername' with your actual username
  isNormalUser = true;
  extraGroups = [ "wheel" "networkmanager" "audio" ]; # Make sure "audio" is included here
  # ... other user settings
};
```

### Steps to Apply and Verify

After making the changes to your `configuration.nix`:

1.  **Rebuild NixOS:**

    ```bash
    sudo nixos-rebuild switch # Or if using flakes: sudo nixos-rebuild switch --flake .#your-flake-name
    ```

2.  **Reboot your laptop:**

    ```bash
    sudo reboot
    ```

3.  **Verify the Microphone with `pavucontrol`:**

      * Open PulseAudio Volume Control (`pavucontrol`) from your application launcher or terminal.
      * Navigate to the **"Configuration"** tab and ensure the appropriate profile (e.g., "Analog Stereo Duplex" or "Pro Audio") is selected for your built-in sound card.
      * Switch to the **"Input Devices"** tab.
      * You should now see your "Internal Microphone" (or similar name like "Digital Microphone Array").
      * Ensure the microphone is **unmuted** and its volume slider is turned up.
      * Speak into the microphone, and the input level meter should now respond, indicating that your microphone is working\!
      * Test in an application (e.g., a voice recorder, a video call in a web browser).

### Conclusion

If you have a newer Intel audio controller (like Tiger Lake-LP) and your microphone isn't working on NixOS (especially if you've previously used `dsp_driver` kernel parameters), enabling the correct Sound Open Firmware (SOF) drivers and ensuring the necessary firmware is loaded is the definitive solution. This approach allows the operating system to correctly interact with the modern digital microphone array.

-----