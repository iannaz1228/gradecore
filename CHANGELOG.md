# Changelog

Versions are `major.minor.patch.build`. The same notes appear inside the app
under **Settings ▸ About**, and in the card GradeCore shows the first time it
runs after an update.

## v1.0.0.36

**Always on top, student photos on every list, and names in capitals.**

- **Always on top.** A pin button beside the moon in the top bar keeps
  GradeCore in front of every other window — Excel included — even while you
  click in the other app. Press it again to let other windows cover
  GradeCore. It is remembered the next time GradeCore opens.
- **Student photos on the lists.** A student's photo now shows beside their
  name on Students, the class roster, Grades, score entry, attendance, Top
  Performers, groupings, the dashboard and search — with their initials when
  there is no photo.
- **Student names in capitals.** Names are written in capitals everywhere —
  class records, grade sheets, exports and slips — however they were typed
  or imported, ñ included. Names already saved in small letters are
  converted the first time this version opens, and the name boxes type in
  capitals.

## v1.0.0.35

**Grade emails send in the background.**

- **Keep working while grade slips are emailed.** Pressing Send now closes
  the window straight away and the slips go out in the background — create
  assessments, encode scores, or send another section's slips while they
  do. Batches queue up and go out one after another.
- **Progress at the bottom right.** A small pill shows how far the sending
  has got on every page. Open it to see each batch, who could not be
  reached and why, and to **Stop after this one**, **Retry** the ones that
  failed, or **Dismiss** a finished batch. A message says how each batch
  went when it finishes.
- A single student's slip, sent from their record, goes out the same way.
- Sending the same class twice is prevented while its slips are still
  going, and closing GradeCore mid-send asks first, saying how many are
  still to go.

## v1.0.0.34

**Every semester starts fresh, and restoring is clearer.**

- **Each semester has its own records.** Programmes, sections, subjects and
  students now belong to a semester. A new semester starts empty — add or
  import its sections, subjects and students — and deleting anything in one
  semester never touches another. Before, a second semester opened onto the
  first one's setup, and deleting a subject there deleted it, with its
  classes and scores, from the first semester too.
- **Your existing records are split automatically** the first time this
  version opens. Anything both semesters used — a section, a subject, a
  student — becomes a separate copy in each, with every class, enrolment,
  score and attendance mark kept with its own semester. Nothing is lost, and
  a copy of the database is saved beside it first. Backups and checkpoints
  made with an older version are split the same way when restored.
- **Clearer restores.** Safety checkpoints are called **Before a restore**,
  with what was being restored written underneath, and every checkpoint says
  how it differs from your records now — "Restoring brings 3 more classes,
  1696 more scores than now". A checkpoint leaves the list once it has been
  restored, and every page shows the restored records straight away, with
  no need to switch semesters.
- A closed semester now keeps its own students, sections and subjects
  unchanged too.
- Fixed: an error after deleting a subject from Academics.

Note: once this version has opened your records, older versions of
GradeCore cannot read them — keep using this version or newer.

## v1.0.0.33

**A cleaner sidebar hover.**

- **Fixed: hover trails in the sidebar.** Moving the mouse down the sidebar
  could leave grey highlights behind on items the pointer had already left —
  most often when the sidebar was scrolled, on a busy computer. Highlights in
  the sidebar, on **Exit GradeCore** and in the Settings section list now
  appear and disappear instantly and leave nothing behind.

## v1.0.0.32

**GradeCore fits your window, and entering scores gets the whole screen.**

- **Fits any window.** Text, icons, buttons, tables and dialogs are now drawn
  to fit the window — smaller on a laptop or Windows tablet, or when you make
  the window smaller — and adjust live as you resize it. Larger windows stay
  at 100%. Choose **Auto (fit this window)**, **Compact**, **Standard (100%)**
  or **Large** in **Settings ▸ Appearance ▸ Interface size**, or press
  **Ctrl + minus** / **Ctrl + plus**, and **Ctrl + 0** for Auto. This replaces
  the fixed percentages from v1.0.0.31, which now read as Auto.
- **Full view for entering scores.** On a shorter window, opening an
  assessment's score sheet hides the menus, top bar and class header so the
  students fill the screen — about four times as many rows on a laptop. The
  class and section show beside the assessment's title. Use the full-view
  button beside **Edit**, or press **Esc**, to bring the menus back; your
  choice is remembered.

