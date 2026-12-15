# Prompt for Antigravity: Vastu Overlay Prototype (mobile-first)

Copy everything below the line into Antigravity. Use Planning mode so it shows a plan first. Ask it to stop after each phase so you can test.

---

## ROLE AND GOAL

You are a senior front-end engineer. Build a working prototype web app (PWA, mobile-first) called **VastuLens**.

The user uploads ONE floor-plan image. The app draws a Vastu 16-zone wheel over THAT image, calculated from the user's own outline, centre and north direction. Then it exports several output images, each with a different purpose.

Core rule: **nothing is a fixed template.** Every wheel, line, label and colour is calculated from the user's own image and inputs. Two different uploads must give two different outputs.

## HARD REQUIREMENTS

1. Mobile first. Design for a 360px wide phone before desktop. Touch targets at least 44px. Pinch to zoom and two-finger pan on the plan. One clear step per screen.
2. Everything runs in the browser for this prototype. No backend, no login, no database. Images never leave the device.
3. Stack: React + TypeScript + Vite. Use Konva (react-konva) for the editing canvas. Make it installable as a PWA and usable offline after first load.
4. Keep the geometry maths in a separate pure module (no UI code) with unit tests (Vitest).
5. Keep Vastu knowledge in JSON data files, not hard-coded in logic, so it can be edited without touching code.
6. Never crop, blur or alter the user's original image. It is always the bottom layer. All marks go on separate overlay layers that can be switched on and off.
7. Do not copy any other product's branding, logos, watermarks or exact layout. Use the app's own simple header and footer.
8. Add a visible note on every report: "Traditional Vastu guidance for reference. Not a structural or safety opinion. Consult a qualified engineer before any structural change."

## USER FLOW (build these 7 screens)

1. **Add plan:** camera, gallery or PDF first page. Show a preview. Warn if the image is smaller than 800px on its longest side.
2. **Straighten:** crop and rotate with two fingers. Rotation in 0.5 degree steps.
3. **Outline:** the user drags corner handles to match the outer boundary of the building. Start with 4 corners, allow adding or removing points (long-press to delete, tap an edge to add). Show a live message if the polygon crosses itself.
4. **North:** two options. (a) Live phone compass, with a "Tap to enable" step for iPhone and a plain message if sensors are unavailable. (b) Drag a north arrow on the plan, with a fine-tune slider from 0 to 359.5 degrees in 0.5 steps. Store `northAngle` as degrees clockwise from the image's top edge to true north.
5. **Centre:** auto-calculate the centre as the polygon area centroid. Offer a toggle for "bounding rectangle diagonals centre" for L-shaped plans. Let the user nudge the centre by dragging, with a "reset" button.
6. **Rooms:** the user draws each room as a polygon (or rectangle shortcut) and picks its type from a list: Main entrance, Living, Kitchen, Master bedroom, Bedroom, Children room, Dining, Toilet, Bathroom, Pooja, Study, Store, Staircase, Balcony, Other.
7. **Results:** the user sees the generated output images (below), the findings list and an export button.

Add a simple step bar at the top, Back and Next buttons at the bottom, and save the project in the browser (IndexedDB) so refreshing does not lose work. Also add Export project / Import project as a .json file.

## GEOMETRY MODULE (pure functions, unit tested)

Image coordinates: x to the right, y downward. Use these definitions.

