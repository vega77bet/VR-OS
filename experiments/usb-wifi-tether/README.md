# USB Wi-Fi Tether — feasibility experiment

Goal: iPhone's existing Wi-Fi -> USB cable -> macOS 15 x86_64 Hackintosh, **without using cellular data**.

## Status: design/research only; NOT a functioning tethering app

A GitHub Actions build alone does not give iOS apps permission to route phone traffic. Apple code signing and on-device network extension behavior must be validated, and the Mac side must run on Intel x86_64 (the existing open-source Passthrough project targets Apple Silicon).

### Candidate approaches

- **Passthrough** (MIT, https://github.com/Dweej-Patel/passthrough): already implements an iOS VPN extension, usbmuxd USB link, and Mac tun2socks. Current documented constraints include macOS 14.5+, **Apple Silicon**, and an iOS packet tunnel extension signed by a paid Apple Developer team. A build is not evidence of iPhone or AMD-Hackintosh compatibility.
- **Tether-iOS** (GPLv3+, https://github.com/chrisballinger/Tether-iOS): historical proof-of-concept forwarding an iPhone SOCKS server over USB to a desktop via usbmuxd, but old, foreground-only, and not a whole-system solution.

## Next milestones (validation gates)

1. Determine signing entitlement/provisioning route for an iPhone app that can serve connections from existing Wi-Fi through USB without jailbreak. Build & sideload test on the target iOS release before investing in GUI.
2. Verify iPhone -> Mac USB transport with usbmuxd and a small TCP echo/socket test; do not assume iPhone Wi-Fi is shared by native Personal Hotspot.
3. Build a Mac x86_64 menu bar/client and test per-app SOCKS proxy first, before attempting whole-system packet routing (utun / tun2socks).
4. Test with mobile data **turned off**, iPhone connected to Wi-Fi, and confirm the Mac receives the expected public address and DNS answers. Verify zero cellular usage.
5. Only then package signed builds and document installation / uninstall and permission scope.

## GitHub Actions

usb-tether-validation.yml checks repository documentation and compatibility assumptions. It intentionally **does not produce an IPA/DMG**, because no usable, signed implementation has been built or validated.

## Safety & privacy

Do not commit Apple certificates, provisioning profiles, private keys, device identifiers, or Apple account passwords. Never disable macOS SIP to compensate for an unsigned application. All proxy listeners should bind to localhost by default.