## v1.0.0.31

**A fresh start each semester, finished semesters kept safe, and a size for every screen.**

- **Close a finished semester.** Once its grades are final, choose **Close
  semester** from the semester's menu in **Academics ▸ School years**. Its
  classes stay fully viewable — rosters, attendance, scores, grades, printouts
  and exports — but nothing in them can be added, changed or deleted, not even
  by accident, until you **Reopen** it. Class pages show a banner and the
  editing buttons are greyed out.
- **Each semester starts fresh.** The Dashboard now counts only the active
  semester's students and subjects, Notes shows that semester's class notes
  (and your general ones), and **Show all** on Class Records adds only that
  semester's archived classes. Last semester's records are all still there
  when you pick it in the sidebar.
- **Copy a grading setup.** A new class can start from another class's
  periods, categories, weights and scale — last semester's, for instance — and
  **Grades ▸ Grading Setup ▸ Copy from…** does the same for a class that
  already exists. Work already recorded stays where it is; if copying would
  delete anything, nothing is copied and you are told what is in the way.
- **Fixed: grading setup at 200%.** On some computers, adding a class could
  create its periods and categories twice, so the weights totalled 200%.
  That no longer happens, and classes it already happened to are repaired
  automatically the first time this version opens — assessments and
  attendance filed under the extra copies are moved, not lost.
- **Fixed: invisible title-bar buttons in light mode.** Minimize, maximize and
  close are now clearly visible in both light and dark mode.
- **Interface size.** **Settings ▸ Appearance ▸ Interface size** makes text,
  icons, tables and dialogs smaller or larger together. **Auto** fits
  GradeCore to small screens such as Windows tablets; **Ctrl + minus**,
  **Ctrl + plus** and **Ctrl + 0** work anywhere. The window can now always be
  made to fit a small screen.
- **Loading-screen sound.** The intro now plays with its sound, at the Sounds
  volume. Turn it off in **Settings ▸ Appearance ▸ Sounds**.

## v1.0.0.30

**Guided help, safer changes, and backups that look after themselves.**

- **Guided help everywhere.** Every page and class tab has a **?** beside its
  heading: what it does, what it needs first, how its main jobs are done, and
  a walkthrough that points at the real buttons. A first-run **guided setup**
  takes a new teacher from an empty app to a first grade sheet, waiting while
  each step is actually saved — nothing is filled in for you. The semester
  setup checklist ticks itself from what is saved, and everything can be
  replayed from **Settings ▸ Help & Tutorials**.
- **Click sounds.** A soft click on buttons, tabs and menus, and a chime when
  a walkthrough step is done — three click styles, a volume slider, or off,
  in **Settings ▸ Appearance ▸ Sounds**. The sounds are free CC0 recordings
  by Kenney.
- **Backup & Recovery.** Weekly backups are made automatically while
  GradeCore is open — checked when it starts and every hour — into a folder
  you choose, verified before they count, keeping the newest 8 by default.
  Named **checkpoints** let you roll back to a moment you chose; every restore
  shows what it will replace, saves a safety checkpoint first, and either
  completes in full or changes nothing. Backup files now carry a format
  version and a fingerprint that is checked before restoring, and the PIN
  that locks GradeCore is no longer included in them.
- **Stronger confirmations.** Deleting, archiving and restoring now name the
  record, count what goes with it — "and 412 scores" — and say whether it can
  be undone. Permanent deletions ask you to type DELETE and offer a
  checkpoint first. Every critical action is written to an **audit history**
  kept apart from your records.
- **Search in Grades.** Find a student by name or student number, without
  changing any grade or average. The student column now stays in place
  while the scores scroll sideways.
- **A simpler grade sheet.** The Midterm, Final term and combined grade
  sheets now show only Student Name, the numerical grade and the remark —
  the same Point Grades the Grades tab computes. A missing grade reads
  NO GRADE, never a zero, and the heading says which sheet it is.
- **Correct one score from a student's record.** Open a student from Grades
  or Students and select any score to change it. Finalized periods stay
  locked, and a score changed elsewhere in the meantime is never silently
  overwritten. The change is recorded with its old and new value.
