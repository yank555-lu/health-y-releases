# Health-y user manual

Health-y is a notebook for your health: blood pressure, blood sugar, temperature, weight, blood oxygen and medication with reminders, for one or several people. Everything stays on your phone and in the backup places you choose.

Health-y is not a medical device and gives no medical advice. It only compares your numbers with limits. Talk to your doctor about your values, and in an emergency call 112.

Other languages: [Deutsch](manual.de.md) · [Français](manual.fr.md) · [Lëtzebuergesch](manual.lb.md) · [Italiano](manual.it.md)

## Getting started

### Installing and updating

Health-y is not on the Play Store. Install the APK of the latest version from the [releases page](https://github.com/yank555-lu/health-y-releases/releases/latest). Android asks once whether apps from that source may be installed.

After that, the app updates itself. It looks for a new version when you open it and once a day, and shows one notification per new version. Tap it to open **Settings > Updates & about**, where you download and install it. You can also check there yourself, or switch the daily check off.

### First start

A short tour (7 pages) explains the main things. One page lists what Android has to allow for the reminders, such as notifications and alarms on the whole screen: tap each line that isn't allowed yet. See it again with **Settings > Updates & about > Show the guided tour**.

### The five tabs

| Tab | What for |
| --- | --- |
| Today | Tick off the rounds of the day, enter a new reading, and see what was measured |
| Readings | The latest value of each kind and all earlier ones, and the last 7 days of each medicine |
| Rounds | What you do together at one time of the day, in order |
| Meds | Your medicines, with quantity, rounds and days |
| Settings | Display, people, units, reminders, backups, updates |

## Entering readings

In **Today**, tap **+** and choose what you measured. The numbers start at your last value: turn them, or tap one to type it. The date and time saved are those of the moment you tap **Save**. If you measured earlier, tap them to pick another date or time. **Now** takes you back to the current time. A note is optional.

| Kind | What you can add |
| --- | --- |
| Blood pressure | Upper and lower value, pulse, which arm or wrist |
| Blood sugar | When: fasting, before or after a meal, at bedtime. Measured with: finger, CGM (a sensor) or lab; set the usual one in **Settings > People** |
| Temperature | Where it was measured, for example in the right or left ear |
| Weight | |
| Blood oxygen | The pulse, if you know it |

**Several readings in a row**, for blood pressure or temperature (in both ears, for example): tap **Measured again** and enter the next one. They count as one reading, with their average. For temperature, each one has its own place: the right ear is suggested for the first one, the left ear for the second. In **Settings > Units** you choose the other order, or always the same place (then nothing is suggested for the first one).

**With a Bluetooth blood pressure monitor, thermometer or oximeter**, the numbers come by themselves. See [Measuring devices](#measuring-devices).

**Unusual values:** if a number looks like a typing mistake or the wrong unit, or the time is in the future, Health-y asks **Is this right?** before saving. You can still save it then. What isn't possible at all, such as 377 °C or a lower pressure above the upper one, can't be saved.

**Correcting:** tap a reading to change it, or delete it with the bin.

### Food

With **+ > Food** you note what you ate or drank. The **Meal** (breakfast, lunch, dinner, snack or drink) follows the time of day; pick another if it's wrong. If it's nearly always the same, choose it in **Settings > Units** under **Suggested meal**. Under **What** you write it in your own words, or pick something you entered recently with the arrow. You can also leave it empty.

If you count **carbohydrates**, switch on **Note carbohydrates** in **Settings > Units**. Each meal then has a field for the grams, and Today shows them on the right.

A meal can also be a step of a round: in **Rounds**, tap **Add** and then **Food**. If the next moment has a delay, such as 2 hours after the meal, it counts from the time you really ate.

## The cards in Readings

**Readings** has a card for everything you measure and every medicine you take. Whatever you use for the first time gets its card at the end.

In the small graphs of blood sugar, temperature, weight and blood oxygen, a green stripe behind the line shows the range to be in: your target range for blood sugar, 36.1 to 37.2 °C for temperature (usual for a healthy adult), 95 to 100 % for blood oxygen (usual for healthy lungs), and up to 1 kg above or below your target weight. If you're still far from your target weight, the stripe is left out.

The card of a medicine in a round shows the last 7 days, with the quantity taken under each day: a check mark for taken, ✕ for skipped, a red **?** for missed, an empty circle for still open today, and a small dot when there was nothing to take. If you haven't taken it for a week, the card only says when you last did. For a medicine on demand, the card shows the last 6 months instead, with the total you took in each, and when you last took it. If you prefer the days there too, change it in **Settings > Graphs**. Tap a card for the list of every time you took, skipped or missed it, by month. If it was planned for the day before, say because you took it after midnight, that's noted under it: the card counts it on the day it was planned for. Tap a line there to correct it, or the pencil at the top to change the medicine itself.

What your Garmin watch and scale measure, such as sleep, stress or steps, gets cards too once it's loaded. See [Garmin](#garmin).

**Personalize**, at the end of the page, lets you choose the cards: − takes one off the page, + puts it back, and ≡ is for dragging them into your order. Nothing is deleted by this. Each person has their own cards.

## Graphs

In **Readings**, the card of each kind of reading shows the last days in small: 7 at first, a month for weight. The grey line with the heart, above blood pressure and blood oxygen, is the pulse. Tap a card for the big graph. Under it are the averages, then the lowest and the highest value, and all readings of the time shown. Averages are made of the values as you see them, already rounded. **ø of 8** means the average of 8 values, and the small number behind a blood pressure is the pulse. How much time it shows, and which, stays at the top of the page while you scroll.

- **Time:** 1 week, 1, 3, 6 or 9 months, 1 year, or **All**. The arrows go back in time and forward again. A short time shows every reading; a longer one shows averages, one point per day, per week, or per 4 weeks when it covers several years.
- **With your fingers:** pull two fingers apart to see less time in more detail, or together to see more. Swipe left or right to go through the dates.
- **Details:** tap a point. Or hold your finger on the graph and slide it along.
- **Blood pressure** has one graph for each of the two numbers, on the colors of its levels, and one for the pulse. A tap marks the same reading in all of them.
- **Blood sugar** has two graphs, with a button for each. **Day by day** follows the time; for averages, a bar shows the lowest to the highest value. **By time of day** puts all days over each other from 0:00 to 24:00, one point per reading (or per hour, with its average, when there are very many), so you see at which hours your values are high or low. Below the graph, **Last 14 readings** shows the average of your 14 newest values, and of the morning ones (before 12:00) and later ones among them, whatever time the graph shows.
- **Food** is under the blood sugar graph when it shows a week or less, day by day: as dots, and as cutlery once you zoom in to 3 days. Tap one to see what you ate and how your blood sugar changed: the last value before, up to 3 hours, and the one closest to 2 hours after.
- **Weight** shows your target, **temperature** the line for fever (38 °C), and below the graph also the average of the morning (before 12:00) and of the rest of the day. Each weight and temperature shows the difference to the one before, e.g. ↓ 0.4, also on **Today**.
- **Blood sugar sensor** shows what a FreeStyle Libre noted, once it's [imported](#import-from-libreview): for each day the average, with a bar from the lowest to the highest value. Below it is the curve of the day you tapped, with a point every 5 minutes; for a longer time you choose with **Day** or **Average** whether it's one day, at first the last of the week you tapped, or the average of these days. **My own readings as dots** puts what you noted yourself on the curve, to compare. What you noted under **Food** that day has a line and cutlery at its time: tap the cutlery to see what you ate and how the value changed. Meals less than 45 minutes apart share one cutlery, and a tap shows them all. The highest value of the day, and that of every other clear peak, is written above it, also on the graphs of the pulse and of the Body Battery over the day, but not on the average of several days. Swipe this curve to the right for the day before, to the left for the day after. Tap the date to choose a day on the calendar. The green stripe goes from 70 to 180 mg/dL (3.9 to 10.0 mmol/L), the range that's usual for sensors, unless you set your own. Above it the graph turns orange, then red, and red below it; you can change these [limits](#blood-sugar-sensor). The tiles show how much of the time was in it, below and above. Under them are the **variability** (how much the values go up and down: the standard deviation in percent of the average; up to 36 % is the usual target) and the **GMI**, an estimate of the HbA1c from the average. These values aren't in **Today**, in the list of your readings or in their averages. Two buttons switch the graph: **Day by day** is the one described here. **By time of day** puts all days of the period over each other from 0:00 to 24:00, so you see at which hours your values are high or low. Up to 14 days, each day has a thin line of its own; of more days, a dark stripe holds the middle half of the values and a light one 8 out of 10. The strong line is the average. Tap the graph for the values at that time. Of more than 300 own readings, the dots show the average of each hour.
- **From Garmin** there is one value per day. **Sleep** is a bar per night with the time in each stage (deep, light, REM, awake); below it, two rows of tiles show the averages, the time in bed, the score and the time of each stage. A night belongs to the day it ends on, so the card and the line under the graph name both dates, as they do for HRV. The line across the bars is your target for each night; the time awake, on top, doesn't count for it. **Stress** has the colors of its levels, and tiles for the time in each. For Body Battery and Pulse Ox, a line goes down to the lowest value of the day. Steps, floors and drinking show the target set at Garmin. On the pages of the **Body Battery** and the **Resting pulse**, a second graph shows how the Body Battery or the pulse went over the day. Tap a day, on the graph above or in the list, to see its curve; for a longer time you choose with **Day** or **Average** whether it's one day, at first the last of the week you tapped, or the average of these days. Tap the curve to see the value at that time. Swipe this curve to the right for the day before, to the left for the day after. Tap the date to choose a day on the calendar. The cards show some of it too: a green range for low stress, for your usual HRV, and for a Pulse Ox from 95 %, and a line at the target for sleep, drinking, steps and floors. The card of the **Body Battery** has the latest value in large letters, with its time, and below it the highest and the lowest one of today.
- **Turn the phone sideways** and the graph fills the screen.

In **Settings > Graphs** you set the time for every kind of reading: once for the small graph on the card, once for the large one when you open it. Changes on the graph itself last only until you leave the page. What comes [from Garmin](#garmin) is listed there too, one by one, once you've saved a key and as long as it's ticked in **Settings > Garmin**. The cards of the blood sugar sensor, the pulse and Body Battery can also show the last **24 hours**, value by value up to the newest one.

## Medication and rounds

A **round** is what you take and measure together at one time of the day, such as Morning, always in the same order.

### Setting it up

1. In **Rounds**, tap **Morning, Noon, Evening** to start with the usual three, or **+** for your own.
2. In **Meds**, tap **+** and enter the name, strength and form. With **Add to a round** you choose the round, the moment (such as **First thing** or **Before the meal**) and the quantity. Add it to as many rounds as you need.
3. Choose the **Days**: every day of the round, certain weekdays, or every few days, for example every 2 days from a date. If they aren't the same in each round, tick **Different days for each round**.
4. Back in **Rounds**, tap the pencil of a round to put everything in order and to add what you measure with **Add**. Medicines can be added there too.

The **Rounds** page shows your rounds folded up, with how much is planned in each. Tap one to see what's in it. Medicines that are paused or over aren't listed; with **Show stopped** at the top they are, in grey and without a number.

| In a round | What it does |
| --- | --- |
| Time | When it starts. **Another time at the weekend** sets a second time for Saturday and Sunday, and for public holidays if you like (**Settings > Reminders**) |
| Weekdays | The days the round takes place |
| Reminder | See below |
| Order | Drag ≡ to move something, also to another moment. Held at the edge of the screen, the page scrolls along. Tap it to change its quantity and days: every day, certain weekdays, or every few days. For blood sugar, you also set **When** it is, such as fasting; at first, that follows the moment |
| Moments | Optional: a new round simply lists what you add. **Add moment** splits it up. The usual three rounds start with **First thing**, **Before the meal**, **During the meal** and **After the meal**. With ⋮ you rename, move or remove one; what was in a removed one goes to the moment before, from the first one, to **No moment**. That's always at the top, for things that belong to no moment; without any other, the round is a simple list. **Add moment** takes a name of your own, or one from the list |
| Reminder of a moment | Together with the moment before, or some time after it's done, e.g. 2 hours after the meal. The wait then stands behind its name, such as **(+2 h)** |

Something with a time of its own is simply a round with one thing in it.

Changes to a round count from today on, even when its time has passed: what you add shows in **Today** at once. Past days keep what was planned then.

### Medicines

- **Meds** has three groups: **Active** is what's in a round, **On demand** what isn't in any (with a **Take** button), and **Inactive** what's paused or ended.
- **Not taking it for now** pauses a medicine: it keeps its rounds and quantities, but isn't planned and doesn't remind you, from today on. Take the tick away to go on. Its last day, if it has one, stays the same.
- An extra dose of a medicine that's in a round is noted with **+** in **Today**.
- To note a medicine taken outside a round, tap **+** in **Today**, then **Medication**. Pick what you've taken, and **Add medicine** for another one; the quantity, time and a note can be changed. The list has the same groups as **Meds**, with those on demand first and paused or ended ones last; noting a dose doesn't make them active again.
- **Stock** is what's left. It goes down with each dose. Health-y tells you once when less than a week's worth is left. Leave it empty if you don't want to count.
- **Start date** and **For … days** are for something taken for a limited time. If it isn't taken every day, the number counts the takes instead. If it's in several rounds a day, **On the first day** sets how many you still take that day (always the last ones), and **Count** whether the number means days or takes: 6 takes, twice a day from this evening, end with a morning. The end is shown below. Without a number there's no end; **Stop after today** ends it. After its last day, a medicine moves to **Inactive** and keeps its past.
- Deleting a medicine also removes it from all past days.

### Going through the day

**Today** shows the rounds of the day. The next thing to do is marked "next". Everything that's late is highlighted, and red as "missed" once it's 4 hours late; you can still enter it then. The same goes for a moment with a delay that was never reached, that much later than the one before it. Once you've done that one, the delay counts from there. Change the hours in **Settings > Reminders**. Tap a line to take or enter it. A page opens to confirm it, and then you're back in Today. The time saved is always the moment you confirm, not the planned one, unless you pick another. A blood sugar reading entered from a round already knows whether it's fasting, before or after the meal, as set in the round.

By default Today goes on to the next day at midnight. If your evenings are long, set **New day starts at** in **Settings > Reminders**, to any time up to 06:00: until then Today, the widget and the medicine cards stay on the day before, and what you take, measure or eat after midnight is listed there, with its real time. A round before that time, say at 01:00, is then the last one of the day before, after the one at 23:00, and goes by that day's weekday; its reminder comes on time. Graphs, exports and the list of when you took a medicine keep the dates of the calendar. With a country under **Public holidays** in **Settings > Reminders**, its public holidays count as weekend: rounds and the daily run of Garmin then use their time for the weekend, if they have one. The weekday stays what it is: a round only for Mondays also comes on Easter Monday. These are the holidays of the whole country, not those of single regions; the app knows them for about ten years ahead without going online. Where they depend on the moon, they can be a day off.

Medicines of the same moment of a round are confirmed together. Untick what you haven't taken: it stays open. Tap a quantity to change it just this once, and add a note if you like. **Skip** leaves something out, and **Later** puts the reminder off; Today then shows when it comes back.

What's done shows its value or a check mark (for blood pressure, the small number behind it is the pulse: **125/75 58**), what's skipped a ✕ and what's missed a red **?**. A reading you add with **+** or import ticks off the same measurement of a round if it was made within 3 hours of its planned time, the closest one first. All others are listed below, under **Also measured**. The same goes for food: a lunch you add with **+** ticks off the planned lunch. Once something is done, tap its line for **Change the time** and **Undo**. Hold a measurement to open its large graph, or a medicine to see when you took it. Blood sugar opens the graph of the sensor instead if that has values for the day. A day with skipped things counts as in order.

The circles at the top are the days. Scroll them as far back or ahead as you like, or tap the month (or hold a day) to pick a date. **Today** beside the month brings you back. On past days, the ring shows how much of the plan was done; a complete day is filled in green, and one with something missed in red (what you skipped on purpose doesn't count). Today turns red as soon as something counts as missed, until you enter or skip it. Tap a day to look at it or to fill in what's missing. Days to come show what will be on, and can only be looked at.

### Reminders

| Reminder | What it does |
| --- | --- |
| No reminder | The round only shows in Today |
| Normal | One notification |
| Insistent | Comes back every 5 minutes until you answer, for up to an hour (start setting). Each time it's a new notification, so a watch vibrates again too |
| Alarm | Like Insistent, but rings like an alarm clock and fills the screen, also of a locked phone |

The reminder shows when its step is due: for a moment with a delay, that's its own time, not that of the round. Answer with **Confirm** (ticks off all medicines listed, taken now), **Later** (comes back in 30 minutes; you can change that in **Settings > Reminders**) or **Skip**. If there are only measurements, **Enter** opens the page for the value. Tap the notification to open Today.

In **Settings > Reminders** you change these times, pick sounds, and try each kind out. Insistent reminders and alarms stop after the time you choose, from 30 minutes to 8 hours. With **Never**, they go on until you answer, but for a day at most: by then the next one is due. A test comes after a 10-second countdown, time enough to lock the phone. If Android holds something back, for example notifications, the page says so: tap the line to allow it. On a locked phone, names are hidden unless you switch **Hide names on the lock screen** off. While you're using the phone, an alarm shows as a ringing notification at the top; switch **Alarms always on the whole screen** on to have it fill the screen then too. Android asks to allow Health-y to display over other apps for that. If the switch there is grey, first open Android's page about the app (hold the Health-y icon, then **App info**) and pick **Allow restricted settings** in the menu with the three dots.

Reminders continue by themselves after a restart, an app update or a change of time zone. A reminder that was still showing is there again right away, without a sound.

### Meds for a trip

**Meds for a trip** is a card in **Readings**, and the suitcase at the top of **Meds**. Pick the day you leave and the day you come back: the list shows every medicine you'll need and how much of each, both days included. What you've already ticked off today isn't counted. If you keep the stock of a medicine, the app also says when it won't be enough, taking into account what you'll still use before you leave. Medicines on demand are listed without a quantity, because only you know how much to pack. The card can be removed with **Personalize**.

## Looking back

The **Readings** tab shows the latest value of each kind. Tap one to see all its readings, newest first, and add one with **+**.

## Several people

Add people in **Settings > People**. Each person has a name, a color, their own readings and their own target ranges. **Usual place for blood pressure** (arm or wrist) and **Usual side for blood pressure** are filled in for each new reading. So is **Blood sugar usually measured with**. As soon as there are two, a button with the person's name appears at the top: tap it to switch. When you change a reading, you can also move it to the right person.

Deleting a person also deletes all their readings and medication.

## Target ranges

In **Settings > People**, tap a person and enter the limits you were given, for example by your doctor: for upper and lower blood pressure, for blood sugar, and for blood sugar after a meal. An empty field means no limit.

- **Blood sugar** is compared only with your own limits. **In range** appears only when both limits are set. The range after a meal is used for readings marked "after a meal"; if it's empty, the general one counts. The limits themselves still count as in range.
- **Blood pressure** has three limits for each of the two numbers, which give four levels: **Low** up to and including its limit (≤), **Elevated** and **High** above theirs (>), and **Normal** in between. You can fill in only some of them. Where you leave **Elevated** or **High** empty, the European limits for measuring at home count, shown in grey in the field: elevated from 120/70, high from 135/85. There are none for low values. The worse of the two numbers counts.
- **Weight** can have a target; the Readings tab shows how far away it is.
- **Sleep target** is there with [Garmin](#garmin). **From Garmin** is what it works out for each night, usually from 7 to 9 hours. Or pick a time that's the same for all nights; Garmin's then shows as a small dot on each bar.
- **Temperature** and **blood oxygen** aren't judged.

## Settings

| Setting | What it does |
| --- | --- |
| Display | Theme (light, dark, black), colors from the wallpaper or an accent color of your choice (ready-made, or any with **Custom…**), language, date format, orientation |
| People | People and their target ranges |
| Units | mg/dL or mmol/L, °C or °F, kg or lb. You can switch at any time; readings are converted. Here you also switch on carbohydrates for food and choose the suggested meal |
| Graphs | For every kind of reading, the time the card in Readings shows and the time the large graph opens with, which blood sugar graph comes first, and whether medicines on demand show weekdays or months |
| Reminders | How reminders repeat, what they show, when a new day starts, the country whose public holidays count as weekend, and a test |
| App lock & widget | Who can open the app, what can be changed in it, and what the home screen shows. See below |
| Garmin | Takes over what your Garmin watch and scale measure. See below |
| Blood sugar sensor | Gets the values of a FreeStyle Libre from LibreLinkUp by itself or takes them from a file; limits for their colors. See below |
| Measuring devices | Takes the values straight from blood pressure monitors, thermometers and oximeters with Bluetooth. See below |
| Export | The doctor's report (PDF), or all data as a file for other programs. See below |
| Import & delete | Takes over readings from an Excel file, or deletes them all. See below |
| Backups | See below |
| Updates & about | Update check, notifications, tour, this manual, About |

### App lock and widget

With **Lock the app**, Health-y only opens with your finger, your face or the phone's PIN, as Android asks for them. When you leave the app, it locks again after the time you choose, 1 minute at first. What you were typing is still there after unlocking. The list of recent apps shows no picture of it either (before Android 13, that also means no screenshots). The phone needs a screen lock of its own for this. You're asked once to turn it on, and once to turn it off. Reminders and their buttons keep working without unlocking.

With **Only Today and Readings**, Health-y is in the **locked mode**. It's for a phone where everything is set up and nobody should change it by accident. You can still tick off, enter and correct everything in **Today** and **Readings**, and look up the medicines for a trip, but rounds, the list of medicines and **Personalize** are gone. The rest is behind the padlock at the top right: hold it until it opens, then tap it within 3 seconds. Now the whole app is there, settings included, and the padlock stays open. Tap it to lock again. It also locks by itself: together with the app lock, or without one after 5 minutes away from the app, and always after a restart. A value you're entering stays. When you turn the mode on, the padlock is still open, so you can go on setting things up: tap it to start the mode, or leave it to lock by itself. To turn the locked mode off, open the padlock and go to **Settings**. A tapped notification about a new version still opens the update; those about backups and Garmin only open **Today**. Unlike the app lock, the locked mode asks for no PIN: it protects from accidents, not from other people. If you want it to ask, turn on **Unlock with finger or PIN**, below the modes once one is on. Holding the padlock then asks for your finger, your face or the phone's PIN right away, instead of the tap. The phone needs a screen lock of its own for this. You're asked once to turn it on, and once to turn it off.

The **easy mode** goes further, for someone who isn't at home with apps. It includes the locked mode and shows a single page: what's to do now, in large letters. For medicines there's **All taken**, or **Not all taken** to tick off which ones were; the others stay open, or you choose **Skip the rest**. Before anything is skipped, the page asks once more. Values are typed with large keys, one after the other with **Next**; an impossible number, such as 1132 with a digit too many, is refused. A meal takes one tap on **Eaten**. The next thing follows by itself. What was missed comes first, in red. If you answer that it was taken, eaten or measured, choose between **Just now** and the planned time. **Undo** takes the last answer back for 5 minutes. When there's nothing to do, the page says so, with the time of the next round. **Do it now already** opens that one before its time (**Back** closes it again), and **Already done today** shows the day, with the values you measured. For a blood pressure or a temperature, **Measure again** adds another one, and **Back** drops it again. The easy mode always shows the numbers that were on the device; the average of several is only in the normal pages. To measure something in between, tap **+** at the top and choose what. Made a mistake? In **Already done today**, tap the line. A value can be typed again with **Change**; **Remove** takes it back. What belongs to a round is then open again, and what's listed under **Also measured** is deleted. The page asks first. Medicines on demand can't be entered in the easy mode. For anything else, open the padlock: the whole app shows, and the easy page comes back when it locks.

The **widget** on the home screen comes in four looks: with a ring that shows how much of today is done, as a timeline with all rounds of the day, as the day from top to bottom, or with a large time on your accent color. Each shows the next round of today, what's in it, what was missed and what comes after. As in **Today**, what's late has your accent color behind it, and what was missed is red. The colored line goes as far as the round whose turn it is, once the one before is complete. The day from top to bottom can be as high as the screen: the higher it is, the more rounds show what's in them. Where it's too low for everything, you can scroll it, and it starts at the next round (Android 12 and newer). There, what was measured shows its value, colored by your ranges: green, yellow, red, or blue for too low. What you skipped has a red ✕. Make it larger to see more. Tap it to open **Today**. Add it with **Add to the home screen** and the look you like, or by holding your finger on the home screen. With several people, it shows whose round it is.

With **Say what's in the round** off, the widget shows only the time, the round and how much is open. Turning on the app lock turns this off too; you can turn it back on.

### Export

**Settings > Export** makes a file to save or to share. First choose the **Format**: the doctor's report as a PDF, or the data for other programs. Then choose the person, the **Period** and the **Language**, and tap **Save**, which asks where to put the file, or **Share**, which hands it to another app, such as mail.

The language can be that of whoever gets the file, such as your doctor: it doesn't change that of the app. What you typed yourself, such as the names of medicines, stays as it is. Your notes are only in the file if you tick **Include my notes**, and food only with **Include food**. Each kind of reading has a tick of its own, all on at first, and so has the **Blood sugar sensor**. For medicines there are two: **In rounds**, and **On demand** for what you took without a round. What comes from Garmin has a tick for each kind too, such as **Sleep** or **Stress**. Only what there's something of is listed. For the pulse, the Body Battery and the sensor, the files for other programs also have the average of every hour. The app remembers these choices.

#### Doctor's report (PDF)

The report is about one person. For each kind of reading measured in the period it shows:

- the averages, and the lowest and highest value; for blood pressure also of the morning and after noon, for blood sugar also of each moment, such as fasting
- how many readings are low, in range, elevated or high, and the limits they're compared with
- the graphs; blood sugar also by time of day

The **Blood sugar sensor**, if it's ticked, has two pages of its own, with what doctors know from the reports of LibreView. The first has the time in each range with the usual targets, the average, the GMI, the variability, for how much of the time the sensor was active, and the curve by time of day. The second has the graph day by day, the numbers from night to evening, and a small curve for each of the last 14 days. The targets are left out if you set your own limits. What you include from Garmin comes next: for each kind the average, the lowest and highest value, and the graph. If you include it, what you ate follows, day by day. At the end comes the medication, as far as you ticked it: what's taken, when and how much, and how many of the planned doses were taken in that time.

#### All data

The other formats hold readings, medicines, rounds, doses, and the people with their target ranges, of one person or of **Everyone**. The period is for readings and doses:

| Format | What you get |
| --- | --- |
| Excel, LibreOffice | One file with a sheet for each kind of data. Dates, times and numbers are real ones, so you can sort and calculate |
| CSV | A zip with a file for each kind of data, with commas and a decimal point |
| JSON | One file with everything, for programmers; the names in it are the same in every language |

Values are in the units set in the app.

The files aren't encrypted: anyone who gets one can read it. They also can't be restored; for that, make a backup.

### Import from Excel

**Settings > Import & delete** takes over what you've measured so far from an Excel file (.xlsx) or a CSV file with one row per date and time.

1. Tap **Choose a file**. With several people, first choose whose values they are.
2. Check the **Columns**. They're recognized by their titles; change what's wrong. Calculated columns, such as averages, aren't needed. A **Note** goes to every reading of its row.
3. For blood sugar, you can choose what to note for the values before and after noon, such as **Fasting**. Otherwise nothing is noted. You can also choose what they were measured with.
4. **Found** shows how many values of each kind there are, from when to when, and the lowest and highest. Values that can't be right are left out: tap the red line to see in which rows they are. Rows without a time count as 12:00 and are named too.
5. Tap **Import**. Only now are the readings saved.

You can import the same file again at any time: what's already in the app at the same minute is skipped. So you can correct a value that was left out in Excel and import again.

Units are recognized by the size of the values (mg/dL or mmol/L, °C or °F). The weight is taken in the unit set in the app.

### Delete all readings

On the same page, **Delete all** removes every reading of one person: blood pressure, blood sugar, temperature, weight and blood oxygen. To be sure, you have to type **yes**. Only a backup brings them back. Weights from Garmin are loaded again, as long as that's switched on. Rounds and medicines stay; planned measurements show as open again. The values of a sensor stay; they have a button of their own under **Settings > Blood sugar sensor**.

## Garmin

If you have a Garmin watch or scale, Health-y can take over what they measure and keep it as your own copy, on the phone and in your backups. It only reads, and changes nothing at Garmin.

### The key

You need your own key from Garmin. It's free, and each person needs their own.

1. In **Settings > Garmin**, tap **Make a key at Garmin**. Your browser opens the right page. Sign in there and create a key.
2. Copy the key and paste it into **Key**. Garmin shows it only once.
3. Under **Key valid until**, enter the date Garmin shows, and tap **Save**.

The key is kept encrypted, on this phone and in encrypted backups. It works for a year at most. Health-y reminds you 14 days and 3 days before it ends (7 and 3 days for a key that's valid for a month), and when Garmin no longer accepts it. Make a new one then, and enter it with the pencil: everything loaded so far stays.

### What is loaded

Tick what you want, each kind on its own:

| Kind | What you see |
| --- | --- |
| Sleep | How long you slept, the time in each stage, in bed from when to when, the score, and how much sleep you needed |
| Stress | The average of the day, the highest value, and the time in each level |
| Body Battery | The highest and lowest value, charged and used, and how it went over the day |
| Resting pulse | Also the lowest and highest pulse of the day, and how the pulse went over the day. What you noted under **Food** has a line and cutlery there: tap the cutlery to see what you ate, and the average pulse of the hour before and of the 2 hours after |
| Heart rate variability (HRV) | The average of the night, of 7 days, and your usual range. The green range on the graph follows it, so you see how it changes over time |
| Oxygen in the blood (Pulse Ox) | The average and the lowest value |
| Breathing | Breaths per minute, with the lowest and highest value |
| Drinking | What you entered at Garmin, and your target |
| Steps | Also the distance, active calories and minutes of effort |
| Floors climbed | Also the floors down, and your target |
| Body fat | From a Garmin scale, also water, muscles and bones |
| Weight | From a Garmin scale. It goes to your other weights; one with the same value that day isn't added twice |

There is one value per day. Only the pulse and the Body Battery also have a curve over the day, with a point every 5 and every 15 minutes; Garmin has none for stress. Except for sleep, HRV and the Body Battery, a day is loaded once it's over. Today's Body Battery is also loaded when you open **Readings**, at most every 15 minutes. It's only as new as what your watch last passed on to Garmin Connect. Only what your watch or scale measures can be there. Activities such as runs aren't loaded.

If you take a tick away, that kind is no longer loaded, and it has no card in **Readings** any more. What's already there is kept, and shows again once you tick it.

### When it's loaded

**Get new data every day** does it once a day, at 11:00 at first, so that the night is there. **Another time at the weekend** sets a second time for Saturday and Sunday, for example if you sleep longer then. **Get now** does it at once. The button at the top right of the page of such a value, such as **Sleep**, does the same. If you've got the data yourself that day, the daily run is left out, unless last night's sleep is still missing. The last few days are asked for again each time, as Garmin sometimes corrects them.

Just stepped on the scale? When you enter a weight, also from a round, **Get from Garmin** asks for today's weight at once and fills it in with the time you were weighed. Check it, then tap **Save**. The button is there as long as **Weight** is ticked and Garmin takes your key. If Garmin has nothing from today yet, wait until the scale has sent it to Garmin Connect.

Older data follows bit by bit in the background, from the newest to the oldest, until there is nothing older. That can take a few hours for many years. The curves of the pulse come last and slowly, 8 days every 2 hours, as Garmin has to be asked for each day on its own: a year takes about 4 days.

If Garmin asks for a pause, Health-y waits a little longer than asked. Until then **Get now** is off, and the page says from when it works again.

## Blood sugar sensor

The values of a FreeStyle Libre can come by themselves, over the internet. Health-y signs in to LibreLinkUp for that, where a Libre user shares the values with others. Your Libre app keeps working as before, with its alarms.

1. In the Libre app, invite an account to LibreLinkUp, best a second one of your own with another e-mail address.
2. Install the LibreLinkUp app, create that account there and accept the invitation. The app can be removed afterwards, but if new terms have to be accepted one day, you'll need it again.
3. In **Settings > Blood sugar sensor**, enter the address and the password of that account and tap **Sign in**. If several people share their values with it, choose under **Whose values**.

**Get new values** sets how often that happens in the background, every 4 hours at first. LibreLinkUp only has about the last 12 hours, so that leaves no gap as long as your phone is online now and then. Opening **Readings** gets the newest values too, and on the page of the sensor they come every minute while you look. The latest value, with its time and an arrow that shows whether it's rising or falling, is at the top there and on the card in Readings, there together with the average of the day so far. A value older than 15 minutes isn't shown that way. For older days or a gap, [import the file from LibreView](#import-from-libreview): both go together.

This value has a color: green from 70 to 180 mg/dL (3.9 to 10.0 mmol/L), orange above that, and red below 70 or above 250 mg/dL (13.9 mmol/L). The graphs of the sensor have the same colors behind the line, and the small one on the card the green range. If that one is set to a week, it shows every value; for longer times, the average of each day. These are Abbott's limits, shown in grey under **Colors of the values**. Type your own there if you want others, also without an account. How much of the time was in the range is counted with them too, also for past days.

Abbott, the maker, doesn't offer this access officially: it can stop working one day, and Abbott could block the account. For alarms and decisions, only the Libre app counts. The password is kept encrypted, on this phone and in encrypted backups.

### Import from LibreView

For older days or a gap, take over the file from LibreView on the same page, **Settings > Blood sugar sensor**. This also works without an account at LibreLinkUp. Tap **Open LibreView** to get to [libreview.com](https://www.libreview.com) in your browser; the pen beside it changes its name and address, for example to the page you always need, or to the website of another sensor. Health-y can only read the sensor files of LibreView, though. Sign in, download your glucose data as a CSV file to your phone. Pick it with **Choose a file**. **Found** shows how many days are new. The file always holds everything, so just import the newest one from time to time: only what's new is added, and values that the sensor's app has corrected since are corrected here too. Values from a drop of blood in it are added to your usual blood sugar readings. Insulin, food and notes from LibreView aren't taken over.

**Delete the CGM sensor's values** at the bottom of the page removes all values of the sensor. Your own readings stay.

## Measuring devices

Health-y can take the values straight from blood pressure monitors, thermometers and oximeters with Bluetooth, without another app. It works with devices that follow the Bluetooth standard for blood pressure or temperature; not all do. The Braun ThermoScan 7+ Connect and the oximeter Beurer PO 60 each have a way of their own that Health-y knows too.

1. Turn on location in Android: it's needed to find the device, not to know where you are.
2. Hold the start button of the device until it's ready to pair. Some then show "Pr" or "bt". If it shows a code when connecting, type that on the phone.
3. In **Settings > Measuring devices**, tap **Connect device**, allow nearby devices, and pick your device. You can connect several devices the same way; Health-y waits for those with a tick, the pen gives one another name, such as whose it is, and the bin removes one. If it asks what the device measures, tap the right one: a few say they can do both.

From then on, open the page to enter a blood pressure, a temperature or your blood oxygen, also from a round or in the easy mode, and measure. The values and the time fill in by themselves; check them and tap **Save**. If you measure again while the page is open, the next values go below and count for the average. The screen stays on for 10 minutes meanwhile.

**Thermometers:** many can only be reached for a few seconds after measuring, so open the page first. Health-y also notes where it was measured, if the thermometer says so. If it doesn't, tick with the pen in **Settings > Measuring devices** where it can measure, such as **Mouth** and **Armpit**: a reading with it then only offers those places. If you tick several, choose the **Usual place** too: the reading starts with it.

**Braun ThermoScan 7+ Connect:** from off, hold its power button for about 5 seconds, until the screen is blue and "bt" flashes. When you've picked it, it shows a PIN of 6 digits; type that on the phone. Health-y sets its clock by itself.

**Beurer PO 60:** it sends nothing while it measures, but does as soon as you take your finger out. So open the page, measure, and take your finger out: it shows SYNC, and the oxygen and the pulse come by themselves. If you measure again, the new values replace the ones on the page; the time below the numbers, with seconds, shows which ones they are. If nothing comes, wait until it's off and hold its button for 5 seconds until it shows SYNC again. To connect it, measure once and pick it while it shows SYNC; that only lasts for about 10 seconds. If Android asks for a code, type the 6 digits on its display and take your time: Health-y waits, and if the device goes off meanwhile, just measure once more. Its clock can't be set by hand; if it's wrong, Health-y sets it.

**Medisana TM 750 connect:** set its date and time by hand, so that Health-y can tell that a reading is from now. It says itself whether it was the ear or the forehead.

**It doesn't work?** **Copy connection log** at the bottom of the page puts what the phone and the device said to each other since the app was started on the clipboard, for whoever helps you. It contains the values that were sent.

**Measured without the phone?** Blood pressures you took up to 15 minutes before the last one fill in with it, below each other, up to 5: remove the ones that don't belong there with the bin, or they count for the average. In the easy mode, only the last one counts. All others that the device has stored are left out, even if it sends them along; enter those by hand. If its clock is off by more than 5 minutes, Health-y asks whether the reading was just now (not in the easy mode); set the clock then (Health-y does that itself for the PO 60 and the boso medicus system).

**Which device was it?** Health-y notes it with each reading that comes from a device, and with the weights from Garmin; it's in the list under the graph and in the exports too. When you type a value, choose the **Device** yourself on the reading's page, now or later. For one that has no Bluetooth, such as the monitor at your office, tap **Add without Bluetooth** in **Settings > Measuring devices** and give it a name. If you remove a device, its readings keep the name. On a blood pressure monitor, the pen also sets whether it measures on the **arm** or the **wrist**: new readings with it then say so by themselves, also in the easy mode. The list shows it under the name. Without that, the usual place of the person counts. Left or right always comes from the person, and you can still change it on each reading.

**Good to know:** many devices send a reading to one app only and then delete it. So close the device's own app. After changing the batteries, connect a blood pressure monitor again. The list of devices is in backups, with their names and Bluetooth addresses, but not the connection itself: on a new phone, connect them once more. Health-y then knows them again, or asks whether it's one of the old ones.

## Backups and restore

Each backup is one file with all people, readings, medication and settings. What was loaded from Garmin is in it too, and so are your backup destinations. Encrypted backups also hold the passwords of the destinations, your Garmin key and your LibreLinkUp account.

### Encryption

Backups are encrypted from the start, so choose a password first: **Settings > Backups > Set backup password** (at least 8 characters). **No backup is made until you have.**

**Write the password down somewhere safe.** Without it, nobody can open your backups, not even you. If you change it, older backups keep the password they were made with.

You can switch off **Encrypt backups**. Then anyone who gets a backup file can read your health data. Passwords, the Garmin key and the LibreLinkUp account are left out of open backups.

### Destinations

Add as many as you like with **Add destination**.

| Type | What you enter |
| --- | --- |
| Folder on this phone | Pick a folder (phone, SD card, or a folder another app syncs, e.g. Syncthing) |
| Nextcloud / WebDAV | Server address, user name, an app password (Nextcloud: Settings > Security), optional path (e.g. `/backups/Health-y`) |
| Network share (SMB) | Server name or IP, share, optional path, user name, password, optional domain |
| SFTP server | Server, port (22), optional path, user name, password. The server's fingerprint is trusted the first time and checked afterwards |

**Test connection** checks a destination. Its password is stored encrypted on the phone, and is only in encrypted backups.

### When backups run

- **Daily backup** at a time you pick (default 03:00). It starts on the minute, also while the phone sleeps.
- **Back up after changes**, a few minutes after you change something.
- **Back up now** at any time, to the destinations that take daily backups (to every active one if none does).

Older backups are deleted: by default, the newest 10 daily ones and the newest 5 after changes are kept in each destination.

In a destination you choose which automatic backups go there. For network destinations you also choose the **Connection**: mobile data even when roaming, mobile data but not when roaming (default), or Wi-Fi only. If the connection isn't allowed, the backup waits and runs by itself later.

After every backup, the app fetches the file back and compares it with your data. If everything matches, the destination shows "checked ✓". If not, it says what is wrong.

If an automatic backup still fails after a few tries, a notification says where and why. Tap it to open the backups. It goes away once all of them work again. **Settings** also shows what failed.

### Restoring

**Restore** lists the backups in a destination, or lets you pick **A file…**. The encrypted ones have a lock. For an encrypted backup, the app uses your current password, or asks for the one it was made with. The backup is checked first; then all people, readings, medication and settings are replaced by it. Destinations and Garmin keys that aren't on this phone yet are added; those that are stay as they are. An added destination is switched off, so that two phones don't write to the same place by accident: switch it on when you want it. A folder on the phone has to be chosen again, and a password that wasn't in the backup entered: tap the destination for that.

## Tips

- **Moving to a new phone:** install Health-y, restore the latest backup with **A file…** and your backup password, then switch your destinations on. The Garmin key and the LibreLinkUp account come along too.
- **After a crash:** the next time Health-y starts, it shows what went wrong. Tap **Copy** and send the details along. Nothing is sent by itself.
