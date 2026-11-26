For those of you still waiting on an update to support the changes to Cloaks and Capes 1.5 onward.
I have created a tiny patch to tide you over until Bluebottle0 revisits this mod.

Intended for GTS - Enchantable Accessories 1.12 and no other.

Now I'm sorry that I'm going to be verbose and a bit technical here, but in order to assure that you can trust the changes aren't malicious I need to explain a few things.

[list]
[*]Mod altered with SSEedit to make the necessary change.  Then a patch was generated from that updated file.
[*]The patch is a file only 36 bytes in size. [i]< (Which is shorter than this sentence.)[/i]
[*]It does not rely on executables (programs) or batch files (system executable scripts).
[*]Instead, we will rely on a public and trusted web page used by enthusiasts in the hand held game console community to apply the patch, which will take place entirely within your own web browser's memory (nothing is uploaded).
[*]Your original file will not be overwritten, but instead a patched copy will be generated and saved to your downloads folder.
[*]You are free to then verify the changes match what's shown and explained below with any tools of your choosing.
[*]You will need to rename or backup the original file before replacing it with the new one by hand (Instructions to follow).
[/list]
The patch makes three tiny changes highlighted in this image:
[url=https://postimg.cc/CdcG8VWR][img]https://i.postimg.cc/CdcG8VWR/Patch-Changes.jpg[/img][/url]

From the bottom first, this is where 4 bytes " SMP" have been deleted so that Enchantable Accessories now points to the correct file for Cloaks and Capes again.
Second from the bottom, the change from NAK to DC1 is not supposed to be human-readable, instead it is a 16bit hexadecimal number that notes how long a record is.  Since it follows MAST, which means Master Files, this means that this is the record of all other files the mod is dependent on.
At the top, the first four characters TES4 is the file type ("The Elder Scrolls" and a file type or version designator of 4.  The change of the fifth character from © to ¥ is a simple 8bit binary representation of the numbers 169 and 165 respectively.  4 smaller, because we deleted 4 bytes from the file name list and this shortened the overall "file header" record, which describes the file contents to the game engine.

How to use the patch:
Download the patch from my GitHub Repo. 
Visit the [url=https://www.marcrobledo.com/RomPatcher.js/]RomPatcher.js[/url] web page.
Drag your "GTS - Enchantable Accessories+.esp" file, most likely located in "C:\Program Files (x86)\Steam\SteamApps\common\Skyrim Special Edition\Data\" into the "ROM File" field on the RomPatcher.js web page.
Drag the "GTS - Enchantable Accessories+.bps" patch file from your downloads folder to the "Patch File" field on the RomPatcher.js web page.
Hit Apply save the patch mod file.
[url=https://postimg.cc/nM34mt6r][img]https://i.postimg.cc/nM34mt6r/Patch-Instructions.jpg[/img][/url]