- **Schedule conflicts warn instead of refusing.** An overlapping meeting
  time shows the class, section, day and time it clashes with; **Cancel and
  Edit**, or **Proceed Anyway** on purpose — which is recorded.
- **Fits smaller tablets.** Pages, tables and dialogs were checked at 768,
  800, 1024 and 1280 pixels wide, including short landscape screens. Wide
  tables scroll sideways in their own frame, and pages scroll instead of
  crushing their tables.
- A new **Top Performers** icon.

## v1.0.0.29

**Dropped students stay off the score sheet.**

- A student **marked as dropped** in a class no longer appears when scores are
  encoded — not in the list, the downloadable score sheet, an import or
  **Fill blanks**. The scores they already had are kept, and marking them
  active again brings them back.
- The **Encoded** count on the assessments list, the class overview, the
  Assessments page and the class report now counts only the students still in
  the class — so an assessment reads complete once everyone remaining has a
  score, instead of sitting one short for the rest of the term. Average,
  highest and lowest follow the same students.

## v1.0.0.28

**Groupings leaves room for the groups.**

- The **unassigned students tray** no longer grows downward with however many
  names are waiting. It scrolls sideways instead, one row tall whether there
  are three students left to place or thirty — so the groups underneath it,
  the actual place a student gets dragged to, always have the room they need.
- Attendance gets a **Mark all absent** button next to Mark all present, for a
  day the whole class was out, or to undo a mark-all-present that was not
  meant for everyone — both now a single click instead of every row by hand.

## v1.0.0.27

**The Enrol button stays where you can reach it.**

- Enrol Students kept its candidate list at a fixed height, whatever the
  window's own height was. On a shorter screen that pushed **Select all**,
  **Whole section** and **Enrol** themselves past the bottom of the dialog and
  off the screen — reachable by no amount of scrolling, because the dialog
  itself had overflowed, not the list inside it. The list now gives up
  whatever room the button bar needs first.

## v1.0.0.26

**A second semester starts fresh.**

- Editing a class no longer lets its **Subject, Section or Semester** be
  changed. Doing that used to move the class's whole history along with it
  instead of starting a clean workspace — a class edited into a new semester
  carried every assessment, score and attendance record it already had, which
  looked like the new semester came pre-filled with the old one's grades.
  Teaching the same subject to the same section next semester now always
  means opening a new class from Class Records; the identity of an existing
  one is fixed once it is made.
- An assessment that already had scores encoded could open with **every cell
  blank**, needing to be closed and reopened before the scores showed. The
  roster and the scores load separately, and whichever arrived first used to
  lock the sheet before the other had a chance to fill it in. Both are now
  waited for before anything is shown.

## v1.0.0.25

**Everything fits on a 13-inch laptop.**

- Buttons along the top of a page no longer **run off the right-hand edge** on
  a smaller screen. Import Excel and Add Student on the Students page were the
  first to go; they now move onto a second line instead of being cut off where
  nothing could reach them.
- GradeCore can now be **resized to fit your screen**. It used to refuse to get
  smaller than a set size, and on a laptop running at 125% or 150% text scaling
  that size was taller than the screen itself — so the bottom of the window sat
  below the display and dragging the edge could not bring it back.
- Inside a class, the **row of tabs** scrolls to whichever one you are on,
  shades the edge to show there are more, and follows the mouse wheel. Opening
  Notes on a narrow window used to look like nothing was selected at all.
- The class title, its schedule and its student count now **wrap onto the next
  line** rather than pushing each other off the edge.
- The **grade slip composer** fits the screen it is opened on. At its old fixed
  size the buttons along the bottom were off the display on a smaller laptop.
- A long **instructor name** no longer stretches the bar across the top of the
  window.

## v1.0.0.24

**The window opens where you can reach it.**

- On a smaller laptop GradeCore opened **larger than the screen**, which put the
  title bar above the top edge — so the minimise, maximise and close buttons
  could not be reached, the edges could not be dragged, and there was no title
  bar left to double-click. The window is now kept inside the screen it opens
  on, whatever size that screen is.
- The **title bar follows GradeCore's own theme** rather than Windows'. On a
  laptop set to the light Windows theme it used to come up white, with white
  buttons, above a very dark app.

## v1.0.0.23

**Scores can come straight from the spreadsheet you marked in.**

