---
name: vmpal
description: Do the current task inside a VMPal VM, off the Mac.
disable-model-invocation: true
---

Do installs, builds, and tests in VMPal, not on the Mac.

- Default to an Agent OS VM, but use a full Ubuntu VM if the work needs a desktop.
- Only use an existing VM if I name it.
- Check the Mac's free disk space before creating a VM.
- Move code in and out as Git bundles, not project folders. Ask first if there are uncommitted changes.
- Never copy in credentials.
- Bring work back to a `vm/<task>` branch. Don't touch `main` or push.
- Check all work is back before asking to delete the VM.