- `bearingFromCentre(point, centre)` returns degrees clockwise from image-up, 0 to 360. Formula: `atan2(dx, -dy)` converted to degrees, then normalised.
- `relativeAngle = (bearing - northAngle + 360) % 360`. This is the angle from true north.
- `zoneIndex16 = floor(((relativeAngle + 11.25) % 360) / 22.5)`. Index 0 is N, and each zone is centred on its compass direction. Order clockwise: N, NNE, NE, ENE, E, ESE, SE, SSE, S, SSW, SW, WSW, W, WNW, NW, NNW.
- `zoneIndex8 = floor(((relativeAngle + 22.5) % 360) / 45)`.
- `padaIndex32 = floor(((relativeAngle + 5.625) % 360) / 11.25)`, with index 0 starting at N. Each of the 16 zones holds 2 padas. Pada naming follows the data file `padas.json` (create it with placeholder names Pada 1 to 32 and mark it for expert review).
- `polygonCentroid(points)`: area-weighted centroid. Handle clockwise and counter-clockwise points. Fall back to the average of points if area is near zero.
- `boundingRectCentre(points)`: centre of the diagonals of the axis-aligned bounding rectangle of the rotated-to-north polygon.
- `roomZoneShares(roomPolygon, centre, northAngle, scheme)`: returns the percentage of the room's area in each zone. Method: sample the room with a regular grid of points (at least 40 x 40 within its bounding box), keep points inside the polygon, count by zone, and return percentages. The room's primary zone is the one with the largest share. Also return every zone with at least 10 percent.
- `cutAndExtension(outline, northAngle)`: rotate the outline so north is up, compare it with its bounding rectangle, and for each of the 8 main directions report whether a corner or side is CUT (area missing) or EXTENDED (area sticking out) and the percentage relative to the rectangle size. Report only if above 5 percent.
- `brahmasthanStatus(rooms, centre, outline)`: define the Brahmasthan as a circle around the centre with radius 12 percent of the shorter bounding side. Return which rooms overlap it and by what percentage.

Unit tests that must pass:
- northAngle 0: a point straight above the centre is zone N, straight right is E, straight below is S, straight left is W.
- northAngle 30: a point at bearing 30 from the centre is N. A point at bearing 120 is E.
- A point at relativeAngle 11.2 is N and at 11.3 is NNE (boundary check).
- Centroid of a 100x50 rectangle is its centre. Centroid of an L-shape is not its bounding box centre.
- A rectangle room that sits entirely inside one sector returns 100 percent for that zone and sums of all shares equal 100.
- Zone index never returns outside 0 to 15 for any angle from -720 to 720.

## DATA FILES (JSON, editable, clearly labelled for expert review)

Create `src/data/`:

- `zones16.json`: for each zone: id, name, short name, centre degrees, element, ring colour, one-line theme.
- `elements.json`: five elements with colours. Colour groups on the ring must be configurable, with a default that groups neighbouring zones (water-blue around North, green around East, red around South, yellow around South-West, grey around West, light yellow for North-East and North-West). Do not hard-code these in components.
- `roomRules.json`: for each room type and each of the 16 zones: `rating` (ideal, acceptable, avoid), `reason` (one plain-language sentence) and `remedyIds`.
- `remedies.json`: each remedy has id, title, description, and `type` (non-structural or structural). Show non-structural first.
- `entranceRules.json`: rating per pada for the main entrance.
- `shapeRules.json`: meaning of a cut or extension in each of the 8 directions.
- `schools.json`: two schemes: "traditional8" (uses 8 zones and 45 degree sectors) and "sixteenZone" (uses 16 zones). The user picks one on screen 4. The same engine must work with either.

Fill these with reasonable starter content, but add a top-level field `"status": "DRAFT - needs validation by a qualified Vastu practitioner"` and show a "Draft rules" label inside the app and on exports until it is changed.

## SCORING

- Each room gets a verdict from its primary zone: ideal = 100, acceptable = 60, avoid = 0.
- When a room's share is split across zones, the room score is the share-weighted average.
- Main entrance is scored separately using the pada.
- Overall score is the weighted average, with weights: main entrance 20, kitchen 15, master bedroom 15, toilets 15, pooja 10, Brahmasthan 15, shape 10 (as a penalty for cuts and extensions). Put the weights in a JSON file.
- Always show how the score was calculated (a "Why this score?" expandable section).

## OUTPUT IMAGES (generate all four, each exportable as PNG and as a single multi-page PDF)

All outputs must have the same header (project name, date, school used, north angle) and footer (draft-rules label and the disclaimer). All outputs must keep the user's original plan visible and unchanged, scaled to fill the image.

