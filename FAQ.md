## Q1 Howto fix situation when protection is not working?


**Q1 Howto fix situation when protection is not working?**

- run useriface.exe & look on protected disk – is there a “progressbar”?
(progressbar shows journal space used in %) – easy to see it
If there is no "progress" – then you have a problem.
 
How to fix:

Check **c:\partprot.cfg **
If it doesn't exist (but you can add/remove protection on disk in UI and save it and see it on next UI run)
then follow this steps:

- run regedit.exe
- goto
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{71A27CDD-812A-11D0-BEC7-08002BE2092F}]
- delete "UpperFilters"
- reboot

- run bitdisk10.exe 
- check partprot.cfg was created(!)
- set disk protection
- run partprot.reg (it will re-create "UpperFilters")
- reboot

- must work now (check the "progressbar"!)
 
