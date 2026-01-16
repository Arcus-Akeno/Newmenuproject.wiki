
01/12/2025
Today I created a reusable base for my menus using unity prefabs and scripts that manage which menus are shown

<img width="604" height="288" alt="Screenshot 2026-01-15 151417" src="https://github.com/user-attachments/assets/3a183d4f-f69e-4b8b-bb36-0475e01a8deb" />
<img width="1202" height="425" alt="Screenshot 2026-01-15 152237" src="https://github.com/user-attachments/assets/9c2bdfb8-ddc6-4a57-aebe-2dc467a6c010" />
<img width="1200" height="410" alt="Screenshot 2026-01-15 153106" src="https://github.com/user-attachments/assets/ca2a5f7b-52da-47da-8cfe-9ec9e0f53b20" />
<img width="1198" height="411" alt="Screenshot 2026-01-15 153230" src="https://github.com/user-attachments/assets/2688a2d6-c1b0-4470-ba3a-d472cb1291f2" />
This code allows me to easily set which buttons go to which menus by putting the menu script on a button and then setting the canvas I want that button to go to on click. It is messy right now but I will clean it up at a later date.

After this I created the template for my sound menu. For now I just wanted to test if music would work on button click.
 <img width="1205" height="313" alt="Screenshot 2026-01-15 153401" src="https://github.com/user-attachments/assets/141e8d7f-5b06-4bc6-b502-fe30fc1d11fb" />

I started by creating an audio audio mixer/master and a new prefab/canvas for the sound menu.Then created an audio source in the sound settings for the music to play from and then had the test music button play the audio source music on click.
Music used- Ishiwatari, D. (2007). Holy orders - Be just or be dead. [Video game] Arc system works. Available at: https://www.youtube.com/watch?v=VdU1M37NsZ8 [Accessed 16 Jan. 2026].

‌

05/12/2025
<img width="1053" height="484" alt="Screenshot 2026-01-15 153518" src="https://github.com/user-attachments/assets/6cbdc654-d7b4-4be7-8a21-88f23732af69" />
I redesigned my menus to have more accurate names and to be more vibrant and colourful so that things are
 easier from a UX perspective and because I felt that the previous one was very messy and bland.


I also redesigned the settings menu to have sliders for master,music and SFX volume alongside a button to test the SFX volume.




08/12/2025
I have added a dropdown menu for fullscreen,windowed and windowed borderless. At the moment it does not do anything but I will work on it and test it later when I make it functional.

16/01/2026
I added a lock In/"are you sure?" pop up for when the exit button is pressed and added the ability to go between fullscreen and windowed.