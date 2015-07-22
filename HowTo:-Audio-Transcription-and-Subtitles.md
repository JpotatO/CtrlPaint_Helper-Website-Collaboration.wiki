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

><a href="http://s26.postimg.org/6qtq8b0ft/01_Main_Interface.png"><img src="http://s26.postimg.org/6qtq8b0ft/01_Main_Interface.png" width="400" /></a>
    + At the top is a common main menu, it have all possible functions at hand.  
    + Just below at the left is the subtitles list, when you create a new subtitle it appear here with all infos, and at the bottom his the subtitles navigations and edition panel.  
    + Below this is another properties panel with 3 tabs, they are usefull at times, but we will use mostly the keyboard shortcuts, and directly the mouse to do theses things.  
    + At the top-right is the video preview, it display the video and the subtitles in real time, normaly this panel is hidden at first launch, go to "Video>Show Video preview" to activate it.  
    + Below this panel is the Audio Spectrum, it's the most used panel when making the transcription and subtitles sections, you need to generate the waveform for each video, but it take less than 1 minute for the video length that we have.

<hr/>
  3. **Now we need to open the video file that we want to work on:**  

>![](http://s26.postimg.org/xd66xa4mx/02_Importing_the_Video_file.png)
    + Use the main menu bar to open the file selection dialogue.  

>![](http://s26.postimg.org/b2ibxb7cp/03_Selecting_the_Video_file.png)
    + Select the video file.  

>![](http://s26.postimg.org/mg4v8ihvd/04_Video_Loaded.png)
    + You can see that the video preview panel show the video now.

<hr/>
  4. **We need to generate the weceform now, to do this just click on the weveform panel:**  

>![](http://s26.postimg.org/ua5gtwpo9/05_Generating_the_Waveform.png)
    + The window that appear when you want to load a waveform.  

>![](http://s26.postimg.org/91rschb7d/06_Waveform_in_Progress.png)
    + Generating the weve, it can take some seconds, but generaly less than 1 minute.  

>![](http://s26.postimg.org/l4x401m9l/07_Waveform_and_Audio_Spectrum.png)
    + You can display the Audio Spectrum too, just right click on the waveform panel to see the options.  

<hr/>
  5. **Now we can start to really use the software, for starting you can change the play speed here:**  

>![](http://s26.postimg.org/57yc3btvd/08_Control_of_playback_Speed.png)

<hr/>
  6. **The first thing to do is to create all subtitles sections, it's faster to create them immediately and using the weveform panel.**  

>![](http://s26.postimg.org/etrwjml15/09_Working_with_Subtitles_sections_1.png)
    + Some subtitles created, you can see them on the weveform panel, and in the subtitles list panel.  
    + To set a subtitle, place the cursor at the position that you want…  

>![](http://s26.postimg.org/84ld3lzp5/10_Working_with_Subtitles_sections_2.png)
    + … and press INSER. to make a subtitle starting here, it will have a predefined length.  

>![](http://s26.postimg.org/jichsjzll/11_Working_with_Subtitles_sections_3.png)
    + You can change his length directly wit hthe mouse, or move the whole section.  

>![](http://s26.postimg.org/b1czhmuwp/12_Working_with_Subtitles_sections_4.png)
    + It's possible to zoom in/out and see all the fluctuations that we want to see.  

>![](http://s26.postimg.org/ojjvtx721/13_Working_with_Subtitles_sections_5.png)
    + You can set the start and end time of the selected subtitles wit keyboard shortcuts, first place the cursor at the end time that you want…  

>![](http://s26.postimg.org/i74qk33zt/14_Working_with_Subtitles_sections_6.png)
    + And press F12 to set the end time, for the start time do the same but use F11.

<hr/>
  7. **When you've finished to create all the subtitles sections, it's time to save the file:**  

>![](http://s26.postimg.org/6w22vpx4p/15_Save_the_Subtitles_Sections_First.png)
    + You can use Ctrl+S on windows, or open the main menu in "File>Save As…".  

>![](http://s26.postimg.org/sjr165xix/16_Saving_using_the_Video_Name_as_SRT.png)
    + In normal time the video name is already set as name for our .SRT file, then just save this file.

<hr/>
  8. **You can see the RAW version of the subtitles sections, it's the normal SRT version here:**  

>![](http://s26.postimg.org/4ha7bagvt/17_RAW_view_of_the_SRT_file.png)
    + This content is what we display on this Github Repository, it's a fairly simple encoding.

<hr/>
  9. **Now we can start the transcription of the voice:**  

>![](http://s26.postimg.org/7peooc35l/18_Starting_the_transcription.png)
    + You can navigate using the Subtitles List, just double click a subtitle and you go to it's starting position, handy : )  
    + There isn't a loop function (at the moment), then you need to double click each time, or just move the cursor position with your mouse.  
    + If you have trouble hearing try to replay the part in a slower speed.  

>![](http://s26.postimg.org/wwpkol69l/19_Another_transcripted_subtitle.png)
    + Here's another example of transcription.  

>![](http://s26.postimg.org/oshgjujuh/20_Fully_Missheard_word.png)
    + If you can't understand anything of a word use !???!, for a phrase that you know how many word there is use !??? ??? ???! then one ??? for one word.  

>![](http://s26.postimg.org/tfs3zcwl5/21_Partialy_missheard_word.png)
    + If you heard the word but can't really find what it is, write what you're hearing and put the word like this !WORD!.  

>![](http://s26.postimg.org/6scut7h15/22_Another_Transcription.png)
    + Another trancription example…  

>![](http://s26.postimg.org/iiqsal9tl/23_RAW_View_of_the_last_changes.png)
    + You can review and edit more quickly using the RAW view.

<hr/>
**<div align="center">This document is missing many parts, and the images are not yet uploaded, all of this will come shortly!</div>**  
<hr/>
**Next will come:**  

+ How to share your work on Github, and how to use this platforme.  
+ How to download the required files on MediaFire.  
+ <s>The screenshots.</s>
+ Magnified screenshots, using thumbnails with links to original sizes.
+ Use HTML instead of MarkDown… always the same problems… . 
+ Certainly more….  