- **Import scores** on any assessment reads a marked `.xlsx` or `.csv` and
  fills the cells. You see exactly what it will do first — who matched, who
  needs a look, and who the file never mentioned — and nothing is saved until
  you are happy with it.
- It matches on the **student number** where the file has one, and on the name
  where it does not. Either order, any capitalisation, accents and middle
  initials included. Anything it is not sure about is handed back rather than
  guessed — a grade is not worth a lucky guess.
- Two rows for the same student now stop and ask instead of the later one
  quietly winning, and a workbook with a tab per quiz says which sheet it read.
- **Download the class as a score sheet** if the quiz is not marked yet. It
  comes back with the student numbers, so every row matches exactly.
- A score outside 0 to the perfect score can no longer be saved, whether it was
  typed or imported.
- A long **category** name no longer runs across the next column in the
  assessments list.
- **Settings ▸ About** opens on the current version, with earlier releases a
  click away instead of stacked out in full.

## v1.0.0.22

**GradeCore tells you when there is an update.**

- A new release now turns up in your **notifications** and puts a **dot on
  Settings**, instead of waiting for you to think to go and look. Nothing
  downloads or installs until you say so, and each release is only mentioned
  once.
- **Settings ▸ About** has a switch for it. This is the only thing GradeCore
  sends on its own — turned off, it stays completely offline.
- The **notification badge** counts everything in the feed. It used to stop at
  12 however busy the day had been, and the panel showed only that many; it now
  holds the full history.
- Entries recorded in the same second no longer come out in a jumbled order —
  enrolling a section, which logs two at once, could show the older one first.
- The **Grade Sheet** on the Reports page has the Combined / Midterm / Final
  switch it already had inside a class. The same card was offering the choice
  in one place and not the other.

## v1.0.0.21

**Ties share a place, and everything prints in Times New Roman.**

- **Top Performers** groups the class into places — Top 1, Top 2, Top 3 — and
  everyone on the same grade sits together in one of them. Three students tied
  at the top are all Top 1, and the next student is Top 2 rather than Top 4.
- A **search box** beside the period picker finds a student by name or number
  without moving anybody: whoever you search for keeps the place they actually
  hold.
- A grouping can be saved as a **PDF** from the board — two groups to a row
  with the members numbered, ready to hand out or pin up.
- Every printed document is now set in **Times New Roman**, with the "Republic
  of the Philippines" line in **Algerian**, so a class record looks like the
  form it replaces. The letterhead preview in Settings shows the same faces.
- The **Table of Specifications** sits centred on the page, and its seals sit
  either side of the school name instead of out at the margins.

## v1.0.0.20

**Scores save themselves.**

- Encoding a class no longer waits for anybody to press **Save**. Scores go to
  the record about a second after you stop typing, and a line beside the
  tallies says whether they are on their way, saved, or being held back — so
  you never have to wonder.
- Closing the sheet saves whatever was typed in the last second first, which is
  exactly the work a shut window used to take.
- Stepping to the next assessment with the arrows saves the one you are
  leaving. It used to throw it away as completely as closing the window, only
  more quietly.
- A score higher than the paper is worth still will not save, and the status
  line says so rather than pretending otherwise.

## v1.0.0.19

**A Table of Specifications can use all six Bloom's levels.**

- **Evaluating** and **Creating** are available now, and each paper chooses
  which levels it is built on — the **levels** button beside Presets. Papers
  already written keep the four they were written with, so nothing finalized
  changes.
- The matrix grows with the choice: the wizard, the totals, and the printed
  page, where the columns narrow so six still fit.
- The per-topic grid has column headings at last. Four identical number boxes
  with nothing above them gave no way of telling which one was Remembering.

## v1.0.0.18

**Report a bug without leaving GradeCore.**

- **Help & Support** can now send your message straight out, instead of handing
  it to a mail app and hoping one answers. It goes from your own account — the
  one set up under **Settings ▸ Email** — so a reply comes back to you rather
  than disappearing into a mailbox you cannot see.
- Opening your mail app and copying to the clipboard both still work, so
  nothing is lost if you have not set up email.

## v1.0.0.17

**Grade slips can be emailed, and the class can see who is top of it.**

- Email a student their grade slip from the slip itself, or send a whole class
  from **Reports**. Each student receives only their own, attached as a PDF,
  and nothing goes out until you say so.
