# Common problems

If the resolutions do not appear after a reboot, the following may fix the problem.

1. Open Registry Editor (regedit)

![image](https://github.com/AllyPal/Rog-Ally-Custom-Resolutions/assets/142358726/12253960-f6e9-4801-af2d-1ca62bceb4eb)

2. Select "Yes" when it asks if you want to make changes to your device

![image](https://github.com/AllyPal/Rog-Ally-Custom-Resolutions/assets/142358726/8edabec7-15fa-4d28-a3b0-c0305f3cd73e)

3. Navigate to
`Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}`.  You can also paste this into the header and press **Enter** on a keyboard or **A** on the controller

![image](https://github.com/AllyPal/Rog-Ally-Custom-Resolutions/assets/142358726/c6cdfece-5a74-4679-ac82-0a0a373895f0)

4. Look for any subkeys (folder icons) with an expansion arrow

![image](https://github.com/AllyPal/Rog-Ally-Custom-Resolutions/assets/142358726/0a432e4a-72c3-4057-8afa-7277c16dd136)

5. You don't need to expand them, just click the key and scroll through the panel on the right until you find one which has a 'DriverDesc' of 'AMD Radeon Graphics' (the name may also have a model number if you aren't using the official ally drivers).

![image](https://github.com/AllyPal/Rog-Ally-Custom-Resolutions/assets/142358726/4a7f1fd3-8240-43ff-b203-3e4441308b7e)

6. Make a note of the 4-character folder you found the value in.  It's most likely to be '0001', '0020' or '0021'.

7. Download the registry file containing the resolutions you want from https://github.com/AllyPal/Rog-Ally-Custom-Resolutions/releases

8. Right-click the file you downloaded, select `Open with`, and choose Notepad (or your favorite text editor). You may get a security warning

9. On the 3rd line, replace 0000 with the 4 characters you noted earlier (e.g. 0001, 0020, 0021)

![image](https://github.com/AllyPal/Rog-Ally-Custom-Resolutions/assets/142358726/5efab6c2-99be-4874-8600-f3f101a9a17d)

10. Save the file, run it and reboot
