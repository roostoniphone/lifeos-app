# Changelog

## 0.8.0

Pets, kids and the knowledge base.

- **Pets**: medicine at set times with one tap for a dose, and who gave it. Vaccinations, food and supplies, grooming, vet visits, papers and costs on one page for each pet.
- LifeOS makes a task before a medicine or the food runs out, and 30 days before a vaccination ends.
- **Kids**: school, sports, lessons and camps for each child, with the sign-up day, what to bring, who runs it and what it costs. **Next season** takes the list along.
- Only the two adults see these pages. A task about a child is never passed on to Home Assistant, and the message on your phone says only "Something for the kids".
- **Knowledge base**: paint colors, sizes, how to shut the water off, where things are. With steps to tick, tags, photos and files, and a link to the car, appliance or person it is about.
- What a note said before stays under **Earlier** and can be brought back. If you both change a note at once, nobody's text is lost.
- A note that looks as if it holds a password, a card or an ID number asks first, and suggests your password manager.
- An event in the calendar can be about a pet or an activity. LifeOS keeps that to itself; iCloud never gets it.
- Find looks in pets, activities and notes. The download of everything has them too.

No new permissions.

## 0.7.0

Cars and the house.

- **Vehicles**: one page for each car with what it needs, what was done, its mileage, papers and photos, and what it costs.
- **House**: the same for appliances, the furnace, the roof and whatever else you look after, by place or by kind.
- What comes round can go by date, by miles, by a level that Home Assistant knows, or by whichever comes first. A list of what is usual helps you start; nothing on it is chosen for you.
- Mileage from Home Assistant, if you choose the sensor. A service your car reports is offered for the history, never added by itself.
- Registration, inspection, insurance and warranties: a task 30 days before each one ends.
- **The year ahead**: everything cars and the house need until next year, and about what it will cost.
- Estimates and invoices, budgets for projects, and a page of work for each company.
- **What was it for?** on a transaction: a car, an appliance, a person or a project. Costs only show while Money is open.
- Photos and manuals kept with a car or appliance open without the PIN. All other documents still need it.
- Tasks and reminders say which car they are about.
- Fixed: an upload that was under way when the PIN ran out had to be started again.
- Fixed: More still said "Coming in Phase 4" next to Documents.

No new permissions. LifeOS only reads Home Assistant's sensors and changes nothing there.

## 0.6.0

Documents and contacts.

- **Documents**: photos, PDFs and any other file up to 50 MB, from the camera, your photos or Files. They need the PIN in the sidebar, and HTTPS at LifeOS's own address, like Money.
- Every file is encrypted before it reaches the disk, and is part of your backups.
- Find looks inside PDFs, and inside scans and photos too. The words are read on your own computer.
- PDFs and photos open inside LifeOS. Any file can be downloaded, and shared from a phone.
- A document can end. LifeOS makes the task to renew it, 30 days before or whenever you choose, and keeps earlier editions.
- **Contacts**: family, friends and companies, with numbers, addresses, what you talked about, and a task to follow up.
- Files on tasks, projects, people and contacts.
- **Download everything** is now a ZIP with your files in it.

No new permissions. The first backup after the update takes longer once you have added files.

## 0.5.0

Money, part two: from payday to payday.

- **Available until payday** in one sentence, with the sum one tap away and a line of what comes in and goes out.
- Paydays: weekly, every two weeks, twice a month or monthly, moved for weekends and bank holidays.
- Bills, subscriptions and card payments, with suggestions from your transactions. Charges are recognized when they arrive.
- Paychecks: which one pays what, planned spending, savings, and closing one when it is over.
- Funds for things you save up for.
- **What if**: see what a change does before you make it.
- **Worth a look**: higher prices, double charges, renewals, bills that weren't charged.
- Bills and paydays on Today, in the calendar and in Find, only while Money is unlocked.
- A notification at 8:00 when something is due. It says no amounts, and names the bill only if you want that.
- Transactions as a CSV file for a spreadsheet.
- The calendar opens faster.
- Fixed: the other adult could tell from a transfer that a private account exists. Its name and balance were never shown.
- Fixed: steps that an automation adds at the same moment keep their order.

No new permissions.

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
