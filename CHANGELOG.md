# Changelog

## v1.1.2 (2026)

### Fixed
* Bulk status-change action was sending notification emails to all selected requesters even when their request was already in the target status. Notifications now go only to requesters whose status was actually changed. (`Bulk_Action_Handler`, `Prayer_Request_Query::bulk_update_status()`)
* `Request::input()` was returning an empty string instead of the caller's `$default` when a POST or GET key was present but submitted with a blank value. Because all input is pre-sanitized to strings in the constructor, the previous null-coalescing logic never reached `$default` for blank fields.
* `Rest_Api::create_request()` was allocating a redundant `Request` object solely to read the visitor's IP address for reCAPTCHA verification. `REMOTE_ADDR` is now read directly from `$_SERVER`.
* The `intercessor-prayer-form` script was registered with a hardcoded date suffix appended to the version string (`INTERCESSOR_VERSION . '-20260514-form'`), making its browser cache key inconsistent with every other plugin asset. Corrected to use `INTERCESSOR_VERSION` alone.

### Added
* `Request::get_signed_int()` — a signed-integer accessor using `intval()` for input fields that may legitimately carry a negative value. `get_int()` continues to use `absint()` for primary keys and page numbers; its docblock now explicitly states the unsigned-only behaviour.

### Changed
* Docblocks in `Public_Loader::handle_form_submission()` and `Rest_Api::create_request()` updated to reference `Submission_Pipeline::run()` — the actual delegation target since 1.0.1 — and to include the duplicate-subject check in the list of pipeline steps performed.
* Inline comment in `Upgrader` corrected to remove a forward reference to the then-unreleased version `1.1.2`.

### Removed
* `src/Http/Submission_Service.php` — dead class with zero call sites. Both `Public_Loader` and `Rest_Api` have always called `Submission_Pipeline::run()` directly. `Submission_Service` was also missing the duplicate-subject check, making it a silent regression risk if ever wired in.
* `src/Loader.php` — legacy bootstrap singleton superseded by `Plugin.php` in 1.1.0 and no longer referenced anywhere. `Loader` also lacked the `Upgrader::maybe_upgrade()` call introduced in 1.1.1, so accidentally restoring it would have silently broken capability re-sync on in-place upgrades.

---

## v1.1.1 (2026)

### Added
* Redesigned Prayer Requests page for prayer warriors: a read-only list of approved and private requests showing the full message (messages over 100 words collapse behind a "Read full request" dropdown), with "I prayed for this" as the only action.
* Prayer warriors can now record prayers from the admin list.
* Screen Options (items per page and column toggles) on the Prayer Requests and Requesters admin lists.
* "I prayed for this" on the admin Prayer Requests list and request detail view, including private requests; the prayed-for notification email now covers private requests too.
* Content preview beneath each subject in the admin Prayer Requests list, and status buttons that match each request's current status.
* Contextual Help tabs on the Prayer Requests page, with separate content for prayer managers and prayer warriors.
* Upgrade routine that re-syncs roles and capabilities on in-place updates — no deactivate/reactivate needed.

### Changed
* Narrowed the Prayer Warrior role: it no longer has `edit_prayers`, report viewing, or CSV export. Warriors use the new read-only Prayer Requests list instead.
* Prayer warriors no longer see requester email addresses, the names of anonymous requesters, moderation controls, or links to the request and requester detail screens.
* Enforced the `read_private_prayers` capability (previously defined but unused).

### Fixed
* Duplicate "Prayer Requests" menu entry appearing for users who can both moderate and read private requests.
* `Admin_Loader::intercessor_is_admin_page()` returning an undefined variable.
* `Admin_Loader::get_admin_current_screen()` calling a method that does not exist.

---

## v1.1.0 (2026)

### Added
* Single prayer request detail page in admin with notes panel and live prayer count.
* Prayer-level notes with optional private flag — notes are visible only to administrators when marked private.
* Anonymous prayer recording — non-logged-in visitors can now use the Prayer Wall "I prayed for this" button.
* Admins can now add a prayer request from the prayer list page on behalf of themselves or others.

### Changed
* Prayed-count tracking — repeat interactions by the same user or visitor increment a running counter rather than inserting duplicate rows.
* Notification cron job reschedules automatically when the frequency or send time is changed in Settings, without requiring plugin reactivation.
* Internal: centralised settings schema into a dedicated Registry class for consistency across Renderer, Sanitizer, and Settings Exporter.

### Fixed
* Missing class imports in `Admin_Loader` that caused fatal errors when moderating, performing bulk actions, or managing prayer notes.

---

## v1.0.1 (2026)

### Added
* Private prayer request option on the submission form — private requests are visible only to administrators and never appear on the Prayer Wall.
* Duplicate request prevention — blocks resubmission of the same subject line by the same requester.
* Status filter bar on the admin Prayer Requests list (All / Pending / Approved / Rejected / Archived / Private).

### Changed
* Redesigned the Prayer History block — guest login prompt is now a styled card with icon; authenticated view uses a card-per-request layout showing status, date, prayer count, and inline edit/delete actions.

### Fixed
* "Settings saved." notice not appearing after saving settings.
* Double blank lines throughout PHP source files.

---

## v1.0.0 (2026)

* Initial release.
