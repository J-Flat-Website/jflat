# How to put a new song on your website

You need two things: the song file and the name you want people to see.
It takes about 5 minutes. You can't break the whole website doing this.

---

## Part 1: Put the song in the right folder

1. Go to **github.com** and sign in.
2. Go to the website's page: **github.com/J-Flat-Website/jflat**
3. You'll see a list of folders and files. Click the folder called **assets**.
4. Near the top right, click the button that says **Add file**. Then click **Upload files**.
5. Drag your song from your computer onto the page.
   - **Before you upload, rename the song** so it has no spaces. Use dashes instead.
     Good: `mix-summer-nights.mp3`
     Bad: `Summer Nights FINAL v2.wav`
   - The song has to be smaller than 25 MB. An MP3 is usually small enough. A WAV often isn't.
6. Scroll down and click the green **Commit changes** button. ("Commit" just means "save.")

## Part 2: Add the song to the list

1. Click **jflat** at the top of the page to go back to the main page.
2. Click the file called **songs.json**. This is the list of songs on your website.
3. Click the **pencil icon** in the top right of the file. Now you can type in it.
4. Copy one of the songs that's already in the list. A song is 4 lines that look like this:

   ```
     {
       "title": "Fire And Ice",
       "file": "mix-fire-and-ice.wav"
     },
   ```

5. Paste it where you want the new song to go. The website shows songs in the same order as this list.
6. Change the words in quotes:
   - After `"title":` put the song name people will see, like `"Summer Nights"`
   - After `"file":` put the exact file name you uploaded, like `"mix-summer-nights.mp3"`
7. Click the green **Commit changes** button. Then click it again in the box that pops up.
8. Wait one minute and refresh **jflatsoundlabs.com**. Your song is there.

---

## Easier way to do Part 2: let AI type the list for you

If the commas and quotes feel confusing, a free AI chatbot can edit the list for you. You don't need to pay for anything.

1. Open songs.json and click the pencil icon, like in Part 2.
2. Click anywhere inside the list. Press **Ctrl + A** (on a Mac, **Cmd + A**) to select everything, then **Ctrl + C** (Mac: **Cmd + C**) to copy it.
3. Open a free AI chatbot like **claude.ai** or **chatgpt.com** in a new tab.
4. Type this, changing the song name and file name to yours:

   > Add a song called **Summer Nights** with the file name **mix-summer-nights.mp3** to the top of this list. Don't change anything else. Give me back the whole list.

5. Paste the list under your message with **Ctrl + V** (Mac: **Cmd + V**), then send it.
6. The AI gives you back a new list. Click its **Copy** button.
7. Go back to the GitHub tab. Press **Ctrl + A** to select the old list, then **Ctrl + V** to paste the new one over it.
8. **Check it:** make sure your new song is there and the other songs still look the same.
9. Click **Commit changes** twice, like before.

---

## Two rules to follow

- **Commas:** Every song ends with `},` (with a comma), except the very last song in the list, which ends with just `}`.
- **Exact match:** The file name in the list has to match the file you uploaded exactly, including capital letters.

## If something goes wrong

- **The songs disappeared from the website:** a comma is almost always missing or extra. Open songs.json again and check the commas.
- **The song shows up but won't play:** the file name in the list doesn't match the uploaded file. Check the spelling.
- **Still stuck:** text Leyton.

## To take a song off the website

Open songs.json, click the pencil, delete that song's 4 lines, and click Commit changes.
