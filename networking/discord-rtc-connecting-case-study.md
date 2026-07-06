# Discord “RTC Connecting” Case Study

## Context
A friend attempted to join a Discord voice call on his Windows PC. When he joined, he appeared in the call visually, but neither of us could hear each other. He texted me from his phone and reported that Discord was stuck on **“RTC Connecting”** in yellow.

This status typically indicates issues related to:
- Discord’s WebRTC connection
- Local network instability
- GPU driver conflicts
- Hardware acceleration problems
- Discord server status

---

## Diagnostic Process

### 1. Initial Restart Attempt
I instructed him to close Discord through **Task Manager** and restart his PC.  
This resolves the issue in most cases by resetting Discord’s WebRTC engine and clearing stuck processes.

After rebooting, the issue persisted.

### 2. Hardware Acceleration Adjustment
I directed him to:
- Open **Settings** in Discord  
- Navigate to **Appearance**  
- Scroll down and **disable Hardware Acceleration**  
- Fully close Discord through Task Manager  
- Relaunch Discord

After performing these steps, he rejoined the call successfully with full audio functionality.

---

## Root Cause
Discord’s **hardware acceleration** was conflicting with his GPU and its drivers.  
This caused WebRTC to fail during the connection handshake, resulting in the persistent **“RTC Connecting”** state.

Hardware acceleration can cause:
- GPU rendering glitches  
- High CPU/GPU usage  
- Crashes  
- Audio subsystem failures  
- WebRTC connection issues  

Disabling it typically resolves RTC‑related problems on systems with unstable or outdated GPU drivers.

---

## Outcome
After disabling hardware acceleration and restarting Discord, the connection issue was fully resolved. He was able to join the call normally, with both audio input and output functioning.

---

## Key Takeaway
Discord’s “RTC Connecting” errors often stem from GPU rendering conflicts caused by hardware acceleration. When standard restarts fail, disabling hardware acceleration is a reliable fix that restores WebRTC stability and resolves call connection issues.