- Set it up under **Settings ▸ Email** — Gmail, Brevo, or your own mail server.
  Each keeps its own sign-in, so setting one up never disturbs another, and
  **Test connection** signs in without sending anything, so a wrong App
  Password is found there rather than halfway through a class.
- A student with no address, an unusable one, or one shared with somebody else
  is never quietly skipped: the Students page counts them, and a bulk send
  names every one before it starts.
- Every attempt is kept, successes and failures alike, with the address it
  actually went to.
- New **Top Performers** tab inside a class: everyone whose grade lands between
  **1.00 and 1.90**, however many that is, with the three highest marks on a
  podium and the list downloadable as a PDF on your letterhead. Early in a
  term, when only a handful of scores are in, it says so and holds the medals
  back rather than crowning whoever was marked first.
- **Backups now carry your letterhead.** The school seal, the department seal
  and your photo travel with the file and are put back pointing at the right
  place, even on a different computer. Older backups still restore.

## v1.0.0.16

**Searching during attendance no longer marks anyone.**

- Looking for "Alvin" while taking attendance used to mark somebody **Absent**
  on the A and **Late** on the L, walking down the roster as you typed. The P,
  L, A and E shortcuts now stand aside while you are typing in the search box.
- Press **Enter** in that search box to hand the keyboard back to the list, so
  marking carries on without reaching for the mouse.
- Worth a look: if you searched during an earlier meeting, a student may be
  sitting on a status you never chose.

## v1.0.0.15

**The New Programme form shows a programme.**

- It suggested "CC 101" and "Introduction to Computing" — a subject, and the
  opposite of what the same dialog says one line above. It now suggests
  **BSIS** and **Bachelor of Science in Information Systems**.
- A subject's description no longer calls itself a course description; a course
  is a degree programme everywhere else in GradeCore.

## v1.0.0.14

**Finding one student in a class of eighty-seven.**

- Search the score sheet by name or student number, and narrow it to the
  students still missing a score, the highest, the lowest, or everyone below
  the passing mark. The **Highest** and **Lowest** tallies are the quickest way
  in — tap the number to see exactly who is on it, tap it again to come back.
- The row you are typing in now stands out from the rest and follows you down
  as you press Enter, so glancing at the paper and back no longer costs you
  your place.
- Narrowing the list never narrows what is saved: **Save** still writes every
  student, filtered or not, and the row you are editing stays put even when it
  no longer matches the filter.
- **Needs Attention** on a class Overview lists everyone it has flagged, worst
  first, and each name opens that student. The card used to show six and simply
  count the rest.
- The Overview reads tighter, with **Scores To Encode** moved across to fill the
  empty half, and the quick actions have lost the boxes around their icons.
- **Add period**, **Add category** and **Save** in the grading panel answer the
  pointer now instead of sitting still.
- Fixed: opening a score sheet before its class list had loaded left a sheet of
  blank rows that could not be typed into.

## v1.0.0.13

**Closing is instant, and the week starts on Sunday.**

- GradeCore took about ten seconds to disappear after you confirmed you wanted
  it closed. It was ending its own message loop without letting the window shut
  down properly, so the app sat there with nothing left to show. It now closes
  the ordinary way and is gone in under half a second.
- The weekly timetable was drawn Monday to Saturday, which left **Sunday** off
  the grid — a Sunday class could be saved and then never seen again. The week
  now reads Sunday through Saturday everywhere it is shown.
- Removing a meeting time from the schedule asks first. It sits next to Edit
  and took the time off the timetable the instant it was clicked.

## v1.0.0.12

**GradeCore has a way out of its own.**

- **Exit GradeCore** sits at the foot of the sidebar and in the profile menu,
  with its own icon.
- Closing now asks first — and the window's own **X** asks the same question,
  so a stray click on the corner of the screen no longer shuts the app down
  mid-encoding.
- **Your profile** and the lock entry in the profile menu carry drawn icons
  like the rest of the app.

## v1.0.0.11

**A score cannot be higher than the paper is worth.**

- Type 455 into a quiz marked out of 50 and the cell turns red, the percentage
  reads in red beside it, and **Save** will not run until it is corrected. A
  mark above the perfect score used to be quietly halved into the record, where
  it inflated the class standing all the way to the final grade.
- The record itself now holds every score between zero and the perfect score,
  whichever way it arrives.
