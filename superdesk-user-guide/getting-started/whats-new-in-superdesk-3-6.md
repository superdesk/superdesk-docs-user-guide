---
description: "Superdesk 3.6 brings many smaller improvements to publishing, pictures and media, planning coverages and languages."
---

# What's new in Superdesk 3.6

Superdesk 3.6 is a release of many smaller improvements rather than one big feature. Most of them are in publishing, pictures and media, planning coverages and languages.

A lot of the work is under the surface. You will not see it on screen, but it matters if you run your own Superdesk, so there is a short section for that at the end of this page.

<figure><img src="../../.gitbook/assets/whats-new-in-superdesk-3-6/upload-reading-metadata.png" alt="The Upload media window with three picture files, each showing Reading metadata under its file name" width="999"><figcaption><p>Each file shows its own upload status</p></figcaption></figure>

## Publishing

<figure><img src="../../.gitbook/assets/updates-corrections-kills-and-takedowns/correction-publish-tab.png" alt="The Publish tab of the Send to / Publish panel during a correction, with the Embargo field and the Send correction button" width="361"><figcaption><p>The Publish tab during a correction</p></figcaption></figure>

* **Corrections go through the Publish tab.** While you correct a published item, the **Send to / Publish** button opens the panel on the **Publish** tab with a **Send correction** button, so you can check the embargo and target before you send.
* **Preferred desks come first.** Your preferred desks are listed first in the **Send to** destination list, and the first one is preselected when there is no previous destination.
* **Save and send in one click.** After you fix a validation error, one click on **Save and send** publishes the item. It used to only save it.
* **No duplicate scheduling.** An item that is already scheduled cannot be scheduled or published a second time, and Superdesk tells you so instead of creating a duplicate. Publishing the same item twice at the same time is refused the same way.
* **Processing time in the publish queue.** The **Publish Queue** has a **Processing time** column that shows how long an item took from ingest to transmission, and the item **Info** tab has a **Timing** block. This helps you spot delays in ingest and autopublishing.
* **Seconds in time pickers.** If your administrator has turned it on, the embargo and publish schedule time pickers accept seconds.

<figure><img src="../../.gitbook/assets/whats-new-in-superdesk-3-6/send-to-preferred-desks.png" alt="The Send to tab with the Destination list open, Politics and World listed first as preferred desks" width="496"><figcaption><p>Preferred desks at the top of the destination list</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/defining-publishing-in-superdesk/publish-queue.png" alt="The Publish Queue with the list of transmissions and the Processing time column outlined in red" width="1105"><figcaption><p>The Processing time column in the Publish Queue</p></figcaption></figure>

