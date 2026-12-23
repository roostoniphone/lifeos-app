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

This address uses plain HTTP, so other devices on your Wi-Fi could read what is sent. Never forward it through your router. Away from home, use the Home Assistant app.

## Weather and notifications

Both come through Home Assistant.

1. **LifeOS, Settings, Weather** (owner): choose the place Today shows.
2. **LifeOS, Settings, Notifications** (each of you): choose your own phone, save, then choose **Send a test notification** and tap it.

Your phone needs the Home Assistant app, with notifications allowed.

A task with a date reminds the person it belongs to at 8:00 that day; a task for anyone reminds both of you. Events only remind you if you ask for it on the event's page, because your iPhone already does. The same page offers a **Morning briefing** and **Hide titles**, which sends "LifeOS reminder" instead of what it is about.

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

**Take your data with you:** the same page has **Download everything**, one readable file for the owner. It isn't encrypted. Use it to read or move your data, not as a backup: LifeOS can't restore from it.

## Restore

**Go back to an earlier day:** LifeOS, Settings, Backups, **Go back to an earlier backup**.

**A new computer, everything is lost, or LifeOS says its data is damaged:**

1. Install Home Assistant and LifeOS, and connect the same network folder.
2. Open LifeOS and choose **Restore from a backup**.
3. Pick a backup and enter the key from your Recovery Kit.

After any restore, calendars and Home Assistant automations stay off until you enter the calendar password again and make new keys. That way nothing old is sent to your iPhones. Calendar changes you make after the restore are kept, and go out once you reconnect.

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
