Documenting the process (as of SCaLE 24x) for setting up the website and planning docs for a new year of the conference. Mostly for reference what I (KC) currently do as chair of the Program Committee to get to where we can kick off the CfP.

### File Templates

1. (Ilan) create a `24x` folder in the `scale-planning` google drive
2. create a `Program Committee 24x` folder under `24x`
3. copy over useful files from the previous year (23x) i.e. the program spreadsheet, visa invitation letter template, etc - we should probably have a proper template folder to copy from where it's useful and some automation to update things for a new scale
4. update text for the new scale (24x), dates, etc

### People and Plan
1. go through the Committee list and figure out who is still participating. Make sure people participating are on the mailing list and slack. Prune those who aren't participating any longer.
2. meet with the Committee and figure out the topics we want to have in the CfP this year. Figure out who the track leads are.
3. Figure out the important dates
    * CFP open and submission deadline. The CFP open becomes your deadline to finish the setup described here and get the thing live.
    * Notifications should be no later than December 1 so people can make travel arrangements before the budget for the new year starts.
4. start a google doc for the CfP text and get folks to contribute until we have what we need.
 

### Site Setup
You need admin level access to SCaLE Drupal for this stuff.
1. (Ilan) create the basic 24x site (https://www.socallinuxexpo.org/scale/24x/)
2. CfP page
    * Create the CfP page as a "basic page" in drupal content speak (https://www.socallinuxexpo.org/node/add/page)
    * Manually add the proper URL Alias (/scale/24x/cfp)
3. Tracks
    * The tracks that will be used for submitting in the CfP need to exist and be marked "Active Track" in the session track taxonomy (https://www.socallinuxexpo.org/admin/structure/taxonomy/manage/session_track/overview).
    * Add any new tracks needed. 
    * De-activate any tracks from previous years that are no longer needed. 
    * To see Active/Inactive tracks, look at the Session Track drop-down on the Propose Session page (https://www.socallinuxexpo.org/node/add/session)
4. Registration - (Lei) will need to get the reg site (https://register.socallinuxexpo.org/) up and ready for the new year. This should be done now so event pages can link to it.
4. Event pages
    * Some Co-Located Events want an Event Page to publish additional information beyond what is in the CfP text and for direct-linking so we need to create these as appropriate. An organizer of the event should provide the text and logo to use.
    * Create the pages using the "Special Event" drupal content type (https://www.socallinuxexpo.org/node/add/special_event).
    * Sponsors can get added later, typically by Ilan when Sponsorships actually get committed.
    * Examples: [BoF Sessions](https://www.socallinuxexpo.org/scale/24x/special-event/birds-feather-sessions), [PostgreSQL@SCaLE](https://www.socallinuxexpo.org/scale/24x/special-event/postgresqlscale), [Cloud Native Days](https://www.socallinuxexpo.org/scale/24x/special-event/cloud-native-days-la)
    * Coordinate with event organizers if they have their own site e.g. https://cloudnativedays.org/ creates a link for their event that links to their event page so they need the event page URL to exist. Another example DevOpsDay LA created https://devopsdays.org/events/2027-los-angeles/welcome/
5. Venue page
    * Stub the venue page (can copy from a previous year) as a "basic page" like the CfP (https://www.socallinuxexpo.org/node/add/page). e.g. https://www.socallinuxexpo.org/scale/24x/venue
    * Ilan can add the hotel details when available. 
6. Top bar links
    * The top bar links on the site are the main way we make sections visible to visitors so we need to add links for all the content we just created.
    * Work with Ilan to setup the top bar links. (https://www.socallinuxexpo.org/admin/structure/menu/manage/24x-menu?destination=/node/28003)
    * Call for Presentations links to the CfP page directly (https://www.socallinuxexpo.org/scale/24x/cfp) and also has a dropdown menu with direct links for Propose a Session (https://www.socallinuxexpo.org/node/add/session) and Speaker Login (https://www.socallinuxexpo.org/user/)
    * Venue links to the Venue page, duh (https://www.socallinuxexpo.org/scale/24x/venue)
    * Co-Located Events we don't have a landing page for but the drop-down menu should list all the Special Event pages we created.
    * Some Co-Located Events that have their own site (e.g. DevOpsDay LA) will not have a Special Event page but instead will use the drop-down to link directly to their own site (e.g. https://devopsdays.org/events/2027-los-angeles/welcome/). This is even better for me because they can edit their own page rather than asking me. However, make sure they link back to the SCaLE site, especially to registration for ticket sales and that they don't post anything really dumb.
7. Social Media Events
    * You need social media access for this. KC has Facebook access but not LinkedIn or other social media. Ideally the PR folks would do this but they generally haven't.
    * Hopefully Josh Andler already provided graphics for the new year/theme to use.
    * Create a new Facebook event for 24x (https://www.facebook.com/events/2151397548761767/)
    * Update the cover photo on the Scale Facebook page for 24x (https://www.facebook.com/socallinuxexpo)
    * (Ilan) create a new LinkedIn event for 24x (https://www.linkedin.com/events/scale24x7489505762394812417/)
    * Update the footer images on the site to link to the new events (https://www.socallinuxexpo.org/admin/content/block/1?destination=/node/28004)
    * (PhilD) needs to create the new Guidebook link for 24x and subsequently the site footer will need to be updated with that as well.
8. Other basic pages
    * There are several important pages currently per-event so you need to create new ones for 24x (basic page content type). Copying from the previous page is fine for a start.
    * About SCaLE - copypasta
        * https://www.socallinuxexpo.org/scale/24x/about-scale
    * Code of Conduct - Check with the SCALE Emergency Response Team if any updates are needed.
        * https://www.socallinuxexpo.org/scale/24x/code-conduct
    * Contact Us - see https://github.com/socallinuxexpo/scale-drupal/issues/291
        * https://www.socallinuxexpo.org/scale/24x/contact-us
    * Policies - copypasta. currently has a copy of the speaker agreement that also lives at `scale-drupal/blob/master/httpdocs/sites/all/modules/custom/features/scale_speaker/scale_speaker.features.field_instance.inc` which is unfortunate. See https://github.com/socallinuxexpo/scale-drupal/issues/290
        * https://www.socallinuxexpo.org/scale/24x/policies