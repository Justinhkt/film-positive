# Digitizing film with Film Positive

This guide is for people who have never turned a film negative into a photo on a computer. It matches Film Positive 0.3.1 on a Mac.

Film Positive takes photos of color negatives, finds the picture in each photo, and saves a normal color JPEG. You photograph the film with your phone. The Mac app does the crop and the color conversion.

There are no screenshots in this repository yet. Boxes like the one below mark where a photo will go later.

> **[Photo placeholder]** The pieces from section 1 laid out together: a strip of color negatives, a tablet or monitor showing solid white, and a phone.

## 1. What you need

1. Color negative film. The strips look orange or brown. Cut the roll into short strips if it is still one long curl. Each little rectangle on the strip is one frame.
2. A tablet, a laptop, or a computer monitor. This screen is only a light. You will put the film on it.
3. A phone with a camera. This is what photographs each frame.
4. The Mac that will run Film Positive. It must be an Apple Silicon Mac with macOS 14 or later. The same Mac can also be the light in step 2. Photograph the film first, then open the app.
5. A dark room is optional. A dim room is enough. Darker rooms make fewer reflections on the screen.

Keep the film by the edges. A fingerprint on a frame will show up in the final photo.

## 2. Make a light source

The light under the film must be plain white. A yellow or blue screen will tint every photo.

1. On the tablet or computer, open the white image included with this guide: [white.png](assets/white.png). It is a solid white picture, 1920 by 1080 pixels. Save it to the device you are using as the light (AirDrop, email, or a USB cable all work).
2. Open that file in the photo viewer or browser.
3. Make the white fill the whole screen, with no toolbar, clock, or gray border left visible.
   - On a Mac, open it in Preview and press Control-Command-F. Move the pointer off the screen so the toolbar hides. Press Esc when you are finished.
   - On a Windows computer, open the image in a web browser and press F11. In the Photos app, use the full-screen control.
   - On an iPad or other tablet, open the image and pinch-zoom until every edge of the screen is white.
4. Turn the screen brightness all the way up.
5. Turn off anything that changes the screen color or brightness on its own:
   - Night Shift, Night Light, or a blue-light filter
   - True Tone
   - Auto-brightness
   - f.lux, Eye Comfort, or any “warm screen” mode
6. Look at the screen. It should be one even white field. If you still see a menu bar or a gray edge, zoom in until those are gone.

> **[Photo placeholder]** A tablet or monitor in full screen, showing only the white image, with brightness at maximum.

Leave this white screen on while you photograph. If this device is the Mac you will use later, you can leave the white image up until every frame is photographed.

## 3. Place the film

1. Wipe the screen with a soft dry cloth. Dust and streaks become spots in the photo.
2. Wipe the film the same way. Use a dry cloth and hold the strip by the edges. Skip liquids.
3. Find the emulsion side. On color negative film the dull side is the emulsion. The other side is shiny. Lay the dull side against the screen. The shiny side faces your phone.
4. Press the strip flat. Curled film makes one side of the frame blurry. A finger on the empty edge is enough. Keep fingers, tape, and clips off the picture.
5. Put one frame over the brightest part of the white screen. Line the frame up with the edges of the screen if you can.
6. Turn off the room lights, or dim them. A dark room helps, and it is optional. The white screen should be the only bright thing. Lamps that stay on will reflect in the screen.

> **[Photo placeholder]** One film frame lying flat on the white screen, dull side down, held by the edge, with the room lights dim.

## 4. Photograph each frame

Use the normal photo camera on your phone. Take one photo of each frame.

1. Turn the flash off.
2. If the camera has a grid, turn the grid on. It helps you keep the phone square to the film.
3. Hold the phone above the frame so the phone and the film are parallel. If the sides of the frame look slanted, tilt the phone until they are straight.
4. Move close so the frame is large in the photo. Keep the whole picture inside the photo, and leave a thin border of white screen around it. Film Positive uses that white border to find the edges.
5. Tap the film on the screen to focus. On an iPhone, hold your finger down until you see AE/AF Lock. That locks focus and brightness so they stay put. On other phones, use the camera’s exposure lock or AE-L if it has one.
6. Check the screen for your phone’s shadow and for bright reflections. Move the phone, or your head, until the frame is evenly lit.
7. Hold still and take the photo.
8. Move to the next frame and repeat. One photo per frame. Shooting from left to right keeps the set easy to sort later.

