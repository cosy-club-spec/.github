# Cosy Club Specs

Drinks specs, bottle photos and shift checklists for the bar team, as an Obsidian vault on your phone. It updates itself whenever something changes.

Setup takes about 15 minutes, once. You need:

- the email address your invite was sent to
- your phone (iPhone, iPad or Android)
- a web browser (the phone's browser is fine)

---

## 1. Make a GitHub account

1. Go to [github.com/signup](https://github.com/signup).
2. Sign up with **the same email address your invite was sent to**. That's how the invite finds you.
3. Verify your email.

## 2. Accept the invite

Open the invite email from GitHub and tap **Join cosy-club-spec**. If you can't find the email, go to [github.com/orgs/cosy-club-spec/invitation](https://github.com/orgs/cosy-club-spec/invitation) while signed in.

## 3. Make an access token

The app uses a token instead of your password. It can only **read** the specs; it can't change anything.

1. In the browser, go to [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new).
2. Fill it in:
   - **Token name:** `Obsidian`
   - **Resource owner:** `cosy-club-spec` (not your own name)
   - **Expiration:** `No expiration`
   - **Repository access:** *Only select repositories* → `cosy-club`
   - **Permissions:** tap **Add permissions** → **Contents**, and leave Access on `Read-only`. *Metadata* gets added by itself.

   It should look like this. Check the selected repository says **cosy-club-spec/cosy-club**:

   <img src="images/token-settings.png" alt="Token settings: name Obsidian, owner cosy-club-spec, no expiration, only the cosy-club repository, Contents and Metadata read-only" width="400">
3. Tap **Generate token** and **copy it now**. GitHub only shows it once. Paste it into a note on your phone for the next few minutes.

## 4. Install Obsidian and make a vault

Install **Obsidian** (free):

- iPhone / iPad: [App Store](https://apps.apple.com/app/obsidian-connected-notes/id1557175442)
- Android: [Google Play](https://play.google.com/store/apps/details?id=md.obsidian)

It's made by Dynalist Inc. Check that before installing, as there are look-alike apps.

### iPhone / iPad
1. Tap **Create new vault** and call it `Cosy Club`.
2. Leave **Store in iCloud** **off**. iCloud and the sync below fight each other.
3. Tap **Create**. The vault lives in **Files → On My iPhone (or iPad) → Obsidian → Cosy Club**.

### Android
1. When asked where to keep your data, choose **App storage**. It's the simplest: no extra permissions, and nothing else on the phone can touch it.
   - If you'd rather use **Device storage**, make a new, empty folder such as **Internal storage → Documents → Cosy Club**. Don't pick a folder that Google Drive or another sync app backs up.
2. Tap **Create new vault** and call it `Cosy Club`.

## 5. Install the Git plugin

1. Open **Settings** (the cog) → **Community plugins** → **Turn on community plugins**.
2. Tap **Browse**, search for **Git** (by Vinzent), then **Install** and **Enable**.

## 6. Sign the plugin in

1. In **Settings**, scroll to the bottom and tap **Git** (under Community plugins), then **Identity**.
2. **Username on your Git server:** your GitHub username.
3. **Git server password or access token:** create a new secret, name it exactly `cosy-club-token`, and paste your token as its value.

> The name matters: the shared settings look for a secret called `cosy-club-token`.

Once it's saved, delete the token from wherever you pasted it.

## 7. Download the specs

1. Open the command palette: swipe down on a note, or tap the **⋯ / menu** button and choose **Command palette**.
2. Run **Git: Clone an existing remote repo**.
3. Answer the prompts:
   | Prompt | Answer |
   |---|---|
   | Enter remote URL | `https://github.com/cosy-club-spec/cosy-club.git` |
   | Enter directory for clone | **Vault Root** |
   | Does your remote repo contain a `.obsidian` directory at the root? | **YES** |
   | To avoid conflicts, the local `.obsidian` directory needs to be deleted | **DELETE ALL YOUR LOCAL CONFIG AND PLUGINS** (safe: the vault is brand new) |
   | Specify depth of clone | leave empty |
4. Wait for **"Please restart Obsidian"**, then close the app fully (swipe it away) and open it again.

If Obsidian asks whether to trust the plugins, tap **Trust**.

## 8. Finish the Git settings

The Git plugin won't download updates until it has an author name and email. Nothing is ever sent from your phone, so these can be anything.

1. **Settings → Git → Identity**.
2. **Repository author name:** `Staff`
3. **Repository author email:** `staff@example.com`
4. Open the command palette and run **Git: Pull**.

You should now see the **Cosy Club** folder. Tap it to open the home page.

---

## Staying up to date

The vault checks for updates **each time Obsidian starts**. To get the latest specs, close Obsidian fully (swipe it away) and open it again. Switching back to it from another app doesn't count. To check by hand, run **Git: Pull** from the command palette.

## Look, don't change

Your copy is read-only. Changing anything on your phone can block the next update:

- **Notes:** they open in reading mode and there's no edit button, on purpose.
- **Views:** don't change the sort, columns or grouping on the drinks lists. Those changes save straight into the shared files.
- **Settings:** leave Obsidian's settings, theme and plugins as they are.

Spotted a mistake in a spec? Tell the person who invited you.

## Troubleshooting

| Problem | Fix |
|---|---|
| Update failed: "would be overwritten", "conflict" or "merge" error | Something on your phone was changed. Open the command palette, run **Git: CAUTION: Discard all changes**, confirm, then close and reopen Obsidian. This puts every file back to the shared version; you lose nothing you need. |
| Still stuck after discarding | Delete the vault (iPhone: **Files → On My iPhone → Obsidian → Cosy Club**) and repeat steps 4–8. Your token is kept on the phone, so step 3 isn't needed. |
| "Authentication failed" | Your token was mistyped, has expired, or was deleted. Make a new one (step 3), then in **Settings → Git → Identity** update the `cosy-club-token` secret. |
| "Git author name and email are not set" | Do step 8. |
| The clone crashed | Close Obsidian fully, delete the vault, and try steps 7–8 again on Wi-Fi. |
| Folders show as plain folders with no page | **Settings → Community plugins** → make sure **Folder notes** and **Git** are both on. |
| A note opened in editing mode | Close it and open it again; notes open in reading mode. |

## On a computer

Same steps, with two differences: in step 4 make the vault anywhere outside a cloud-synced folder, and in step 6 GitHub may ask you to sign in through the browser instead.
