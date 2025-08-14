## Preparation
1. Install ResourceHacker on Windows  
`https://www.angusj.com/resourcehacker/#download`  

2. Install imagemagick on Kali  
`sudo apt install imagemagick`  

## Remove EXE Properties
1. Load qemu EXE into ResourceHacker

2. Expand Version Info > click 1 : 1033  

3. Modify FILEVERSION and VALUEs

4. Click somewhere else like on Icon Group at the left pane, click Compile when prompted.  
<img width="397" height="136" alt="image" src="https://github.com/user-attachments/assets/14634835-98eb-4933-949a-13840430edc0" />

## Replace icon
1. Save a PNG into Kali Desktop

2. Convert to .ico file using the command below:  
`convert S.png -resize 16x16 icon-16.png`  
`convert S.png -resize 32x32 icon-32.png`  
`convert S.png -resize 48x48 icon-48.png`                                                                                                                                                                                                  
`convert S.png -resize 256x256 icon-256.png`  
`convert icon-16.png icon-32.png icon-48.png icon-256.png newicon.ico`  