A few things to skip:

- Flash, a lamp, or a second screen pointed at the film. Those add glare.
- Digital zoom. Move the phone closer instead.
- A photo of several frames at once. The app looks for one picture in each photo.

> **[Photo placeholder]** A phone held parallel above one frame, the frame filling most of the camera screen, with a thin white border around it and no shadow.

## 5. Move the photos to your Mac

Film Positive runs on the Mac. Copy every frame photo onto that Mac before you open a batch.

Any of these is enough:

1. AirDrop the photos from the phone to the Mac. In Photos or the Files app on the phone, select the frame photos, tap Share, then AirDrop.
2. Plug the phone into the Mac with a cable. Open Image Capture or the Photos app on the Mac and import the new pictures.
3. Turn on iCloud Photos on both devices and wait until the new pictures appear on the Mac.

Put the photos in a folder you can find, such as a folder on the Desktop. Phone photos are usually JPEG or HEIC. Film Positive can open both.

The app can also take pictures that already live in the Photos app on the Mac. If a drag from Photos fails, the app will say it could not read the dropped photo. Export those pictures from Photos to a folder in Finder, then drag the files from Finder.

## 6. Make the positives in Film Positive

### Install the app

1. Download Film Positive 0.3.1 from the [v0.3.1 release](https://github.com/Justinhkt/film-positive/releases/tag/v0.3.1). The file is `Film.Positive.0.3.1.zip`.
2. Unzip it. You get `Film Positive.app`.
3. Open `Film Positive.app`.

This beta is not notarized by Apple, so macOS may refuse the first launch.

1. In Finder, Control-click `Film Positive.app`.
2. Choose Open.
3. Click Open in the next dialog.

If you never get that dialog, open System Settings, go to Privacy & Security, and click Open Anyway next to the Film Positive message.

> **[Photo placeholder]** The Film Positive window on an empty batch, with the drop area and the button to add photos or folders.

### Add the photos

The window shows “Film negatives to color positives.” An empty batch says “New batch ready. Drop photos or folders to begin.”

1. Drag the photos, or the whole folder, onto the window. You can also click **Add Photos or Folders** or **Choose Photos or Folders** and select the files.
2. Wait. The app may say “Opening batch,” “Finding photos,” “Receiving photos,” or “Processed 1 of 12” (your numbers will differ).
3. When a batch is still opening, wait before you drop more files. The app says “Wait for the batch to open before adding photos.”
4. Photos you already added are skipped. The app says “These photos are already in this batch.”

Supported files are JPEG (`.jpg`, `.jpeg`), HEIC, HEIF, PNG, TIFF (`.tif`, `.tiff`), DNG, and WebP. Each file must be 150 MB or smaller. A larger file is skipped with “The file exceeds 150 MB. Save a smaller copy first.” If nothing in the drop is a supported photo, the app says “No supported photos found.”

### Read the filmstrip

The app crops each photo and builds a color positive on its own. The filmstrip lists the frames.

1. Click a frame in the filmstrip to open it in the large preview.
2. Switch between **Original** and **Positive**. Original is the phone photo. Positive is the color picture. The captions may also read **Original Negative** and **Converted Positive**.
3. A frame marked **Ready** has a positive. A frame marked **Check crop** needs you to look at the corners. **Processing** means it is still working.

Crop and color are automatic. The orange base of the negative is turned into a normal color photo for you. The controls you can change yourself are the crop corners and **Flip Horizontally**. If the colors look wrong, fix the phone photo or the crop, then let the app convert that frame again.

> **[Photo placeholder]** The preview switched to Positive, with the filmstrip showing the frames and one frame selected.

### Fix the crop

When the app cannot see the whole frame, it says “Could not find the full frame. Choose Adjust Crop to position the corners.”

1. Click **Adjust Crop**.
2. Drag the four corners onto the four corners of the picture. The corners are named Top Left, Top Right, Bottom Right, and Bottom Left. You can also pick a corner and nudge it with Move Left, Move Right, Move Up, and Move Down.
3. If the phone photo is already only the picture, with no white border, click **Use Full Image**.
4. Click **Apply Crop**. Click **Cancel** to keep the previous crop.

The app converts that frame again after you apply a crop.

### Flip a mirrored photo

The dull side of the film was against the screen, so some scenes look reversed left to right.

1. Select the frame.
2. Click **Flip Horizontally**.
3. Check the Positive preview. Lettering and watches are an easy test.

### Choose what to save

Each filmstrip frame has a checkbox. Export saves the checked frames only.

1. Check the frames you want, or click **Select All**.
2. Click **Clear Selection** if you want to start the checks over.
3. The window shows how many are selected, such as “8 selected,” and the export button uses the same count, such as “Export 8.”
4. With nothing checked, the app says “Select photos to export.” Check at least one frame first.

### Save the JPEGs

1. Click **Export**.
2. Pick one destination:
   - **Save to Downloads** writes the JPEGs to the Downloads folder.
   - **Choose Another Folder** opens a folder picker. Click **Save Here** on the folder you want.
   - **Add to Photos** puts the positives in the Photos app. macOS asks the first time. The request is “Add the positive photos you select to your Photos library.” If you previously chose Don’t Allow, turn Photos access back on in System Settings, then try again.
3. Wait while the app says **Exporting**.
4. **Export Complete** means every checked frame was saved. If some fail, the app says “Some Photos Could Not Be Exported” and offers **Show errors**. **Show in Finder** opens the folder.

The app writes new JPEG files. It leaves your phone photos where they are. Keep those originals until you are happy with the positives.

If an export is interrupted, the app says the last export was interrupted and that completed photos are still in the folder you chose. Export the missing frames again.

A frame that says conversion unfinished, or “Could not convert this photo,” can be tried again with **Retry Conversion**. “Could not read this photo” means that file needs a new copy from the phone.

### Start another batch, or reopen an old one

1. Click **New Batch** or **Start New Batch** for an empty batch. Wait until it says the new batch is ready, then drop photos.
2. Open **Batch History** to see older batches, including how many photos were exported and the last folder. Select one and click **Open**.

### Language (optional)

Open **Language** to switch the app’s words. English and Cantonese are built in. **Export language.csv** and **Import language.csv** are there if you want another language. You can skip this. The photos stay the same.

> **[Photo placeholder]** The Export menu open, showing Save to Downloads, Choose Another Folder, and Add to Photos.

## 7. Troubleshooting and tips

**The picture is blurry.** Tap the film to focus, wait for the lock, and hold the phone still. Flatten the film. Keep the phone parallel to the screen. Clean dust off the film and the screen.

**The positive has a color cast.** The light was not plain white, or the brightness changed between frames. Go back to section 2. Turn Night Shift, True Tone, blue-light filters, and auto-brightness off, set the screen to full brightness, and photograph the frame again.

**You can see a grid, rainbow bands, or the screen’s pixels.** That pattern is called moiré. It comes from the phone seeing the screen’s pixels. Move the phone a little farther away, refocus on the film, and leave the white border so you can crop later. Skip digital zoom.

**A white blob or a dark shadow covers part of the frame.** That is glare or the phone’s shadow. Turn the flash off, dim the room, and move the phone until the frame is even. Wipe oily spots off the screen.

**The crop cuts off the picture, or it includes the next frame.** Click **Adjust Crop** and set the four corners. If the app says it cannot find the full frame, do the same thing. Next time, leave a thin white border around one frame only.

**The positive is backwards.** Click **Flip Horizontally**.

**Colors look odd even though the screen was white.** Photograph one frame per photo, with the film flat and the shiny side toward the phone. This conversion is built for color negatives, the orange strips. Slides are finished positives already, so photograph negatives here.

**Dragging from the Photos app does nothing useful.** Export the photos to a folder in Finder, then drop that folder.

**macOS says Photos access was denied.** Open System Settings and allow Film Positive to add to Photos, or use **Save to Downloads** instead.

**A file is rejected for size.** Save a smaller copy under 150 MB, then add that copy.

**The app will not open.** Use the Control-click, Open steps in section 6. The Mac must be Apple Silicon and running macOS 14 or later.

**Only some JPEGs appeared.** An interrupted export keeps the frames it finished. Check the message “Completed photos are still in …” and export the missing frames again. **Show in Finder** opens the folder you chose.
