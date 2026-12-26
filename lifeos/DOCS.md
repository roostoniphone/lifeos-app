# LifeOS

A private household app for two adults. Everything stays on this computer and on the backup folder you choose.

## First setup

1. **Home Assistant, the App's page:** turn on **Show in sidebar** and **Watchdog**, then start LifeOS.
2. **Sidebar, LifeOS:** a Home Assistant administrator sets up the household and becomes its owner.
3. **LifeOS:** choose a 6-digit PIN. Inside Home Assistant it protects money, documents and security settings, and is asked again after 8 hours.
4. **LifeOS, Recovery Kit:** save the key in your password manager and print a copy. **Without it, nobody can open your backups.**
5. **LifeOS, Settings, Backups:** choose the backup folder (see below).

## Let the other adult in

1. **LifeOS, Settings, People and access:** add them under **Add the other adult**.
2. They open LifeOS once with their own Home Assistant login. It says LifeOS isn't available yet.
3. **Same page, Home Assistant logins:** choose their name and link the login.

Any other Home Assistant login is refused until you link it here.

## Open it without Home Assistant

1. **LifeOS, Settings, You:** set a password, one you use nowhere else.
2. **Your local DNS (such as Pi-hole):** point `lifeos.home.arpa` at the Home Assistant computer.
3. **Any browser at home:** open `http://lifeos.home.arpa` and sign in.

