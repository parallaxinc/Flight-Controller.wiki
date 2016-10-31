This page will list modified or new features and bug fixes associated with each release. This is not a comprehensive list of features available in any given release.

From v2.0.0 onwards, this project uses [Semantic Versioning](http://semver.org/) for both Firmware and Software.

## Firmware / GroundStation v2.0.1
Second Major Release of the ELEV-8 Firmware and Parallax GroundStation control software. GroundStation v2.0.1 is compatible with all v2.#.# Firmware, and vice-versa, per Semantic Versioning.

### Major Changes to Firmware from v1.0.2
* Implemented Altitude Hold in Assisted flight mode, with built-in altimeter or external PING or Laser Rangefinder sensor
* Added Auto-Manual mode - automatically switches from Stable to Manual when elevator/aileron stick moves beyond 50% normal range
* Implemented RemoteRX and Satellite reciever support
* Idle timeout implemented to auto-disarm after 10 seconds of <10% throttle
* Auto-Disarm on very low throttle - for Spektrum DXe
* Low-voltage alarm now defaults to off
* Miscellaneous bug fixes

### Major Changes to Parallax GroundStation from v1.0.2
* Now available for Mac and Windows (re-built from the ground up in QT for platform cross-compatibility)
* Able to save and load flight controller preferences
* Improved UI works better on Windows 8/10 and high-DPI displays
* Implemented numerous safety features
* Miscellaneous bug fixes
