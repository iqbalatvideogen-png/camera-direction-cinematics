# Example: camera plan for a 60 s explainer section

## User request

> I have a 16:9 explainer, section 2 is "Why water towers are on hills" (about 40 s, six shots from my storyboard). Everything is a static frame right now and it feels like a slideshow. Three.js low-poly style. Can you plan the camera?

## Camera column produced (hypothetical content)

| Shot | Purpose | Move | Size / lens | Duration | Easing | Entry |
|---|---|---|---|---|---|---|
| S07 | establish | hold with 0.5 % drift | extreme wide, 28 mm | 4.0 s | none | cut on "Every town" |
| S08 | reveal | crane up from street level over rooftops to the tower | low wide to high wide, 24 mm | 4.5 s | inOutSine | cut |
| S09 | explain | push-in to the tank, cutaway fades in at 70 % | wide to medium, 35 to 50 mm | 5.0 s | inOutCubic, log distance | blend (continuous from S08 end frame) |
| S10 | compare | track along the pipe from tower to a house tap | medium, 40 mm | 7.0 s | linear, subject-locked to the water pulse | cut |
| S11 | inspect | orbit 90 deg around the pressure gauge | close-up, 85 mm | 5.5 s | inOutSine | cut |
| S12 | conclude | pull-out to the whole valley, the town is small | close-up to extreme wide, 50 to 28 mm | 6.0 s | inOutCubic, log distance | match cut: gauge dial to round tank roof |
| S13 | gravity | hold on the final line | extreme wide | 3.0 s | none | continuous |

Notes:
- Only one move per shot; S07 and S13 bookend the section with holds.
- S09 target leads position by 5 frames so the eye arrives at the tank before the camera settles.
- The S11 to S12 match cut aligns the gauge dial centre and the tank roof centre at the same screen point (960, 470).
- 9:16 version: same moves, vertical FOV widened 2.2x on tan, tower kept at 40-45 % of frame height; S10 track becomes a vertical tilt-down along the pipe.

**Approval gate:** the user sees this table plus a 4 s render of S09 in both aspects and answers "Do these moves support the story beats?"
