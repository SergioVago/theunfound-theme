# Notas ao revisor da ATN ("Notes for Reviewers")

Cole a versão **en-US** — os revisores da ATN são internacionais. A versão pt-BR está
abaixo, caso prefira.

**Antes de colar:** confirme que `https://github.com/SergioVago/theunfound-theme` já existe e está
público, e que a tag `v0.4.4` existe e está pública.

Os nomes de arquivo, contagens de linha e números de linha abaixo foram **re-derivados do
código da 0.4.4** neste worktree (`wc -l`, `grep -n`), nas duas metades (en-US e pt-BR),
depois da última mudança em `addon/` (o `implementation.js` tem 778 linhas). As medições
históricas (o relatório do validador da ATN na 0.4.0, os 208 sítios de aninhamento e as
330 regras da 0.4.1, os 7.408 elementos, e as 293 regras e 920 declarações medidas para a
0.4.3) vêm com a versão em que foram feitas e não são re-derivadas. Se mexer no código
antes de submeter, re-derive de novo: divergência entre nota e código custa uma rodada de
revisão.

---

## EN-US (para colar)

```
Hello, and thank you for reviewing.

theUnfound Theme 0.4.4 is a pure appearance add-on: it restyles Thunderbird's own windows
and adds no features, no accounts, no network code. Full source, including this exact
version, is public at https://github.com/SergioVago/theunfound-theme (tag v0.4.4). The .xpi
is a plain zip of the addon/ directory produced by scripts/build.sh, plus the full MPL 2.0
LICENSE text at the package root — nothing is minified, bundled, generated or obfuscated,
so the files in the .xpi are byte-for-byte the files in the repository.

This is a first submission under a new add-on ID (theme@theunfound.com.br), so there is no
existing installed base: nobody receives this version as an update, and there is no
migration path to test.

What 0.4.4 changes since 0.4.3: manifest.json gets version 0.4.4, and one CSS rule fixes
the height of the expanded attachment list (below). strict_max_version stays "161.*" (see
6): 0.4.4 adds no Thunderbird version. No JavaScript changed, there are no new
permissions, no network access and no new APIs. The fix is CSS under :root[unf-ui], so it
only reaches the add-on's own documents.

The attachment-list fix, addon/skin/aboutMessage.css ("Corpo e anexos" section). Opening
the attachment list in the message reader cut the last row of attachments: only the top
10px of a 25px row showed. Thunderbird's msgHdrView.js (Bug 1896280, from Thunderbird 142
on; the code of toggleAttachmentList() and displayAttachmentsForExpandedView() and the
#attachmentView rules of messageHeader.css are byte-identical in 158.0, 159.0, 160.0 and
161.0; the rest of msgHdrView.js and messageHeader.css does change between some of them,
msgHdrView.js in 160.0 and 161.0 and messageHeader.css in 160.0), in
toggleAttachmentList(true), sets on #attachmentView the custom property --preferred-height
to attachmentList.scrollHeight + attachmentBar.scrollHeight + 2 + "px", and its
messageHeader.css caps the expanded view with #attachmentView.list-expanded {
max-block-size: min(var(--preferred-height), 25%) } under overflow: hidden (in the stock
layout that "+ 2" equals the two 1px border-block-start borders of #attachmentView and
#attachmentList, although Thunderbird's comment attributes it to the item's margin). The
add-on styles #attachmentBar as a card with margin: 6px 12px 10px and a 1px border;
scrollHeight counts neither, so the view was capped 18px short (6 + 10 + 1 + 1) and
#attachmentList, which absorbs the shortfall, showed only the top 10px of a 25px row. It
is not a 161 regression: the add-on has had it since 0.4.0 (commit b72144b, the bar
margin), on every supported Thunderbird from 142 up. ESR 140 sizes the view differently
(an attribute height, no .list-expanded class, no --preferred-height) and was not affected
by this cap.

The change: the bar's block margins and border width are now three custom properties on
:root[unf-ui] #attachmentView (--unf-attachbar-margin-block-start 6px,
--unf-attachbar-margin-block-end 10px, --unf-attachbar-border-width 1px), which
#attachmentBar reads in its margin and border (same computed values as before: margin 6px
12px 10px 12px, border 1px), and one new rule, :root[unf-ui] #attachmentView.list-expanded
{ max-block-size: min(calc(var(--preferred-height) +
var(--unf-attachbar-margin-block-start) + var(--unf-attachbar-margin-block-end) + 2 *
var(--unf-attachbar-border-width)), 25%) }. It outranks Thunderbird's rule (specificity
1,3,0 against 1,1,0) and also loads after it, so it wins; it keeps Thunderbird's own 25%
cap. On ESR 140 the rule is inert by construction: that Thunderbird has no .list-expanded
class and no --preferred-height, so the selector never matches and the declaration never
applies (not run there). The stylesheets go from 293 rules and 920 declarations to 294 and
924: +1 rule (the .list-expanded one) and +4 declarations (the three custom properties and
max-block-size); the margin and border of #attachmentBar are rewritten to read the
properties, and compute to what they did.

Verified on Thunderbird 161.0 (Linux, the Fedora package 161.0-1.fc44, BuildID
20261126092129) in an isolated profile. With 4 attachments at 1440x900 the expanded view
went from 65px (needed 83, deficit 18) to 83px (deficit 0), the whole row visible; the
same with 4 attachments at window heights of 600 and 1400px; with 1 attachment at 900 it
also went from 65 to 83px. At 1440x360 the cap binds (73.25px, between the old 65 and the
83 needed), so the view fills to the cap and the list scrolls the last row fully into
view. With 30 attachments the view stays at Thunderbird's 25% cap (208.25px at 1440x900,
133.25px at 1440x600) and the list scrolls to the last item, as before. With the add-on
disabled the view is Thunderbird's stock one. The collapsed height (51px) is unchanged,
and the splitter drag behaves as in Thunderbird without the add-on. Also checked: the list
toggled by the chevron, by a click on the bar, by Enter and by Space on the bar, repeated
toggles, switching between messages and mailnews.attachments.display.start_expanded; and
the dark scheme with 4 attachments. Then I built the .xpi with scripts/build.sh (20 files:
addon/ plus LICENSE, byte-for-byte the source), installed it permanently into a fresh
profile under strict compatibility, and repeated the 4-attachment case at 1440x900, before
and after a restart (view 83px, deficit 0 both times). Before the restart every document
was decorated (main window, about:3pane, about:message, the stand-alone message window,
compose); after it, the main window, about:3pane and about:message were checked and
decorated. The console holds nothing from the add-on, also after disabling and re-enabling
it, and the rule comes from aboutMessage.css inside the installed .xpi. Parsed by
Thunderbird 161 (the seven stylesheets through their real resource:// URL and, separately,
through replaceSync), 294 rules and 924 declarations are kept and none is dropped.

Not exercised: Thunderbird 158, 159 and 160 (their sizing code is the same as 161's, byte
for byte, compared at the release tags, so the same fix should apply there, but I did not
run this fix on them), ESR 140 (where the rule is inert by construction), HiDPI and zoom.
addons-linter was not run on 0.4.4.

What 0.4.3 changed since 0.4.2 (all still in this version, except the version number):
manifest.json got version 0.4.3 and strict_max_version "161.*" (was "159.*", see 6), after
a check of the add-on on Thunderbird 161.0 that found the splitter hold of 0.4.2 working
unchanged there (see 2 and 6). sidebarDecorator.js and sidebar.css changed in comments
only: they now cover Thunderbird 159 to 161 and name pane-splitter.mjs, the module that
replaced pane-splitter.js in 160.

Besides those, three source changes in 0.4.3. No new permissions, no network access, no new
APIs. (b) and (c) are CSS rules under :root[unf-ui], so they only reach the add-on's own
documents. (a) is JavaScript, and it is the only one that reaches a document the add-on
does not style, where it writes the "content" of one <meta> element (plus, as before
0.4.3, the window's prefersColorSchemeOverride when it is a top-level window).

(a) addon/experiments/unfoundTheme/implementation.js. In Thunderbird 161 the host's
LightweightThemeConsumer writes the theme's colour scheme into <meta id="color-scheme-meta"
name="color-scheme"> in every themed document, that is, every system-principal document
whose root has the "lightweightthemes" attribute (about 80 chrome documents in the 161
sources). A single-scheme meta overrides the BrowsingContext prefersColorSchemeOverride
that the add-on already sets for the Light/Dark option, so the option had no effect under a
light or dark theme (built-in or third-party), or under the System theme on a dark desktop.
When the option is Light or Dark, the add-on now sets "content" on that meta element in the
documents it styles (messenger, message window, compose, about:3pane, about:message; not
the message-body document) and in every other themed chrome document it sees: Account
Central, the Contacts sidebar, the Address Book tab, dialogs. In the second kind the
injector adds no stylesheet, no unf-* attribute and no script, and keeps only a weak
reference to the document (trackThemedDocument). The content-type <browser> of a tab, such
as the Address Book tab (about:addressbook), starts its own browsing-context tree, which
getAllBrowsingContextsInSubtree() does not reach, so windowDocuments() also scans the
browser and iframe elements of each document for a contentDocument. The add-on listens for
the window's "windowlwthemeupdate" event, which the theme code fires right after each
update, to re-apply the choice when the theme changes. It remembers the value the theme
wrote, and restores it when the option goes back to Automatic or when the instance stops
(stop() for the themed documents, unstyleDocument() for the styled ones). The existing
override logic is unchanged, except that the same listener now also re-applies the override
when the option is Light or Dark: in 159 the theme rewrote that override on every update
and in every new window, and the add-on rewrote it only in configure() (read from the 159
sources, not run on 159). New members: isThemedChromeDocument, trackThemedDocument,
windowDocuments, liveThemedDocuments, liveRefs, applyColorSchemeMeta, setColorSchemeMeta,
watchColorSchemeMeta, unwatchColorSchemeMeta, themedDocuments, trackedThemed, metaStates,
metaListeners, and the constants COLOR_SCHEME_META, THEME_UPDATE_EVENT and
THEMED_ATTRIBUTE.

(b) addon/skin/compose.css. Thunderbird 161's toolkit toolbarbutton.css fades a disabled
toolbarbutton as a whole (opacity 0.4), whereas 159 faded only its icon and text. Added
#button-send[disabled] { opacity: 1 } and opacity 0.4 on its .toolbarbutton-icon and
.toolbarbutton-text, so the solid Send pill stays solid until a recipient is entered, as
in 159.

(c) addon/skin/about3pane.css. 161 moved the folder-tree context-menu target tint to
shared/list-container.css and now mixes --selected-item-color (set to the accent by
tokens.css) instead of --treeitem-background-active. Added one rule that restores the 159
mix, color-mix(in srgb, var(--treeitem-background-active) 10%, transparent), written with
:where(.context-menu-target) so its specificity stays below the existing :hover rule and
the dark-sidebar rule in sidebar.css (neither changed).

For 0.4.3, verified on Thunderbird 161.0 in an isolated profile across 5 setups (built-in
light, built-in dark, System with a light desktop, System with a dark desktop, a
third-party light theme) x 3 options (Light, Dark, Automatic) in seven documents (main
window, about:3pane, about:message, compose, Account Central, Contacts sidebar, Address
Book tab): matchMedia("(prefers-color-scheme: dark)") and the light-dark() tokens agree in
all 15 runs, and the add-on's choice wins when forced. Also checked with a forced choice:
switching the theme with those windows open, new windows opened afterwards (including a
dialog the add-on does not style), and disabling, uninstalling and re-enabling the add-on,
which puts back every meta and the override, removes the unf-* attributes and leaves no
listener on the windows. One case is not put back at once, and it is Thunderbird's doing:
a hidden Account Central does not react to a change of the operating system's colour
scheme, so after the desktop flips under the System theme it keeps the theme's older meta
value until it is shown or the theme updates. Also checked: the Send button in a new
compose window with and without a recipient (light and dark), and the folder context-menu
tint with the light and the dark sidebar.


1. WHY AN EXPERIMENT API

There is no MailExtension API that can style Thunderbird's chrome documents. The
WebExtension surface reaches message content (messageDisplayScripts) and the compose body
(composeScripts), and themes reach only a handful of colour keys — none of them touch the
folder pane, the thread pane, the reading pane header, the tab bar, the stand-alone message
window or the compose window, which is exactly where this add-on works. Styling those
documents requires loading an author-level stylesheet into each one, which only a
privileged (experiment) context can do. That is the whole reason the experiment exists: it
is a CSS/JS injector for five known chrome URLs which, when the user forces Light or Dark,
also writes that choice into the colour-scheme <meta> element that the theme code of
Thunderbird 161 puts in every themed document (see (a) above), because in 161 that element,
not the BrowsingContext override alone, decides the colour scheme of a themed document.
Nothing else.

2. WHAT EACH PART DOES

addon/experiments/unfoundTheme/implementation.js (778 lines) — the only privileged file.
It:
  • registers a resource:// substitution for the extension root under a per-startup host
    (resource://theunfound-theme-<instanceId>/, built at line 171, registered at line 202),
    because system-privileged scripts cannot be loaded from moz-extension:;
  • observes "document-element-inserted" (DOCUMENT_TOPIC, line 14) and, for the five
    documents listed in the DOCUMENTS map (lines 70-90:
    chrome://messenger/content/messenger.xhtml, .../messageWindow.xhtml,
    .../messengercompose/messengercompose.xhtml, about:3pane, about:message) plus the
    message body document inside about:message, calls
    windowUtils.loadSheetUsingURIString(..., AUTHOR_SHEET) for that document's stylesheets
    (line 560) and Services.scriptloader.loadSubScriptWithOptions for its decorator script
    (line 632);
  • also tracks the themed chrome documents that are not in that map
    (isThemedChromeDocument, line 129: a system-principal document whose root has the
    "lightweightthemes" attribute, which Thunderbird 161 gives its own
    LightweightThemeConsumer). It does not style them: it keeps a weak reference, follows
    the colour-scheme <meta> the theme writes there and, when the user forces Light or
    Dark, writes that choice into it (trackThemedDocument, line 368; applyColorSchemeMeta,
    line 468; setColorSchemeMeta, line 473; watchColorSchemeMeta, line 500, which adds the
    "windowlwthemeupdate" listener). Why: the theme code of 161 puts a single-scheme <meta
    name="color-scheme"> in each such document, and that element beats the BrowsingContext
    override the add-on uses for Light/Dark (see (a) at the top). styleDocument (line 548)
    does the same for the documents the add-on does style;
  • exposes exactly four functions to the extension (see schema.json, 84 lines):
    configure(options), getLayoutState(), applyRecommendedLayout(), getAccounts() (getAPI()
    at lines 743-778);
  • getAccounts() reads the account list (MailServices.accounts.accounts, line 677) and,
    for each identity e-mail, MailServices.ab.cardForEmailAddress() (line 691) to offer the
    address-book photo in the options page. Local reads only;
  • stop() (line 243), called from onShutdown() (line 732), reverses everything:
    Services.obs.removeObserver for both topics (lines 248-249), removeSheetUsingURIString
    for every sheet in every window (line 606), removal of the unf-* root attributes (lines
    609-615), the decorators' own restore paths, and setSubstitution(host, null) (line
    290). It also restores the colour-scheme <meta>: for every styled document
    (unstyleDocument, line 594) and every tracked themed one (lines 255-260),
    unwatchColorSchemeMeta removes the "windowlwthemeupdate" listener and
    setColorSchemeMeta(doc, null) puts back the content the theme had written; and the
    BrowsingContext override goes back to "none" where this instance set it. Disabling the
    add-on restores the default UI without a restart;
  • the per-instance host/attribute scheme and the "theunfound-theme:instance-started"
    observer notification (INSTANCE_TOPIC, line 18) exist so that a late shutdown of an
    older version cannot strip the newer version's styling (this bit is documented in the
    comment at the top of the file, lines 20-30).

addon/skin/*.css (2,311 lines total across 7 files: about3pane.css 862, aboutMessage.css
363, sidebar.css 591, messenger.css 194, tokens.css 136, compose.css 141,
messageContent.css 24) — plain CSS, loaded as author sheets. The only URLs in them are
inline data:image/svg+xml icons and one relative @import url("tokens.css") at the top of
about3pane.css, aboutMessage.css, messenger.css and compose.css; no @font-face, no remote
resources.

addon/content/threadDecorator.js (473 lines) — wraps the cards-view row builder
(ThreadCard.prototype.fillRow, lines 374-383) to add the avatar, the preview line and the
sender formatting, and puts the original function back on shutdown. The preview text is
hdr.getStringProperty("preview") (lines 276 and 348), i.e. the snippet Thunderbird itself
already stores in the message database; the add-on never opens or fetches a message body.

addon/content/sidebarDecorator.js (1,318 lines) — builds the account rail, keeps its
collapsed state in Services.xulStore (lines 241 and 249 — the same place Thunderbird keeps
window layout state) and listens to folder/unread changes through
MailServices.mailSession.AddFolderListener (line 1240, removed at line 1287).

While the rail is collapsed, it also holds Thunderbird's #folderPaneSplitter
(holdFolderSplitter, line 863). In rail mode that splitter measures the 60px rail, and
Thunderbird 159 made it keyboard-operable (bug 2065288), and it stays so through 161: with
the rail collapsed, Tab and one arrow key would save 60px as the folder pane width in
Thunderbird's own xulstore entry, and the pane would reopen narrow. During the hold the
decorator sets the splitter's "disabled" attribute (its value is the instance id) and
defines an own isDisabled accessor on that one element (line 892), over
PaneSplitter.prototype's, which is left untouched: the getter answers true, and the setter
only records what Thunderbird's restoreState() asks for. releaseFolderSplitter (line 912)
deletes the own property and puts back the disabled state Thunderbird asked for. It runs
when the rail expands (line 527) and in detach() (line 460; the call is at line 497),
which uninstall() (line 1277) runs for every decorated tab, so disabling the add-on undoes
both. attach() clears what an instance that failed to clean up left on the splitter (lines
297-315). The decorator already overrode folderTree.focus the same way in 0.4.1, so that
F6 reaches the rail (line 446). The second fix: restoreSplitterLock (line 709) no longer
writes an inline width on #folderPane when Thunderbird has no size lock to redo, which
left the expanded pane deaf to its splitter until the tab reloaded. Both are unchanged in
0.4.3 and 0.4.4. On Thunderbird 161, where pane-splitter is the module pane-splitter.mjs
and saves and restores its own tabindex when disabled, the hold was checked with real
keyboard and mouse input on 0.4.3; 0.4.4 changes no JavaScript, so that code is the same.
Collapsed, the splitter has tabindex -1 and aria-disabled and Tab skips it; the arrow keys
and a drag do nothing. Expanded, tabindex "0" is back, aria-disabled is gone, and the
arrow keys and a drag save the pane width.

addon/content/messageDecorator.js (221 lines) — rearranges the about:message header and,
for the suspicious-sender badge, reads the open message's own Authentication-Results
header (authenticationFailure(), lines 136-154; the read itself is the
Trust.readAuthenticationResults(uri) call at line 144).

addon/content/SenderTrust.sys.mjs (531 lines) — classifies a sender as known / unknown /
suspicious from local inputs only: MailServices.ab (is the address in the user's address
book), MailServices.accounts (is it one of the user's own identities), Services.eTLD
(registrable domain, lines 151 and 161) and the message's Authentication-Results header
(dmarc=fail / spf=fail, lines 460 and 463).

addon/background.js (54 lines) — reads storage.local and calls
browser.unfoundTheme.configure() (line 43).
addon/options/* — the options page (options.html 102 lines, options.js 257,
options.css 274). No privileged code.

3. NOTHING IS TRANSMITTED

The add-on has no network code at all. Two greps over the whole addon/ directory confirm it:

  grep -rnE 'fetch\(|XMLHttpRequest|WebSocket|sendBeacon|navigator\.connection' addon/
  grep -rnE 'eval\(|new Function|setTimeout\("|innerHTML\s*=' addon/

Both return nothing. There are no remote script or style references, no analytics, no
update server of our own, no "phone home" on install, and no third-party libraries
bundled. The only URLs in the whole add-on are XML namespaces, the MPL header URL and
inline data: SVG icons. "permissions": ["storage"] is the only requested permission.

Because the add-on collects and transmits nothing, there is no data-collection consent
prompt — there is nothing to consent to. The privacy policy is pasted in full in the ATN
privacy policy field, and the listing description carries a summary of it. No third-party
library is bundled, so there is no VENDORS.md / library reference to check.

4. THUNDERBIRD SETTINGS IT CAN WRITE (ALL USER-INITIATED)

  • mail.threadpane.listview = 0, mail.pane_config.dynamic = 2,
    mail.threadpane.cardsview.rowcount = 3 — written ONLY by applyRecommendedLayout()
    (implementation.js lines 767-771), which runs only when the user presses the "Use
    cards and 3 columns" button on the options page. Nothing is written at install or
    startup; getLayoutState() (lines 754-766) only reads those three prefs to show the
    button's state. The listing description states this explicitly.
  • Services.xulStore: one value, the rail's collapsed flag, next to Thunderbird's own
    window-layout state (sidebarDecorator.js lines 241 and 249).
  • storage.local: the options, plus the per-account photo the user picks in the options
    page (stored as a data: URL; background.js's cleanPhotos(), line 18, rejects anything
    that is not data:image/png|jpeg|webp|gif;base64).

5. HOW TO TEST IN TWO MINUTES

  1. Fresh profile, Thunderbird 140-161, any account (an offline local folder account is
     enough — no mail needs to be fetched).
  2. Install the .xpi. The UI changes immediately, no restart: the folder pane and spaces
     toolbar turn graphite, the message list shows avatars and a preview line.
  3. Click the collapse button at the top of the folder pane: the pane becomes a narrow
     rail with one photo/initials circle per account, and the folder pane splitter is
     disabled — neither the mouse nor, on 159 to 161, Tab and the arrow keys reach it.
     Click the button again to expand.
  4. Add-on Options: switch Theme to Light/Dark, turn avatars or the preview line off —
     every change applies live. The "Use cards and 3 columns" button is the only control
     that touches Thunderbird's own preferences.
  5. Disable the add-on in the Add-ons Manager: the default Thunderbird UI comes straight
     back, with no restart. Re-enable it and the look returns.

6. ABOUT strict_max_version

browser_specific_settings.gecko.strict_max_version is "161.*" because Thunderbird requires
a strict maximum version for add-ons that use an Experiment API, and because the add-on
reads Thunderbird's internal DOM, which can change between major releases. I will ship an
updated version for each new Thunderbird release.

0.4.3 raised it from "159.*" after checking the add-on on Thunderbird 161.0 (Linux, the
Fedora package 161.0-1.fc44, BuildID 20261126092129), and 0.4.4 leaves it at "161.*" (the
161.0 build used for the attachment-list fix is that same one). That check found that it
installs and enables with strict compatibility on, the experiment starts, every document
is decorated, the seven stylesheets the add-on injects (addon/skin/*.css) load whole, and
nothing is thrown in the console. The load was measured in a 161 chrome document, with
each sheet opened through its real resource:// URL and also parsed on its own: none of the
293 style rules and none of the 920 declarations counted in the source text of 0.4.3 was
dropped by the CSS parser. I repeated that measurement for 0.4.4 on the installed .xpi:
294 rules and 924 declarations, none dropped, in the same two ways (the chrome-only
-moz-context-properties, in three rules, is kept in the rule text but hidden from
getPropertyValue(), so that check reads the rule text). options.css, which only the
options page loads, is not part of this measurement. Thunderbird 160 was not run, but its
sources were diffed against 159's and 161's. About 110 class, id, attribute and
custom-property names the add-on relies on still exist in 161; aboutMessage.xhtml and
aboutMessage.js are byte-identical to 159's, and thread-card.mjs differs by an eslint
comment only. Of the WebExtension and Experiments framework modules, ExtensionSupport,
Schemas, ExtensionUtils, ExtensionPermissions, ExtensionPageChild and ExtensionStorage are
byte-identical to 159's, ExtensionCommon.sys.mjs differs by a JSDoc cast, and
Extension.sys.mjs (builtin_widget and arm64 manifest handling) and ExtensionParent (a
runtime windowId) changed in ways that do not touch experiment_apis. The one change in 160
that reaches the add-on's code is pane-splitter.js becoming the module pane-splitter.mjs,
and in 161 its #updateAccessibility saving and restoring the tabindex attribute; the
splitter hold works unchanged, as described under 2. The screenshots match the committed
references (taken on 158 and 159) region by region, apart from the times in the seed data,
the dark message-body text noted for 159, and what the 0.4.3 fixes listed at the top
address. I made that comparison for 0.4.3 and have not repeated it for 0.4.4, which
changes only the height of the expanded attachment list.

0.4.2 had raised it from "158.*" after checking the add-on on Thunderbird 159.0: it
installs and stays active, none of the selectors it relies on lost its match, the
WebExtension and Experiments framework modules are byte-identical to 158's, and the
screenshots are visually identical to 158's apart from the dark message-body text, which
follows Thunderbird's own new palette. The one functional difference that check found is
the keyboard-operable splitter handled under 2.

ATN's own validator, on the 0.4.0 upload, reported 0 errors, 56 warnings and 1 notice. All
56 warnings were the same message, "Invalid nesting of selectors found": they were native
CSS nesting, and each one pointed at the opening line of a top-level rule whose block
nests, not at an invalid selector (sidebar.css 15, about3pane.css 14, aboutMessage.css 8,
options/options.css 8, compose.css 6, messenger.css 4, tokens.css 1). The declared floor is
Thunderbird 140 and native nesting has been in Gecko since 117, so every version this
add-on supports parses it: the CSS itself had no error, and the warning was about form, not
about a defect. The single notice was the "strict_max_version not required" one answered
above, and nothing else came up: no MANIFEST_FIELD_PRIVILEGED, no UNSUPPORTED_API, no
MISSING_DATA_COLLECTION_PERMISSIONS.

0.4.1 rewrote that same CSS without nesting: all 208 nesting sites in the eight stylesheets
were lowered by replacing every "&" with its parent selector, expanding the parent lists.
No :is() was introduced, and no effective selector and no declaration changed, so the
add-on looks exactly as 0.4.0 did. 0.4.2 kept that CSS: its stylesheet changes were
comments only. 0.4.3 added three CSS rules and the JavaScript that writes the Light/Dark
choice into the theme's colour-scheme <meta> (see "What 0.4.3 changed" at the top), and
changed no existing declaration. 0.4.4, the version in front of you, changes no JavaScript:
it adds one CSS rule and three custom properties (see "What 0.4.4 changes" at the top), and
the only existing declarations it touches are the margin and border of #attachmentBar in
aboutMessage.css, which now read those properties and compute to the same values as
before. Neither brings a nested selector back (no "&" is left in any stylesheet). Since not
one nested selector is left, those 56 warnings have nothing left to match, so the only
finding I expect from this upload is the strict_max_version notice. I have not uploaded
0.4.1, 0.4.2, 0.4.3 or 0.4.4 yet, though, so that is what the change implies, not something
I have measured.

Two checks, run on the 0.4.1 rewrite, stand behind the claim that the rewrite changed
nothing. Across all eight stylesheets, the ordered sequence of (at-rule, selector,
declarations) in the flattened files is identical, rule for rule, to the same CSS run
through postcss-nesting — all 330 rules. And the computed style of 7,408 elements, measured
in a real Thunderbird in five states (light/dark x rail collapsed/expanded, plus the light
sidebar), is identical between the nested build and the flattened one — that one covers
every stylesheet the mail windows load, which is all of them but options.css.

On validation, so you know I am not surprised by it either: the public addons-linter (the
Firefox JS edition, v10), which my CI runs, gives a different output on the package you
have in front of you; I measured it on 0.4.2 (10.15.0) and have not re-run it on 0.4.4,
whose manifest differs from 0.4.2's only in version and strict_max_version and whose code
changes are the ones listed at the top. It is a Firefox tool and does not know
Thunderbird's experiment APIs, so on this .xpi it reports MANIFEST_FIELD_PRIVILEGED for
/experiment_apis ("privileged manifest fields are only allowed in privileged extensions"),
four UNSUPPORTED_API warnings (the four functions of the unfoundTheme namespace), a
MISSING_DATA_COLLECTION_PERMISSIONS warning and the same "strict_max_version not required"
notice. ATN's validator produced that same notice on 0.4.0, and it is the one finding the
two tools have ever agreed on, classified the same way by both. None of them is a defect
here: the first two are Firefox's privileged-extension rule (mail experiments are
privileged by definition on ATN), data_collection_permissions is deliberately not declared
(it is disabled in Thunderbird and may be rejected as a reserved field, and the add-on
collects nothing), and strict_max_version is required by Thunderbird for mail experiments —
the opposite of the Firefox rule the notice comes from.

7. TRADEMARKS

The visual reference is Readdle's Spark Mail. The add-on name does not use that
trademark, and neither does the listing summary nor any string in the add-on's own
interface; the long listing description mentions it once, descriptively, attributed to
Readdle, and states the lack of affiliation. No Readdle code, icon or asset is included —
every icon in the add-on is an inline SVG written for this project.

Happy to answer anything else, in English or Portuguese — sergio@theunfound.com.br.
```

