# Introduction

_NodoSouliss_ is a free software developed for aid to beginners for using Souliss open-source project.  
  
Creating a sketch involves the use of multiple facilities using the corresponding <#_includes_> and <#_defines_>.
Besides the wide variety of hardware, nodes and interfaces increases the number of items to select.
NodoSouliss provides an IDE where you can select one by one each configuration item using drop-down lists of options, dialog boxes and checkboxes, guiding the user to minimize the basic errors.  

The program also contains a miniguide of use and offers three languages for a more user-friendly: English, Spanish and Italian.  

# Installation  

_NodoSouliss_ does not need installation, you should only download the <rar> file with the latest version and unpack it into the desired folder, although it is advisable to create a new folder for it.  
Follow the souliss forum at  [foro souliss](http://groups.google.com/forum/#!forum/souliss) for to know when a new version is available.  

# IDE Description  

IDE consists of a main menu and a screen with three hidden blocks that will be visible as you go completing the previous one. The first section contains the general information of the node: map of pin used (Arduino UNO and compatible or Arduino MEGA), type of board used, node type, interface used, IP base address (if ethernet), node address and several add-on. In the second block are defined one by one all the slots that we will create for the node with the following data: typical used, input pins, command input, output pins output command, execution time and the value of timer (if any).  

<**NS_13.jpg**>

# Creating a sketch  

When the <_NodoSouliss.exe_> program is launched the following window appears:  

<**NS_01.jpg**>  

In the main menu select <_Create a new sketch_>, and the following screen appears:  

<**NS_03.jpg**>  

Here, select the type of board used, the type of node to create and the interface used, as can be seen in the following images:  

<**NS_03a.jpg**>  

<**NS_03b.jpg**>  

If you need them should also select the add-on:  

<**NS_03c1.jpg**>  

Finally we define the base IP address, if the program ask (only asked to ethernet nodes), and assign the node address. After reviewing our selections, push the <_Accept_> key, we will display the following screen:  

<**NS_04.jpg**>  

In this new section shown we introduce each of the slots that we will use, defining: typical, input pins and input commands, output pins and output commands, fast execution time and execution time slow.  
If the selected typical as timer, can be assigned in <_Timer_> column.  
By default the program assign values for <_command input_>, <_command output_>, <_fast time_> and <_timer_> if exist.  
This values can be changed.  

Use the next images for understand the process:  

<**NS_05.jpg**>  

<**NS_06.jpg**>  

<**NS_07.jpg**>  

<**NS_08.jpg**>  

<**NS_09.jpg**>  

If all is correct and need create more slots, push the <_New slot_> key, and proceed as in the previous definition of slot.  

When they not needed more slots, push the <_No more slots_> key and the following screen appears:  

<**NS_12.jpg**>  

If push the <_Create sketch_> you will be asked for a name for the <.ino> file and location for it, and after selecting the sketch created will be saved according to your selection.  

If you want to create a new sketch select <_Create new sketch_> from the main menu, repeating the same process explained here.  

# Customization sketch  

