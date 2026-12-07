# Portfolio draft — check receipt

Revision: November 19, 2026. Assistant-performed checks; no human reviewer is claimed.

## Passed locally

- Parsed three HTML pages: index.html, career.html and resume.html.
- Checked local file references, anchor destinations and duplicate IDs: passed.
- Confirmed layout controls and résumé/profile sections exist.
- Desktop browser: visually inspected A (project cards), B (editorial list), and résumé.
- Clicked B: URL changed to ?layout=b and selected state changed.
- Compared main.textContent before/after the layout switch: identical.
- Expanded the Career Fieldnotes case study: evidence and next-step content appeared.
- Followed Résumé navigation and opened resume.html: visible draft with honest unfinished fields.
- Followed Profiles navigation: GitHub and both repository links present; LinkedIn visibly pending.

## Publication

- Earlier GitHub Pages run succeeded: https://github.com/ab2855/IS218-Portfolio/actions/runs/43285793454 .
- Review 2 content commit d58220c2e5e0cb5d3b2de20766db524ca1acb840 deployed successfully: https://github.com/ab2855/IS218-Portfolio/actions/runs/44579316119 .
- Live GitHub Pages portfolio opened in the browser on November 19 and showed the new draft.
- Direct HTTP checks returned 200 for the portfolio, résumé page and companion game research site; expected portfolio/PanicType content was present.
- Saved Sites publication also succeeded for the same draft. Its existing owner-only access was preserved. Use the public GitHub Pages URL for class review.
- Companion game research URL returned 200; its application claims were not retested because the repository is plan/SPEC only.

## Not run / not complete

- Real classmate task, issue feedback, owner response and reviewer retry.
- Owner confirmation of résumé details and demonstrable skills.
- LinkedIn link (URL not supplied).
- Mobile device checks, cross-browser tests and a formal accessibility audit.
- Browser print/PDF and Markdown download behavior.
- Fresh verification of November 11 employer descriptions.
- Full linked course-page instructions (retrieval unavailable); the supplied November 19 clarification controls this draft.

## Repeat

Serve dist/ with a static server. Open ?layout=a and ?layout=b.
In both options locate Work, Résumé and Profiles. Expand a case study.
Confirm identical content and working evidence links. Have a human reviewer
record the actual task result in GitHub, then retry an accepted change.


## Résumé update — November 19

Source: owner-supplied résumé PDF and LinkedIn URL. Education, dates, roles, skills, CurlQuest and activities transcribed with light wording edits. Public HTML and Markdown omit phone/email and do not publish the original PDF. Shared index contains the LinkedIn link for both layouts. Employment and skills not independently verified; LinkedIn destination and print/download behavior not tested. Earlier missing-detail entries describe the pre-update draft.

## Integrated Build — November 30

These checks apply to the Integrated Build update, not automatically to every previous revision.