---

## pt-BR (caso o campo aceite / prefira)

```
Olá, e obrigado pela revisão.

O theUnfound Theme 0.4.4 é um addon só de aparência: ele reestiliza as janelas do próprio
Thunderbird e não acrescenta nenhuma função, nenhuma conta e nenhum código de rede.
O código-fonte completo, nesta exata versão, é público em
https://github.com/SergioVago/theunfound-theme (tag v0.4.4). O .xpi é um zip simples do
diretório addon/ gerado por scripts/build.sh, mais o texto integral da licença MPL 2.0
(LICENSE) na raiz do pacote — nada é minificado, empacotado, gerado ou obscurecido, então
os arquivos do .xpi são byte a byte os do repositório.

Esta é a primeira submissão, sob um ID novo (theme@theunfound.com.br): não há base
instalada anterior — ninguém recebe esta versão como atualização e não há caminho de
migração a testar.

O que a 0.4.4 muda desde a 0.4.3: o manifest.json muda a version para 0.4.4, e uma regra
de CSS corrige a altura da lista de anexos expandida (abaixo). O strict_max_version
continua "161.*" (ver 6): a 0.4.4 não acrescenta nenhuma versão do Thunderbird. Nenhum
JavaScript mudou, não há permissão nova, nem acesso à rede, nem API nova. A correção é CSS
sob :root[unf-ui], então só alcança os documentos do próprio addon.

A correção da lista de anexos, addon/skin/aboutMessage.css (seção "Corpo e anexos"). Ao
abrir a lista de anexos no leitor de mensagens, a última linha de anexos aparecia cortada:
só os 10px de cima de uma linha de 25px. O msgHdrView.js do Thunderbird (Bug 1896280, do
Thunderbird 142 em diante; o código da toggleAttachmentList() e da
displayAttachmentsForExpandedView() e as regras do #attachmentView no messageHeader.css
são byte a byte os mesmos na 158.0, 159.0, 160.0 e 161.0; o resto do msgHdrView.js e do
messageHeader.css muda entre algumas delas, o msgHdrView.js na 160.0 e na 161.0 e o
messageHeader.css na 160.0), em toggleAttachmentList(true), grava no #attachmentView a
propriedade customizada --preferred-height como attachmentList.scrollHeight +
attachmentBar.scrollHeight + 2 + "px", e o messageHeader.css dele limita a área expandida
com #attachmentView.list-expanded { max-block-size: min(var(--preferred-height), 25%) }
sob overflow: hidden (no layout de fábrica esse "+ 2" equivale às duas bordas de 1px de
border-block-start do #attachmentView e do #attachmentList, embora o comentário do
Thunderbird o atribua à margem do item). O addon estiliza o #attachmentBar como um cartão
com margin: 6px 12px 10px e borda de 1px; o scrollHeight não conta nenhuma das duas, então
a área era limitada 18px abaixo do necessário (6 + 10 + 1 + 1) e o #attachmentList, que
absorve a falta, mostrava só os 10px de cima de uma linha de 25px. Não é regressão da 161:
o addon tem isso desde a 0.4.0 (commit b72144b, a margem da barra), em todo Thunderbird
suportado a partir do 142. O ESR 140 dimensiona a área de outro jeito (altura em atributo,
sem a classe .list-expanded e sem a --preferred-height) e não era afetado por esse teto.

A mudança: as margens de bloco e a espessura da borda da barra viraram três propriedades
customizadas em :root[unf-ui] #attachmentView (--unf-attachbar-margin-block-start 6px,
--unf-attachbar-margin-block-end 10px, --unf-attachbar-border-width 1px), que o
#attachmentBar lê em margin e border (os mesmos valores computados de antes: margin 6px
12px 10px 12px, borda de 1px), e uma regra nova, :root[unf-ui]
#attachmentView.list-expanded { max-block-size: min(calc(var(--preferred-height) +
var(--unf-attachbar-margin-block-start) + var(--unf-attachbar-margin-block-end) + 2 *
var(--unf-attachbar-border-width)), 25%) }. Ela tem especificidade maior que a da regra do
Thunderbird (1,3,0 contra 1,1,0) e vem depois dela, então vale; mantém o teto de 25% do
próprio Thunderbird. No ESR 140 a regra não faz nada, por construção: aquele Thunderbird
não tem a classe .list-expanded nem a --preferred-height, então o seletor nunca casa e a
declaração nunca se aplica (não rodei lá). As folhas passam de 293 regras e 920
declarações para 294 e 924: +1 regra (a do .list-expanded) e +4 declarações (as três
propriedades e o max-block-size); a margin e a border do #attachmentBar são reescritas
para ler as propriedades e computam o que já computavam.

Conferido no Thunderbird 161.0 (Linux, o pacote Fedora 161.0-1.fc44, BuildID
20261126092129) em um perfil isolado. Com 4 anexos em 1440x900 a área expandida passou de
65px (precisava de 83, falta de 18) para 83px (falta 0), com a linha inteira visível; o
mesmo com 4 anexos em janelas de 600 e 1400px de altura; com 1 anexo em 900 ela também foi
de 65 para 83px. Em 1440x360 o teto é que manda (73,25px, entre os 65 de antes e os 83
necessários), então a área enche até o teto e a lista rola a última linha para a vista por
inteiro. Com 30 anexos a área fica no teto de 25% do Thunderbird (208,25px em 1440x900,
133,25px em 1440x600) e a lista rola até o último item, como antes. Com o addon desativado
a área é a de fábrica do Thunderbird. A altura recolhida (51px) não mudou, e o arrasto do
divisor se comporta como no Thunderbird sem o addon. Também conferidos: a lista aberta e
fechada pela seta, por um clique na barra, por Enter e por Espaço na barra, em aberturas e
fechamentos repetidos, ao trocar de mensagem e com
mailnews.attachments.display.start_expanded; e o esquema escuro com 4 anexos. Depois gerei
o .xpi com scripts/build.sh (20 arquivos: addon/ mais o LICENSE, byte a byte o
código-fonte), instalei de forma permanente num perfil novo com a verificação estrita de
compatibilidade e repeti o caso de 4 anexos em 1440x900, antes e depois de reiniciar (área
de 83px, falta 0 nas duas vezes). Antes de reiniciar todos os documentos foram decorados
(janela principal, about:3pane, about:message, a janela de mensagem avulsa, composição);
depois, a janela principal, o about:3pane e o about:message foram conferidos e estavam
decorados. O console não mostra nada do addon, também depois de desativar e reativar, e a
regra vem do aboutMessage.css de dentro do .xpi instalado. Analisadas pelo Thunderbird 161
(as sete folhas pelo endereço resource:// real e, à parte, por replaceSync), 294 regras e
924 declarações são mantidas e nenhuma é descartada.

Não exercitados: Thunderbird 158, 159 e 160 (o código de dimensionamento delas é o mesmo
da 161, byte a byte, comparado nas tags de lançamento, então a mesma correção deve valer
ali, mas não rodei esta correção nelas), ESR 140 (onde a regra é inerte por construção),
HiDPI e zoom. O addons-linter não foi rodado na 0.4.4.

O que a 0.4.3 mudou desde a 0.4.2 (tudo continua nesta versão, tirando o número de
versão): o manifest.json mudou a version para 0.4.3 e o strict_max_version de "159.*" para
"161.*" (ver 6), depois de uma conferência do addon no Thunderbird 161.0 que achou o hold
do splitter da 0.4.2 funcionando sem mudança ali (ver 2 e 6). O sidebarDecorator.js e o
sidebar.css mudaram só em comentários: agora cobrem do Thunderbird 159 ao 161 e citam o
pane-splitter.mjs, o módulo que trocou o pane-splitter.js na 160.

Além disso, três mudanças no código-fonte da 0.4.3. Nenhuma permissão nova, nenhum acesso à
rede, nenhuma API nova. (b) e (c) são regras de CSS sob :root[unf-ui], então só alcançam os
documentos do próprio addon. (a) é JavaScript e é a única que alcança um documento que o
addon não estiliza, onde grava o "content" de um elemento <meta> (e, como antes da 0.4.3,
o prefersColorSchemeOverride da janela quando ela é de primeiro nível).

(a) addon/experiments/unfoundTheme/implementation.js. No Thunderbird 161, o
LightweightThemeConsumer do host grava o esquema de cor do tema em <meta
id="color-scheme-meta" name="color-scheme"> de cada documento com tema, isto é, de cada
documento de sistema cuja raiz tem o atributo "lightweightthemes" (cerca de 80 documentos
de chrome nas fontes da 161). Um meta de esquema único vale mais que o
prefersColorSchemeOverride do BrowsingContext que o addon já define para a opção
Claro/Escuro, então a opção não tinha efeito sob um tema claro ou escuro (do Thunderbird ou
de terceiros), nem sob o tema Sistema numa área de trabalho escura. Com a opção em Claro ou
Escuro, o addon agora define o "content" desse meta nos documentos que ele estiliza (janela
principal, janela de mensagem, composição, about:3pane, about:message; não o documento do
corpo da mensagem) e em todo outro documento de chrome com tema que ele vê: Central de
Contas, painel de Contatos, aba do Catálogo de endereços, diálogos. No segundo tipo o
injetor não acrescenta folha, atributo unf-* nem script, e guarda só uma referência fraca
ao documento (trackThemedDocument). O <browser> de conteúdo de uma aba, como a do Catálogo
de endereços (about:addressbook), começa uma árvore de contextos de navegação própria, que
getAllBrowsingContextsInSubtree() não alcança, então windowDocuments() também varre os
elementos browser e iframe de cada documento atrás de um contentDocument. O addon escuta o
evento "windowlwthemeupdate" da janela, que o código de temas dispara logo depois de cada
atualização, para reaplicar a escolha quando o tema muda. Guarda o valor que o tema gravou
e o devolve quando a opção volta a Automático ou quando a instância é desligada (stop()
para os documentos com tema, unstyleDocument() para os estilizados). A lógica do override
existente não mudou, exceto que o mesmo ouvinte agora também reaplica o override quando a
opção é Claro ou Escuro: no 159 o tema regravava esse override a cada atualização e em cada
janela nova, e o addon só o regravava no configure() (lido nas fontes do 159, não executado
no 159). Membros novos: isThemedChromeDocument, trackThemedDocument, windowDocuments,
liveThemedDocuments, liveRefs, applyColorSchemeMeta, setColorSchemeMeta,
watchColorSchemeMeta, unwatchColorSchemeMeta, themedDocuments, trackedThemed, metaStates,
metaListeners e as constantes COLOR_SCHEME_META, THEME_UPDATE_EVENT e THEMED_ATTRIBUTE.

(b) addon/skin/compose.css. O toolbarbutton.css do toolkit do Thunderbird 161 esmaece o
toolbarbutton desativado por inteiro (opacity 0.4), enquanto o 159 esmaecia só o ícone e
o texto. Acrescentei #button-send[disabled] { opacity: 1 } e opacity 0.4 no
.toolbarbutton-icon e no .toolbarbutton-text dele, para que a pílula azul de Enviar
continue cheia até haver um destinatário, como no 159.

(c) addon/skin/about3pane.css. O 161 moveu o tom do alvo do menu de contexto da árvore de
pastas para shared/list-container.css e agora mistura --selected-item-color (que o
tokens.css define como o destaque) em vez de --treeitem-background-active. Acrescentei
uma regra que restaura a mistura do 159, color-mix(in srgb,
var(--treeitem-background-active) 10%, transparent), escrita com
:where(.context-menu-target) para que a especificidade fique abaixo da regra :hover
existente e da regra da barra escura em sidebar.css (nenhuma das duas mudou).

Para a 0.4.3, conferido no Thunderbird 161.0 em um perfil isolado, com 5 configurações
(tema claro do Thunderbird, tema escuro do Thunderbird, Sistema com a área de trabalho
clara, Sistema com ela escura, um tema claro de terceiros) x 3 opções (Claro, Escuro,
Automático) em sete documentos (janela principal, about:3pane, about:message, composição,
Central de contas, painel de Contatos, aba do Catálogo de endereços):
matchMedia("(prefers-color-scheme: dark)") e os tokens light-dark() concordam nas 15
execuções, e a escolha do addon vale quando forçada. Também conferido com a escolha
forçada: trocar o tema com essas janelas abertas, abrir janelas novas depois (inclusive um
diálogo que o addon não estiliza) e desativar, desinstalar e reativar o addon, o que
devolve cada meta e o override, remove os atributos unf-* e não deixa ouvinte nas janelas.
Um caso não volta na hora, e a causa é o Thunderbird: a Central de contas escondida não
reage a uma mudança do esquema de cor do sistema operacional, então, depois que a área de
trabalho muda sob o tema Sistema, ela guarda o valor antigo do meta do tema até ser
mostrada ou o tema se atualizar. Também conferidos: o botão Enviar numa nova janela de
composição com e sem destinatário (claro e escuro) e o tom do menu de contexto das pastas
com a barra lateral clara e a escura.


1. POR QUE UMA EXPERIMENT API

Não existe API de MailExtension capaz de aplicar estilo aos documentos de chrome do
Thunderbird. A superfície WebExtension alcança o conteúdo da mensagem
(messageDisplayScripts) e o corpo da composição (composeScripts), e os temas alcançam
apenas algumas chaves de cor — nenhuma delas chega ao painel de pastas, à lista de
mensagens, ao cabeçalho do painel de leitura, à barra de abas, à janela de mensagem avulsa
nem à janela de composição, que é exatamente onde este addon age. Aplicar estilo a esses
documentos exige carregar uma folha de estilo de autor dentro de cada um, o que só um
contexto privilegiado (experimento) pode fazer. É só isso que o experimento é: um injetor
de CSS/JS para cinco URLs de chrome conhecidas que, quando o usuário força Claro ou Escuro,
também grava essa escolha no <meta> de esquema de cor que o código de temas do Thunderbird
161 põe em todo documento com tema (ver (a) acima), porque na 161 esse elemento, e não só o
override do BrowsingContext, decide o esquema de cor de um documento com tema. Nada além
disso.

2. O QUE CADA PARTE FAZ

addon/experiments/unfoundTheme/implementation.js (778 linhas) — o único arquivo
privilegiado:
  • registra uma substituição resource:// para a raiz da extensão sob um host único por
    início (resource://theunfound-theme-<instanceId>/, montado na linha 171 e registrado na
    linha 202), porque script com privilégio de sistema não carrega de moz-extension:;
  • observa "document-element-inserted" (DOCUMENT_TOPIC, linha 14) e, para os cinco
    documentos do mapa DOCUMENTS (linhas 70-90: chrome://messenger/content/messenger.xhtml,
    .../messageWindow.xhtml, .../messengercompose/messengercompose.xhtml, about:3pane,
    about:message) mais o documento do corpo da mensagem dentro de about:message, chama
    windowUtils.loadSheetUsingURIString(..., AUTHOR_SHEET) para as folhas daquele documento
    (linha 560) e Services.scriptloader.loadSubScriptWithOptions para o script decorador
    (linha 632);
  • também acompanha os documentos de chrome com tema que não estão nesse mapa
    (isThemedChromeDocument, linha 129: documento de sistema cuja raiz tem o atributo
    "lightweightthemes", que o Thunderbird 161 dá a um LightweightThemeConsumer próprio).
    Não os estiliza: guarda uma referência fraca, acompanha o <meta> de esquema de cor que
    o tema grava ali e, quando o usuário força Claro ou Escuro, grava a escolha nele
    (trackThemedDocument, linha 368; applyColorSchemeMeta, linha 468; setColorSchemeMeta,
    linha 473; watchColorSchemeMeta, linha 500, que põe o ouvinte de
    "windowlwthemeupdate"). Por quê: o código de temas da 161 põe um <meta
    name="color-scheme"> de esquema único em cada documento desses, e esse elemento vale
    mais que o override do BrowsingContext que o addon usa para Claro/Escuro (ver (a) no
    topo). O styleDocument (linha 548) faz o mesmo nos documentos que o addon estiliza;
  • expõe exatamente quatro funções à extensão (ver schema.json, 84 linhas):
    configure(options), getLayoutState(), applyRecommendedLayout(), getAccounts() (getAPI()
    nas linhas 743-778);
  • getAccounts() lê a lista de contas (MailServices.accounts.accounts, linha 677) e, para
    cada e-mail de identidade, MailServices.ab.cardForEmailAddress() (linha 691), para
    oferecer a foto do catálogo de endereços na página de opções. Leitura local, nada mais;
  • stop() (linha 243), chamado por onShutdown() (linha 732), desfaz tudo:
    Services.obs.removeObserver dos dois tópicos (linhas 248-249),
    removeSheetUsingURIString de cada folha em cada janela (linha 606), remoção dos
    atributos unf-* da raiz (linhas 609-615), a restauração própria de cada decorador e
    setSubstitution(host, null) (linha 290). Também devolve o <meta> de esquema de cor:
    para cada documento estilizado (unstyleDocument, linha 594) e cada documento com tema
    acompanhado (linhas 255-260), o unwatchColorSchemeMeta remove o ouvinte de
    "windowlwthemeupdate" e o setColorSchemeMeta(doc, null) devolve o conteúdo que o tema
    tinha gravado; e o override do BrowsingContext volta a "none" onde esta instância o
    pôs. Desativar o addon devolve a interface padrão sem reiniciar;
  • o esquema de host/atributos por instância e a notificação
    "theunfound-theme:instance-started" (INSTANCE_TOPIC, linha 18) existem para que o
    desligamento atrasado de uma versão antiga não apague o visual da versão nova (está
    documentado no comentário do topo do arquivo, linhas 20-30).

addon/skin/*.css (2.311 linhas em 7 arquivos: about3pane.css 862, aboutMessage.css 363,
sidebar.css 591, messenger.css 194, tokens.css 136, compose.css 141, messageContent.css 24)
— CSS puro, carregado como folha de autor. As únicas URLs ali são ícones data:image/svg+xml
embutidos e um @import url("tokens.css") relativo no topo de about3pane.css,
aboutMessage.css, messenger.css e compose.css; nenhum @font-face, nenhum recurso remoto.

addon/content/threadDecorator.js (473 linhas) — envolve o construtor de linha da
visualização em cartões (ThreadCard.prototype.fillRow, linhas 374-383) para acrescentar
avatar, linha de prévia e formatação do remetente, e devolve a função original no
desligamento. O texto da prévia é hdr.getStringProperty("preview") (linhas 276 e 348),
isto é, o resumo que o próprio Thunderbird já guarda no banco de mensagens; o addon nunca
abre nem baixa corpo de mensagem.

addon/content/sidebarDecorator.js (1.318 linhas) — monta o trilho de contas, guarda o
estado recolhido em Services.xulStore (linhas 241 e 249, o mesmo lugar onde o Thunderbird
guarda o layout da janela) e escuta mudanças de pasta/não lidas por
MailServices.mailSession.AddFolderListener (linha 1240, removido na linha 1287).

Com o trilho recolhido, ele também segura o #folderPaneSplitter do Thunderbird
(holdFolderSplitter, linha 863). No modo trilho esse splitter mede o trilho de 60px, e o
Thunderbird 159 o tornou operável pelo teclado (bug 2065288), e ele continua assim até a
161: com o trilho recolhido, Tab e uma seta gravariam 60px como largura do painel de
pastas na própria entrada de xulstore do Thunderbird, e o painel voltaria estreito.
Enquanto segura, o decorador põe o atributo "disabled" no splitter (o valor é o id da
instância) e define nesse único elemento um acessor isDisabled próprio (linha 892), por
cima do de PaneSplitter.prototype, que não é tocado: o getter responde que sim, e o setter
só anota o que o restoreState() do Thunderbird pede. O releaseFolderSplitter (linha 912)
apaga a propriedade própria e devolve o estado de "disabled" que o Thunderbird pediu. Ele
roda quando o trilho expande (linha 527) e no detach() (linha 460; a chamada está na linha
497), que o uninstall() (linha 1277) roda para cada aba decorada; então desativar o addon
desfaz as duas coisas. O attach() limpa o que uma instância que não conseguiu se desfazer
deixou no splitter (linhas 297-315). O decorador já sobrepunha folderTree.focus do mesmo
jeito na 0.4.1, para o F6 chegar ao trilho (linha 446). A segunda correção: o
restoreSplitterLock (linha 709) não grava mais uma largura inline no #folderPane quando o
Thunderbird não tem trava de tamanho a refazer, o que deixava o painel expandido surdo ao
splitter até a aba recarregar. Nenhuma das duas mudou na 0.4.3 nem na 0.4.4. No
Thunderbird 161, em que o pane-splitter é o módulo pane-splitter.mjs e guarda e devolve o
próprio tabindex ao ser desativado, o hold foi conferido com teclado e mouse de verdade na
0.4.3; a 0.4.4 não muda nenhum JavaScript, então esse código é o mesmo. Recolhido, o
splitter fica com tabindex -1 e aria-disabled e o Tab pula ele; as setas e o arrasto não
fazem nada. Expandido, o tabindex "0" volta, o aria-disabled some, e as setas e o arrasto
gravam a largura do painel.

addon/content/messageDecorator.js (221 linhas) — reorganiza o cabeçalho do about:message
e, para o selo de remetente suspeito, lê o cabeçalho Authentication-Results da própria
mensagem aberta (authenticationFailure(), linhas 136-154; a leitura em si é a chamada
Trust.readAuthenticationResults(uri) da linha 144).

addon/content/SenderTrust.sys.mjs (531 linhas) — classifica o remetente como conhecido /
desconhecido / suspeito a partir de entradas locais: MailServices.ab (o endereço está no
catálogo do usuário), MailServices.accounts (é uma identidade dele), Services.eTLD
(domínio registrável, linhas 151 e 161) e o Authentication-Results da mensagem
(dmarc=fail / spf=fail, linhas 460 e 463).

addon/background.js (54 linhas) — lê storage.local e chama
browser.unfoundTheme.configure() (linha 43).
addon/options/* — página de opções (options.html 102 linhas, options.js 257,
options.css 274). Nenhum código privilegiado.

3. NADA É TRANSMITIDO

O addon não tem código de rede nenhum. Dois greps sobre todo o diretório addon/ confirmam:

  grep -rnE 'fetch\(|XMLHttpRequest|WebSocket|sendBeacon|navigator\.connection' addon/
  grep -rnE 'eval\(|new Function|setTimeout\("|innerHTML\s*=' addon/

Os dois não devolvem nada. Não há referência a script ou estilo remoto, telemetria,
servidor de atualização próprio, nem "aviso de instalação"; nenhuma biblioteca de terceiro
está embutida. As únicas URLs do addon são namespaces XML, a URL do cabeçalho da MPL e
ícones SVG em data:. "permissions": ["storage"] é a única permissão pedida.

Como o addon não coleta nem transmite nada, não há prompt de consentimento de coleta —
não há nada a consentir. A política de privacidade está colada por inteiro no campo
próprio da ATN, e a descrição da listagem traz um resumo dela. Nenhuma biblioteca de
terceiro está embutida, logo não há VENDORS.md / referência de biblioteca a conferir.

4. PREFERÊNCIAS DO THUNDERBIRD QUE ELE PODE ESCREVER (TODAS A PEDIDO DO USUÁRIO)

  • mail.threadpane.listview = 0, mail.pane_config.dynamic = 2,
    mail.threadpane.cardsview.rowcount = 3 — escritas SOMENTE por
    applyRecommendedLayout() (implementation.js, linhas 767-771), que só roda quando o
    usuário aperta o botão "Usar cartões e 3 colunas" na página de opções. Nada é escrito
    na instalação nem no início; getLayoutState() (linhas 754-766) só lê essas três prefs
    para mostrar o estado do botão. A descrição da listagem diz isso explicitamente.
  • Services.xulStore: um valor, o estado recolhido do trilho, ao lado do próprio layout
    de janela do Thunderbird (sidebarDecorator.js, linhas 241 e 249).
  • storage.local: as opções, mais a foto por conta que o usuário escolher na página de
    opções (guardada como data: URL; o cleanPhotos() do background.js, linha 18, rejeita o
    que não for data:image/png|jpeg|webp|gif;base64).

5. COMO TESTAR EM DOIS MINUTOS

  1. Perfil novo, Thunderbird 140-161, qualquer conta (uma conta de pastas locais já
     basta — não precisa baixar e-mail).
  2. Instale o .xpi. A interface muda na hora, sem reiniciar: painel de pastas e barra de
     áreas ficam grafite, a lista mostra avatares e a linha de prévia.
  3. Clique no botão de recolher no topo do painel de pastas: o painel vira um trilho
     estreito com um círculo de foto/iniciais por conta, e o splitter do painel de pastas
     fica desativado — nem o mouse nem, da 159 à 161, o Tab e as setas chegam a ele. Clique
     no botão de novo para expandir.
  4. Opções do addon: troque o Tema para Claro/Escuro, desligue avatares ou a prévia —
     tudo aplica ao vivo. O botão "Usar cartões e 3 colunas" é o único controle que mexe
     em preferência do Thunderbird.
  5. Desative o addon no Gerenciador de Complementos: a interface padrão volta na hora,
     sem reiniciar. Reative e o visual retorna.

6. SOBRE O strict_max_version

browser_specific_settings.gecko.strict_max_version é "161.*" porque o Thunderbird exige
versão máxima estrita de addon que usa Experiment API, e porque o addon lê o DOM interno do
Thunderbird, que pode mudar entre versões maiores. Publicarei versão atualizada a cada
lançamento novo do Thunderbird.

A 0.4.3 o subiu de "159.*" depois de conferir o addon no Thunderbird 161.0 (Linux, o
pacote Fedora 161.0-1.fc44, BuildID 20261126092129), e a 0.4.4 o mantém em "161.*" (a
161.0 usada na correção da lista de anexos é essa mesma). Essa conferência achou que ele
instala e liga com a verificação estrita de compatibilidade, o experimento sobe, todos os
documentos são decorados, as sete folhas que o addon injeta (addon/skin/*.css) carregam
inteiras e nada é lançado no console. A carga foi medida num documento de chrome da 161,
com cada folha aberta pelo endereço resource:// real e também analisada à parte: nenhuma
das 293 regras e nenhuma das 920 declarações contadas no texto-fonte da 0.4.3 foi
descartada pelo analisador de CSS. Repeti essa medição para a 0.4.4 no .xpi instalado: 294
regras e 924 declarações, nenhuma descartada, dos dois jeitos (a -moz-context-properties,
só de chrome, em três regras, fica no texto da regra mas o getPropertyValue() não a
mostra, e por isso essa conferência lê o texto da regra). O options.css, que só a página
de opções carrega, não entrou nessa medição. O Thunderbird 160 não foi aberto, mas as
fontes dele foram comparadas com as da 159 e da 161. Cerca de 110 nomes de classe, id,
atributo e propriedade customizada de que o addon depende continuam na 161;
aboutMessage.xhtml e aboutMessage.js são byte a byte os da 159, e o thread-card.mjs só
difere por um comentário de eslint. Dos módulos do framework de WebExtension e de
Experiments, ExtensionSupport, Schemas, ExtensionUtils, ExtensionPermissions,
ExtensionPageChild e ExtensionStorage são byte a byte os da 159, o ExtensionCommon.sys.mjs
difere por um cast de JSDoc, e o Extension.sys.mjs (tratamento de manifesto builtin_widget
e arm64) e o ExtensionParent (um windowId de runtime) mudaram de um jeito que não toca em
experiment_apis. A única mudança da 160 que chega ao código do addon é o pane-splitter.js
virar o módulo pane-splitter.mjs, e na 161 o #updateAccessibility dele guardar e devolver
o atributo tabindex; o hold do splitter funciona sem mudança, como descrito em 2. As
capturas batem com as de referência (tiradas na 158 e na 159) região por região, tirando
os horários dos dados de exemplo, o texto do corpo da mensagem no escuro registrado para a
159 e o que as correções da 0.4.3 listadas no topo tratam. Fiz essa comparação para a
0.4.3 e não a repeti para a 0.4.4, que muda só a altura da lista de anexos expandida.

A 0.4.2 o havia subido de "158.*" depois de conferir o addon no Thunderbird 159.0: ele
instala e fica ativo, nenhum dos seletores de que depende perdeu o alvo, os módulos do
framework de WebExtension e de Experiments são byte a byte os da 158, e as capturas são
visualmente iguais às da 158, tirando o texto do corpo da mensagem no escuro, que segue a
paleta nova do próprio Thunderbird. A única diferença funcional que a conferência achou é o
splitter operável pelo teclado tratado em 2.

O validador da própria ATN, no upload da 0.4.0, devolveu 0 erros, 56 avisos e 1 notice. Os
56 avisos eram todos a mesma mensagem, "Invalid nesting of selectors found": era
aninhamento nativo de CSS, e cada aviso apontava a linha de abertura de uma regra de topo
cujo bloco aninha, não um seletor inválido (sidebar.css 15, about3pane.css 14,
aboutMessage.css 8, options/options.css 8, compose.css 6, messenger.css 4, tokens.css 1). O
piso declarado é Thunderbird 140 e aninhamento nativo existe no Gecko desde o 117, então
toda versão que este addon suporta analisa isso: o CSS não tinha erro nenhum, e o aviso era
de forma, não de defeito. O único notice era o de strict_max_version "not required"
respondido acima, e nada mais apareceu: nenhum MANIFEST_FIELD_PRIVILEGED, nenhum
UNSUPPORTED_API, nenhum MISSING_DATA_COLLECTION_PERMISSIONS.

A 0.4.1 reescreveu esse mesmo CSS sem aninhamento: os 208 sítios de aninhamento das oito
folhas foram achatados trocando cada "&" pelo seletor do pai, expandindo as listas de pais.
Nenhum :is() foi introduzido, e nenhum seletor efetivo e nenhuma declaração mudaram, então
o addon tem exatamente a aparência que a 0.4.0 tinha. A 0.4.2 manteve esse CSS: nas folhas,
só mexeu em comentários. A 0.4.3 acrescentou três regras de CSS e o JavaScript que grava a
escolha Claro/Escuro no <meta> de esquema de cor do tema (ver "O que a 0.4.3 mudou" no
topo), e não mudou nenhuma declaração existente. A 0.4.4, que é a versão à sua frente, não
muda JavaScript: acrescenta uma regra de CSS e três propriedades customizadas (ver "O que a
0.4.4 muda" no topo), e as únicas declarações existentes que ela toca são a margin e a
border do #attachmentBar no aboutMessage.css, que agora leem essas propriedades e computam
os mesmos valores de antes. Nenhuma das duas traz de volta um seletor aninhado (não sobrou
nenhum "&" em folha nenhuma). Como não sobrou um único seletor aninhado, aqueles 56 avisos
não têm mais o que casar, e por isso o único achado que eu espero deste upload é o notice
de strict_max_version. Mas ainda não subi a 0.4.1, a 0.4.2, a 0.4.3 nem a 0.4.4, então
isso é o que a mudança implica, não algo que eu tenha medido.

Duas conferências, feitas na reescrita da 0.4.1, sustentam a afirmação de que a reescrita
não mudou nada. Nas oito folhas, a sequência ordenada de (at-rule, seletor, declarações)
nos arquivos achatados é idêntica, regra por regra, à do mesmo CSS passado pelo
postcss-nesting — todas as 330 regras. E o estilo computado de 7.408 elementos, medido num
Thunderbird real em cinco estados (claro/escuro x trilho recolhido/expandido, mais a barra
lateral clara), é idêntico entre a build aninhada e a achatada — essa cobre toda folha que
as janelas de email carregam, que são todas menos o options.css.

Sobre validação, para você saber que também não me pegou de surpresa: o addons-linter
público (a edição JS, v10), que o meu CI roda, dá saída diferente no pacote que você tem em
mãos; medi na 0.4.2 (10.15.0) e não o rodei de novo na 0.4.4, cujo manifest difere do da
0.4.2 só na version e no strict_max_version e cujas mudanças de código são as listadas no
topo. Ele é ferramenta do Firefox e não conhece as Experiment APIs do Thunderbird; neste
.xpi ele devolve MANIFEST_FIELD_PRIVILEGED em /experiment_apis ("privileged manifest fields
are only allowed in privileged extensions"), quatro avisos UNSUPPORTED_API (as quatro
funções do namespace unfoundTheme), um aviso MISSING_DATA_COLLECTION_PERMISSIONS e o mesmo
notice de strict_max_version "not required". O validador da ATN devolveu esse mesmo notice
na 0.4.0, e é o único achado em que as duas ferramentas já concordaram, classificado igual
pelas duas. Nenhum deles é defeito aqui: os dois primeiros são a regra de extensão
privilegiada do Firefox (mail experiment é privilegiado por definição na ATN), o
data_collection_permissions não foi declarado de propósito (está desativado no Thunderbird
e pode ser recusado como campo reservado, e o addon não coleta nada) e o strict_max_version
é exigido pelo Thunderbird para mail experiments — o contrário da regra do Firefox de onde
vem o notice.

7. MARCAS

A referência visual é o Spark Mail, da Readdle. O nome do addon não usa essa marca, nem o
resumo da listagem, nem qualquer string da interface do addon; a descrição longa a cita
uma vez, de forma descritiva, com atribuição à Readdle e declaração de ausência de
vínculo. Nenhum código, ícone ou recurso da Readdle está incluído — todo ícone do addon é
um SVG inline escrito para este projeto.

À disposição para qualquer outra pergunta, em inglês ou português —
sergio@theunfound.com.br.
```