See [Sending a correction from the Send to and Publish panel](../content-management/updates-corrections-kills-and-takedowns/corrections.md#sending-a-correction-from-the-send-to-and-publish-panel), [Preferred desks](../content-management/sending-scheduling-and-publishing.md#preferred-desks) and [Publish queue, legal archive and content expiry](../administration/defining-publishing-in-superdesk/publish-queue-legal-archive-and-content-expiry.md).

## Pictures and media

<figure><img src="../../.gitbook/assets/edit-media-items/preview-original.png" alt="The preview of a picture item with the Original button above the image" width="1127"><figcaption><p>The Original button in the picture preview</p></figcaption></figure>

* **Clearer uploads.** Each file shows its own progress, then **Reading metadata...** while Superdesk reads the embedded caption, byline and copyright. You can fill in metadata while renditions are still being prepared, and a failed file shows an error so you can remove it and try again.
* **Open the original file.** The picture preview has an **Original** button that opens the full-size file in a new tab.
* **Previews open again.** Picture previews open again from packages, monitoring widgets and inside an article, and the headline always sits at the top of a media preview.
* **Required fields follow the profile.** Required-field checks for pictures follow the picture content profile when you upload, edit several pictures at once or edit a picture inside an article, so custom picture fields no longer cause wrong errors.
* **Renditions keep metadata.** Renditions keep the picture's embedded metadata and orientation, and non-JPEG pictures keep their format.

See [Edit media items](../content-management/creating-and-editing-content-items/edit-media-items.md) and [Opening the original file](../content-management/creating-and-editing-content-items/edit-media-items.md#opening-the-original-file).

## Planning

<figure><img src="../../.gitbook/assets/superdesk-planning-component/edit-coverages-dialog.png" alt="The Add Coverages advanced mode window with one row per coverage type" width="887"><figcaption><p>Edit Coverages opens the coverage window</p></figcaption></figure>

* **Edit Coverages from the list.** **Edit Coverages** in a planning item's action menu opens the coverage window with the existing coverages. You can change the desk, user, language or status, add types or remove coverages without opening the editor. The window has a **Language** selector per coverage that follows the planning profile languages, and you can use it with the keyboard: arrow keys move between rows and the focus is visible.
* **Previews follow the profile.** The preview panel of events, planning items, coverages and assignments uses the same field order and groups as the form, and you can collapse the groups. Linked items show as small cards, and your administrator can give the cards a shorter set of fields.
* **Related planning items unfolded.** Your administrator can have the combined **Events and Planning** list open with related planning items already unfolded.
* **More control over coverages.** Your administrator can stop Superdesk from setting a coverage to **Planned** automatically when a desk is assigned, and can hide **Assignment Priority** and **Coverage Provider**.
* **Fewer privileges needed for assignments.** **Start working**, **Reassign**, **Complete** and **Revert** no longer need the planning item management privilege. **Fulfil Assignment** shows only your own assignments when you do not have the desk assignments privilege.
* **Add to Planning works better.** When you add an article to planning, the fields are pre-filled reliably, the coverage keeps its assignee, and double-clicking a planning item adds the coverage.
* **Saved filters keep your search.** Picking a saved **Events and Planning** filter keeps the search fields you already set.
* **Event dates fixed.** The **Timezone** field is hidden for all-day and To Be Confirmed events, the repeat **Ends on** date is inclusive, and all-day dates no longer shift by a day in some time zones.
* **Exports on time.** Scheduled exports of **Events and Planning** filters run at the scheduled time and not every minute, and **Export as Article** lists all templates you can use and handles up to 1000 items.
* **Coverages in the right language.** When you add coverages from a multilingual event, the slugline, headline and notes are copied in the coverage's language.

See [Editing coverages from the list](../superdesk-planning-component/planning-items-and-coverages.md#editing-coverages-from-the-list), [How profiles shape the preview](../superdesk-planning-component/planning-administration.md#how-profiles-shape-the-preview), [Preview cards](../superdesk-planning-component/planning-administration.md#preview-cards), [Assignments](../superdesk-planning-component/assignments.md) and [Events](../superdesk-planning-component/events.md).

## Writing and editing

* **The cursor stays in view.** In long articles the editor scrolls as you type, so the sticky header and toolbar do not cover the cursor.
* **Full width keeps your changes.** Switching an article to full width and back keeps unsaved changes.
* **Line count and reading time.** Text statistics under fields can show a line count, and your administrator can hide the reading time.
* **Mark for user is back.** **Mark for user**, missing from the authoring actions menu since 3.5, is back, and its dialog opens with the user search ready to type. This needs the Mark for user extension.
* **Author roles set for you.** An item started from an assignment lists you as writer, and an item fetched from ingest lists you as editor.
* **Top bar buttons from the start.** If your administrator has turned on the custom top bar buttons (**To Desk**, **Publish**, **Publish and Continue**, **Send and duplicate**), they appear as soon as you open an item, greyed out until you can use them.

See [Writing and formatting](../content-management/creating-and-editing-content-items/writing-and-formatting.md).

## Search, lists and Personal space

* **A better date picker in search.** The **From** and **To** date filters in search use the newer date picker, which no longer gets cut off.
* **Sent items stay in Sent.** Items you sent from Personal space that were later spiked still show under **Sent**.
* **The desk bell updates at once.** The marked-for-desk bell in the monitoring list clears and updates immediately.
* **Publish from Personal space.** If your newsroom allows publishing from Personal space, the **Publish** action is back in the Personal space action bar.
* **Related content from external providers.** Administrators can limit a **Related content** field to items from external search providers with a new switch in the field settings. See [Metadata and custom fields](../administration/content-configuration/metadata-and-custom-fields.md).

See [Searching content in Superdesk](../workspace-and-search/searching-content-in-superdesk.md).

## Languages

* **Japanese and Serbian.** Superdesk is now available in Japanese and Serbian, and Ukrainian is almost completely translated.
* **Server messages in your language.** Messages that come from the server, such as errors and status messages, and many Planning notifications now appear in your interface language.

See [Interface language](../navigating-superdesk/your-profile-and-preferences.md#interface-language).

## Removed

* **Twitter and Wufoo ingest.** The Twitter and Wufoo ingest source types are gone, and existing sources of those types stop working.

See [Ingesting news items and events](../integrations-and-advanced-features/ingesting-news-items-and-events.md).

## If you run Superdesk yourself

Much of the server work in 3.6 moved ingest and the publish queue to asynchronous processing, which is what most of the items below build on.

* **Python 3.12.** Python 3.12 is now the minimum version.
* **A separate media queue.** Media processing runs on a separate queue called `media`, so make sure a worker consumes it.
* **Email sending rewritten.** Email sending was rewritten with the same settings. Test it after you upgrade.
* **Retries for failed transmissions.** Failed transmissions are retried after one minute, then at growing intervals of up to two hours, for a set number of attempts.
* **New commands.** You can restore expired published articles (`archived:unarchive`), reset the expiry for a desk (`archive:set_expiry`) and delete media files from storage (`storage:delete_gridfs_files`).
* **Proxies, subdomains and SAML.** Export download links work behind a proxy and across subdomains, and SAML sign-in works when the API is on its own domain.
* **Content lists on the server.** The server and the Production API have content lists, ordered lists of published content for your website. The screen to manage them arrives in 3.7.

For the full list of changes, see the [Superdesk 3.6 release notes on GitHub](https://github.com/superdesk/superdesk/releases/tag/v3.6).

## What comes next

Superdesk 3.7 is on its way. These features are already described in this guide and marked as available from Superdesk 3.7:

* **Content lists.** A screen to manage content lists. See [Content lists](../integrations-and-advanced-features/content-lists.md).
* **AI providers.** A page to set up AI providers. See [AI providers](../integrations-and-advanced-features/ai-features.md#ai-providers).
* **Coverages on events.** Coverages on an event without a planning item, and **Edit Coverages** on events. See [Coverages on the event](../superdesk-planning-component/events.md#coverages-on-the-event).
* **Exports and stage rules.** Articles exported from Planning trigger the **Moved onto stage Rule**. See [Stages tab](../administration/desk-creation-and-desk-management.md#stages-tab).

This guide describes Superdesk 3.6. Start with [Navigation](../navigating-superdesk/navigation.md).
