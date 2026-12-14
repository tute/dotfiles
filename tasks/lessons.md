# Lessons

- Don't tell the user to reboot when commands can apply the change live. For a new kernel module: stop the services that hold the device, `modprobe -r`, `modprobe`, restart the services. Mention a reboot only if that fails.
