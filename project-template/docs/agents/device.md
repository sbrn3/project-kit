# Test targets

Document the project's approved targets, launch commands, test fixtures and artifact directory here. The Foreman assigns shared targets to one Inspector at a time. Use synthetic data and keep screenshots, recordings, logs and credentials outside Git.

## Desktop and phone web checks

For an affected layout or interaction on a web app that supports desktop and phone:

1. Open the actual route from the intended checkout with synthetic fixtures. Use a loopback preview or an approved test environment. Record which build, browser or device, and flow you tested.
2. Run the interaction on desktop and at phone width using the project's existing browser automation, such as Playwright. For behavior that depends on the phone's keyboard, touch, browser UI or installed web app, exercise it on the approved phone or emulator. Android Chrome on an Android emulator is one option. Use an iOS target when verifying Safari-specific behavior.
3. Assert the result of the interaction and capture the relevant state. If a full-device capture is needed, take a browser screenshot first, then capture the device display. Open the saved image and verify it shows the intended content and system UI before citing it as evidence. Record any unavailable target or unverified behavior as a gap.

Keep the device check focused on the affected flow. Promote repeatable regressions into the project's existing automation when practical. Follow the project's verification policy for the release gate.
