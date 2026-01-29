Templates are files that are used to identify textures in a folder. They can contain information about each texture, such as their addresses in RAM, their texture pack names etc. There are also Folder Settings files, which contain information about what template is currently used for a folder.

In order to create templates and Folder Settings, go to **Options** -> **Open Template Manager**, where you'll see all directories inside kataraktaCS's folder. Select a directory where you'd like to create a template, press **Create Template**, and then press on the newly created template file. From there, you can change the Template's filename, title, and description.

<p align="center">
  <img src="https://github.com/vazhka-dolya/kataraktaCS/blob/main/GitHubImg/eng_template_manager_1.png"/>
</p>

Use the **Add Texture** button to add a texture to identify, and then select the newly created texture. You can first give that texture a title and select whether it appears in the texture preview or not, and then comes the part of actually identifying the texture:
- Under **Texture pack filename**, you can write the filename of the texture that appears when dumping it through a graphics plugin (note that the game name and extension will be automatically removed, since they are not obligatory for identifying the texture).
- Under **Alternative filename**, you can write the filename to use for the texture if there's no texture pack filename.
- In **Segmented address**, you write where the texture is stored in the game's memory.
- In **Pixel format**, you select the format that the texture is stored in inside the game's memory.

In order to find out the segmented address and pixel format, you can use either kataraktaCS's built-in **Texture Search**, or [Quad64](https://github.com/DavidSM64/Quad64):
- For **Texture Search**, go to the location where the needed texture is loaded, hit **Scan for Textures**, select the texture on the list and there you'll find the segmented address and pixel format. Make sure you are copying the segmented address specifically, not the virtual address below. Keep in mind that the **Texture Search** feature is still WIP and will not work 100% of the time, so you'll still have to resort to Quad64 in some cases.
- For Quad64, open the ROM of your game, go to the level where the needed texture is located, then open **Textures**, select the texture and there you'll find the segmented address and pixel format. Make sure you are copying the segmented address specifically, not the ROM address above.

Hit **Save** after you're done filling the template.

For reference, you can also look at the `Eyes.json` and `CHMB.json` files that come with kataraktaCS.

After that, select the folder again, hit **Create Folder Settings** and select the newly created file. Select the template that you just created. Using the **Cover subfolders** checkbox, you can also select if the template will also be used in any subfolders of this folder.

<p align="center">
  <img src="https://github.com/vazhka-dolya/kataraktaCS/blob/main/GitHubImg/eng_template_manager_2.png"/>
</p>

When you select the folder in kataraktaCS's main window, you should now see your textures previewed and have the ability to apply them:

<p align="center">
  <img src="https://github.com/vazhka-dolya/kataraktaCS/blob/main/GitHubImg/eng_finished_template_showcase.png"/>
</p>

If a folder contains multiple templates, you can quickly switch between them in kataraktaCS's main window by right-clicking the folder and using the **Quick Swap Templates** option:

<p align="center">
  <img src="https://github.com/vazhka-dolya/kataraktaCS/blob/main/GitHubImg/eng_quick_swap_templates_showcase.png"/>
</p>

That's it for templates. Don't forget that you can also hover over any text in Template Manager's window for some additional info.