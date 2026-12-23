# Changelog

## 0.2.0

Connections, ahead of the calendar and tasks in 0.3.0.

- Weather on Today, from a place Home Assistant knows.
- Notifications: each adult chooses their own phone and can send a test.
- iCloud calendars: connect with an app-specific password, and check that everything LifeOS needs works.

New permission: LifeOS can now talk to Home Assistant. Home Assistant offers Apps only one level, which allows everything. LifeOS limits itself to reading weather and calendars, listing phones, sending notifications to a chosen phone and announcing its own tasks.

LifeOS now also connects to iCloud's calendar servers, only after one of you connects an account.

## 0.1.0

The foundation. Replaces the device test page.

- Setup, with one account for each of two adults. Every other Home Assistant login is refused.
- Today, light and dark appearance, and quick find.
- A PIN for money, documents and security settings in the sidebar, for 8 hours on each device.
- Sign-in with a password at LifeOS's own address on your home network, with optional authenticator codes.
- Encrypted nightly backups to a network folder, monthly test restores, a Recovery Kit and guided recovery.

New permission: LifeOS can now reach Home Assistant's shared folder, and uses only the LifeOS folder inside the one you choose.

## 0.0.1

- Test version. Shows what works on each device. Stores nothing.
