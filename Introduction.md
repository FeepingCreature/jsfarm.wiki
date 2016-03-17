## Status Bar

The Status Bar at the top manages the operation of the site.

When you click "Connect", your browser will start up two background threads to run work on. It will also connect to the peer server and indicate that it is accepting work.

By clicking the gear icon, you can change your settings.

The "Server" field contains the peer.js server URL. It should normally be left alone. This field is only relevant if you want to run your own renderfarm.

"Threads" determines the number of background threads you are dedicating to the network. Note that you should not choose a number that is greater than the amount of processor cores in your system, as doing so will reduce your efficiency.

"Label" is the label that is displayed to other peers when you help them render a scene or vice versa. Labels do not need to be unique. If you leave this field empty, a name will be chosen at random when you connect.

Note that these settings cannot be changed while you are connected.

## Main area

The main area is divided into three areas - the Editor pane, the Render pane, and the Console.

### Editor pane

The Editor pane lets you edit your Renderlisp source code. There are tabs on top, indicating the file you are currently editing. They are however only an abstraction for your benefit. The "actual source" is a single big file, subdivided by "; @file" annotations. So to create a new file, just insert "; @file [newfilename]" anywhere, then save and reload. Similarly, to delete a file, just remove all its text, including the "; @file" header.

Unsaved files are marked with a "*" next to them. When you have unsaved files, JSFarm will warn you when you attempt to leave.

Beneath the Editor pane are the "Render" and "Save" buttons, as well as render settings. Click "Render" to render your scene. The same effect is achieved by pressing Ctrl-Return in the editor. Click the button again to cancel the current render task.

Clicking "Save" will save your files to Gist, Github's pastebin service. **Note that due to rate-limiting, you can only do so approximately once per minute**. When your scene has been saved, the URL of the page will update itself. To link others to your scene, simply copy the address.

The three fields "Width", "Height" and "Quality" configure the size of the render. Note that memory consumption may become a problem for very large renders. You may not exceed a resolution of approximately 4K.

The "Quality" field configures the amount of samples rendered per pixel. This is the main factor that determines both time to completion and quality of the rendered scene. The less light there is in your scene, the higher you will have to set this.

### Render pane

The Render pane shows the output and progress of the current render. Data is shown as it is computed. When the render is configured to be larger than 512x512, you can click the Render pane to zoom in.

Click "Progress" at the top to see an overlay showing general progress and estimated time to completion, as well as the peers that are helping you render the image. Note that time to completion may vary depending on how busy your peers are.

When you move your mouse over the rendered image, a field will appear that allows you to upload the current image to imgur. When the upload completes, you will be shown the address of the uploaded image. Press Escape to close this field. Note that the uploaded image is added to your address bar, so when you link people your scene, the image is loaded from imgur instead of needing to be rerendered.

### Console

The Console shows error messages, as well as information regarding peers. When you render a scene, there will also be a "Source" link shown here, listing the compiled asm.js representation of your scene. This is sometimes useful for diagnosing errors.

### Footer

You can switch between light and dark themes by clicking the links at the bottom of the page.