# The test event didn't arrive

Go through the table from top to bottom. Fix one cause, test again, and stop after two rounds.

First make sure that the test itself was right: the person started from `test_url`, stayed in the same tab, reached the page that triggers the event, and `since` is the `server_time` from before the test.

| Sign | Cause | Fix |
|---|---|---|
| Hint `definition_inactive` | The event is switched off. | Ask whether it should record again, then set `is_active: true` with `update_event_definition`. |
| Hint `collection_stopped` | The workspace records nothing at the moment. | A person solves this in contentgrove. Pass on the tool's own text. |
| `check_tracking_install` answers that the event comes through the API | A website never triggers this event. | Test it in the tool that sends it, or choose the event that belongs to the page. |
| The event was created or changed a few minutes ago | Live pages don't know about it yet. | Wait five minutes, open `test_url` again, repeat the test. |
| The website is under `rejected_websites` in `get_tracking_health`, with `blocked: true` | It isn't one of the workspace's allowed websites. | A person adds it in contentgrove under **Settings → Pixel**. |
| The landing page is `verified`, the thank-you page is not | The code is on the first page only. | Put it where every page shares it. The thank-you page may belong to another tool or address, which needs the code as well. |
| The page's path doesn't match the `url_rules` | The rule describes another page. | Compare it with the path in the address bar, and correct it with `update_event_definition`. |
| Hint `consent_tool_present` | Tracking waits until the visitor accepts. | Test again and accept the cookies. |
| Hint `tag_manager_only` | The code sits in a tag manager. | Check that its container is published and that the tag runs on this page. |
| Hint `client_side_navigation` | The page opened without a full page load. | See "Sites that change pages without a full page load" in [site-code.md](site-code.md). |
| The event arrived, but with `test_mode: false` | The person opened the page without test mode or in a new tab, or the site's contentgrove plugin is too old to keep it. | Start again from `test_url`. For the plugin, look up the version test mode needs with `search_docs`. |
| The test went on to another domain | Test mode stays on one domain. | Open the first page of that domain with `cg_test=1` in its address. |

If nothing fits, say what you ruled out, and look at the browser's own error messages with the person: a blocked script or connection shows up there.