**Output 1: Wheel Map (purpose: "Where are my zones?")**
- User's plan in the centre with a 16-zone ring around it, drawn from the user's centre and north angle.
- Sector lines every 22.5 degrees. Zone names on the outer ring, coloured by element group.
- A red north line through the centre, a small north arrow near the plan with its angle written, and a centre dot.
- Radius is chosen automatically so the whole outline fits inside the ring with a margin.
- Zone names stay on the ring, not over the plan, so room labels stay readable.
- Optional toggle to show 32 pada tick marks around the ring.

**Output 2: Room Verdict Map (purpose: "What is right and wrong?")**
- Same wheel, lighter, but each room is tinted green, yellow or red by its verdict, with a white outline behind its label.
- Numbered pins on every red or yellow room. A legend below lists the pin number, room, zone share (for example "Kitchen: 60 percent SSW, 30 percent SW"), the verdict and a one-line reason.
- Overall score badge at the top.

**Output 3: Centre and Shape Map (purpose: "Is my house balanced?")**
- Plan with the Brahmasthan circle highlighted and any blocking room marked.
- Dashed outline showing each cut corner and each extension, with its direction and percentage.
- Main entrance marker on the 32-pada ring with its verdict.
- Short text panel: what each cut or extension means from `shapeRules.json`.

**Output 4: Action Sheet (purpose: "What do I do first?")**
- Plain page (not on the plan): overall score, then problems ranked by score impact, each with the matching non-structural remedies first and structural options last, marked clearly.
- A small thumbnail of Output 2 at the top so the page stands alone when shared.
- A "Why this score?" section and the disclaimer.

Rendering approach: build every output as SVG layers drawn from data (the original image as an embedded base layer). Render the same SVG to a canvas for PNG export and use jsPDF for PDF. Export at 2x resolution. The live preview and the export must use the same drawing code so they always match.

## QUALITY AND SAFETY RULES

- If the image is blurry, tiny or the outline has fewer than 3 points, or north has not been set, block the Results screen and explain what is missing in plain words. Never show a confident result from incomplete input.
- If a room polygon is outside the outline, warn the user.
- Language: build with an i18n layer from the start (English first, Hindi second). Keep every visible string in a translation file.
- Accessibility: do not rely on colour alone. Use icons or text (tick, warning, cross) with the colours.
- Performance: the Results screen should render in under 3 seconds on a mid-range Android phone with a 2000px image. Downscale for the preview only, not for export.

## BUILD PHASES (stop after each phase and wait for me)

**Phase 0 (plan):** Produce a plan with the folder structure, the data model (`Project`, `Outline`, `Room`, `Finding`), and the list of tasks. Stop.

**Phase 1 (geometry and tests):** Build the geometry module and all unit tests. Run them and show me the results. Stop.

**Phase 2 (editing screens):** Screens 1 to 5 (add, straighten, outline, north, centre), with mobile gestures and project saving. Stop. I will test on my phone.

**Phase 3 (Output 1):** Build the wheel overlay and the live preview with PNG export. Stop. I will test it with my own plans.

**Phase 4 (rooms, rules, scoring):** Screen 6, the JSON data files, scoring, and Output 2. Stop.

**Phase 5 (Outputs 3 and 4, PDF):** Centre and shape map, action sheet, multi-page PDF. Stop.

**Phase 6 (polish):** PWA install and offline, Hindi translation file, error messages, performance check on a throttled mobile profile. Then write a README with run steps, a test checklist and a list of known limits.

For each phase, run the app in the browser, take screenshots at 390px wide, check them yourself against the requirements above, and list anything that does not match before you stop.

## HOW I WILL VALIDATE (build the app so these checks are possible)

1. Same image, rotate north from 0 to 90 degrees: the ring must rotate and the plan must stay still. Room zones must change accordingly.
2. Two different plans: the outputs must have different centres, radii and findings.
3. Drag one outline corner: the centre, the zone shares and the score must update live.
4. L-shaped plan: a cut must be detected in the correct direction, and the centre must differ from the simple bounding-box centre.
5. Export all four images and the PDF: no text overlapping room labels, the original plan unchanged, header and footer present.
6. Turn the school from 16-zone to 8-zone: the ring, the verdicts and the score must change.

Add a hidden `/debug` page that shows the raw numbers for the current project (centre, north angle, each room's zone shares, each score input) so I can verify the maths by hand.
