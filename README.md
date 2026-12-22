# Training dashboard

A training plan built around your sports, races and schedule. Free, no account needed.

### [Build my plan](https://claytonsawyer.github.io/training-dashboard/)

![Sample dashboard](preview.png)

## Run your own copy (optional)

Host it yourself and connect your watch with your own key. About 10 minutes, no coding.

1. **Make two free accounts:** [GitHub](https://github.com/signup) and [Intervals.icu](https://intervals.icu). In Intervals.icu, open **Settings** and connect your watch (not Strava). Tick **Download activities** and **Download wellness data**, then press **Download old data**.
2. **Copy this dashboard:** click **Use this template → Create a new repository**. Name it `training`, keep it **Public**, and create it.
3. **Turn it on:** in your copy, open **Settings → Pages**. Change **Branch** from None to **main** and **Save**. Wait two minutes.
4. **Pick your sports and races:** open `https://YOUR-NAME.github.io/training/` and tap **Build my plan**.
5. **Connect your data:** in Intervals.icu, open **Settings → Developer Settings** and copy your athlete ID and API key. In the dashboard, tap **Add your watch** and paste them in.

On your phone, open the same page, choose **Add to Home Screen** and connect Intervals.icu again. Your setup follows you.

## More, if you want it

<details><summary><b>Add your own activity, or plan several races</b></summary><br>

**Adding your own activity.** At the bottom of Sports, type its name and tap **Add**. Set how long it usually takes and whether it counts as a hard day. Under *What your watch calls it*, put the activity type or title your watch uses, so it gets ticked off on its own.

**Main goal or practice race?** A *main goal* shapes the whole plan: it builds up, eases off before race day, and gives you a recovery week after. A *practice race* just makes that week lighter. You can have several of each; the next main goal is the one you're building toward.

</details>

<details><summary><b>Garmin direct: sleep stages and Body Battery (10 extra minutes)</b></summary><br>

1. **Get a key.** On the Garmin Connect website open **Profile & Account → Settings → Personal API Key → Create Key** (some regions call it Account Settings). Garmin shows it once, so copy it right away. Pick the longest expiry and set a reminder to renew it.
2. **Make up a passphrase.** At least 12 characters; four random words work well. It locks your data, so don't reuse a password.
3. **Save both in your repo.** Go to **Settings → Secrets and variables → Actions → New repository secret** and add:
   - `GARMIN_PERSONAL_API_KEY`: the key
   - `DASH_PASSPHRASE`: the passphrase
4. **Run it once.** Open the **Actions** tab, choose **Garmin pull**, then **Run workflow**. Wait for the green tick.
5. In your dashboard, tap the sliders button, open **You**, choose **Garmin direct** and save. Then enter the passphrase.

It then updates every 4 hours.

*Optional:* to make the dashboard's refresh button pull straight away, create a [fine-grained token](https://github.com/settings/personal-access-tokens/new) limited to this one repo with **Actions: Read and write**, then paste it when you tap refresh.

</details>

<details><summary><b>How the plan works, and where your data lives</b></summary><br>

### How the plan works

- **With a race:** three building weeks, then a lighter one, counted back from race day. Your longest session grows about 8% per building week, starting from what you did last month and never past the time limit you set.
- **Without one:** 8-week blocks that repeat.
- **Each day:** it picks what fits your time, skips hard sessions after poor sleep or low HRV, and never stacks two hard days.
- **Missed a week?** It offers a lighter one instead of piling on.

It's a guide, not a coach or a doctor. If you're new to exercise, have a heart condition or are injured, check with a professional first.

### Where your data lives

- **Your repo is public**, so never type personal details or keys into its files. Setup answers are not stored there.
- **Garmin data** is encrypted before it's saved in the repo. Anyone can download the locked file, so a strong passphrase matters.
- **Your setup and training log** sit in your browser and your own Intervals.icu account. The setup is one line in the notes for 1 January 2020.
- **Your keys** stay on your device, apart from the two Garmin secrets GitHub stores for you.

</details>

<details><summary><b>Fix a problem</b></summary><br>

| You see | Try this |
|---|---|
| Page shows 404 | Check step 3 and wait a few minutes |
| "Didn't accept that ID and key" | Copy both again, including the `i` |
| Garmin "Not connected yet" | Check **Actions** for a red cross and open it for the reason |
| Garmin worked, then stopped | The key probably expired. Make a new one and update the secret. If GitHub paused the schedule, press **Enable workflow** in Actions |
| Passphrase won't work | It must match `DASH_PASSPHRASE` exactly. After changing the secret, run the workflow again |
| A session was read wrong | Tap it on the Plan tab, then **Not right? Change** |
| Sports or races missing on another device | Use **Copy setup code** (Recover tab) |

Using your own domain? Set `REPO_OVERRIDE` near the top of the script in `index.html` to `your-name/your-repo`.

</details>
