# Logging in / Creating an Account

Note: In 2025 we launched the new website and CFP tool. Existing accounts from the old CFP tool were migrated but you will need to reset your password.

Head to https://www.socallinuxexpo.org/user/
* If you have a CFP account login (resetting password if necessary).
* Create an account if you don't already have one.

Once you are logged in you will be redirected to your profile page (URL https://www.socallinuxexpo.org/user/$YOUR_USER_ID)

If you log in to the wrong account and need to log out, go directly to: https://www.socallinuxexpo.org/user/logout

# Roles
There are 3 roles in the system:
1. Authenticated user (i.e. Speaker)
2. Reviewer
3. Administrator

When logged in on your profile page, if you are a Reviewer you will see Drupal administration links at the top of the page like this:<br>
<img width="615" height="319" alt="drupal header" src="https://github.com/user-attachments/assets/3d520d52-e0d3-4b12-ab1e-7892f12f391a" /><br>
If you do not see the Content link, you do not have the Reviewer role. Email cfp@socallinuxexpo.org with your name and the email used for your login and KC or Ilan will fix your account.

# Getting to the proposals

Go to https://www.socallinuxexpo.org/admin/content/votes

Set the Event filter to `24x` (for 2027) and click Apply to see the current year submissions. You can also filter by Track, etc. 

**Be sure to filter the event to be the current year** (24x as of writing) and click Apply! It is easy to accidentally spend time reviewing old content.

Getting started:
* Start with the Topic(s) you volunteered for on the SCaLE 24x Program gsheet. If you finish those you can review more sessions. More votes yield better opinions and better results. Also, people mis-categorize a lot so you can help catch talks that should be moved to a different Track.
* Sort or filter the talk list by Track and try to review one Topic at a time as the talks will be similar.
* Before digging into individual talks, look over the Track to see if anything sticks out as in the wrong place.

On each talk:
* Choose a number of stars. Remember that 3 stars is the least-valuable vote since it’s neither a vote for nor a vote against. Use it sparingly.<br>
<img width="168" height="115" alt="stars" src="https://github.com/user-attachments/assets/979bb032-4481-47ff-b878-69f883502bdf" /><br>
* Take notes - You can add comments to a talk using the "Add new comment" box. If you know someone is a great speaker, that's useful context too.
* If a talk seems like it should be moved to a different Topic, we have a new "Track Suggestions" feature in the tool where you can suggest moving it to another track. Try it out.
* Pay close attention if there are notes in the Message to Reviewers section as the speaker specifically added that note for your benefit.

# Making the schedule

* After everyone on the Program Committee has had time to vote for individual talks, we will start to solidify the schedule which determines how many slots are available for each track.
* If a submission is exceptionally strong, so strong you think we should accept it early, make a comment indicating why you think so and message `kcb` on slack about it.
* The track leads will fill in the slots to create a proposed schedule for the track (typically 5-7 talks + 2 reserve depending on the days).
* The Program Committee will meet to review the proposed schedules and finalize selection before notifications to speakers.

# Report Issues
The website and CFP tool are all new as of August 2025 so you may encounter bugs or areas for improvement. You can report problems by opening an issue against `scale-drupal`: 
https://github.com/socallinuxexpo/scale-drupal/issues