---

## Antes de colar, confira

1. **A URL do repositório e a tag.** As notas citam
   `https://github.com/SergioVago/theunfound-theme` e a tag `v0.4.4`: publique o
   repositório e crie a tag **antes** de enviar, senão o revisor
   bate em 404 e a submissão volta.
2. **O `.xpi` enviado corresponde ao commit.** `scripts/build.sh` gera
   `dist/theunfound-theme.xpi` com `zip -X -9`, o que ajuda; rode o build a partir de uma
   árvore limpa (`git status` vazio).
3. **As contagens e os números de linha.** Foram re-derivados da 0.4.4 neste worktree. Se
   qualquer arquivo de `addon/` mudar antes da submissão, rode `wc -l` e `grep -n` outra
   vez — não ajuste de cabeça.
4. **O host do `resource://` e os atributos de raiz batem com o código.** As notas dizem
   `theunfound-theme-<instanceId>` e `unf-*`, que é o que `implementation.js` registra
   hoje (linhas 171 e 31-37). Divergência entre nota e código é o tipo de coisa que custa
   uma rodada de revisão.
5. **Os screenshots.** Já foram regerados num perfil de teste limpo, com elenco fictício
   (`tools/seed-profile.js` / `seed-senders.js` / `seed-accounts.js`): são os 15 arquivos
   de `screenshots/`, sem nenhum endereço real. Foram tirados da 0.4.0 e valem para a
   0.4.2 porque nem a 0.4.1 (a reescrita do CSS) nem a 0.4.2 (o teto 159 e as correções
   do splitter; nas folhas, só comentários) mudaram aparência nenhuma. A 0.4.3 e a 0.4.4
   mudam CSS (ver "O que a 0.4.3 mudou" e "O que a 0.4.4 muda"; a 0.4.4 só muda a altura
   da lista de anexos expandida): confira se alguma das correções altera uma das capturas
   escolhidas para a listagem e, se alterar, regere antes de enviar. Se você mexer no
   visual, regere de qualquer jeito.
   Antes de enviar, confira que as imagens escolhidas para a listagem saíram desse lote
   (nenhuma de `screenshots/tmp/`, que é rascunho) e que nenhuma mostra endereço, nome de
   conta ou assunto de mensagem de verdade.
6. **O resultado do validador da ATN.** A seção 6 diz o que se espera do upload ("só o
   notice de strict_max_version") e avisa que isso não foi medido. Se o upload da 0.4.4
   devolver o relatório do validador antes de você colar estas notas, troque a
   expectativa pelo resultado real nas duas línguas, como foi feito com a 0.4.0.
7. **O addons-linter e o aninhamento na 0.4.4.** A seção 6 diz que o addons-linter foi
   medido na 0.4.2 e que a 0.4.4 não traz de volta nenhum seletor aninhado. Rode
   `npx addons-linter@10 dist/theunfound-theme.xpi` no pacote da 0.4.4 e confira que a
   lista é a mesma da seção 6; confira também que nenhuma folha da 0.4.4 voltou a
   aninhar seletor. Se qualquer um dos dois divergir, corrija o texto nas duas línguas.