This address uses plain HTTP, so other devices on your Wi-Fi could read what is sent. Money stays closed there until you set up [HTTPS at home](#https-at-home). Never forward it through your router. Away from home, use the Home Assistant app.

## HTTPS at home

Optional, but Money only opens at the direct address once this is on. The sidebar needs none of it.

You need a domain you own. LifeOS gets one new name below it, such as `lifeos.example.com`. Your email, website and every other record stay as they are, and nothing is opened to the internet.

The certificate must be renewed by itself every few weeks, which takes a key that can change DNS records. These steps hand only the `lifeos` name to a separate free service, deSEC, so that its key can't touch the rest of your domain.

1. **desec.io, Create Account:** choose **Configure your own domain** and enter `lifeos.example.com`. deSEC then shows its nameservers.
2. **Your domain's DNS page (GoDaddy: Domain Portfolio, your domain, DNS, Add New Record):** add one record of type **NS** for each of those nameservers, with the name `lifeos`. Leave everything else alone. It can take up to 48 hours, usually far less.
3. **desec.io, Token Management:** create a token. Set its maximum unused period to 120 days.
4. **Home Assistant, Settings, Apps:** install **Let's Encrypt**. On its **Configuration** tab:
   - Under **Network**, clear port 80. LifeOS already uses it, and this method doesn't need it.
   - Choose **Edit in YAML** and enter this with your own name, email and token:

     ```yaml
     domains:
       - lifeos.example.com
     email: you@example.com
     certfile: fullchain.pem
     keyfile: privkey.pem
     challenge: dns
     dns:
       provider: dns-desec
       desec_token: YOUR_TOKEN
       dns_multi_nameservers: "1.1.1.1,8.8.8.8"
     ```
   - If you already have a certificate in Home Assistant, give these two files other names.
5. **Same App:** start it. After a minute or two its **Log** tab says the certificate was saved, and it stops.
6. **Your local DNS (such as Pi-hole):** point `lifeos.example.com` at the Home Assistant computer. Keep `lifeos.home.arpa`; it will lead to the new address.
7. **LifeOS's page in Home Assistant, Configuration:** choose **Show unused optional configuration options**. Enter `fullchain.pem` as **Certificate file** and `privkey.pem` as **Private key file**. Under **Network**, enter `443` for HTTPS. Save and restart LifeOS.
8. **Settings, Automations, Create automation, Edit in YAML:** this renews it. Most nights it finds nothing to do.

   ```yaml
   alias: Renew the LifeOS certificate
   triggers:
     - trigger: time
       at: "03:40:00"
   actions:
     - action: hassio.app_start
       data:
         app: core_letsencrypt
   mode: single
   ```
9. **Each phone and computer:** open `https://lifeos.example.com` and sign in once. If LifeOS is on your Home Screen, add it again from there.

LifeOS notices a renewed certificate by itself. If one isn't renewed in time, the owner sees it on Today two weeks before it ends. **Settings, Direct address** shows how things stand.

- **To undo it:** clear **Certificate file** and restart LifeOS. Then delete the NS records and the automation.
- **"Port is already allocated":** another App uses 443. Enter `8443` instead and open `https://lifeos.example.com:8443`.
- **A phone can't find the address:** in its Wi-Fi settings for your home network, turn off **Limit IP Address Tracking**. That feature skips your local DNS.
- **Without deSEC:** the Let's Encrypt App can also use GoDaddy directly. That key can change every record of every domain in your account, email included, so it isn't recommended.

## Weather and notifications

Both come through Home Assistant.

1. **LifeOS, Settings, Weather** (owner): choose the place Today shows.
2. **LifeOS, Settings, Notifications** (each of you): choose your own phone, save, then choose **Send a test notification** and tap it.

Your phone needs the Home Assistant app, with notifications allowed.

A task with a date reminds the person it belongs to at 8:00 that day; a task for anyone reminds both of you. Events only remind you if you ask for it on the event's page, because your iPhone already does. The same page offers a **Morning briefing** and **Hide titles**, which sends "LifeOS reminder" instead of what it is about.

**Money** on the same page: at 8:00 your phone says "Something in Money is due" when a bill you pay yourself is due that day or the next, or "Something in Money needs a look". Choose whether it may name the bill, or say nothing. Amounts are never sent.

## iCloud calendars

Each of you connects your own.

1. **account.apple.com, Sign-In and Security, App-Specific Passwords:** make one called LifeOS.
2. **LifeOS from the sidebar, Settings, Calendars:** enter your Apple Account email and that password. Never enter your Apple Account password.
3. **Same page, Your calendars:** open a calendar to share it with the other adult, to say whose events it holds, or to hide it. New calendars start as yours alone.

Events added in LifeOS appear on your iPhone, and the other way round. LifeOS looks every 5 minutes and whenever you open the calendar.

- **Changed in both places:** LifeOS shows both versions and asks which to keep.
- **Events with guests** can only be changed in Apple's Calendar app, so no invitations go out by accident.
- **Repeating events:** change one date or all of them. Dates you changed or took out stay when the series moves or gets a last date. A different way of repeating starts the series afresh, and LifeOS warns you first. "This and all following" isn't there yet.
- **"Calendar disconnected":** Apple no longer accepts the password. Make a new one and enter it on the same page. Until then LifeOS shows its last copy.

LifeOS keeps the password encrypted and sends it only to iCloud's calendar servers. To cancel it, delete it at account.apple.com. Changing your Apple Account password cancels it too.

If events don't arrive, make an empty iCloud calendar called **LifeOS Test** and run the check at the bottom of the same page. It uses only that calendar and removes what it made.

## Money

LifeOS only reads. It can't move money, and your bank logins never enter it. Money asks for your PIN in the sidebar and opens at the direct address only over [HTTPS](#https-at-home).

**Your banks, through SimpleFIN** (about $15 a year):

1. **beta-bridge.simplefin.org:** sign in and connect your banks there.
2. **Same site:** make a setup token for a new app and name it LifeOS.
3. **LifeOS from the sidebar, Settings, Banks:** paste the token. It works once.
4. **Same page, Found at your banks:** add the accounts you want, and say what kind each is and whether both of you see it. Only you see the others.

LifeOS reads your banks every 6 hours. **Check now** reads them sooner, and the count below it shows how many of the 12 reads in the last 24 hours are used. The first day uses more, because LifeOS also reads your history. Most banks send new figures to SimpleFIN only once a day.

**A bank SimpleFIN doesn't know:** choose **Upload a statement** in Money. CSV and OFX (also QFX) files are the most exact. PDF works when the statement has real text, not a scanned picture. You see every line before anything is saved, LifeOS says whether a PDF adds up, and what is already there isn't added twice. Any upload can be undone on the account's page. The file itself isn't kept.

**By hand:** add an account, then its transactions, or enter the balance now and then.

- **Categories:** choose one in the list, and LifeOS offers to always use it for that name. Rules and categories are under **Categories and rules**.
- **Transfers** between your own accounts, such as paying a card, count as neither income nor spending. If LifeOS isn't sure, it asks.
- **Pending:** purchases are taken off at once. Deposits only count when they have arrived.
- **Private accounts** are left out of every shared number, and the other adult never sees that there is one.
- **"Wants you to sign in again":** do that at SimpleFIN. LifeOS goes on by itself.

### Planning from payday to payday

Choose **Plan until payday** in Money. It asks for your paydays, bills and cushion, and you can stop and go on later.

- **Available until payday** is what is in the accounts you spend from, less card purchases that aren't paid for yet, bills still to come before payday, and your cushion. Tap it to see how it adds up. Money that is only expected or pending is never counted.
- **The line** below it shows what comes in and goes out, day by day.
- **Paychecks:** each bill belongs to the last paycheck before it is due. Move it to another by dragging or with **Paid from** on its page. Plan groceries and other spending, savings, or extra for a card in the same place. After the next payday, close the last one and choose whether what is left comes along.
- **Bills:** add them yourself, or take LifeOS's suggestions from charges that keep coming back. A bill counts as paid when its charge arrives. If LifeOS can't tell, open the bill and choose the charge or **Paid another way**. If you paid only a part, the rest stays to pay. A mistake can be taken back on the same page.
- **Cards:** a purchase lowers what is available on the day you make it, so paying the card doesn't lower it again. Add each card's payment as a bill to have its date in the line. What a card owed before you began is an old balance; plan extra payments for it.
- **Funds** put money aside for something, or for a bill that comes once a year. LifeOS says how much each paycheck should add. It never moves money: you make the transfer. If a bill's fund is kept in savings, Money says how much to move back before the bill is due.
- **What if** compares a change with the plan. Nothing changes until you choose **Apply**.
- **Worth a look** tells you about a higher price, a double charge, a renewal within 14 days, a bill that wasn't charged, a subscription that charges after it ended, and a bank that went quiet.

Bills and paydays also show on Today, in the calendar and in Find, only while Money is unlocked. The plan is shared; only accounts can be private. **Transactions** can be downloaded for a spreadsheet at the bottom of their list.

Keep your current budgeting app until the numbers here have been right for a whole pay cycle.

To cancel, choose **Disconnect SimpleFIN** and delete the connection at SimpleFIN too. Your accounts and transactions stay.

## Documents

**Add:** open **Documents** and choose +, or **Add files** on a task, project, person or contact. On a phone you can take a photo, or pick several from Photos or Files. For papers with several pages, scan them in the iPhone's Files app first (the three dots, **Scan Documents**), which makes one PDF.

**Who sees it:** both of you, unless you tick **Only I see this**. In the sidebar Documents asks for the PIN. At LifeOS's own address it opens once HTTPS is on.

**Find looks inside:** LifeOS reads PDFs, and recognizes the words in scans and photos on your own computer. It recognizes 100 pages for each document at most, and stops at a page with so many large photos that it would take too much memory. Handwriting and blurry photos often can't be read. Dates it finds are only offered, never filled in.

**When something ends:** enter the day under **Ends**. LifeOS makes a task 30 days before, or whenever you choose. When the new one arrives, choose **Add a newer one**: the task is done, and the old one stays below.

**How it is kept:** each file is encrypted before it reaches the disk. The names, notes and the words found in a file are in LifeOS's database, which isn't encrypted on the disk itself, like everything else LifeOS knows. Backups are encrypted as a whole.

## Cars and the house

**Add:** open **Vehicles** or **House** and choose +. A name is enough to start; plate, VIN, serial number, dates and facts such as the tire size can follow at any time under **Change**.

**What it needs:** choose **What is usual** for a list to tick, or **Add what it needs** for something of your own. The intervals on the list are typical ones, so check your manual. Something can come round by date, by miles, or by both, whichever comes first. LifeOS makes a task when it is time. Until you enter when it was last done, dates count from today, and what goes only by miles waits.

**When it was done:** tick the task, or choose **Something was done** on the page. One visit can settle several things. The next time counts from there. Opening a finished task again moves its line in the history to the trash, where it stays for 30 days.

**Mileage:** type it under **Enter the mileage**, or let Home Assistant tell it: on the car's page, open **From Home Assistant** and choose the sensor. LifeOS looks every six hours and keeps one reading a day. If a reading doesn't fit what is known, it is left out and the page says so. If your car also reports its last service, LifeOS asks whether to add it to the history, and which of the things on your list it was. Your own automations in Home Assistant stay as they are.

**A level in percent**, such as the oil life or a furnace filter, can make something due too: tick **Also watch a level in Home Assistant** when you add what it needs.

**Papers with an end:** enter the days for registration, inspection, insurance and warranty. A task comes 30 days before. Choose the line on the page to enter the next date, which also finishes the task.

**Costs** show only while Money is open. Enter them with the work, or open a transaction and choose **What was it for?** A payment and the work it paid for count once when you connect them. A paid invoice and a payment of the same amount for the same thing count once by themselves. A payment from an account only one of you sees isn't counted for the other.

**Photos and manuals** added to a car or appliance open without the PIN. Everything else, such as the title or the insurance card, stays in Documents.

## Pets

**Add:** open **Pets** and choose +. A name and the kind of animal are enough.

**Medicine:** enter how often and at what times. Each dose is a task, and **Given** on the pet's page or the task itself ticks it off, with the time and who gave it. If the other person already gave it, LifeOS says so. A new time counts for the same dose, so today's isn't asked for twice. Enter how much is left and when to buy more, and LifeOS counts down with each dose. LifeOS keeps to what you enter; it doesn't know what is right for your pet, so ask your vet.

**Vaccinations** have the day they were given and the day they end. A task comes 30 days before. **Food or supplies:** enter how long a pack lasts and when you opened it, and a task comes before it runs out.

**Vet visits:** choose **A visit in the calendar** to put one in the calendar. Once it is over, the page offers to add it to the history.

A pet that is no longer there keeps its page and history, and nothing is due anymore.

## Kids

Add a child under **People** with the role Child, and open **Kids**. Each school year, team, class or camp is one activity: when it runs, the day to sign up by, who runs it, what to bring, and what it costs. LifeOS makes a task before the sign-up day. **Next season** starts a new one with the same list.

Only the two of you see these pages. A task about a child or an activity never reaches Home Assistant, neither its events nor an automation key, and the message on your phone says "Something for the kids" without a name. Such a task can't repeat. A repeating chore can, but Home Assistant sees its title, so leave names out of it. The title of a calendar event does appear in its reminder, as with every event.

## Knowledge base

**Write a note:** open **Knowledge base** and choose +, or **Write a note** on a car, appliance, pet, person or project. **Heading**, **List** and **Steps to tick** change the line you are in. Two stars on each side make a word **bold**, and a web address becomes a link. Photos and files are added on the note's page; photos and manuals open there without the PIN.

**Steps** can be ticked on the page itself. **Untick all** starts them again, for something you do each year.

**Changes:** the last 30 versions stay under **Earlier**. If the other person saved while you were writing, LifeOS shows theirs next to yours before anything is replaced.

**No passwords:** LifeOS asks before it saves something that looks like a password, a card or an ID number. A note opens without the PIN, and the database isn't encrypted on the disk itself. Keep those in your password manager, and write down where to find them. Once you take such a text out of a note, its line goes from the versions under **Earlier** as well, and the rest of them stays. Backups made before then still hold it.

**Who sees it:** both of you, unless you tick **Only I see this**. Files you added to a private note are private too.

## Contacts

Under **People**, below your family: relatives, friends, and companies such as your plumber or vet. **Write down a call** keeps what was said, for which project, and can make a task to follow up. Birthdays of contacts appear in the calendar.

Please don't write passwords, or numbers such as a Social Security number, into notes.

## Automations

Optional. Home Assistant can add tasks, finish them and read today's list. Only this part of LifeOS needs YAML.

1. **LifeOS, Settings, Automations** (owner): make a key and copy it. The same page shows LifeOS's address inside Home Assistant.
2. **File editor, `secrets.yaml`:** add this line, with your key after the word Bearer.

   ```yaml
   lifeos_key: "Bearer lifeos_YOUR_KEY"
   ```
3. **File editor, `configuration.yaml`:** add this at the end, with your address in both places. If the file already has `rest_command:`, put the two entries under it instead.

   ```yaml
   rest_command:
     lifeos_add_task:
       url: "http://YOUR-ADDRESS:8080/api/v1/tasks"
       method: post
       content_type: "application/json"
       headers:
         authorization: !secret lifeos_key
       payload: >-
         {{ {'title': title, 'due': due | default(''), 'assignee': assignee | default(''), 'source': source | default('')} | to_json }}
     lifeos_finish_task:
       url: "http://YOUR-ADDRESS:8080/api/v1/tasks/{{ id }}/complete"
       method: post
       headers:
         authorization: !secret lifeos_key
   ```
4. **Home Assistant, Tools (Developer Tools before 2026.8), YAML:** choose **Check configuration**, then **Restart**. Later changes only need **RESTful command** under the reload list.
5. **Settings, Automations, Create automation, Edit in YAML:** paste this and change the sensor.

   ```yaml
   alias: Task when the washing machine is done
   triggers:
     - trigger: state
       entity_id: binary_sensor.washing_machine
       from: "on"
       to: "off"
   actions:
     - action: rest_command.lifeos_add_task
       data:
         title: Move the laundry
         due: today
         source: laundry
   mode: single
   ```

- `due` is empty, `today`, `tomorrow`, `2026-12-31` or `2026-12-31 15:30`.
- `assignee` is a LifeOS user name or first name. Empty means anyone.
- `source` stops doubles: while a task with the same source is open, nothing is added.

**React to LifeOS:** switch on **When a task is due or finished** on the same page. Automations can then use these events. Everyone who can log in to Home Assistant could see those titles; private things are never sent.

```yaml
alias: Say when a task is due
triggers:
  - trigger: event
    event_type: lifeos_task_due        # or lifeos_task_completed
actions:
  - action: notify.persistent_notification
    data:
      message: "{{ trigger.event.data.title }} is due"
mode: queued
```

If a key may have leaked, delete it on that page. It stops working at once. Restoring a backup also ends every key.

## Backups

1. **Home Assistant, Settings, System, Storage:** choose **Add network storage**. Pick a folder on your NAS and set **Usage** to **Share**.
2. **LifeOS, Settings, Backups:** choose that folder.

LifeOS backs up every night at 3:15, encrypted, and keeps 14 days, 8 weeks and 12 months. Once a month it test-restores the newest one. If there has been no good backup for 3 days, both adults see a warning on Today.

Home Assistant's own backups also contain an encrypted copy of LifeOS.

**Take your data with you:** the same page has **Download everything**, one ZIP file for the owner, with accounts, transactions, bills, paydays, contacts, and your files as they were. It isn't encrypted. Use it to read or move your data, not as a backup: LifeOS can't restore from it.

## Restore

**Go back to an earlier day:** LifeOS, Settings, Backups, **Go back to an earlier backup**.

**A new computer, everything is lost, or LifeOS says its data is damaged:**

1. Install Home Assistant and LifeOS, and connect the same network folder.
2. Open LifeOS and choose **Restore from a backup**.
3. Pick a backup and enter the key from your Recovery Kit.

After any restore, calendars, banks and Home Assistant automations stay off until you enter the calendar password again, let the banks go on under Settings, Banks, and make new keys. That way nothing old is sent to your iPhones. Calendar changes you make after the restore are kept, and go out once you reconnect.

If you set up a new household by mistake first, choose the same backup folder. The old backups stay there, marked **different key**, and can still be restored with the old key.

## Update, and undo an update

Leave **Back up before updating** on. To undo an update, restore that backup in **Home Assistant, Settings, System, Backups**, choosing only LifeOS. LifeOS then asks for your recovery key, because Home Assistant's backups never contain it. Changes made since the update are lost.

## Locked out

- **Forgot your PIN:** sign in at `http://lifeos.home.arpa` with your password, then choose a new PIN under Settings, You. If you never set a password, the owner can set one for the other adult; an owner uses the command below.
- **Forgot your password:** LifeOS still opens in the sidebar. The owner can set a new one for the other adult under People and access.
- **The owner forgot their password, or lost the phone with their authenticator codes:** this is the only step that needs a terminal. It needs the *Advanced SSH & Web Terminal* App with protection mode off:
  `docker exec -it $(docker ps -qf name=_lifeos) lifeos reset-password YOUR_USER_NAME`
  It prints a new password and turns authenticator codes off.

## If something is wrong

- **It won't start:** port 80 may be taken. Under **Configuration, Network**, change 80 to 8088 and open `http://lifeos.home.arpa:8088`.
- **"The backup folder isn't connected":** check the network storage in Home Assistant. LifeOS tries again every hour.
- **Anything else:** the App's **Log** tab. It never contains names, passwords or what you typed.
