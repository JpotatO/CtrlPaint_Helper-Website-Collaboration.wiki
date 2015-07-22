This document explain how to work with our actual workaround, it help converting voice to text and integrating the subtitles in a fast and easy way.  

For starting, creating subtitles don't have any shortcuts at this moment, and we need to do all of this manualy to have the best final render possible.  

After some tests on different softwares, **Subtitle Edit** is the prefered, and here is how we can use this tool to work efficientely.  

***

### 1.Installation of the Software:  

**The first step is to install all the things that's needed to work with Subtitle Edit:**  
  1. go to [nkise.dk](http://nikse.dk) and on the download page, take the version for your OS.
  2. go to [videolan.org](http://videolan.org) and download the last version of VLC Media Player.
  3. install Subtitle Edit and VLC Media Player.  

***

### 2.Set-up Subtitle Edit:  

Now that we have the main software and the VLC assets installed, we can start to work with Subtitle Edit.  
  1. **Launch Subtitle Edit from your desktop or start menu.**
  2. **There is the main interface of the software:**  
[01_Main Interface.png]  
    + At the top is a common main menu, it have all possible functions at hand.  
    + Just below at the left is the subtitles list, when you create a new subtitle it appear here wit hall infos, at the bottom his the subtitles navigations and edition.  
    + Below this is another properties panel with 3 tabs, they are usefull at times, but we will use mostly the keyboard shortcuts, and directly the mouse to do theses things.  
    + At the top-right is the video preview, it display the video and the subtitles in real time, normaly this panel is hidden at first launch, go to "Video>Show Video preview" to activate it.  
    + Below this panel is the Audio Spectrum, it's the most used panel when making the transcription and subtitles sections, you need to generate the waveform for each video, but it take less than 1 minute for the video length that we have.  <hr/>
  3. **Now we need to open the video file that we want to work on:**  
[02_Importing the Video file.png]  
    + Use the main menu bar to open the file selection dialogue.  
[03_Selecting the Video file.png]  
    + Select the video file.  
[04_Video Loaded.png]  
    + You can see that the video preview panel show the video now.  <hr/>
  4. **We need to generate the weceform now, to do this just click on the weveform panel:**  
[05_Generating the Waveform.png]  
    + The window that appear when you want to load a waveform.  
[06_Waveform in Progress.png]  
    + Generating the weve, it can take some seconds, but generaly less than 1 minute.  
[07_Waveform and Audio Spectrum.png]  
    + You can display the Audio Spectrum too, just right click on the waveform panel to see the options.  <hr/>
  5. **Now we can start to really use the software, for starting you can change the play speed here:**  
[08_Control of playback Speed.png]  <hr/>
  6. **The first thing to do is to create all subtitles sections, it's faster to create them immediately and using the weveform panel.**  
[09_Working with Subtitles sections 1.png]  
    + Some subtitles created, you can see them on the weveform panel, and in the subtitles list panel.  
    + To set a subtitle, place the cursor at the position that you want…  
[10_Working with Subtitles sections 2.png]  
    + … and press INSER. to make a subtitle starting here, it will have a predefined length.  
[11_Working with Subtitles sections 3.png]  
    + You can change his length directly wit hthe mouse, or move the whole section.  
[12_Working with Subtitles sections 4.png]  
    + It's possible to zoom in/out and see all the fluctuations that we want to see.  
[13_Working with Subtitles sections 5.png]  
    + You can set the start and end time of the selected subtitles wit keyboard shortcuts, first place the cursor at the end time that you want…  
[14_Working with Subtitles sections 6.png]  
    + And press F12 to set the end time, for the start time do the same but use F11.  <hr/>
  7. **When you've finished to create all the subtitles sections, it's time to save the file:**  
[15_Save the Subtitles Sections First.png]  
    + You can use Ctrl+S on windows, or open the main menu in "File>Save As…".  
[16_Saving using the Video Name as SRT.png]  
    + In normal time the video name is already set as name for our .SRT file, then just save this file.  <hr/>
  8. **You can see the RAW version of the subtitles sections, it's the normal SRT version here:**  
[17_RAW view of the SRT file.png]  
    + This content is what we display on this Github Repository, it's a fairly simple encoding.  <hr/>
  9. **Now we can start the transcription of the voice:**  
[18_Starting the transcription.png]  
    + You can navigate using the Subtitles List, just double click a subtitle and you go to it's starting position, handy : )  
    + There isn't a loop function (at the moment), then you need to double click each time, or just move the cursor position with your mouse.  
    + If you have trouble hearing try to replay the part in a slower speed.  
[19_Another transcripted subtitle.png]  
    + Here's another example of transcription.  
[20_Fully Missheard word.png]  
    + If you can't understand anything of a word use !???!, for a phrase that you know how many word there is use !??? ??? ???! then one ??? for one word.  
[21_Partialy missheard word.png]  
    + If you heard the word but can't really find what it is, write what you're hearing and put the word like this !WORD!.  
[22_Another Transcription.png]  
    + Another trancription example…  
[23_RAW View of the last changes.png]  
    + You can review and edit more quickly using the RAW view.  
<hr/>
**This document is missing many parts, and the images are not yet uploaded, all of this will come shortly!**  
<hr/>
**Next will come:**  

+ How to share your work on Github, and how to use this platforme.  
+ How to download the required files on MediaFire.  
+ The screenshots.  
+ Certainly more….  