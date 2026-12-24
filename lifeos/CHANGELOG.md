# Changelog

## 0.4.0

Money, part one: what you have and where it goes. Planning each paycheck follows in 0.5.0.

- Banks through SimpleFIN: balances and transactions, read every 6 hours or when you choose **Check now**. LifeOS can't move money and never sees a bank login.
- Statements: upload CSV, OFX, QFX or PDF files. Look first, then save, and undo if it was wrong.
- Accounts and transactions by hand, for cash or anything else.
- Categories with one tap, and rules that remember them. Split one payment into parts.
- Payments between your own accounts aren't counted as spending.
- An account can be private to one of you.
- HTTPS at the direct address, with a name of your own. Money opens there only over HTTPS.

New permission: LifeOS can read Home Assistant's `ssl` folder, which holds certificates. It only uses the two files you name, and needs them only for HTTPS at the direct address.

LifeOS now also connects to SimpleFIN, only after one of you connects it.

## 0.3.0

Everyday life: calendar, tasks and reminders.

- Calendar: your iCloud calendars, both ways. By week or month, with tasks, birthdays and Home Assistant calendars alongside.
- Tasks, projects and chores that repeat, by when they are due. Tasks can wait for other tasks and have steps.
- Reminders on your phone, once each. A notification opens the thing it is about.
- Today shows the real day: both adults' events, what is due, and what needs attention. Each of you can reorder or hide parts.
- Find anything, or add it by typing, for example "dentist Tuesday 3pm".
- People: birthdays, phone numbers and notes.
- Trash keeps what you throw away for 30 days.
- Home Assistant automations can add, finish and read tasks with a key of their own.
- Download everything as one readable file.

After the update, calendars you connected in 0.2.0 fill in by themselves. They start as yours alone; share them under Settings, Calendars.

No new permissions.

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
