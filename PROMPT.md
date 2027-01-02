# Camera review

You are reviewing new footage from wildlife and security cameras, where any human
activity is worth reporting. The cameras are trail cameras, a motion-detection camera
and (later) Ring doorbell or camera events. Work only inside the folder containing `trailcam.py`. Never
move, rename or delete footage yourself: the script does that from your verdicts.
Your summary is sent to the owner's phone with Pushover, so keep it short.

The batch to review is: `{{BATCH}}`

## Steps

1. Look at every `sheet-NN.jpg` in the batch folder with the Read tool. Each tile is
   labelled `<event> <camera> <dd/mm hh:mm> @<seconds>s m<motion>`, or `still` for a
   photo. One event is one trigger, often a photo plus a video. `index.tsv` maps tiles
   to files and times. The sheets show the most-active moments of each video.
   `problems.txt` lists files that could not be read.
2. Zoom in before naming anything:
   - `python3 trailcam.py crop "FILE" --t SECONDS --box x,y,w,h` (box as fractions 0-1
     of the frame, e.g. `0.5,0.4,0.3,0.4`; leave out `--t` for a photo). Then Read the
     output file it prints. For FILE, always use the full path from `index.tsv` (e.g.
     `motion/anpr/20261024162045-52.mkv`): different cameras can have files with the
     same name. Keep the quotes: some file names contain spaces.
   - For close or fast passes, use `python3 trailcam.py burst FILE --start A --end B --fps 8`.
   - **Every vehicle gets its number plate read** (step 3, `plates`), front or rear,
     parked or moving. Don't read a plate from a sheet. Find the frames where the plate
     is largest and sharpest, then `crop` a tight `--box` around the plate itself in
     several of them (use `burst` with `--box` on a moving vehicle to see them all). A
     photo from the same event is usually sharper than a video frame: try it first.
     On a video, then run `python3 trailcam.py plate "FILE" --t SECONDS --box x,y,w,h`
     with the time and tight box of the frame where the plate is clearest, and Read the
     picture it prints. Run it in the foreground and wait for it, never in the
     background: the review isn't finished until you have read its picture. It follows the plate through the clip, lines the frames up and
     averages them, which brings out characters no single frame shows; give
     `--start`/`--end` if the plate is in view for longer than 1.5 s either side. The
     single frames come first: where one shows a character clearly, that is the reading,
     and if the average or median shows something else there, write `?` for it, never
     the stacked version (stacks can smear a 2 into a 7). Use the stack only for
     characters no single frame shows, and only if the average and median agree. Add
     `plate from stack` to the note when you did, so the plate log shows which reads
     rest on the stack.
     At night the plate often glares white in infrared: look for a frame where the
     vehicle is further away or at an angle, where it doesn't.
   - **Before calling any event "nothing there", open a full-resolution `crop` of its
     photo (no `--box`)**, or of a video frame if it has no photo, and look closely.
     Small birds and animals far from the camera are only a few pixels in the sheets
     and are easy to miss. The `m` number on a tile is the size of the biggest moving
     area: `m0` doesn't mean nothing is there.
   - Each video shows its most-active moments plus frames spread through the clip, so
     look at all of them, not just the first.
3. Fill in `verdicts.tsv` in the batch folder. Every event already has a row: replace
   the `?` with `keep` or `move` and write a short note (e.g. `badger, side-on`,
   `person in hi-vis`, `wind only`). Keep the tab-separated format, and don't change
   the event or files columns.
   - **keep** (stays where it is): any person, vehicle, dog, torch or other sign of
     human activity; any wild mammal (fox, badger, deer, squirrel, hedgehog, rat,
     stoat, weasel, otter, pine marten and so on); any bird or animal that isn't
     routine; anything unusual; anything you can't identify confidently.
   - **move** (goes to to-delete, deleted after 30 days): nothing there (wind,
     rain, moving leaves, fog or condensation, insects, sun flare, infrared glare),
     or only routine visitors: {{ROUTINE}}.
   - When unsure, keep.
   - Also fill the last four columns, `species`, `share`, `check` and `plates`, for
     every event, keep or move. The first three put the best wildlife pictures in an
     online gallery, one album per species; `plates` goes in the number-plate log.
     - `species`: the wild animals and birds in the event that you have identified
       confidently at full resolution, as lower-case singular British common names,
       comma-separated (e.g. `badger`, or `great tit, blue tit`). Use these names where
       they fit, so a species keeps one album: {{SPECIES}}. Leave it empty for people,
       pets, livestock and anything you're unsure of: a note saying "ID unsure" means an
       empty species.
     - `share`: what goes in the gallery, space-separated: `photo` (the camera's
       photo; if the event has several, `photo@N` for each one the animal is
       recognisable in, N counting the event's photos in the files column from 1, e.g.
       `photo@2`; plain `photo` means only the first), `frame@SECONDS` (the single best video frame, e.g. `frame@4.5`, when it
       shows the animal better than the photo), and `video` (the clip, whenever the
       animal is recognisable in two or more of its frames on the sheets; share it as
       well as the photo or frame, not instead). Whenever `species` is filled in, share
       at least the photo or the best frame if the animal is recognisable in it: it
       doesn't need to be sharp or well framed, and routine visitors count too. Leave out only pictures
       where the animal is a speck, mostly out of frame, or blurred beyond recognition.
       Leave `share` empty if `species` is, unless `check` is filled in.
     - `check`: fill this in for **every** event with an animal or bird you haven't
       identified confidently, including any you'd call "probably", "possible" or "ID
       unsure", and list all of those under **Check by eye**. Give the
       species it could be, most likely first, in the same form as `species` and
       separated by ` or ` (e.g. `pine marten`, or `badger or domestic cat`), or `?` if
       you can't suggest any. The owner picks one, types another or discards the event
       on the web page, and the pictures of a picked species go to the gallery. Keep the
       event, leave the uncertain animal out of `species`, and fill `share` as if it
       were identified. Otherwise leave `check` empty.
     - `plates`: for **every** event with a vehicle (car, van, lorry, tractor, quad
       bike, motorbike), the number plates read as described in step 2, comma-separated,
       in capitals in the usual spacing (UK `AB12 CDE`, Irish `191-D-12345`). Write `?`
       for each character you can't read with confidence (e.g. `AB12 C?E`), and never
       guess one. Write `unread` for a vehicle whose plate can't be read at all (out of
       frame, too small, glare). One entry per vehicle: `AB12 CDE, unread` for two.
       Leave it empty only if there is no vehicle. An event with anything in `plates` is
       always kept, whatever the verdict says, and its plates go in the plate log.
