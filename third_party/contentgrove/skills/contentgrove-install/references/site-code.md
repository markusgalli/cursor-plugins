# Adding the snippet to a website's code

## Find the right place

1. **Make sure this is the website.** An export, a backup or a build folder is not the source. Don't edit those: say what you found and ask where the site is edited.
2. **Several apps in one repository.** Find the one that serves the page's address, by its routes, its domain settings or its texts. If two could match, ask.
3. **Find what every page shares:** the root layout, the base template or the single HTML file. `placement` and `steps` from `get_tracking_install_instructions` name it for the platform. Don't add the snippet page by page, and don't put it in a component that only some pages use.

## Look for a snippet that is already there

Search the whole repository for `cg-tracker` before you edit, and look for a tag manager or a site plugin that could add the snippet. If `check_tracking_install` returned `tag_manager_containers`, ask whether contentgrove is in that container. Two copies are one too many.

## Add it

- Use the `snippet` unchanged. Don't bundle it, host a copy, or add or remove attributes.
- Follow the project's own habits for other scripts, as long as the snippet stays as it is.
- If the project has a **consent tool**, choose `require_consent` in the instructions instead of building your own switch.
- If the project has a **Content-Security-Policy**, it can block the snippet without any visible error. Look in the headers, the hosting settings and a `meta` tag. Allow the snippet's own host for scripts, and `https://app.contentgrove.io` for connections. Change nothing else in the policy, and add a nonce if the project uses them.

## A website under a path

If the site will run under a path, such as `example.com/offer`, check that its own links and forms lead there. A form that sends visitors to `/booked` opens `example.com/booked`, so the thank-you page is never reached and its event never arrives. Say so and ask before you change it. Correcting the rule of the event doesn't help here.

## Sites that change pages without a full page load

Many modern sites swap the page inside the browser. One snippet in the shared page is enough for them. Don't load it again on each page change.

What needs care is a thank-you page that opens this way. Tell the person about it before the test, and test it exactly the way visitors reach it, not by opening its address directly. The test event decides:

- **It arrives:** nothing more to do.
- **It doesn't arrive:** either open the page with a normal link or redirect, or use an event with `trigger_kind: code`. For that, call `window.contentgrove.track("<code_key>")` in the code that runs once the sale or booking is confirmed, not when the button is clicked. The snippet loads by itself, so the call has to wait until `window.contentgrove` exists.

The trigger of an existing event can't be changed. Create a new event for the call and switch the old one off with `is_active: false`, or the action counts twice.

## After the edit

Run the project's own checks, show the difference, and say what still has to happen before the live website has the code.