- **Add period**, **Add category** and **Save** in the grading panel look like
  buttons now instead of plain words.
- Bigger icons in the sidebar, on the class tabs and across the dashboard,
  where the tinted plates behind them are gone so the drawings themselves can
  be seen.

## v1.0.0.10

**Meeting topics stay put.**

- A meeting you had given a topic went back to reading **Meeting 3** the moment
  you recorded its attendance. The topic was being saved and then written over
  a breath later by the switch that counts the meeting towards grades. It is
  not any more.
- The same erasing hit a meeting the moment it was created with a topic, and it
  took the meeting length with it.
- Topics that were already lost cannot be recovered — they were overwritten
  rather than hidden — so they will need typing once more. They will stay this
  time.

## v1.0.0.9

**The Attendance Sheet report has its icon back.**

- The **Attendance Sheet** card in Reports was still drawing a plain symbol
  while every card around it had its own. It now shows the attendance icon —
  the clipboard with ticks.
- Underneath, an icon name that did not match anything used to fall back to a
  plain symbol without saying so, which is how one card went unnoticed.
  GradeCore now refuses to build against a name that does not exist, so it
  cannot happen quietly again.

## v1.0.0.8

**You can see at a glance which classes are online.**

- The weekly timetable marks every block with the icon for how that class meets
  — a classroom door, a camera, or both for a blended class — and the mark
  grows with the block, so a three-hour class carries a big one and a half-hour
  class still fits.
- The same mark, at a readable size, on class cards, in the workspace header, on
  the dashboard's next class and in the **Online** / **Face-to-Face** pills.
- **Assessments**, **Gradebook** and **Groupings** show their icon on every
  class card. All three are built from one grid, which is why they were the
  last to change.

## v1.0.0.7

**GradeCore has its own icons now.**

- Forty-eight icons drawn for GradeCore replace the stock symbols across the
  app — the sidebar, the tabs inside a class, every report card, the settings
  pages, the dashboard and every empty page.
- A class now shows how it meets with an icon of its own: a classroom door for
  face-to-face, a camera for online, and both together for blended. They are
  clearest in the **Class Schedule** dialog, where the three sit side by side.
- Exports carry their own marks — a PDF file, an Excel sheet, a printer — and
  the exam paper's answer key has one too.
- The smallest places keep the plain symbols on purpose. A drawing at twelve
  pixels is a smudge, so timetable corners, chevrons and tick boxes are left as
  they were.

## v1.0.0.6

**Grades now answer to the college's own E-Class Record.**

- Every transmutation and every point grade was checked against the E-Class
  Record workbook — all 1070 of its cells and all 26 rows of its point table.
  The formula was already right: a grade is **(score ÷ total) × 50 + 50**, so
  35 out of 50 is 85.
- A point grade now reads the percentage as it is shown. A grade printed as
  92.00 used to be given the point for 91.
- **75 is a hard floor**, as the record has it: there is no point grade beneath
  it, so nothing can be marked passing with a 5.00 beside it. A class may still
  set a stricter mark of its own.
- The Gradebook reads the pass mark and the transmutation base from the class
  instead of assuming 75 and 50 — the passing tally, the class average and the
  row colours all follow the setup.
- The Gradebook sheet now fills the window instead of stopping short and leaving
  a slab of empty card beside it, and the class-average row sits under the
  columns it belongs to.
- Encoding a score reaches the **Assessments** list straight away. It used to
  keep showing "0/84" and no average until you left the page and came back.
- **New paper** inside the exam papers folder opens the form again.
- The grade distribution chart no longer stacks one label per student down its
  side.

## v1.0.0.5

**Write your midterm and final in GradeCore, then print the paper and its
answer key.**

- **Reports ▸ Exam Paper ▸ New** starts a paper from a Table of Specifications.
  Every number arrives knowing what it is for — the cognitive level, the content
  area and the competency you placed there — shown above the question as you
  write it, so the paper cannot drift from the blueprint it was approved
  against. A paper can also be written free-hand, with no blueprint.
- Multiple choice, true or false and fill in the blank, with a picture on a
  question or on any option.
- Paste a whole question from your Word file — the stem and its options together
  — and GradeCore offers to split it into the fields. An asterisk on an option
  marks it as the correct answer. Pasting a list into one option fills the
  options from there down.
