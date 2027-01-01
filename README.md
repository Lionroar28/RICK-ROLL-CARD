# RICK-ROLL-CARD
ITS AN NFC CARD THAT RICK ROLLS YOU IF YOU USE IT. I made this so that I can easily rick roll my friends. I decided to add some cool designs to the front so that it is a bit diguised and then also a picture of the album cover so that I can remember what it does and dont accedently rickroll myself. <p>

## This is the PCB design:<p>
<img width="1167" height="722" alt="the real one" src="https://github.com/user-attachments/assets/a9254e53-9edd-445d-9964-b69fde16370c" /><p>

## This is the PCB schematic:<p>
<img width="272" height="242" alt="6767676767" src="https://github.com/user-attachments/assets/9077994d-c5be-42fc-9933-e51b7941e2ea" /><p>
(I have no idea why this is so small)<p>

## This is what the front and back will look like:<p>
<img width="1091" height="245" alt="3D" src="https://github.com/user-attachments/assets/c4bb24b6-0e29-476d-bdfb-15dcb0877d02" />

## BOM(the file is annoying to work with so im making it here)
-designator, footprint, quantity, value, lcsc part#, part price(x2 because they are for the 2 pcba boards together)<p>
-C1, 0603, 1, 220n, , €0.0142<p>
-D1, 0805, 1, LED, , €0.0254<p>
-R1, 0603, 1, 47, , €0.0027<p>
-U1, NXP_SOT902-3_XQFN-8_1.6x1.6mm_P0.5mm, 1, NT3H2111W0FHKH, C710403, €1.0307 <p>

The price for all of these parts dont matter as much because they should be assembled on the pcb during manafacturing by your chosen mafacturer. The quote from JLCPCB for it is $17.17, with lead free hasl, 1mm thickness, and make sure to toggle PCB assembly on so that they assemble it for you which is better in this case because the parts are very small and anoying to work with. 

### JLCPCB quote screenshot
<img width="1917" height="912" alt="Screenshot 2027-01-01 193913" src="https://github.com/user-attachments/assets/5d433cf4-291b-4881-8016-9fc960f6e50a" /><p>

## configuiring it<p>
NFC readers might not be able to read it yet because it hasnt been initialized. To do this download either nfc tools ios(for an apple device) or nfc tools android(for an android device) and then flash the card with this code -> A2:03:E1:10:6D:00,A2:04:03:04:D8:00,A2:05:00:00:FE:00. <p>

After that in the same app click write then add a record, then url, then put this link in the text box https://www.youtube.com/watch?v=dQw4w9WgXcQ&list=RDdQw4w9WgXcQ&start_radio=1 (its the link to the rick roll video on youtube) then click the check mark in the top right corner, then put the nfc card on yout phone, and finaly click write.<p>

## Extra info:<p>
To make this I used help from the guide on advent day 4.<p>

