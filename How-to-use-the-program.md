After installing the program from the first time/or by running from the python source, the program starts running on the tray, you may see a icon something like this (one with a gray clipboard icon)

<img width="159" height="72" alt="image" src="https://github.com/user-attachments/assets/fac99307-dcca-48f1-98d4-2a008fef8e1a" />

It means it is running and it is working, copying anything will ensure it notifies you! (Nothing else)


Right-clicking it will show a tray like this (vary by version or fork)

<img width="415" height="303" alt="image" src="https://github.com/user-attachments/assets/f7103c93-ce5e-4352-b037-1dda0270dba3" />


> [!IMPORTANT]
> A fork may change his path (be aware of that), installing to a different path doesn't mean everything is installed there, as it will do files on the folder it stores those files, if you are not sure right click the program tray --> Open Global Folder to tell where the program is stored into

> [!IMPORTANT]
> When you are making a fork, if you want to change where you store the files, change line [24](https://github.com/huhuhuhuheh/ehclipboard/blob/a37bb8906c1af8924e106e113afd2a9b30c35fd1/clipboard.py#L24) inside of clipboard.py

The application files are stored on `%APPDATA%\eh\eh's Clipboard` including your styles, language files, animations and everything else 

Here below, it explains every part of the program for the case you want to know what each thing does

## Set Position

This comes on a fullscreen element where you can drag and drop or click on where you want the notification area to be located into (by default on the bottom right)

![image](https://github.com/user-attachments/assets/fc6f1796-7a1b-4e42-9abe-32fbb4ebd1a4)

Once you select a position, press "Save Position" and your notification area will be now at that position, however, if you wanna reset the position to where it is, press CTRL+SHIFT+R inside of that window, and it will be reset

## Style

This is an option to select your style, this changes the window where it says something has been copied to the clipboard, but also the animations used within it

<img width="428" height="135" alt="image" src="https://github.com/user-attachments/assets/1c972f1e-72e9-405a-a738-5800da0a0a95" />
<img width="413" height="158" alt="image" src="https://github.com/user-attachments/assets/17e19e6c-5b2d-4564-a4e1-49b4bbbca919" />

## Animation Set

WIP thing, i guess

## Animation in/out

This menu(s) can change how the animation opens and closes when you copy something to the clipboard

<img width="478" height="267" alt="image" src="https://github.com/user-attachments/assets/8a32328c-ab37-41b6-a2ad-69ac5d9a1c7c" />

## Language

> [!IMPORTANT]
> Forks of the program can change the change how the program comes with the default language, be aware of it

This essentially is the language for the entire program where the translations are used, this comes with only the English Language, if you want to translate, [learn](https://github.com/huhuhuhuheh/ehclipboard/wiki/Translations) how you can do it

<img width="548" height="322" alt="image" src="https://github.com/user-attachments/assets/7950dabb-6d57-43b9-9b6a-32e553bccc7b" />