| Check | Actual result |
| --- | --- |
| Keyboard entry | Tab reached skip link; Enter moved to main; next Tab reached the work action. Visible burgundy/rose focus outline inspected. |
| Keyboard case study | Enter opened Work; three Tabs reached first disclosure; Enter expanded it. Continued Tab order included creative project, CurlQuest, group status, and résumé. |
| Keyboard résumé | Enter on Open résumé draft loaded resume.html. |
| Profile tab order | From Profiles anchor, Tab reached GitHub; next three Tabs reached portfolio repository, creative repository and LinkedIn. |
| Narrow layouts | Desktop iframe outer width 390 CSS px, usable width 375. A, B and résumé each measured clientWidth=scrollWidth=375. CurlQuest disclosure opened and text remained readable. |
| Physical phone | **Not run.** Narrow iframe is not a phone/device test. Owner/classmate should record device, browser, task and result. |
| CurlQuest live project | HTTP 200 on November 30. |
| Creative research live site | HTTP 200 on November 30; no application implementation or game test inferred. |
| GitHub profile | HTTP 200 on November 30. |
| LinkedIn | Automated request returned HTTP 999. Link uses owner-supplied URL; destination not manually verified. |
| Group case study | Ashlee confirmed that the group has not started. No implementation or personal group contribution claimed. |
| Human review/retry | Owner reported that a classmate loved the current design. This is design-preference feedback, not a task-based usability result. Specific task review and retry pending in [issue #2](https://github.com/ab2855/IS218-Portfolio/issues/2). |
| Endorsements/impact claims | No testimonials, audience-study results or measured impact added. Personal work attribution grounded in supplied résumé and inspected CurlQuest source. |

Local file references, anchors and unique IDs passed across three HTML pages. [Exact external-link receipts](checks/integrated-build-2026-11-30.json) retain all statuses, including any transient 503 responses and a single retry. An HTTP 200 on a GitHub URL does not validate a Markdown heading that is added in this same revision. No full accessibility audit, assistive-technology session or cross-browser suite is claimed.


## Owner clarification — November 30

Group has not started; status wording updated accordingly. Classmate design praise recorded as owner-reported feedback without inventing a reviewer name, task result or retry. LinkedIn is already present in shared index and résumé; only manual destination verification remains open.

## Navigation feedback and placeholder fix — November 30

Accepted owner-reported classmate observation: design is pretty, but there are too many tabs. Portfolio primary links reduced from five to three; career links reduced to four; Project hub provides the checkpoint and documentation links. Outdated career-page placeholders replaced with the actual repository, existing README record, PanicType research and issue #2. Group label is Under construction; implementation remains unstarted. Same-reviewer retry remains pending. This copy/navigation update does not establish new physical-phone or usability results.


## Mobile refinement — December 3, 2026

- Passed: all 20 page/viewport combinations (A, B, career, résumé × 320/375/390/768/1440px iframe width) had no document-level horizontal overflow. Browser scrollbar reduced content width by 15px; measured widths were 305/360/375/753/1425px respectively.
- Visually inspected: narrow portfolio, career and résumé screenshots; readable text and stacked actions retained the burgundy design.
- Keyboard activation: Enter on Explore my work reached #work.
- Not run: physical-device/browser testing, a complete fresh keyboard audit, LinkedIn destination review or classmate retry. Earlier receipts remain historical.

## Improve and Hand Off — December 6, 2026

- Passed local static check across index, career and résumé: local asset/file links, fragments and duplicate IDs. Zero errors. Temporary QA page removed before packaging.
- Desktop browser iframe rendering: portfolio A, B and résumé at outer widths 320/390/768/1440px; all 12 loaded combinations had document clientWidth equal to scrollWidth (305/375/753/1425px after scrollbar). This is not a physical-phone test.
- Enter activated Explore PanicType. Enter on both PanicType and Bench & Bolt summaries opened both disclosures. At usable 375px width, expanded content still had scrollWidth=clientWidth=375.
- Inspected narrow expanded PanicType screenshot and page accessibility/DOM output for the new hub, group evidence, leadership, résumé and profile links. A role-based summary selector initially failed; using the observed native summary elements succeeded. No app defect inferred from that selector failure.
- Read current PanicType README, integrated evidence and project record, plus Bench & Bolt source, tests and project record. Existing game and group test receipts are historical; neither application's test suite was rerun for this portfolio content change.
- LinkedIn's exact owner-supplied profile URL redirected to an authentication wall. No profile photo or NSBE event photo was downloaded; no image-based identity or endorsement claim was made.
- Not run: physical-device test, complete fresh keyboard audit, human reviewer retry, independent verification of owner résumé/NSBE claims. Canvas-only content remains inaccessible.

## Supplied portrait — December 7, 2026

Original WebP copied unchanged into site assets. Desktop browser screenshot verified introductory portrait framing and full leadership photo; both images loaded. Descriptive alt text and intrinsic dimensions supplied. Responsive CSS constrains the photo to its container. No fresh physical-phone test or classmate retry was performed for this photo update.

## Portfolio / Course Record separation

Passed local file/fragment/duplicate-ID checks across four HTML pages, with legacy homepage fragments explicitly handled by the redirect script. Confirmed the three course-only headings are absent from the homepage and retained on Course Record. JavaScript syntax passed. Browser checked keyboard Enter into Course Record, return to Portfolio, the old #improve-and-hand-off redirect and the new homepage screenshot. No fresh physical-phone or classmate retry was performed.

## Career review cleanup

Source audit passed across every public HTML page: Project links & review status, Reader task and Reviewer task occur only in Course Record. Career review content preserved under #career-review. JavaScript syntax passed. No new physical-phone or peer retry is claimed.

## Professor-feedback demo update

Passed: only two project articles, no image elements on the homepage, Let's Connect with three professional links, local file/fragment checks, race.js and browser model syntax. Bench & Bolt model tests passed valid input, rejected blank/unsupported/overlong input, invalid Pending review → Completed, accepted/completed handoff and serialized persistence. Browser walkthrough created Rider Demo, rejected direct completion, accepted/completed it and retained the Completed handoff after reload. The owner screen is simulated; browser storage is not a server permission boundary. No teammate/classmate retry, real-phone check, hosted account persistence or shared customer/owner database is claimed. PanicType hosted guest gameplay is checked separately after publication.

## Reference-inspired retro styling

Browser viewport checks: A/B portfolio, résumé, career and Course Record at 320, 390, 768 and 1440px iframe widths. All 20 loaded documents had scrollWidth equal to clientWidth (305/375/753/1425px after scrollbar). Inspected desktop and narrow homepage screenshots; shortened overflowing titlebar text through CSS ellipsis after the narrow inspection. Retained focus styles, reduced-motion behavior and print rules. No new real-phone or reviewer-retry claim.