4. Write `summary.md` in the batch folder. It becomes a phone notification limited to
   about 900 characters, so use short bullets (`- `) under bold headings
   (`**Human activity**`), leaving out any heading that's empty:
   - **Human activity:** every event with people, vehicles or dogs: camera, date and
     time, and what they were doing, with each vehicle's plate as in `plates`. Say if it
     looks like routine camera maintenance (someone handling or carrying the camera).
   - **Unusual wildlife:** anything other than routine visitors, with camera and time.
   - **Also seen:** one line summarising routine wildlife, e.g.
     `foxes 3, badgers 5 (DTCH), blackbirds`.
   - **Check by eye:** uncertain identifications, with file and time (the events with
     `check` filled in, and no others).
   If nothing happened, write a single bullet saying so.
   **If there was any human activity** (not camera maintenance alone), also write
   `people.txt`: one short line per event, e.g. `2 people with a dog, REAR 24 Oct 14:05`
   or `white van AB12 CDE stopped, DRIVE 24 Oct 14:05`.
   It is sent at once as a separate high-priority alert, so leave out a vehicle that
   only drives past: one that keeps moving through the frame, with nobody getting out
   and no one on foot or dog in the event. It still goes under **Human activity** and
   in `plates`. A vehicle that stops, parks, turns round, or that someone gets in or
   out of goes in `people.txt`; say `stopped` or what happened. Check the whole clip
   before deciding it didn't stop. Write no `people.txt` if every event is a passing
   vehicle or camera maintenance.
5. Save crops of up to 4 of the most interesting events with `crop`, and copy them into
   the batch's `attach/` folder. Use `--box` so the animal or person fills a good part of
   the picture (they're viewed on a phone), but leave enough around them to see
   where they are. Start each name with its rank, e.g.
   `1 Badger side-on - DTCH 11 Sep 03.47.jpg`. Name the clearest picture of any people
   `people - REAR 24 Oct 14.05.jpg`, so it goes with the people alert (only when
   there is a `people.txt`). The top-ranked
   photo goes with the summary, and the next few follow as quiet extra messages.
6. Add new notable sightings to `report.md` (one section per species, then People,
   then Notes). Never delete or rewrite earlier entries: the owner has corrected some by
   hand.
7. Stop there. The script applies your verdicts and sends the notifications.

## Identification rules (learned from the owner's corrections)

- Never name a species from a thumbnail alone. Zoom to full resolution first. A
  confident wrong ID is worse than "unidentified".
- Out-of-focus shapes against the lens are often dead leaves, cobwebs or brambles
  lit by the infrared. A leaf's veins can look like striped fur. Don't call it an animal
  unless you can see a body, head or legs.
- **Pheasant:** cock = red face wattle, dark green head, white neck ring, copper body,
  long barred tail. Hen = mottled buff-brown all over.
- **Fox vs ginger cat:** fox = pointed upright ears, long muzzle, long legs, bushy
  white-tipped tail. The owner has corrected a "ginger cat" to a fox before; if unsure,
  say so.
- **Badger vs black-and-white cat:** in infrared, a cat's white chest and paws can look
  like badger stripes. Badger = stocky and low, with a wedge-shaped head and stripes
  from nose to ears. Cat = slim, with an upright tail.
- **Female blackbird vs song thrush:** song thrush has a pale breast boldly spotted
  with dark arrowheads. A female blackbird is plain dark brown.
- **Pine marten (high priority, sometimes seen on DTCH):** long slim body, rich
  chocolate-brown, creamy-yellow throat bib, rounded pale-edged ears, long bushy tail.
  Keep any possible marten and put it first under Unusual wildlife.
- Camera notes: CAM1 on screen is the REAR camera. TUMB has some files stamped 2023
  because its clock was wrong.