- The keyboard does everything: **Enter** runs down the options and on to the
  next question, **Ctrl** and a number ticks the answer, **Ctrl+D** duplicates
  an item, **Backspace** on an empty option removes it. Every keystroke saves
  itself, and the header says so.
- The printed paper builds its own parts from the types you chose —
  **I. MULTIPLE CHOICE**, **II. TRUE OR FALSE**, **III. FILL IN THE BLANK** —
  each with directions of its own and a blank before every number for the
  student to write on. Rename any heading or rewrite its directions on the
  question that opens the part; leave them and the standard wording prints.
  Item numbers always stay where the blueprint placed them.
- The answer key is a separate PDF, laid out in the same parts, with a coverage
  summary of what the paper actually tested against what the blueprint planned.
- The paper and the key always print A4 portrait, whatever the printer was last
  set to.

## v1.0.0.4

**Your timetable now says where each class actually meets.**

- Every class on the weekly schedule is marked **Face-to-Face** or **Online** —
  an icon on the timetable block, the room or "Online" underneath it, and a full
  label in the list view, on class cards and in the workspace header. Classes
  recorded before this show as Face-to-Face until you edit the slot.
- Grade sheets can now be generated for one grading period on its own.
  **Reports ▸ Grade Sheet** has a Combined / Midterm / Final switch: a period
  sheet shows every component with its weight, the raw score and the total
  midterm or final grade to submit. Print, PDF and Excel all follow the switch.
- **Settings ▸ Help & Support**: report a bug, suggest an improvement or ask a
  question. GradeCore composes the mail — with your version and Windows build
  attached — and hands it to your own mail app. A copy goes to your clipboard
  every time, so nothing is lost if no mail app answers.
- **Buy me a coffee** — GCash, Maya, PayPal and MariBank, each with a copy
  button. Nothing in GradeCore is behind a payment and nothing ever will be.
- Adding a subject or opening a class with no semester set now offers to set up
  the school year and semester there and then, instead of letting you fill in a
  form that could not be saved.
- Two schedules that overlap are refused, whatever their mode — you cannot be in
  a room and online at the same hour. The clash is named, so you can see what
  you are colliding with.
- **Settings ▸ Security** can lock GradeCore after a stretch of inactivity —
  2 minutes to 2 hours — once a PIN or password is set.
- A section's name is now assembled from its programme, year and block rather
  than typed, so the same section can never be spelled two ways.
- Picking a section from the "+ Section" list works without typing first.
- In Academic Management, a programme's "Full Name" is now called
  **Description**.

## v1.0.0.3

**Groups now change on screen the moment you change them.**

- Deleting, adding or renaming a group updates the board straight away. The
  delete was always saving — the board simply kept showing the old groups until
  you left the page and came back.
- Swap two students between groups: press **⇄** on a student card and pick who
  they trade places with. Both groups keep their size.
- Deleting a group that still has members now asks first.
- The student count in the class header updates as soon as you enrol somebody.
- Attendance tallies in the meeting list update as soon as you take attendance.

## v1.0.0.2

**Your letterhead prints exactly what you type.**

- The school name and governing agency are no longer forced into capitals. Type
  "Baao Community College" and that is what prints; type it in capitals if that
  is what your forms use.
- The fix applies everywhere the letterhead appears — the six class reports, the
  grade slip, the Table of Specifications, and the live preview in
  **Settings ▸ School**.

## v1.0.0.1

**Grade slips for students, and updates from inside the app.**

- Print a one-page grade slip for any student — open a class, then
  **Students ▸ ⋮ ▸ Print grade slip**, or the receipt button in the performance
  panel.
- Three slip templates (Plain, Bordered, Formal) with an optional school seal
  watermark, chosen from a live preview.
- Every slip carries a control number and is filed in a register, so a printout
  a student brings back later can be traced.
- Slips include a "Received by" line for the student to sign, and state plainly
  that they are not an official Registrar record.
- **Settings ▸ About** can now check GitHub for a new version and install it for
  you.

## v1.0.0.0

**First release.**

- Classes, students, attendance, assessments, grades and groupings.
- Six printable reports plus Excel export, on your school letterhead.
- Table of Specifications generator with Bloom's Taxonomy allocation.
- Everything offline, in one local SQLite file.
