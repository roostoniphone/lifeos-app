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

## iCloud calendars

Each of you connects your own. In this version LifeOS only checks that the connection works; events arrive in 0.3.0.

1. **iPhone, Calendar:** choose **Calendars**, **Add Calendar**, and make an empty iCloud calendar called **LifeOS Test**.
2. **account.apple.com, Sign-In and Security, App-Specific Passwords:** make one called LifeOS.
3. **LifeOS from the sidebar, Settings, Calendars:** enter your Apple Account email and that password. Never enter your Apple Account password.
4. **Same page:** choose **Run the check**. It uses only LifeOS Test and removes what it made.

LifeOS keeps the password encrypted and sends it only to iCloud's calendar servers. To cancel it, delete it at account.apple.com. Changing your Apple Account password cancels it too.

## Backups

1. **Home Assistant, Settings, System, Storage:** choose **Add network storage**. Pick a folder on your NAS and set **Usage** to **Share**.
2. **LifeOS, Settings, Backups:** choose that folder.

LifeOS backs up every night at 3:15, encrypted, and keeps 14 days, 8 weeks and 12 months. Once a month it test-restores the newest one. If there has been no good backup for 3 days, both adults see a warning on Today.

Home Assistant's own backups also contain an encrypted copy of LifeOS.

## Restore

**Go back to an earlier day:** LifeOS, Settings, Backups, **Go back to an earlier backup**.

**A new computer, everything is lost, or LifeOS says its data is damaged:**

1. Install Home Assistant and LifeOS, and connect the same network folder.
2. Open LifeOS and choose **Restore from a backup**.
3. Pick a backup and enter the key from your Recovery Kit.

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
